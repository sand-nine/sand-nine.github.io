---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

你可以 [下载完整 CV (PDF)](/files/cv.pdf)。

教育背景
======
* 博士，计算机科学与技术，清华大学，2015–2020
  * 导师：李华教授
  * 研究方向：知识图谱与自然语言处理
* 学士，计算机科学与技术，北京大学，2011–2015
  * GPA: 3.9/4.0，专业排名前 5%

工作经历
======
* 2020 至今：助理教授
  * 北京大学 计算机科学与技术学院
  * 研究方向：机器学习、自然语言处理、知识图谱

* 2019.06–2019.12：研究实习生
  * Microsoft Research Asia
  * 研究课题：知识增强的预训练语言模型
  * 指导人：Dr. Wei Zhang

科研项目
======
* 国家自然科学基金青年项目："面向大语言模型的可靠知识编辑方法研究"，2024–2027，主持
* 北京大学新教师启动基金，2020–2023，主持

技能
======
* 编程语言：Python, C/C++, Java
* 深度学习框架：PyTorch, JAX, TensorFlow
* 工具与平台：Linux, Git, LaTeX, Docker, HuggingFace

获奖情况
======
* 2024 北京大学优秀青年教师奖
* 2020 清华大学优秀博士学位论文
* 2019 国家奖学金（博士生）
* 2015 北京大学优秀毕业生

论文列表
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

学术报告
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

教学经历
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

学术服务
======
* 审稿人：ACL, EMNLP, NeurIPS, ICML, ICLR, AAAI
* 程序委员会成员：ACL 2024, EMNLP 2024
* 期刊审稿人：IEEE TKDE, ACM TOIS
