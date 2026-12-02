<p align="center">
  <img src="assets/readme-banner.webp" alt="MN Pet：桌宠、专注计时和学习热力图" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="非商业许可" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/MN-Pet/releases/latest"><img alt="正式版 1.0.3" src="https://img.shields.io/badge/release-v1.0.3-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.5.0+" src="https://img.shields.io/badge/MarginNote-4.5.0%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<h1 align="center">MN Pet</h1>

**MN Pet** 是一个 MarginNote 独立桌宠插件。在学习窗口里可以放一只可拖动的桌宠、开始专注计时，并查看每个科目的学习时长和连续专注记录。

## ✨ 功能

| 功能 | 说明 |
| --- | --- |
| **自定义桌宠** | 可切换桌宠、导入并裁剪图片，或导入 `.mnpet` 动作包。支持拖动和点击互动。 |
| **随专注状态变化** | 动作包会按待机、专注、休息和拖动状态播放相应动作。缺少对应动作时播放待机动作。 |
| **气泡与事件倒计时** | 点桌宠查看计时状态和自定义事件还剩几天。点右上角三横线打开计时面板。 |
| **三种计时** | 支持倒计时、番茄钟和正计时。可按科目记录，并设置常用预设。 |
| **专注统计** | 按今日、近 7 天或近 30 天查看学习时长、科目分布和连续专注热力图。宽屏最多显示 53 周，窄屏优先显示最近的日期。 |

## 🚀 安装

1. 使用 **MarginNote 4.5.0 或以上**，在扩展设置开启「允许未认证的扩展」。
2. 从 [GitHub Releases](https://github.com/642827083/MN-Pet/releases/latest) 下载最新的 **.mnaddon**，用 MarginNote 打开并按提示安装。
3. 打开学习窗口，点击插件栏的 **MN Pet** 打开设置。

## 🧭 用法速查

| 我要做什么 | 在哪里操作 |
| --- | --- |
| **更换或导入桌宠** | 在设置的「桌宠」页选择角色，或导入图片与 `.mnpet` 动作包。 |
| **开始专注** | 点桌宠右上角的三横线，选择倒计时、番茄钟或正计时，选好科目后开始。 |
| **设置一个重要日期** | 在「计时」页底部设置事件和日期，再点桌宠查看倒计时。 |
| **查看学习记录** | 打开「统计」页，切换时间范围或图表类型，查看科目时长和连续专注热力图。 |

## 🔒 数据与限制

- 桌宠文件、计时和统计保存在本机 MarginNote 文稿目录的 `MN-Pet` 文件夹。
- 收起气泡、隐藏桌宠或关闭面板后，计时继续按实际时间计算。后台提醒可能延迟，返回前台后会校正。

## 🛠 开发

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

开发构建生成 `MN Pet Test.mnaddon`。正式构建生成 `MN Pet-v<版本号>.mnaddon`，同名包已存在时停止构建。触控、文件选择和窗口行为仍需在 MarginNote 真机验证。

复用资源的许可及来源见 [气泡素材](assets/pet-bubble/SOURCE.md)、[角色资源](assets/pet/SOURCE.md) 和 [顶栏图标](assets/toolbar/SOURCE.md)。

## 🙏 致谢

- [mn-docs](https://mn-docs.museday.top)——社区维护的 MarginNote 插件 API 文档。
- MarginNote 团队与 [MarginNote 中文社区](https://bbs.marginnote.com.cn)。

## 📄 许可

[非商业许可](LICENSE) © 2026 [乔木Joe](https://github.com/642827083)。
