Server
- modularize controller
- move ds.js to models folder
- remove mock data from venues model -> to it's own seed file in root folder
- add cors config (so we don't accept requests from everywhere)

Client
- remove duplicate venue images from frontend (two football folders) and/or backend (one football folder)?
- remove assets and public folder (leftover from vite template)
- consolitate state and context
- put all backend calls into separate apiService
- divide components into components and pages
- venues are refetched every time something changes in the game state, avoidable?
- do we really need all info saved to state in App.jsx and also in the context?
- break up large components GameDetails, GamesPerVenue, HostGameForm

Improvements
- serve venue images from server as static files, also optimise images
- fix authentication (with cookie/jwt)
- set up linting
- fallback 404 route for backend?
- close db connection when it's not needed anymore?

Won't Fix
- modularize css instead of one big App.css?
- import all icons at one central place instead of having links to CDN scattered in individual <img> (maybe download icons and serve them locally?)
- form for creating new venues


1. Step
- breaking up pages and components -> branch: components-refactor
- refactoring backend -> branch: backend-refactor
- setting up apiService -> branch: api-service

2. Step
- refactoring components (state, context, fetching)

3. Step
- ...