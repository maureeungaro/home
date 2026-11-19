---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults
# See https://github.com/jekyll/minima#readme

# Table: add first row (3 |) for autoformatting

layout: default
permalink: /
title: "Maurizio Ungaro"
description: >-
  Nuclear physicist and simulation software developer at Jefferson Lab working on Geant4, GEMC,
  CLAS12 detector systems, nucleon structure, and scientific computing workflows.
image: /assets/images/home/mauri.png
nav_exclude: true

interest: |
  - ▸ Quark Structure
  - ▸ Monte Carlo Simulations
  - ▸ Large Language Models
  - ▸ Data Analysis
  - ▸ Geant4
  - ▸ Cherenkov Counters
  - ▸ Software Development

education: |
  - <span class="large-emoji">🔬</span> **Staff Scientist**  
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Jefferson Laboratory](https://www.jlab.org), VA, USA, 2011-present <br/><br/>

  - <span class="large-emoji">🎓 🔬</span>  **Postdoctoral Researcher and Research Associate**<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[University of Connecticut](https://uconn.edu), USA, 2004-2011 <br/><br/>

  - <span class="large-emoji">🎓</span>  **Ph.D. in Nuclear Physics**<br/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Rensselaer Polytechnic Institute](https://www.rpi.edu), Troy, NY, USA, 2003 <br/><br/>

  - <span class="large-emoji">🎓</span>  **Laurea in Fisica**  
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    [Università degli Studi di Genova](https://unige.it/), Italy, 1999 <br/><br/>

p_baseurl: "https://userweb.jlab.org/~ungaro/slides/"

lang: ja
human_reviewed: false
---

{% assign gscholar_img = '/assets/images/home/gscholar.png' | relative_url %}
{% assign gscholar_link = 'https://scholar.google.com/citations?user=zkWYILYAAAAJ&hl=en' %}
{% assign github_img = '/assets/images/home/github.png' | relative_url %}
{% assign github_link = 'https://github.com/maureeungaro' %}
{% assign inspire_img = '/assets/images/home/inspire.png' | relative_url %}
{% assign inspire_link = 'https://inspirehep.net/authors/1322331' %}
{% assign researchgate_img = '/assets/images/home/researchgate.svg' | relative_url %}
{% assign researchgate_link = 'https://www.researchgate.net/profile/Maurizio-Ungaro' %}
{% assign scopus_img = '/assets/images/home/scopus.svg' | relative_url %}
{% assign scopus_link = 'https://www.scopus.com/authid/detail.uri?authorId=35228099400' %}
{% assign email_img = '/assets/images/home/email.png' | relative_url %}
{% assign email_link = 'mailto:ungaro@jlab.org' %}
{% assign orcid_img = '/assets/images/home/orcid.svg' | relative_url %}
{% assign orcid_link = 'https://orcid.org/0000-0001-6982-3310' %}
{% assign linkedin_img = '/assets/images/home/linkedin.svg' | relative_url %}
{% assign linkedin_link = 'https://www.linkedin.com/in/maurizio-ungaro-37992062/' %}
{% assign physics_img = '/assets/images/home/physics.png' | relative_url %}
{% assign degree_img = '/assets/images/home/degree.png' | relative_url %}

{% capture left %}

{% include figure.html
src="/assets/images/home/mauri.png"
alt="Portrait of Maurizio Ungaro"
width="170"
%}

<div style="text-align: center">
<h2>Maurizio Ungaro</h2> 
<p>原子核物理学者・シミュレーションソフトウェア開発者</p>
</div>

|                     `Staff Scientist`                      |
|:----------------------------------------------------------:|
|        [ジェファーソン研究所](https://www.jlab.org)        |
| [実験ホールB](https://www.jlab.org/physics/hall-b) |

[gscholar-img]: {{ gscholar_img }}
[gscholar-link]: {{ gscholar_link }}
[github-img]: {{ github_img }}
[github-link]: {{ github_link }}
[inspire-img]: {{ inspire_img }}
[inspire-link]: {{ inspire_link }}
[researchgate-img]: {{ researchgate_img }}
[researchgate-link]: {{ researchgate_link }}
[scopus-img]: {{ scopus_img }}
[scopus-link]: {{ scopus_link }}
[email-img]: {{ email_img }}
[email-link]: {{ email_link }}
[orcid-img]: {{ orcid_img }}
[orcid-link]: {{ orcid_link }}
[linkedin-img]: {{ linkedin_img }}
[linkedin-link]: {{ linkedin_link }}

{% endcapture %}

{% capture right %}

<br/>

## 私について

Maurizio（Mauri）Ungaroです。[Hall-B](https://www.jlab.org/physics/hall-b)に所属する
[ジェファーソン研究所](https://www.jlab.org)のスタッフ研究員です。原子核物理学、検出器システム、シミュレーションソフトウェアに取り組んでいます。

現在の業務には、GEMCを用いたGeant4ベースのシミュレーション、Open Science Grid上での
CLAS12シミュレーションの大量生成ワークフロー、CLAS12低閾値チェレンコフ検出器の運用・較正・
性能評価が含まれます。研究では、中間子電気生成を通じて核子構造を探究しています。

ここでは、共同研究者や学生の皆さんに向けて、ソフトウェア、講演、技術ノート、実践的な例をご紹介しています。

余暇にはホッケーを習っており、自分よりずっと速く滑るわが子を眺めて楽しんでいます。

<table class="zebra compact-table">
  <tr>
    <th>主なリンク</th>
    <td><a href="#biography">経歴と関連資料</a></td>
    <td><a href="https://gemc.github.io/home/">GEMC</a></td>
    <td><a href="/home/showcase/">研究と講演</a></td>
    <td><a href="/home/mynotes/">ノート</a></td>
  </tr>
</table>

共同研究や、シミュレーション・検出器関連の支援については、[メールでご連絡ください](mailto:ungaro@jlab.org)。
以下のプロフィールから私の論文やコードもご覧いただけます。
<br/>
<br/>

{% endcapture %}

{% include two_col_md.html left="30%" right="70%" left_content=left right_content=right %}

<br/>


<table class="small-icons">
  <tr>
    <td><a href="{{ gscholar_link }}"><img src="{{ gscholar_img }}" alt="Google Scholar"></a><br/><a href="{{ gscholar_link }}">Google Scholar</a></td>
    <td><a href="{{ inspire_link }}"><img src="{{ inspire_img }}" alt="INSPIRE"></a><br/><a href="{{ inspire_link }}">INSPIRE</a></td>
    <td>
      <a href="{{ scopus_link }}"><img src="{{ scopus_img }}" alt="Scopus"></a><br/>
      <a href="{{ scopus_link }}">Scopus</a>
    </td>
    <td>
      <a href="{{ researchgate_link }}"><img src="{{ researchgate_img }}" alt="ResearchGate"></a><br/>
      <a href="{{ researchgate_link }}">ResearchGate</a>
    </td>
    <td><a href="{{ github_link }}"><img src="{{ github_img }}" alt="GitHub"></a><br/><a href="{{ github_link }}">GitHub</a></td>
    <td><a href="{{ orcid_link }}"><img src="{{ orcid_img }}" alt="ORCID"></a><br/><a href="{{ orcid_link }}">ORCID</a></td>
    <td><a href="{{ linkedin_link }}"><img src="{{ linkedin_img }}" alt="LinkedIn"></a><br/><a href="{{ linkedin_link }}">LinkedIn</a></td>
    <td><a href="{{ email_link }}"><img src="{{ email_img }}" alt="Email"></a><br/><a href="{{ email_link }}">メール</a></td>
  </tr>
</table>

<br/><br/>

## 最新ニュースと今後の取り組み

<table class="alternate">
  <thead>
    <tr><th scope="col">ニュース</th><th scope="col">日付・状況</th></tr>
  </thead>
  <tbody>
    {% for news in site.data.news %}
    <tr>
      <td>
        <a href="{{ news.link }}">
          <img src="{{ news.image }}" alt="" width="100"> {{ news.title }}
        </a>
      </td>
      <td>{{ news.date }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

公開予定のCLAS12ノートでは、simGrid OSGフレームワークについて、アーキテクチャと
ジョブワークフローの図を交えて解説します。ノートが公開されるまでは、
ニュースのリンク先は[OSG上のCLAS12の概要]({{ '/osg/osg' | relative_url }})です。

<br/>

## まずはここから

| お探しのもの                                 | 参照先                                                   |
|:---------------------------------------------|:---------------------------------------------------------|
| 経歴、CV、履歴書、研究者プロフィールへのリンク | [経歴と関連資料](#biography-and-documents)      |
| Geant4の例、チュートリアル、JLabでのサポート | [JLabでのGeant4](https://jeffersonlab.github.io/g4home/) |
| GEMCシミュレーションワークフロー             | [GEMC](https://gemc.github.io/home/)                     |
| CLAS12シミュレーションのリリース             | [CLAS12シミュレーション](https://github.com/gemc/clas12Tags) |
| 分散環境でのシミュレーションの大量生成       | [OSG上のCLAS12](/home/osg/osg)                           |
| 研究講演、論文、技術ノート                   | [研究と講演](/home/showcase/)                      |
| 実践的なコンピューティングのノート           | [ノート](/home/mynotes/)                                  |

<br/><br/>

## 取り組んでいること

- **原子核物理学:** 核子構造、共鳴領域の解析、および[単一中間子電気生成](/home/meson/meson)を通じた
  ハドロン描像とパートン描像の間の遷移の研究。これには、
  [N → Δ (1232)遷移](/home/meson/pi0_delta/pi0_delta)や
  [高Q<sup>2</sup>領域での中間子電気生成](/home/meson/pi0_resonance/pi0_resonance)が含まれます。
- **検出器システム:** Hall-Bでのパイ中間子とK中間子の識別を含む、
  [CLAS12低閾値チェレンコフ検出器](/home/ltcc/ltcc)の運用・保守・較正・性能評価。
- **シミュレーションソフトウェア:** 検出器および放射線輸送の研究向けに、Pythonで扱いやすいワークフローを備えた、
  データベース駆動型Geant4フレームワークである[GEMCおよびGEMC3](https://gemc.github.io/home/)の開発。
  タグ付きの[CLAS12ジオメトリおよびシミュレーションのリリース](https://github.com/gemc/clas12Tags)、
  デジタイゼーションワークフロー、ジオメトリツールの開発。
- **分散コンピューティング:** [Open Science Grid上でのCLAS12シミュレーションの大量生成](/home/osg/osg)。
  分散リソース上でシミュレーションを実行するためのWeb・バッチ投入ツールやHTCondorワークフローの開発、
  およびOSGでの大量生成を補完するため、NERSCなどのHPC計算資源の利用枠を検討する初期段階の取り組み。
- **科学計算とサポート:** [JLabでのGeant4](https://jeffersonlab.github.io/g4home/)、
  再現可能なシミュレーションワークフロー、チュートリアル、例、ユーザー向けドキュメント。

<br/>

## 経歴

Maurizio Ungaroは、[Hall-B](https://www.jlab.org/physics/hall-b)に所属する
[ジェファーソン研究所](https://www.jlab.org)のスタッフ研究員です。原子核物理の解析、検出器システム、
シミュレーション基盤を結びつける仕事に取り組んでいます。Geant4ベースのシミュレーションワークフロー、
[GEMCおよびGEMC3](https://gemc.github.io/home/)、
[pygemc](https://github.com/gemc/pygemc)によるPythonツール、
[CLAS12シミュレーションのリリース](https://github.com/gemc/clas12Tags)の開発とサポートを行っています。
最近の仕事には、CADメッシュの修復と最適化、再現可能なジオメトリおよびトラッキングのベンチマーク、
Geant4のXR統合による対話的な可視化、多言語対応ツール、移植性の高いビルド環境が含まれます。
また、Open Science Grid上の[simGridによる大量生成ワークフロー](/home/osg/osg)を保守し、
ユーザー向けの技術ドキュメントを執筆しています。

検出器関連では、CLAS12の[低閾値チェレンコフ検出器](/home/ltcc/ltcc)に携わり、
運用・保守・較正・検出器性能を担当しています。研究では、
核子構造、中間子電気生成、共鳴領域の解析、そして
ハドロン自由度とパートン自由度の間の遷移に焦点を当てています。

過去の研究や共同研究には、
[LEPS/SPring-8共同研究グループ](https://www.spring8.or.jp/en/)による日本での実験や、
ジェファーソン研究所で暗黒セクターの探索に取り組む共同研究グループ
[Heavy Photon Search](https://www.jlab.org/physics/hall-b/other)への参加が含まれます。

<br/>

## 関連資料

- [学術CV]({{ '/assets/bio/mauri/mauri_cv.pdf' | relative_url }}): 学術活動、研究、ソフトウェア、
  検出器に関する実績の詳細な記録。
- [履歴書]({{ '/assets/bio/mauri/mauri_resume.pdf' | relative_url }}): 共同研究、
  応募、技術職向けの簡潔な資料。
- [経歴紹介シート]({{ '/assets/bio/mauri/mauri_bio.pdf' | relative_url }}): プログラム、ウェブサイト、プロフィール向けの、
  短文・中文・長文の経歴紹介。
- [論文一覧]({{ '/publications/' | relative_url }}): 筆頭著者かどうかの分類を付けた、
  INSPIRE由来の論文一覧。
- 博士候補資格審査: [研究計画書](https://userweb.jlab.org/~ungaro/pubs/candidacy/proposal/candidacy.pdf)、
  学位論文（公開予定）。

研究者プロフィールと連絡先へのリンクは[このページの上部付近](#about-me)にあります。
職歴と学歴は[以下](#experience-and-education)に記載しています。

<br/>

## 最近および今後の講演とノート

<br/>

<table class="alternate">

	<tr>
		<th scope="col">タイトル</th>
		<th scope="col">形式</th>
		<th scope="col">行事</th>
		<th scope="col">日付</th>
	</tr>	

	{% for presentation in site.data.recent_and_upcoming_presentations limit: 6 %}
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

さらに多くの講演、論文、ノートは[研究と講演](/home/showcase/)に掲載されています。

<br/>

## 技術スキル

| 分野                           | ツールと経験                                                                                                          |
|:-------------------------------|:------------------------------------------------------------------------------------------------------------------------------|
| シミュレーションと解析        | Geant4、GEMC、CLAS12シミュレーション、ROOT、検出器ジオメトリ、イベント生成、デジタイゼーションワークフロー                           |
| プログラミングと基盤 | C++、Python、シェルスクリプティング、Git、GitHub、継続的インテグレーション、Docker、Environment Modules、HTCondor、Meson、CMake、SCons |
| 科学コミュニケーション       | LaTeX、Markdown、HTML、CSS、JavaScript、Highcharts、技術ドキュメント、チュートリアル、プレゼンテーション                         |
| 言語                      | 英語、イタリア語                                                                                                              |

<br/>

{% capture left2 %}

## 関心分野

<div class="no-bullets-list">
  {{ page.interest | markdownify }}
</div>

{% endcapture %}

{% capture right2 %}

## 職歴と学歴

<br/>

<div class="no-bullets-list">

{{ page.education | markdownify }}
</div>

{% endcapture %}

{% include two_col_md.html left="40%" right="60%" left_content=left2 right_content=right2 %}

<br/>

## ギャラリー

<link type="text/css" rel="stylesheet" href="/home/assets/lightslider.css" />
<script src="/home/assets/jq.js"></script>
<script src="/home/assets/lightslider.js"></script>

<div>
	<br/>

	<ul style="text-align:center"  id="light-slider" >
    	<li data-thumb="/home/assets/images/empty.png">
			<img src="/home/assets/images/home/quote1.png" alt="Quote" height="500px" width="90%"/><br/><br/><br/>
    	</li>
    	<li data-thumb="/home/assets/images/empty.png">
			<a href="/home/software/charts">CSVグラフ表示ツール<br/><img src="/home/assets/images/software/charts_big.png" alt="Chart CSV displayer screenshot" height="500px" width="90%"/></a>
    	</li>
    	<li data-thumb="/home/assets/images/empty.png">
			<a href="/home/meson/pi0_delta/pi0_delta">N → Δ(1232)遷移 <br/><img src="/home/assets/images/pi0/pi0_delta_results.png" alt="N to Delta transition results" height="500px" width="90%"/></a>
    	</li>
    	<li data-thumb="/home/assets/images/empty.png">
			<a href="/home/wfd/">What's For Dinner 献立プランナー<br/><img src="/home/assets/images/home/wfd.png" alt="What's For Dinner meal planner screenshot" height="500px" width="90%"/></a>
    	</li>
    	<li data-thumb="/home/assets/images/empty.png">
			<a href="https://gemc.github.io/home/">GEMCホームページ<br/><img src="/home/assets/images/home/gemc_home.png" alt="GEMC home page screenshot" height="500px" width="90%"/></a>
    	</li>
    	<li data-thumb="/home/assets/images/empty.png">
			<a href="https://gemc.jlab.org/web_interface/index.php">GEMCシミュレーションWebインターフェース<br/><img src="/home/assets/images/home/osg.png" alt="GEMC simulation web interface screenshot" height="500px" width="90%"/></a>
    	</li>
	</ul>

</div>


<br/><br/><br/>

{:.zebra}

| ホームページのデプロイ | [![CI][CI-badge]][CI]  |


[CI]: https://github.com/maureeungaro/home/actions/workflows/jekyll.yml
[CI-badge]: https://github.com/maureeungaro/home/actions/workflows/jekyll.yml/badge.svg


<br/><br/><br/>

<script type="text/javascript">
    $(document).ready(function() {
            $('#light-slider').lightSlider({
                gallery:true,
                item:1,
                thumbItem:2,
                slideMargin: 1,
                speed:500,
		        pause: 5000,
                auto:true,
                loop:true,
                onSliderLoad: function() {
                    $('#light-slider').removeClass('cS-hidden');
                }  
		});
});
</script>


[code]: /home/assets/images/home/code.png

[software]: /home/assets/images/home/software.png

[languages]: /home/assets/images/home/languages.png

[quote1]: /home/assets/images/home/quote1.png
