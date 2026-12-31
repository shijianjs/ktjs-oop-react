---
sidebar_position: 1
title: 构建与测试
---

# 构建与测试

这一页面向修改 `ktjs-oop-react` 仓库本身的人。只使用这个库的读者不需要了解这里的构建流程。

## 环境要求

- JDK 21 或更新；Gradle wrapper 已提交（9.4.1）。KSP 处理器按 JDK 21 编译（`jvmToolchain(21)`）。
- Node 与 npm 由 Kotlin Gradle 插件自动下载，`kotlin.js.yarn=false` 保持 npm 为包管理器。
- 第一次跑浏览器测试时由 Playwright 下载 Chromium。

## 构建与测试

```bash
./gradlew build                     # 编译、Detekt、浏览器测试
./gradlew :ktjs-oop-react:jsBrowserTest
./gradlew :ktjs-oop-react-ksp:test  # 注解处理器单元测试
./gradlew :demo:e2eTest             # 针对打包后演示页的 Playwright 套件
./gradlew :docs:docusaurusBuild     # 文档站
./gradlew pagesSite                 # 文档在 /，demo 在 /demo/，Dokka 在 /api/
```

`build` 不跑演示页的端到端套件，也不组装 Pages 站点：`jvmTest` 被禁用以保持 `build` 不需要浏览器，
`e2eTest` 是单独的验证任务。

## 开发

```bash
./gradlew :docs:docusaurusStart          # 本站的开发服务器
./gradlew :demo:jsBrowserDevelopmentRun  # 演示页的开发服务器
```

Docusaurus 监视站点目录，改 Markdown 会自动刷新；改 Kotlin 要先跑
`./gradlew :docs:docusaurusSite`，因为站点 import 的是编译产物。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `ktjs-oop-react` | 注解与运行时：状态、岛、列表、action、key、错误边界 |
| `ktjs-oop-react-ksp` | KSP 处理器，生成启动时读取的元数据表 |
| `demo` | 参考消费方：注解类、MUI 界面与 Playwright 端到端套件 |
| `docs/src/jsMain/kotlin` | 站点配置与侧边栏 |
| `docs/src/jsMain/resources` | Markdown 页面、MDX 首页、样式、译文 |
| `package.json` | npm 版本的唯一来源（Dependabot 维护） |

## 锁文件

整个 workspace 的 npm 依赖只解析一次，钉在 `kotlin-js-store/package-lock.json`。新增或升级 npm 依赖、
或者改了模块版本之后要重新生成：

```bash
./gradlew kotlinUpgradePackageLock
```

CI 会校验提交的锁文件，忘了重新生成会直接构建失败，而不是悄悄漂移。

## 更多开发文档

- `docs/development/parity.md`：哪些能力已经实现，哪些仍对照 TypeScript 原库跟踪。
