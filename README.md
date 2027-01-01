# 影刀大师 · Windows 发行版

让 AI 助手通过命令协助操作影刀 RPA。这里提供 Windows 发行包与使用反馈入口。影刀大师（影刀自动化项目）是独立项目，非影刀 RPA 官方产品。

## 下载

当前版本为 **0.56.3 试用版**，适用于 **Windows 10/11 x64**。

| 文件 | 下载 |
| --- | --- |
| 安装程序 | [下载 Windows x64 安装程序（EXE）](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.56.3/yingdao-automation-0.56.3-win-x64-setup.exe) |
| 免安装包 | [下载 Windows x64 免安装包（ZIP）](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.56.3/yingdao-automation-0.56.3-win-x64.zip) |
| 文件校验 | [下载 SHA-256 校验文件](https://github.com/buyongqucai/yingdao-automation-releases/releases/download/v0.56.3/yingdao-automation-0.56.3-win-x64.sha256) |

[版本说明](https://github.com/buyongqucai/yingdao-automation-releases/releases/tag/v0.56.3) · [全部版本](https://github.com/buyongqucai/yingdao-automation-releases/releases)

## 安装前准备

- 影刀客户端已安装并登录（实测 6.4.14）。
- 一个能在本机执行命令的 AI；只能在网页里聊天的接不了。
- 不用装 Python。

## 安装与接入

1. 下载并运行 **EXE 安装程序**。默认装到 `%LOCALAPPDATA%\Programs\影刀大师`，也可以选别的磁盘或空文件夹。装过旧版的，新版装在原位置，数据保留。
2. 在完成页复制那句接入说明，粘贴到你常用的 AI 里。之后可从开始菜单「接入 AI」再次复制。
3. 试第一句话：「检查影刀连接，列出我的应用。先不要打开、修改或运行。」

接入目标有 Codex、Claude、Cursor、Agents、DSH、WorkBuddy、Trae、千问办公；其中 DSH 在旧版的安装版上实际走通过；WorkBuddy 和千问办公在 0.55.1 上能认出装好的技能（名字是 `shadowbot`），目前只确认到这一步；其他的还没有实际走通过。名单外的 AI，在安装目录运行 `.\yingdao.exe 接入 --技能目录 <技能目录>`。

卸载：在 Windows「设置 → 应用 → 已安装的应用」里卸载，默认保留你的数据。

### 使用免安装包

将 **ZIP** 完整解压到一个固定的空文件夹，在包含 `yingdao.exe` 的目录打开 PowerShell，运行 `.\yingdao.exe 帮助`。

### 核对下载文件

在下载目录打开 PowerShell，运行下面的命令，和校验文件里同名文件那一行比较。校验 ZIP 时换成 ZIP 文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\yingdao-automation-0.56.3-win-x64-setup.exe'
```

## 使用前必读

- 账号密码不交给 AI，也不上传。
- 运行自愈默认关闭。打开后，没单独设过档位的应用修好会自动上线；关键业务先设成「不修」，或者不开。
- 让 AI 改应用时，有未发布的改动会先自动发一版。
- 点击、提交、发消息都是真的，先用测试数据。

## 试用版说明

安装程序未签名。0.56.3 在维护者的电脑上从 0.56.1 升级后核对过：点完成页「复制这句话」后粘贴核对，没有看到乱码；升级后原有数据文件都在；旧版写的技能入口，`接入` 不加 `--替换` 就能更新（用副本核对了 8 个软件）；本地 MCP 服务按默认只读能启动并列出工具。另外做过离线检查：构建时的文件清单与反检、解包验收、离线冒烟，以及源码上的单元测试。0.56.1、0.55.1、0.55.0 都没有公开发布，它们在维护者电脑上的抽查结果见版本说明。

下面这些还没验证，其余见版本说明：

- 0.56.3 安装向导各页的画面没有逐页核对。
- 在没装过的电脑上第一次安装。
- 从 0.47.1 或更早的公开版本升级，以及升级后的数据逐项对照。
- 浏览器下载后是否弹 SmartScreen 提示。
- TRAE CN 能不能认出装好的技能（要先登录）。
- 点击 Java 程序里的元素，以及把它们写进应用。读取只试过一个程序：开启 Java 访问桥后，能读到 PyCharm 主菜单的元素。

## 使用许可

安装包免费公开下载，源码不公开，本项目不是开源软件。

- **可以**：个人学习和测试；在自己公司内部开发、运行自动化流程。
- **不可以**：转卖、做进付费产品或付费课程、用它替别人做收费实施或培训、改名或重新打包后发布、上传到别处供人下载。
- 想分享给别人，请发本页链接。

完整条款见 [LICENSE](LICENSE)。本项目非影刀官方产品。

## 使用反馈

遇到安装或使用问题，可以提交 Issue，附上 Windows 版本、操作步骤和错误提示。提交前请去除账号、令牌和业务数据。 [提交问题](https://github.com/buyongqucai/yingdao-automation-releases/issues/new)
