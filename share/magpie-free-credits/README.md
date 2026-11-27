# 几步操作，实现 Token 自由（阿里云学生 300 元额度 × magpie）

## 这是什么

把两样东西拼起来，让手上的 AI 编程 Agent 不再缺 token：

| 组件 | 作用 |
| --- | --- |
| **阿里云「云工开物」300 元抵扣金** | 面向中国高校在校生的无门槛代金券，自领取之日起 **1 年** 有效 |
| **千问 AI 平台** | 千问官方 MaaS 平台，按量付费调 Qwen、DeepSeek 等模型，代金券会显示在它的「权益」页里 |
| **magpie** | 开源本地网关（MIT）。把各家模型、API key、你买过的订阅收进一个应用，任何 Agent 都能一键选用 |

链路：

```
你的 Agent（Claude Code / Codex / Qwen Code / Trae …）
        ↓  请求发到本机 127.0.0.1:3425
     magpie 本地网关
        ↓  按你选的模型转发
千问 AI 平台（Qwen 等）→ 费用走你的账号，用 300 元代金券抵扣
```

## 适合谁

- **适配**：中国高校在校生（专科、本科、硕士、博士、在职研究生，含港澳台）；手上有或准备装 AI 编程 Agent，并且不止用一个大模型来源。
- **不太需要**：只用一个 Agent、只用它自带的订阅额度，那 magpie 这层是多余的。
- **领不到学生认证**：第一、二步走不通，后面的 magpie 部分照样能看，换成别的 API key 即可（见 FAQ Q6）。

## 开始前的前提

1. 一台 Windows / macOS / Linux 电脑（magpie 有桌面应用，也有 CLI、Docker、Termux 版）。
2. 中国高校在校生身份，能完成阿里云**学生认证**（最快是学信网的「教育部学籍在线验证码」，1–5 分钟）。
3. 至少一个你要接入的 Agent。

## 全流程

| 步骤 | 做什么 | 大概耗时 |
| --- | --- | --- |
| 第一步 | 下载安装 magpie | 5 分钟 |
| 第二步 | 领阿里云 300 元抵扣金 | 10 分钟（含认证） |
| 第三步 | 在千问 AI 平台创建 API Key | 3 分钟 |
| 第四步 | 在 magpie 里添加 Qwen 供应商 | 2 分钟 |
| 第五步（可选） | 把已有账号额度也挂进来 | 5 分钟 |
| 第六步 | 在 Agent 里选用 | 1 分钟 |

---

## 第一步：安装 magpie

打开官网 **<https://usemagpie.ai/zh/>**，点「下载 Windows 版」。macOS、Linux 版本在同一页面上。

![magpie 官网首页，中间是下载按钮](photo/step-01-magpie-site.png)

按默认选项安装并打开。它是开源的，源码在 <https://github.com/yetone/magpie>。打开后左下角能看到 `网关 127.0.0.1:3425`，说明本地网关已经在跑。

> 打不开或下载很慢：先确认系统版本符合官网要求；中国大陆网络下官网提供了镜像和代理参数。

## 第二步：领 300 元抵扣金

**2.1** 浏览器搜索「云工开物」，进阿里云高校计划页面 <https://university.aliyun.com/>。左侧「我是学生 ¥300/年抵扣金」下面就是入口。

**2.2** 登录阿里云账号，完成**学生身份认证**。推荐用学信网验证码：在学信网拿到「教育部学籍在线验证码」，填进认证框，1–5 分钟出结果；也可以上传录取通知书。认证通过后，左侧学生卡按钮会从「立即申请」变成「立即使用」。

![登录并完成学生认证后的页面](photo/step-02-login.png)

**2.3** 点领取，按页面提示完成。之后在**千问 AI 平台 → 权益 → 优惠券**能看到这张券（面值 ¥300、状态可用）。

![权益页里的 300 元优惠券](photo/step-08-quota.png)

