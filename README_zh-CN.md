<div align="center">
  <img src="assets/app-icon.png" width="112" height="112" alt="SpacePeek 应用图标">
  <h1>SpacePeek</h1>
  <p><strong>在 Finder 中按下空格，即刻查看文件夹大小和空间占用。</strong></p>
  <p><a href="README.md">English</a> · 中文</p>
  <p>
    <a href="https://apps.apple.com/cn/app/spacepeek/id6777129953">从 Mac App Store 下载</a>
    ·
    <a href="https://spacepeek.space/">官方网站</a>
    ·
    <a href="https://www.youtube.com/watch?v=7_IRzRMXvhI">观看视频</a>
  </p>
</div>

![SpacePeek 在 Finder Quick Look 中显示文件夹大小和空间分布](assets/spacepeek-overview.webp)

SpacePeek 是一款 macOS Finder Quick Look 扩展。选中文件夹并按下空格，即可查看文件夹总大小、文件与子文件夹数量、最大项目和空间占用分布，无需打开单独的磁盘分析工具。

## 为什么选择 SpacePeek

- **直接在 Finder 中查看。** 沿用熟悉的 Quick Look 操作，无需切换到其他应用。
- **清晰了解空间占用。** 找出最大的文件和子文件夹，快速看懂空间去了哪里。
- **没有后台索引。** SpacePeek 仅在你主动使用 Quick Look 时扫描。
- **隐私优先。** 所有文件夹分析均在 Mac 本机完成，不上传数据，也不跟踪用户。
- **只读运行。** SpacePeek 只报告扫描结果，不会修改或删除文件。
- **原生界面，高性能核心。** 采用 SwiftUI 与高性能 Rust 扫描核心构建。

## 面向大型文件夹

在一次真实使用中，SpacePeek 用 4.72 秒完成了超过 160 万个项目的扫描。

![SpacePeek 在 4.72 秒内扫描 160 万个项目](assets/large-folder-scan.webp)

> 截图来自 M4 MacBook Air 上运行的 SpacePeek v1.2，其中的目录名称已做匿名化处理。这是真实使用结果，并非标准化基准测试；实际扫描速度会受到硬件、存储、权限、缓存状态和文件夹结构影响。

## 观看实际演示

[![在 YouTube 观看 SpacePeek 演示](https://img.youtube.com/vi/7_IRzRMXvhI/maxresdefault.jpg)](https://www.youtube.com/watch?v=7_IRzRMXvhI)

▶ **[在 YouTube 观看 SpacePeek 演示](https://www.youtube.com/watch?v=7_IRzRMXvhI)**

## 面向真实文件夹

| 浏览文件夹内容 | 了解开发项目 |
| --- | --- |
| ![SpacePeek 按大小排列文件的内容视图](assets/contents-light.webp) | ![SpacePeek 开发项目概览](assets/developer-overview.webp) |

无论是检查“下载”文件夹、分析项目目录、调查空间占用，还是在移动或删除文件前了解陌生文件夹，SpacePeek 都能提供直观的信息。

## 免费版与 Pro

SpacePeek 可免费下载，免费版支持查看文件夹首层。SpacePeek Pro 采用可选的一次性购买，可解锁在 Quick Look 中无限层级深入浏览文件夹。

## 系统要求

- macOS 14.0 或更高版本
- 通过 Mac App Store 提供

## 隐私

SpacePeek 仅在你打开 Quick Look 时在本机扫描文件夹。它不会收集、传输或存储个人数据，也不包含第三方分析或崩溃报告服务。

阅读完整的 **[SpacePeek 隐私政策](https://spacepeek.space/privacy)**。

## 关于这个仓库

这个仓库用于公开维护 SpacePeek 的产品文档、截图和支持信息。SpacePeek 是通过 Mac App Store 分发的专有软件，应用源代码在私有仓库中维护。

## 支持

- Issues：[报告问题或提出功能建议](https://github.com/wangfu91/SpacePeek/issues)
- 支持指南：[SUPPORT.md](SUPPORT.md)
- 网站：[spacepeek.space](https://spacepeek.space/)
- 邮箱：[support@spacepeek.space](mailto:support@spacepeek.space)
- Mac App Store：[下载 SpacePeek](https://apps.apple.com/cn/app/spacepeek/id6777129953)

© 2026 SpacePeek. All rights reserved.
