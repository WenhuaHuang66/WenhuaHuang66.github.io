---
permalink: /zh/
title: "黄文华博士 — 化学科普与结构式搜索工具"
excerpt: "天津大学化学系副教授黄文华的个人网站。原创化学科普文章、化学工具推荐、化合物结构式搜索 PWA。"
description: "黄文华博士，天津大学化学系副教授。个人网站包含化学科普文章、化学工具、化合物结构搜索工具（支持中英文查询）。"
keywords: "黄文华, 天津大学化学, 化学科普, 化学工具, 化合物结构搜索, 化学结构式, PubChem, 化学教育"
author_profile: true
locale: zh-CN
---

感悟并欣赏化学！

---

<div class="compound-search" style="margin-top: 2em; padding: 1em; border: 1px solid #e0e0e0; border-radius: 6px; background: #fafafa;">
  <h3 style="margin-top: 0; font-size: 1.1em;">化合物结构搜索</h3>
  <p style="font-size: 0.9em; color: #666; margin-bottom: 0.8em;">输入中文名或英文名即可查询结构式，并显示 CAS 号；可一键复制结构图、生成反应式，还能玩结构拼图。</p>
  <div style="display: flex; gap: 0.5em; margin-bottom: 0.6em;">
    <input type="text" id="app-launch-input" placeholder="例如：香豆素 或 coumarin" style="flex: 1; padding: 0.5em; border: 1px solid #ccc; border-radius: 4px; font-size: 0.9em;" onkeydown="if(event.key==='Enter')launchApp()"/>
    <button onclick="launchApp()" style="padding: 0.5em 1.2em; background: #0066cc; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 0.9em;">免费试用</button>
  </div>
  <p style="margin: 0; font-size: 0.85em; color: #888;">进入完整版应用，支持反应式与结构拼图；可在手机浏览器中“添加到主屏幕”当 App 使用。</p>
</div>

<script>
function launchApp() {
  var v = (document.getElementById('app-launch-input').value || '').trim();
  window.location.href = '/app/' + (v ? '?q=' + encodeURIComponent(v) : '');
}
</script>
