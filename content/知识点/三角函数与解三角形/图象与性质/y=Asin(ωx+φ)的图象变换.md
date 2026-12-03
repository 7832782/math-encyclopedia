---
title: y=Asin(ωx+φ)的图象变换
tags:
  - 数学
  - 高中
  - 三角函数
aliases:
  - 三角函数图象变换
  - 振幅变换
  - 相位变换
  - 周期变换
  - 先平移后伸缩
description: 正弦型函数的振幅、周期、相位与图象变换，重点是先平移后伸缩与先伸缩后平移的差别
---


## 参数含义

$$
y = A\sin(\omega x + \varphi) + k \qquad (A \neq 0,\ \omega \neq 0)
$$

| 参数 | 名称 | 几何作用 | 取值范围 |
|------|------|------|------|
| $A$ | 振幅 | 纵向伸缩，最大值 $\lvert A \rvert + k$ | $A \neq 0$，通常取 $A > 0$ |
| $\omega$ | 角频率 | 横向伸缩，周期 $T = \dfrac{2\pi}{\lvert \omega \rvert}$ | $\omega \neq 0$，通常取 $\omega > 0$ |
| $\varphi$ | 初相 | 左右平移的来源 | 常取 $\lvert \varphi \rvert \leq \pi$ |
| $k$ | 竖直偏移 | 上下平移，平衡位置 | 任意实数 |

其中 $\omega x + \varphi$ 叫做**相位**，$x = 0$ 时的相位 $\varphi$ 叫初相。频率 $f = \dfrac{1}{T} = \dfrac{|\omega|}{2\pi}$。

## 四条基础变换

设原函数为 $y = f(x)$。

| 变换 | 操作 | 结果 | 记忆 |
|------|------|------|------|
| 左右平移 | 图象左移 $h$（$h > 0$） | $y = f(x + h)$ | 左加右减 |
| 左右平移 | 图象右移 $h$（$h > 0$） | $y = f(x - h)$ | 左加右减 |
| 横向伸缩 | 横坐标变为原来的 $\dfrac{1}{\omega}$ 倍 | $y = f(\omega x)$ | 乘在 $x$ 上 |
| 纵向伸缩 | 纵坐标变为原来的 $A$ 倍 | $y = A f(x)$ | 乘在函数值上 |
| 上下平移 | 图象上移 $k$（$k > 0$） | $y = f(x) + k$ | 上加下减 |

关键理解：左右平移与横向伸缩都是对**自变量 $x$** 动手，所以「先做哪个」会得到不同的中间结果；纵向伸缩与上下平移是对**函数值**动手，两者也不能随便交换顺序。

## 两种顺序

从 $y = \sin x$ 出发，走到 $y = A\sin(\omega x + \varphi) + k$，有两条合法路线。

### 路线一：先平移，后伸缩

1. 左右平移 $|\varphi|$ 个单位（$\varphi > 0$ 左移，$\varphi < 0$ 右移），得 $y = \sin(x + \varphi)$。
2. 横坐标变为原来的 $\dfrac{1}{\omega}$ 倍，得 $y = \sin(\omega x + \varphi)$。
3. 纵坐标变为原来的 $A$ 倍，得 $y = A\sin(\omega x + \varphi)$。
4. 上移 $k$ 个单位（$k < 0$ 则下移），得 $y = A\sin(\omega x + \varphi) + k$。

**第一步的平移量就是 $|\varphi|$**，与 $\omega$ 无关。

### 路线二：先伸缩，后平移

1. 横坐标变为原来的 $\dfrac{1}{\omega}$ 倍，得 $y = \sin \omega x$。
2. 左右平移 $\dfrac{|\varphi|}{\omega}$ 个单位，得 $y = \sin\left[\omega\left(x + \dfrac{\varphi}{\omega}\right)\right] = \sin(\omega x + \varphi)$。
3. 纵坐标变为原来的 $A$ 倍。
4. 上移 $k$ 个单位。

