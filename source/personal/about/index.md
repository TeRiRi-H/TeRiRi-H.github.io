---
title: 关于
date: 2026-12-18 15:40:00
---

<div class="ab2">
  <div class="ab2-hero">
    <p class="ab2-kicker">About · 关于本站</p>
    <p class="ab2-hero-title">探索智能体工程 · <em>记录每一步实践</em></p>
    <p class="ab2-hero-sub">你好，这里是 <b>TeRiRi-H</b> 的个人技术博客，聚焦 <b>AI Agents</b>、<b>Text2SQL</b> 与 <b>RAG</b> 方向的工程实践、架构思考与踩坑复盘。本站基于 Hexo + Fomalhaut v1.1.0 搭建，通过 GitHub Actions 自动构建并发布至 GitHub Pages。</p>
    <ul class="ab2-hero-stats">
      <li><b>AI Agents</b><span>核心方向</span></li>
      <li><b>Text2SQL</b><span>数据智能</span></li>
      <li><b>RAG</b><span>检索增强</span></li>
      <li><b>GitHub Pages</b><span>全站 HTTPS</span></li>
    </ul>
  </div>
</div>

## 1. 关于博主 🧑‍💻

<div class="ab2">
  <div class="ab2-profile">
    <div class="ab2-avatar">T</div>
    <div style="min-width:0">
      <div class="ab2-profile-name">TeRiRi-H</div>
      <div class="ab2-profile-role">AI Agents · Text2SQL · RAG</div>
      <ul class="ab2-tags">
        <li>AI Agents</li>
        <li>Text2SQL</li>
        <li>RAG</li>
        <li>LLM Engineering</li>
      </ul>
    </div>
  </div>
  <div class="ab2-kv">
    <div class="ab2-kv-row"><span class="ab2-kv-k">站点名称</span><span class="ab2-kv-v">TeRiRi's Blog</span></div>
    <div class="ab2-kv-row"><span class="ab2-kv-k">站点地址</span><span class="ab2-kv-v"><a href="https://teriri-h.github.io/" target="_blank" rel="noopener">https://teriri-h.github.io/</a></span></div>
    <div class="ab2-kv-row"><span class="ab2-kv-k">GitHub</span><span class="ab2-kv-v"><a href="https://github.com/TeRiRi-H" target="_blank" rel="noopener">github.com/TeRiRi-H</a></span></div>
    <div class="ab2-kv-row"><span class="ab2-kv-k">源码仓库</span><span class="ab2-kv-v"><a href="https://github.com/TeRiRi-H/TeRiRi-H.github.io" target="_blank" rel="noopener">github.com/TeRiRi-H/TeRiRi-H.github.io</a></span></div>
    <div class="ab2-kv-row"><span class="ab2-kv-k">关注方向</span><span class="ab2-kv-v"><span class="ab2-chips"><i>AI Agents</i><i>Text2SQL</i><i>RAG</i><i>Prompt / Eval</i><i>Python</i><i>TypeScript</i></span></span></div>
  </div>
</div>
<br>

## 2. 站点信息 & 线路 🚀

