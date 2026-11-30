# PHONIEX Intelligence website

The live website at https://phoniexintelligence.com (the **booking version**, built from the PHONIEX ERA files).

| Page | File |
|---|---|
| Homepage (`/`) | `public/home.html` |
| Book a meeting | `public/index.html` |
| Client meeting room | `public/room.html` |
| Owner inbox | `public/inbox.html` |
| Forms workspace / client form | `public/forms.html`, `public/form.html` |
| AI Workforce | `public/workforce.html` (n8n files in `public/workflows/`) |

The backend (Google Apps Script) and the AI agents are in `era-backend/`; see `era-backend/SETUP.md`.
Booking, rooms, inbox and forms work once `SCRIPT_URL` in the five pages holds the Apps Script Web app link (ending in `/exec`).

Run locally: `npm install`, then `npm run dev`. Old addresses (for example `/contact` from printed QR codes) redirect in `next.config.ts`.

See `VERSIONS.md`.

## PHONIEX AI engines (free Qwen first, Claude as backup)

PHONIEX AI (`/assistant`, code in `src/app/api/assistant/route.ts`) replies in English, Modern Standard Arabic or **Emirati dialect**, matching how the user writes.

It tries the engines in this order:

1. **Qwen on Ollama (free)**, which runs on your Windows PC:
   - Install Ollama, then run `ollama pull qwen2.5:7b` (if your PC has 16 GB+ of GPU memory, `qwen2.5:14b` gives better Arabic).
   - Expose it with a Cloudflare Tunnel:
     `cloudflared tunnel --url http://localhost:11434 --http-host-header="localhost:11434"`
   - In Vercel → Settings → Environment Variables, add `OLLAMA_URL` = the tunnel address. Optional: `OLLAMA_MODEL` (default `qwen2.5:7b`), and `OLLAMA_API_KEY` if your tunnel or proxy needs a Bearer token.
   - Ollama has no password of its own. Anyone who finds the tunnel address can use it, so protect it with Cloudflare Access or a proxy for real use.
2. **Claude (backup)**: set `ANTHROPIC_API_KEY` (or `AI_GATEWAY_API_KEY`). Claude is used whenever the PC is off, Ollama takes longer than 25 seconds, or Qwen's answer isn't usable.

With neither engine available, the page falls back to its built-in demo answers. Each reply includes `engine: "qwen"` or `"claude"`, so you can see which one answered.
