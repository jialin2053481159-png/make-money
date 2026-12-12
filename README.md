# make-money：能赚钱的开源项目清单

> 调研日期：2026-12-12。星数与最近更新时间均于当日用 GitHub 搜索接口逐个核实（`search_repositories`），不是凭记忆填写。星数会变化，以仓库页面为准。
>
> **先说清**：没有任何开源项目能保证赚钱。真正赚钱的是「工具 + 具体客户/内容/服务」，不是把仓库 clone 下来就躺赚。本清单排除刷量、刷广告、诈骗、搬运洗稿、绕风控类项目。凡名字带 MoneyPrinter 的，也只是生成工具，收入取决于内容质量与平台规则。

## 最适合当前情况的优先级

当前已有：抖音 AI 虚拟人物「小满」账号、Colab Tesla T4、Kaggle P100（每周 30 GPU 小时）、Gmail/GitHub 已连接。按「离钱最近、门槛最低」排序：

1. **ComfyUI + GPT-SoVITS/CosyVoice + MuseTalk/LivePortrait**：直接提升小满视频质感、固定声线与口型，先把账号做起来。
2. **MoneyPrinterTurbo / ShortGPT**：批量做选题验证与素材草稿，但不要低质批量发布、不要搬运。
3. **n8n / Dify**：给小商家做自动化与 AI 客服/知识库服务，是最现实的接单方向。
4. **Crawl4AI / Firecrawl + faster-whisper**：做数据采集、竞品监测、字幕转写等可收费的小服务。
5. **SaaS 模板 + Supabase**：有明确付费用户想法后再做，不要先做产品再找客户。

---

## 一、AI 内容生产（离小满账号最近）

