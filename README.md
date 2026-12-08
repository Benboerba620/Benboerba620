<div align="center">

# 奔波儿r / Benbor

**零代码股票研究员，把自己每天真实使用的 AI 投研工作流开源出来。**  
**Zero-code investment researcher building practical AI research systems.**

[![公众号](https://img.shields.io/badge/公众号-奔波儿r-07C160?logo=wechat&logoColor=white)](https://mp.weixin.qq.com/s/Ygatb842ew_JeN4LdcAbZg)
[![即刻](https://img.shields.io/badge/即刻-@奔波儿r-FFE411?logoColor=black)](https://okjk.co/mTVFAE)
[![GitHub followers](https://img.shields.io/github/followers/Benboerba620?style=social)](https://github.com/Benboerba620?tab=followers)

</div>

---

我是研究员，不是程序员。做股票研究的日常就是这几件事：找 idea、收集资料、深入研究、写报告、做决策、跟踪复盘。我把这条工作流拆开，看每个环节 AI 能接多少，然后给接不好的地方写了小工具。

现在日常维护 **3 个主线项目**：先用策略看板筛公司，再用研究工作台做深研和长期沉淀，同时每天自动收一份 AI 一线信号日报。我自己每天在用，你拿去改改，大概率也能跑。

<details>
<summary>English</summary>

I'm a researcher, not a programmer. My daily job is stock research: sourcing ideas, collecting information, deep dives, writing reports, making decisions, and tracking follow-ups. I broke this workflow apart, figured out where AI can plug in at each stage, and built small tools for the gaps.

I actively maintain **3 core projects**: a visual strategy screener (`visual-stock`), a persistent AI research workspace (`ai-workspace-hub`), and a daily AI signal feed (`ai-signal`). I use them every day — clone, tweak, and they'll likely fit your workflow too.

</details>

---

## 🆕 最新主推：[策略可视化（visual-stock）](https://github.com/Benboerba620/visual-stock)

**把一套股票投资策略的「选股 → 细筛 → 买卖 → 5 年回放」画在本地网页看板上。**

[![visual-stock stars](https://img.shields.io/github/stars/Benboerba620/visual-stock?style=social)](https://github.com/Benboerba620/visual-stock)
[![Release](https://img.shields.io/github/v/release/Benboerba620/visual-stock?color=256bd6&label=版本)](https://github.com/Benboerba620/visual-stock/releases)
[![Last commit](https://img.shields.io/github/last-commit/Benboerba620/visual-stock?label=最近更新)](https://github.com/Benboerba620/visual-stock)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/Benboerba620/visual-stock/blob/main/LICENSE)

<div align="center">
  <a href="https://github.com/Benboerba620/visual-stock">
    <img src="https://raw.githubusercontent.com/Benboerba620/visual-stock/main/docs/demo.gif" width="820" alt="策略可视化 visual-stock 动态演示：一句话安装 → 350 只股票筛选漏斗 → 四象限估值地图 → 个股体检 → AI 原因卡、假设跟踪与 5 年网格回放 → 说人话改规则" />
  </a>
  <br/>
  <sub>第 1 幕为终端交互示意，其余 5 幕均为本地看板真实截图 · 点击动图查看项目详情</sub>
</div>

<br/>

- **开箱即看 350 只 A/H 股实测结果**：内置「价值回归」案例（沪深300 + 港股通50），按估值分位、排除金融地产、现金流、ROIC 四关粗筛，附带 AI「为什么便宜」原因卡和 5 年网格买卖回放。
- **免费数据，说人话改规则**：默认使用免费开源的 AKShare，不用注册、不用 API key。筛选门槛和股票池都在配置文件里，直接跟 AI 说大白话就能改，本地运行。
- **已接通研究工作台**：筛选出的信号可以直接同步进 [`ai-workspace-hub`](https://github.com/Benboerba620/ai-workspace-hub) 的「信号」页继续跟踪研究。

对你的 AI 工具（Claude Code / Codex / Cursor）发下面这句话就能装好：

```text
帮我安装 https://github.com/Benboerba620/visual-stock
```

---

## 🔧 正在持续维护的主线项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🌱 <a href="https://github.com/Benboerba620/ai-workspace-hub">ai-workspace-hub</a> · AI 研究工作台</h3>
      <p><b>把 AI 编程助手变成有长期记忆的研究系统。</b></p>
      <p>解决“对话很聪明，但明天又从头解释”的问题。把个人知识库、公司研究、假设追踪、日报、播客和<b>五页本地网页看板</b>（总览 / 信号 / 市场 / 阅读 / 设置）放进同一套结构，并已接入 <code>visual-stock</code> 策略信号。</p>
      <p>支持 Claude Code / Cursor / Codex / Cline，核心工作流零 API key。想先看设计思路，可读<a href="https://mp.weixin.qq.com/s?__biz=MzcwNTA3NjkzNQ==&mid=2247484256&idx=1&sn=8b7af107a56947b1d14b944445f19d38">公众号长文介绍</a>。</p>
      <p>
        <a href="https://github.com/Benboerba620/ai-workspace-hub"><img src="https://img.shields.io/github/stars/Benboerba620/ai-workspace-hub?style=social" alt="stars"></a>
        <a href="https://github.com/Benboerba620/ai-workspace-hub/releases"><img src="https://img.shields.io/github/v/release/Benboerba620/ai-workspace-hub?color=256bd6&label=版本" alt="release"></a>
        <a href="https://github.com/Benboerba620/ai-workspace-hub"><img src="https://img.shields.io/github/last-commit/Benboerba620/ai-workspace-hub?label=最近更新" alt="last commit"></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📡 <a href="https://github.com/Benboerba620/ai-signal">ai-signal</a> · AI 一线信号日报</h3>
      <p><b>给你的 AI Agent 订一份每天自动跑的 AI 日报。</b></p>
      <p>只追做事的人、写代码的人、下注的人，不看二手转述。中央每天自动抓取 <b>21 个一线播客频道 + 40 位人物全网访谈</b>（含可展开全文字幕）、精选 X 账号和 Anthropic / OpenAI / Google DeepMind 官方博客。</p>
      <p>你的 Agent 读取 JSON 按个人口味生成日报，看完还能针对任意一期长播客做全文精读。不需要内容 API key，大陆网络直连可用。</p>
      <p>一句话安装：<code>帮我安装 https://github.com/Benboerba620/ai-signal</code></p>
      <p>
        <a href="https://github.com/Benboerba620/ai-signal"><img src="https://img.shields.io/github/stars/Benboerba620/ai-signal?style=social" alt="stars"></a>
        <a href="https://github.com/Benboerba620/ai-signal"><img src="https://img.shields.io/github/last-commit/Benboerba620/ai-signal?label=最近更新" alt="last commit"></a>
      </p>
    </td>
  </tr>
</table>

---

## 🗂️ 早期单点工具（已整合，不再主更）

下面 3 个是 2026 年 4 月做的早期独立项目，大部分能力已经整合进 [`ai-workspace-hub`](https://github.com/Benboerba620/ai-workspace-hub)。新朋友直接用上面的 3 个主线项目即可；如果只想单独拆用某一个轻量模块，可以展开查看。

<details>
<summary>展开查看 3 个早期项目（karpathy-claude-wiki · daily-watchlist · pod2wiki）</summary>

<br/>

| 项目 | 解决什么问题 | 当前状态 | 热度 |
|---|---|---|---|
| [karpathy-claude-wiki](https://github.com/Benboerba620/karpathy-claude-wiki) | 给 LLM 读写的个人 wiki 模板：纯 Markdown + frontmatter，不用向量库和复杂 RAG | 2026-04 后稳定，不再主更，可独立使用 | [![stars](https://img.shields.io/github/stars/Benboerba620/karpathy-claude-wiki?style=social)](https://github.com/Benboerba620/karpathy-claude-wiki) |
| [daily-watchlist](https://github.com/Benboerba620/daily-watchlist) | 面向 Claude Code 的股票池日报、观察列表、假设与复盘工具 | 能力已整合进 `ai-workspace-hub` | [![stars](https://img.shields.io/github/stars/Benboerba620/daily-watchlist?style=social)](https://github.com/Benboerba620/daily-watchlist) |
| [pod2wiki](https://github.com/Benboerba620/pod2wiki) | 把 YouTube / RSS / 播客自动转成中文摘要与英文原文存档 | 能力已整合进 `ai-workspace-hub` | [![stars](https://img.shields.io/github/stars/Benboerba620/pod2wiki?style=social)](https://github.com/Benboerba620/pod2wiki) |

</details>

---

## 我关心的几件事

- **零代码 AI 工作流**：让不会写代码的人也能搭建、维护、迭代自己的 AI 系统。
- **投研过程工程化**：让资料、假设、证据、交易和复盘有据可查，而不是靠 AI 拍脑袋。
- **个人知识库给 AI 读**：知识库不只写给自己看，也要写给 AI agent 长期读写。
- **公开可复制**：相比技术多复杂，更关心普通人能不能拿下来直接跑通。

---

## 文章与交流

| 渠道 | 链接 | 主要内容 |
|---|---|---|
| 公众号「奔波儿r」 | [代表作一篇](https://mp.weixin.qq.com/s/Ygatb842ew_JeN4LdcAbZg) | 投资行业拆解、AI 投研实践、工具教程 |
| 即刻 | [@奔波儿r](https://okjk.co/mTVFAE) | 日常想法、项目更新、AI 使用观察 |
| GitHub | [Benboerba620](https://github.com/Benboerba620) | 开源工具、模板、研究工作流 |

如果这些项目对你有用，欢迎给用得上的仓库点一个 ⭐ Star、关注这个主页，或者直接提 Issue 反馈使用问题。

<sub>说明：这里的项目用于研究流程、策略方法演示和知识管理，不构成任何投资建议。Profile picture is my cat 豆包 — chief approver.</sub>
