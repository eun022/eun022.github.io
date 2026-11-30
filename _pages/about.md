---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<span id="about" class="home-anchor"></span>

Hi, I'm **Eunchae Kim**, a Ph.D. student in the Department of Applied Artificial Intelligence at **Hanyang University**, advised by Prof. **Yongjae Yoo** at the Multimodal Intelligence and Interaction Laboratory (MILab).

My research sits between AI and human–computer interaction. I build systems that turn information into touch, sound and speech, so people can perceive and learn things they otherwise couldn't. Recent work includes making charts and graphics accessible to blind users with multimodal LLMs and refreshable tactile pin arrays, and using amplified force-feedback to teach dexterous skills in virtual environments.

**Research interests:** Human-centered AI, Multimodal interaction

## Publications {#publications}

{% assign pub_groups = "International|conferences:Conferences,intl_demos:Demonstrations" | split: ";" %}
{% for group in pub_groups %}
{% assign group_name = group | split: "|" | first %}
{% assign group_cats = group | split: "|" | last | split: "," %}
<div class="pub-group">
<h3 class="pub-group__title">{{ group_name }}</h3>
{% for gc in group_cats %}
{% assign cat_key = gc | split: ":" | first %}
{% assign cat_label = gc | split: ":" | last %}
{% assign pubs = site.publications | where: "category", cat_key | sort: "date" | reverse %}
{% if pubs.size > 0 %}
<h4 class="pub-category">{{ cat_label }}</h4>
<ul class="home-pubs">
{% for post in pubs %}{% include home-publication.html %}{% endfor %}
</ul>
{% endif %}
{% endfor %}
</div>
{% endfor %}

<div class="pub-group">
<h3 class="pub-group__title">Domestic Publications</h3>
<ul class="domestic-pubs">
  <li><b>HCI Korea 2026</b>: AI-Based Real-Time Audio–Tactile Chart Accessibility System for The Visually Impaired<br><span class="domestic-pubs__authors"><b>Eunchae Kim</b>, Jiyoung Park, Seung-gyeom Kim, Seoyong Nam, Yongjae Yoo</span></li>
  <li><b>KCC 2024</b>: Needle Felting Education System Provides Force-feedback Haptic Guidance<br><span class="domestic-pubs__authors"><b>Eunchae Kim</b>, Yongjae Yoo</span></li>
</ul>
</div>

## Projects {#projects}

<ul class="home-projects">
{% for post in site.portfolio %}
<li>
  <span class="home-pub__title">{{ post.title }}</span> <span class="home-pub__venue">— {{ post.excerpt | strip_html }}</span><br>
  {{ post.content | strip_html | strip }}
</li>
{% endfor %}
</ul>

## Awards & Honors {#honors}

<div class="home-awards" markdown="1">

**2026**
* **Excellence Award**, 1st Hanyang AI-dea Challenge, Hanyang University AI Committee & Startup Support Foundation (Mar. 2026)

**2025**
* **Encouragement Award**, 2025 Kakao × KIISE AI Agent Competition, Kakao & Korean Institute of Information Scientists and Engineers (Dec. 2025)
* **KCCI Chairman’s Award**, 2024 WE-MEET Project, Ministry of Education & Korea Chamber of Commerce and Industry (Jan. 2025)

**2024**
* **Top Excellence Award**, Intelligent Robotics WE-MEET Project Competition, Ministry of Education, KCCI & Intelligent Robotics COSS Program (Dec. 2024)
* **Best Paper Honorable Mention Award**, ACM Symposium on Spatial User Interaction (SUI 2024) (Oct. 2024)
* **Encouragement Award**, 2024 Capstone Design Fair, College of Computing, Hanyang University ERICA (Jun. 2024)

**2023**
* **Encouragement Award**, LG Electronics-sponsored Future Home Appliances Track, 1st Korean Haptics Conference Student Idea Competition, Korean Haptics Society (Nov. 2023)
* **Encouragement Award**, 11th ERICA Software-Up! SW Startup Ideathon, SW-Centered University Program, Hanyang University ERICA (Apr. 2023)
* **Grand Prize**, 4th Five-University Joint Startup RPG Camp, Entrepreneurship Education Center, Hanyang University ERICA (Jan. 2023)

**2022**
* **Encouragement Award**, 4th ERICA Software-Up! SW Startup Makerthon, SW-Centered University Program, Hanyang University ERICA (Oct. 2022)

**2021**
* **Top Excellence Award**, 7th ERICA Software-Up! SW Startup Ideathon, SW-Centered University Program, Hanyang University ERICA (Jun. 2021)

</div>

## Teaching {#teaching}

{% if site.teaching.size > 0 %}
<ul>
{% assign teach = site.teaching | sort: "date" | reverse %}
{% for post in teach %}
<li><b>{{ post.title }}</b>, <i>{{ post.venue }}</i> ({{ post.date | date: "%Y" }})</li>
{% endfor %}
</ul>
{% else %}
Teaching experience will be added soon.
{% endif %}

<script>
  // Highlight the menu item for the section currently in view.
  (function () {
    var links = Array.prototype.slice.call(document.querySelectorAll('.masthead__menu-item a[href*="#"]'));
    var ids = links.map(function (a) { return a.getAttribute('href').split('#')[1]; });
    var targets = ids.map(function (id) { return document.getElementById(id); });
    function update() {
      var current = ids[0];
      var offset = window.innerHeight * 0.3;
      targets.forEach(function (el, i) {
        if (el && el.getBoundingClientRect().top - offset <= 0) current = ids[i];
      });
      if (window.innerHeight + window.scrollY >= document.body.scrollHeight - 2) current = ids[ids.length - 1];
      links.forEach(function (a, i) {
        a.parentNode.classList.toggle('selected', ids[i] === current);
      });
    }
    window.addEventListener('scroll', update, { passive: true });
    window.addEventListener('load', update);
    update();
  })();
</script>