| 项目 | 星数（2026-12-12） | 最近更新 | 能怎么赚钱 | 门槛 | 风险/注意 |
|---|---:|---|---|---|---|
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 150,937 | 2026-12-12 | 节点式 AI 生图/生视频工作流；做封面、人物一致性、风格 LoRA，接单做图/做视频素材，或卖工作流模板 | 中：需 GPU、学节点与模型管理；已有免费 T4/P100 可跑 | 模型与 LoRA 各有许可证，商用前逐个核；真人脸/声音须授权，AI 内容要标识 |
| [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 165,423 | 2026-12-12 | 老牌 SD 生图界面；头像、海报、商品图、风格图接单 | 中低：生态大、教程多；需 GPU | 同质化严重，靠审美与选题赚钱；注意模型许可证 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | 148,840 | 2026-12-12 | 输入主题一键生成短视频（文案、配音、字幕、素材合成）；做知识类/故事类账号、给商家做产品短视频 | 低：Python + 大模型 API；素材与配音可能产生成本 | 低质批量号易被限流；素材版权、AI 标识、平台原创规则必须遵守；不能保证播放与收入 |
| [RayVentura/ShortGPT](https://github.com/RayVentura/ShortGPT) | 8,258 | 2026-12-11 | YouTube Shorts/TikTok 自动化实验框架；快速验证选题与脚本结构 | 中：实验性项目，需自己改代码 | 活跃度与稳定性弱于 MoneyPrinterTurbo；只作草稿/验证，不建议全自动发号 |
| [bilibili/GPT-SoVITS](https://github.com/bilibili/GPT-SoVITS) | 64,529 | 2026-12-12 | 少量语音训练 TTS/声音克隆；给虚拟人物固定声线、做有声书/配音服务 | 中：需 GPU 与干净录音；已有免费 GPU | **只能克隆自己或已授权的声音**；冒充他人声音有法律与平台风险 |
| [QwenAudio/CosyVoice](https://github.com/QwenAudio/CosyVoice) | 24,716 | 2026-12-12 | 多语言语音生成；小满原声、旁白、客服语音、数字人配音 | 中：部署与推理需 GPU | 同上，声音授权；商用核模型许可证 |
| [fishaudio/fish-speech](https://github.com/fishaudio/fish-speech) | 34,120 | 2026-12-12 | 高质量开源 TTS；配音、有声内容、语音产品原型 | 中 | 声音授权与许可证 |
| [TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk) | 7,201 | 2026-12-11 | 实时口型同步；让小满开口说话、做数字人口播视频接单 | 中高：需 GPU 与视频管线整合 | 数字人须标识 AI；不得冒充真人带货/交友 |
| [KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | 19,735 | 2026-12-11 | 人像驱动动画；表情迁移、虚拟人物短剧镜头 | 中高 | 肖像授权；避免做真人换脸类内容 |
| [rany2/edge-tts](https://github.com/rany2/edge-tts) | 12,780 | 2026-12-11 | 免费神经语音合成 + 字幕；短视频旁白、批量配音草稿 | 低 | 依赖微软在线服务，稳定性与商用条款需留意；正式声线建议自训练 |
| [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 27,443 | 2026-12-12 | 高速语音转文字；字幕服务、会议纪要、视频拆解与选题库 | 低中：CPU 可跑小模型，GPU 更快 | 转写他人内容须注意版权，只做自己有权处理的内容 |

## 二、自动化与 AI 服务（最现实的接单方向）

| 项目 | 星数 | 最近更新 | 能怎么赚钱 | 门槛 | 风险/注意 |
|---|---:|---|---|---|---|
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | 213,881 | 2026-12-12 | 可视化工作流自动化；给商家做订单通知、客服分流、表格/邮箱/社媒自动化，按项目或月维护收费 | 中：需部署与理解 API；可先自托管练手 | **fair-code（Sustainable Use License），不是完全自由商用**；给客户做内部自动化通常可行，但转售/托管成竞品服务前必须读许可证 |
| [langgenius/dify](https://github.com/langgenius/dify) | 162,870 | 2026-12-12 | LLM 应用/RAG/Agent 平台；给企业做知识库客服、内部问答、行业助手 | 中：Docker 部署 + 模型 API 成本 | **改版 Apache 2.0**，多租户商业托管与去品牌有限制，商用前读许可证 |
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | 43,579 | 2026-12-12 | 社媒排期与多平台发布工具；给商家做内容排期代运营 | 中：部署 + 各平台 API 授权 | 平台 API 政策与账号风控；不要做刷量、自动评论轰炸 |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 61,761 | 2026-12-12 | 多 Agent 编排框架；做调研、报告、客服等 Agent 服务原型 | 中高：Python 开发 | 模型调用成本、结果可靠性需人工复核；不要承诺全自动赚钱 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 123,258 | 2026-12-12 | 让 AI 操作浏览器完成网页任务；做合规的表单/后台自动化服务 | 中高 | **严禁绕验证码/风控、刷量、抢购囤货等违规用途**；只做自己账号与客户授权的流程 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | 95,455 | 2026-12-12 | RAG 检索引擎；企业文档问答、售后知识库私有化部署收费 | 中高：部署较重 | 数据隐私与客户文档保密；部署成本 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,846 | 2026-12-12 | 自托管 AI 聊天界面（接 Ollama/OpenAI API）；给团队搭内部 AI 门户 | 低中 | 本身不产生收入，靠部署/培训/维护服务收费；核许可证与品牌条款 |

## 三、数据采集与分析（可卖小服务）

| 项目 | 星数 | 最近更新 | 能怎么赚钱 | 门槛 | 风险/注意 |
|---|---:|---|---|---|---|
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | 88,877 | 2026-12-12 | 网页抓取转 LLM 可用数据；竞品价格监测、舆情/选题采集、数据清洗服务 | 中：Python | 遵守 robots 与网站条款，不抓个人隐私、不绕付费墙、不高频打站 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 219,496 | 2026-12-12 | 网站转 Markdown/结构化数据 API；给 AI 产品做数据层、接数据采集单 | 中：自托管或用其云服务 | 同上；云服务额度与成本 |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 214,762 | 2026-12-12 | 音视频下载工具；仅用于自己作品备份、已授权素材整理、学习拆解 | 低 | **下载不等于可搬运发布**；版权与平台条款风险高，不做搬运号 |

## 四、SaaS 与数字产品（有客户再做）

| 项目 | 星数 | 最近更新 | 能怎么赚钱 | 门槛 | 风险/注意 |
|---|---:|---|---|---|---|
| [mickasmt/next-saas-stripe-starter](https://github.com/mickasmt/next-saas-stripe-starter) | 3,020 | 2026-12-10 | Next.js SaaS 起步模板（用户、组织、后台、Stripe）；快速做付费小工具 | 高：需前端/后端与支付合规 | 国内收款、税务、备案需另行解决；先验证付费需求 |
| [supabase/supabase](https://github.com/supabase/supabase) | 115,905 | 2026-12-12 | Postgres 后端平台（数据库、Auth、存储）；给 SaaS/小程序做后端，省开发成本 | 中高 | 云服务费用与数据合规；自托管运维 |
| [twentyhq/twenty](https://github.com/twentyhq/twenty) | 62,161 | 2026-12-12 | 开源 CRM（Salesforce 替代）；给小团队部署/定制 CRM 收费 | 中高 | AGPL 等许可证义务，商用前核；客户数据安全 |
| [formbricks/formbricks](https://github.com/formbricks/formbricks) | 13,365 | 2026-12-12 | 开源问卷/体验管理；给商家做调研、NPS、表单系统部署 | 中 | 隐私与数据存储合规 |
| [documenso/documenso](https://github.com/documenso/documenso) | 16,071 | 2026-12-12 | 开源电子签名（DocuSign 替代）；合同签署系统部署服务 | 中高 | 电子签名法律效力因地区而异，不能乱承诺 |
| [umami-software/umami](https://github.com/umami-software/umami) | 40,738 | 2026-12-12 | 隐私友好网站分析；给站长/商家部署统计、做增长报表 | 中低 | 本身免费，靠部署与报表服务收费 |
| [invoiceninja/invoiceninja](https://github.com/invoiceninja/invoiceninja) | 10,676 | 2026-12-12 | 发票/报价/项目计时系统；给自由职业者/小公司部署财务工具 | 中 | source-available 许可证；财务数据安全 |

## 明确不推荐 / 排除

- **FujiwaraChoki/MoneyPrinterV2**（32,704 星，2026-12-11 更新）：主打全自动联盟营销/发帖赚钱，极易触碰平台垃圾内容与联盟规则，账号与收款风险高，不推荐。
- 刷广告挂机、刷量互关、自动评论轰炸、抢福袋脚本、绕验证码/风控、搬运去水印、真人换脸/声音冒充：违规或诈骗风险，全部排除。
- 任何要求先交会员费/代理费/保证金才能提现的「赚钱项目」：按诈骗处理。

## 落地顺序建议（30 天）

1. 第 1 周：ComfyUI + CosyVoice/GPT-SoVITS 跑通小满固定形象与声线；MoneyPrinterTurbo 只做草稿验证。
2. 第 2 周：n8n 自托管，做出 3 个可演示的商家自动化案例（新订单通知、评论汇总、日报生成）。
3. 第 3 周：Dify 做一个行业知识库演示（如早餐店/小商家客服），录演示视频发抖音/朋友圈找客户。
4. 第 4 周：Crawl4AI + faster-whisper 做竞品选题监测，沉淀成小满选题库的数据来源。

收入现实预期：内容号靠播放/带货/商单，周期以月计；自动化接单靠客户，单笔通常几百到几千元且需交付维护。不要借钱、不要绑卡试用、不要买课买代理。
