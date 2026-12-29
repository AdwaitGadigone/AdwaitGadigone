<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,50:1d4ed8,100:38bdf8&height=210&section=header&text=Adwait%20Gadigone&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Computer%20Engineering%20%40%20University%20of%20Toronto&descAlignY=56&descSize=18&animation=fadeIn" width="100%" alt="Adwait Gadigone"/>
</p>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=800&color=38BDF8&center=true&vCenter=true&width=700&lines=Software+Developer+%40+Let's+Get+Together;Java+Spring+Boot+%2B+React+%2B+Salesforce;Built+Investo%3A+a+Discord+bot+on+40%2B+servers;Top+10+%40+Hack+Canada+2026;Looking+for+Summer+2027+SWE+internships)](https://git.io/typing-svg)

<a href="https://www.adwait.world"><img src="https://img.shields.io/badge/Portfolio-adwait.world-0b1220?style=for-the-badge&logo=vercel&logoColor=38bdf8" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/adwaitgadigone"><img src="https://img.shields.io/badge/LinkedIn-Connect-0b1220?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn"/></a>
<a href="mailto:adwaitgadigone14@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-0b1220?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email"/></a>
<img src="https://komarev.com/ghpvc/?username=AdwaitGadigone&color=1d4ed8&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views"/>

`open to:` **software engineering internships** `|` **summer 2027** `|` **backend · full-stack · data · AI**

</div>

---

## Who I Am

Second-year **Computer Engineering** student at the **University of Toronto**. I like hard data problems: sync bugs, awkward data models, and systems that have to stay correct while real people use them. Right now that means **Salesforce**, **Java Spring Boot**, and **multi-tenant** backends.

---

## Currently Digging Into

- Salesforce data modeling and **SOQL** edge cases (it cannot filter Long Text Area fields, so I build around that)
- Multi-tenant architecture, caching, and keeping two apps in sync through **one database**
- RAG pipelines and AI workflow automation
- Low-level C programming

---

## By the Numbers

```diff
+ 70+   Salesforce fields       -> restructured into 9 sections across React and Spring Boot
+ 5     admin-only REST endpoints -> Spring Boot over Salesforce, JSON to plain text for Long Text Area storage
+ 40+   Discord servers         -> one multi-tenant bot, verified by Discord, one live Supabase database
+ 35    CIBC CDRs + TSX         -> Canadian market coverage most trackers lack
+ 4     market data APIs       -> merged behind TTL caching and live FX normalization
! 478   facial landmarks       -> tracked live in the browser, no server
! Top 10                       -> Hack Canada 2026 with Verity
```

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### 📈 [Investo](https://github.com/AdwaitGadigone/Investobot) · [live](https://tradeinvesto.xyz)
Multi-tenant market intelligence platform. A **Python/discord.py** bot and a **Next.js** site share **one live Supabase PostgreSQL** database, so a trade logged in Discord shows up on the website instantly. Native **TSX and CDR** coverage, a long/short portfolio engine over **4 market data APIs** with **TTL caching** and live **FX normalization**, **Gemini** analyst breakdowns behind a **token-bucket rate limiter**, and **Discord OAuth2** sign-in. Verified by Discord and running on 40+ servers.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/-discord.py-5865F2?style=flat-square&logo=discord&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

</td>
<td width="50%" valign="top">

### 🛡️ [Verity](https://github.com/AdwaitGadigone/Verity) · [live](https://verityca.vercel.app)
AI misinformation detector built in under 24 hours. Scores Canadian news from 0 to 100 across **6 weighted criteria** from the CCCS ITSAP.00.300 framework, with a **RAG** memory layer, a source-reputation dataset, result caching, and audio verdicts. **Top 10 at Hack Canada 2026.**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Gemini](https://img.shields.io/badge/-Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/-ElevenLabs-000000?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧩 Salesforce Device Intake Backend
Spring Boot backend over a custom Salesforce schema. Converts each section between **JSON** and plain text for **Long Text Area** storage, parses stored checkpoint data back into nested JSON on read, and fixes a silent group sync failure by scanning a **1-day window** and exact-matching the parsed donation group in code. Also built the badge system backend and a health-check status banner.

![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Salesforce](https://img.shields.io/badge/-Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)

</td>
<td width="50%" valign="top">

### 🧠 [Facet](https://github.com/AdwaitGadigone/Facet) · [live](https://chudjs.vercel.app)
Fully client-side computer vision tool that tracks **478 facial landmarks** with MediaPipe, computes **23 geometry metrics**, and takes the median over a 10-second window for one stable overall score. Percentiles are calibrated on **1,397 photos** from a public research dataset. No backend.

![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![MediaPipe](https://img.shields.io/badge/-MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</td>
</tr>
</table>

---

## Toolbox

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=py,java,c,cpp,js,ts,bash,html,css&theme=dark" alt="Languages"/>

**Frameworks**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,spring,nodejs,express,flask,fastapi&theme=dark" alt="Frameworks"/>

**Data and Infra**<br/>
<img src="https://skillicons.dev/icons?i=postgres,supabase,redis,docker,aws,vercel,git,github,linux&theme=dark" alt="Infrastructure"/>

**ML and Graphics**<br/>
<img src="https://skillicons.dev/icons?i=tensorflow,opencv,unity&theme=dark" alt="ML and graphics"/>

**Concepts**<br/>
`REST API Design` · `Multi-Tenant Architecture` · `OAuth2` · `RAG Pipelines` · `Asynchronous Programming` · `Rate Limiting` · `Caching` · `Computer Vision`

</div>

---

## Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=AdwaitGadigone&show_icons=true&hide_border=true&bg_color=0b1220&title_color=38bdf8&icon_color=1d4ed8&text_color=C9D1D9&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AdwaitGadigone&layout=compact&hide_border=true&bg_color=0b1220&title_color=38bdf8&text_color=C9D1D9&langs_count=6" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=AdwaitGadigone&hide_border=true&background=0b1220&ring=38bdf8&fire=1d4ed8&currStreakLabel=38bdf8&sideLabels=C9D1D9&dates=8B949E&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="Contribution streak"/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=AdwaitGadigone&bg_color=0b1220&color=38bdf8&line=1d4ed8&point=FFFFFF&area=true&area_color=1d4ed8&hide_border=true" alt="Contribution graph"/>

</div>

---

<div align="center">

### Let's build something

I am open to **Summer 2027 software engineering internships**. Email or LinkedIn gets the fastest reply.

<a href="https://www.adwait.world"><img src="https://img.shields.io/badge/Portfolio-0b1220?style=for-the-badge&logo=vercel&logoColor=38bdf8" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/adwaitgadigone"><img src="https://img.shields.io/badge/LinkedIn-0b1220?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn"/></a>
<a href="mailto:adwaitgadigone14@gmail.com"><img src="https://img.shields.io/badge/Email-0b1220?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email"/></a>

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38bdf8,50:1d4ed8,100:0b1220&height=120&section=footer" width="100%" alt="footer"/>
</p>
