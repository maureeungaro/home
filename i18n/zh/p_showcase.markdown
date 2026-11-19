---
layout: default
title: "展示"
description: Selected papers, talks, tutorials, and technical notes on Geant4, GEMC, CLAS12 simulations, detector work, and nucleon-structure research.
permalink: /showcase/
p_baseurl: "https://userweb.jlab.org/~ungaro/slides/"
pub_baseurl: "https://userweb.jlab.org/~ungaro/pubs/"
lang: zh
human_reviewed: false
---

<br/>

# 近期报告与笔记

涵盖 Geant4、GEMC、CLAS12 模拟以及探测器工作的近期研讨会、教程、技术笔记和合作进展。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>

	{% for presentation in site.data.recent_and_upcoming_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
                     <td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>
<br/><br/>

# 精选论文

与我的模拟、探测器以及介子电产生工作相关的代表性论文。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> PDF </td>
		<td> 期刊 </td>
	</tr>
	{% for paper in site.data.selected_papers %}
		<tr>
            <td> <a href="{{ paper.inspire }}"> {{ paper.title }}</a> </td>
            <td> <a href="{{ paper.pdf }}"> PDF </a> </td>
            <td> {{ paper.journal }} </td>
        </tr>
	{% endfor %}
</table>


所有研究论文均列于 [Maurizio Ungaro 的 INSPIRE 主页](https://inspirehep.net/authors/1322331){:target="_blank"}。

<br/><br/>

# 物理学报告

精选报告：

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>
	{% for presentation in site.data.physics_selected_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
                     <td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>

所有物理学报告均列于 [物理学演讲与报告](/home/showcase/physics)。

<br/><br/>

# 低阈值切伦科夫计数器 (LTCC)

关于 LTCC 运行、标定及探测器性能的精选报告。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>	
	{% for presentation in site.data.ltcc_selected_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
                     <td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>

所有 LTCC 报告均列于 [低阈值切伦科夫计数器报告](/home/showcase/ltcc)。

<br/><br/>

# Geant4

面向 JLab 及相关研讨会 Geant4 用户的精选教程与报告。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>	
	{% for presentation in site.data.geant4_selected_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
                     <td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>

所有 Geant4 报告均列于 [Geant4 演讲与教程](/home/showcase/geant4)。

<br/><br/>

# GEMC

关于 GEMC、CLAS12 模拟以及数据库驱动的模拟工作流的精选报告。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>	
	{% for presentation in site.data.gemc_selected_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
                     <td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>

所有 GEMC 报告均列于 [GEMC 演讲与报告](/home/showcase/gemc)。

<br/><br/>

# 开放科学网格 (Open Science Grid)

关于 CLAS12 模拟工作流及分布式计算资源的报告。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> 形式 </td>
		<td> 场合 </td>
		<td> 日期 </td>
	</tr>	
	{% for presentation in site.data.osg_selected_presentations %}
		<tr>
            <td> {{ presentation.title }} </td>
            <td>{% include presentation-formats.html presentation=presentation %}</td>
                {% if presentation.occasion_url == "NA" %}
                    <td>{{presentation.occasion}} </td>
                {% else %}
 					<td> <a href="{{ presentation.occasion_url }}"  target="_blank"> {{presentation.occasion}} </a> </td>
                {% endif %}

            <td> {{presentation.date}} </td>

        </tr>
	{% endfor %}

</table>

所有 OSG 报告均列于 [OSG 演讲与报告](/home/showcase/osg)。


<br/><br/>

# 精选 CLAS/CLAS12 技术笔记

关于 CLAS 和 CLAS12 探测器及模拟工作的精选技术笔记。

<table class="alternate">
	<tr>
		<td> 标题 </td>
		<td> PDF </td>
		<td> 日期 </td>
	</tr>	

	{% for note in site.data.selected_notes %}
        <tr>
            <td> {{ note.title }} </td>

            {% if note.source == "soon" %}
                <td> 即将推出 </td>
            {% else %}
                <td> <a href="{{ note.pdf }}"  target="_blank"> PDF </a> </td>
			{% endif %}

            <td> {{ note.year }} </td>


        </tr>
	{% endfor %}
</table>


所有 CLAS 和 CLAS12 技术笔记均列于 [CLAS 与 CLAS12 技术笔记](/home/showcase/clas_notes)。
