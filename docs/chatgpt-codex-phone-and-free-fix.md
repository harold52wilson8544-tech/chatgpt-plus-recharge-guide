# ChatGPT Plus 扣款仍显示 Free 怎么查？附 Codex 登录手机验证报错排查清单

> 银河拼车、银河快充运营团队整理。我们运营第三方服务，与 OpenAI 无隶属或授权关系。文内排查步骤均可在 OpenAI 官方账单与对应商品页核验（核对日期：2026 年 12 月 1 日）。

使用 ChatGPT Plus 和 Codex 时，最让人抓狂的往往不是功能本身，而是两个莫名其妙的卡点：
1. **明明已经付了 Plus 的钱，打开网页却还是 Free**；
2. **登录 Codex 时突然弹出手机号码验证，换了好几个号码都提示不支持或无法发短信**。

这篇把这两个高频排错流程写成可以直接照着勾的清单。

---

## 一、扣款后 ChatGPT 仍显示 Free？按这 5 步定位

不要急着重新付款，先按顺序逐项排除，避免重复扣费（参见 [OpenAI 订阅访问故障说明](https://help.openai.com/en/articles/20001056-troubleshooting-chatgpt-subscription-access-and-account-changes) 与 [避免跨渠道重复扣费说明](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web)）：

1. **查登录方式是不是串了号**
   同一邮箱用「邮箱 + 密码」登录，和点击「Continue with Google / Apple」有时可能对应不同账号或历史绑定状态。先退出登录，确认用**下单/订阅时完全一致的邮箱和登录方式**重新进入。
2. **查订阅渠道是网页、App Store 还是 Google Play**
   - 苹果或 Google Play 扣款的，先到手机系统订阅列表看该订阅当前是否处于 Active，以及绑定的是哪一个 ChatGPT 账号；
   - 网页端购买的，在 ChatGPT 设置 → 订阅 / 账单里核对是否有对应发票；
   - 第三方自助原号充值的，先回订单页确认激活流程是否走完并提示成功，再强制刷新 ChatGPT 页面。
3. **查是不是卡在 Team 工作区视图**
   如果账号曾经加入过已过期的 Team 空间，界面右上角/左下角可能默认停留在过期工作区，切回 **Personal（个人版）** 工作区再看套餐状态。
4. **区分「ChatGPT Plus」和「API 平台余额」**
   如果聊天网页显示 Plus 正常，但终端/代码调用 OpenAI API 报错 `insufficient_quota`，这不是 Plus 掉订阅，而是 API Platform 需要单独充值余额（详看 [GPT 账单核对指南](./chatgpt-billing-check.md)）。
5. **找客服查单要准备什么**
   准备好订单号、付款时间、购买渠道截图（遮住完整卡号等隐私信息），不要在任何公开群或评论区发送账号密码、验证码或登录 Token。

---

## 二、Codex 登录弹出手机绑定，反复报错怎么处理？

很多用户在启用 Codex 时会被要求完成手机号验证，常见报错包括：
- 「我们无法向该电话号码发送短信」
- 「不支持虚拟号码 / VoIP」
- 「你请求手机验证的次数过多」

### 为什么容易报错？
OpenAI 对手机号段有严格的风控识别，常见的廉价虚拟号（VoIP）或被高频复用过的接码号段，大多会直接被拒绝发码。

### 排查与解决步骤
1. **先确认别把「手机验证服务」和「Plus 会员」搞混**
   手机验证只解决 Codex 触发短信验证绑定这一步，**它不包含 Plus 会员，也不提供 Codex 使用额度**。账号本身仍需具备可用的 Plus / Pro 订阅或对应权限。
2. **使用合规实卡号段，遇到报错不要死磕同一个号**
   如果使用第三方提供的美区实卡验证服务（例如 [银河快充 Codex 美区手机验证](https://galaxyrecharge.top/products/codexyanzheng?ref=github) 所列的美区 TM 实卡验证），操作要点如下：
   - 拿到卡密后，先在接收页面底部确认**号码有效期**，并在有效期内操作；
   - 输入手机号若提示「无法向该电话号码发送短信」「不支持虚拟号码 / VoIP」「请求次数过多」等，直接在接收页面点击换号重试，直到成功收到短信；
   - **一旦成功收到验证码，该号码即与你的账号绑定，不可再更换**；有效期内可重复接收该绑定号码的验证码。
3. **检查账号本身的订阅归属**
   如果你本来就还没开通 Plus，或者只想省去折腾自己账号的麻烦，可以直接对照 [ChatGPT Plus 拼车方案（含 Codex 双端档位）](./chatgpt-plus-pinche-compare.md) 或 [ChatGPT Plus 原号充值指南](./chatgpt-plus-recharge-guide.md)。

---

## 三、常见误区速查表

| 遇到的现象 | 真实原因多半是 | 先看哪一页 |
| --- | --- | --- |
| 买了 Plus 但写代码调 API 报错余额不足 | ChatGPT 订阅与 API 账单分开计费 | [GPT 账单核对指南](./chatgpt-billing-check.md) |
| 买了 38 元 5 人拼车却不能同时登 GPT 和 Codex | 5 人基础版限定单端二选一 | [ChatGPT Plus 拼车方案对照](./chatgpt-plus-pinche-compare.md) |
| 提前续费原号 Plus 后总天数没累加 | 第三方原号充值新周期覆盖旧周期 | [ChatGPT Plus 原号充值指南](./chatgpt-plus-recharge-guide.md) |
| Codex 登录弹验证且虚拟号收不到短信 | VoIP 号段被风控拦截，需用可用实卡号段 | [Codex 美区手机验证商品页](https://galaxyrecharge.top/products/codexyanzheng?ref=github) |

---

## 四、相关入口与延伸阅读

- **商品与服务页**：[银河快充全部 AI 商品目录](https://galaxyrecharge.top/products?ref=github) · [ChatGPT Plus 原号充值](https://galaxyrecharge.top/products/chatgptplus?ref=github) · [Codex 美区手机验证](https://galaxyrecharge.top/products/codexyanzheng?ref=github) · [银河拼车共享方案](https://galaxyshare.top/chatgpt-plus-gongxiang?ref=github)
- **返回总目录**：[ChatGPT Plus 拼车与充值攻略首页](../README.md)
