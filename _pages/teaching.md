---
layout: page
permalink: /teaching/
title: Coursework
description: Course materials, schedules, and resources for classes I've completed so far.
nav: true
nav_order: 2
calendar: false
---

**Most Relevant Coursework:** Mechanical Design, Manufacturing, Mechanics of Materials, Programming with Python, Thermodynamics I & II, and Dynamics.

{% comment %}
{% include calendar.liquid calendar_id='test@gmail.com' timezone='Asia/Shanghai' %}
{% endcomment %}

{% for year in site.data.coursework %}
<div class="courses">
    <h2 class="year">{{ year.year }}</h2>
    <div class="course-list" style="grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));">
        {% for course in year.courses %}
            <div class="course-item">
                <h3 class="course-title" style="color: var(--global-theme-color);">{{ course.title | escape }}</h3>
                <div class="course-meta">
                    <span class="course-term">{{ course.term | escape }}</span>
                </div>
                <div class="course-description">
                    {{ course.description | markdownify }}
                </div>
            </div>
        {% endfor %}
    </div>
</div>
{% endfor %}

{% comment %}
{% include courses.liquid %}
{% endcomment %}
