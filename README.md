# 跨年夜怎么安排？

可爱的好友跨年投票页。页面由 GitHub Pages 托管，支持手机访问、单选、改票及投票后查看比例。

## 结构

- `index.html`、`style.css`：页面与样式。
- `app.js`：投票、刷新和分享交互。
- `.nojekyll`：直接发布静态文件。

投票接口使用现有 Sites + Cloudflare D1 共享数据库：
`https://newyear-friends-vote-1202.sharp-bat-4825.chatgpt.site/api/vote`

GitHub Pages 只托管页面；共享票数依赖上述在线接口。两种入口使用同一份投票统计。同一浏览器保存一个投票标识，更换浏览器或清除网站数据会被视为新的投票者；不同域名各自保存标识。未采用实名或账号级防重复。

页面每 15 秒刷新结果。任何拿到链接的人均可投票。
