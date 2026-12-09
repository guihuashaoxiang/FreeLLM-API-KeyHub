# 第三方中转服务商全量汇总

> 📅 最后更新：2026-12-09
> 📂 所属项目：FreeLLM-API-KeyHub
> 📝 定位：第三方自建、聚合、转发 API 服务商的全量检索底稿（不区分是否收录）。

本文件类似 [LLM_API_Providers_All.md](LLM_API_Providers_All.md)，用于集中保存所有已发现的第三方中转服务商与候选线索。收录在本文件仅表示已被登记和初步标记，不构成推荐或背书。本仓库不提供 API Key、账号标识或缓存研究数据；批量抓取的邀请信息会清除，issue/PR 有效投稿与维护者自有的邀请链接按规则保留。

本文件是第三方中转服务商的**全量汇总入口**；后续无论新增多少第三方自建、聚合或转发 API 节点，都先统一追加到本文件。经过核验并符合推荐条件的节点，再进入 [Third_Party_API_Relays.md](Third_Party_API_Relays.md) 的最终推荐名单。

第三方中转模型调用服务提供商信息仅供参考；本仓库未收取任何费用（不因登记、展示或排序向相关服务商收费），也不对其收费、额度、稳定性、资金安全、数据处理或合规性作担保。使用第三方服务前请自行核实官方规则并注意风险；欢迎通过 issue 反馈意见，核实后处理。

当前 README.md 已收录的大模型服务提供商（OpenRouter、Inference.net、DMXAPI、数眼智能）暂不迁入推荐名单，也不在第三方中转文件重复登记，以免影响 README 现有排名与条目位置。

---

## 标记说明

| 标记 | 含义 |
| --- | --- |
| `[已核验]` | 已通过官方页面、主体信息和规则页交叉核验。 |
| `[初步核验]` | 已找到可追溯来源，但尚未完成主体与规则页的交叉核验。 |
| `[未核验]` | 信息来自提交、旧文档或未登录页面，当前缺少可核验的官方依据。 |
| `[站主自荐]` | 提交者声明与该服务存在运营关系。 |
| `[限制]` | 存在共享额度、严格限速、可选充值、额度有效期等待注意条件。 |
| `[高风险]` | 存在多级邀请、冻结奖励、诱导充值、主体不明等待核风险。 |
| `[暂不收录]` | 当前不满足第三方中转推荐名单的收录条件，原因见文末。 |

---

## 全量服务商汇总

本表合并原有登记与批量登记，共 122 条；收录仅表示已登记，不构成推荐或背书。
批量抓取的链接仅保留协议、主机和路径，清除邀请码、推广及查询参数；issue/PR 有效投稿的邀请链接与维护者自有邀请链接按规则保留。动态指标和其他属性仍需向服务商官方页面复核。

