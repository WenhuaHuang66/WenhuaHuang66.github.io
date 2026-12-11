---
permalink: /
title: "Home"
author_profile: true
redirect_from:
  - /about.html
---

Understand and enjoy chemistry!

---

<div class="compound-search" style="margin-top: 2em; padding: 1em; border: 1px solid #e0e0e0; border-radius: 6px; background: #fafafa;">
  <h3 style="margin-top: 0; font-size: 1.1em;">Compound Structure Search</h3>
  <p style="font-size: 0.9em; color: #666; margin-bottom: 0.8em;">Search any compound by Chinese or English name &mdash; get the structure and its CAS Registry Number, copy a clean structure image, build reaction equations, and play a structure jigsaw.</p>
  <div style="display: flex; gap: 0.5em; margin-bottom: 0.6em;">
    <input type="text" id="app-launch-input" placeholder="e.g. coumarin or benzene" style="flex: 1; padding: 0.5em; border: 1px solid #ccc; border-radius: 4px; font-size: 0.9em;" onkeydown="if(event.key==='Enter')launchApp()"/>
    <button onclick="launchApp()" style="padding: 0.5em 1.2em; background: #0066cc; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 0.9em;">Try it</button>
  </div>
  <p style="margin: 0; font-size: 0.85em; color: #888;">Opens the full app &mdash; reactions, structure jigsaw, CAS numbers. Add it to your home screen to use it like an app.</p>
</div>

<script>
function launchApp() {
  var v = (document.getElementById('app-launch-input').value || '').trim();
  window.location.href = '/app/' + (v ? '?q=' + encodeURIComponent(v) : '');
}
</script>
