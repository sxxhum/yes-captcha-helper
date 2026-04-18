# yes-captcha人机助手：从注册到自动过验证码，一步一步带你搞定

验证码这个东西，真的是让人又爱又恨。

爱的是它确实拦住了一堆机器人，恨的是有时候自己也被拦得一脸蒙——点了八张红绿灯的图，系统说不对，再来一遍，这次把消防栓也点上了，又说不对……

如果你经常做自动化任务、爬虫开发、账号批量注册，或者就是个普通用户但恰好要频繁操作某些需要验证码的网站，你大概已经在想一件事：有没有什么工具能帮我自动过掉这玩意儿？

答案是有的，而且已经有现成的服务做得相当成熟。今天这篇文章，就来完整演示怎么用 **YesCaptcha 人机助手** ——从注册账号、安装插件，到配置 API、自动识别各类验证码，手把手带你走完全程。

---

## 开始之前：你需要准备什么

在正式操作之前，先搞清楚几件事：

**YesCaptcha 是什么？**

YesCaptcha 是一个验证码自动识别服务平台，同时提供两种使用方式：浏览器插件（适合普通用户和日常使用）和 API 接口（适合开发者集成到自动化脚本中）。它支持的验证码类型包括：

- reCaptcha V2（普通版和企业版）
- reCaptcha V3（包括强制 0.7 分值模式）
- hCaptcha（协议接口 + 图像识别）
- Cloudflare Turnstile
- Cloudflare 5秒盾
- AWS 图像识别
- Funcaptcha 图像识别
- 图片不定长英文数字验证码（ImageToTextTask）

**你需要准备的东西：**

1. 一个谷歌 Chrome 浏览器（或 Firefox）
2. 可以访问 Chrome 应用商店的网络环境（需要代理）
3. 一个 YesCaptcha 账号（下面马上注册）

---

## 第一步：注册账号，获取 ClientKey

