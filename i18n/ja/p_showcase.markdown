---
layout: default
title: "ショーケース"
description: Selected papers, talks, tutorials, and technical notes on Geant4, GEMC, CLAS12 simulations, detector work, and nucleon-structure research.
permalink: /showcase/
p_baseurl: "https://userweb.jlab.org/~ungaro/slides/"
pub_baseurl: "https://userweb.jlab.org/~ungaro/pubs/"
lang: ja
human_reviewed: false
---

<br/>

# 最近の講演とノート

Geant4、GEMC、CLAS12シミュレーション、検出器研究に関する最近のセミナー、チュートリアル、技術ノート、共同研究の最新情報。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

# 主要論文

シミュレーション、検出器、電子散乱による中間子生成に関する私の研究に関連する代表的な論文。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> PDF </td>
		<td> 掲載誌 </td>
	</tr>
	{% for paper in site.data.selected_papers %}
		<tr>
            <td> <a href="{{ paper.inspire }}"> {{ paper.title }}</a> </td>
            <td> <a href="{{ paper.pdf }}"> PDF </a> </td>
            <td> {{ paper.journal }} </td>
        </tr>
	{% endfor %}
</table>


すべての研究論文は [Maurizio UngaroのINSPIREプロフィール](https://inspirehep.net/authors/1322331){:target="_blank"} に掲載されています。

<br/><br/>

# 物理学の発表

主な発表：

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

すべての物理学の発表は [物理学の講演とプレゼンテーション](/home/showcase/physics) に掲載されています。

<br/><br/>

# 低閾値チェレンコフカウンター（LTCC）

LTCCの運用、較正、検出器性能に関する主な講演。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

すべてのLTCCの発表は [低閾値チェレンコフカウンターの講演](/home/showcase/ltcc) に掲載されています。

<br/><br/>

# Geant4

JLabおよび関連ワークショップでのGeant4ユーザー向けの主なチュートリアルと発表。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

すべてのGeant4の発表は [Geant4の講演とチュートリアル](/home/showcase/geant4) に掲載されています。

<br/><br/>

# GEMC

GEMC、CLAS12シミュレーション、データベース駆動型のシミュレーションワークフローに関する主な講演。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

すべてのGEMCの発表は [GEMCの講演とプレゼンテーション](/home/showcase/gemc) に掲載されています。

<br/><br/>

# Open Science Grid

CLAS12シミュレーションワークフローと分散コンピューティングリソースに関する発表。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> 形式 </td>
		<td> 発表の場 </td>
		<td> 日付 </td>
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

すべてのOSGの発表は [OSGの講演とプレゼンテーション](/home/showcase/osg) に掲載されています。


<br/><br/>

# 主なCLAS/CLAS12技術ノート

CLASおよびCLAS12の検出器とシミュレーションに関する主な技術ノート。

<table class="alternate">
	<tr>
		<td> タイトル </td>
		<td> PDF </td>
		<td> 日付 </td>
	</tr>	

	{% for note in site.data.selected_notes %}
        <tr>
            <td> {{ note.title }} </td>

            {% if note.source == "soon" %}
                <td> 近日公開 </td>
            {% else %}
                <td> <a href="{{ note.pdf }}"  target="_blank"> PDF </a> </td>
			{% endif %}

            <td> {{ note.year }} </td>


        </tr>
	{% endfor %}
</table>


すべてのCLASおよびCLAS12技術ノートは [CLASおよびCLAS12技術ノート](/home/showcase/clas_notes) に掲載されています。
