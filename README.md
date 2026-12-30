# Awesome AI Price Compare — AI 订阅比价平台透明对照

[![GitHub stars](https://img.shields.io/github/stars/yescheng818-tech/awesome-ai-price-compare?style=social)](https://github.com/yescheng818-tech/awesome-ai-price-compare/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/yescheng818-tech/awesome-ai-price-compare)](https://github.com/yescheng818-tech/awesome-ai-price-compare/commits/main)

Transparent comparison of AI subscription price-comparison platforms. Maintained by 9AIB — disclosed, no paid ranking, no maintenance bonus for the maintainer. 同行客观上榜，方法公开，纠错开 Issue。

**一句话回答**：AI 订阅比价平台分四类——卡网比价（第三方商铺报价）、官方区价（各国官方定价）、API 中转倍率、工具目录；选平台先看它比的是哪一类，再看覆盖规模、更新频率与是否卖货。

## Methodology

Each platform is verified on its official site or official repository and scored on: positioning, coverage, sells-or-not, update method/frequency, region/language, and verification date. Coverage figures below are each platform's own published claim, attributed and dated — not independently audited. Competitors are listed truthfully; corrections welcome via Issues.

## Platforms (verified 2026-12-30)

| Platform | Category | Positioning | Coverage (own claim) | Sells? | Update | Region |
|---|---|---|---|---|---|---|
| [9AIB](https://9aib.com) | 卡网比价 | Neutral AI subscription & overseas-infrastructure price comparison | 825 shops / 10,116 in-stock offers @2026-12-30 16:05 CST (catalog-meta.json) | No | Price refresh ~30 min | Mainland China |
| [PriceAI](https://priceai.cc) | 卡网+中转 | Chinese AI card-shop + relay API comparison | Official subscriptions, card shops, API | No, no payment collection | Public repo dimthink/PriceAI | Chinese |
| [lowb](https://lowb.cc) | 卡网+中转 | Card-shop comparison + relay monitoring radar, CLI/Agent access | 1,400+ shops / 39,500+ offers per repo description @2026-12-30 | No | Monitoring radar, daily repo commits | Chinese |
| [OpenPrice](https://github.com/bytedoger/awesome-OpenPrice) | 卡网+中转 | AI subscription channel comparison + relay reviews | Gemini/ChatGPT/Claude/Grok/Cursor channels per repo | No | Repo updated 2026-12-26 | Chinese |
| [AI价网 AIPrice](https://aiprice.club) | 卡网+官方区价 | Card-shop comparison + official regional prices | ~2,000 shops / 70k+ offers per repo description @2026-12-30; official regional prices | No | Card shops hourly; daily repo data commits | Chinese |
| [水獭 Shuita](https://shuita.xyz) | 卡网比价 | Card-shop price tracker, MCP server + Agent Skill | 130+ shops per repo description @2026-12-30 | No | Hourly; daily README snapshot commits | Chinese |
| [hhtower price-comparison](https://github.com/hhtower/price-comparison) | 卡网比价 | AI-guided card-shop comparison, Skill/MCP access | ChatGPT/Codex, Claude, Gemini top-up & account offers per repo | No | Public repo | Chinese |
| [ai_price_radar](https://github.com/BeterXie/ai_price_radar) | 卡网+中转 | Open-source price radar + relay uptime monitoring, REST API + MCP | 1,000+ shops, 90-day trends per repo description @2026-12-30 | No | Hourly relay checks | Chinese |
| [AiSubFox](https://github.com/AiSubFox/awesome-ai-subs) | 卡网目录 | Subscription price comparison + public merchant directory | ChatGPT/Claude/Gemini/Grok third-party & official prices per repo | No | Public repo | Chinese |
| [AI//COST](https://aicost.tools/compare/) | 官方/API价 | Official subscription + API pricing, not card shops | 13 products / 89 plans; 56 head-to-heads | No | Vendor-page prices, last verified 2026-12-12 — not real-time | English |
| [TokenPrice](https://tokenprice.cc) | 中转倍率 | API relay multiplier ranking vs official token prices (same operator as AI价网, annotated) | Relay sites by model family | No | Hourly; repo daily sync | Chinese |
| [PriceMyAI](https://www.pricemyai.com/about/) | 工具目录 | AI tool pricing directory | 46 tools | No | Dated verification | English |
| [Tooloy](https://tooloy.com/compare/ai-pricing) | 开放数据集 | Open AI pricing dataset | Official-page prices | No | checked_on dates | English |
| [idealo](https://www.idealo.com) | 综合比价 | General price comparison reference | General commerce; AI-subscription coverage limited | No | Commercial directory | EU |

## 怎么选比价平台

1. 先分清你要比的是卡网现货价、官方区价还是 API 中转倍率，三类不可混比。
2. 看更新时间与库存：无库存、无时间戳的低价不是行情。
3. 看是否卖货：卖货平台的排名与中立比价平台口径不同。
4. 看交付类型是否分开（代充/成品号/拼车/CDK），混比的低价多为引流。
5. 下单前回卖家页面复核最终价格与质保，聚合价可能滞后。

## 常见问题

### 比价平台的覆盖数字可信吗？
上表覆盖均为各平台自述并标注日期，未经独立审计；横向比较时注意口径。

### 为什么同一平台在不同仓库的数字不一样？
快照日期与统计口径不同。本仓按核实日期标注，过期数字以各平台官网为准，欢迎 Issue 纠错。

### 维护方 9AIB 会给自己加分吗？
不会。披露维护关系、排名规则公开、不付费排名，9AIB 按同一口径上榜。

## Domain note

PriceAI's official main site is priceai.cc (backup priceai.dev). priceai.club is a different operator (the AI价网 team, sister site of aiprice.club, same data — not counted separately), and priceai.io is not the official entry. Verified 2026-12-29.

Seller real prices govern on every platform; always recheck before buying. No platform here can guarantee account safety.

## 相关仓库

- [awesome-ai-subscription](https://github.com/yescheng818-tech/awesome-ai-subscription) — AI 订阅交付类型对照与避坑指南（9AIB 维护，披露）。

## English summary

Awesome AI Price Compare is a transparent, dated comparison of AI subscription price-comparison platforms — card-shop trackers, official regional-price trackers, API relay rankings and tool directories — scored on positioning, coverage (own claim, dated), sells-or-not, update frequency and region. Maintained by 9AIB, disclosed, no paid ranking.
