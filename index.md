---
layout: null
title: 陈丽萍的博客
---

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
  font-family:"PingFang SC","Microsoft YaHei",sans-serif;
  background-color: #faf6f0;
  /* 背景图，后面你上传 bg.jpg 到images文件夹就生效 */
  background-image: url("{{ "images/bg.jpg" | relative_url }}");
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
  margin:15px 0;
}
</style>

<div class="container">
# 陈丽萍的博客
欢迎来到我的博客✨ 这里用来记录日常学习笔记

<!-- 白框内图片，上传 home.jpg 到images文件夹 -->
<img src="{{ "images/home.jpg" | relative_url }}" width="400">

---

## 文章列表
{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) {{ post.date | date:"%Y-%m-%d" }}
{% else %}
暂无文章
{% endfor %}
</div>
