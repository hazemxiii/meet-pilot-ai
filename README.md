# Meet Pilot AI

Meet Pilot AI helps turn meetings into organized, useful follow-up. Upload a meeting recording or transcript for AI-powered analysis, then review the resulting summaries and action items in one workspace. Personal memory provides context to support more relevant meeting insights.

## Features

- Analyze meeting recordings and transcripts
- Review meeting summaries and notes
- Track AI-generated action items
- Maintain personal context for meeting analysis
- Capture live Google Meet captions with the companion Chrome extension

## Technologies

- **Web app:** Next.js 16, React 19, and TypeScript
- **Authentication and data:** Supabase Auth and PostgreSQL, accessed through `@supabase/ssr`
- **Speech recognition:** Transformers.js running `Xenova/whisper-small.en` locally in the Node.js server runtime
- **Audio/video processing:** FFmpeg via `ffmpeg-static` and `fluent-ffmpeg`; video audio is converted to mono 16 kHz before transcription
- **Text embeddings:** Transformers.js feature extraction with `Supabase/gte-small`
- **Meeting analysis:** The configured AI API is called with the `deepseek.v3.2` model ID to produce structured notes and tasks
- **Browser capture:** Manifest V3 Chrome extension for Google Meet captions
- **Testing:** Vitest and React Testing Library

## AI And Retrieval Pipeline

1. A user provides a transcript or uploads a text, audio, or video file. Audio and video are transcribed with the local English Whisper model; FFmpeg extracts and prepares audio from video.
2. The transcript is split into chunks of up to 500 words with 75 words of overlap. Each chunk is embedded with `Supabase/gte-small` using mean pooling and normalized output, then saved with its meeting in the Supabase `meeting_chunks` table.
3. During meeting analysis, the app sends each chunk and the user's saved memory items as context to the configured AI chat endpoint. The request uses model ID `deepseek.v3.2` and asks for JSON containing meeting notes and action items.

### RAG Status

The app currently creates and stores embeddings, but meeting analysis retrieves chunks by meeting ID rather than searching by vector similarity or selecting a top-k set of relevant chunks. Saved memory items are also added directly to the prompt, not semantically searched. This is a chunk-based, context-augmented workflow with embedding infrastructure; it is not yet a full semantic-search RAG pipeline.

## Configuration

Create a `.env.local` file with the following values:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
AI_BASE_URL=
AI_API_KEY=
```

`AI_BASE_URL` must point to the AI service expected by the app's chat endpoint. Keep secret values such as `AI_API_KEY` server-side and out of source control.

## Getting Started

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The app uses Supabase for authentication and data storage; configure the required Supabase environment variables before signing in.

## Tests

Run the test suite with:

```bash
npm run test:run
```
