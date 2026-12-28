<table align="center">
  <tr>
    <td valign="top"><img src="assets/terminal-card.svg" alt="Terminal card" width="400"/></td>
    <td valign="top"><img src="assets/info-card.svg" alt="Info card" width="440"/></td>
  </tr>
</table>

<div align="center">
  <h3>Software Engineering student at EFREI Paris</h3>
  <p><i>Apprentice Process Owner at Thales AVS, December 2026 to August 2027.</i></p>

  <p>
    <a href="https://cao-cuong-cao.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2f4a37?style=for-the-badge&logo=vercel&logoColor=f3efe6" alt="Portfolio"/></a>
    <a href="https://www.linkedin.com/in/cao-cuong-cao/"><img src="https://img.shields.io/badge/LinkedIn-2f4a37?style=for-the-badge&logo=linkedin&logoColor=f3efe6" alt="LinkedIn"/></a>
    <a href="mailto:cao.cao@efrei.net"><img src="https://img.shields.io/badge/Email-2f4a37?style=for-the-badge&logo=gmail&logoColor=f3efe6" alt="Email"/></a>
  </p>
</div>

<h2>About me</h2>

- M2 student in Software Engineering at **EFREI Paris** (2026 to 2027), after a scientific path (DUT Mesures Physiques, then a preparatory class).
- Apprentice **Process Owner at Thales AVS** since December 2026, in the IT Performance team: requirements gathering, data collection and quality, KPIs and Power BI reporting.
- Before that, a five-month internship at **Thales AVS** (Training & Simulation): I designed and built a CMDB-style business tool with C#, ASP.NET Core, Angular and PostgreSQL.
- Projects in Python, Java / Spring Boot, AI (RAG) and DevOps, with automated tests.
- Currently: a Power BI report on the data quality views of my price monitor.
- Outside of code: computer hardware, astronomy, tennis and fitness.

<h2>Tech stack</h2>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>Languages</h4>
      <img src="https://skillicons.dev/icons?i=java,py,cs,ts,js&theme=dark" alt="Languages"/>
      <h4>Backend & Frontend</h4>
      <img src="https://skillicons.dev/icons?i=spring,dotnet,fastapi,angular,react&theme=dark" alt="Backend and frontend"/>
      <h4>Databases</h4>
      <img src="https://skillicons.dev/icons?i=postgres&theme=dark" alt="Databases"/>
    </td>
    <td width="50%" valign="top">
      <h4>DevOps & Tools</h4>
      <img src="https://skillicons.dev/icons?i=docker,kubernetes,ansible,githubactions,gitlab,linux,git,maven&perline=8&theme=dark" alt="DevOps and tools"/>
      <h4>Data & AI</h4>
      <p>SQL views and window functions · data quality · KPIs · Power BI (basics) · RAG · Mistral · embeddings · ChromaDB · Tesseract OCR · Presidio · scikit-learn</p>
      <h4>Testing & Methods</h4>
      <p>PyTest · Playwright · JUnit 5 · Mockito · Testcontainers · Jest · unit and integration tests · OOP (SOLID, design patterns) · UML · Agile / Scrum</p>
    </td>
  </tr>
</table>

<h2>Featured projects</h2>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ccao94/flighttracker">FlightTracker</a></h3>
      <p>Spring Boot REST API that tracks real aircraft by ICAO24 code, with live positions from the OpenSky Network API (OAuth2), scheduled collection, position history and flight statistics.</p>
      <p><code>Java</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>Flyway</code> <code>Testcontainers</code> <code>Docker</code> <code>GitHub Actions</code></p>
      <ul>
        <li>Unit and integration tests against a real PostgreSQL (Testcontainers)</li>
        <li>GitHub Actions CI, Docker image deployed on Render, database on Neon. <a href="https://flighttracker-ppkc.onrender.com">Live API</a> (free hosting, first load up to 3 minutes)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ccao94/monitoring">Price monitoring & alerts</a></h3>
      <p>Multi-site price scraper based on structured page data (JSON-LD, microdata), with Telegram alerts when a price crosses a threshold and anti-bot page detection.</p>
      <p><code>Python</code> <code>SQL</code> <code>PostgreSQL</code> <code>FastAPI</code> <code>Docker</code> <code>GitHub Actions</code> <code>PyTest</code></p>
      <ul>
        <li>Every collection run logged, SQL views for data quality (success rate per site, freshness, completeness), documented KPIs, Power BI report in progress</li>
        <li>FastAPI API and <a href="https://price-monitor-gj4e.onrender.com/">online dashboard</a>, 67 tests (PyTest, Playwright) on a real database, GitHub Actions CI, hourly collection from a scheduled task</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ccao94/smartsoon">SmartSoon</a></h3>
      <p>RAG that analyzes medical documents (PDF, images) and produces structured reports with source citations, in partnership with SOON Expertise.</p>
      <p><code>Python</code> <code>Mistral</code> <code>ChromaDB</code> <code>Tesseract</code> <code>Presidio</code></p>
      <ul>
        <li>Project lead for a team of 6: sprints, technical follow-up and development</li>
        <li>OCR, anonymization (GDPR / HDS context), multilingual embeddings</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ccao94/portfolio">Portfolio</a></h3>
      <p>My personal website, bilingual French / English. <a href="https://cao-cuong-cao.vercel.app/">cao-cuong-cao.vercel.app</a></p>
      <p><code>React</code> <code>Vite</code> <code>Tailwind CSS</code> <code>Framer Motion</code></p>
      <ul>
        <li>All content in one data file, no i18n library</li>
        <li>Timeline drawn to scale, deployed on Vercel</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Experience</h2>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>Thales AVS, IT Performance</h4>
      <p><i>Process Owner apprentice · Dec 2026 to Aug 2027, Mérignac</i></p>
      <ul>
        <li>Requirements gathering with business teams</li>
        <li>Data collection and data quality, KPIs</li>
        <li>Power BI reporting</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Thales AVS, Training & Simulation</h4>
      <p><i>Functional engineer and developer intern · Jan to Mar 2026, Aug to Sep 2026</i></p>
      <ul>
        <li>Business requirements analysis and a data model of about 60 entities for a CMDB-style tool</li>
        <li>Role-based access (10 profiles), bulk export and re-import with integrity checks</li>
        <li>C#, ASP.NET Core, Angular, PostgreSQL</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>CINEA</h4>
      <p><i>Senior technician intern · Nov 2022 to Jan 2023</i></p>
      <ul>
        <li>Acoustic measurement campaigns on industrial sites and data analysis</li>
        <li>Technical reports, working with acoustic engineers</li>
      </ul>
    </td>
  </tr>
</table>

<h2>Education</h2>

- **EFREI Paris Panthéon-Assas**, engineering degree, Software Engineering major (2024 to 2027), M2 as an apprentice, including a 4-month exchange at Concordia University, Montreal
- **CPGE ATS**, industrial engineering, Lycée Robert Doisneau (2023 to 2024)
- **DUT Mesures Physiques**, IUT d'Orsay, Université Paris-Saclay (2020 to 2023)