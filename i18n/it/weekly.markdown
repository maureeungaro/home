---
layout: default
title: "Diario di bordo"
description: Weekly summaries of my work on Geant4/GEMC simulations, CLAS12 software, and Open Science Grid
  production workflows, compiled every Friday.
permalink: /weekly/
lang: it
human_reviewed: false
---

Brevi riepiloghi ad alto livello di ciò su cui ho lavorato ogni settimana — riassunti da CLAUDE a partire dalle mie
note giornaliere e dai log dei commit del repository.

<br/>

{% assign weeks = site.weekly | sort: "date" | reverse %}
{% assign months = weeks | group_by: "month" %}

<div class="directory-page directory-container">
	{% for group in months %}
		<div class="directory-section" {% unless forloop.last %}style="margin-bottom: 2em;"{% endunless %}>
			<div class="section-title">{{ group.name | escape }}</div>
			<div class="directory-links directory-links--2" style="--directory-columns: 2;">
				{% for week in group.items %}
					<div class="directory-entry">
						<a href="{{ week.url | relative_url }}">[&nbsp;{{ week.title | escape }}&nbsp;]</a>
					</div>
				{% endfor %}
			</div>
		</div>
	{% endfor %}
</div>
