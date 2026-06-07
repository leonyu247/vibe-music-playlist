
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

```bash
streamlit run app.py
```

Opens at `http://localhost:8501`. No build step — Streamlit serves directly.

## Environment Setup

Copy `.env.example` to `.env` and fill in:
- `GROQ_API_KEY` — from console.groq.com
- `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` — from Spotify Developer Dashboard
- `SPOTIFY_REDIRECT_URI` — `http://localhost:8501` for local, `https://vibe-music-playlist.onrender.com` for production

Spotify app must have the redirect URI whitelisted in the Developer Dashboard.

## Architecture

Single-page Streamlit app (`app.py`) backed by three source modules in `src/`:

| Module | Role |
|---|---|
| `src/auth.py` | Spotify OAuth 2.0 flow, session token storage, multi-tab logout via `_logout_timestamp` global |
| `src/ai_client.py` | Groq API call (Llama 3.3 70B) — returns `playlist_name`, `description`, and 20 `tracks`; validates against gibberish input; 30s timeout via `ThreadPoolExecutor` |
| `src/spotify_client.py` | `search_tracks()` maps AI suggestions to Spotify track URIs; `create_and_save_playlist()` checks for duplicate names then creates and populates the playlist |

`src/gemini_client.py` exists but is unused — it was an earlier approach using Gemini + Spotify Recommendations API, abandoned in favor of the Groq approach.

## Key Constraints

- **Vibe input cap:** 200 characters, enforced in UI.
- **AI output:** Always 20 tracks; `playlist_name` max 40 chars.
- **Duplicate check:** `create_and_save_playlist()` fetches all user playlists and rejects names that already exist.
- **OAuth scopes:** `playlist-modify-public playlist-modify-private` only — no read access to user library or listening history.
- **Deployment:** Hosted on Render (not Streamlit Community Cloud — Community Cloud's iframe sandboxing blocks Spotify OAuth redirects).
- **Token storage:** Spotify tokens live only in Streamlit session state, never persisted to disk. `.cache` and `.cache-*` are gitignored.
