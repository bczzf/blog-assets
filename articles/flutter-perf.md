---
title: "Flutter 应用性能优化实战：从 50fps 到 120fps"
slug: "flutter-perf"
summary: "深入探讨 Flutter 渲染管线、Widget 重建优化、图片缓存策略，让你的 Flutter 应用跑出丝滑的 120fps"
cover_image: ""
tags: ["Flutter", "性能优化", "Dart"]
category: "技术"
status: "published"
---

## 为什么要关注渲染性能

Flutter 的设计目标是 60fps（或 120fps）的流畅体验。但实际上，很多 Flutter 应用在复杂场景下只能跑到 30-50fps。这篇文章会从实际项目出发，分享我优化 Flutter 性能的经验。

## 理解 Flutter 渲染管线

Flutter 的渲染分为三个主要阶段：

1. **Build 阶段** — Widget 树构建。`build()` 方法被调用，创建新的 Widget 树。
2. **Layout 阶段** — 框架计算每个 Widget 的大小和位置。
3. **Paint 阶段** — 将 Widget 绘制到屏幕上。

每一帧的超时预算只有 16ms（60fps）或 8ms（120fps）。超过这个时间，帧就会被丢弃，用户就会感受到卡顿。

### Build 阶段优化

```dart
// ❌ 错误：在 build 方法中每帧创建新对象
@override
Widget build(BuildContext context) {
  return Container(
    decoration: BoxDecoration(
      gradient: LinearGradient(colors: [Colors.red, Colors.blue]),
    ),
  );
}

// ✅ 正确：将不变对象提取为常量或缓存
class _MyWidgetState extends State<MyWidget> {
  static const _gradient = LinearGradient(colors: [Colors.red, Colors.blue]);

  @override
  Widget build(BuildContext context) {
    return const DecoratedBox(decoration: _gradient);
  }
}
```

### RepaintBoundary 的正确使用

> "Premature optimization is the root of all evil." — Donald Knuth

不要到处加 `RepaintBoundary`。只在以下场景使用：

- 频繁更新的动画区域（如进度条）
- 列表滚动时的固定头部
- 视频播放区域

### 图片缓存策略

使用 `cached_network_image` 替代原生 `Image.network`：

```dart
CachedNetworkImage(
  imageUrl: url,
  placeholder: (_, __) => const Shimmer(),
  errorWidget: (_, __, ___) => const Icon(Icons.error),
  memCacheWidth: 300, // 限制内存中的缓存尺寸
  maxWidthDiskCache: 800, // 限制磁盘缓存
)
```

## 内存管理

Flutter 的内存管理依赖于 Dart 的 GC。但开发者仍需注意：

- 及时释放 `AnimationController`
- 不要持有过大的图片列表
- 使用 `const` 构造函数减少 GC 压力

## 总结

性能优化是一个持续迭代的过程。关键是：**测量 → 优化 → 再测量**。使用 Flutter DevTools 的 Performance 面板找到瓶颈，然后针对性地优化。