**第二步的平移量是 $\dfrac{|\varphi|}{\omega}$**，被 $\omega$ 除了一次。

### 对照表

| 路线 | 第一次操作 | 第二次操作 | 平移量 | 中间函数 |
|------|------|------|------|------|
| 先平移后伸缩 | 平移 | 横向伸缩 | $\lvert \varphi \rvert$ | $\sin(x + \varphi)$ |
| 先伸缩后平移 | 横向伸缩 | 平移 | $\dfrac{\lvert \varphi \rvert}{\omega}$ | $\sin \omega x$ |

两条路线终点相同，但中间函数不同，**平移量相差 $\omega$ 倍**。

## 反例：平移量会随 ω 改变

### 同一个目标，两种平移量

目标函数 $y = \sin\left(2x + \dfrac{\pi}{3}\right)$：

- 路线一（先平移）：$\sin x \to$ 左移 $\dfrac{\pi}{3} \to \sin\left(x + \dfrac{\pi}{3}\right) \to$ 横坐标压缩为 $\dfrac{1}{2} \to \sin\left(2x + \dfrac{\pi}{3}\right)$。平移量 $\dfrac{\pi}{3}$。
- 路线二（先伸缩）：$\sin x \to$ 横坐标压缩为 $\dfrac{1}{2} \to \sin 2x \to$ 左移 $\dfrac{\pi}{6} \to \sin\left[2\left(x + \dfrac{\pi}{6}\right)\right] = \sin\left(2x + \dfrac{\pi}{3}\right)$。平移量 $\dfrac{\pi}{6}$。

**验算**：$2\left(x + \dfrac{\pi}{6}\right) = 2x + \dfrac{\pi}{3}$，与目标一致；而若左移 $\dfrac{\pi}{3}$ 则得 $2\left(x + \dfrac{\pi}{3}\right) = 2x + \dfrac{2\pi}{3}$，与目标差了一个 $\dfrac{\pi}{3}$，整个图象错位。

### 典型错误

> [!danger] 最常见的错法
> 把 $y = \sin 2x$ 的图象左移 $\dfrac{\pi}{3}$，以为得到 $y = \sin\left(2x + \dfrac{\pi}{3}\right)$。
>
> 实际上得到的是 $y = \sin\left[2\left(x + \dfrac{\pi}{3}\right)\right] = \sin\left(2x + \dfrac{2\pi}{3}\right)$。
>
> 错误根源：平移作用于 $x$，不作用于 $2x$。$x$ 上加 $\dfrac{\pi}{3}$，进入括号后被 $\omega = 2$ 放大成 $\dfrac{2\pi}{3}$。

### 同一个初相，不同 ω

初相固定为 $\varphi = \dfrac{\pi}{3}$，只改变 $\omega$，先伸缩后平移的平移量随之变化：

| $\omega$ | 目标函数 | 先伸缩后的平移量 $\dfrac{\varphi}{\omega}$ |
|:---:|:---:|:---:|
| $1$ | $y = \sin\left(x + \dfrac{\pi}{3}\right)$ | $\dfrac{\pi}{3}$ |
| $2$ | $y = \sin\left(2x + \dfrac{\pi}{3}\right)$ | $\dfrac{\pi}{6}$ |
| $3$ | $y = \sin\left(3x + \dfrac{\pi}{3}\right)$ | $\dfrac{\pi}{9}$ |

**核对**：$3\left(x + \dfrac{\pi}{9}\right) = 3x + \dfrac{\pi}{3}$，确实成立。

结论：**初相相同，$\omega$ 越大，先伸缩路线的平移量越小**。所以「平移量」这个数不能脱离变换顺序和 $\omega$ 单独记住。

### 为什么会被放大

把 $x$ 想成时间，$\omega$ 想成播放倍速。倍速为 $2$ 时，时间轴上前进 $\dfrac{\pi}{6}$，片子里的时间已经走过 $\dfrac{\pi}{3}$。

平移是对时间轴的改变，倍速会把它按比例放大，这就是 $\omega$ 出现的唯一原因。