| 序号 | 服务商 | 服务域名 | 类型/归类 | 状态 | 登记信息 | 模型厂家 | 待核项 | 来由 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | NovAI | [aiapi-pro.com](https://aiapi-pro.com) | 第三方 API 聚合/网关 | `[初步核验]` | `$2` 注册额度 14 天有效；5 个免费模型；10 次/天、5 RPM | 暂无信息 | 主体与运营关系 | 原有条目 |
| 2 | AI-ROUTER | [ai-router.dev/cn/](https://ai-router.dev/cn/) | 自建中转 | `[未核验]` `[高风险]` | 5U 可用奖励 + 15U 冻结奖励 | 暂无信息 | 当前规则、主体、邀请与冻结资金 | 原有条目 |
| 3 | AiHubMix | [aihubmix.com/](https://aihubmix.com/) | 聚合中转 | `[未核验]` | 原全量清单称多款模型永久免费 | 暂无信息 | 当前官方免费规则页 | 原有条目 |
| 4 | onomeo | [onomeo.com/zh/models](https://onomeo.com/zh/models) | 个人自建聚合网关 | `[初步核验]` `[站主自荐]` | 约 30 个免费模型；12 次/分钟、30 次/5 小时 | 暂无信息 | 共享额度、上游数据策略 | 原有条目 |
| 5 | l7shop | [l7shop.xyz](https://l7shop.xyz) | 自建中转 | `[未核验]` `[暂不收录]` | 仅见 0.05x-0.20x 折扣倍率；无公开免费额度 | 暂无信息 | 免费金额、有效期、主体、条款 | 原有条目 |
| 6 | Muse AI | [muse.ai](https://muse.ai) | 网页版 AI 助手线索 | `[未核验]` `[暂不收录]` | issue 声称每周 1 亿 token；官方站点未见 API 规则 | 暂无信息 | 官方 API 文档、额度、邀请规则 | 原有条目 |
| 7 | NoneLinear | [nonelinear.com/](https://nonelinear.com/) | API 聚合平台 | `[未核验]` `[暂不收录]` | 首页仅称免费试用，点击后为客服微信二维码 | 暂无信息 | 免费额度数值、期限、主体、退款规则 | 原有条目 |
| 8 | ShareAI | [shareai.now/](https://shareai.now/) | 聚合网关 | `[未核验]` `[暂不收录]` | `€250` 仅面向最多 10 个入选开源项目 | 暂无信息 | 普通用户通用免费额度 | 原有条目 |
| 9 | Sourceful | [www.sourceful.com/](https://www.sourceful.com/) | 图像生成 Web 工具 | `[未核验]` `[暂不收录]` | 一次性 40 credits（约 20 张图），非 LLM API | 暂无信息 | 是否新增公开 LLM API | 原有条目 |
| 10 | InferenceNet | [inference.net/](https://inference.net/) | 同站点重复条目 | `[已合并]` | 与 Inference.net 同 URL | 暂无信息 | 无需重复登记 | 原有条目 |
| 11 | ToTokens | [totokens.cc](https://totokens.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 37 个；认证：企业认证；在线率 100%；延迟 4.78s；支付：USDT、微信、支付宝、信用卡；退款：是；发票：是；评价：4.1/5（9 条） | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 12 | 云渡 | [yundu.lol](https://yundu.lol) | 第三方 API 中转/聚合 | `[未核验]` | 模型 32 个；认证：企业认证；在线率 100%；延迟 3.55s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（4 条） | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 13 | Modelflare | [origin.modelflare.dev](https://origin.modelflare.dev) | 第三方 API 中转/聚合 | `[未核验]` | 模型 54 个；认证：企业认证；在线率 94.6%；延迟 9.65s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：3.3/5（30 条） | Anthropic、OpenAI、DeepSeek、月之暗面、智谱、阿里云、Google、xAI、ByteDance | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 14 | 速蹬 | [sudeng.cc](https://sudeng.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 24 个；认证：企业认证；在线率 99.4%；延迟 4.10s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 15 | SudoCode | [sudocode.chat](https://sudocode.chat) | 第三方 API 中转/聚合 | `[未核验]` | 模型 26 个；认证：企业认证；在线率 99.1%；延迟 3.27s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：4.8/5（9 条） | Anthropic、OpenAI、DeepSeek | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 16 | 88API Token聚合平台 | [88api.ai/sign-up](https://88api.ai/sign-up) | 第三方 API 中转/聚合 | `[未核验]` | 模型 72 个；认证：企业认证；在线率 93.5%；延迟 4.51s；支付：USDT、支付宝、对公转账、信用卡；退款：否；发票：是；评价：5/5（3 条） | OpenAI、Anthropic、xAI、阿里云、DeepSeek、月之暗面、智谱、ByteDance、Google、MiniMax、腾讯、小米 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 17 | 灵算 | [lingsuan.si](https://lingsuan.si) | 第三方 API 中转/聚合 | `[未核验]` | 模型 39 个；认证：企业认证；在线率 100%；延迟 5.40s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：4.4/5（14 条） | OpenAI、Anthropic、DeepSeek、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 18 | CodeKey | [codekey.ai](https://codekey.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 44 个；认证：个人实名认证；在线率 99.7%；延迟 3.69s；支付：USDT、微信、支付宝；退款：是；发票：是；评价：3/5（1 条） | OpenAI、Anthropic、Google、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 19 | ToolCode | [toolcode.cc](https://toolcode.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 21 个；认证：企业认证；在线率 100%；延迟 3.77s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（1 条） | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 20 | 词易 | [chiyicn.com](https://chiyicn.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 44 个；认证：企业认证；在线率 99.4%；延迟 5.67s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：4.4/5（7 条） | OpenAI、Anthropic、DeepSeek、Google、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 21 | 9527code | [9527.codes](https://9527.codes) | 第三方 API 中转/聚合 | `[未核验]` | 模型 82 个；认证：企业认证；在线率 98%；延迟 6.89s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：4.9/5（61 条） | OpenAI、Anthropic、DeepSeek、Google、月之暗面、阿里云、智谱、MiniMax、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 22 | 灵珑AI | [linlongs.com](https://linlongs.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 46 个；认证：企业认证；在线率 95.2%；延迟 3.74s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Google、Anthropic、阿里云、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 23 | OmniaKey | [omniakey.com](https://omniakey.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 244 个；认证：企业认证；在线率 99.9%；延迟 6.16s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | Anthropic、Google、MiniMax、月之暗面、OpenAI、腾讯、阿里云、ByteDance、科希尔、Cursor、DeepSeek、Meta、米斯特拉尔AI、阶跃星辰、思考机器、小米、智谱、美团、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 24 | 吉吉不降智AI | [jiji.cc](https://jiji.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 47 个；认证：企业认证；在线率 98.9%；延迟 5.27s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 25 | BuyToken | [buytoken.work](https://buytoken.work) | 第三方 API 中转/聚合 | `[未核验]` | 模型 34 个；认证：企业认证；在线率 92.9%；延迟 6.04s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（1 条） | Anthropic、Google、OpenAI、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 26 | ZNB.ai | [znbcode.com](https://znbcode.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 37 个；认证：企业认证；在线率 99.5%；延迟 6.22s；支付：USDT、微信、支付宝；退款：是；发票：否；评价：5/5（1 条） | Anthropic、OpenAI、DeepSeek、Google、月之暗面、智谱、MiniMax、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 27 | 悟空API | [x.aiwkapi.com](https://x.aiwkapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 32 个；认证：企业认证；在线率 94.1%；延迟 5.23s；支付：微信、支付宝；退款：是；发票：是；评价：4.2/5（9 条） | OpenAI、Anthropic、智谱、DeepSeek、Google、月之暗面、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 28 | AIpipe | [aipipe.pro](https://aipipe.pro) | 第三方 API 中转/聚合 | `[未核验]` | 模型 33 个；认证：企业认证；在线率 90.2%；延迟 4.69s；支付：USDT、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、DeepSeek、OpenAI、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 29 | aiaimark | [www.aiaimark.com](https://www.aiaimark.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 31 个；认证：企业认证；在线率 98.9%；延迟 5.50s；支付：微信、支付宝；退款：是；发票：否；评价：5/5（2 条） | OpenAI、Anthropic、DeepSeek、Google、MiniMax、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 30 | 词元玩家 | [tokenplayer.cn](https://tokenplayer.cn) | 第三方 API 中转/聚合 | `[未核验]` | 模型 7 个；认证：企业认证；在线率 99.2%；延迟 2.13s；支付：微信、支付宝、对公转账；退款：暂无信息；发票：是；评价：暂无评分 | DeepSeek、MiniMax、月之暗面、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 31 | SourcesCode | [sourcesdata.com](https://sourcesdata.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 9 个；认证：企业认证；在线率 100%；延迟 3.11s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 32 | Framefly | [framefly.com.cn](https://framefly.com.cn) | 第三方 API 中转/聚合 | `[未核验]` | 模型 13 个；认证：企业认证；在线率 100%；延迟 4.16s；支付：微信、支付宝、对公转账；退款：否；发票：是；评价：5/5（1 条） | OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 33 | sidrune | [sidrune.ai](https://sidrune.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 73 个；认证：企业认证；在线率 90.9%；延迟 6.96s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、Google、DeepSeek、Meta、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 34 | onepay | [onepayapi.net](https://onepayapi.net) | 第三方 API 中转/聚合 | `[未核验]` | 模型 44 个；认证：个人实名认证；在线率 100%；延迟 4.57s；支付：微信、支付宝、信用卡；退款：暂无信息；发票：是；评价：暂无评分 | Anthropic、OpenAI、Cursor、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 35 | 灵途 | [lingtuapi.net](https://lingtuapi.net) | 第三方 API 中转/聚合 | `[未核验]` | 模型 36 个；认证：企业认证；在线率 93.2%；延迟 3.14s；支付：微信、支付宝、对公转账、信用卡；退款：暂无信息；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 36 | PackyCode | [packyapi.ai](https://packyapi.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 72 个；认证：企业认证；在线率 100%；延迟 7.22s；支付：微信、支付宝、对公转账；退款：是；发票：暂无信息；评价：3.5/5（4 条） | OpenAI、Anthropic、MiniMax、月之暗面、阿里云、DeepSeek、智谱、xAI、Google、腾讯、小米 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 37 | 云舟AI | [yunzhouapi.com](https://yunzhouapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 6 个；认证：企业认证；在线率 99.5%；延迟 5.08s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 38 | 云梦 | [api.yunmeng.sale](https://api.yunmeng.sale) | 第三方 API 中转/聚合 | `[未核验]` | 模型 8 个；认证：个人实名认证；在线率 100%；延迟 3.96s；支付：微信、支付宝；退款：否；发票：是；评价：暂无评分 | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 39 | 8sToken | [8stoken.com](https://8stoken.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 70 个；认证：企业认证；在线率 98.4%；延迟 5.29s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（10 条） | Anthropic、OpenAI、Google、xAI、阿里云、DeepSeek、MiniMax、月之暗面、腾讯、小米、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 40 | GPTEAM | [portal.gpteamservices.com](https://portal.gpteamservices.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 70 个；认证：个人实名认证；在线率 100%；延迟 6.07s；支付：USDT、微信、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、ByteDance、DeepSeek、Google、MiniMax、月之暗面、OpenAI、小米、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 41 | Toknex | [toknex.me](https://toknex.me) | 第三方 API 中转/聚合 | `[未核验]` | 模型 24 个；认证：企业认证；在线率 98.9%；延迟 5.21s；支付：微信、支付宝、信用卡；退款：是；发票：是；评价：5/5（4 条） | Anthropic、OpenAI、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 42 | 合聚API | [hejuapi.com](https://hejuapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 27 个；认证：企业认证；在线率 100%；延迟 4.28s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 43 | FluxToken | [fluxtoken.ai](https://fluxtoken.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 48 个；认证：企业认证；在线率 92.7%；延迟 8.00s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 44 | ccgo | [www.ccgoai.club](https://www.ccgoai.club) | 第三方 API 中转/聚合 | `[未核验]` | 模型 32 个；认证：企业认证；在线率 94.8%；延迟 4.71s；支付：微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：5/5（1 条） | OpenAI、Anthropic、Cursor、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 45 | 万物 | [wwuai.net](https://wwuai.net) | 第三方 API 中转/聚合 | `[未核验]` | 模型 54 个；认证：个人实名认证；在线率 100%；延迟 4.15s；支付：微信、支付宝、信用卡；退款：暂无信息；发票：是；评价：5/5（2 条） | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 46 | CheapRouter | [cheaprouter.cc](https://cheaprouter.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 36 个；认证：个人实名认证；在线率 97.7%；延迟 6.01s；支付：USDT、微信、支付宝、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 47 | SvenX | [svenx.top](https://svenx.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 22 个；认证：企业认证；在线率 98.1%；延迟 6.92s；支付：USDT、微信、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、DeepSeek、Google、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 48 | iKunAPI | [aikun.uk](https://aikun.uk) | 第三方 API 中转/聚合 | `[未核验]` | 模型 5 个；认证：企业认证；在线率 100%；延迟 6.78s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 49 | Moniker | [aimoniker.top](https://aimoniker.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 63 个；认证：企业认证；在线率 82%；延迟 3.60s；支付：支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、Google、DeepSeek、智谱、阿里云、MiniMax、月之暗面、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 50 | icreat | [icreat.ai](https://icreat.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 19 个；认证：企业认证；在线率 71.9%；延迟 5.75s；支付：微信、支付宝、对公转账、信用卡；退款：否；发票：是；评价：暂无评分 | Anthropic、DeepSeek、Google、月之暗面、OpenAI、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 51 | Yomi API | [yomiapi.com](https://yomiapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 49 个；认证：个人实名认证；在线率 89.4%；延迟 4.97s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、Google、DeepSeek、ByteDance、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 52 | memeapi | [memeapi.top](https://memeapi.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 25 个；认证：企业认证；在线率 99.5%；延迟 5.25s；支付：微信、支付宝；退款：是；发票：暂无信息；评价：5/5（1 条） | OpenAI、DeepSeek、Anthropic、Google、MiniMax | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 53 | Fuel API | [fuelapi.top](https://fuelapi.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 34 个；认证：个人实名认证；在线率 98%；延迟 5.86s；支付：USDT、微信、支付宝；退款：是；发票：暂无信息；评价：5/5（1 条） | Anthropic、OpenAI、DeepSeek、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 54 | LinoRoute | [linoroute.com](https://linoroute.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 163 个；认证：个人实名认证；在线率 99.8%；延迟 5.67s；支付：USDT、微信、支付宝、信用卡；退款：是；发票：否；评价：5/5（1 条） | OpenAI、Anthropic、Google、DeepSeek、智谱、阿里云、月之暗面、腾讯、小米、MiniMax、xAI、ByteDance、Meta | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 55 | Moe Api | [moeapi.cloud](https://moeapi.cloud) | 第三方 API 中转/聚合 | `[未核验]` | 模型 52 个；认证：企业认证；在线率 93.2%；延迟 6.75s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：4/5（1 条） | Anthropic、OpenAI、Google、阿里云、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 56 | 余时Yushi | [aixyushi.com](https://aixyushi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 27 个；认证：企业认证；在线率 90.5%；延迟 5.21s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、月之暗面、智谱、ByteDance、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 57 | Nexora | [asia.6901.top](https://asia.6901.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 35 个；认证：企业认证；在线率 98.3%；延迟 7.96s；支付：支付宝；退款：暂无信息；发票：是；评价：暂无评分 | DeepSeek、OpenAI、Anthropic、智谱、Google、月之暗面、xAI、阿里云 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 58 | Portdan AI | [portdan.com](https://portdan.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 11 个；认证：暂无信息；在线率 100%；延迟 4.30s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：3.7/5（3 条） | OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 59 | LinsuAI | [linsu.ai](https://linsu.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 52 个；认证：暂无信息；在线率 99.1%；延迟 4.39s；支付：微信、支付宝；退款：是；发票：暂无信息；评价：5/5（1 条） | OpenAI、Anthropic、DeepSeek、月之暗面、智谱、阿里云、Google、MiniMax、腾讯、小米、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 60 | 银河算力实验室 | [inai.top](https://inai.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 27 个；认证：企业认证；在线率 100%；延迟 2.97s；支付：微信、支付宝；退款：是；发票：是；评价：5/5（5 条） | Anthropic、DeepSeek、Google、OpenAI、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 61 | Smallice AI | [smallice.xyz](https://smallice.xyz) | 第三方 API 中转/聚合 | `[未核验]` | 模型 8 个；认证：暂无信息；在线率 97.3%；延迟 3.81s；支付：USDT、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 62 | tongbatokens | [tbtk.asia](https://tbtk.asia) | 第三方 API 中转/聚合 | `[未核验]` | 模型 31 个；认证：个人实名认证；在线率 98.8%；延迟 5.89s；支付：支付宝；退款：暂无信息；发票：是；评价：暂无评分 | Anthropic、OpenAI、智谱、阿里云、DeepSeek、Google、月之暗面、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 63 | 破晓 | [api.poxiao.vip](https://api.poxiao.vip) | 第三方 API 中转/聚合 | `[未核验]` | 模型 35 个；认证：企业认证；在线率 86.9%；延迟 6.10s；支付：暂无信息；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、DeepSeek、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 64 | JUAPI | [juapi.net](https://juapi.net) | 第三方 API 中转/聚合 | `[未核验]` | 模型 11 个；认证：企业认证；在线率 74.5%；延迟 6.79s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 65 | zerouter | [zerouter.ai](https://zerouter.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 38 个；认证：个人实名认证；在线率 98.1%；延迟 7.90s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：否；发票：是；评价：暂无评分 | Anthropic、Google、月之暗面、OpenAI、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 66 | noonoo | [noonoo.ai](https://noonoo.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 24 个；认证：暂无信息；在线率 99.5%；延迟 5.19s；支付：信用卡；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 67 | hao.ai | [hao.ai](https://hao.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 21 个；认证：企业认证；在线率 98%；延迟 3.15s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：5/5（3 条） | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 68 | Logits Token | [logitstoken.com](https://logitstoken.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 43 个；认证：企业认证；在线率 96%；延迟 7.08s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | Anthropic、Google、OpenAI、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 69 | 天才程序员 | [gptapis.xyz](https://gptapis.xyz) | 第三方 API 中转/聚合 | `[未核验]` | 模型 63 个；认证：个人实名认证；在线率 94.1%；延迟 4.44s；支付：微信、支付宝；退款：是；发票：否；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、Google、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 70 | XycAi(星道智能) | [xycai.us](https://xycai.us) | 第三方 API 中转/聚合 | `[未核验]` | 模型 137 个；认证：企业认证；在线率 75.7%；延迟 4.74s；支付：暂无信息；退款：否；发票：是；评价：5/5（1 条） | Google、MiniMax、阿里云、Anthropic、OpenAI、智谱、ByteDance、科希尔、DeepSeek、米斯特拉尔AI、月之暗面、腾讯、小米、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 71 | DragToken | [dragtokens.com](https://dragtokens.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 35 个；认证：企业认证；在线率 86.6%；延迟 4.01s；支付：微信、支付宝、对公转账；退款：暂无信息；发票：暂无信息；评价：5/5（48 条） | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 72 | GGUUAI | [gguuai.com](https://gguuai.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 24 个；认证：企业认证；在线率 99.8%；延迟 4.73s；支付：微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：5/5（1 条） | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 73 | EiRouter | [eirouter.ai](https://eirouter.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 19 个；认证：企业认证；在线率 65%；延迟 4.33s；支付：USDT、微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 74 | Top-API | [topapi.io](https://topapi.io) | 第三方 API 中转/聚合 | `[未核验]` | 模型 37 个；认证：个人实名认证；在线率 93.8%；延迟 4.36s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（3 条） | Anthropic、OpenAI、xAI、Google、DeepSeek、月之暗面 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 75 | 木易(MueMod) | [muemod.top](https://muemod.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 22 个；认证：企业认证；在线率 98.2%；延迟 4.31s；支付：支付宝；退款：暂无信息；发票：是；评价：5/5（2 条） | OpenAI、Anthropic、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 76 | sudocode.us | [sudocode.us](https://sudocode.us) | 第三方 API 中转/聚合 | `[未核验]` | 模型 61 个；认证：企业认证；在线率 41.7%；延迟 5.45s；支付：微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | Anthropic、Google、OpenAI、智谱、DeepSeek、月之暗面、xAI、MiniMax | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 77 | 林易API · linyiapi.ai | [linyiapi.ai](https://linyiapi.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 33 个；认证：企业认证；在线率 60.5%；延迟 5.64s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（1 条） | 智谱、月之暗面、Anthropic、DeepSeek、MiniMax、阿里云 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 78 | 源秘TOKEN | [yuanmi.cc](https://yuanmi.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 66 个；认证：个人实名认证；在线率 99.5%；延迟 3.82s；支付：支付宝；退款：是；发票：暂无信息；评价：暂无评分 | OpenAI、Anthropic、阿里云、DeepSeek、Google、MiniMax、月之暗面、腾讯、小米、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 79 | 猫云API | [api.nekocloud.vip](https://api.nekocloud.vip) | 第三方 API 中转/聚合 | `[未核验]` | 模型 64 个；认证：个人实名认证；在线率 66.1%；延迟 6.55s；支付：支付宝；退款：是；发票：否；评价：5/5（1 条） | Anthropic、OpenAI、DeepSeek、Google、xAI、月之暗面、腾讯、小米、智谱、阿里云、Meta、MiniMax、美团 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 80 | 智惠API | [api.api2cn.com](https://api.api2cn.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 37 个；认证：企业认证；在线率 91.9%；延迟 5.24s；支付：USDT、微信、支付宝、信用卡；退款：是；发票：否；评价：5/5（34 条） | OpenAI、Anthropic、DeepSeek、Google、月之暗面、智谱、ByteDance、MiniMax、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 81 | VelaMost | [velamost.com](https://velamost.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 48 个；认证：暂无信息；在线率 98.2%；延迟 5.16s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 82 | Codexy | [codexy.me](https://codexy.me) | 第三方 API 中转/聚合 | `[未核验]` | 模型 20 个；认证：个人实名认证；在线率 81%；延迟 10.24s；支付：USDT、支付宝、信用卡；退款：否；发票：暂无信息；评价：暂无评分 | Anthropic、OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 83 | MX-AI | [mxzzz.xyz](https://mxzzz.xyz) | 第三方 API 中转/聚合 | `[未核验]` | 模型 61 个；认证：企业认证；在线率 99.5%；延迟 4.63s；支付：USDT、微信、支付宝；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、Google、阿里云、MiniMax、月之暗面、腾讯、小米、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 84 | 哈吉米 API | [hajimi.men](https://hajimi.men) | 第三方 API 中转/聚合 | `[未核验]` | 模型 49 个；认证：企业认证；在线率 91%；延迟 8.52s；支付：支付宝；退款：是；发票：否；评价：暂无评分 | Anthropic、OpenAI、Google、xAI、阿里云、ByteDance、DeepSeek、月之暗面、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 85 | DragonAPI | [newapi.dragon3api.com](https://newapi.dragon3api.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 69 个；认证：企业认证；在线率 91.9%；延迟 8.40s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：5/5（1 条） | Anthropic、OpenAI、Google、阿里云、DeepSeek、MiniMax、月之暗面、腾讯、智谱、xAI、小米 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 86 | 幻灵AI | [api.huanling.icu](https://api.huanling.icu) | 第三方 API 中转/聚合 | `[未核验]` | 模型 57 个；认证：暂无信息；在线率 84.7%；延迟 5.29s；支付：暂无信息；退款：暂无信息；发票：是；评价：4/5（1 条） | OpenAI、Anthropic、DeepSeek、阿里云、Google、MiniMax、月之暗面、腾讯、小米、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 87 | StarAiLink | [starlinkaisite.com](https://starlinkaisite.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 43 个；认证：个人实名认证；在线率 95.1%；延迟 5.22s；支付：微信、支付宝；退款：暂无信息；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、月之暗面、DeepSeek、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 88 | BRO coding | [brocod.ing](https://brocod.ing) | 第三方 API 中转/聚合 | `[未核验]` | 模型 18 个；认证：暂无信息；在线率 90.6%；延迟 7.07s；支付：USDT、微信、支付宝；退款：暂无信息；发票：暂无信息；评价：3/5（2 条） | Anthropic、DeepSeek、Google、月之暗面、OpenAI、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 89 | Mirgo | [mirgo.top](https://mirgo.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 33 个；认证：个人实名认证；在线率 57.1%；延迟 7.25s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、智谱、阿里云、Google、月之暗面、ByteDance、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 90 | 远桥云 API | [yuanqiaoyun.com](https://yuanqiaoyun.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 54 个；认证：企业认证；在线率 65.9%；延迟 7.82s；支付：支付宝；退款：暂无信息；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、阿里云、DeepSeek、月之暗面、智谱、xAI、ByteDance、MiniMax | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 91 | 去哪api | [qunaapi.com](https://qunaapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 47 个；认证：企业认证；在线率 51.8%；延迟 5.65s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、DeepSeek、Anthropic、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 92 | 浮生云算 | [fushengyunsuan.com](https://fushengyunsuan.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 10 个；认证：个人实名认证；在线率 84.7%；延迟 8.48s；支付：支付宝；退款：是；发票：否；评价：5/5（2 条） | OpenAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 93 | Ainestracloud | [api.ainestracloud.com](https://api.ainestracloud.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 56 个；认证：暂无信息；在线率 87%；延迟 6.83s；支付：暂无信息；退款：暂无信息；发票：暂无信息；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、Google、阿里云、MiniMax、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 94 | 河图 | [hetune.top](https://hetune.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 48 个；认证：个人实名认证；在线率 95.2%；延迟 7.44s；支付：USDT、微信、支付宝；退款：是；发票：是；评价：5/5（1 条） | OpenAI、Anthropic、xAI、阿里云、ByteDance、DeepSeek、Google、MiniMax、月之暗面、腾讯、小米、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 95 | Euzhi | [euzhi.vip](https://euzhi.vip) | 第三方 API 中转/聚合 | `[未核验]` | 模型 19 个；认证：企业认证；在线率 99.2%；延迟 4.63s；支付：支付宝；退款：是；发票：是；评价：1/5（1 条） | OpenAI、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 96 | CheapAI | [cheapai.info](https://cheapai.info) | 第三方 API 中转/聚合 | `[未核验]` | 模型 58 个；认证：企业认证；在线率 99.4%；延迟 4.26s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、阿里云、月之暗面、智谱、Google、MiniMax、腾讯、小米、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 97 | Token 88 | [t8api.com](https://t8api.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 83 个；认证：企业认证；在线率 97.4%；延迟 6.68s；支付：USDT、微信、支付宝、对公转账；退款：暂无信息；发票：是；评价：5/5（1 条） | Anthropic、OpenAI、Google、月之暗面、xAI、阿里云、DeepSeek、MiniMax、腾讯、小米、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 98 | SaTuoAPI | [satuoapi.online](https://satuoapi.online) | 第三方 API 中转/聚合 | `[未核验]` | 模型 41 个；认证：企业认证；在线率 98.4%；延迟 8.58s；支付：微信、支付宝、对公转账；退款：否；发票：是；评价：5/5（1 条） | OpenAI、Anthropic、DeepSeek、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 99 | relaycore | [relaycore.cn](https://relaycore.cn) | 第三方 API 中转/聚合 | `[未核验]` | 模型 68 个；认证：企业认证；在线率 85.6%；延迟 8.21s；支付：微信；退款：是；发票：暂无信息；评价：暂无评分 | Anthropic、OpenAI、月之暗面、智谱、DeepSeek、Google、xAI、阿里云、MiniMax、小米 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 100 | HHAPI | [hhapi.xyz](https://hhapi.xyz) | 第三方 API 中转/聚合 | `[未核验]` | 模型 30 个；认证：个人实名认证；在线率 88.8%；延迟 4.63s；支付：微信、支付宝；退款：是；发票：否；评价：5/5（1 条） | Anthropic、DeepSeek、OpenAI、Google、月之暗面、智谱、小米、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 101 | Lumi API | [lumibest.cc](https://lumibest.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 15 个；认证：暂无信息；在线率 55.1%；延迟 6.06s；支付：支付宝；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 102 | Ntoken | [ntoken.dev](https://ntoken.dev) | 第三方 API 中转/聚合 | `[未核验]` | 模型 23 个；认证：暂无信息；在线率 82.3%；延迟 5.77s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 103 | AiCode | [aicod.uk](https://aicod.uk) | 第三方 API 中转/聚合 | `[未核验]` | 模型 3 个；认证：暂无信息；在线率 70.7%；延迟 5.97s；支付：微信、支付宝；退款：是；发票：否；评价：5/5（1 条） | OpenAI、DeepSeek | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 104 | ModHubUs | [modhubus.com](https://modhubus.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 43 个；认证：暂无信息；在线率 88.6%；延迟 7.70s；支付：支付宝；退款：是；发票：是；评价：暂无评分 | Anthropic、OpenAI、Google、xAI、DeepSeek、月之暗面、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 105 | TokenForAgent | [api.tkfora.cn](https://api.tkfora.cn) | 第三方 API 中转/聚合 | `[未核验]` | 模型 18 个；认证：暂无信息；在线率 86.1%；延迟 5.92s；支付：支付宝；退款：否；发票：是；评价：暂无评分 | OpenAI、Anthropic、DeepSeek | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 106 | JiuJiu API | [jiujiuapi.com](https://jiujiuapi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 64 个；认证：暂无信息；在线率 88.6%；延迟 4.22s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、阿里云、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 107 | SpiderMan-API | [spiderman-api.com](https://spiderman-api.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 57 个；认证：暂无信息；在线率 79.8%；延迟 7.32s；支付：微信、支付宝；退款：是；发票：是；评价：4.9/5（8 条） | OpenAI、Anthropic、Google、DeepSeek、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 108 | 夯炸了AI | [ai.hangzhale.com](https://ai.hangzhale.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 54 个；认证：企业认证；在线率 100%；延迟 3.59s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、xAI、Cursor | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 109 | A6api | [a6api.ai](https://a6api.ai) | 第三方 API 中转/聚合 | `[未核验]` | 模型 115 个；认证：企业认证；在线率 92.7%；延迟 7.09s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：是；发票：是；评价：5/5（4 条） | 阿里云、Anthropic、ByteDance、DeepSeek、Google、Meta、MiniMax、月之暗面、OpenAI、阶跃星辰、腾讯、小米、智谱、美团、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 110 | ShareLLM | [sharellm.net](https://sharellm.net) | 第三方 API 中转/聚合 | `[未核验]` | 模型 19 个；认证：企业认证；在线率 87.5%；延迟 6.24s；支付：暂无信息；退款：是；发票：是；评价：暂无评分 | Anthropic、DeepSeek、Google、月之暗面、OpenAI、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 111 | 探索AI | [nexfaro.com](https://nexfaro.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 33 个；认证：暂无信息；在线率 79.9%；延迟 4.76s；支付：微信、支付宝、对公转账；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic、Google、DeepSeek、xAI、月之暗面、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 112 | 天枢 | [api.tianshu.surf](https://api.tianshu.surf) | 第三方 API 中转/聚合 | `[未核验]` | 模型 35 个；认证：暂无信息；在线率 78.6%；延迟 7.62s；支付：支付宝；退款：是；发票：暂无信息；评价：暂无评分 | OpenAI、Anthropic、DeepSeek、月之暗面、腾讯、小米、智谱、阿里云、ByteDance、MiniMax | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 113 | 天屿云链 | [tianyulink.cloud](https://tianyulink.cloud) | 第三方 API 中转/聚合 | `[未核验]` | 模型 57 个；认证：个人实名认证；在线率 67.5%；延迟 9.12s；支付：暂无信息；退款：暂无信息；发票：暂无信息；评价：暂无评分 | OpenAI、Anthropic、阿里云、DeepSeek、Google、MiniMax、月之暗面、腾讯、小米、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 114 | 橙子AI | [api.orange30.top](https://api.orange30.top) | 第三方 API 中转/聚合 | `[未核验]` | 模型 43 个；认证：个人实名认证；在线率 13.2%；延迟 6.29s；支付：微信、支付宝；退款：是；发票：是；评价：暂无评分 | OpenAI、Anthropic | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 115 | zashmodel | [zashmodel.com/zh](https://zashmodel.com/zh) | 第三方 API 中转/聚合 | `[未核验]` | 模型 42 个；认证：暂无信息；在线率 95.4%；延迟 6.59s；支付：USDT、微信、支付宝、对公转账、信用卡；退款：暂无信息；发票：是；评价：暂无评分 | OpenAI、Anthropic、阿里云、DeepSeek、MiniMax、月之暗面、腾讯、小米、智谱 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 116 | orbis | [orbiorbi.com](https://orbiorbi.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 43 个；认证：暂无信息；在线率 69.3%；延迟 8.76s；支付：暂无信息；退款：暂无信息；发票：暂无信息；评价：暂无评分 | Anthropic、OpenAI、ByteDance、DeepSeek、Google、MiniMax、阿里云、智谱、xAI、月之暗面 | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 117 | 柯南api | [conanrelay.com](https://conanrelay.com) | 第三方 API 中转/聚合 | `[未核验]` | 模型 42 个；认证：暂无信息；在线率 91.9%；延迟 5.64s；支付：微信、支付宝；退款：是；发票：是；评价：5/5（6 条） | OpenAI、Anthropic、Google、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 118 | FoxRouter | [foxrouter.org](https://foxrouter.org) | 第三方 API 中转/聚合 | `[未核验]` | 模型 69 个；认证：企业认证；在线率 79.4%；延迟 8.58s；支付：USDT、微信、支付宝、对公转账；退款：暂无信息；发票：是；评价：暂无评分 | Anthropic、OpenAI、DeepSeek、月之暗面、智谱、阿里云、Google、MiniMax、腾讯、小米、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 119 | Token-AI | [tken.lol](https://tken.lol) | 第三方 API 中转/聚合 | `[未核验]` | 模型 57 个；认证：企业认证；在线率 99.7%；延迟 5.71s；支付：USDT、微信、支付宝、对公转账；退款：否；发票：是；评价：2.6/5（5 条） | OpenAI、Anthropic、阿里云、DeepSeek、Google、月之暗面、智谱、xAI | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 120 | ElonAI | [elonai.cc](https://elonai.cc) | 第三方 API 中转/聚合 | `[未核验]` | 模型 90 个；认证：企业认证；在线率 93.1%；延迟 5.42s；支付：暂无信息；退款：暂无信息；发票：暂无信息；评价：4/5（5 条） | OpenAI、xAI、Anthropic、DeepSeek、智谱、阿里云、Google、MiniMax、月之暗面、腾讯、小米、ByteDance | 官方免费额度、主体、限速、退款与发票条款、数据策略 | 批量登记 |
| 121 | Impact Relay | [impact-relay.com](https://impact-relay.com) | 第三方 API 聚合/网关 | `[初步核验]` `[站主自荐]` `[限制]` | 2026-12-09 核验：/v1/models 公开返回 50 个条目，含 7 个 0 价语言模型（共享容量、无固定配额，繁忙返回 503/429，提交者自测均 503）；无注册赠金；其余按 token 预付费（≥$50 充赠 5%–15%）；支付：银行卡、SBP、加密货币；支持退还未使用余额；不存请求/回复正文 | OpenAI、Anthropic、Google、xAI、智谱、DeepSeek、阿里云、月之暗面、Amazon、腾讯 | 运营主体（条款第 17 节未填写）、免费模型实际可用性 | [Issue #15](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub/issues/15)（站主自荐） |
| 122 | OmniKey | [omnikey-alpha.vercel.app](https://omnikey-alpha.vercel.app) | 个人自建免费聚合网关 | `[初步核验]` `[限制]` | 2026-12-09 核验：首页称免绑卡免费创建 Omni_live_... Key，OpenAI 兼容（/v1），含 omnikey/auto 智能路由与 SSE/图像支持；/v1/models 需鉴权（401），/docs 与 /models 返回 404，59+ 模型与具体限额未在公开页展示；个人运营（乌法，含 Terms/Privacy，不存正文，转发外部免费上游） | DeepSeek、OpenAI、NVIDIA、Qwen、Google、Meta 等（待登录后核验完整列表） | 登录后完整模型列表、具体速率与月度配额、实际可用性与稳定性 | [Issue #17](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub/issues/17) |

---

## 与其他文档的关系

- [README.md](README.md)：官方可核验主体的免费 API 与 Coding Plan 主指南；现有排名暂时保持不变。
- [LLM_API_Providers_All.md](LLM_API_Providers_All.md)：中大型模型 API 提供商名单。
- [Third_Party_API_Relays.md](Third_Party_API_Relays.md)：第三方中转服务商最终推荐名单；未收录及原因放在文末。
- 本文件：第三方中转服务商全量汇总底稿，保存所有候选、标记、来源和待核项。

新增第三方中转情报时，请至少提供：服务链接、免费额度证明、运营主体线索、速率限制、数据处理说明，以及奖励/充值/邀请机制；站主自荐必须主动声明。
