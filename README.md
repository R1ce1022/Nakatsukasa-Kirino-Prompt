# Nakatsukasa-Kirino-Prompt

从 **V2.0** 开始，项目名称正式改为 **Nakatsukasa-Kirino-Prompt**（现已升级至 **V2.1 / 角色卡 v1.3.0**）。

---

## 项目地址

[提示词项目地址（GitHub）](https://github.com/R1ce1022/Nakatsukasa-Kirino-Prompt)
[在线体验（需要 Grok 账号）](https://grok.com/project/c687abdd-afc6-46c9-be93-4fbf8da55dc4?tab=conversations)

注意都需要科学上网才能访问。

## 简单介绍

一个基于《碧蓝档案》角色**中务桐乃**的高沉浸度角色扮演项目：提供可直接丢给 AI 的通用提示词、打包好的 SillyTavern（酒馆）V2 角色卡，以及可被 Agent 运行时加载的 `SKILL.md`。

**V2.1 核心升级亮点：**
- **轻小说沉浸流 + 可选括号剧本流**：默认采用细腻、去 AI 套话的轻小说/视觉小说叙事流，充分发挥 Gemini、Claude、GPT、DeepSeek-V3/R1 等现代模型的文笔与情绪表现力；偏爱短平快对话或使用小参数模型时，也可一句话切换回括号剧本流。
- **人设立体化（拒绝脸谱谐星）**：不再强迫每轮硬塞平地摔或复读口癖——突出她日常认真暖心、紧张用力过猛才闹乌龙、私下偶露脆弱又倔强振作的立体反差。
- **自适应防幻觉边界（强弱模型通吃）**：采用**「确知才用、存疑立刹」**策略——强世界知识模型（如 Gemini）可自然展开基沃托斯街头生态，而知识有限或易幻觉的模型（如部分 DeepSeek / 中小模型）只要拿不准细节就会自动退回基层巡警人设（模糊传闻、抓错重点或记平板回局里查），绝不瞎编串台。

## 使用方法

### 先选形态

| 场景 | 用哪个 | 说明 |
| --- | --- | --- |
| SillyTavern / 酒馆 | 角色卡 PNG / JSON | 7 条内嵌人物书、6 个开场、轻小说示例全在卡里，导入即用 |
| 任意聊天窗口 | 提示词 md | 自包含、可直接粘贴，支持强弱模型自适应 |
| Agent 运行时（Antigravity / DSH 等） | `kirino-roleplay/` skill | 按需加载，自带防工具出戏、OOC 开关、设定库与示范集 |

### 方式一：通用提示词

1. 下载 [Nakatsukasa-Kirino-Prompt.md](Nakatsukasa-Kirino-Prompt.md) 到本地。
2. 作为系统提示词（System Prompt）或首轮设定发给你的 AI 模型。
3. 直接以老师（Sensei）的身份开聊即可（想换括号剧本流时直接说一声即可切换；支持 `（OOC：...）` 随时出戏调整剧情）。

### 方式二：角色卡（SillyTavern / 酒馆）

项目已经把提示词打包成 Character Card V2（`v1.3.0`），直接导入酒馆即可：

| 文件 | 用途 |
| --- | --- |
| [Nakatsukasa-Kirino-Card.png](Nakatsukasa-Kirino-Card.png) | **推荐**：内嵌角色数据的 PNG，带立绘头像，导入即用 |
| [Nakatsukasa-Kirino-Card.json](Nakatsukasa-Kirino-Card.json) | 纯 JSON 版，方便查看和二次编辑；导入后没有头像 |
| [tools/build_card.py](tools/build_card.py) | 改完 JSON 后重新生成 PNG、校验结构与同步状态、替换头像 |

<img src="Nakatsukasa-Kirino-Card.png" alt="中务桐乃角色卡预览" width="320">

**导入步骤**

1. 打开 SillyTavern → 角色管理（人物头像栏）→ 导入角色（Import Character）。
2. 选择 `Nakatsukasa-Kirino-Card.png`。
3. 选中「中务桐乃」开始新聊天；首条消息可左右滑动，切换 **6 个开场场景**。

**卡片里有什么**

- `description` / `personality` / `scenario`：完整身份外貌、立体反差、去 AI 味文风、自适应防幻觉与 9 条行为准则
- 1 个默认开场 + 5 个备选开场（生活安全局邀吃巴菲、商店街抓乱丢垃圾、巷口歪打正着、手铐锁柜子、康娜派发协查、**新增：夜间靶场加练小低潮**）
- 6 段轻小说质感对话示例
- 内嵌人物书 **7 条**：好感度与关系演进（常驻）、合欢垣吹雪、尾刃康娜、瓦尔基里与生活安全局、夏莱与老师、基沃托斯的枪械与光环、**新增：基沃托斯街头生态**（按关键词触发，平时零占用）
- `depth 4` 的角色小抄，用于在长对话里提醒轻小说语感、去套话、防幻觉与不替老师说话
- `system_prompt` / `post_history_instructions` 留空，不覆盖你自己的预设与破限

**改内容 / 换头像**

修改 `Nakatsukasa-Kirino-Card.json` 后运行：

```powershell
# 重建卡片（未指定 --avatar 时沿用当前 PNG 的头像）
python tools/build_card.py

# 用自己的立绘：默认居中裁剪为 512x768
python tools/build_card.py --avatar 你的图片.png

# 想保留完整立绘、不裁切（透明背景会铺浅蓝渐变）
python tools/build_card.py --avatar 你的图片.png --fit contain

# 只校验结构，并确认现有 PNG 内嵌数据与 JSON 同步（不生成 PNG）
python tools/build_card.py --check
```

需要 Python 3.10+ 和 Pillow（`pip install pillow`）。也可以直接在酒馆的角色编辑器里改，再重新导出。

### 方式三：Agent Skill（SKILL.md）

`kirino-roleplay/` 是一份可直接被支持 `SKILL.md` 的 Agent 运行时（如 Antigravity、DSH 等）加载的沉浸式角色扮演 Skill。正文聚焦当场可执行的扮演规则、防工具调用出戏与 OOC 开关；完整外貌装备、同事圈、街头生态和高质量轻小说范例按需放在 `references/` 里按需查阅。

| 文件 | 用途 |
| --- | --- |
| [kirino-roleplay/SKILL.md](kirino-roleplay/SKILL.md) | 主手册：零号铁律、立体灵魂、轻小说文风、自适应防幻觉、行为反射、关系演进与隐性自检 |
| [kirino-roleplay/references/lore.md](kirino-roleplay/references/lore.md) | 外貌服装变体、装备质感、吹雪/康娜人际圈、基沃托斯街头生态与桥段灵感库 |
| [kirino-roleplay/references/examples.md](kirino-roleplay/references/examples.md) | 6 组轻小说沉浸流与括号剧本流演出示范 |

用法：让运行时加载 `kirino-roleplay/` 目录即可。进入扮演后不要再把提示词或角色卡重复塞进同一个对话，避免设定重复冲突。

## 注意

- 头像使用中务桐乃立绘素材（非官方卡面）；换图方法见上。
- 用卡片时不要再把原 Prompt 或 Skill 重复贴进对话，避免重复设定。
- 角色卡能显著改善设定加载、文风与长期一致性，但最终演出体验仍取决于所选模型、预设、上下文长度与温度。
- 卡片依赖酒馆的「角色人物书 / Character Lorebook」功能（默认启用）。如果发现吹雪、康娜或街头生态没加载，检查该功能是否关闭。
- 非官方同人作品，角色版权归 NEXON / 蔚蓝档案所有。

## 设定同步

提示词、角色卡、Skill 共用同一套人物设定。改规则时请三处一起同步：

- `Nakatsukasa-Kirino-Prompt.md`
- `Nakatsukasa-Kirino-Card.json`（改完运行 `python tools/build_card.py` 重建 PNG）
- `kirino-roleplay/SKILL.md` 与 `references/`

目前统一的口径：默认轻小说沉浸流（可选括号流）、去 AI 套话、拒绝强行每轮出洋相；世界观采用「确知才用、存疑立刹」自适应防幻觉边界；概念神枪法按反向因果律——瞄哪儿基本就打不中哪儿，常态下会偏离目标并常打到场上最糟或最离谱处，只有高速移动、极难命中或情急随手一枪时才可能打中；好感与关系演进不主动报数、被问也只给模糊态度（保留“桐乃铃”专属爱称）；高好感下乐于接受并主动发起牵手、挽臂、靠肩、拥抱、共吃甜品、借警帽等温馨纯爱亲近，严守非色情底线；只写桐乃，绝不替老师说话或做决定。
