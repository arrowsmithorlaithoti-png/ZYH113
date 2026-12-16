# 分镜助手 / Storyboard Assistant

> 仓库：`storyboard-assistant-zyh` · 作者：zyh · 一个面向编剧与短视频创作者的 WorkBuddy 插件

把剧本大纲、完整剧本或一段对话，直接拆成一份**可拍摄的分镜表**。逐镜输出镜号、时长（秒）、景别、运镜方向与画面内容，表末给出可核算的总时长与镜头数。

面向编剧与短视频创作者：省去逐条手动标注景别、运镜、时长的重复劳动。套路写在可编辑的 `storyboard-style.md` 里，用得越久越贴合你的习惯。

这是一个 [WorkBuddy](https://www.workbuddy.cn/) 插件（Agent Plugins 1.0.0 规范），**不含连接器、命令行工具，不依赖任何外部 API、网络服务或授权**。

## 它能做什么

你只需要像平时说话一样提需求并粘贴文本：

- 「把这个大纲拆成分镜表」+ 粘贴大纲
- 「按我的习惯出分镜，每个镜头标清几秒、怎么推怎么拉」
- 「这段对话拆成镜头，台词长的镜头给 6 秒」

它会按叙事节奏拆镜，输出固定格式的 Markdown 表格：

| 镜号 | 时长(秒) | 景别 | 运镜 | 画面内容 |
| --- | --- | --- | --- | --- |
| 1 | 3 | 远景 | 固定机位拍暴雨中的公司玻璃门，画面无位移 | 暴雨夜，公司玻璃门外雨幕倾泻…… |

表格末尾附 `总时长 XX 秒 / 共 XX 个镜头`。

需要时还可以追加台词/旁白、音效、备注列。

## 安装

### 方式一：作为插件安装（WorkBuddy）

1. 克隆本仓库：

   ```bash
   git clone https://github.com/zyh6684-svg/storyboard-assistant-zyh.git
   ```

2. 把 `storyboard-assistant-zyh` 整个目录放到 WorkBuddy 本地插件市场目录：

   ```
   ~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/storyboard-assistant-zyh/
   ```

3. 在 WorkBuddy 中从本地市场 `workbuddy-plugins-local` 安装并启用「分镜助手」。

### 方式二：只装技能

把 `skills/storyboard-assistant/` 整个目录复制到 `~/.workbuddy/skills/` 下即可，技能会被自动加载。

## 目录结构

```
storyboard-assistant-zyh/
├── .workbuddy-plugin/plugin.json         插件清单
├── skills/storyboard-assistant/
│   ├── SKILL.md                          技能定义（触发时机与生成规则）
│   └── storyboard-style.md               可编辑的分镜习惯模板
├── ai.workbuddy/assets/icon.svg          插件图标
├── README.md
└── LICENSE
```

## 自定义你的分镜习惯

`skills/storyboard-assistant/storyboard-style.md` 是习惯的唯一来源，包含：

1. **景别偏好与切换节奏**：远景 → 全景 → 中景 → 近景 → 特写的常用顺序
2. **运镜词表及适用场景**：固定、推、拉、摇、移、跟、升、降、环绕、手持
3. **单镜头时长规则**：默认 2–8 秒，对话按台词字数估算，动作按复杂度估算
4. **转场与节奏习惯**
5. **用户自定义补充区**：确认过的偏好会沉淀在这里

你可以直接编辑这个文件，也可以在对话中提要求（例如「我习惯开场都用航拍」「推镜不要超过 3 秒」）。助手会先确认，再把规则写回模板，下次直接沿用。

## 设计原则

- 不遗漏关键情节，不编造剧本里没有的人物、动作、场景或台词
- 运镜必须写清方向与起止，禁止只写「推」「拉」一个字
- 画面内容写成可拍摄的描述：主体 + 动作 + 环境，不写抽象感受
- 时长必须是具体数字，全片总时长可逐镜相加核算

## License

[MIT](LICENSE)
