# 数学闯关小勇士 · 一年级加减乘除

> 面向小学一年级的分关卡数学练习游戏。单文件、零依赖、可离线，手机、平板和电脑都能直接玩。

![HTML5](https://img.shields.io/badge/HTML5-single--file-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/dependencies-0-2FBF8F)
![License](https://img.shields.io/badge/license-MIT-blue)

## 预览

<table>
  <tr>
    <td align="center"><img src="docs/preview-home.png" width="220" alt="首页"><br><sub>首页与学习进度</sub></td>
    <td align="center"><img src="docs/preview-map.png" width="220" alt="闯关地图"><br><sub>关卡地图与解锁</sub></td>
    <td align="center"><img src="docs/preview-quiz.png" width="220" alt="答题界面"><br><sub>答题与大按钮</sub></td>
    <td align="center"><img src="docs/preview-result.png" width="220" alt="结算页"><br><sub>星级结算</sub></td>
  </tr>
</table>

## 项目简介

一款给一年级小朋友独立使用的数学闯关游戏。题目按认知顺序从 10 以内加减法逐步过渡到 20 以内进退位、连加连减、比大小、乘法意义与除法启蒙，共 13 个关卡、84 道题。

设计上刻意避开了计时、排名和失败惩罚：答错会给出方法提示，还允许重试一次；单关 5～8 题，几分钟就能完成，适合每天练一小段。

## 功能特性

- **13 个递进关卡**：从 10 以内加减到乘除法启蒙，难度和题量逐级上升。
- **明确关卡目标**：每关开始前说明本关要学会什么、共几道题、怎样拿星。
- **即时反馈**：答对加分、播放音效、星星动画；答错轻微抖动并给出提示。
- **两级提示**：第一次答错只给方法引导，第二次答错才展示完整解法与答案。
- **重试机制**：每道题有一次重试机会，重试答对仍可得分，但少于一次答对。
- **星星与积分**：全对 3 星、错 1～2 题 2 星、其余 1 星；首次答对 +10 分，重试答对 +5 分。
- **关卡解锁**：完成当前关自动解锁下一关，星星取历史最好成绩。
- **复习小站**：通关任意一关后开放，从已学关卡随机抽 8 题混合练习。
- **随机出题与防重复**：每局重新随机题目和选项顺序，局内去重，跨局记录最近 90 题尽量避免重复。
- **进度自动保存**：关卡、星星、积分和解锁状态保存在浏览器本地，关闭后再打开可继续。
- **儿童友好**：大按钮、少文字、无广告、无内购、无网络请求，适配 375px 起的屏幕。

## 关卡设计

| 阶段 | 关卡 | 内容 | 题量 |
| --- | --- | --- | --- |
| 10 以内 | 1–3 | 加法、减法、加减混合 | 5 / 5 / 6 |
| 20 以内 | 4–7 | 不进位加法、不退位减法、进位加法（凑十法）、退位减法（破十法） | 各 6 |
| 综合运用 | 8–9 | 连加连减、比大小与填数 | 各 7 |
| 乘除启蒙 | 10–12 | 乘法的意义、2～5 的乘法口诀、平均分与除法 | 各 7 |
| 综合挑战 | 13 | 全部知识点混合 | 8 |

所有题目均控制在一年级范围内：加减法不超过 20，乘法限定 2～5 的口诀，除法只做能用口诀求商的整数平均分。

## 快速开始

### 方式一：直接打开

下载或克隆本仓库，双击 `index.html` 即可。无需安装、无需构建、无需联网。

### 方式二：本地服务器

```bash
# 在仓库根目录执行
python -m http.server 8000
# 然后访问 http://localhost:8000
```

### 方式三：发布到 GitHub Pages

1. 把本目录作为仓库根目录推送到 GitHub。
2. 进入仓库 **Settings → Pages**。
3. **Source** 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`。
4. 保存后访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 项目结构

```text
.
├── index.html              # 游戏本体：HTML + CSS + JavaScript
├── docs/
│   ├── preview-home.png    # README 预览图
│   ├── preview-map.png
│   ├── preview-quiz.png
│   └── preview-result.png
├── LICENSE                 # MIT 许可证
└── README.md
```

整个游戏只有 `index.html` 一个文件，没有构建步骤，也没有第三方依赖。

## 难度配置

难度相关的参数集中在 `index.html` 的三处，修改后刷新页面即可生效。

### 1. 全局规则：`RULES`

搜索 `const RULES` 可以找到：

```js
const RULES = {
  extraPerLevel: 0,   // 每关额外题数
  reviewCount: 8,     // 复习小站题量
  scoreFirstTry: 10,  // 一次答对得分
  scoreRetry: 5,      // 重试后答对得分
  retryChances: 1,    // 答错后可重试次数
  starsForThree: 0,   // 拿 3 星允许的错题数
  starsForTwo: 2      // 拿 2 星允许的错题数
};
```

### 2. 单关题量：`LEVELS`

每关的 `count` 字段控制基础题量，实际题量为 `count + RULES.extraPerLevel`。

### 3. 题目数值范围：各关生成函数

`genAdd10`、`genCarryAdd`、`genBorrowSub`、`genTableMul`、`genDivIntro` 等函数分别控制每类题的取值范围。例如把进位加法从 18 以内调整到 20 以内：

```js
do { a = rnd(2, 9); b = rnd(2, 9); } while (a + b <= 10 || a + b > 18);
// 改为
do { a = rnd(2, 9); b = rnd(2, 9); } while (a + b <= 11 || a + b > 20);
```

新增关卡时，编写一个返回题目的生成函数，并在 `LEVELS` 中追加一行即可；解锁逻辑会按关卡总数自动适配。

## 数据存储与隐私

- 学习进度保存在浏览器 `localStorage`，键名为 `mathquest_g1_v1`。
- 数据仅存在本机浏览器中，不会上传到任何服务器。
- 页面不发起网络请求，不引入统计、广告或第三方脚本。
- 清除浏览器数据或更换浏览器后，进度会重新开始；游戏内提供「重置学习进度」。

## 浏览器兼容性

支持所有现代浏览器的最新版本：

- Chrome / Edge（Windows、macOS、Android）
- Safari（macOS、iOS / iPadOS）
- Firefox

已在 Chrome 中验证 375×667、390×844、430×860、768×900 等尺寸下的布局与交互。

## 开发说明

- 纯原生 HTML / CSS / JavaScript，无框架、无打包工具。
- 题目生成、答题流程、结算与存档逻辑都在 `index.html` 底部的 `<script>` 中。
- 页面暴露了一个只读调试入口 `window.MathQuest`，可在控制台查看关卡表、当前配置和运行状态，便于扩展关卡或做自动化测试。
- 音效由 Web Audio API 实时合成，首次点击后启用，右上角可随时静音。

## 已知限制

- 进度只存在当前浏览器，暂不支持账号登录和多设备同步。
- 没有错题本和历史答题记录。
- 题目为文字与简单图形，暂未提供语音读题。

## 后续计划

- [ ] 错题本与针对性练习
- [ ] 语音读题，方便识字量不足的孩子
- [ ] 家长端学习报告
- [ ] 更多题型：看图列式、单位换算启蒙

## 贡献

欢迎通过 Issue 反馈问题或建议，也欢迎提交 PR 增加新题型、优化提示文案或补充更多年级内容。

## 许可证

本项目采用 MIT License 开源，可自由用于学习、教学和二次开发。完整条款见 [LICENSE](LICENSE)。