## 完整变换链

以 $y = 2\sin\left(2x + \dfrac{\pi}{3}\right) + 1$ 为例。

### 路线一：先平移后伸缩

$$
y = \sin x \xrightarrow{\text{左移}\ \pi/3} y = \sin\left(x + \dfrac{\pi}{3}\right) \xrightarrow{\text{横坐标压缩为一半}} y = \sin\left(2x + \dfrac{\pi}{3}\right)
$$

$$
\xrightarrow{\text{纵坐标变为 2 倍}} y = 2\sin\left(2x + \dfrac{\pi}{3}\right) \xrightarrow{\text{上移 } 1} y = 2\sin\left(2x + \dfrac{\pi}{3}\right) + 1
$$

### 路线二：先伸缩后平移

$$
y = \sin x \xrightarrow{\text{横坐标压缩为一半}} y = \sin 2x \xrightarrow{\text{左移}\ \pi/6} y = \sin\left(2x + \dfrac{\pi}{3}\right)
$$

$$
\xrightarrow{\text{纵坐标变为 2 倍}} y = 2\sin\left(2x + \dfrac{\pi}{3}\right) \xrightarrow{\text{上移 } 1} y = 2\sin\left(2x + \dfrac{\pi}{3}\right) + 1
$$

### 纵向两步也不能交换

- 先乘 $2$ 再上移 $1$：$2\sin(\cdots) + 1$，最大值 $3$，最小值 $-1$。
- 先上移 $1$ 再乘 $2$：$2\left[\sin(\cdots) + 1\right] = 2\sin(\cdots) + 2$，最大值 $4$，最小值 $0$。

两者不同。题目说「上移 $1$」指的是**对最终函数值加 $1$**，所以必须放在纵向伸缩之后。

## 由解析式反推变换

给出 $y = A\sin(\omega x + \varphi)$，问「如何由 $y = \sin x$ 得到」，两种答法都正确，但不能混着写：

1. **先平移后伸缩**：左移或右移 $|\varphi|$，再把横坐标变为 $\dfrac{1}{\omega}$。
2. **先伸缩后平移**：先把横坐标变为 $\dfrac{1}{\omega}$，再左移或右移 $\dfrac{|\varphi|}{\omega}$。

判断方向的快捷方法：把括号内写成 $\omega\left(x + \dfrac{\varphi}{\omega}\right)$，括号里紧贴 $x$ 的那个数就是「先伸缩路线」的平移量，正号左移、负号右移。

例：$y = \sin\left(2x - \dfrac{\pi}{3}\right) = \sin\left[2\left(x - \dfrac{\pi}{6}\right)\right]$，故

- 先伸缩路线：横坐标压缩为 $\dfrac{1}{2}$，再右移 $\dfrac{\pi}{6}$。
- 先平移路线：右移 $\dfrac{\pi}{3}$，再把横坐标压缩为 $\dfrac{1}{2}$。

## 典型例题

**例 1**：说明 $y = \sin x$ 的图象经过怎样的变换得到 $y = 3\sin\left(2x - \dfrac{\pi}{4}\right)$，用两种顺序各写一遍。

