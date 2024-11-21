**Server**
- modularize controller
- rename ds.js to db.js
- add cors config (so we don't accept requests from everywhere)
- remove node_modules from git

**Client**
- remove duplicate venue images from frontend (two football folders) and/or backend (one football folder)?
- remove assets leftover from vite template
- consolitate state and context
- put all backend calls into separate apiService
- divide components into components and pages

**Improvements**
- serve venue images from server as static files, also optimise images
- fix authentication (with cookie/jwt)
- set up linting
- fallback 404 route for backend?
- close db connection when it's not needed anymore?

**Won't Fix**
- modularize css instead of one big App.css?
- import all icons at one central place instead of having links to CDN scattered in individual <img> (maybe download icons and serve them locally?)
- form for creating new venues


**1. Step**
- breaking up pages and components
- refactoring backend
- setting up apiService

**2. Step**
- refactoring components (state, context, fetching)
- TS conversion backend

**3. Step**
- TS conversion client
- backend testing

**4. Step**
- client testing
- e2e testing

**5. Step**
- bug fixes
- prepare presentation