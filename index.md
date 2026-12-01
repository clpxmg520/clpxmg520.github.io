---
layout: null
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color: #faf6f0;
  /* 背景图只写url()包裹图片链接 */
  background-image: url("https://i.ibb.co/5xT8XgRG/unnamed-4.jpg");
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
</style>

<div class="container">
# 陈丽萍的博客
欢迎来到我的博客✨ 这里用来记录日常学习笔记

<!-- 白框内图片，点击打开原图 -->
<a href="https://ibb.co/HTQoxX37">
  <img src="https://i.ibb.co/s9R6xtzj/unnamed.jpg" alt="unnamed" width="400" border="0">
</a>

---

## 文章列表
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) {{ post.date | date:"%Y-%m-%d" }}
{% else %}
暂无文章
{% endfor %}
</div>
