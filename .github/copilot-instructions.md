# Project Constraints & Tech Stack
- **Environment:** 512MB RAM Digital Ocean Droplet (Strict Memory Limit).
- **Backend:** Go (Golang) using the standard library (`net/http`) where possible.
- **Database:** SQLite (embedded, no external service).
- **Frontend:** HTMX and Alpine.js (delivered via CDN or Go's `embed` package).
- **Styling:** Tailwind CSS (Standalone CLI or CDN, no heavy PostCSS/Node setup).

# Development Rules
1. **Memory First:** Prioritize low-allocation code. Avoid memory-heavy Go libraries.
2. **No Heavy NPM:** Do not suggest React, Vue, or heavy Node.js build tools. 
3. **SSR Over SPA:** Prefer Server-Side Rendering with Go `html/template`. Use HTMX for interactivity to avoid the memory overhead of a client-side state management system.
4. **Single Binary:** Aim for a single compiled Go binary that includes the database migrations and static frontend assets using `//go:embed`.