ClearChain 多页面网站部署包

网站页面：
- index.html：首页
- learning-guides.html：学习指南
- case-studies.html：真实案件研究
- wallet-safety.html：钱包安全
- resources.html：资源中心
- glossary.html：加密货币词汇表
- knowledge-check.html：知识测试与常见问题
- about.html：关于 ClearChain

本地预览：
1. 解压整个 ZIP 文件夹。
2. 双击 index.html 打开首页。
3. 使用顶部导航进入其他独立页面。请不要只单独发送某一个 HTML 文件；页面之间需要保留在同一文件夹。

部署到 Netlify：
1. 登录 Netlify。
2. 打开 https://app.netlify.com/drop
3. 将整个解压后的 ClearChain_MultiPage_Site 文件夹拖入页面。
4. 部署后复制 Netlify 生成的网址。
5. 如需访客免登录访问，还要确认 Netlify 的站点访问权限为 Public。

说明：
- 每个栏目都有独立 HTML 页面和独立网址路径。
- 页面共享同一套样式、导航和语言切换脚本。
- 站内搜索、测验、案件详情等交互由原网站脚本提供。
- 邮件订阅为前端演示表单，不会自动建立邮件发送服务。
- 本网站仅作教育用途，不连接钱包，也不处理资产或交易。
