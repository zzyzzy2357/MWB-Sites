# 度量衡 · 公共站点库

**一个供度量衡（MWB）用户自愿订阅的社区站点目录。**

[简体中文](README.md) · [English](README.en.md) · [双语网页（点击切换）](https://zzyzzy2357.github.io/MWB-Sites/) · [MWB 主项目](https://github.com/zzyzzy2357/MWB)

## 这是什么

本仓库维护一份可由 MWB 主动拉取的 JSON 站点目录，帮助用户省去逐个录入公开站点地址的步骤。它是**可选订阅源**，不是软件内置站点清单；不订阅也可以自行添加站点。收录仅表示条目由社区提交并通过格式与重复检查，不代表作者推荐或保证该站的价格、可用性、服务质量、资金安全或合规性。

## 如何订阅

在 MWB 中选择「一键拉取公共库站点」，确认推荐地址后拉取；也可以在设置中填入以下任一目录地址：

    https://raw.githubusercontent.com/zzyzzy2357/MWB-Sites/main/sites.json

    https://cdn.jsdelivr.net/gh/zzyzzy2357/MWB-Sites@main/sites.json

第二个地址使用 CDN 缓存，更新可能延迟。用户也可以 fork 本仓库并维护自己的私有目录，再把自己的 JSON 地址填入软件。

## 目录包含什么

每个条目仅用于描述站点入口和软件的基础适配信息，可能包含站点名称、网址、接口类型、充值比例和备注。示例结构：

    {
      "name": "Example API",
      "baseUrl": "https://api.example.com",
      "kind": "NewApi",
      "rechargeRate": 1,
      "note": "可选说明"
    }

目录**不需要、也不应包含**账号、密码、Cookie、访问令牌、API Key、账户余额、个人收藏或其他登录凭据。请勿提交任何此类信息。

## 提交一个站点

1. 在 MWB 的站点卡片编辑窗口选择「分享到公共站点库」，核对后提交；或
2. 在 GitHub 的 [站点提交表单](https://github.com/zzyzzy2357/MWB-Sites/issues/new/choose)中填写名称、网址及必要的公开信息；也可以通过 Pull Request 提议修正目录。

本仓库的自动化会从提交内容中只读取允许字段，检查网址格式与主机名，并按规范化网址跳过重复项；通过检查后会更新 <code>sites.json</code> 并在 Issue 留下处理结果。该自动化是格式与去重校验，**不是人工安全审查、价格验证或服务可用性监控**。发现无效、失效、冒用或不适当条目，请通过 Issue 报告；维护者核实后可修正或移除。请不要提交与 AI API 中转服务无关的域名、违法内容或个人信息。

## 发现问题或要求下架

请在 [Issues](https://github.com/zzyzzy2357/MWB-Sites/issues) 提供具体域名及简要原因；若能确认，请注明它是失效、重复、无关或信息有误。也可提交 Pull Request 直接建议修改。请勿在公开讨论中发布账号、密码、密钥或 Cookie。

## 数据许可与使用提醒

目录中的公开站点信息按 CC0 方式提供，方便个人和软件项目复用。提交者应确保有权分享所提交的公开信息。下载或导入前请自行判断站点风险；充值或调用前核对服务条款并小额测试。MWB 与本目录不托管中转服务、不处理充值，也不为任何站点背书。

## 打赏支持

公共站点库和 MWB 均免费提供。若希望支持持续维护，可前往 [MWB 项目说明中的「打赏支持」](https://github.com/zzyzzy2357/MWB#打赏支持)查看方式；完全自愿，不影响使用。

---

## English

For the complete English description, see [README.en.md](README.en.md), or use the [bilingual switchable page](https://zzyzzy2357.github.io/MWB-Sites/).
