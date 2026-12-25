---
layout: page
title: 搜索
---

<input id="search-input" class="search-input" type="search" placeholder="输入关键词，搜标题和正文" autocomplete="off">

<p id="search-status"></p>

<div id="search-results"></div>

<script>
(function () {
  var input = document.getElementById('search-input');
  var status = document.getElementById('search-status');
  var box = document.getElementById('search-results');
  var posts = null;

  function snippet(post, terms) {
    var text = post.content || '';
    var lower = text.toLowerCase();
    var idx = -1;
    for (var i = 0; i < terms.length; i++) {
      idx = lower.indexOf(terms[i]);
      if (idx >= 0) break;
    }
    if (idx < 0) return text.slice(0, 160);
    var start = Math.max(0, idx - 40);
    return (start > 0 ? '…' : '') + text.slice(start, idx + 140) + '…';
  }

  function render() {
    var q = input.value.trim().toLowerCase();
    box.innerHTML = '';
    if (!posts) { status.textContent = '正在加载…'; return; }
    if (!q) { status.textContent = '共 ' + posts.length + ' 篇'; return; }
    var terms = q.split(/\s+/);
    var hits = posts.filter(function (p) {
      var hay = (p.title + ' ' + p.content).toLowerCase();
      return terms.every(function (t) { return hay.indexOf(t) >= 0; });
    });
    status.textContent = hits.length + ' 篇';
    hits.forEach(function (p) {
      var article = document.createElement('article');
      article.className = 'home-post';
      var date = document.createElement('p');
      date.className = 'home-post-date';
      date.textContent = p.date;
      var h2 = document.createElement('h2');
      var a = document.createElement('a');
      a.href = p.url;
      a.textContent = p.title;
      h2.appendChild(a);
      var ex = document.createElement('p');
      ex.textContent = snippet(p, terms);
      article.appendChild(date);
      article.appendChild(h2);
      article.appendChild(ex);
      box.appendChild(article);
    });
  }

  var timer = null;
  input.addEventListener('input', function () {
    clearTimeout(timer);
    timer = setTimeout(render, 120);
  });

  var q = new URLSearchParams(location.search).get('q');
  if (q) input.value = q;
  render();
  fetch('{{ "/search.json" | relative_url }}')
    .then(function (r) { return r.json(); })
    .then(function (data) { posts = data; render(); })
    .catch(function () { status.textContent = '搜索数据加载失败'; });
  input.focus();
})();
</script>
