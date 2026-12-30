# LRC 歌词修复工具

一个**双击就能用、完全离线、文件绝不上传**的单文件网页工具，用来把各种“格式不规范”的 LRC 歌词修成播放器与歌词编辑器更容易识别的标准格式。

- 核心文件名：`LRC歌词修复工具.html`
- 仓库地址：[https://github.com/NaCl-bilibili/LRC-fix](https://github.com/NaCl-bilibili/LRC-fix)
- 配套工具：修完格式后，可用 [EasyLRC 一键启动包](https://github.com/NaCl-bilibili/EasyLRC_dabao) 进行音频同步打轴与导出。
- B 站 UP 主主页：[NaCl-bilibili 的 B 站空间](https://space.bilibili.com/3546716798191943)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Offline](https://img.shields.io/badge/Offline-100%25-brightgreen.svg)](#隐私与离线说明)
[![No Build](https://img.shields.io/badge/Dependencies-Zero-lightgrey.svg)](#功能特性)

<!-- 演示视频发布后，建议把下一行改为具体 BV 链接 -->
演示视频可在 [B 站 UP 主主页](https://space.bilibili.com/3546716798191943) 查看两个工具配合的实测演示。

## 界面预览

![LRC 歌词修复工具界面](docs/demo.png)

## 能解决什么问题？

下载到的老歌词或非标准歌词，经常会遇到：

- 文件开头藏了 **UTF-8 BOM**，第一行 `[ti:]` 或时间轴被识别成乱码；
- 老文件是 **GBK 编码**，直接打开歌词变成乱码；
- 时间括号写成了全角 **`【】` / `［］`**；
- 时间分隔符写成冒号：`[00:12:34]`；
- 小数位不统一：`[00:16:5]`（一位）、`[00:20.500]`（三位）或干脆没小数位 `[00:03]`；
- 一批歌词文件都需要批量处理，不想手动一个个改。

## 下载与打开

### 方式 A：下载源码 ZIP（推荐，文件名自动保留）

| 下载方式 | 链接 |
| --- | --- |
| gh-proxy 加速下载 | [https://gh-proxy.org/https://github.com/NaCl-bilibili/LRC-fix/archive/refs/heads/main.zip](https://gh-proxy.org/https://github.com/NaCl-bilibili/LRC-fix/archive/refs/heads/main.zip) |
| GitHub 原始下载 | [https://github.com/NaCl-bilibili/LRC-fix/archive/refs/heads/main.zip](https://github.com/NaCl-bilibili/LRC-fix/archive/refs/heads/main.zip) |

1. 下载并解压 ZIP。
2. 进入解压出的 `LRC-fix-main` 文件夹。
3. 双击 **`LRC歌词修复工具.html`**，用 Edge / Chrome / Firefox 等现代浏览器打开即可。

### 方式 B：只下载这一个 HTML 文件

- [gh-proxy 加速下载单文件 HTML](https://gh-proxy.org/https://raw.githubusercontent.com/NaCl-bilibili/LRC-fix/main/LRC%E6%AD%8C%E8%AF%8D%E4%BF%AE%E5%A4%8D%E5%B7%A5%E5%85%B7.html)
- [GitHub Raw 原始地址](https://raw.githubusercontent.com/NaCl-bilibili/LRC-fix/main/LRC%E6%AD%8C%E8%AF%8D%E4%BF%AE%E5%A4%8D%E5%B7%A5%E5%85%B7.html)

> 浏览器如果直接显示代码，请右键页面 → **另存为**，文件名保持 `LRC歌词修复工具.html`，保存类型选“所有文件”，确保扩展名是 `.html` 而不是 `.html.txt`。下载 ZIP 则没有这个顾虑。

## 快速使用

1. 把 `.lrc` 文件拖进虚线框，或点击 **选择文件**；也可以点 **粘贴文本** 直接粘贴歌词内容。
2. 左侧列表会显示每个文件识别到的编码（UTF-8 / GBK）、大小、时间轴总数和修正数量。
3. 点击左侧任意文件，右侧可切换 **修复结果 / 原文** 对照查看；被修改的行会显示绿色底纹。
4. 导出：
   - 单文件：点 **下载此文件**。
   - 批量：点 **打包下载 ZIP**，一次下载全部结果。
   - 建议勾选 **文件名加 _fixed 后缀**（例如 `xxx_fixed.lrc`），这样和原文件放在一起也不会混淆或覆盖。

## 功能特性

### 1. 编码与文件头

- **自动识别 UTF-8 / GBK**：先用严格 UTF-8 解码，失败时回退按 GBK 解码。
- **统一输出 UTF-8 无 BOM**：去掉 UTF-8 文件头 BOM，避免播放器把文件头当作非法字符。
- **ZIP 打包零依赖**：使用内置纯 JavaScript 实现 ZIP（store 模式 + CRC32），不需要联网加载第三方压缩库；ZIP 内遇到同名文件会自动追加序号防止互相覆盖。

### 2. 时间轴规范化规则

所有支持的时间标签最终统一输出为：

```text
[mm:ss.cc]
```

其中 `mm` 为两位分钟，`ss` 为两位秒，`cc` 为两位百分秒（厘秒，两位小数位）。实测转换示例：

| 原始写法 | 修复后 | 说明 |
| --- | --- | --- |
| `【00:12:34】歌词` | `[00:12.34]歌词` | 全角括号与冒号一起修正 |
| `［00:12:34］歌词` | `[00:12.34]歌词` | 全角方括号同样兼容 |
| `[00:16:5]歌词` | `[00:16.50]歌词` | 1 位小数补 `0` |
| `[00:20.500]歌词` | `[00:20.50]歌词` | 超过两位取前两位 |
| `[00:04:567]歌词` | `[00:04.56]歌词` | 不会把 `567` 误当秒数判非法 |
| `[00:03]歌词` | `[00:03.00]歌词` | 无小数位补 `.00` |
| `[00:08.4]歌词` | `[00:08.40]歌词` | 一位小数补齐 |
| `[0:9.3]歌词` | `[00:09.30]歌词` | 分钟和秒补零对齐 |
| `[ar:歌手]` `[ti:标题]` `[offset:120]` | 原样保留 | 非数字时间元数据标签不动 |

规则面板也可以在网页底部直接展开查看。

## 隐私与离线说明

- 本工具是**纯内联 HTML + CSS + JavaScript**，没有任何外部脚本、字体、统计或上传接口。
- 可以直接双击本地 `.html` 文件运行，不需要搭建服务器，也不需要 Python 或 Node 环境。
- 所有解码、正则替换、Blob 生成和 ZIP 打包都在你自己的浏览器标签页内完成；关闭标签页即清空本次处理内容（下载到本地磁盘的结果文件除外）。

## 使用边界与注意事项

- **它负责修“文件格式”，不负责对齐音乐节拍。** 修复页不会分析音频波形，也不会自动把每句歌词对准歌声。如果要听歌打轴、做逐字卡拉 OK 效果，请配合 [EasyLRC](https://github.com/NaCl-bilibili/EasyLRC_dabao) 使用。
- **全角括号替换作用于全文。** 脚本会把文本中的 `【` `】` `［` `］` 都替换为半角 `[` `]`。如果歌词正文里专门用 `【旁白备注】` 做标记，也会被替换为 `[旁白备注]`。
- **超长毫秒直接截断而非四舍五入。** 例如 `.567` 会变成 `.56`。
- **不自动进位异常秒数。** 脚本只按正则补零和格式化数字位；如果原始标签写成 `[00:75.00]` 这类超过 59 秒的异常值，它不会自动换算成 `[01:15.00]`，请在预览区留意这类异常时间。
- 建议处理前保留原始歌词备份（或者勾选 `_fixed` 后缀导出）。

## 技术实现速览

单文件内核心模块均可直接查看源代码：

- `decodeBuffer()`：`TextDecoder('utf-8', { fatal: true })` 优先解码，捕获异常后回退 `TextDecoder('gbk')`，并单独检测字节序标记 `EF BB BF`。
- `normalizeText()`：全角括号映射为半角 → 正则匹配半角方括号内的 `分:秒[.小数]`（支持 1–3 位分钟、1–2 位秒、0–3 位小数位，全局匹配）→ 补零 / 截断百分秒 → 统计修改处数。
- `buildZip()`：纯 JS 构造 ZIP Local File Header、Central Directory 与 End of Central Directory 记录，实现 CRC32 校验，中文文件名使用 UTF-8 标志位写入。

## 许可证

本项目基于 [MIT License](LICENSE) 开源，版权归 **NaCl-bilibili** 所有。

如果你在使用过程中遇到某种特殊的非标准 LRC 写法没有被正确转换，欢迎在仓库 Issues 中贴出一小段脱敏后的原始文本（注意隐去不想公开的个人信息），我会按实际情况评估规则兼容性。
