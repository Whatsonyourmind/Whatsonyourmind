### Hi 👋

Independent developer building **deterministic, API-first tools for AI agents** — decision intelligence, financial modeling, and presentation generation. Everything ships as an MCP server so your agent can call it directly.

---

#### 🦞 [OraClaw](https://github.com/Whatsonyourmind/oraclaw) — decision-intelligence MCP server
17 tools, 21 algorithms (contextual bandits, HiGHS LP/MIP, PageRank, Monte Carlo, CMA-ES, conformal). Sub-25ms, zero LLM cost. Listed on the MCP Registry & Glama (Quality A).
```
npx -y @oraclaw/mcp-server
```
Live API: https://oraclaw-api.onrender.com/api/v1/health · free tier, no key

#### 📊 [ModelForge](https://github.com/Whatsonyourmind/modelforge) — auditable financial-model factory
Bulge-tier Excel models where every cell is live-formulated and every number traces back to its source page. CLI · Python · MCP-native. 14 templates, 679 passing tests.
```
pip install "modelforge-finance[mcp,export]"
```

#### 🎴 [DeckForge](https://github.com/Whatsonyourmind/deckforge) — presentation generation API
Executive-ready slides from a JSON spec or a prompt. 32 slide types, 24 chart types, PPTX + Google Slides output, 6-tool MCP server.
```
npm install @lukastan/deckforge
```
Live API: https://deckforge-api.onrender.com/v1/health

#### 🎯 [conformal-finance](https://github.com/Whatsonyourmind/conformal-finance) — calibrated AI for high-stakes numbers
Conformal prediction for numeric decisions that need defensible uncertainty. Private beta.

---

💬 **Building with any of these?** Open an issue or a discussion on the repo — happy to talk integrations, use cases, and feature requests.