<div class="ab2">
  <p class="ab2-lead">本站采用单仓源码 + GitHub Actions 自动构建模式，推送至 <code>master</code> 分支后自动完成 Hexo 渲染与资源压缩并部署到 GitHub Pages。</p>
  <div class="ab2-grid">
    <a class="ab2-line is-primary" href="https://teriri-h.github.io/" target="_blank" rel="noopener" data-route-url="https://teriri-h.github.io/">
      <div class="ab2-line-top"><span class="ab2-line-name">teriri-h.github.io</span><span class="ab2-badge">主线路</span></div>
      <div class="ab2-line-host">https://teriri-h.github.io/</div>
      <div class="ab2-line-platform"><b>GitHub Pages</b> · 托管于 GitHub 官方边缘节点（<code>pages.github.com</code>），全站自动 HTTPS，通过 GitHub Actions 工作流持续集成部署。</div>
      <div class="ab2-bar"><i style="--pct:85%"></i></div>
      <div class="ab2-line-foot"><span class="ab2-node">GitHub Actions CI/CD</span><span class="ab2-probe">实时延迟 · 待测</span></div>
    </a>
    <a class="ab2-line is-alt" href="https://github.com/TeRiRi-H/TeRiRi-H.github.io" target="_blank" rel="noopener" data-route-url="https://github.com/">
      <div class="ab2-line-top"><span class="ab2-line-name">源码仓库</span><span class="ab2-badge is-mute">GitHub</span></div>
      <div class="ab2-line-host">github.com/TeRiRi-H/TeRiRi-H.github.io</div>
      <div class="ab2-line-platform"><b>开源仓库</b> · 保存 Hexo 站点配置、Markdown 文章源文件、主题样式与自动化发布工作流配置。</div>
      <div class="ab2-bar"><i style="--pct:78%"></i></div>
      <div class="ab2-line-foot"><span class="ab2-node">master 分支</span><span class="ab2-probe">实时延迟 · 待测</span></div>
    </a>
  </div>
</div>
<br>

## 3. 博客技术栈 🧪

<div class="ab2">
  <div class="ab2-stack">
    <div class="ab2-layer">
      <div class="ab2-layer-h"><span class="ab2-layer-idx">L1</span><span class="ab2-layer-name">托管与交付</span><span class="ab2-layer-en">Hosting &amp; CI/CD</span></div>
      <ul class="ab2-layer-body">
        <li><b>站点托管</b><a href="https://pages.github.com/" target="_blank" rel="noopener">GitHub Pages</a>（HTTPS + 全球 CDN 分发）</li>
        <li><b>自动构建</b><a href="https://github.com/features/actions" target="_blank" rel="noopener">GitHub Actions</a> 监听 <code>master</code> 分支推送，自动运行 <code>hexo generate</code> 与 <code>gulp</code> 压缩</li>
      </ul>
    </div>
    <div class="ab2-layer">
      <div class="ab2-layer-h"><span class="ab2-layer-idx">L2</span><span class="ab2-layer-name">框架与主题</span><span class="ab2-layer-en">SSG &amp; Theme</span></div>
      <ul class="ab2-layer-body">
        <li><b>生成器</b><a href="https://hexo.io/zh-cn/" target="_blank" rel="noopener">Hexo 6.3.0</a> · <b>固定链接</b> <code>hexo-abbrlink</code> · <b>本地搜索</b> <code>hexo-generator-search</code></li>
        <li><b>主题</b><a href="https://github.com/fomalhaut1998/hexo-theme-fomalhaut" target="_blank" rel="noopener">Fomalhaut v1.1.0</a>（基于 <a href="https://butterfly.js.org/" target="_blank" rel="noopener">Butterfly 4.3.1</a> 深度定制，配置与主题源码解耦）</li>
        <li><b>交互体验</b>Pjax 无刷新路由 · 本地分包霞鹜文楷字体 · 日出日落自动深浅色 · 美化设置面板</li>
      </ul>
    </div>
  </div>
  <div class="ab2-sub">日常写作工作流</div>
  <ol class="ab2-origin">
    <li>新建文章：执行 <code>npx hexo new post "文章标题"</code>，在 <code>source/_posts/</code> 中编写 Markdown。</li>
    <li>本地预览：执行 <code>npx hexo server</code>，浏览器打开 <code>http://localhost:4000</code> 实时查看效果。</li>
    <li>自动发布：提交并推送到 GitHub <code>master</code> 分支，GitHub Actions 自动构建上线。</li>
  </ol>
  <div class="ab2-coda">欢迎交流 AI Agents、Text2SQL、RAG 与工程实践相关话题 🚀</div>
  <div class="ab2-coda-s">TeRiRi's Blog · Built with Hexo &amp; Fomalhaut v1.1.0</div>
</div>
