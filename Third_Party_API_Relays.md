# 第三方中转服务商推荐名单

> 📅 最后更新：2026-11-28
> 📂 所属项目：FreeLLM-API-KeyHub
> 📝 定位：第三方自建/聚合 API 中转服务商推荐名单；全量候选见 [Third_Party_API_Relays_All.md](Third_Party_API_Relays_All.md)。

本名单用于从全量第三方中转底稿中筛选相对可查、规则相对清楚的节点。收录不等于绝对安全或官方背书；使用OSINT前仍需自行核实。本仓库不提供 API Key、账号标识或缓存研究数据；批量抓取内容会清除邀请信息，issue/PR 有效投稿与维护者自有的邀请链接按规则保留。

本文件是第三方中转服务商的**最终推荐名单**。后续所有新增或待核候选先写入 [Third_Party_API_Relays_All.md](Third_Party_API_Relays_All.md)，符合推荐条件后再迁入本文件；未收录及原因统一放在本文件末尾。

第三方中转模型调用服务提供商信息仅供参考；本仓库未收取任何费用（不因登记、展示或排序向相关服务商收费），也不对其收费、额度、稳定性、资金安全、数据处理或合规性作担保。请注意风险（资金、数据与稳定性风险），使用前自行核实官方规则；欢迎通过 issue 反馈意见，核实后处理。

当前 README.md 已收录的大模型服务提供商（OpenRouter、Inference.net、DMXAPI、数眼智能）暂不迁入本名单，也不在本名单重复登记，以免影响 README 现有排名与条目位置。

---

## 标记说明

| 标记 | 含义 |
| --- | --- |
| `[已核验]` | 已通过官方页面、主体信息和规则页交叉核验。 |
| `[初步核验]` | 已找到可追溯来源，但尚未完成主体与规则页的交叉核验。 |
| `[未核验]` | 免费额度来自提交或旧文档，当前仍缺少可核验的官方依据。 |
| `[站主自荐]` | 提交者声明与该服务存在运营关系。 |
| `[限制]` | 存在共享额度、严格限速、可选充值、额度有效期等待注意条件。 |
| `[高风险]` | 存在多级邀请、冻结奖励、诱导充值、主体不明等待核风险。 |

排序按证据质量分层：主体可查、规则清楚的节点靠前；初步核验节点居中；个人小节点和未核验节点靠后。`T1/T2/T3` 仅表示信息透明度，不构成使用推荐。

---

## 服务商名单

