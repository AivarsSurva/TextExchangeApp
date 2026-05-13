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

# App we are building

### Core Business Logic:
1. **User System:** Simple Username/Password auth. New users start with 1000 points. If not logged in, redirect all traffic to `/register`.
2. **Text Structure:** Every text has a 'Public Preview' (Part 1) and 'Locked Content' (Part 2). 
3. **The Economy:**
   - **Explore:** Users see a grid of texts by others. They see Author, Date, and Part 1. To see Part 2, they must click 'Purchase' (deducting points from buyer, adding to seller). 
   - **Multiple Sales:** A text stays on the market until the owner unlists it. Multiple users can own a copy of the same text.
   - **Craft:** A page to create new texts (Title, Part 1, Part 2).
   - **Sell:** A page to list owned texts at a custom price.
   - **MyText:** Shows texts created by the user and texts they have purchased.

### UI Requirements:
- Use a "Card" layout for texts. 
- Cards show: Title, Author Name (if current user, show "You"), and Created Date.
- If a card belongs to the current user, give it a light indigo background. Otherwise, use white.
- Use HTMX for the purchase button so the points balance updates without a full page reload.