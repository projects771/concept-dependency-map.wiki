# Nodemap

**A knowledge dependency mapping platform** — courses are modeled as interactive concept graphs so students can see exactly which gaps are blocking their progress, and educators can spot class-wide weaknesses in one view.

🔗 Live: https://projects771.github.io/concept-dependency-map/

---

## What is Nodemap?

Traditional course material is a flat list of topics. Nodemap represents a course as a **directed graph of concepts**, where edges represent *dependencies* — "you need to understand Arrays before Recursion," for example.

- **Students** see their own mastery per concept (Confident / Learning / Struggling) and get gap-risk warnings when a struggling concept has downstream dependents.
- **Educators** build and edit the graph, create courses, and get class-wide analytics.

## Core features

| Feature | Description |
|---|---|
| Interactive concept graph | Built on [React Flow](https://reactflow.dev/), with pan/zoom, minimap, and drag-to-reposition |
| Auto-layout | [`@dagrejs/dagre`](https://github.com/dagrejs/dagre) arranges nodes automatically for educators |
| Role-based views | Educators edit the graph; students get a read-only mastery-tracking view |
| Mastery tracking | Students self-report Confident / Learning / Struggling per concept |
| Gap-risk highlighting | Downstream concepts are flagged when a prerequisite is marked "Struggling" |
| Course codes | Educators share a 6-character code; students join with it |
| Google Sign-In | Auth via `@react-oauth/google` |
| Class analytics | Educators see aggregate mastery across all students in a course |

## Tech stack

- **Frontend**: React 18 + Vite 5
- **Routing**: React Router v7
- **Graph rendering**: React Flow 11 + Dagre (auto-layout)
- **Auth**: Google OAuth (`@react-oauth/google`)
- **Deployment**: GitHub Pages, via GitHub Actions (`.github/workflows`)

## Project structure