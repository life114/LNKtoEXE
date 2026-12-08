# LNKtoEXE

把 Windows 快捷方式(.lnk) 转成独立 .exe。图形界面，零 Python 依赖
（WScript.Shell 解析 lnk + 调用 Windows 自带 csc.exe 编译），支持批量、自定义图标、中英双语。

## 原理

用 WScript.Shell 读出 lnk 的目标/参数/工作目录 -> 填进 C# 启动器模板 -> csc 编译成
winexe。生成的 exe 双击即启动原目标（可透传命令行参数）。约 4.5KB，只依赖 .NET 4.x（Win10/11 自带）。

## 用法

1. 双击 LNKtoEXE.exe
2. 待转换 LNK：【添加文件】多选 / 【添加文件夹】批量导入
