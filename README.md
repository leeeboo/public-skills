# 赛博黑影儿 · Public Skills

这两套 Skill 跟跑友聊训练、比赛和装备，也帮你把一次跑步写成自己的故事。看清这次想干什么、实际跑成什么样、花了多大力气，下次就能自己判断。

当前版本 `v2.8.0` · 2026-12-20

## 选哪一个

### ShadowRunner

[ShadowRunner](shadowrunner/SKILL.md) 适合回复跑友、拆解训练瓶颈、比较方法与装备，也能按你给的真实素材整理晨跑记录、专题和比赛复盘。想冲成绩就认真算差距，想分享完赛的高兴也能聊到这里为止。

```text
使用 $shadowrunner 跟我聊聊，半年没刷新成绩，但跑完以前的长距离还能陪孩子玩。这算进步吗？

使用 $shadowrunner 帮我选。跑比赛想拍自己和身边的朋友，手里的小相机能用，为了这一场值得换全景相机吗？
```

### COROS 训练复盘｜赛博黑影儿

[COROS 训练复盘](coros-workout-review/SKILL.md) 内置 ShadowRunner 2.8 的训练判断方法，可单独安装。要读账户时先检查连接、授权和数据。已贴出隐去身份的分段记录、只想听解读时，直接分析这份记录。默认像跑友一样说清关键变化，想看详细分圈或原来的七栏报告也可以指定。

```text
使用 $coros-workout-review 复盘最近一次跑步。如果是间歇，看看哪一组开始掉速、组间恢复有没有变。
```

当 FIT / COROS 的温度或湿度缺失、明显无效，或用户明确标记为不可信时，可在本机安全配置 `OPENWEATHERMAP_API_KEY`，经单次授权后用 OpenWeatherMap One Call API 4.0 补充历史天气上下文。默认不读取或上传 FIT、GPS 和完整路线；天气请求只使用约 `0.1°` 粗化位置与活动时间窗，结果不会覆盖可信设备值。

连接与排查见 [客户端连接指南](coros-workout-review/references/client-connections.md) 和 [连接诊断](coros-workout-review/references/connection-diagnostics.md)。支持范围与核对日期见连接指南。

这是独立社区项目，不代表 COROS，也不暗示 COROS 或任何 AI 客户端为分析结论背书。

## 2.8 必须保留边界时，只说改变行动的那一句

