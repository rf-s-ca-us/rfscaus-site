# rfscaus-site

[rfscaus.com](https://rfscaus.com) 的个人展示站源码：单页、纯静态（一个 `index.html` + 图片），托管在 Cloudflare Pages（项目名 `rfscaus`），apex 域名直连。

## 当前版本

v6（2026-11-29）：四版块结构 —— 江南烟雨（临水 / 雨巷 / 远眺 / 夜泊）/ 雪山 / 火山 / 风暴，照片风格。页面无任何外链入口（有意为之）。

## 文件

- `index.html` —— 全部页面与逻辑：版块/场景切换、canvas 天气（雨 / 雪 / 火星 / 风暴闪电）、陀螺仪视差、自动巡游
- `p1–p7.webp` —— 当前照片版图（部署用）；`p1–p7.jpg` 为原图
- `bg1–bg7.webp` / `bg1–bg7.jpg` —— 上一版水墨图（保留，可随时切回）
- 场景顺序：1 临水 · 2 雨巷 · 3 远眺 · 4 夜泊 · 5 雪山 · 6 火山 · 7 风暴

## 部署

把 `index.html` + `p1–p7.webp` 打成 zip，在 Cloudflare 后台 Workers & Pages → rfscaus → Create deployment（Production）直传即可。
每个历史版本都保留在 Pages 的部署历史里，可随时回滚。
