<div align="center">

# OpenFlash Studio · 神牛固件研究工坊（安装包下载）

### ⭐ 请给主项目 [shengmojiaogexing/godox-firmware-lab](https://github.com/shengmojiaogexing/godox-firmware-lab) 点 Star。

这里是安装包下载仓库 `OpenFlash-Releases`，无需在此点 Star。

**📸 闪光灯 / 引闪器 / 接收器 · 127 个机型及硬件版本 · G1 / G2 / G3 统一刷机台**

**🖥️ Windows 安装版 / 便携版　·　📱 Android 手机端　·　免配 Python 环境**

[![GPL-3.0-or-later · V9.1.2-r12 · 127 个设备条目](images/project.svg)](#about)
[![Windows x64 · Android 4.4.1 · Preview](images/download.svg)](#downloads)

[📥 安装包](#downloads)　·　[🔍 文件校验](#verify)　·　[🖼️ 界面预览](#preview)　·　[💬 QQ 群授权](#group)　·　[❓ 常见问题](#faq)

</div>

> [!IMPORTANT]
> **📣 本轮开放时间：2026 年 12 月 29 日 — 2027 年 1 月 3 日 23:59（北京时间）**
>
> 👉 **[进入本轮下载页 · Windows EXE / Android APK](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-r12-test)**。展开 **Assets**，按平台选一个文件即可；`Source code` 不是安装包。下载不用群码，软件授权请看 [QQ 群公告](#group)。
>
> 到期后安装包子仓转为私有，同时停止新增授权。**本轮已授权用户仍可联网使用，源码仓和应用更新中心照常提供服务。** 下一轮换码后需要重新验证。
>
> **所有安装包只放在本仓**，源码仓 `godox-firmware-lab` 不存放任何 EXE / APK。**本次为测试版**：Windows 9.1.2-r12 / Android 4.4.1（20）。安卓沿用 4.4.0 调试签名，尚未完成真机刷写验收。请先备份配置，不要在工作设备上试刷。

---

<a id="quickstart-30"></a>

> [!TIP]
> **🧠 30 秒上手（第一次来？只看这里）**
>
> **电脑上先看看？** Windows 选「便携版」，复制到单独的可写文件夹，双击 EXE。想从开始菜单打开就选「安装版」，**两种不用都下**。
>
> **安卓手机？** 需要 Android 8.0 或更高版本，处理器为 ARM64。本轮 APK 是**调试签名测试包**，只在测试机上使用，不要覆盖日常安装。
>
> **只想查型号？** 打开「设备清单」，输入完整型号，不用接线、也不用刷机。**开放期间下载不需要验证码，软件授权码在 [QQ 群 546820728](#group) 获取。**

---

<a id="downloads"></a>

## 📥 下载安装包（Windows / Android）

| 平台 | 选择文件 | 版本 | 适合谁？ |
| :--- | :--- | :---: | --- |
| 🖥️ **Windows x64** | **[安装版 EXE](windows/OpenFlashStudio-Setup-9.1.2-r12-test.exe)** | `9.1.2-r12` | 按当前用户安装，在开始菜单打开工坊。 |
| 💻 **Windows x64** | **[便携版 EXE](windows/OpenFlashStudio-9.1.2-r12-test.exe)** | `9.1.2-r12` | 不安装，放在单独的可写目录里运行。 |
| 📱 **Android 8.0+ · ARM64** | **[APK · 调试版](android/OpenFlashStudio-Android-4.4.1-debug.apk)** | `4.4.1`（20） | 仅供测试，非正式发行签名。 |

> **🔎 怎么区分新旧包？** 本轮 Windows 为 **`9.1.2-r12`**，Android 为 **`4.4.1`（20）**。请同时核对文件名和 SHA-256。
>
> **🗂️ 历史版本**：r2–r6、macOS v9.1.2 等旧安装包已归档到 [历史安装包归档](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-archive-r2-r6)，仅供留存，不建议使用。

[📋 版本、文件大小与构建类型](release-manifest.json)　·　[🔍 SHA-256 校验表](checksums/SHA256SUMS.txt)　·　[⚠️ 风险声明](DISCLAIMER.md)

<a id="verify"></a>

<details>
<summary><b>🔍 下载好了，怎么确认文件完整？（Windows PowerShell）</b></summary>

在下载目录打开 PowerShell，把示例里的文件名换成实际下载的文件名：

```powershell
Get-FileHash -Algorithm SHA256 .\OpenFlashStudio-Setup-9.1.2-r12-test.exe
```

在 [校验表](checksums/SHA256SUMS.txt) 中找到同名文件，比对 `Hash` 一栏的 **64 位摘要**，大小写不影响结果。只要有一位不同就不要运行。摘要一致仅说明文件与清单相符，不代表通过了真机验证。

</details>

---

<a id="changes"></a>

## 📜 本轮更新了什么？

- **Windows r12**：修复 r11 测试版程序内版本号仍显示 `9.1.2-r10`、导致更新中心反复提示升级 r11 的问题；安装后版本号正确显示 `9.1.2-r12`。
- **G3 Legacy 刷写**：包含 r11 的修复——首个数据块返回重复状态 ACK 时不再误判为序号错误；设备型号、协议命令、传输校验与后续序号检查保持不变。
- **升级说明**：Windows r7–r11 用户可在更新中心更新到 r12，或直接下载本轮 EXE 覆盖安装；Android 4.4.1（20）和内容包不变，无须重装；本次不需要重刷设备。
- **旧版留档**：[历史安装包归档（r2–r6 / macOS v9.1.2）](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-archive-r2-r6) · [Windows r11 发布记录](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-r11-test) · [Windows r10 发布记录](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-r10-test) · [Windows r8 发布记录](https://github.com/shengmojiaogexing/OpenFlash-Releases/releases/tag/v9.1.2-r8-test)。
- **固件定制**：电脑三列、窄屏两列，右侧或底部核对已选机型。桌面版补齐完整的离线图文帮助。
- **软件授权**：固件生成和进入 G1–G3 刷机台共用当轮群码。关闭新授权不影响已通过本轮验证的客户端；换码后需重新验证。
- **机型与文件**：增加 V1mid S / F，区分 X3 Pro N V1.14 两种原厂修订。新版保留原厂热靴，默认关闭早期修订专属选项。
- **升级顺序**：先升级应用，重新打开后再检查签名内容包。软件不会自动写入灯或引闪器，旧的导出文件不会变。

<a id="preview"></a>

## 🖼️ 界面预览

<div align="center">
  <img alt="OpenFlash Studio · 三列机型选择与右侧已选清单" src="images/desktop.png" width="880">
  <br>
  <sub>Aurora 极光版 · 电脑宽屏每行三台，窄屏每行两台。上图选中的是 X3 Pro S，右侧点「配置固件」进入下一步。</sub>
</div>

### 🚀 第一次打开工坊，要接灯吗？

**不用。** 先在「固件定制」查清型号，再决定是否需要下一步。这里有三个容易弄混的操作：

| 操作 | 变的是什么？ | 灯里的固件会变吗？ |
| --- | --- | :---: |
| **更新工坊** | 电脑 / 手机上的软件或制作规则 | 不会 |
| **生成固件** | 针对所选机型制作一份新文件 | 不会 |
| **刷写设备** | 向连接的灯或引闪器写入固件 | **会，有风险** |

> [!CAUTION]
> **刷写有风险，请先读完 [DISCLAIMER.md](DISCLAIMER.md)。** 仅操作本人合法拥有的设备，保留同版本原厂文件，先确认官方工具能识别。**AD600BM / V860II-N** 同名机器分 G1 老主板（`.fri`）与 G3 新主板（`.bin`），不能混刷。型号、卡口、主板或摘要对不上就停止，别改名强刷。写入中不要断电或拔线。

---

<a id="group"></a>

## 💬 QQ 交流群与软件授权

<div align="center">

**📱 QQ 群号：[546820728](https://qm.qq.com/q/546820728)**

<img alt="神牛固件研究工坊 QQ 交流群二维码" src="images/qq_group_crop.jpg" width="240">

<sub>手机长按识别二维码，或直接搜索群号 <b>546820728</b>。入群后请看当轮公告。</sub>

</div>

1. **开放下载时**：下载 EXE / APK 不用验证码。进入「G1–G3 刷机」或生成固件前，点「输入授权码」联网验证。
2. **关闭新授权后**：已通过本轮授权的客户端仍可联网使用；未授权的客户端请等下一次开放。
3. **下一轮开放时**：群码会更换，之前的授权需要重新验证。服务器暂时连不上时稍后重试，不必反复重装。

<details>
<summary><b>🔑 群里拿到的码填在哪里？为什么 KEY 栏只收 4 位？</b></summary>

填在下面的**「软件授权」**窗口。`KEY` 是灯与引闪器的配对密钥，和软件授权码是两回事。请不要把自己的配对密钥发到群里。

<div align="center">
  <img alt="软件授权窗口 · 关闭新授权时的示例" src="images/access.png" width="760">
  <br>
  <sub>图为关闭新授权时的示例，实际状态以打开应用时的提示为准。</sub>
</div>

</details>

---

<a id="faq"></a>

## ❓ 常见问题

<details>
<summary><b>安装包里有原版固件吗？为什么设备库显示 127 台，已就绪却是 0？</b></summary>

设备库列出工坊认识的型号和硬件版本，「已就绪」只统计本机已经核对通过的原厂文件。**安装包不附带厂商固件**，请自行取得合法的匹配原件。文件识别也不能代替核对实物主板。

</details>

<details>
<summary><b>怎么下载 LumaFlash 并行版？AD200 Pro 与 Pro A 用哪个？</b></summary>

本轮 EXE 和 APK 使用 **OpenFlash**。部分机型的 LumaFlash 选项在 [Python 源码工坊](https://github.com/shengmojiaogexing/godox-firmware-lab) 的「已选」清单里。**AD200 Pro、AD200 Pro A 固定使用 OpenFlash**，不要与 AD200 一代或 AD200 Pro II 混淆。

</details>

<details>
<summary><b>Mac 用户下载哪个文件？</b></summary>

这一轮没有 macOS 安装包。EXE 和 APK 都不能直接在 macOS 上运行。有源码访问权限时，可查看 [macOS 启动说明](https://github.com/shengmojiaogexing/godox-firmware-lab/blob/main/docs/MACOS.md)。

</details>

---

<a id="about"></a>

## 📢 反馈须知 / 源码与许可

**Bug 请统一提交至 [GitHub Issues](https://github.com/shengmojiaogexing/godox-firmware-lab/issues)**，写清「具体型号 / 卡口 / 主板版本 + 软件版本 + 使用场景 + 复现步骤 + 实际现象」。有报错画面可附图片或视频，请遮住授权码、配对密钥和个人信息。

> 例如：`X3 Pro S + AD200 Pro II，普通同步能亮，开 HSS 后试闪能亮、按快门却不亮。`

- **主项目**：[源码与研究资料](https://github.com/shengmojiaogexing/godox-firmware-lab) · [设备功能清单](https://github.com/shengmojiaogexing/godox-firmware-lab/blob/main/docs/设备清单.md) · [权利人通知](https://github.com/shengmojiaogexing/godox-firmware-lab/blob/main/LEGAL.md)。**主仓长期维护源码和研究资料；本仓定期开放安装包。** 两个仓库的开放状态相互独立。
- **许可与致谢**：原创代码与文档采用 [GPL-3.0-or-later](LICENSE)。感谢 **Priestess、T.hiery、Eiranya、VailElla 与 LumaFlash 贡献者**，以及所有提供实机反馈的朋友。厂商固件和第三方组件不在本项目许可范围内。

<div align="center">
<sub>非官方、非商业个人研究项目 · 与 Godox 及其他品牌无隶属、授权或背书关系。</sub>
</div>
