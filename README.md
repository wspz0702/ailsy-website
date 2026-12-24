# Ailsy Website

Source code for [ailsy.asia](https://ailsy.asia) — the bilingual studio
site for **Ailsy**, an AI advertising studio making 15-second e-commerce
video ads for Tmall, TikTok, Douyin and Taobao, with a focus on sports
shoes and apparel.

- English version at `/`
- 中文版 at `/zh/`
- Manual language switch (EN | 中文), no auto-redirect

## Tech

- Static HTML / CSS / JavaScript — no build step
- Hosted on Cloudflare Pages
- Case-study videos are served separately and are **not** included in this
  repository (client and brand media rights). Placeholder slots mark where
  they load in production.

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Structure

```
.
├── index.html        # English homepage
├── zh/
│   └── index.html    # 中文首页
└── assets/           # styles, scripts and placeholder media
```

## Contact

- Website: [ailsy.asia](https://ailsy.asia)
- Email: czr5066@ailsy.asia

© Ailsy. All rights reserved. The code is shared for reference; brand
assets, copy and client media may not be reused without permission.
