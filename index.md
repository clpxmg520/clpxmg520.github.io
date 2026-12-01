---
layout: null
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color: #faf6f0;
  background-image: <a href="https://ibb.co/1JhqYtm7"><img src="https://i.ibb.co/5xt8XgRG/unnamed-4.jpg" alt="unnamed-4" border="0"></a>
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

<!-- ✅ 图片放到div里面，在白框内 -->
<a href="https://ibb.co/HTQxwX37"><img src="https://i.ibb.co/s9r6xtzj/unnamed.jpg" alt="unnamed" border="0"></a>

---

## 文章列表
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) {{ post.date | date:"%Y-%m-%d" }}
{% else %}
暂无文章
{% endfor %}
</div>
