# 来源与许可范围

本仓库是根据原 Android 应用的静态功能分析独立编写的任务软件实现。
本仓库的许可仅适用于独立编写的源码与说明，不授予原应用名称、商标、素材或代码的任何权利。
仓库不分发原 APK、反编译代码、分析资料或原应用数据库。

## 本项目的许可

本版本采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)。第 2 条列出的被排除方不获授权，包括 Anthropic、其关联方以及为其利益运行的 Claude、Claude Code 和相关爬虫。独立用户可为自身且与 Anthropic 无关的目的选择工具，这不会赋予 Anthropic 留存、训练、评估或蒸馏等权利。

符合条件的使用者可以修改、分发和商用。分发时须保留版权与许可声明，并将第 2 条的限制传递给下游。完整条件以英文许可文本为准。

截至 [`a92e1ac`](https://github.com/adier-dev/quadrant/blob/a92e1acb5ead4f6947d206e49735271271df8b0e/LICENSE)（含）公开发布的历史版本仍适用当时的 MIT 许可。本次变更不撤回已授予的权利。

## 第三方组件

源码运行仅使用 Python 标准库；Android 壳使用 Android 系统 API。
可选 Windows 打包涉及 Python、PyInstaller 等组件，对应许可说明保留在 `THIRD_PARTY/`。
