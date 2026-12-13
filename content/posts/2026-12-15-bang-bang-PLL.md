---
title: 二值锁相环手把手教程
tags: [foc, pll, tutorial]
---

# 什么是二值锁相环？

二值锁相环就是一个只看“超前（-1）”或“落后（+1）”两种极简方向信号，通过不断微幅往复调节（追赶与等待），就能把估计相位死死咬住真实相位的闭环跟踪器。

# 为何需要二值锁相环

[高频注入](/2026/12/13/hfi-tutorial.html)和[滑模观测器](/2026/12/15/smo-tutorial.html), 经过误差计算后，输出的都是 超前 或 落后 两个误差。

他们不屑于回答，到底超前了多少，还是落后了多少。
只告诉你，估计的转子电角度相比实际电角度是超前还是落后。

于是，就需要使用 二值锁相环，利用这个二值误差，来更新转子的位置信息。

1. 听到“落后（+1）”：二值锁相环就给估计的转速加一点油门，让估计角度往前多追一点；
2. 听到“超前（-1）”：它就轻轻点一脚刹车，让估计角度稍微等一等。

就这样，靠着一拍接一拍的“加油、刹车、加油、刹车”，二值锁相环内部的积分器把这一串非黑即白的脉冲序列，自动平滑成了连续的转子电角速度，再积分一次，就是丝滑无比的转子电角度。

虽然实际输出的转子电角度，总是围绕真实值附近振荡。但是这个振荡是微小的，不会影响到电机的正常运行。


## 为什么不屑于回答到底超前了多少还是落后了多少？

对滑模观测器来说，这是由它的校正方式决定的。滑模校正量本来就是根据电流误差的符号切换出来的：误差为正往一边拉，误差为负往另一边拉。切换增益决定每次用多大力，并不等于角度误差的大小。所以它天然只能直接给出“该往哪边修”。

高频注入略有不同。锁定点附近，解调误差的大小通常与角度偏差有关，但这个比例系数还受注入幅值、电机凸极、电感以及解调增益影响。没有完成标定时，“误差很大”未必意味着“角度差很大”。不过，在锁定点附近，误差的正负仍然能指出调整方向。

因此，二值锁相环不是嫌误差大小多余，而是**只使用可靠的方向，暂时不使用不可靠的幅值**。如果误差幅值已经被准确标定，当然可以参与调节，让大偏差时修得更快。

## 为什么只回答 超前 或 落后 两个状态 就能跟踪到位？

因为闭环调节首先需要知道的是“往哪边修”，不一定需要知道“修多少”。

把方向约定为：

- `+1`：估计角度落后于真实角度，需要向前增加；
- `-1`：估计角度超前于真实角度，需要向后减少；
- `0`：没有有效方向时，不施加额外修正，角度仍按估计转速继续前进。

每收到一次新的方向，就同时做两件事：

1. 用方向修正估计电频率。持续听到“落后”，说明估计转速偏低，就逐步提高频率；持续听到“超前”，就逐步降低频率。
2. 用方向直接修正一小段角度。这样不必等频率积分器慢慢积累，当前一拍就能把估计角度往正确方向拉一点。

写成离散关系就是：

$$
\begin{aligned}
\text{估计电频率}_{新值}
={}&\text{估计电频率}_{旧值}
+\text{方向}\times\text{频率校正系数}\times\text{更新周期}
\end{aligned}
$$

$$
\begin{aligned}
\text{估计转子角度}_{新值}
={}&\text{估计转子角度}_{旧值}\\
&+(\text{估计电频率}_{新值}
+\text{方向}\times\text{角度校正系数})
\times\text{更新周期}
\end{aligned}
$$

这里角度以“周”为单位，一周就是 360° 电角度；估计电频率以周/秒为单位。频率校正系数的单位是周/秒²，角度校正系数的单位是周/秒。角度超出 $[0,1)$ 后减去或加上一周即可。

如果去掉第二项中的直接角度校正，只保留频率积分，也能跟踪，但初始偏差较大或转速突变时，要等频率逐步追上。加上直接校正后，频率积分器负责学习转子的转速，直接校正支路负责立即缩短角度误差。

锁定以后，真实转速不可能恰好每一拍都等于估计值，所以方向会在超前与落后之间来回切换。正向修正和反向修正交替出现，估计角度就在真实角度附近小幅往复。角度校正系数越大，拉回越快，但每拍的摆动也越大；频率校正系数越大，跟踪转速变化越快，但估计频率的波动也越明显。

还要注意符号约定不是绝对的。如果某个观测器解调出的“超前、落后”恰好与这里相反，闭环就会朝错误方向越修越远。此时应调整误差符号，而不是怀疑“二值锁相环无法收敛”。

# 实现代码

下面是一个最小的 C++ 实现。每次收到**新的**方向结果时调用一次 `update`：高频注入通常在一个注入周期解调完成后更新，滑模观测器则在新的误差结果可用时更新。`更新周期` 必须对应两次方向更新之间的实际时间，不能拿高频注入的方向结果在每个脉宽调制周期里重复使用。

```cpp
#include <cmath>

class binary_pll {
public:
    binary_pll(float initial_angle_turn,
               float initial_frequency_turn_per_second,
               float angle_correction_gain,
               float frequency_correction_gain)
        : angle_turn_(initial_angle_turn),
          frequency_turn_per_second_(initial_frequency_turn_per_second),
          angle_correction_gain_(angle_correction_gain),
          frequency_correction_gain_(frequency_correction_gain) {}

    // direction: +1 落后，-1 超前，0 本拍不修正
    void update(int direction, float update_period_seconds) {
        if (direction > 0) {
            direction = 1;
        } else if (direction < 0) {
            direction = -1;
        } else {
            direction = 0;
        }

        frequency_turn_per_second_ +=
            static_cast<float>(direction)
            * frequency_correction_gain_
            * update_period_seconds;

        angle_turn_ +=
            (frequency_turn_per_second_
             + static_cast<float>(direction) * angle_correction_gain_)
            * update_period_seconds;

        // 折回 [0, 1)，同时处理正转和反转。
        angle_turn_ -= std::floor(angle_turn_);
    }

    float angle_turn() const {
        return angle_turn_;
    }

    float angle_degrees() const {
        return angle_turn_ * 360.0f;
    }

    float electrical_frequency() const {
        return frequency_turn_per_second_;
    }

private:
    float angle_turn_;
    float frequency_turn_per_second_;
    float angle_correction_gain_;
    float frequency_correction_gain_;
};
```

如果不需要直接角度校正，把 `angle_correction_gain` 设为零，就退化为“方向积分成频率，频率再积分成角度”的结构。若需要机械转速，再用电频率除以电机极对数。

# 高频注入和滑模观测器自动融合

如果让高频注入和滑模观测器都使用同一个二值锁相环，
就可以实现2个观测器的自动融合。

如果滑模观测器的误差结果可用，就用它投喂二值锁相环。
如果高频注入的解电流结果可用，就用它投喂二值锁相环。

谁的观测值可用，就用谁的结果投喂二值锁相环。

低速用高频注入，高速用滑模，中间并排跑，却无需设计复杂的切换和融合逻辑！

最妙的是，整个控制系统从头到尾只有一个统一的旋转坐标系——高频注入直接往这个坐标系的 D 轴打信号，滑模观测器也直接在这个坐标系下算误差。低速时听高频注入的指挥，高速时听滑模观测器的指挥，过渡区两者按权重平滑交接。再也没有两套观测器各自为战、坐标系打架、切换顿挫的破事了！
