---
layout: default
title: "Vitrine"
description: Selected papers, talks, tutorials, and technical notes on Geant4, GEMC, CLAS12 simulations, detector work, and nucleon-structure research.
permalink: /showcase/
p_baseurl: "https://userweb.jlab.org/~ungaro/slides/"
pub_baseurl: "https://userweb.jlab.org/~ungaro/pubs/"
lang: fr
human_reviewed: false
---

<br/>

# Exposés et notes récents

Séminaires, tutoriels et notes techniques récents, ainsi que des actualités des collaborations autour de Geant4, de GEMC, de la simulation CLAS12 et des travaux sur les détecteurs.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

# Articles sélectionnés

Articles représentatifs liés à mes travaux sur la simulation, les détecteurs et l'électroproduction de mésons.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> PDF </td>
		<td> Revue </td>
	</tr>
	{% for paper in site.data.selected_papers %}
		<tr>
            <td> <a href="{{ paper.inspire }}"> {{ paper.title }}</a> </td>
            <td> <a href="{{ paper.pdf }}"> PDF </a> </td>
            <td> {{ paper.journal }} </td>
        </tr>
	{% endfor %}
</table>


Tous les articles de recherche sont répertoriés dans le [profil INSPIRE de Maurizio Ungaro](https://inspirehep.net/authors/1322331){:target="_blank"}.

<br/><br/>

# Présentations de physique

Présentations sélectionnées :

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

Toutes les présentations de physique sont répertoriées dans [Exposés et présentations de physique](/home/showcase/physics).

<br/><br/>

# Compteur Tcherenkov à bas seuil (LTCC)

Exposés sélectionnés portant sur le fonctionnement, l'étalonnage et les performances du détecteur LTCC.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

Toutes les présentations sur le LTCC sont répertoriées dans [Exposés sur le compteur Tcherenkov à bas seuil](/home/showcase/ltcc).

<br/><br/>

# Geant4

Tutoriels et présentations sélectionnés pour les utilisateurs de Geant4 au JLab et lors d'ateliers connexes.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

Toutes les présentations Geant4 sont répertoriées dans [Exposés et tutoriels Geant4](/home/showcase/geant4).

<br/><br/>

# GEMC

Exposés sélectionnés sur GEMC, les simulations CLAS12 et les flux de travail de simulation pilotés par des bases de données.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

Toutes les présentations GEMC sont répertoriées dans [Exposés et présentations GEMC](/home/showcase/gemc).

<br/><br/>

# Open Science Grid

Présentations sur les flux de travail de simulation CLAS12 et les ressources de calcul distribué.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> Format </td>
		<td> Événement </td>
		<td> Date </td>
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

Toutes les présentations OSG sont répertoriées dans [Exposés et présentations OSG](/home/showcase/osg).


<br/><br/>

# Notes techniques CLAS/CLAS12 sélectionnées

Notes techniques sélectionnées pour les travaux sur les détecteurs et la simulation de CLAS et de CLAS12.

<table class="alternate">
	<tr>
		<td> Titre </td>
		<td> PDF </td>
		<td> Date </td>
	</tr>	

	{% for note in site.data.selected_notes %}
        <tr>
            <td> {{ note.title }} </td>

            {% if note.source == "soon" %}
                <td> Bientôt disponible </td>
            {% else %}
                <td> <a href="{{ note.pdf }}"  target="_blank"> PDF </a> </td>
			{% endif %}

            <td> {{ note.year }} </td>


        </tr>
	{% endfor %}
</table>


Toutes les notes techniques CLAS et CLAS12 sont répertoriées dans [Notes techniques CLAS et CLAS12](/home/showcase/clas_notes).
