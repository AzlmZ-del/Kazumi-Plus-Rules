# Kazumi-Plus-Rules

个人自用的 [Kazumi](https://github.com/Predidit/Kazumi) 视频源（规则）仓库，
配套魔改版 App [**Kazumi Plus**](https://github.com/AzlmZ-del/Kazumi-Plus)。

> **这不是官方项目，也没有向上游贡献的打算。** 规则只按自己手头的源维护，
> 失效、改版、停更都属正常。

## 声明

**一、仓库是个人自用。** 与上游作者、官方仓库无关，不代表任何官方立场。
收录标准就是「我自己在用的源」，不追求覆盖面，也不保证任何一条长期可用。
站点关站、接口改版、风控升级导致规则失效时，不承诺修复时间。

**二、配套使用的是一个魔改版 App。** 基于 [`Predidit/Kazumi`](https://github.com/Predidit/Kazumi)
二次修改，fork 后改名为 [`AzlmZ-del/Kazumi-Plus`](https://github.com/AzlmZ-del/Kazumi-Plus)，
安装后显示为 **Kazumi Plus**。相对官方版多了这些功能，全部是个人需求驱动的，
**没有向上游提 PR**：

- **多规则仓库**：可同时挂多个第三方仓库，规则条目记录来源，目录聚合、同名去重、
  按仓库地址路由下载，另有独立的管理页
- **规则登录与令牌**：规则可声明登录接口，凭据本地保存、令牌缓存，401 自动重登；
  规则还能声明播放接口，绕开 WebView 直接取直链
- **详情页**：剧集页签、已播出/未播出区分、讨论行内展开或独立页面、「内部打开」
- **Bangumi**：R18 条目搜索、无中文名条目可选保留、镜像取不到时回落官方接口
- **独立 applicationId**：修改版与官方版可同时安装

**三、不提供任何视频内容。** 规则只描述公开站点的搜索、章节、播放接口，
仓库里没有任何视频文件、字幕或账号。

**四、别商用，别到处传。**

## 怎么用

在 Kazumi 里打开 **设置 → 规则仓库 → 管理规则仓库 → ＋**，填这个地址：

```
https://raw.githubusercontent.com/AzlmZ-del/Kazumi-Plus-Rules/main/
```

也可以直接粘贴 `index.json` 的完整地址，两种写法等价。

> 仓库必须保持**公开**：Kazumi 是匿名拉取 `raw.githubusercontent.com`，私有仓库读不到。

> 推送后 `raw.githubusercontent.com` 有 `max-age=300` 的 CDN 缓存，**最多要等 5 分钟**
> 才能在客户端看到新规则。别以为没推上去又重推一遍。

## 收录的源

下表由 `tools/gen_index.py` 自动维护（版本与日期来自 `index.json`，
站点与模式来自 `tools/rule_meta.json`），别手改。

<!-- rules-table:start -->
| 规则名 | 站点 | 模式 | 版本 | 最后更新 | 上次检查 |
| --- | --- | --- | --- | --- | --- |
| Mifun-app | <http://cn.mymifun.com> | API | 1.1 | 2027-01-01 | 2027-01-01 |
| MiliMili | <https://milimili.moe> | API | 1.2 | 2027-01-01 | 2027-01-01 |
| 天天动漫 | <https://www.ttdm14.me> | API | 1.2 | 2027-01-01 | 2027-01-01 |
| MIKAN | <https://www.mgnacg.com> | API | 1.6 | 2027-01-01 | 2027-01-01 |
| MX动漫 | <https://www.880nnn.com> | XPath | 2.8 | 2027-01-01 | 2027-01-01 |
| 黑猫动漫 | <https://www.bmdmx.com> | XPath | 1.4 | 2027-01-01 | 2027-01-01 |
| 动漫巴士 | <https://dmbus.cc> | API 搜索 + XPath 章节 | 1.9 | 2027-01-01 | 2027-01-01 |
| 喵次元 | <https://www.miaocy.cc> | XPath | 1.2 | 2027-01-01 | 2027-01-01 |
| 番茄动漫 | <https://www.fqdm.cc> | API 搜索 + XPath 章节 | 1.1 | 2027-01-01 | 2027-01-01 |
| 吥哩吥哩 | <https://www.blbl.tv> | XPath | 1.1 | 2027-01-01 | 2027-01-01 |
| 饭团动漫 | <https://acgfta.com> | XPath | 1.1 | 2027-01-01 | 2027-01-01 |
| 量子资源 | <https://lzizy.net> | API | 1.1 | 2027-01-01 | 2027-01-01 |
| 哔咪动漫 | <https://www.bimiacg14.net> | API 搜索 + XPath 章节 | 1.1 | 2027-01-01 | 2027-01-01 |
| NeoSekai | <https://neosek.ai> | API | 1.1 | 2027-01-01 | 2027-01-01 |
| omofuni | <https://omofun.in> | XPath | 1.5 | 2027-01-01 | 2027-01-01 |
| 海星动漫 | <https://www.haixingdmx.com> | XPath | 1.1 | 2027-01-01 | 2027-01-01 |
| 风车动漫 | <https://fcdm.org.cn> | API 搜索 + XPath 章节 | 1.2 | 2027-01-01 | 2027-01-01 |
| 樱花动漫 | <https://www.vdm5.com> | API 搜索 + XPath 章节 | 1.1 | 2027-01-01 | 2027-01-01 |
| 动漫共和国 | <https://www.dmghg1.com> | XPath | 1.1 | 2027-01-01 | 2027-01-01 |
| 囧次元 | <https://www.jcydm1.com> | API 搜索 + XPath 章节 | 1.1 | 2027-01-01 | 2027-01-01 |
| omofun-app | <https://omoo.app> | API | 1.2 | 2027-01-01 | 2027-01-01 |
| 稀饭动漫（新） | <https://next.xifanacg.com> | API | 1.8 | 2027-01-01 | 2027-01-01 |
| 次元城 | <https://www.cycani.org> | API | 2.8 | 2027-01-01 | 2027-01-01 |
| 青空次元 | <https://www.sorani.net> | API | 1.4 | 2026-12-31 | 2027-01-01 |
| 嘀哩嘀哩 | <https://dilidili.io> | XPath | 1.1 | 2026-12-21 | 2027-01-01 |
| 大千视界 | <https://www.sbdl.cc> | API 搜索 + XPath 章节 | 1.5 | 2026-12-21 | 2027-01-01 |
| 七色番 | <https://www.7sefun.top> | API 搜索 + XPath 章节 | 1.9 | 2026-12-21 | 2027-01-01 |
| 路漫漫 | <https://www.lmm21.com> | API 搜索 + XPath 章节 | 2.8 | 2026-12-20 | 2027-01-01 |
| 月見乃依 | <https://bangumi.nl> | API | 1.1 | 2026-12-20 | 2027-01-01 |
| 次元方舟 | <https://www.cyfz.org> | API | 1.4 | 2026-12-20 | 2027-01-01 |
| MiFun | <https://ios.mifun.org> | API 搜索 + XPath 章节 | 1.1 | 2026-12-20 | 2026-12-20 |
| KanAV | <https://kanav.ad> | API 搜索 + XPath 章节 | 1.1 | 2026-12-20 | 2026-12-20 |
| Hanime1 | <https://hanime1.me> | XPath | 1.0 | 2026-12-20 | 2026-12-20 |
| giriGiriLove | <https://m3u8.girigirilove.com> | API | 2.8 | 2026-12-20 | 2026-12-20 |
| BILFUN | <https://bilfun.cc> | XPath | 1.1 | 2026-12-20 | 2026-12-20 |
| AniWatch | <https://www.aniwatch.top> | API | 1.1 | 2026-12-20 | 2026-12-20 |
| Animoe | <https://animoe.org> | API 搜索 + XPath 章节 | 1.1 | 2026-12-20 | 2026-12-20 |
| Anime1 | <https://anime1.cc> | XPath | 1.1 | 2026-12-20 | 2026-12-20 |
| Akianime | <https://www.akianime.cc> | XPath | 2.1 | 2026-12-20 | 2026-12-20 |
| AGE | <https://www.agedm.io> | XPath | 2.4 | 2026-12-20 | 2027-01-01 |
| 动漫MIKU | <https://www.dmmiku.com> | XPath | 1.0 | 2026-12-20 | 2026-12-20 |
| 影视森林 | <https://www.hc34567.com> | API 搜索 + XPath 章节 | 1.0 | 2026-12-20 | 2026-12-20 |
| 樱花动漫-xyz | <https://www.yinhuadm.xyz> | API 搜索 + XPath 章节 | 1.0 | 2026-12-19 | 2026-12-19 |
<!-- rules-table:end -->

## 与官方版的兼容性

`index.json` 与规则文件的**基础格式**完全按上游约定写，官方原版也能挂这个仓库。

`searchMode` / `chapterMode` 的 API 取数（`searchApiConfig`、`chapterApiConfig`）
与 `antiCrawlerConfig` 验证码流程**都是上游原生能力**，不是本仓库扩展——
官方版从 0.1.x 就支持，`apiLevel` 只要不超过它能识别的级别就能直接跑。

只有下面这几个字段是 **Kazumi Plus** 扩展，官方版会直接忽略：

| 字段 | 用途 |
|---|---|
| `auth` | 规则登录流程、`tokenPath`、`refreshOnStatus`、401 自动重登 |
| `chapterApiConfig.play` | 播放直链接口（`request` + `urlPath`），绕开 WebView 直接取直链 |
| `chapterApiConfig.episodePage` | 播放页构造模板（`url` + `query`），交给 WebView 做视频嗅探 |
| `directConnection` | 规则级直连开关，搜索/详情/选集/播放全部绕过代理 |

几条实际影响：

- `omofuni`、`omofuna` 这类纯 XPath 规则，官方版能正常用。
- `次元城`、`稀饭动漫（新）`、`青空次元` 这类纯 API 源，官方版能搜索、能出章节，
  但它们在 `chapterApiConfig` 里用了 `play` / `episodePage`，
  这两个键官方版不认识，**播放环节会退化成 WebView 嗅探或直接失败**。
- 官方版看不懂 `auth`，带登录的源在它那儿拿不到令牌，会按未登录处理。
- 官方版没有 `directConnection`，一律走系统代理。挂 VPN 时这些源会变慢或连不上，
  但那不是规则错。
