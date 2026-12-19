# Healthcove MCP — your Apple Health data, served locally to any MCP client

[Healthcove](https://apps.apple.com/app/id6784952024?ppid=1c250830-e9ce-42f5-99ff-25462bb61cba)
is an iOS + macOS app that exports, syncs and automates Apple Health data without a cloud.
Since version 1.2 it includes a **local Model Context Protocol server**, so an AI assistant you
already run — Claude Desktop, Claude Code, Cursor, or any MCP client — can query your health data
**without the data leaving your devices**. The app embeds no model and calls no AI service.

- **Mac:** a stdio helper, `healthcove-mcp`, inside the app bundle (`HealthAppTransfer.app` on
  disk; it shows as Healthcove in Finder and the Dock). It opens the health data
  you have synced from your iPhone **read-only**, so it answers while the phone is in your pocket.
- **iPhone:** the same tools over **Streamable HTTP** (`POST /mcp`) on the app's TLS server, with a
  bearer token from Settings → Local API.
- No account. No analytics. No API keys. Nothing is uploaded anywhere.

Requires Healthcove **Pro** (one-time purchase, 7-day free trial). macOS 14+ / iOS 17+.

## Connect (Mac)

Open Healthcove for Mac → **Settings → AI Assistants** and copy the snippet for your client, or:

**Claude Code**
```sh
claude mcp add healthcove -- "/Applications/HealthAppTransfer.app/Contents/MacOS/healthcove-mcp"
```

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`) and
**Cursor** (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "healthcove": {
      "command": "/Applications/HealthAppTransfer.app/Contents/MacOS/healthcove-mcp"
    }
  }
}
```

The Mac serves whatever has been synced from the iPhone (Settings → Sync). "Test connection" in
the AI Assistants screen confirms the helper launches and how many data types it can serve.

## Connect (iPhone)

Healthcove → **Settings → Local API** → turn on **LAN Sharing** → create a token → copy the **MCP URL**
(`https://<iphone-ip>:<port>/mcp`) and trust the certificate as the screen describes. Clients that
speak Streamable HTTP connect directly; stdio-only clients use `mcp-remote` with the shown config.
The iPhone server runs while the app is in the foreground — the Mac helper is the always-on path.

## Tools

| Tool | What it returns |
|---|---|
| `get_status` | App version, the unit system values are reported in, current time, number of types with data. Call first. |
| `list_types` | Every health type with data: id, display name, category, unit, earliest and latest sample dates. |
| `get_samples` | Raw samples for one type in a date range, newest first, paginated. Each sample carries its unit; percent types are 0–100. |
| `get_aggregates` | Hourly / daily / weekly statistics for a numeric type: sums for cumulative types (steps, energy), avg/min/max for measured ones (heart rate, weight). |
| `get_summary` | Overview of every numeric type in a range: days with data, average, min, max, latest, totals — each with its unit. Start here for open questions. |
| `get_workouts` | Workouts in a range: activity, start, end, duration (min), energy (kcal), distance with unit. |
| `get_sleep` | Sleep segments with stage (inBed, awake, asleepCore, asleepDeep, asleepREM, asleepUnspecified) and per-stage totals. |
| `compare_periods` | Daily average of a type in period A vs period B: both averages, absolute and percent change. |
| `correlate` | Pearson correlation between the daily values of two types, with optional `lag_days`. |

Dates are ISO-8601. Units follow the app's Metric/Imperial setting and are included in every
response so a model cannot misread a bare number. 182 Apple Health data types are supported.

## Example prompts

- "Using Healthcove, how did my resting heart rate this month compare with last month?"
- "Correlate my sleep duration with next-day HRV over the last 90 days."
- "Summarize my workouts in September: count, total minutes, average energy."
- "Which of my health types have data older than 2020?"

## Privacy

Healthcove reads Health data on-device only. The MCP server listens on stdio (Mac) or on your own
Wi-Fi with TLS and a bearer token (iPhone). There is no Healthcove backend; the assistant you use
is the only other party, and only if you connect one. App Store privacy label: **Data Not Collected**.

## Support

- Guide: https://timetapapp.com/healthcove-ai/
- Support & FAQ: https://timetapapp.com/healthcove-support/
- Privacy policy: https://timetapapp.com/healthcove-privacy-policy/
- Issues with this documentation: open an issue here.

*Healthcove is an independent app and is not affiliated with Apple, Anthropic, Anysphere or any
AI vendor. Apple Health is a trademark of Apple Inc.*
