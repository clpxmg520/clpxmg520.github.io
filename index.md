---
layout: null
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color: #faf6f0;
  background-image: <a href="https://ibb.co/Fk6dpnhC"><img src="https://i.ibb.co/MynJd9gQ/48d3c832b8566416249b4d1153fd3751.jpg" alt="48d3c832b8566416249b4d1153fd3751" border="0"></a>
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  color:#333;
  line-height:1.7;
}
/* 隐藏 default 布局自带的顶部标题栏 */
header{
  display: none !important;
}
.container{
  max-width:720px;
  margin:60px auto;
  padding:0 20px;
}
.header{
  text-align:center;
  margin-bottom:40px;
  padding-bottom:24px;
  border-bottom:1px solid #e5e7eb;
}
.header h1{
  font-size:32px;
  color:#111;
  margin-bottom:12px;
}
.desc{
  color:#6b7280;
  font-size:17px;
}
h3{
  font-size:20px;
  color:#222;
  margin-bottom:20px;
}
.post-list{
  list-style:none;
}
.post-item{
  background:#ffffff;
  padding:20px 24px;
  border-radius:14px;
  margin-bottom:18px;
  box-shadow:0 2px 10px rgba(0,0,0,0.05);
  transition: all 0.25s ease;
}
.post-item:hover{
  transform: translateY(-3px);
  box-shadow:0 6px 16px rgba(0,0,0,0.08);
}
.post-date{
  font-size:14px;
  color:#9ca3af;
  margin-bottom:8px;
}
.post-item a{
  font-size:19px;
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

  <h3>文章列表</h3>
  <ul class="post-list">
    {% for post in site.posts %}
    <li class="post-item">
      <div class="post-date">{{ post.date | date: "%Y-%m-%d" }}</div>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
    {% if site.posts.size == 0 %}
    <li style="text-align:center;color:#888;padding:20px;">暂无文章</li>
    {% endif %}
  </ul>
</div>
