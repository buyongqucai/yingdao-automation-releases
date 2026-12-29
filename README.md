# 影刀自动化 · Windows 发行版

让 AI 助手通过命令协助操作影刀 RPA。这里提供 Windows 发行包与使用反馈入口。影刀自动化是独立项目，非影刀 RPA 官方产品。

## 下载

当前版本为 **0.45.0 试用版**，适用于 **Windows x64**。

| 文件 | 下载 |
| --- | --- |
| 安装程序 | [下载 Windows x64 安装程序（EXE）](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.45.0/yingdao-automation-0.45.0-win-x64-setup.exe) |
| 免安装包 | [下载 Windows x64 免安装包（ZIP）](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.45.0/yingdao-automation-0.45.0-win-x64.zip) |
| 文件校验 | [下载 SHA-256 校验文件](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.45.0/yingdao-automation-0.45.0-win-x64.sha256) |

[试用版说明](https://github.com/buyongqucai/yingdao-automation-releases/releases/tag/v0.45.0) · [全部版本](https://github.com/buyongqucai/yingdao-automation-releases/releases)

## 安装与启动

### 使用安装程序

1. 下载并运行 **EXE 安装程序**，按向导选择安装位置和附加任务。
2. 安装完成后，在安装目录打开 PowerShell，运行以下命令查看可用命令。

   ```powershell
   .\yingdao.exe 帮助
   ```

3. 需要卸载时，在 Windows 设置的「应用 → 已安装的应用」中找到「影刀自动化」。如需保留配置和日志，保持卸载向导的「同时永久删除」选项未勾选。

### 使用免安装包

将 **ZIP** 完整解压到一个文件夹，在包含 `yingdao.exe` 的目录打开 PowerShell，运行 `.\yingdao.exe 帮助`。

### 核对下载文件

在下载目录打开 PowerShell。运行下方命令，将输出的摘要与校验文件中同名文件对应的一行比较。校验 ZIP 时，换成 ZIP 文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\yingdao-automation-0.45.0-win-x64-setup.exe'
```

## 试用版说明

本版已在本机验证当前用户安装、只读命令和普通卸载保留数据。安装程序未签名。跨版本升级、同版本重装、卸载时删除数据，以及浏览器下载后的 SmartScreen 表现尚未验证。

## 使用许可

安装包免费公开下载，源码不公开，本项目不是开源软件。

- **可以**：个人学习和测试；在自己公司内部开发、运行自动化流程。
- **不可以**：转卖、做进付费产品或付费课程、用它替别人做收费实施或培训、改名或重新打包后发布、上传到别处供人下载。
- 想分享给别人，请发本页链接。

完整条款见 [LICENSE](LICENSE)。本项目非影刀官方产品。

## 使用反馈

遇到安装或使用问题，可以提交 Issue，附上 Windows 版本、操作步骤和错误提示。提交前请去除账号、令牌和业务数据。 [提交问题](https://github.com/buyongqucai/yingdao-automation-releases/issues/new)
