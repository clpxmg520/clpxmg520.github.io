---
layout: home
---

欢迎来到我的博客✨ 这里用来记录日常学习笔记

## 文章列表
- [我的第一篇文章](2026/12/02/我的第一篇文章.html)
---
layout: default
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color:#f8f9fa;
  color:#333;
  line-height:1.7;
}
.container{
  max-width:720px;
  margin:40px auto;
  padding:0 20px;
}
.header{
  text-align:center;
  margin-bottom:40px;
  padding-bottom:20px;
  border-bottom:1px solid #eee;
}
.header h1{
  font-size:28px;
  color:#222;
  margin-bottom:10px;
}
.desc{
  color:#666;
  font-size:16px;
}
.post-list{
  list-style:none;
}
.post-item{
  background:#fff;
  padding:18px 22px;
  border-radius:12px;
  margin-bottom:16px;
  box-shadow:0 2px 8px rgba(0,0,0,0.06);
  transition:0.2s;
}
.post-item:hover{
  transform:translateY(-2px);
  box-shadow:0 4px 12px rgba(0,0,0,0.08);
}
.post-date{
  font-size:13px;
  color:#999;
  margin-bottom:6px;
}
.post-item a{
  font-size:18px;
  color:#2563eb;
  text-decoration:none;
}
.post-item a:hover{
  text-decoration:underline;
}
</style>

<div class="container">
  <div class="header">
    <h1>陈丽萍的博客</h1>
    <div class="desc">欢迎来到我的博客✨ 这里用来记录日常学习笔记</div>
  </div>

  <h3 style="margin-bottom:18px;">文章列表</h3>
  <ul class="post-list">
    {% for post in site.posts %}
    <li class="post-item">
      <div class="post-date">{{ post.date | date: "%Y-%m-%d" }}</div>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
  </ul>
</div>
