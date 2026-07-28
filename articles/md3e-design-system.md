---
title: "Material Design 3 Expressive：设计师的新玩具"
slug: "md3e-design-system"
summary: "Google 2025 年推出的 MD3E 设计语言，带来了弹簧物理动画、形状变形和 35 种形状变体。来看看它如何让 UI 设计更有表现力"
cover_image: ""
tags: ["设计", "Material Design", "MD3E", "Flutter"]
category: "设计"
status: "published"
---

## MD3E 是什么

Material Design 3 Expressive（MD3E）是 Google 在 2025 年 Google I/O 上推出的设计语言更新。它不是对 M3 的替代，而是**扩展**。

### 核心理念

MD3E 强调 **"Expressive UX"**：

- 更大胆的色彩
- 更多样的形状
- 弹簧物理动画
- 可变字体排版

## 7 大设计策略

MD3E 定义了 7 个核心设计策略：

### 1. 形状多样性

使用不同的形状来创造视觉张力。MD3E 提供了 **35 种形状变体**。

```dart
// Flutter 中的形状使用
Container(
  decoration: BoxDecoration(
    borderRadius: Md3eShapes.medium, // 12dp 圆角
    color: cs.surfaceContainer,
  ),
)
```

### 2. 丰富的色彩

使用表面容器色调创建视觉层次：

- `surfaceContainerLowest` → 最底层
- `surfaceContainerLow` → 低层
- `surfaceContainer` → 中层
- `surfaceContainerHigh` → 高层
- `surfaceContainerHighest` → 最高层

### 3. 排版引导

使用更大、更粗的文字来引导注意力：

```dart
Text(
  '重要标题',
  style: theme.textTheme.headlineMedium?.copyWith(
    fontWeight: FontWeight.bold,
    letterSpacing: -0.5,
  ),
)
```

### 4. 容器分组

将相关内容放入容器中，用表面色调区分层级。

### 5. 流体运动

用弹簧物理取代缓动曲线：

```dart
// 弹簧物理动画
TweenAnimationBuilder(
  tween: Tween(end: hovered ? 1.08 : 1.0),
  duration: Md3eMotion.defaultSpatialDuration,
  curve: Md3eMotion.defaultSpatial, // 弹簧曲线
  builder: (_, scale, child) => Transform.scale(scale: scale, child: child),
)
```

### 6. 组件灵活性

### 7. 英雄时刻

## 实践建议

> "Expressive design is not about adding more. It's about making what's there more meaningful." — Material Design Team

不要试图一次性应用所有策略。选择 1-2 个策略深入实践，让设计有重点而不是杂乱。