> **关于抵扣范围**：阿里云官方口径是这张券可抵「百炼大模型推理 / 训练 / 部署 / 知识库 RAG」的后付费费用；2026 年 7 月 14 日之后领取的券，不抵三方直供模型，也不抵万相、语音、全模态等商品。
> **券能不能抵千问 AI 平台的调用**，以你的实际账单为准（权益页显示券、账单里扣没扣，跑一次就知道）。第一次调用后回权益页看一眼余额有没有变化，最稳。

## 第三步：在千问 AI 平台创建 API Key

**3.1** 打开 <https://platform.qianwenai.com/>，用你的阿里云账号登录。这里是千问官方的模型服务平台。

![千问 AI 平台首页](photo/step-03-qianwen-home.png)

**3.2** 点右上角头像，选「API Keys」。

![头像菜单里的 API Keys](photo/step-04-avatar-menu.png)

**3.3** 在「按量付费」区域点「创建 API Key」，起个能认出来的描述（比如 `magpie`），点「生成 API Key」。

![点击创建 API Key](photo/step-05-api-keys.png)

![创建按量付费 API Key 弹窗](photo/step-06-create-dialog.png)

**3.4** 复制这串 key 存好，弹窗提示「仅可查看一次」，关掉就只剩掩码版本了。

![复制 API Key](photo/step-07-copy-key.png)

> - 按量付费的 key 以 `sk-ws-` 开头（早期建的是 `sk-`），Token Plan 的 key 以 `sk-sp-` 开头，**两者接口不通用**，别混。
> - key 等于你的钱包：不要发群、不要提交进 git、不要出现在截图里。
> - 这个页面同时给出了两个 Base URL，第五步手动配置时会用到：
>   - OpenAI 兼容：`https://maas.qianwenaiapi.com/compatible-mode/v1`
>   - Anthropic 兼容：`https://maas.qianwenaiapi.com/apps/anthropic`

## 第四步：在 magpie 里添加 Qwen 供应商

**4.1** 打开 magpie，左栏点「供应商」，右上角有「+ 自定义供应商」，下面是预设列表。

![magpie 的供应商页](photo/step-09-magpie-providers.png)

**4.2** 在「供应商 · 模型厂商的 API」一栏里找到 **Qwen（通义千问）**，点开。弹窗里：**区域选「中国」**，把第三步的 key 粘进「API 密钥」，点「添加」。国内账号选中国端点（`dashscope.aliyuncs.com`），海外账号选国际端点（`dashscope-intl.aliyuncs.com`）。

![添加 Qwen 供应商弹窗](photo/step-10-add-qwen.png)

**4.3** 回到供应商列表，Qwen 后面出现绿点，说明已经接上。想看额度，去「观测 → 用量」。

> **配对不上时（401 / 400）**：换「+ 自定义供应商」，协议选 OpenAI，Base URL 填 `https://maas.qianwenaiapi.com/compatible-mode/v1`，key 照抄。这是千问 AI 平台文档给的地址，我实测过域名可达（不带 key 返回 401，属正常）。

## 第五步（可选）：把你已有的账号额度也挂进来，设置自动签到

> ⚠️ **先看完再决定**：把 TRAE、WorkBuddy、Qoder 这类账号的登录态交给本地工具复用，多数服务的用户协议禁止账号共享或额度转用，有被封号的可能。**自动签到同理**——多数平台的每日签到是给真人点的，用工具代签同样可能违规。**仅限本人本机使用，不要出借、不要拿去卖。**

供应商页的「订阅」区域，可以把已经登录过的 Claude、ChatGPT、Copilot、WorkBuddy、Qoder、ZCode、Trae（CN / 国际）等账号额度当成一个 provider 用；点「插件中还有更多」能看到更多适配的 agent 软件，按各自指引登录即可。

![magpie 供应商页的订阅区域](photo/step-11-subscriptions.png)

接上以后在「观测 → 用量」能把这些账号的余额、积分、重置时间放在一起看，哪个快用完了会标出来。卡片上的「自动签到」就是让 magpie 替你每日签到——用之前想清楚上面那段风险。

![观测 → 用量：各家账号的余额与积分](photo/step-12-usage.png)

不想让它读账号，可以在「设置 → 隐私」里关掉「订阅账号」。

## 第六步：在 Agent 里用

