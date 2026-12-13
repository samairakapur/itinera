# Itinera

A group travel planning web app, built by Samaira Kapur (founder).

Group trips often fall apart because people are not aligned on what the trip is for. Itinera collects each traveller's preferences and uses them to plan a shared itinerary.

## Features
- AI-generated itineraries from pace, budget, dietary and interest preferences
- Multi-city trips
- Group planning with invites, chat and voting on changes
- Flight lookup, weather and nearby places

## Tech stack
- React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- Supabase (authentication, database, Edge Functions)
- Google Gemini API for itinerary generation and trip assistance

## Run locally
```sh
git clone https://github.com/samairakapur/itinera.git
cd itinera
npm install
cp .env.example .env   # fill in your own keys
npm run dev
```
Keep real keys out of git. Server-side keys belong in Supabase secrets.
