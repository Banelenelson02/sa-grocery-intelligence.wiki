<html><head></head><body><h1>SA Grocery Intelligence</h1>
<p>A Python/FastAPI/React system that tracks and analyzes grocery prices across multiple South African retailers — price trends, store comparisons, inflation tracking, and basket cost optimization.</p>
<h2>Current Status (as of Aug 2026)</h2>
<p><strong>Working and tested:</strong></p>
<ul>
<li>ETL pipeline: Extract → Normalize → Clean → Load</li>
<li>Airflow DAGs for scheduling (daily + monthly)</li>
<li><code>/trends</code> API endpoint</li>
<li>37 passing tests covering extract, transform, load, and pipeline orchestration</li>
</ul>
<p><strong>Not yet built:</strong></p>
<ul>
<li><code>/compare</code>, <code>/inflation</code>, <code>/basket</code> API endpoints (stubs only)</li>
<li>Entire React frontend (scaffolded, all files empty)</li>
<li><code>docker-compose.yml</code> (empty — can't spin up the stack with one command yet)</li>
<li>DB migrations and <code>db/schema.sql</code> (all empty — no command currently creates the tables)</li>
<li><code>etl/transform/categorize.py</code> (empty, and not wired into the pipeline)</li>
</ul>
<p><strong>Known bugs:</strong> see <a>Known Issues</a> — most importantly, a schema mismatch that means <code>/trends</code> only works against hand-written seed data, not real pipeline output.</p>
<h2>Where to look</h2>

Page | What's on it
-- | --
Architecture | System diagram, ERD, endpoint sequence diagrams
Known Issues | Bugs found during code review, with fix options
Data Model | The real schema as implemented in code (not the aspirational design)
Setup | Manual steps to get a local environment running
Roadmap | What's next


<h2>Stack</h2>
<p>Python, FastAPI, React, PostgreSQL, Apache Airflow</p></body></html>
