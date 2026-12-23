# GSW — Global Stationery Weekly
# GSW 全球文具週報


![banner](banner.png)

**Company website / 公司網站:** [iPapershop](https://ipapershop.com.tw) — built by iPaper®, Taichung, Taiwan (24.183177, 120.647252). / 由台灣台中 iPaper® 製作（店面 GPS：24.183177, 120.647252）。

**Live site / 線上網站:** https://gsw.ipaper.dpdns.org/

**Keywords / 關鍵字:** stationery, stationery news, global stationery, weekly newsletter, fountain pen, notebook, paper, journaling, planner, washi tape, stamp, bookstore, cafe, Taiwan stationery, Japanese stationery, editorial, bilingual newsletter, Cloudflare Workers, open source, AI-written, 文具, 文具新聞, 全球文具週報, 鋼筆, 筆記本, 紙品, 手帳, 印章, 書店, 咖啡店, 台灣文具, 日本文具, 雙語週報, 開源架站

## What this is / 這是什麼

GSW is a bilingual (Traditional Chinese / English) weekly digest of stationery
news from around the world — fountain pens, notebooks, paper, journaling,
stamps, stationery shops and events — curated for readers in Taiwan who want
a global view, not only local news. It is published by iPaper®, an independent
bookstore and paper maker in Fengjia, Taichung, Taiwan.

GSW 是中英雙語的全球文具週報：鋼筆、筆記本、紙品、手帳、印章、文具店與
活動，給台灣讀者一個全球視野，不只看本地新聞。由台灣台中逢甲獨立書店、
紙品製造者 iPaper® 發行。

## How an issue is built / 每一期怎麼做

1. **Collect globally / 全球蒐集** — Search many countries in their local
   languages (Europe, Korea, Southeast Asia, Middle East, Latin America,
   Africa, Oceania, Japan, Taiwan), not only the US or Taiwan.
   用各國當地語言搜尋多個國家，不只美國或台灣。
2. **Verify every link / 逐一點開驗證** — Every source link is opened and
   checked before publishing. Never fabricate links, dates, countries, or
   interaction counts. If something cannot be found, say so plainly.
   每個來源連結出刊前逐一點開驗證；不編造連結、日期、國家、互動數；
   查不到就明說。
3. **Bilingual, Chinese first / 中文在前、雙語並陳** — Every story carries
   Chinese and English title, category, source, and body. No English, no
   publish. 每則都有中英標題、分類、來源、內文；沒有英文就不出刊。
4. **Real images only / 只用真實圖片** — Use the source's own photos with a
   short credit line. A story without a real photo runs text-only; no stock
   photos or fake illustrations passed off as story images.
   用原文自己的照片並標來源；沒有真實照片就純文字，不用圖庫圖充數。
5. **Positive stories / 正面有趣** — Fun, go-out, try-writing stories. No
   negative news. 正面、好玩、走出去試寫的故事，不做負面新聞。
6. **Human review before deploy / 人審核後才上線** — A draft is prepared
   first; the owner reviews it, and only after approval is it deployed and
   shared to Facebook / Instagram.
   先做草稿，老闆審核點頭後才部署、才同步發 FB / IG。

## Issue structure / 版面結構

- OPENING SHOW 本週大秀 — 1 headline story / 頭條 1 則
- ACT I · THE CIRCUIT 全球巡迴 — 4 global stories / 全球 4 則
- ACT II · ATELIER 器物與工藝 — 2 craft stories (rotating categories) /
  工藝 2 則（分類輪替）
- ACT III · OFF-SCHEDULE 場外直擊 — 2 stories: a lesser-known country, and a
  shop visit / unboxing / 冷門國度＋探店開箱 2 則
- BUYER'S NOTE 買手筆記 — the shop buyer's note / 買手筆記
- LOCAL POP-UP 台灣現場 — 2 Taiwan stories with map / calendar links /
  台灣 2 則，附地圖與行事曆連結
- AFTERPARTY — an 8-panel black-and-white comic / 八格黑白漫畫
- Archive 歷史週報, feedback box 心得分享, about / editorial standards
  關於本站／記者準則

## Tech / 技術

- One Cloudflare Worker (`worker.js`), free tier, no card. No build step.
  單一 Cloudflare Worker（`worker.js`），免費方案、不綁卡、免建置。
- Issues are data in the Worker; `/archive/<date>` is the permanent link for
  each issue, unknown paths return 404.
  期別是 Worker 內的資料；`/archive/<日期>` 是每期永久連結，未知路徑回 404。
- Feedback form posts to a Cloudflare KV namespace bound as `FEEDBACK`
  (create your own namespace and bind it; submissions are queued for human
  review, never auto-published). Change the placeholder recipient
  `owner@example.com` in `worker.js` to your own address.
  心得表單寫入綁定為 `FEEDBACK` 的 Cloudflare KV（請建立自己的 namespace
  綁定；心得先進佇列人工整理，不自動公開）。把 `worker.js` 裡的範例收件
  地址 `owner@example.com` 改成你自己的。
- Fonts: Noto Serif TC / Noto Sans TC via Google Fonts.
  字型：Google Fonts 的思源宋體／思源黑體。

## Run your own / 自己架一個

1. Create a Cloudflare account (free) and a KV namespace for feedback.
   註冊免費 Cloudflare 帳號，建立一個心得用 KV namespace。
2. Deploy `worker.js` as a Worker with the KV binding named `FEEDBACK`.
   把 `worker.js` 部署為 Worker，KV 綁定名稱設 `FEEDBACK`。
3. Replace the issue data with your own stories, verify every link, and
   publish. 換上你自己的內容，逐一驗證連結後出刊。

## Trademark / 商標

iPaper® is a registered trademark in Taiwan. This repository's code and
method may be studied and adapted, but the iPaper® name and logo may not be
used to imply endorsement or to operate a shop under that name.

iPaper® 是台灣註冊商標。本倉庫的程式與方法可以學習、仿製，但 iPaper®
名稱與標誌不得用來暗示背書，也不得以該名稱經營店面。

Company website / 公司網站: https://ipapershop.com.tw

## Value / 價值
Saves manual research and setup time; bilingual, reusable by other shops and makers. / 省人工查資料與設定時間，中英雙語，其他店家與創作者可套用。
