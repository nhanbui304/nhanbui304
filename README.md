<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Nhan Bui. I build AI products that keep working after the demo." src="./assets/header-light.svg" width="100%">
</picture>

I'm a Computer Science student at HCMUT in Ho Chi Minh City. I build RAG systems and agent workflows with Python and FastAPI, and the TypeScript web apps around them.

**Open to AI and fullstack internships**, in Ho Chi Minh City or remote, full-time from January 2027.

[Portfolio](https://nhanbui304.github.io) · [CV](https://nhanbui304.github.io/Bui_Quang_Nhan_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/nhanbuiq/) · [buiquangnhan3004@gmail.com](mailto:buiquangnhan3004@gmail.com)

## Projects

<a href="https://didaydido.vercel.app/demo"><img alt="A day of the sample trip to Vũng Tàu: stops with times and photos on the left, the same stops on a map, and more places to add on the right" src="./assets/travel.webp" width="100%"></a>

### Đi đây đi đó, an AI travel planner

Type a city, or send a photo of a tour schedule, and get a day-by-day trip on a map that you can edit and share. The AI drafts the trip from real places. Code then checks the draft, puts the stops in order by travel time, and works out times and routes. Edits by hand go through the same checks.

Next.js, FastAPI, LangGraph, Gemini, Supabase, MapLibre. Solo project with 750 Python tests and 245 web tests.

**[Live app](https://didaydido.vercel.app)** · [Sample trip, no sign-in](https://didaydido.vercel.app/demo) · [Code](https://github.com/nhanbui304/travel_agent) · [Case study](https://nhanbui304.github.io/projects/ai-travel-planner)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://aersystem.vercel.app/"><img alt="Home page of Academic Escalation Referee with a sample question and the rule it cites" src="./assets/aer.webp" width="100%"></a>
<h3>Academic Escalation Referee</h3>
<p>Answers questions about university rules with the exact clause, and sends exceptions to a lecturer. Hybrid search (pgvector and full-text, merged with RRF) finds the rules, and the hand-over is decided in code.</p>
<p>FastAPI, PostgreSQL, Gemini, React. Backend and AI in a team of 4, with 56 backend tests in CI.</p>
<p><b><a href="https://aersystem.vercel.app/">Live app</a></b> · <a href="https://github.com/nhanbui304/academic-escalation-referee">Code</a> · <a href="https://nhanbui304.github.io/projects/academic-escalation-referee">Case study</a></p>
</td>
<td width="50%" valign="top">
<a href="https://nhanbui304.github.io/projects/smart-emobility-hub"><img alt="Student view of Smart E-Mobility Hub: a campus map with the free vehicles at each hub" src="./assets/emobility.webp" width="100%"></a>
<h3>Smart E-Mobility Hub</h3>
<p>Shared e-bikes, parking and charging across 5 campus hubs, with a map for students and a control desk for staff. Bookings run in transactions, so two people can't take the same vehicle.</p>
<p>React, Leaflet, Express 5, SQLite, Drizzle. Led a team of 4 through all 14 use cases.</p>
<p><a href="https://github.com/nhanbui304/smart-emobility-hub">Code</a> · <a href="https://nhanbui304.github.io/projects/smart-emobility-hub">Case study</a></p>
</td>
</tr>
</table>

**[VectorStore](https://github.com/nhanbui304/VectorStore)** is an in-memory vector search in C++17 without STL containers: my own dynamic array and linked list, and top-K by cosine, L2 or L1.

## Tools

| | |
| :-- | :-- |
| AI | LangGraph, Gemini, pgvector, hybrid search, evaluation with labelled queries |
| Backend | Python, FastAPI, Express, PostgreSQL, Supabase, SQLite |
| Web | TypeScript, React, Next.js, Tailwind, MapLibre, Leaflet |
| Testing and delivery | pytest, Vitest, GitHub Actions, Docker, Vercel |