> [!details]- 解答
> 先提取 $\omega$：$2x - \dfrac{\pi}{4} = 2\left(x - \dfrac{\pi}{8}\right)$。
>
> **路线一（先平移后伸缩）**：
>
> 1. 右移 $\dfrac{\pi}{4}$，得 $y = \sin\left(x - \dfrac{\pi}{4}\right)$。
> 2. 横坐标变为原来的 $\dfrac{1}{2}$，得 $y = \sin\left(2x - \dfrac{\pi}{4}\right)$。
> 3. 纵坐标变为原来的 $3$ 倍，得 $y = 3\sin\left(2x - \dfrac{\pi}{4}\right)$。
>
> **路线二（先伸缩后平移）**：
>
> 1. 横坐标变为原来的 $\dfrac{1}{2}$，得 $y = \sin 2x$。
> 2. 右移 $\dfrac{\pi}{8}$，得 $y = \sin\left[2\left(x - \dfrac{\pi}{8}\right)\right] = \sin\left(2x - \dfrac{\pi}{4}\right)$。
> 3. 纵坐标变为原来的 $3$ 倍，得 $y = 3\sin\left(2x - \dfrac{\pi}{4}\right)$。
>
> **验算**：两条路线应到达同一个函数，逐点核对。
>
> 取 $x = \dfrac{3\pi}{8}$，相位 $2 \cdot \dfrac{3\pi}{8} - \dfrac{\pi}{4} = \dfrac{3\pi}{4} - \dfrac{\pi}{4} = \dfrac{\pi}{2}$，故 $y = 3$，是最大值。
>
> 用路线二的形式复核：$2\left(\dfrac{3\pi}{8} - \dfrac{\pi}{8}\right) = 2 \cdot \dfrac{\pi}{4} = \dfrac{\pi}{2}$，同样得 $y = 3$。
>
> 再取 $x = \dfrac{\pi}{8}$，相位 $= 2 \cdot \dfrac{\pi}{8} - \dfrac{\pi}{4} = 0$，$y = 0$；路线二：$2\left(\dfrac{\pi}{8} - \dfrac{\pi}{8}\right) = 0$，也一致。
>
> 两条路线的平移量分别是 $\dfrac{\pi}{4}$ 与 $\dfrac{\pi}{8}$，比值为 $2$，正好等于 $\omega$。

**例 2**：某同学把 $y = \sin 2x$ 的图象左移 $\dfrac{\pi}{3}$，称得到 $y = \sin\left(2x + \dfrac{\pi}{3}\right)$。指出错误并给出正确做法。

> [!details]- 解答
> 左移 $\dfrac{\pi}{3}$ 的实际效果是把 $x$ 换成 $x + \dfrac{\pi}{3}$：
>
> $$
> y = \sin\left[2\left(x + \dfrac{\pi}{3}\right)\right] = \sin\left(2x + \dfrac{2\pi}{3}\right)
> $$
>
> 所以要得到 $y = \sin\left(2x + \dfrac{\pi}{3}\right)$，应只左移 $\dfrac{\pi}{6}$：
>
> $$
> \sin\left[2\left(x + \dfrac{\pi}{6}\right)\right] = \sin\left(2x + \dfrac{\pi}{3}\right)
> $$
>
> **数值反例**：取 $x = \dfrac{\pi}{12}$。
>
> 正确函数的相位：$2 \cdot \dfrac{\pi}{12} + \dfrac{\pi}{3} = \dfrac{\pi}{6} + \dfrac{\pi}{3} = \dfrac{\pi}{2}$，$y = 1$。
>
> 错误函数的相位：$2 \cdot \dfrac{\pi}{12} + \dfrac{2\pi}{3} = \dfrac{\pi}{6} + \dfrac{2\pi}{3} = \dfrac{5\pi}{6}$，$y = \dfrac{1}{2}$。
>
> 同一点上函数值已经不同，说明两个图象不是同一条曲线。

**例 3**：已知 $y = 2\sin\left(3x + \dfrac{\pi}{4}\right)$，求它由 $y = 2\sin 3x$ 经过怎样的平移得到，并求最小正周期。

> [!details]- 解答
> 提取 $\omega$：
>
> $$
> 3x + \dfrac{\pi}{4} = 3\left(x + \dfrac{\pi}{12}\right)
> $$
>
> 所以把 $y = 2\sin 3x$ 的图象**左移** $\dfrac{\pi}{12}$ 即可。
>
> **验算**：$3\left(x + \dfrac{\pi}{12}\right) = 3x + \dfrac{\pi}{4}$，与目标一致。
>
> 最小正周期：$T = \dfrac{2\pi}{3}$。
>
> **交叉核对**：若从 $y = 2\sin x$ 出发走先平移路线，则左移 $\dfrac{\pi}{4}$ 得 $y = 2\sin\left(x + \dfrac{\pi}{4}\right)$，再把横坐标压缩为 $\dfrac{1}{3}$，得 $y = 2\sin\left(3x + \dfrac{\pi}{4}\right)$。平移量 $\dfrac{\pi}{4}$ 与 $\dfrac{\pi}{12}$ 之比为 $3$，等于 $\omega$，符合规律。

