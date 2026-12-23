# Favorite Movie List Creator

A single-page React web application for browsing popular movies, searching titles via the TMDB API, and managing a personal list of favorites.

## Features

- **Popular Movies & Search**: Fetch trending/popular movies and search by title using The Movie Database (TMDB) REST API (rontend/src/services/api.js).
- **Favorites Management**: Save and remove favorite movies via React Context state (rontend/src/contexts/MovieContext.jsx) with a dedicated /favorites view.
- **Client-Side Routing**: Navigation between Home and Favorites views powered by eact-router-dom.

## Tech Stack

- **Frontend**: React 19, React Router DOM 7, Vite 7
- **Tooling**: ESLint 9
- **External API**: TMDB v3 API

## Project Structure

```text
frontend/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── components/     # MovieCard, NavBar
    ├── contexts/       # MovieContext
    ├── pages/          # Home, Favorites
    ├── services/       # TMDB API client
    └── css/
```

## Getting Started

```bash
cd frontend
npm install
npm run dev
```

Other available scripts inside rontend/:
- 
pm run build — build for production
- 
pm run lint — run ESLint checks