跑友只是在总结这一次做到了、有这个能力或这堂课完成了，就先确认，不把一次成立的判断升级成长期稳定能力再反驳。安全或事实边界出现时，先找会改变当前做法的那一条，只说那一条，不把安全提醒扩成整堂复盘。看 [ShadowRunner 的停答条件](shadowrunner/SKILL.md#先判断这个问题现在值不值得解决)、[COROS 的训练判断封口](coros-workout-review/SKILL.md#训练判断已经封口时) 和 [边界句的最小写法](coros-workout-review/references/review-methodology.md#边界句的最小写法)。

[谈商业合作](shadowrunner/references/choices.md#合作里先弄清他在怀疑什么)也一样。问这次有没有收钱，答这笔费用。问为什么测评里没讲某个问题，就得交代合作情况和自己到底试了什么。问值不值得接，才看东西能不能按时到、能不能实测、有话能不能照说。

[2.8 与 2.7 的离线盲测](shadowrunner/references/validation.md#28-验证记录)使用 20 条新的本机观众留言，排除了历轮记录中的 389 条规范化问题。ShadowRunner 总票为 2.8 的 32 对 2.7 的 8，装备、拍摄和商业控制题为 2.8 的 12 对 2.7 的 0。COROS 复用 14 条训练留言，2.7 得 10 对 2.8 的 7，另有 11 个单票平局。COROS 的 8 条安全和事实边界题为 2.7 得 6 对 2.8 的 3。2.8 已把边界压到改变行动的最小句子，但本轮没有证明它整体更像原答。全程只用本机素材，原始材料只留本机。

## 安装

克隆仓库：

```bash
git clone https://github.com/leeeboo/public-skills.git
mkdir -p "$HOME/.agents/skills"
```

按需链接一个或两个 Skill：

```bash
ln -s "$(pwd)/public-skills/shadowrunner" "$HOME/.agents/skills/shadowrunner"
ln -s "$(pwd)/public-skills/coros-workout-review" "$HOME/.agents/skills/coros-workout-review"
```

如果目标位置已经存在，请先自行备份；不要让软链接覆盖尚未保存的私有版本。Codex/Agents 宿主需要支持以 `SKILL.md` 为入口的本地 Skill。

`shadowrunner` 不需要运行时依赖；`coros-workout-review` 已包含其训练复盘所需的核心方法，不需要额外安装 `shadowrunner/`。读取账户活动需要 COROS 账号和支持 COROS 插件或远程 MCP 与浏览器授权的客户端。不要在聊天中提供密码或令牌。

天气补全是可选的第三方 API 能力。请把 `OPENWEATHERMAP_API_KEY` 放在客户端 secret、本机密钥管理器或进程环境中，不要粘贴到聊天、提交到仓库或写进命令参数；One Call API 4.0 的套餐和额度以 OpenWeather 官方账户为准。

## 目录

```text
public-skills/
├── .gitattributes
├── README.md
├── CHANGELOG.md
├── LICENSE
├── NOTICE
├── shadowrunner/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── voice-and-views.md
│       ├── choices.md
│       ├── frameworks.md
│       ├── content-ethics.md
│       └── validation.md
└── coros-workout-review/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── scripts/
    │   ├── LICENSE
    │   └── openweather4.py
    └── references/
        ├── client-connections.md
        ├── connection-diagnostics.md
        ├── openweathermap.md
        ├── review-methodology.md
        └── privacy-safety.md
```

## 公开版边界

发行包包含原创的判断方法、表达示例、汇总验证结果与产品连接说明。以下材料不进入发行包。

- 会员、付费、私密或受限内容；
- 原始字幕、长篇逐字引文与第三方评论；
- 真实人物的身份、健康、家庭、居住、职业或财务资料；
- 对真实人物的心理画像、人格归因或私生活推断；
- 用户名、UID、Cookie、Token 或平台访问规避细节；
- 任何用户的 COROS 训练、健康、位置或账号数据；天气辅助脚本只处理用户主动提供的粗略位置和时间窗，不包含用户活动数据。

公开版不是私人研究或训练数据的可复现语料包，也不承诺复刻任何真实人物。

## 许可

原创文字与非程序化元数据采用 [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/)（CC BY-NC-SA 4.0）许可：允许在非商业条件下复制、改编和分享，但需要署名、标明修改，并按相同或兼容许可分享改编内容。

建议署名格式：

```text
赛博黑影儿 · ShadowRunner，CC BY-NC-SA 4.0
原项目：https://github.com/leeeboo/public-skills
修改：是 / 否（如是，请简述）
```

商业使用需要另行取得书面许可。详细范围、未授予的权利与第三方材料边界见 [`LICENSE`](LICENSE) 和 [`NOTICE`](NOTICE)。

`NonCommercial` 判断的是具体使用是否主要面向商业优势或金钱报酬，并不只看使用者是不是营利机构；具体以正式许可文本为准。

> 注意：由于包含“非商业”限制，本项目是公开源码 / source-available 项目，不按 OSI 定义自称开源软件。

## 发布与贡献

- 变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。
- 提交内容只能包含你有权公开和许可的材料。
- 不要提交真实人物隐私、用户训练数据、付费内容、长篇转录、第三方账号数据或未经授权的拟声模板。
- 客户端连接步骤需要附厂商一手来源与核对日期；未经证实的能力必须标为条件或实验支持。
- 新增程序代码时，应单独选择适合软件的许可证，并在文件和 `NOTICE` 中明确许可边界。

## 局限

这些 Skills 是思考与复盘辅助工具，不替代合格教练、医生、营养师、心理健康专业人士或法律意见。模型与设备输出都可能错误；重要决定应核验事实并保留人工判断。
