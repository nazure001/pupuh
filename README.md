# Pupuh — AI Analyzer Pupuh Sunda

Interactive web app for learning Sundanese pupuh poetry, with AI-assisted analysis of student recordings.

**Live demo:** https://pupuh.vercel.app

## Features

- Choose a pupuh type: Kinanti, Sinom, Asmarandana, Dangdanggula, Pangkur, Maskumambang, or Mijil
- Record singing through the microphone, with live pitch-contour and volume graphs
- Automatic speech transcription (Bahasa Indonesia) or manual lyrics input
- AI feedback on guru lagu, guru wilangan, and watek, with scores and suggestions
- Manual feedback notes for teachers, and saved analysis results

## Tech stack

HTML · CSS (Tailwind) · JavaScript · Web Audio API · Vercel serverless functions (`api/`)

## Running locally

Serve the repository root with any static file server and open `index.html`. The AI analysis and save features call the serverless endpoints in `api/`, which require deployment (for example on Vercel) with the relevant API keys configured.