所有功能的起点都是账号。👉 [点这里注册 YesCaptcha 账号](https://yescaptcha.com/i/0WXxe1)，填写昵称、邮箱、验证码和密码，完成注册。

> **注意**：注册页面本身也有 reCaptcha 验证，所以你需要在能正常访问谷歌服务的网络环境下操作，否则验证码不会显示，注册会失败。

注册登录后，进入后台仪表盘，往下滚动，会看到你的 **ClientKey**（也叫账户密钥 API KEY）。把这串字符复制保存好——它是后续所有操作的核心凭证，无论是配置插件还是调用 API，都要用到它。

**关于点数（积分）：**

YesCaptcha 按点数计费，汇率是 **1元人民币 = 1000点**。新用户注册后平台会赠送一定点数供你试用，感受一下服务质量再决定是否充值。

---

## 第二步：安装人机助手插件（浏览器版）

如果你不想写代码，只是想让浏览器在遇到验证码时自动帮你点，插件版本就是最省事的方案。

**Chrome 安装方式（推荐）：**

打开 Chrome 浏览器，在地址栏输入：

chrome://extensions/

点击右上角的"三"按钮 → 打开 Chrome 应用商店 → 搜索 **"YesCaptcha 人机助手"**，找到对应插件点击安装。

或者直接在应用商店搜索 `YesCaptcha` 也能找到。这种方式的好处是插件可以自动更新，不用手动维护版本。

**Firefox 安装方式：**

进入 Firefox 扩展商店，同样搜索 YesCaptcha，找到对应扩展安装即可。官方也提供安装包下载，适合无法访问扩展商店的场景。

**安卓手机安装：**

在安卓手机上安装 Kiwi Browser（一款支持 Chrome 扩展的安卓浏览器），然后用上述 Chrome 安装方式安装插件即可。

**指纹浏览器（比特浏览器）安装方式：**

打开比特浏览器 → 扩展中心 → 添加自定义扩展 → 添加 Chrome 商店扩展 → 识别 Chrome 商店扩展 → 输入插件详情 URL 后确认。

---

## 第三步：配置插件，填入你的密钥

插件装好后，点击浏览器右上角的 YesCaptcha 图标，进入插件设置页面。

找到 **ClientKey（账户密钥）** 输入框，把你在第一步复制的那串密钥粘贴进去，保存。

这一步做完之后，插件就正式激活了。之后你在任何网页遇到支持的验证码类型（reCaptcha、hCaptcha 等），插件会自动检测并开始处理——你几乎感知不到，页面就直接过了。

**高级设置里有几个值得关注的选项：**

- **JS 注入配置**：可以控制插件将控制对象注入 JS 上下文，如果你发现某些网站能检测到插件，可以尝试关闭这个选项（默认开启）
- **funcaptcha 失败重试配置**：可以设置识别失败后的重试次数
- **recaptcha 单图等待时间**：适配一些响应较慢的场景

---

## 第四步：调用 API 接口（开发者进阶）

如果你在做自动化开发，需要在脚本里调用验证码识别服务，API 方式是更灵活的选择。

**基本调用逻辑：**

1. 向 `https://api.yescaptcha.com/createTask` 发送 POST 请求，提交验证码任务
2. 获取返回的 `taskId`
3. 轮询 `getTaskResult` 接口，直到状态变为 `ready`，获取识别结果

**以 Python SDK 为例，调用 reCaptcha V2 的完整流程：**

python
from yescaptcha.task import NoCaptchaTaskProxyless
from yescaptcha.client import Client

CLIENT_KEY = "你的ClientKey"
website_url = 'https://目标网站地址'
website_key = '目标网站的reCaptcha siteKey'

client = Client(client_key=CLIENT_KEY, debug=True)
task = NoCaptchaTaskProxyless(website_key=website_key, website_url=website_url)
job = client.create_task(task)
print('识别结果：', job.get_solution())


SDK 对异步任务做了自动轮询处理，`job.get_solution()` 会一直等到结果返回才会继续执行，不需要你手动轮询。

**中国区用户注意：**

YesCaptcha 有国际节点和中国节点两套服务。默认使用国际节点，在国内访问可能不稳定。在初始化 Client 时设置 `region` 参数切换到中国节点，可以获得更稳定的响应速度。

👉 [注册账号并获取 ClientKey](https://yescaptcha.com/i/0WXxe1)，然后就可以开始调 API 了。

---

## 第五步：了解各类验证码的识别点数消耗

每次调用 API 会根据任务类型扣除对应点数，提前了解定价能帮你合理规划预算。下面是完整的任务类型与计费一览表：

| 验证码类型 | 任务类型名称 | 点数消耗 | 说明 |
|---|---|---|---|
| 图片不定长英文数字 | ImageToTextTaskMuggle | 2点 | 基础版图片识别 |
| 图片不定长英文数字 | ImageToTextTaskM1 | 15点 | 高精度版 |
| reCaptcha V2 协议 | NoCaptchaTaskProxyless | 15点 | 返回response值，无需模拟点击 |
| reCaptcha V2 协议 | RecaptchaV2TaskProxyless | 20点 | 协议接口 |
| reCaptcha V2 企业版 | RecaptchaV2EnterpriseTaskProxyless | 20点 | 企业版协议 |
| reCaptcha V2 图像识别 | ReCaptchaV2Classification | 6点 | 返回坐标，需模拟点击 |
| reCaptcha V3 协议 | RecaptchaV3TaskProxyless | 20点 | 无感验证 |
| reCaptcha V3 协议（高质量） | RecaptchaV3TaskProxylessM1 | 25点 | 更高分值 |
| reCaptcha V3（强制0.7分值） | RecaptchaV3TaskProxylessM1S7 | 30点 | 强制高分值模式 |
| reCaptcha V3 企业版 | RecaptchaV3EnterpriseTask | 20点 | 企业版 |
| reCaptcha V3 企业版（高质量） | RecaptchaV3EnterpriseTaskM1 | 25点 | 高质量企业版 |
| hCaptcha 协议 | HCaptchaTaskProxyless | 30点 | 协议接口 |
| hCaptcha 图像识别 | HCaptchaClassification | 8点 | 返回坐标，需模拟点击 |
| AWS 图像识别 | AwsClassification | 8点 | AWS验证码 |
| Funcaptcha 图像识别 | FunCaptchaClassification | 3点 | 返回坐标 |
| Cloudflare Turnstile | TurnstileTaskProxyless | 25点 | 标准Turnstile |
| Cloudflare Turnstile（高质量） | TurnstileTaskProxylessM1 | 30点 | 高质量版本 |
| Cloudflare 5秒盾 | CloudFlareTaskS2 | 25点 | 返回cookies值，官方不推荐 |

**汇率参考：** 1元人民币 = 1000点。按最常用的 reCaptcha V2（NoCaptchaTaskProxyless，15点）计算，1元钱可以识别大约66次，成本极低。

👉 [充值点数，开始使用](https://yescaptcha.com/i/0WXxe1)

---

## 第六步：升级 VIP，享受充值赠送

充得越多，赠送越多——YesCaptcha 的 VIP 体系是按累计充值金额自动升级的，一次性大额充值直接跳级，首充也适用。

| VIP等级 | 累计充值金额 | 赠送比例 | 实际到账（以充值1000元为例） |
|---|---|---|---|
| VIP 1 | ¥10 起 | 2% | — |
| VIP 2 | ¥100 起 | 5% | — |
| VIP 3 | ¥500 起 | 8% | — |
| VIP 4 | ¥1,000 起 | 10% | 1,100元等值点数 |
| VIP 5 | ¥2,000 起 | 15% | — |
| VIP 6 | ¥3,000 起 | 20% | — |
| VIP 7 | ¥6,000 起 | 25% | — |
| VIP 8 | ¥12,000 起 | 30% | — |

等级是根据**历史累计充值金额**计算的，每次充值后自动升级，到账同时赠送对应比例的点数。比如一次性充值1000元，直接升到VIP4，实际到账1100元等值点数。

此外，通过邀请链接注册的用户，会直接继承邀请人的一定VIP等级起点，注册就有优惠。

👉 [通过邀请链接注册，直接享受VIP等级优惠](https://yescaptcha.com/i/0WXxe1)

---

## 第七步：有需要可以考虑独享服务器

如果你的业务量比较大，需要批量高并发地识别图像验证码，可以考虑独享服务器方案。

独享服务器的核心优势是**按时间计费，不限请求量**——租用期间无限次调用，不扣点数，适合大量图片识别场景。

几个关键参数：

- 最低起租时长：4小时
- 支持的接口类型：reCaptcha V2 图像识别、hCaptcha 图像识别、ImageToTextTask（注：协议类接口不在独享服务器范围内）
- 目前仅支持香港地区节点
- 并发建议：2核机器 ≤ 20 并发线程，4核 ≤ 50，8核 ≤ 100，16核 ≤ 200

实测数据参考（2核4G机器）：reCaptcha 1x1小图平均 0.97秒/张，3x3大图约 3.26秒/张，综合 TPS 约 15，每小时可处理约 5.4 万张图片。

---

## 常见错误与排查

**问题一：插件装好了但没有自动识别**

先检查 ClientKey 是否填写正确，确认账户有足够点数。有些网站的验证码嵌套在 iframe 里，插件需要一点时间检测，等待几秒再观察。

**问题二：注册时验证码不显示**

注册页面用了 reCaptcha 验证，需要能正常访问谷歌服务的网络环境。切换代理后刷新页面即可。

**问题三：API 调用状态一直是 processing**

属于正常现象——某些任务（如 NoCaptchaTaskProxyless）是异步的，识别需要一定时间。Python SDK 里 `auto_join=True`（默认值）会自动轮询等待，不需要额外处理。

**问题四：某些网站识别失败率偏高**

可以查看官方「不支持的网站列表」确认目标网站是否在支持范围内。如果在支持范围内但成功率偏低，可以尝试切换同类型的高质量任务（如 M1 后缀版本）。

---

## 总结

整套流程走下来其实并不复杂：注册账号拿密钥 → 安装插件或配置 API → 选择对应验证码类型发任务 → 拿到识别结果。

对于只想让浏览器自动过验证码的普通用户，装个插件填一下密钥就够了，后续几乎不需要任何操作。对于开发者，API 文档完整，SDK 封装友好，上手成本很低。

计费方面，按点数计费的模式对使用量不稳定的场景很友好——用多少花多少，不会有按月订阅的浪费。大批量需求可以往 VIP 等级冲，赠送比例相当实在。

👉 [立即注册 YesCaptcha，新用户赠送试用积分](https://yescaptcha.com/i/0WXxe1)
