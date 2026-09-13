# My_site

一个 IntelliJ IDEA 插件，提供便捷的代码位置信息复制功能。

## 功能

- **复制位置信息**：在编辑器中右键点击，选择「复制位置信息」即可将当前文件的相对路径以 Markdown 链接格式复制到剪贴板：
  - 未选中文本时，仅复制文件链接：`[CopyLocationAction.kt](src/main/kotlin/CopyLocationAction.kt)`
  - 选中了文本时，追加行号锚点：`[CopyLocationAction.kt](src/main/kotlin/CopyLocationAction.kt#L12-L15)`（单行则为 `#L12`）

## 构建

本项目使用 Gradle 构建，需要 JDK 17 及以上版本。

```bash
# 构建
./gradlew buildPlugin

# 在沙盒 IDE 中运行测试
./gradlew runIde

# 运行测试
./gradlew check
```

构建产物位于 `build/distributions/` 目录下，可直接安装到 IntelliJ IDEA 中。

## 安装

1. 运行 `./gradlew buildPlugin` 生成插件包
2. 打开 IntelliJ IDEA → Settings → Plugins → ⚙️ → Install Plugin from Disk...
3. 选择 `build/distributions/` 下的 zip 文件
4. 重启 IDE 即可使用

## 开发

- **语言**：Kotlin
- **目标 IDE**：IntelliJ IDEA 2025.3.5
- **插件 SDK**：使用本地 IntelliJ IDEA 安装（Windows 默认位置 `%LOCALAPPDATA%\Programs\IntelliJ IDEA`）

## 许可证

MIT
