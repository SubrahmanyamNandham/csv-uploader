# GrowEasy AI-Powered CSV Importer

A production-style take-home assignment that lets users upload any CSV, preview the rows, and confirm an AI-powered import flow that maps messy lead exports into the GrowEasy CRM schema.

## Position
This submission is prepared for the Full-Time Software Developer role.

## Architecture
- Frontend: Next.js + TypeScript + Tailwind CSS
- Backend: Node.js + Express + TypeScript
- AI: Anthropic Claude via the Anthropic SDK
- Shared types: monorepo workspace under shared/

## Folder structure
- frontend/
- backend/
- shared/

## Local development
1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a backend environment file:
   ```bash
   cp backend/.env.example backend/.env
   ```
3. Add your Anthropic API key to backend/.env:
   ```bash
   ANTHROPIC_API_KEY=your_key_here
   ```
4. Start the app:
   ```bash
   npm run dev
   ```
5. Open http://localhost:3000 for the frontend and http://localhost:4000/health for the backend health endpoint.

## Scripts
- npm run dev — start frontend and backend together
- npm run build — build the monorepo
- npm run test — run backend tests

## Notes
- The backend accepts CSV uploads at /api/upload and AI processing at /api/import.
- The AI prompt enforces schema constraints, enum validation, note handling, and skip rules.
- Validation logic is tested independently of the live LLM in backend/src/services/validation.test.ts.