**6.1 自动方式（推荐）**：左栏点「Agent」，找到你装了的那个，打开开关，在模型下拉里选 `qwen/…`。**开一个新会话**才会生效。

![Agent 页：打开开关、选模型](photo/step-13-agent.png)

**6.2 手动方式**：左栏点「网关」，页面直接给了 URL、协议和 API Key，抄回你自己的 Agent 里。

![网关页：URL、协议、API Key](photo/step-14-gateway.png)

OpenAI 兼容协议填这三行：

```bash
OPENAI_BASE_URL=http://127.0.0.1:3425/v1
OPENAI_API_KEY=magpie
# Anthropic 协议的工具（Claude Code 等）：
ANTHROPIC_BASE_URL=http://127.0.0.1:3425
ANTHROPIC_API_KEY=magpie
```

网关 key 就填 `magpie` 这个字面值（magpie 的要求），真正的上游 key 在 magpie 里，不会下发给你。

---

## 常见问题

**Q1：学生认证一直不过。**
优先用学信网「教育部学籍在线验证码」，比上传录取通知书快得多。港澳台高校也在范围内。同一人一年只能领一次，领过的账号看不到第二次。

**Q2：券领到了，调用还是提示余额不足 / 欠费。**
代金券不计入账户的现金余额，后付费场景下系统会冻结当月消费金额，账户可用额度要大于冻结金额才能正常调用。做法：往账户充一点当缓冲，或者在平台里设**预算告警**，别让券用完后还继续扣。

**Q3：用哪个模型最划算？**
日常写代码用 `qwen3.8-plus` / `-flash` 这类便宜档，卡住了再切 `-max`。别拿最贵的模型跑批量改格式这种活。具体档位和价格见千问 AI 平台的模型列表。

**Q4：Agent 里换了模型没反应。**
magpie 改的是 Agent 的配置文件，**必须开新会话**；有的 Agent 还要重启进程。还不行就去「网关 → 请求」页，看请求有没有真的经过 magpie。

**Q5：报 404 / 401 / 403。**
按顺序查：Base URL 结尾是不是 `/compatible-mode/v1`（不要带 `/chat/completions`）；用的 key 是不是 `sk-ws-` 这种按量付费 key（Token Plan 的 `sk-sp-` 要走它自己的端点）；这个模型是否支持 OpenAI 兼容协议。

**Q6：领不到 300 元券怎么办？**
magpie 本身不绑阿里云，第四步以后换成别的 provider 就行：DeepSeek、硅基流动、智谱等都有免费额度或极低价档，也在 magpie 的预设列表里。

## 风险与边界

- **账号额度复用有封号风险**。第五步属于个人便利，可能违反对应服务的用户协议；不要出借、不要转售、不要拿去接别人的项目。
- **API key 就是钱**。泄露会被刷额度。不要提交进 git、不要在截图里露出、不要发群。
- **券有期限**，到期作废，超额部分按量扣费。不用了就删掉 API Key，或在 Agent 里把开关关掉。
- **别干违规的事**：转售额度、批量注册、绕过实名，都是平台明令禁止的。

## 参考

| 内容 | 链接 |
| --- | --- |
| 千问 AI 平台（工作台） | <https://platform.qianwenai.com/> |
| 千问 AI 平台 · 获取 API Key | <https://platform.qianwenai.com/docs/api-reference/preparation/api-key> |
| 千问 AI 平台 · OpenAI 兼容接口 | <https://platform.qianwenai.com/docs/api-reference/toolkitframework/openai-compatible/overview> |
| 云工开物（学生权益） | <https://university.aliyun.com/> |
| 云工开物 × 百炼活动说明（抵扣口径） | <https://help.aliyun.com/zh/model-studio/introduction-to-yungongkaiwu> |
| 300 元券可抵哪些费用（细则） | <https://help.aliyun.com/zh/model-studio/bill-query-and-cost-management> |
| magpie 官网（下载） | <https://usemagpie.ai/zh/> |
| magpie 源码与文档 | <https://github.com/yetone/magpie> |

链接与规则于 **2026-11-27** 核对。平台活动、价格和界面会变，操作以页面实际显示为准。
