# 羊毛团公开资料快照

> 这是网站公开资料的快照。没有明确额度或当前条件时，记为未核实。
> 最新核验日期（单项见下文）: 2027-01-01
> [原始公开索引](https://ymtuan.live/llms.txt)

## 免费 AI 目录

- [查看网站上的此栏目](https://ymtuan.live/free-ai)

- [商汤小浣熊](https://ymtuan.live/free-ai#raccoon-daily) — 个人免费版每日可领取 300 积分，限标准模型；需当天 24:00 前手动领取，每笔领取后 7 天有效、独立到期。
  [羊毛团操作教程](https://ymtuan.live/blog/raccoon-daily) · 中国站个人免费版 · 登录后在每日积分弹窗或设置-资源用量领取；当天未领不补，旧客户端先升级。 · [官方规则](https://www.xiaohuanxiong.com/pricing) · 核验: 2027-01-01

- [商汤小浣熊 · 上线礼包最高 6000 积分](https://ymtuan.live/free-ai#raccoon-newuser-bonus) — 2026-12-25 至 2027-03-25 新人任务期间，首次注册得 3000 奖励积分，首次登录桌面端再得 3000；本上线礼包每账号上限 6000，奖励积分自到账起 1 年有效；受邀任务奖励另算。
  商汤小浣熊新注册用户（桌面端奖励需指定版本） · 注册后在活动页核对进度，再用当前桌面端首次登录；奖励自动到账，1 年内用完。 · [官方规则](https://xiaohuanxiong.com/events/tasks) · 核验: 2027-01-01

- [阿里云百炼 · 新人模型额度](https://ymtuan.live/free-ai#bailian-new-user) — 实名认证并首次开通后按模型发放免费额度，通常 90 天；不是一笔通用额度，各模型额度分开。耗尽默认转按量，可在控制台预设「用完即停」。
  华北 2（北京），实名认证且首次开通的新用户 · 进控制台「免费额度」逐模型看余量，开启「用完即停」再发测试请求。 · [官方规则](https://help.aliyun.com/zh/model-studio/new-free-quota/) · 核验: 2027-01-01

- [Cloudflare Workers AI](https://ymtuan.live/free-ai#workers-ai-daily) — 每天共用 10,000 Neurons（不是 1 万 tokens），UTC 0 点刷新；免费计划超额即失败，部分模型要求绑定付费方式。
  Cloudflare Workers Free 账号 · 在控制台选免费计划可用模型跑一次，看这次用了多少 Neurons。 · [官方规则](https://developers.cloudflare.com/workers-ai/platform/pricing/) · 核验: 2027-01-01

- [七牛 · 新人 300 万 Token 资源包](https://ymtuan.live/free-ai#qiniu-newuser-pack) — 未用过推理服务的新客，使用并产生计费后系统自动发放 300 万 Token 资源包，可能延迟约 1 小时到账——不是注册即领。资源包耗尽转按量计费，余额不足则停用，不是零支出。
  未用过七牛推理服务的新客 · 确认资格后先跑一笔产生计费，等资源包到账再核对是否从包内扣。 · [官方规则](https://developer.qiniu.com/aitokenapi/12898/ai-token-api-pricing) · 核验: 2027-01-01

- [硅基流动 · 特定模型免费](https://ymtuan.live/free-ai#siliconflow-free-models) — 定价表只给具体标免费的型号免费输入输出（如 Hunyuan-MT-7B）；只保证列名的型号，别外推成全平台免费。
  硅基流动账号；部分能力或需实名 · 在定价表找标免费的型号，先调一次确认不计费再用。 · [官方规则](https://siliconflow.cn/pricing) · 核验: 2027-01-01

- [OpenCode · 具名型号限时免费](https://ymtuan.live/free-ai#opencode-free-models) — 官方 Console 当前列出一批输入/输出均标 Free 的聊天模型；免费聊天模型需在 OpenCode 内使用，其他客户端需付费模型或 Go，列表外类型不含免费。
  OpenCode 用户；限免型号以官方列表为准 · 在 OpenCode 的 /models 选当前 Free 型号；换 API 或其他客户端前先核对官方列表。 · [官方规则](https://opencode.ai/docs/console/models/) · 核验: 2027-01-01

- [OpenRouter · 免费模型路由](https://ymtuan.live/free-ai#openrouter-free-routes) — openrouter/free 自动路由到当前可用免费模型；免费模型共享 20 RPM，未累计购买 10 credits 为每日 50 次、达到后为每日 1000 次，UTC 重置；可用型号会变化。
  OpenRouter 账号；免费路由按账号限 · 直接用 openrouter/free 或具体 :free 型号试调，并用 GET /api/v1/key 查 free_model_daily_requests。 · [官方规则](https://openrouter.ai/docs/api_reference/limits) · 核验: 2027-01-01

- [Gemini API · 免费档](https://ymtuan.live/free-ai#gemini-dev-free) — 部分模型的输入和输出免费，额度因模型和项目而异；免费档提交的内容可能用于改进产品。
  仅支持的国家和地区 · 在 AI Studio 选定价表标免费的模型试做摘要。 · [官方规则](https://ai.google.dev/gemini-api/docs/pricing) · 核验: 2027-01-01

- [云工开物 · 学生 300 元云资源券](https://ymtuan.live/free-ai#aliyun-student-voucher) — 通过阿里云学生认证的中国高校在校生，每 12 个月可领 1 张 300 元云工开物券；券自领取起 1 年有效，每日数量有限，仅抵扣动态指定的公共云规格，超出部分自费。
  通过阿里云学生认证的中国高校在校生 · 完成学生认证后到学生权益页领券，结算页确认实际抵扣再下单。 · [官方规则](https://university.aliyun.com/action) · 核验: 2027-01-01

- [七牛 Conatus 免费模型](https://ymtuan.live/free-ai#qiniu-conatus-daily) — 实名用户每日 1 亿 Token，单笔到账充值大于 100 元后每日 10 亿；同账号 API Key 共享，北京 0 点重置不结转；本期仅消耗免费额度，用尽拒绝且不扣费；活动至 2027-01-31 23:59。
  登录、实名且未受风控的七牛账号 · 控制台完成实名认证，创建 API Key，用模型 ID qiniu/conatus-free 调用；留意充值提升额度的门槛是单笔大于 100 元的到账充值，买资源包或订阅不算。 · [官方规则](https://www.qiniu.com/ai/free-models/conatus-2026) · 核验: 2027-01-01

- [扣子/TRAE 轻量版 · 每日登录 60 分](https://ymtuan.live/free-ai#coze-daily-login) — TRAE 轻量版（原扣子）受邀个人版用户每日登录得 60 活动积分，每账号每日一次；每笔自发放起 1 天有效、逐日独立，企业版不参与，活动不定期开放。
  [羊毛团操作教程](https://ymtuan.live/blog/coze-daily-login) · 符合资格的个人版用户 · 登录 TRAE 轻量版后按页面或账户提示查看并当天使用；看不到入口即当前未受邀。 · [官方规则](https://docs.coze.cn/guides_coze_points_activity_rules) · 核验: 2027-01-01

- [魔搭 · 每日魔粒](https://ymtuan.live/free-ai#modelscope-daily-moli) — 魔搭官方「赚魔粒」页面在列：注册登录后可通过每日发放、开源贡献、信息完善、社区互动、邀请拉新等渠道获得魔粒，具体每日数额与清零规则以平台当期页面为准（原「每日 200、绑阿里云加 50」数额本轮公开页未见重申）。
  魔搭注册用户；绑阿里云账号有加成 · 登录后到「我的魔粒—赚魔粒」看当期各渠道数额再领；新注册另有免费 GPU/CPU 算力（见平台首页）。 · [官方规则](https://modelscope.cn/magicube/usage?tab=earn) · 核验: 2027-01-01

- [云知声 U Plan · Free 档](https://ymtuan.live/free-ai#unisound-uplan-free) — U Plan Free 档免费领，含 U2-Flash/U2-Med 等模型，按周给额度（套餐表写每周 2500 积分）。
  [羊毛团操作教程](https://ymtuan.live/blog/unisound-uplan-free) · 云知声 U Plan 账号 · 套餐页领 Free 档，按周给的额度适合轻量持续用。 · [官方规则](https://maas.unisound.com/docs/token-plan/overview) · 核验: 2027-01-01

- [OrcaRouter · 免费模型池](https://ymtuan.live/free-ai#orcarouter-free) — 官方确认轮换 $0 免费模型池；当前公开目录可见 deepseek/deepseek-v4.1-flash-1214-free 与 z-ai/glm-5.3-flash-free。常驻免费面向有实绩账户：owner 关联有历史 GitHub 或工作区有任意付费，新 GitHub 账号有等待期，具体速率以端内为准。
  OrcaRouter 账号；常驻免费需绑有历史 GitHub 或工作区有付费 · 先在 offers 或模型 API 核对当前 free 后缀型号再调；被拒绝时检查 GitHub 历史或付费资格，不按旧型号和旧速率外推。 · [官方规则](https://www.orcarouter.ai/offers) · 核验: 2027-01-01

- [BazaarLink · 免费模型池](https://ymtuan.live/free-ai#bazaarlink-free) — 当前免费池 5 款模型，注册建 key 无需信用卡；无余额账号 10 RPM、每日 60 weighted units，有余额账号 20 RPM、每日 120，所有免费模型共享，UTC 0 点重置，账号并发 2。
  BazaarLink 账号；注册无需信用卡 · 用 auto:free 或当前 :free 型号小量测试；超额后等 UTC 重置或在启用 fallback 且有余额时按付费继续。 · [官方规则](https://bazaarlink.ai/free) · 核验: 2027-01-01

- [Freebuff · 免费编程 agent](https://ymtuan.live/free-ai#freebuff-free-hours) — 官方称由广告资助，所有用户可免费不限量使用其编程模型，无需信用卡、API key 或订阅；低广告费率地区或 VPN 可能为 limited mode，广告会参考近期工作内容。
  Freebuff 用户；广告资助 · 安装后当日常编程助手用；敏感项目注意广告定向，追求免广告或第三方模型再看付费档。 · [官方规则](https://freebuff.com/blog/how-is-freebuff-free) · 核验: 2027-01-01

- [讯飞 AStudio · 新客 1000 分 + 体验版每日 100 分](https://ymtuan.live/free-ai#iflytek-astudio) — 两条并存：新用户注册认证领 1,000 分（有效期以页面/客户端为准）；体验版每日登录领 100 分，积分当日有效、过期清零。不要写成每日 1,100。
  讯飞 AStudio 新用户 · 新客先完成注册认证领 1,000 分；之后每日登录领 100 分，体验版积分当天用完，避免过期清零。 · [官方规则](https://agent.xfyun.cn/studio-guide/pricing) · 核验: 2027-01-01

- [Today AI · 新注册 3 亿 Tokens + 3 个月 Pro](https://ymtuan.live/free-ai#todayai-newuser) — 新注册送 3 亿 Tokens 和 3 个月 Pro 产品权益；这是产品内权益不是通用 API 余额，两者有效期不一定相同。
  Today AI 新注册用户 · 注册后分别看 tokens 额度和 Pro 权益的到账与有效期。 · [官方规则](https://todayai.cn/) · 核验: 2027-01-01

- [AMD Token Factory · 开发试用](https://ymtuan.live/free-ai#amd-tokenfactory) — 提供有上限的开发试用额度，用于原型和评估，不是生产服务。
  AMD Token Factory 开发者 · 开发试用跑通原型即可，别当生产 API 用。 · [官方规则](https://amd-aim.github.io/radeon-cloud-docs/guides/token-factory/) · 核验: 2027-01-01

- [蚂蚁百灵 · 每月 10 元抵扣券](https://ymtuan.live/free-ai#antling-monthly-voucher) — 每月 1 日向新计费平台的计费账户发 10 元抵扣券，不是注册当天领现金。
  蚂蚁百灵新计费平台计费账户 · 每月 1 日到账户看券到账并用于抵扣。 · [官方规则](https://developer.ant-ling.com/zh-CN/docs/getting-started/changelog/billing-upgrade/) · 核验: 2027-01-01

- [华为云码道 · 每日签到 50/100/150 分](https://ymtuan.live/free-ai#huawei-codearts-checkin) — 华为云码道每日签到活动：活动期 2026-10-27 至 2027-02-28 23:59:59，每日签到按档赠 50/100/150 积分。
  华为云码道积分计费模式个人版用户 · 登录华为云码道，进入签到活动页完成每日签到领取对应档积分。 · [官方规则](https://support.huaweicloud.com/offers-codeartsagent/codeartsagent_offers_0004.html) · 核验: 2027-01-01

- [Meoo · 每日登录赠分（免费档 500）](https://ymtuan.live/free-ai#meoo-daily) — 官方定价页：所有用户每日首次登录赠积分，按档 FREE 500 / Lite 1000 / Pro 1500 / Max 2000；免费档实为每日 500，不是 2000。套餐随赠积分每月发放、一个月有效；积分包增购仅限付费档。
  Meoo 所有用户 · 每日首次登录自动到账；免费档按每日 500 规划用量，需要更多看是否升档。 · [官方规则](https://docs.meoo.com/pricing) · 核验: 2027-01-01

- [NVIDIA NIM · 开发者试用](https://ymtuan.live/free-ai#nvidia-nim-trial) — 开发者计划成员可免费用托管端点做原型评估，不保证上百款模型商用免费。
  NVIDIA 开发者计划成员 · 加开发者计划后用托管端点做原型；商用另核许可。 · [官方规则](https://docs.api.nvidia.com/nim/docs/product) · 核验: 2027-01-01

- [果办 OfficeAce · 首次注册 300 分](https://ymtuan.live/free-ai#officeace-newuser) — 果办 OfficeAce 个人体验版：首次注册登录赠 300 积分（限时运营活动权益，额度规则以页面为准，可能随运营调整）；体验版本身 ¥0。
  首次注册果办 OfficeAce 的用户 · 注册果办 OfficeAce（小程序/客户端）领取首次注册 300 积分；与每日登录 50 分是两笔独立权益。 · [官方规则](https://www.huaweicloud.com/product/officeace.html) · 核验: 2027-01-01

- [OfficeAce · 每日登录 50 分](https://ymtuan.live/free-ai#officeace-login) — 果办 OfficeAce 个人体验版：每日登录赠 50 积分，当日有效（限时运营活动权益，可能随运营调整）。
  OfficeAce 免费档用户 · 在果办 OfficeAce 小程序/客户端每日登录领 50 积分当天用；属限时活动，尽早使用。 · [官方规则](https://www.huaweicloud.com/product/officeace.html) · 核验: 2027-01-01

- [openKylin · Token 中心每日签到](https://ymtuan.live/free-ai#openkylin-checkin) — 3.0 预装 Token 中心，登录并绑设备后可每日签到领 Token（数量以客户端为准）。
  openKylin 3.0 预装 Token 中心用户 · 登录 Token 中心绑设备后每日签到。 · [官方规则](https://www.openkylin.top/news/4131-cn.html) · 核验: 2027-01-01

- [Perch · Starter 每月 20 USD 等值用量](https://ymtuan.live/free-ai#perch-starter) — 免费 Starter 档每月提供最高 20 USD 等值产品内用量（FAQ 以 20000 PT 计），不是现金也不是外部 API 额度。
  Perch Starter 免费档 · 用 Starter 档跑产品内功能，每月额度看 PT 用量。 · [官方规则](https://www.perchai.app/pricing) · 核验: 2027-01-01

- [千问办公 · 免费版每月 100 分](https://ymtuan.live/free-ai#qianwen-office-daily) — 官方定价页：符合条件的个人免费版账号每月 1 日赠 100 积分、当月有效，属限时权益——不是每日登录 100 分；首次注册另赠 300 通用积分（3 个月有效）。积分用尽可等次月套餐发放或升级会员。
  千问办公个人免费版用户 · 注册登录后无需每日签到：每月 1 日自动到账 100 分，当月用完即止。 · [官方规则](https://qwenwork.cn/pricing) · 核验: 2027-01-01

- [Qoder · 新人两周 Pro + 300 Credits](https://ymtuan.live/free-ai#qoder-newuser) — 新人享两周 Pro 体验和 300 Credits（不是每日额度）；邀请奖励另列。官方活动文档：每天可在客户端主动领 100 通用 Credits（每笔 30 天有效、每日 10:00 开新一轮），但 2026-11-19 起仅限试用期、个人付费订阅及会员卡用户——体验版（免费）用户不能领；新人两周 Pro 试用期内可领。
  Qoder 新注册用户 · 注册领两周 Pro 和 300 Credits；邀请奖励是另一套。 · [官方规则](https://docs.qoder.cn/product-overview/billing-description) · 核验: 2027-01-01

- [微信 CloudBase · AI 成长计划第三期](https://ymtuan.live/free-ai#wechat-cloudbase-aigrowth) — 微信 CloudBase AI 成长计划第三期（2027-01-01 至 2027-06-30）：报名审核通过后按环境发放 6 个月个人版环境或 ¥120 代金券，并可领取 AI 资源包——文本 10 亿 tokens、图片 10 万张、视频 14 亿 tokens（需分别领取，有效期 6 个月）；仅限小程序基础库/云函数/云托管/CloudBase 控制台调用，单次输入上限 5 万 tokens。
  第三期报名审核通过用户 · 走指定小程序/云开发渠道报名，成功后看 6 个月有效期。 · [官方规则](https://docs.cloudbase.net/ai/ai-inspire-plan) · 核验: 2027-01-01

- [WPS 灵犀 · 月 800 智点 + 连签每日 200](https://ymtuan.live/free-ai#wps-lingxi) — 两套不合并：体验版每月 800 智点；日常签到连续第 7 天起每日 200。别把月额度和签到加一起。
  WPS 灵犀体验版用户 · 体验版按月领 800；签到是另一套，连签第 7 天起每日 200。 · [官方规则](https://www.lingxi.cn/docs) · 核验: 2027-01-01

- [MonkeyCode · 新注册 5000 积分](https://ymtuan.live/free-ai#monkeycode-newuser) — MonkeyCode 新注册赠 5000 积分；另有每日签到 100 积分、邀请 5000/人。注意：2026-12-11 起普通会员无法新建云端任务、已有云端任务 14 天后回收（仅付费会员可建），积分在云端的使用价值受限；共享免费模型池每日投放，耗尽后正常扣积分。
  [羊毛团操作教程](https://ymtuan.live/blog/monkeycode-newuser) · MonkeyCode 新注册用户（基础版） · 新注册领 5000 积分，并每日签到领 100 积分；注意普通会员云端任务限制，用共享免费池时 10:00 投放耗尽后会转扣积分。 · [官方规则](https://github.com/chaitin/MonkeyCode/blob/main/frontend/doc.md) · 核验: 2027-01-01

- [Kilo Code · Auto Free 免费模型](https://ymtuan.live/free-ai#kilo-code-autofree) — 开源编程 agent（VS Code/CLI/桌面端）的 Auto Free 档自动路由到当期最佳免费模型，无需信用卡、可能限速；别把其他默认后台模型当免费。注意：Auto Free 可能路由到「会记录 prompt 并用于改进服务」的提供商（特别是 NVIDIA 免费端点），官方明示不要提交个人或机密数据。
  Kilo Code 用户；无需信用卡 · 在模型选择器用 Auto Free 档的免费模型；不要向其提交机密内容，要更稳或更私密换付费或自己 Key。 · [官方规则](https://kilo.ai/docs/getting-started/using-kilo-for-free) · 核验: 2027-01-01

- [商汤 Token Plan · 公测 ¥0/月](https://ymtuan.live/free-ai#sensenova-tokenplan) — 公测期免费，覆盖 SenseNova 6.9 Flash 与 U1.6 Lite，最多20个API Key；单模型1,500次/5小时、同账号Key共享，规则以控制台为准
  商汤日日新 Token Plan 用户 · 注册后进控制台看实时配额再调用 · [官方规则](https://www.sensenova.cn/token-plan) · 核验: 2027-01-01

- [豆包电脑版 · 每日签到](https://ymtuan.live/free-ai#doubao-checkin) — 官方三期规则：新版两个 PC 客户端登录可见签到入口、每日一次、双端不重复，每笔赠送额度约 30 天有效；具体每日额度与起止以活动页显示为准。
  豆包账号 + 电脑版客户端 · 装电脑版客户端登录看签到入口领每日额度；数额以活动页显示为准。 · [官方规则](https://lf3-cdn-tos.draftstatic.com/obj/ies-hotsoon-draft/incentive-campaign-rules/f7f2c423-c770-44e7-9be4-bd67a28f074e.html) · 核验: 2027-01-01

- [MiniMax Code · 每日签到](https://ymtuan.live/free-ai#minimax-code) — 每日登录可领免费积分，可用于编程、办公和内容创作；具体数额、连击和有效期以客户端内展示为准
  MiniMax Code 用户 · 登录 MiniMax Code，按客户端内免费积分入口领取 · [官方规则](https://code.minimax.cn/about) · 核验: 2027-01-01

- [Agnes · 免费起步 API](https://ymtuan.live/free-ai#agnes-free-api) — 官方 FAQ：同一账号可同时持有 free key、enterprise key 与 Token Plan key，各自独立限池核算——free key 类型确实存在。免费 key 的具体开放端点、模态与配额公开文档未列，以免费账号控制台当期配置为准，不承诺多模态全部免费。
  Agnes 免费账号 · 注册免费账号后在控制台看 Free API 实际开放的端点与配额再用。 · [官方规则](https://github.com/AgnesAI-Labs/AgnesAI-Models/blob/main/docs/TOKEN_PLAN_FAQ.md) · 核验: 2027-01-01

- [百度搭子 · 限时每日签到 500 分](https://ymtuan.live/free-ai#baidu-dumate) — 官方计费说明（2026-12-16更新）：全部用户限时每日签到领500积分，移动端200再到PC补300或PC直接500；赠送积分有效期以客户端规则为准，基础版免费
  百度搭子全部用户（免费版及付费订阅版） · 在 DuMate 客户端签到：PC 端直接签到领 500，移动端先签再在 PC 端补领；赠送积分有效期以客户端规则为准。 · [官方规则](https://aca.bce.baidu.com/doc/Dumate/s/nmnevrk0l) · 核验: 2027-01-01

- [讯飞 Loomy · 每日签到 + 邀请奖励](https://ymtuan.live/free-ai#xunfei-loomy) — 个人账户可通过每日签到、新手任务和官方活动领积分；签到额度以卡片显示为准且当日有效；邀请奖励当前公开文档未证实
  讯飞 Loomy 下载用户 · 在 Loomy 客户端打开每日积分签到卡片领取；签到积分当日有效。 · [官方规则](https://loomy.xunfei.cn/docs/user-guide/credits) · 核验: 2027-01-01

- [有道龙虾 · 每日积分礼](https://ymtuan.live/free-ai#youdao-lobster) — 更新日志证实每日积分礼功能存在，v2026.8.14新增且所有用户可每日领取，v2026.11.6仍有新用户积分权益提示；当期数额以客户端内规则为准
  有道龙虾用户 · 客户端账号权益入口看每日积分礼/新用户积分权益的当期数额再领。 · [官方规则](https://lobsterai.youdao.com/changelog) · 核验: 2027-01-01

- [TRAE · 免费用户每日签到 50 分](https://ymtuan.live/free-ai#trae-free-checkin) — 免费用户每日签到领50积分（限时用户福利），每笔31个自然日有效；会员每日150，另有每月登录500和邀请双方各500
  [羊毛团操作教程](https://ymtuan.live/blog/trae-free-checkin) · TRAE 国内版免费用户 · 在TRAE客户端头像菜单点每日签到领50分 · [官方规则](https://docs.trae.cn/ide_plans-and-billing) · 核验: 2027-01-01

- [TRAE · 新人注册一次性 1000 分](https://ymtuan.live/free-ai#trae-newuser) — 官方计费文档：新用户注册一次性赠1000积分，自到账31个自然日有效；与每日签到、每月登录和邀请积分分开
  TRAE 国内版新注册用户 · 注册TRAE国内版账号后自动到账，31天内用于内置模型 · [官方规则](https://docs.trae.cn/ide_plans-and-billing) · 核验: 2027-01-01

- [WorkBuddy · 体验版月度积分](https://ymtuan.live/free-ai#workbuddy-monthly) — 体验版免费，每月500基础积分；WorkBuddy与WorkBuddy Code同一账号共享，开通付费会员后体验版500不再另行发放
  WorkBuddy/CodeBuddy 国内个人版体验版 · 注册体验版后每月使用500基础积分；如订阅付费版则不重复发放 · [官方规则](https://www.codebuddy.cn/docs/workbuddy/Pricing) · 核验: 2027-01-01

- [Cline · 限免型号](https://ymtuan.live/free-ai#cline-free-models) — 免费模型为轮换限免，仅限已有Cline账号；新注册已关闭，Cline credits和ClinePass可用至2027-01-15，具体FREE型号只在IDE/CLI选择器内看
  Cline 账号（IDE 扩展 / CLI） · 已有账号在IDE/CLI选择器找FREE型号并在1月15日前使用 · [官方规则](https://docs.cline.bot/getting-started/free-models) · 核验: 2027-01-01

- [LongCat 2.5 · 发布限时赠额](https://ymtuan.live/free-ai#longcat-newbie) — LongCat 2.5上线福利：官网新用户完成实名认证及已认证老用户均可登录领取1000万Token；结束时间未公布
  LongCat 开放平台新老用户 · 登录LongCat开放平台并完成/确认实名认证后领取 · [官方规则](https://longcat.chat/platform/product) · 核验: 2027-01-01

- [QuWork · 注册 1000 积分 + 每日签到 100](https://ymtuan.live/free-ai#quwork-newuser) — 新用户注册登录即领 1000 积分，可抵扣全部模型调用；每日签到再领 100 积分。邀请码兑换为另一套权益。
  QuWork 新注册用户 · 下载 QuWork 客户端注册登录即得 1000 积分；每日签到领 100。 · [官方规则](https://quwork.cn/) · 核验: 2027-01-01

- [AutoClaw · 小红书分享领 10M Tokens](https://ymtuan.live/free-ai#autoclaw-xhs-share) — 官方资讯页（11-30 发布）：关注 AutoClaw 官方小红书号，发布一篇笔记分享真实使用体验，即可获得 10M Tokens（1,000 积分）。公告未注明结束日期、名额与发放时效，活动随官方资讯页更新为准。
  AutoClaw 用户（需真实使用并有小红书账号） · 先用 AutoClaw 做一件实事，关注其小红书官方号并发一篇真实体验笔记，再按公告领取奖励；发放进度以官方号回复为准。 · [官方规则](https://autoclaw.zhipuai.cn/blog/news/) · 核验: 2027-01-01

- [Tabstack · 新户 10,000 点](https://ymtuan.live/free-ai#tabstack-newuser) — 新用户注册即得 10,000 点，无需绑卡。Markdown 解析 10 点/页、JSON 50 点/页、Fast Research 250 点/页。这是常设新户福利，不是黑五新加码。额度不可拆领多份。
  Tabstack 新注册用户 · 到 Tabstack 官网注册即可获得 10,000 点。 · [官方规则](https://tabstack.ai/pricing) · 核验: 2027-01-01

- [Crawl4AI Cloud · 每月 1,000 点](https://ymtuan.live/free-ai#crawl4ai-cloud-monthly) — 验证邮箱后每月获得 1,000 点。普通页面 0.1 点/页、浏览器渲染页面 0.5 点/页、特殊页面另计。10,000 页是全部用于低计费普通页的理论换算，未实际运行。这是云 API 积分，和开源自托管分开。
  Crawl4AI Cloud 注册用户（需验证邮箱） · 注册 Crawl4AI Cloud 并验证邮箱，每月自动发放 1,000 点。 · [官方规则](https://docs.crawl4ai.com/) · 核验: 2027-01-01

- [Bivia · 早期用户 10 亿 Tokens](https://ymtuan.live/free-ai#bivia-early-adopter) — 官网写明免费起步档提供10亿Tokens，无需信用卡或订阅；常规按量为每百万输入Tokens $0.042、输出不计费
  Bivia 注册用户 · 在Bivia官网点Claim yours/Get access领取 · [官方规则](https://www.articul8.ai/bivia) · 核验: 2027-01-01

## 公开文章链接

### AI API 省钱

- [Perplexity 付费 Pro 每周多送一份 Computer 用量：怎么用、用完怎么扣](https://ymtuan.live/blog/perplexity-pro-computer-weekly) · 来源: [Perplexity 官方公告](https://www.perplexity.ai/en-GB/hub/blog/perplexity-pro-now-includes-weekly-computer-usage) · 核验: 2026-11-27
- [Claude 超额用量包怎么买：三档面值最高省 30%，Pro/Max/Ultra/Team 都能用](https://ymtuan.live/blog/claude-usage-bundles) · 来源: [Claude Buy usage bundles](https://support.claude.com/en/articles/14246112-buy-usage-bundles) · 核验: 2026-11-22
- [Gemini API 新增按需工具检索：大工具库不用再每次都带全量说明](https://ymtuan.live/blog/gemini-tool-retrieval) · 来源: [Google 开发者博客](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) · 核验: 2026-11-20
- [已发布原文: gpt-live-standby-price](https://ymtuan.live/blog/gpt-live-standby-price) · 来源: [OpenAI 模型文档](https://developers.openai.com/api/docs/models/gpt-live-1.1) · 核验: 2026-11-20
- [Gemini 订阅价格：美国 Pro 与两档 Ultra 怎么选](https://ymtuan.live/blog/gemini-price) · 来源: [Google Gemini 美国订阅](https://gemini.google/us/subscriptions/?hl=en) · 核验: 2026-11-20
- [Claude API 价格怎么算：Sonnet、缓存和 Batch 成本](https://ymtuan.live/blog/claude-api-price) · 来源: [Claude API 定价](https://platform.claude.com/docs/en/about-claude/pricing) · 核验: 2026-11-20
- [OpenAI API 价格怎么算：token、缓存和长上下文账单](https://ymtuan.live/blog/openai-api-price) · 来源: [OpenAI GPT-6.1 Sol 规格](https://developers.openai.com/api/docs/models/gpt-6.1-sol) · 核验: 2026-11-20
- [Gemini 4 Neon API 价格：缓存怎么算，什么时候该选 Neon？](https://ymtuan.live/blog/gemini-4-neon-api-price) · 来源: [Google Gemini API 官方价表](https://ai.google.dev/gemini-api/docs/pricing#gemini-4-neon) · 核验: 2026-11-20
- [TokenEconomizer 是什么？先找出编程 AI 浪费在哪，再决定装不装](https://ymtuan.live/blog/tokeneconomizer-cost-control) · 来源: [Microsoft TokenEconomizer 项目及研究论文](https://github.com/microsoft/TokenEconomizer) · 核验: 2026-11-17
- [Gemini Hydrogen 免费档能做什么？先拿一项小工作试起来](https://ymtuan.live/blog/gemini-hydrogen-free-api) · 来源: [Google Gemini API 官方定价与更新日志](https://aistudio.google.com/docs/pricing#gemini-4-hydrogen) · 核验: 2026-11-17
- [Qwen4-Max 价格与用途：哪些任务值得用旗舰模型？](https://ymtuan.live/blog/qwen4-max-api-price) · 来源: [Alibaba Cloud Model Studio 官方定价](https://www.alibabacloud.com/help/en/model-studio/model-pricing) · 核验: 2026-11-17
- [OpenAI 科研免费 Plus：11月23日开放新一轮申请](https://ymtuan.live/blog/chatgpt-research-grants-november-2026) · 来源: [OpenAI 科研项目扩容公告](https://openai.com/index/expanding-chatgpt-for-academic-researchers/) · 核验: 2026-11-17
- [Claude 价格：Pro 月付与年付，Max、Ultra 怎么选](https://ymtuan.live/blog/claude-price) · 来源: [Claude 官方定价](https://claude.com/pricing) · 核验: 2026-11-17
- [Claude API 走官方还是中转站：怎么选](https://ymtuan.live/blog/claude-api-zhongzhuan) · 来源: [羊毛团·四家商业 AI 中转站对比](https://ymtuan.live/blog/zhongzhuan-duibi) · 核验: 2026-11-20
- [已发布原文: chatgpt-plus-price](https://ymtuan.live/blog/chatgpt-plus-price) · 来源: [OpenAI ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · 核验: 2026-11-17
- [ChatGPT API 走官方还是中转站：怎么选](https://ymtuan.live/blog/chatgpt-api-zhongzhuan) · 来源: [羊毛团·四家商业 AI 中转站对比](https://ymtuan.live/blog/zhongzhuan-duibi) · 核验: 2026-11-20
- [API 按量计费还是订阅？用输入、输出 token 算清成本](https://ymtuan.live/blog/anliang-vs-dingyue) · 来源: [Claude API定价及GitHub官方计费对照](https://platform.claude.com/docs/en/about-claude/pricing) · 核验: 2026-11-17

### AI 编程省钱

- [个人商用都免费，连 Docker Desktop 都能省掉：TablePlus 出品的 VMPal 虚拟机实测](https://ymtuan.live/blog/vmpal-vm-docker-sandbox-tutorial) · 来源: [VMPal 官方网站](https://vmpal.com/) · 核验: 2026-12-08
- [扔一份 DESIGN.md 进项目，治好 AI 前端的紫蓝塑料味：awesome-design-md 实操](https://ymtuan.live/blog/awesome-design-md-frontend-tutorial) · 来源: [VoltAgent/awesome-design-md GitHub 仓库](https://github.com/VoltAgent/awesome-design-md) · 核验: 2026-12-07
- [让 AI 编程助手自己开 Chrome 查报错、看网络、截渲染图：Google 官方 chrome-devtools-mcp 上手指南](https://ymtuan.live/blog/chrome-devtools-mcp-getting-started) · 来源: [X 长文原帖](https://x.com/ymtuanlive/status/2130230802030154062) · 核验: 2026-12-08
- [别再用 Mermaid 画塑料架构图了：一行命令让 AI 会画 54 种杂志级图表，免费开源还能一键导出 PNG 和 SVG](https://ymtuan.live/blog/diagram-design-54-charts-tutorial) · 来源: [X 长文原帖](https://x.com/ymtuanlive/status/2129982545186148672) · 核验: 2026-12-08
- [MiniMax Code 每日签到领积分：一天 400，连签一周最多 4000](https://ymtuan.live/blog/minimax-code-checkin) · 来源: [MiniMax Code M Plan 与积分](https://code.minimax.cn/docs/code/account/usage) · 核验: 2026-11-21
- [TRAE 免费版怎么攒积分：每日签到 100 + 每月赠 500，不花一分钱写代码](https://ymtuan.live/blog/trae-free-checkin) · 来源: [TRAE 定价页](https://www.trae.cn/pricing) · 核验: 2026-11-26
- [GitHub Copilot vs Claude Code：订阅助手还是按量 agent，怎么选](https://ymtuan.live/blog/copilot-vs-claude-code) · 来源: [羊毛团·Copilot vs Cursor 对比](https://ymtuan.live/blog/copilot-vs-cursor) · 核验: 2026-11-20
- [Copilot vs Cursor：月费、额度和额外模型费用怎么比](https://ymtuan.live/blog/copilot-vs-cursor) · 来源: [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans) · 核验: 2026-11-20
- [Cursor 学生优惠还有吗？官方页现在承诺什么，领取前查什么](https://ymtuan.live/blog/cursor-student) · 来源: [Cursor 学生页面](https://cursor.com/students) · 核验: 2026-11-20
- [Cursor 价格：新 X 联合订阅和旧 Pro 套餐，别混成一张表](https://ymtuan.live/blog/cursor-price) · 来源: [Cursor 官方价格文档](https://cursor.com/docs/models-and-pricing) · 核验: 2026-11-20
- [Codex 价格：免费、Plus、Pro 和 API 费用分开看](https://ymtuan.live/blog/codex-price) · 来源: [OpenAI 官方价格文档](https://learn.chatgpt.com/docs/pricing) · 核验: 2026-11-20
- [Claude Code 价格：Pro、Max、Ultra 与按量付费怎么选](https://ymtuan.live/blog/claude-code-price) · 来源: [Claude 官方定价](https://claude.com/pricing) · 核验: 2026-11-20
- [Claude Code 是什么？它能帮你在电脑上做哪些事？](https://ymtuan.live/blog/claude-code) · 来源: [Anthropic Claude Code 官方介绍](https://code.claude.com/docs/en/overview) · 核验: 2026-11-19
- [Codex：OpenAI 的 AI 编程助手](https://ymtuan.live/blog/codex) · 来源: [OpenAI Codex 官方介绍](https://openai.com/codex/) · 核验: 2026-11-19
- [Command Code：可以换模型的 AI 编程助手](https://ymtuan.live/blog/command-code) · 来源: [Command Code 官方文档](https://commandcode.ai/docs) · 核验: 2026-11-19
- [T3 Code：把多个 AI 编程助手放在一起用的工作台](https://ymtuan.live/blog/t3-code) · 来源: [T3 Code 官方介绍](https://t3.codes/zh) · 核验: 2026-11-19
- [Copilot 学生免费怎么申请？资格、激活与用量限制](https://ymtuan.live/blog/copilot-student-free) · 来源: [Copilot 学生激活](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-students) · 核验: 2026-11-17
- [GitHub Copilot 价格：免费档、Pro 与 AI credits 怎么算](https://ymtuan.live/blog/copilot-price) · 来源: [Copilot 计划](https://docs.github.com/en/copilot/get-started/plans) · 核验: 2026-11-17
- [免费 AI 编程怎么选：Copilot Free、学生权益与本地模型](https://ymtuan.live/blog/free-coding-ai) · 来源: [Copilot 计划](https://docs.github.com/en/copilot/get-started/plans) · 核验: 2026-11-16

### 省钱工具

- [断网照样把 4.6 MB 图片压到 3.3 MB：免费开源本地工具箱 Pocket Tools 上手指南](https://ymtuan.live/blog/pocket-tools-offline-web-toolkit) · 来源: [X 长文原帖](https://x.com/ymtuanlive/status/2130231463492907313) · 核验: 2026-12-08
- [Inkling 2 Mini 本地跑：Thinking Machines 新开源模型，约 20GB 能装进你的电脑](https://ymtuan.live/blog/inkling-2-mini-local) · 来源: [Thinking Machines 发布](https://thinkingmachines.ai/news/inkling-2-mini/) · 核验: 2026-11-21
- [开源 AI 模型和工具的许可证：哪些能商用，哪些有坑](https://ymtuan.live/blog/ai-license-guide) · 来源: [羊毛团·本地跑 AI 模型](https://ymtuan.live/blog/local-ai-models) · 核验: 2026-11-20
- [LobeChat 自建聊天界面：一个页面管多家 AI，部署和使用](https://ymtuan.live/blog/lobechat-setup) · 来源: [LobeChat GitHub 仓库](https://github.com/lobehub/lobe-chat) · 核验: 2026-11-20
- [AI 一个月到底花多少钱：把所有开销放一起算总账](https://ymtuan.live/blog/ai-tco) · 来源: [羊毛团·按量付费还是订阅](https://ymtuan.live/blog/anliang-vs-dingyue) · 核验: 2026-11-20
- [怎么验证一家 AI 中转站：充值前自己查一遍](https://ymtuan.live/blog/zhongzhuan-pinggu) · 来源: [羊毛团·四家商业 AI 中转站对比](https://ymtuan.live/blog/zhongzhuan-duibi) · 核验: 2026-11-20
- [LM Studio vs Ollama：界面、设备和本地成本怎么选](https://ymtuan.live/blog/lm-studio-vs-ollama) · 来源: [LM Studio 产品和 CLI](https://lmstudio.ai/docs/app/basics/lmstudio-vs-llmster-vs-lms) · 核验: 2026-11-20
- [AI 订阅瘦身清单：先查重复扣款，再决定保留哪一项](https://ymtuan.live/blog/ai-subscription-cleanup) · 来源: [OpenAI 取消订阅](https://help.openai.com/en/articles/7232927-canceling-your-chatgpt-subscription) · 核验: 2026-11-20
- [Open WebUI 怎么部署：Docker 本地启动、模型连接与许可证](https://ymtuan.live/blog/open-webui-setup) · 来源: [Open WebUI 仓库](https://github.com/open-webui/open-webui) · 核验: 2026-11-16
- [本地跑 AI 模型划算吗？Ollama 的硬件、费用与使用边界](https://ymtuan.live/blog/local-ai-models) · 来源: [Ollama 发布记录](https://github.com/ollama/ollama/releases) · 核验: 2026-11-16

### 其他已核验资料

- [已发布原文: zero-card-ai-dev-stack](https://ymtuan.live/blog/zero-card-ai-dev-stack) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [手把手把 Gemini App 订阅接进本地代码库：开源 MCP 神器 gemini-use 配置与白名单指南](https://ymtuan.live/blog/gemini-use-mcp-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [年底省下订阅费！8 款真免费 AI 开发神器合集：整月免 API、永久免费容器与 30 天反重力试用](https://ymtuan.live/blog/free-ai-dev-tools-8-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [给 Claude 与 Gemini 装满外挂：7 款免费插件、额度油表与官方技能库合集](https://ymtuan.live/blog/claude-gemini-plugins-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [7 款免费 AI 开发神器装机清单：白用云 GPU、本地全家桶、桌面替身与 7×24 管家](https://ymtuan.live/blog/seven-free-ai-toolbox-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: free-claude-code-guide](https://ymtuan.live/blog/free-claude-code-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [DeepSeek-V4.1-Flash 免费白用全攻略：5 条零成本通道、百万 tokens 与 64GB 本地部署表](https://ymtuan.live/blog/deepseek-v41-flash-free-channels) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: antigravity-9-free-plugins-roundup](https://ymtuan.live/blog/antigravity-9-free-plugins-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [受够 AI 蓝紫渐变页面了！我们免费开源了一套 25 种 UI 风格技能，交稿前先过 14 道验货机](https://ymtuan.live/blog/ymt-ui-style-system) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [v2ex 独立开发者放出的 10 件免费神器：网页 Office、离线听书、无弹窗截图全齐了，建议收藏 🔥](https://ymtuan.live/blog/v2ex-oss-desktop-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [一个浙大博士生说「我彻底解决了 JEPA」，917 万人围观，评论区问他：东西呢？](https://ymtuan.live/blog/jepa-solved-claim-deep-dive) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [5 家免绑卡免费 AI API 与算力合集：注册就领额度，写代码、拆 PDF、跑语音一分不花 🔥](https://ymtuan.live/blog/free-ai-apis-no-card-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [免费升级还能替你点鼠标：DeepSeek-V4.1-Flash-1214 + 官方 DSH 电脑操作从零配通指南 🔥](https://ymtuan.live/blog/deepseek-flash-dsh-computer-use) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [AI 编程助手免费外挂大合集：6 套开源神器让 Claude Code 和 Codex 直接进化，建议收藏 🔥](https://ymtuan.live/blog/ai-coding-free-plugins-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [KV cache 卸进 SSD 真能便宜 99.4%？MiniMax MFlashKV 真数据与门槛](https://ymtuan.live/blog/mflashkv-nvme-kv-offload) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Google AI 会员每月 GCP 赠金别放过期：Vertex AI 后付费直扣避坑](https://ymtuan.live/blog/google-dev-program-vertex-credits) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: deveco-code-free-models](https://ymtuan.live/blog/deveco-code-free-models) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [浏览器免费开无限台 2 核 5G 云工作台：Deepnote 永久免费档拆解，连库、协作与 15 分钟停机边界](https://ymtuan.live/blog/deepnote-free-tier-workbench) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Claude Code / Codex 免费外挂大合集来了！建议收藏，省 90% 额度还能白嫖本地算力 🔥](https://ymtuan.live/blog/claude-codex-free-plugins-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Cloudflare 每天白送 1 万 Neurons 大模型 API：避开 9 个付费坑](https://ymtuan.live/blog/workers-ai-10k-neurons) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [89 家免费 AI API 开源总表怎么挑：先避开 26 家死站，3 分钟给 Claude Code 配好零成本后端](https://ymtuan.live/blog/free-ai-apis-89) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [GPT-6.3 Astra 视频计费避坑指南：看懂 272K 翻倍红线与重复扣费，5 招压低 API 账单](https://ymtuan.live/blog/astra-video-read-cost) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [5 分钟部署 MIT 开源反爬网关 Anubis：ClaudeBot 直接吃闭门羹，真人浏览器无感放行](https://ymtuan.live/blog/anubis-anti-scraper) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [8GB 显存本地免费微调 Qwen4 实战：Unsloth 安装卡死自救、122 秒出 loss 与版本坑全录](https://ymtuan.live/blog/unsloth-8gb-finetune) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: gpt-63-astra](https://ymtuan.live/blog/gpt-63-astra) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [免费单次直吃 8 小时音频！Gemini Transcribe 1 上手、词级时间戳与 15 分钟避坑指南](https://ymtuan.live/blog/gemini-transcribe) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [AI 开发者 API 账单砍半实战：6.2 倍端点比价、批量 5 折、项目月限额与避雷指南](https://ymtuan.live/blog/api-bill-half) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: vlmrun-creatomate](https://ymtuan.live/blog/vlmrun-creatomate) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [一张 4080S 免费本地跑 35B 大模型！strata + magnitude 双开源神器实机横评与避坑](https://ymtuan.live/blog/strata-magnitude) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [已发布原文: speechmatics-credits](https://ymtuan.live/blog/speechmatics-credits) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [379KB 日志只塞进 436 字节：实测 context-mode 给 AI 编程省下 99.89% 上下文](https://ymtuan.live/blog/context-mode) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [多步改图榜第一开源了！Ideogram 4.6 dev 本地部署与商用边界指南](https://ymtuan.live/blog/ideogram-46-dev) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [免安装、音频不出本机：浏览器里跑 286MB 免费本地语音转文字实测](https://ymtuan.live/blog/cohere-transcribe-browser) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [老账号别吃灰！115 生活 18 周年免费领 60TB 长期空间全步骤与避坑](https://ymtuan.live/blog/115-18th-60t) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [年底免费开发额度与账号防封清单：Replit Pro 白拿 2 个月，5 大平台避坑法则](https://ymtuan.live/blog/replit-free-2mo-account-safety-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [数据不出本机怎么玩转 AI？6 套免费开源本地方案：手机连家里大模型、沙箱关住代理、离线搜相册](https://ymtuan.live/blog/local-first-privacy-ai-stack) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [再见内存刺客！7 款开源本地 AI 神器合集：40MB 极速编程端、免费后训练栈、微虚拟机沙箱一次备齐](https://ymtuan.live/blog/local-ai-speed-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [2 美分炼出专属小模型：1,395 星 MIT 开源后训练栈 Grad 完整上手指南](https://ymtuan.live/blog/grad-hands-on-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [浏览器里生图、AMD 卡免装 ROCm、超声波发消息：6 款免费开源神器，把 AI 开发的家底全搬回本地](https://ymtuan.live/blog/local-ai-dev-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [GPT 额度见底别慌：5 步自救清单，把烧钱的活拆开分流，有免费的有低价的](https://ymtuan.live/blog/gpt-merge-quota-self-rescue) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [旗舰模型价格打下来了：Gemini Helium 实战与省钱迁移指南，同样的智能只花零头](https://ymtuan.live/blog/gemini-helium-migration-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [不花一分钱也能搭出完整 AI 工作流？5 张免费算力与额度地图，从搜索到生图全覆盖](https://ymtuan.live/blog/free-ai-compute-quota-map) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [零订阅搭一套 AI 创作工坊：200+ 短剧模板、本地跑大模型、文档秒变知识库](https://ymtuan.live/blog/zero-subscription-ai-creator-workshop) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Skydive 上线 Windows，每周白送 1 小时——配合 33.4k 星开源平替，这套组合拳怎么打](https://ymtuan.live/blog/skydive-windows-freefall-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [平替天价订阅！7 款免费开源 AI 神器与开发外挂合集：每天白用 260 万 token，短剧模板本地跑 🔥](https://ymtuan.live/blog/free-oss-ai-devtools-7-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [每天白用 260 万 token！免费 AI API 避坑与额度地图：零绑卡通道、隐藏规则与踩坑实录 🔥](https://ymtuan.live/blog/free-ai-api-quota-map) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [年底 AI 额度白拿清单：10 万次搜索 API 免绑卡、免费 6-12 个月、假期 2 倍额度与退款自救 🔥](https://ymtuan.live/blog/year-end-free-ai-quota-refund-map) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [7 款免费开源神器与 AI 开发外挂：4.1MB 单文件出票、让 AI 截屏自检、自托管协作文档](https://ymtuan.live/blog/oss-devtools-7-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Opus 5.6 与 Sonnet 5.6 省钱实操：免费版升级了、Opus Max 贵了近 8 倍、千万别关思考 ⚡](https://ymtuan.live/blog/opus-sonnet-56-cost-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Claude Code 换家实操：近 500 评迁移去向、Gemini 记忆导入步骤与开源零成本方案 🔄](https://ymtuan.live/blog/claude-code-migration-gemini-import) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [录屏里多说了几个「嗯」，怎么剪掉，还让中文字幕跟得上？](https://ymtuan.live/blog/cut-video-remove-fillers) · 来源: [羊毛团 X 长文（2026-11-27 发布）](https://x.com/ymtuanlive/status/2126293282837901758) · 核验: 2026-11-27
- [AI 做完预算表，临交付只改一个数字，怎么改完导出 Excel？](https://ymtuan.live/blog/open-artifact-sheets-excel) · 来源: [羊毛团 X 长文（2026-11-27 发布）](https://x.com/ymtuanlive/status/2126184452162486570) · 核验: 2026-11-27
- [年底这波免费云赠金别浪费：8 个零成本额度申领教程（附到账截图）🔥](https://ymtuan.live/blog/zero-cost-ai-cloud-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [6 款免费神器合集：AI 前端、本地推理、语音、下载全包（5 开源 + 1 本机免费）🔥](https://ymtuan.live/blog/oss-ai-frontend-local-tools) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Kimi K3.2 Flash 对 DeepSeek V4.1-Flash：编码选型与省钱避坑指南](https://ymtuan.live/blog/kimi-k32-vs-deepseek-v41-flash) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [圣诞 AI 福利怎么领满不踩坑：Claude/Grok/Kimi/CapCut 全拆解，错过等一年 🎄](https://ymtuan.live/blog/holiday-ai-credits-playbook) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [圣诞这波 AI 额度全在重置和免费送：7 家福利一篇收齐，最急的已经截止，没领的抓紧看](https://ymtuan.live/blog/xmas-reset-season-all-in-one-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [年底免费开发与部署 8 款神器清单：谷歌免绑卡托管 10 个应用、第二 AI 监军与安卓液态玻璃](https://ymtuan.live/blog/year-end-free-dev-deploy-8-oss-tools) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Higgsfield MCP 3.0 接 Claude 教程：用 /anime 和 /3d 做动漫、3D 与游戏](https://ymtuan.live/blog/higgsfield-mcp3-claude-slash-commands) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [别冤枉模型！换对 CLI 壳与推理网关，让同一个编程模型又快又准](https://ymtuan.live/blog/cli-shell-and-inference-gateway) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Antigravity 免费托管 10 个网页应用上手指南：Pro/Ultra 免绑卡一键上线](https://ymtuan.live/blog/antigravity-free-hosting-10-apps-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [Unsloth Qwen4 GGUF Dynamic v3.5 本地部署：16GB 到 18GB 内存跑 35B](https://ymtuan.live/blog/unsloth-qwen4-gguf-dynamic-v35-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [2026 年终 AI 创作与开发 10 大条目：7 款免费开源工具、2 项官方玩法与 1 份 Agent 清单](https://ymtuan.live/blog/year-end-open-source-ai-10-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [不用配 Xcode 也能在 iPhone 构建并预览 iOS 应用：OpenAI Codex Cloud 移动端上手指南](https://ymtuan.live/blog/codex-cloud-iphone-ios-preview-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive/status/2138312335471288428) · 核验: 2027-01-01
- [年底免费或开源 AI 创作与开发 8 个方案合集：免费商用配音、开源视频、抓网页与本地量化全拆解](https://ymtuan.live/blog/free-ai-creator-dev-8-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive/status/2138168651886801044) · 核验: 2027-01-01
- [腾讯 Hy4.1 flash 本地量化部署指南：220B 大模型如何用 8GB 显存档（配大内存与 SSD）跑起来](https://ymtuan.live/blog/hy41-flash-local-quantization-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive/status/2138654305108349336) · 核验: 2027-01-01
- [字节开源 8.7 万星 DeerFlow 2.0 上手指南：2 分钟拉起不绑模型的开源 AI 团队](https://ymtuan.live/blog/deerflow-super-agent-harness-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive/status/2138622763204243933) · 核验: 2027-01-01
- [免费做出大厂官网质感：8 个开源前端仓库（25.2 万星）加 2 套 AI 效率神器大合集](https://ymtuan.live/blog/big-tech-style-frontend-repos-ai-tools-roundup) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive/status/2138440553813750113) · 核验: 2027-01-01
- [已发布原文: qwen-image-35-editing-guide](https://ymtuan.live/blog/qwen-image-35-editing-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [100% 在本地免费出图、做音频、生成视频：Unsloth Creative Studio 开源上手指南](https://ymtuan.live/blog/unsloth-creative-studio-local-guide) · 来源: [羊毛团 X 长文（回填官网）](https://x.com/ymtuanlive) · 核验: 2027-01-01
- [TypeFree：开源安卓输入法，离线语音转文字不联网，还能接自己的 API Key](https://ymtuan.live/blog/typefree-android-offline-voice-input) · 来源: [作者 GitHub 仓库与 V2EX 发布帖、官网](https://github.com/dengxuezhao/TypeFree) · 核验: 2026-11-29
- [没写几行代码，额度怎么又没了？4 类计费暗耗自查手册](https://ymtuan.live/blog/ai-quota-hidden-costs-checklist) · 来源: [OpenAI 与 Anthropic 官方文档（详见正文归因）](https://help.openai.com/) · 核验: 2026-12-02
- [免费开源、不弹会员墙、还能自部署：跨平台远程桌面 CrossDesk 实测上手](https://ymtuan.live/blog/crossdesk-remote-desktop-tutorial) · 来源: [kunkundi/crossdesk GitHub 仓库](https://github.com/kunkundi/crossdesk) · 核验: 2026-12-08
- [已发布原文: smart-buy-cost-calculator-skill](https://ymtuan.live/blog/smart-buy-cost-calculator-skill) · 来源: [wanghao-SunSky/smart-buy GitHub 仓库](https://github.com/wanghao-SunSky/smart-buy) · 核验: 2026-12-07
- [OpusClip 月费先别续了：MIT 开源工具 AutoClip 实测，33 分钟口播自动剪出 12 条切片和 4 个合集](https://ymtuan.live/blog/autoclip-openclip-alternative-tutorial) · 来源: [X 长文原帖](https://x.com/ymtuanlive/status/2130186980881478030) · 核验: 2026-12-08
- [已发布原文: magi-2-video-model](https://ymtuan.live/blog/magi-2-video-model) · 来源: [Higgsfield API 定价页](https://open.higgsfield.ai/models/sand/magi-2/text-to-video/playground) · 核验: 2026-11-25
- [GLM-5.4 上线能看图了：报 Google 课还能领 3 个月会员](https://ymtuan.live/blog/glm-5-4-daily) · 来源: [Zixuan Li 原帖 + Z.ai 官方转发](https://x.com/ZixuanLi_/status/2124719275864670681) · 核验: 2026-11-23
- [Coursera 报课领 3 个月 Google One 会员：Google AI Pro 领取教程](https://ymtuan.live/blog/google-ai-trial-coursera) · 来源: [Google One 官方条款 + Coursera 课程页](https://one.google.com/offer/terms-and-conditions/google-career-certificates-2026) · 核验: 2026-11-23
- [2026 黑五 AI 优惠汇总：能参加的和对得上条件的都在这](https://ymtuan.live/blog/black-friday-ai-deals) · 来源: [各官方黑五活动页（2026-11-21 核验）](https://open-design.ai/prototypes-black-friday?locale=en&amp;amp;amp;bf=1) · 核验: 2026-11-27
- [已发布原文: tencent-tokenhub-newuser](https://ymtuan.live/blog/tencent-tokenhub-newuser) · 来源: [cloud.tencent.com](https://cloud.tencent.com/document/product/1823/130053) · 核验: 2026-11-21
- [云知声 U Plan 免费版每周 2500 积分：语音 AI 也能零成本试](https://ymtuan.live/blog/unisound-uplan-free) · 来源: [云知声 U Plan 套餐页](https://maas.unisound.com/token-plan?channel=101&amp;amp;amp;source=1002) · 核验: 2026-11-21
- [MonkeyCode 注册送 5000 积分：长亭的免费 AI 编程助手](https://ymtuan.live/blog/monkeycode-newuser) · 来源: [MonkeyCode 官方文档](https://github.com/chaitin/MonkeyCode/blob/main/frontend/doc.md) · 核验: 2026-11-21
- [讯飞 AStudio 免费积分怎么领：新客 1000 分 + 每日登录 100 分](https://ymtuan.live/blog/iflytek-astudio-checkin) · 来源: [讯飞 AStudio 价格与积分页](https://agent.xfyun.cn/studio-guide/pricing) · 核验: 2026-11-21
- [扣子（Coze）每日登录领 60 积分：零成本做 AI 应用](https://ymtuan.live/blog/coze-daily-login) · 来源: [扣子积分活动规则](https://docs.coze.cn/guides_coze_points_activity_rules) · 核验: 2026-11-21
- [商汤小浣熊每天 300 积分怎么用：0 点自动发，登录可延 7 天](https://ymtuan.live/blog/raccoon-daily) · 来源: [商汤小浣熊定价页](https://xiaohuanxiong.com/pricing) · 核验: 2026-11-21
- [已发布原文: free-ai-newuser-credits](https://ymtuan.live/blog/free-ai-newuser-credits) · 来源: [各官方页面（见正文）](https://www.alibabacloud.com/product/bailian) · 核验: 2026-11-21
- [今日能白嫖的免费 AI 额度：7 个官方确认的入口](https://ymtuan.live/blog/free-ai-quota-daily) · 来源: [各官方页面（见正文）](https://cloud.tencent.com/product/tokenhub) · 核验: 2026-11-21
- [自建 API 网关一年花多少钱：自建和买中转哪个划算](https://ymtuan.live/blog/selfhost-gateway-cost) · 来源: [羊毛团·One API/New API 自建网关](https://ymtuan.live/blog/one-api-gateway) · 核验: 2026-11-20
- [免费 ChatGPT 替代：先试 Claude 免费档，还是先装本地模型？](https://ymtuan.live/blog/free-chatgpt-alternatives) · 来源: [Claude 官方定价](https://claude.com/pricing) · 核验: 2026-11-20
- [LiteLLM 统一管理多个 API：能省什么，部署成本怎么算](https://ymtuan.live/blog/litellm-api-management) · 来源: [LiteLLM 网关文档](https://docs.litellm.ai/docs/simple_proxy) · 核验: 2026-11-20
- [ChatGPT Plus 合规购买路线：地区、付款与重复订阅检查](https://ymtuan.live/blog/chatgpt-plus-purchase) · 来源: [OpenAI Plus 帮助](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · 核验: 2026-11-20
- [ChatGPT 免费版限制：聊天、文件、图片和上下文分别怎么看](https://ymtuan.live/blog/chatgpt-free-limits) · 来源: [OpenAI 免费版 FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) · 核验: 2026-11-20
- [Ollama 安装：把 AI 模型装进自己的电脑，从哪一步开始？](https://ymtuan.live/blog/ollama-install) · 来源: [Ollama 官方安装文档](https://docs.ollama.com/windows) · 核验: 2026-11-20
- [GitHub Copilot 加入 Gemini 4 Neon：哪四种套餐能用，怎么扣额度？](https://ymtuan.live/blog/copilot-gemini-4-neon-access) · 来源: [GitHub Copilot 接入公告](https://github.blog/changelog/2026-11-18-gemini-4-neon-in-github-copilot/) · 核验: 2026-11-19
- [已发布原文: opencode-hy4-flash-free](https://ymtuan.live/blog/opencode-hy4-flash-free) · 来源: [OpenCode Console 模型价表](https://opencode.ai/docs/console/models/) · 核验: 2026-11-19
- [Qwen4-Max 在 Nous Portal 免费五天：选有 FREE 标记的那一项](https://ymtuan.live/blog/qwen4-max-nous-portal-free-trial) · 来源: [Nous Portal 模型目录](https://portal.nousresearch.com/) · 核验: 2026-11-19
- [GPT-6.2 后台 API 任务降价：等两小时或八小时，能省多少？](https://ymtuan.live/blog/gpt-6-2-background-api-discount) · 来源: [OpenAI 开发者费率公告](https://x.com/OpenAIDevs/status/2123188224847982655) · 核验: 2026-11-19
- [AI 中转站对比：哪家更便宜、更稳](https://ymtuan.live/blog/zhongzhuan-duibi) · 来源: [AI Pixel 官网](https://api.ai-pixel.online/) · 核验: 2026-11-20