| 层级 | 服务商 | 链接 | 类型 | 免费额度（公开依据） | 主体可查性 | 状态 | 初步备注 | 来源 | 核实日期 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | NovAI | [https://aiapi-pro.com/transparency.html](https://aiapi-pro.com/transparency.html) | API 聚合/网关 | `$2` 注册额度（14 天有效）；5 个免费模型；免费层 10 次/天、5 RPM | 主体与运营关系待核 | `[初步核验]` `[限制]` | 官方 `llms.txt` 已列明免费层规则；充值后免费模型不限请求频率，图像/视频输出水印规则变化 | [llms.txt](https://aiapi-pro.com/llms.txt)、[PR #11](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub/pull/11) | 2026-11-28（官网文本） |
| T3 | AI-ROUTER | [https://ai-router.dev/cn/](https://ai-router.dev/cn/) | 自建中转 | 普通新用户 5U 可用奖励；15U 冻结奖励随 API 使用释放 | 运营主体待核 | `[未核验]` `[高风险]` | 当前公开方案含三级邀请奖励和冻结奖励，需重点核验实际规则 | [PR #5 diff](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub/pull/5) | 2026-07-22（PR 日期） |
| T3 | AiHubMix | [https://aihubmix.com/](https://aihubmix.com/) | 聚合中转 | 多款模型永久免费（原全量清单描述） | 主体未核验 | `[未核验]` | 原全量清单标注为典型聚合中转；需补充当前官方规则页 | [LLM_API_Providers_All.md](LLM_API_Providers_All.md) | 2026-06-06（原全量清单日期） |
| T3 | onomeo | [https://onomeo.com/zh/models](https://onomeo.com/zh/models) | 个人自建聚合网关 | 约 30 个免费模型；12 次/分钟、30 次/5 小时；全站免费次数共享 | 个人站，站主自荐 | `[初步核验]` `[站主自荐]` `[限制]` | 可选付费；上游数据训练策略因模型而异；公测稳定性待核 | [PR #8](https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub/pull/8) | 2026-10-06（PR 自述核实日期） |

---

## 暂不迁入名单

以下服务已在 README.md 收录，按当前要求暂不在本名单重复登记：OpenRouter、Inference.net、DMXAPI、数眼智能 (DataEye)。其排名和条目位置保持不变；后续如决定迁移，应先同步调整 README 的排名说明。

---

## 未收录及原因

2026-11-28 使用多个子 agent 和 ChatGPT 内置浏览器/HTTP 只读访问下列站点；未登录、未注册、未充值、未调用 API。

| 项目 | 链接 | 核查结果（2026-11-28） | 后续条件 |
| --- | --- | --- | --- |
| l7shop | [https://l7shop.xyz](https://l7shop.xyz) | 首页与公开 API 可访问；模型列表为按 token 付费的 `0.05x`-`0.20x` 倍率，不是免费额度；注册前端有 `promo_code` 字段但未公开赠送数值；仅见 QQ 联系方式，未见公司主体、备案或完整条款；公开配置显示 `affiliate_enabled=true`、`risk_control_enabled=false`。[公开设置](https://l7shop.xyz/api/v1/settings/public)、[模型列表](https://l7shop.xyz/api/v1/model-plaza) | 补充公开赠送金额、适用模型、有效期、领取条件、运营主体和完整条款后再评估 |
| Muse AI | [https://muse.ai](https://muse.ai) | 站点为 Meta 的 Muse 个人 AI agent；[sitemap](https://muse.ai/sitemap.xml) 未见 API/docs/pricing/free 页面；`/business` 的 free 指网页产品免费，不是 API token；issue 所称“每周 1 亿 token”和邀请码 `TM5GYN` 未找到官方来源。`dev.meta.ai` 页面本次连接失败 | 提供官方 API 文档、明确 API 免费额度、有效期和邀请规则后再评估；邀请码本身不作为拒绝理由 |
| 非线智能 (NoneLinear) | [https://nonelinear.com/](https://nonelinear.com/) | 有 [OpenAI/Anthropic 兼容 API 文档](https://docs.nonelinear.com.cn/quickstart)；首页“免费试用”点击后为客服微信二维码，未给出额度、模型、期限或领取条件；模型与价格需登录查看；[计费文档](https://docs.nonelinear.com.cn/faqs/billing) 仅说明按量计费，并提示可能出现超额 | 公开可量化免费规则、完整主体与充值/退款条款后再评估 |
| ShareAI | [https://shareai.now/](https://shareai.now/) | 有公开 API 文档和完整公司信息（HeyShare SRL，Tax ID 52317169）；未见普通用户通用免费额度；`€250` 仅面向最多 10 个入选开源项目；促销积分仅为条款中的酌情发放；积分不可退款、一年内过期、不可转让，支持可选自动续充。[Open Source Pilot](https://shareai.now/opensource-pilot/)、[积分条款](https://shareai.now/legal/supplemental-credit-terms/) | 提供普通用户可领取的固定免费额度或免费模型后再评估 |
| Sourceful | [https://www.sourceful.com/](https://www.sourceful.com/) | 未发现公开 LLM API；产品为品牌视觉/图像生成 Web 工具；[定价页](https://www.sourceful.com/pricing) 的一次性 40 credits（约 20 张图）不是 API token；公司主体 Sourceful Ltd 可核验；条款禁止转让和封装转售 | 与 LLM API/中转定位不符，除非新增公开 LLM API 与免费规则，否则不评估 |

---

## 与其他文档的关系

- [README.md](README.md)：官方可核验主体的免费 API 与 Coding Plan 主指南；现有排名暂时保持不变，已收录服务商不在本名单重复登记。
- [LLM_API_Providers_All.md](LLM_API_Providers_All.md)：中大型模型 API 提供商名单。
- [Third_Party_API_Relays_All.md](Third_Party_API_Relays_All.md)：第三方中转服务商全量汇总底稿。
- 本文件：第三方自建/聚合中转服务商最终推荐名单，未收录及原因放在末尾。

新增第三方中转情报时，请至少提供：服务链接、免费额度证明、运营主体线索、速率限制、数据处理说明，以及奖励/充值/邀请机制；站主自荐必须主动声明。
