# Green-Connect

A real-time platform for spotting, reporting, and fixing local environmental problems, together.

## The problem

People notice environmental issues every day: illegal dumping, overflowing bins, polluted
water, bad air. Most of the time there's nowhere to report them that the community can
actually see, so nothing happens.

## What GreenConnect does

- **Report a problem** with a photo, location, and description
- **See what's happening nearby** on a live feed and map 
- **Confirm reports** ("I see this too") so real issues rise to the top
- **Check air quality anywhere**: use your location, or search and pick any place
  on the map to see its pollution levels in plain language
- **Follow people** working on the same issues and chat in real time
- **Share what you made**: post your DIY, origami, and upcycling projects

Launching first in **Los Angeles**, with local recycling rules built in.
Air quality works everywhere.

## AI features

###  Recycle or Reuse scanner
Snap a photo of any item and GreenConnect tells you:
- **What it is**: the item and its material (e.g., "PET #1 plastic bottle")
- **Where it goes**: the right bin, based on official local rules
- **What you can make**: DIY, origami, and upcycling ideas with steps,
  difficulty, time, materials, and a tutorial video
- **When to stop**: hazardous items (batteries, electronics, broken glass)
  get safe drop-off guidance instead of craft ideas

Made something? Save it to your profile and share it with the community.

### Eco assistant
An AI agent that answers environmental questions using GreenConnect data
(nearby reports, air quality) and trusted outside sources (official recycling
rules, web search, tutorial videos).

### Smart reports
- **Auto-tagging:** reports are categorized by type and severity
- **Duplicate detection:** "3 people already reported this nearby"

## Architecture

```
Next.js web app → Go API → PostgreSQL (PostGIS + pgvector)
                         → Redis (real-time pub/sub, job queue)
                         → Python AI service (FastAPI) → LLM provider
```

The Go API owns all data and auth. The AI service sits behind it, so the core app
keeps working if AI is down.

## Tech stack

| Layer | Tech |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| API | Go, chi, pgx, sqlc |
| Database | PostgreSQL + PostGIS + pgvector |
| Real-time | WebSockets, Redis pub/sub |
| AI | Python, FastAPI, Pydantic, LangGraph |
| Infra | Docker, GitHub Actions, Vercel, Render, Neon |

## Repo structure

```
apps/web/        Next.js frontend
services/api/    Go API
services/ai/     Python AI service
infra/           Docker Compose and deploy config
docs/            Architecture decisions and API spec
```

## Roadmap

**Core app**
- [ ] Repo setup, CI, hello-world deploy
- [ ] Design system from Figma
- [ ] Database and Go API: auth, reports, locations
- [ ] Web app: feed, map, report form, profiles
- [ ] Air quality for any location, with a location picker
- [ ] Real-time feed and notifications

**AI, part 1: Smart reports**
- [ ] Auto-tagging and duplicate detection

**AI, part 2: Recycle or Reuse**
- [ ] Los Angeles recycling rules dataset
- [ ] Photo scanner: item → material → bin
- [ ] DIY, origami, and upcycling ideas with tutorial links
- [ ] Save and share crafts

**AI, part 3: Eco assistant**
- [ ] Agent with app data, web search, and official rules
- [ ] MCP server

**Launch**
- [ ] Security hardening, testing, load testing
- [ ] Production launch

## Running locally

Coming soon. This will be a single `make dev` command.

