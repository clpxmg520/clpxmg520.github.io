---
layout: null
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color: #faf6f0;
  background-image: url("https://i.ibb.co/MynJd9gQ/48d3c832b8566416249b4d1153fd3751.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  color:#333;
  line-height:1.7;

  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
.container{
  max-width:720px;
  padding:30px;
  background: rgba(255,255,255,0.82);
  border-radius:16px;
  text-align: center;
}
.container img{
  border-radius:12px;
  margin:16px 0;
}
</style>

<div class="container">
# 陈丽萍的博客
欢迎来到我的博客✨ 这里用来记录日常学习笔记

<!-- 第1张图 -->
<img src="https://i.ibb.co/7d4rBkjP/38b5688bc7aee3577453bdbdd6e9c059.jpg" width="400">

<!-- 第2张图，点击查看原图 -->
<a href="https://ibb.co/Z66TRkZ4">
  <img src="https://i.ibb.co/jvv491p0/19128ec873c29eb3968746fe9dc58f98.jpg" alt="图片" width="400">
</a>

<!-- 第3张图，点击查看原图 -->
<a href="https://ibb.co/Fk6dpnhC">
  <img src="https://i.ibb.co/MynJd9gQ/48d3c832b8566416249b4d1153fd3751.jpg" alt="图片" width="400">
</a>
<a href="https://ibb.co/qLTt83tj"><img src="https://i.ibb.co/KcTMgpMh/unnamed-9.jpg" alt="unnamed-9" border="0"></a>


## 文章列表
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) {{ post.date | date:"%Y-%m-%d" }}
{% else %}
暂无文章
{% endfor %}
</div>
