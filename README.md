<div align="center">

# Moyu HSR Toolkit

**《崩坏：星穹铁道》国服 · 免费游戏增强工具箱**

⚠️ **仅支持中国大陆服务器（国服）客户端 · 国际服 / 韩服 / 日服 / 其他任何服均不可用** ⚠️

**本工具完全免费！如果你是花钱买到的，你就是被骗了——请立即到 [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) 反馈或联系作者**

[![版本](https://img.shields.io/badge/版本-v1.0-blue)](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases)
[![适配](https://img.shields.io/badge/适配-4.7.0%20国服-red)](#-重要仅支持国服必读)
[![平台](https://img.shields.io/badge/平台-Windows%20x64-informational)](#-安装步骤)
[![价格](https://img.shields.io/badge/价格-完全免费-success)](#-声明)
[![更新](https://img.shields.io/badge/更新-长期更新-orange)](#-关于更新)

</div>

---

## 🚨 重要：仅支持国服（必读）

- 本工具**只适配中国大陆服务器（国服）的 4.7.0 客户端**
- **国际服（Global）、韩服、日服、港澳台服以及任何其他服务器均无法使用**，强行使用不会有任何效果，请不要尝试，也不要来提 Issue 问"能不能支持国际服"
- **为什么只做国服？** 作者精力有限——逆向适配加上每次游戏版本更新的工作量非常大，只能专注保证国服的适配质量和更新速度，实在没有余力同时维护多个服务器版本，望理解
- 游戏版本更新后旧版会失效，适配更新只在本仓库 [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) 发布

## 📅 关于更新

- **不出意外的话，本工具会长期更新**——游戏每个大版本都会尽量跟进适配
- 版本适配需要时间（重新定位 + 回归测试），游戏刚更新后的几天请耐心等待，不要催更
- 更新只发在本仓库 Releases，**任何其他渠道的"更新版"都与作者无关，极可能是盗卖或捆绑**，认准 [Releases 页面](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases)

## 📖 简介

Moyu HSR Toolkit 是一个开箱即用的星穹铁道增强工具箱：双击启动器自动注入，游戏内按 `INSERT` 呼出双栏悬浮菜单，无需任何配置。核心能力包括 **宝箱透视 / 分类 ESP、宝箱与坐标传送、灵魂模式自由飞行、NPC 聚集引爆与开火车玩法、UID 本地显示修改、全局加速** 等。

所有功能都通过游戏内菜单操作，**不联网、不收集任何数据、不含任何上传逻辑**。

## 📸 演示

| 游戏内面板（INSERT 呼出） | 宝箱透视 & NPC 开火车 |
|:---:|:---:|
| ![游戏内面板](panel_esp.jpg) | ![宝箱透视与开火车](chest_train.jpg) |

![灵魂模式高空视角](flight_view.png)

## 🐛 已知问题

- **灵魂模式**：按 W 前进时视角偶尔会莫名其妙向上抬起——已知 bug，后续版本修复；不影响其他功能，遇到时切一下视角/重新进入灵魂模式即可缓解

## ✨ 功能详解

### 透视（ESP）
- **宝箱透视**：金色方框 + 宝箱名字 + 实时距离，穿墙可见，远景也显示；换图自动重新匹配楼层，无需重启
- **已拾取过滤**：走到宝箱 15 米内（判定为已拾取）方框自动消失，不再挡视野
- **分类开关**：宝箱 / 怪物 / 人机·NPC / 其他实体 / 无名实体 / 道具 六类独立开关
- **显示范围**：滑条调节 10–500 米，超出范围的实体自动隐藏
- **天线开关**：在实体位置画竖直天线线，方便远距离定位
- **清除记录**：一键清空"已开宝箱"记忆（等价于删除 `opened_pos.cfg`）

### 传送（TELEPORT）
- **坐标传送**：面板 X / Y / Z 三行逐项输入——回车确认、Tab 切换下一项、↑↓ 每次±1、Esc 取消；也可以点"输入坐标"行直接粘贴 `x y z` 一次传送
- **持续瞬移**：按住 ↑↓←→ 平滑飞行移动，PgUp / PgDn 升降，速度面板可调
- **宝箱传送**：一键传到最近的宝箱（左键传送，右键切换下一个目标）
- **传送保护**：进图瞬间点传送会自动等场景加载完成再执行；换图 / 换角色后自动重新锁定，无需重启

### 灵魂模式（SPIRIT）
- WASD 自由飞行、Space 上升、Ctrl 下降、Shift 冲刺
- 鼠标转向，灵敏度面板滑条调节（不用记快捷键）
- 战斗内自动处理游戏光标，转向不与游戏冲突

### 场景玩法（SCENE）
- **模型大小**：拖滑条改变自己的角色模型大小（0.2x–4.0x，默认 1.00x），变大变小随便玩
- **聚集引爆**：把附近的 NPC 吸聚成一堆，聚到一定数量后"引爆"，NPC 四散炸开
- **开火车**：让 NPC 排队跟在你角色身后，像开火车一样带队走
- 注：部分地图 NPC 数据未加载时会没效果，属正常现象（见 FAQ）

### 改号（SPOOF）
- 面板"假 UID"行输入纯数字，**按回车即改**，头像处 UID 立即变化
- **只改本机内存里的显示**，重启游戏自动还原，不触碰任何服务器数据
- 首次改号需要后台扫描全内存（几秒），同一游戏会话内再改是秒改

### 世界（WORLD）/ 画面（VIEW）
- **全局加速**：调整游戏整体速度——跑图、战斗、动作节奏整体变快或变慢，刷体力/日常党福音
  - `↑` / `↓` 随时调整（长按连调），设置自动记忆，下次启动不用重调
  - 面板 WORLD 组滑条可视化调节，`小键盘 1` 一键切预设速度，`小键盘 2` 重载 `speed.txt` 自定义配置
- **敌人不动**：场景内敌人停止行动
- **防虚化**（默认开启）、隐藏 UI、帧率解锁、FOV 调节

## 📥 安装步骤

1. **完全关闭游戏**（托盘里也不能有）
2. 从 [Releases](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/releases) 下载 `Moyu_HSR_v1.zip` 并解压
3. 把 `HSR工具箱.exe` 放在任意位置（桌面就行）
4. 双击运行 → 弹出文件选择框 → 选择游戏目录下的 `StarRail.exe`
   （例如 `D:\miHoYo Launcher\games\Star Rail Game\StarRail.exe`）
5. 工具箱自动把所需文件释放到游戏目录并记住路径，**以后每次双击直接启动**

**启动流程**：双击工具箱 → 游戏自动打开 → 自动注入 → 游戏内按 `INSERT` 打开菜单（默认隐藏，不挡鼠标）。

> 菜单操作：INSERT / Home 显隐 · 点击切换 · 拖动滑条 · 点组名折叠展开

## ⌨️ 快捷键（小键盘，需开启 NumLock）

| 键 | 功能 | 键 | 功能 |
|---|---|---|---|
| `1` | 速度预设 | `6` | 全部关闭 |
| `2` | 重载 speed.txt | `7` | 隐藏 UI |
| `3` | 防虚化 | `8` | 解锁帧率 |
| `4` | 敌人不动 | `9` | 标记最近宝箱 |
| `5` | FOV | `*` | 隐藏最近的框 |
| `F7` | 回安全点 | `-` | 道具过滤 |
| `F9` | 脱困（落到最近物件） | `↑` / `↓` | 全局速度（长按连调） |

## ❓ 常见问题（FAQ）

<details>
<summary><b>杀毒软件报毒 / 文件被删？</b></summary>

注入器类工具会被 Windows Defender 等**误报**（特征识别为 HackTool），这是所有此类工具的通病。请把工具所在目录加入杀软白名单或暂时退出实时防护。本工具不联网、不上传任何数据，介意者请勿使用。
</details>

<details>
<summary><b>宝箱没有框？</b></summary>

先在当前楼层走几步，让工具收集场景信息。游戏目录日志 `hsr_log.txt` 出现 `floor locked` 即匹配成功。
</details>

<details>
<summary><b>改 UID 没反应 / 很慢？</b></summary>

**首次**改号需要后台扫描全内存（几秒钟），不是失败——等一下再打开 UID 界面查看。同一游戏会话内第二次改起就是秒改。另外注意：改的是**本机显示**，重启游戏自动还原。
</details>

<details>
<summary><b>NPC 聚集 / 开火车没效果？</b></summary>

部分地图 NPC 数据未加载或识别未收敛时会无效。换图后走动几步等人物识别收敛，再使用。
</details>

<details>
<summary><b>传送 / 透视锁不到人？</b></summary>

走两步即可。人物识别采用"名字精确匹配 + 走动验证"，检测到面板锁错时走动会自动纠正，不会传到 NPC 身上。
</details>

<details>
<summary><b>菜单打不开 / 面板不见了？</b></summary>

再按一次 `INSERT`（内置强制唤出救援逻辑）。仍不行：换全屏 / 无边框窗口模式试试，并把 `hsr_log.txt`、`toolkit_trace.txt` 发到 Issues。
</details>

<details>
<summary><b>能用国际服吗？</b></summary>

不能。**仅支持国服 4.7.0**。作者精力有限，只维护国服适配，国际服 / 其他服务器没有支持计划。
</details>

<details>
<summary><b>游戏更新后失效了？</b></summary>

正常现象。版本适配需要重新定位和测试，一般几天内更新，关注 Release 即可。
</details>

<details>
<summary><b>会不会封号？</b></summary>

修改器类工具有账号风险，任何人都无法保证 100% 安全，请想清楚再用。建议不要在直播 / 录像中暴露工具界面。
</details>

<details>
<summary><b>遇到 bug 怎么反馈？</b></summary>

到 [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) 新建主题，附上游戏目录里的 `hsr_log.txt` 和 `toolkit_trace.txt` 两个文件，并写清楚：做了什么操作、预期是什么、实际是什么。
</details>

## 🛠️ 故障排查速查

| 现象 | 先做什么 |
|---|---|
| 双击没反应 | 杀软是不是把 exe 删了/隔离了，先看隔离区 |
| 游戏没被启动 | 重新双击并重新选择一次 StarRail.exe 路径 |
| 注入失败 | 确认游戏已完全关闭后重新运行工具箱 |
| 功能全部无效 | 游戏是否更新了？确认版本为 4.7.0 国服 |
| 面板显示异常 | 按 INSERT 重新呼出；仍有问题带上日志提 Issue |

## ⚠️ 声明

- **本工具完全免费，禁止以任何形式二次贩卖！** 如果你是花钱买到的，你就是被骗了，请立即到 [Issues](https://github.com/MoyuLoveFirefly/MoyuHSR-Toolkit/issues) 反馈或联系作者。
- 本工具仅供学习交流与技术研究所用，因使用本工具产生的一切后果由使用者自行承担。
- 本工具与 miHoYo / HoYoverse 无任何关联，不是官方产品。
- **仅支持国服客户端**，不支持国际服及任何其他服务器。
- 修改器类工具有账号风险；请勿在直播 / 录像中暴露工具界面。
- 转载请注明作者：**漠郁（[MoyuLoveFirefly](https://github.com/MoyuLoveFirefly)）**。

---

<div align="center">

English version: [README_EN.md](README_EN.md)

**漠郁 · MoyuLoveFirefly · [github.com/MoyuLoveFirefly](https://github.com/MoyuLoveFirefly)**

</div>