**例 4**：已知函数 $y = A\sin(\omega x + \varphi)$（$A > 0$，$\omega > 0$，$|\varphi| < \dfrac{\pi}{2}$）的图象由 $y = \sin x$ 先横坐标压缩为 $\dfrac{1}{2}$、再左移 $\dfrac{\pi}{6}$、最后纵坐标变为 $3$ 倍得到，求解析式。

> [!details]- 解答
> 按步骤倒推函数形式。
>
> 横坐标压缩为 $\dfrac{1}{2}$：$y = \sin 2x$。
>
> 左移 $\dfrac{\pi}{6}$：$y = \sin\left[2\left(x + \dfrac{\pi}{6}\right)\right] = \sin\left(2x + \dfrac{\pi}{3}\right)$。
>
> 纵坐标变为 $3$ 倍：$y = 3\sin\left(2x + \dfrac{\pi}{3}\right)$。
>
> 所以 $A = 3$，$\omega = 2$，$\varphi = \dfrac{\pi}{3}$，且 $\left|\dfrac{\pi}{3}\right| < \dfrac{\pi}{2}$ 满足要求。
>
> **验算**：与原函数 $y = \sin x$ 比较，$x = 0$ 时新函数值为 $3\sin\dfrac{\pi}{3} = \dfrac{3\sqrt{3}}{2} \approx 2.598$，落在 $[-3, 3]$ 内；最大值在 $2x + \dfrac{\pi}{3} = \dfrac{\pi}{2}$ 即 $x = \dfrac{\pi}{12}$ 处取得，等于 $3$，符合压缩后周期 $\pi$ 的图象特征。

## 易错点

> [!danger] 易错
> 1. **先伸缩后平移时用了 $\varphi$ 而不是 $\dfrac{\varphi}{\omega}$**。这是本页最核心的失分点，务必先提取 $\omega$ 再读数。
> 2. 看到 $y = \sin\left(2x - \dfrac{\pi}{3}\right)$ 就说「右移 $\dfrac{\pi}{3}$」，那是把先平移路线当成了先伸缩路线。先伸缩时应右移 $\dfrac{\pi}{6}$。
> 3. 「左加右减」是对 $x$ 本身而言。写成 $x + \dfrac{\pi}{6}$ 是左移，写成 $x - \dfrac{\pi}{6}$ 是右移，符号与平移方向相反。
> 4. 纵向两步不能交换：先 $A$ 倍再 $+k$，与先 $+k$ 再 $A$ 倍，结果不同。
> 5. 横向伸缩说的是「横坐标变为原来的 $\dfrac{1}{\omega}$ 倍」，$\omega = 2$ 时是压缩为一半，不是伸长两倍。
> 6. $A < 0$ 时，可先按 $|A|$ 伸缩，再关于 $x$ 轴翻折，不要直接把负号塞进平移里。

## 相关概念

- 图象的基本形状：[[知识点/三角函数与解三角形/图象与性质/三角函数的图象|三角函数的图象]]。
- 变换后的性质：[[知识点/三角函数与解三角形/图象与性质/三角函数的性质|三角函数的性质]]。
- 一般函数的平移与伸缩：[[知识点/函数与导数/函数性质/函数的对称性|函数的对称性]]。
- 化简成标准形式的工具：[[知识点/三角函数与解三角形/恒等变换/二倍角公式|二倍角公式]]。
- 实际应用背景：[[知识点/三角函数与解三角形/解三角形/正弦定理|正弦定理]] 中的边角关系与波动模型。
- 上级专题：[[知识点/三角函数与解三角形|三角函数与解三角形]]。
