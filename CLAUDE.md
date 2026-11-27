# ARAM Academy（Aram-hero）

英雄联盟「海克斯大乱斗（ARAM: Mayhem）」的参考网站。玩家在游戏里刷到三个海克斯不知道选哪个时，打开网站查：开局前看这个英雄的最优符文搭配和出装，游戏中填入实际拿到的符文，网站评估这套能不能爽玩。套路内容由项目作者整理各路大神的玩法。

项目作者叫「帅哥李」，有 HTML/CSS 基础，正在学 React / Next.js。解释和操作步骤要一步一步说清楚，用中文。

## 技术栈

- Next.js（App Router），**不用 TypeScript**，代码在 `src/` 里
- Tailwind CSS
- next-intl 做多语言，路由是 `/[locale]/...`
- 语言：中文（`zh`）和英文（`en`）。西班牙文（`es`）**不再维护，以后会删掉**，新代码不用写西班牙文
- 代码托管在 GitHub：`Brucie730/Aram-hero`

## 常用命令

```
npm run dev                 # 本地运行，打开 localhost:3000
node check-icons.mjs        # 检查每个符文最后能不能显示图标，生成 icon-report.md
node download-icons.mjs     # 把符文图标从 CDragon 下载到本地
node rename-icons.mjs       # 把从 Wiki 下载的形状图标改成网站要的文件名
node fetch-champions.mjs    # 更新英雄资料 data/champions.json
node fetch-items.mjs        # 更新装备资料 data/items.json 和装备图标
```

每完成一个小功能就提交一次：

```
git add .
git commit -m "这次改了什么"
git push
```

## 目录结构

```
data/
  augments.json        符文：id、稀有度、三语名字和描述、图标、形状、特殊限制
  augment-tags.json    符文效果标签、万金油、需要的装备（套路评估用）
  augment-rules.json   拿到某个符文后的出装调整规则（比如命运之武器）
  champions.json       英雄：三语名字、头像、近战/远程
  items.json           装备：中英文名、价格、合成材料、图标
  combos.json          套路：英雄、成型关键符文、按稀有度的推荐符文、出装、玩法要点
public/
  augment-icons/       符文图标（全部本地化）
  item-icons/          装备图标
src/
  app/[locale]/augments/page.js   符文查询页
  app/[locale]/combos/page.js     套路推荐页
  components/AugmentIcon.js       符文图标组件（多层兜底，最后显示灰色方块）
messages/              next-intl 翻译文件
```

## 数据规则

### 符文 augments.json
- `id` 用英文小写加连字符（kebab-case），比如 `back-to-basics`
- 稀有度只有 `silver`、`gold`、`prismatic`
- 已停用的符文保留在数据里，标 `"disabled": true`，页面不显示
- 已经从游戏移除的符文直接删掉（比如 Guilty Pleasure、Yowch, My Coins!）
- 五杀系列（Pentakill: DOOM / HEAVY / POWER / THRASH）不放进项目
- 特殊限制字段：
  - `requires`：要先有某个符文才会刷出（闪光弹需要闪现向前）
  - `rangedOnly`：只有远程英雄能拿（亮出你的剑）
  - `maxPerTeam`：每队最多几人能刷到（大地苏醒是 2）
  - `maps`：只在某张地图出现（过量延伸者只在屠夫之桥）
  - `excludeChampions`：某些英雄刷不到（回归基本功排除 nidalee、elise、jayce，因为它们的大招是变身）
- 图标：`iconLocal`（本地图）→ `icon`（自己的 CDragon 图）→ `iconAlt`（同形状同颜色的替身图）→ 灰色方块
- `shape` 是图标中心的形状，同形状同稀有度的符文可以共用图标

### 套路 combos.json
- 一个英雄可以有多个套路，`priority` 小的是首选
- `keyAugments`：成型关键，拿到其中一个就算成型
- `picks`：按 `prismatic` / `gold` / `silver` 分开列推荐符文，因为每轮刷出来的稀有度是固定的
- `items`：出装顺序，写装备的中英文名，页面按名字对上 `items.json` 拿图标
- `damage`：`ap` 或 `ad`，出装调整规则会用到
- `profile`：套路方向的标签（跟 augment-tags.json 的标签对应），评估「方向一致」用
- `source`：内容来源

## 内容规则

- **图标只用 Community Dragon（raw.communitydragon.org）**，这是版权方面定下的规矩。CDragon 上没有的 Mayhem 专属图标，从 LoL Wiki 下载后放到 `public/augment-icons/`
- 图标全部存到本地，网站运行时不临时去 CDragon 拿图（同时加载两百多张会有请求失败）
- **符文描述必须自己改写**，三种语言都不能照搬 Wiki 原文
- 中文叫法以作者为准，比如：「亮出你的剑」（不是「亮剑」）、「珠光护手」、「虚幻武器」、「罪恶快感！」和「罪恶快感」是两个不同的符文
- 别人网站的胜率、选取率数据不要直接搬到我们页面上，只能用来辅助判断
- 实战经验以作者为准。AI 对符文的理解来自文字描述，没有实际玩过，拿不准的要问

## 游戏规则（作者纠正过的）

- 闪现不是必带的
- 虚弱没有被禁用
- 选海克斯从开局就开始，不是 1 级
- 选海克斯的等级节点是 3 / 7 / 11 / 15
- BONK!（邦！）、Terror（惊惧）、Flow of Spirit（灵魂乐流）都是金色
- 命运之武器：加的属性平均分给装备上每一项，所以第一件传说装备要选「穿透 + 攻击」两属性的装备
  - 物理打脆皮：蛇牙；战士：无穷饥渴（Endless Hunger，韧性不吃加成，只涨攻击力和吸血）；打坦克：多米尼克领主的致意
  - 法术打脆皮：影焰；打坦克：虚空之杖
- 升级类符文（比如升级：耀光）只要出装里有用那件装备合成的就有效，比如黄昏与黎明是耀光合成的

## 写代码的习惯

- 页面用 `'use client'` 的客户端组件
- 注释用中文，写清楚「为什么」，方便作者看懂
- 新的数据处理先写脚本，在作者电脑上运行，跑完要有清楚的中文提示（成功多少、失败哪些）
- 改数据前先校验：重复 id、字段缺失、中文名是否对得上
- 改完一个功能就提醒作者 `git add / commit / push`
- 待整理：套路页的界面文字现在直接写在页面里，以后删西班牙文时，统一挪进 `messages/` 的翻译文件
