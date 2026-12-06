# FlareLog

**Logs, errors and traces for Cloudflare Workers, Durable Objects, Vercel, Node.js and the browser.** One zero-dependency SDK, OpenTelemetry-native, with AI cost per request and per customer.

```bash
npm install @flarelog/sdk
```

```ts
import { flarelog } from "@flarelog/sdk";

const logger = flarelog({}); // set FLARELOG_API_KEY to ship to the dashboard
logger.info("Hello!");
```

| Repo | What it does |
|---|---|
| [sdk](https://github.com/flarelog-dev/sdk) | The SDK, with adapters for Workers, Hono, Next.js, TanStack Start, Express, React and the Vercel AI SDK |
| [tail-worker](https://github.com/flarelog-dev/tail-worker) | Tail Worker that sends crashes, exceptions, CPU/memory use and console logs to FlareLog over OTLP |
| [skill](https://github.com/flarelog-dev/skill) | Agent skill that helps coding agents add FlareLog to a JavaScript app |

Free tier: 25k logs/month, 3 projects, 7-day retention. Works with any OTLP backend too.

**[flarelog.dev](https://flarelog.dev) · [Docs](https://docs.flarelog.dev) · [npm](https://www.npmjs.com/package/@flarelog/sdk) · MCP server: `https://mcp.flarelog.dev`**
