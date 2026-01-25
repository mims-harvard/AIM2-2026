---
layout: page
title: Home
nav_order: 1
description: Artificial Intelligence in Medicine II

---

# Artificial Intelligence in Medicine II 

{: .mb-2 }
Harvard - [BMIF 203](https://dbmi.hms.harvard.edu/education/courses/bmif-203)
and [BMI 702](https://dbmi.hms.harvard.edu/education/courses/bmi-702), Spring 2026
{: .mb-0 .fs-6 .text-grey-dk-000 }

<div>
Advances in AI are reshaping science and medicine, creating new ways to study biology, generate hypotheses, and support clinical decision-making. This course focuses on multimodal, generative, and agentic AI methods, including biomedical foundation models, and what it takes to use them well in medicine. 
</div>
<div>
We will look at the models and architectures behind these systems and how training choices shape their performance. Students will work with real medical and biological data, including clinical language, medical images, longitudinal measurements, and molecular readouts, and will learn how to leverage multimodal datasets. 
</div>
<div>
A core part of the course is evaluation, including how to benchmark models and develop human-AI evaluation loops. We also discuss responsible implementation and what it takes to deploy or use these systems safely in research and clinical settings.
</div>

#### Faculty Instructor

{% assign instructors = site.staffers | where: 'role', 'Faculty Instructor' %}
<div class="role">
  {% for staffer in instructors %}
  {{ staffer }}
  {% endfor %}
</div>

#### Curriculum Fellow

{% assign instructors = site.staffers | where: 'role', 'Curriculum Fellow' %}
<div class="role">
  {% for staffer in instructors %}
  {{ staffer }}
  {% endfor %}
</div>

<br>

{% for module in site.modules %}
{{ module }}
{% endfor %}