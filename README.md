# Seoulpin — Free Seoul Guide, Itinerary Checker & Korean Booking Concierge (Remote MCP v2.0)

**Seoulpin** is a free (`₩0` for visitors), zero-signup remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for foreign travelers visiting Seoul, South Korea.

Connect any MCP-compatible AI assistant to discover verified Seoul restaurants, cafes, K-beauty studios, and guides (`search_seoul_spots`), find open/late-night/Sunday Seoul pharmacies (`find_open_pharmacy`), check full Seoul trip itineraries live on Naver Map & CatchTable Global up to 15 stops (`check_seoul_itinerary`), and submit Korean-language reservation requests for restaurants, salons, dermatology/skin clinics, classes, and multi-day plans (`request_seoul_booking`) — including venues that only accept Korean phone numbers, Naver Booking, Korean CatchTable, or KakaoTalk.

## Live Endpoints & Directories

| Resource | URL |
|---|---|
| **Remote MCP Endpoint** (Streamable HTTP, JSON-RPC 2.0) | `https://seoulpin.com/mcp` |
| **MCP Discovery Metadata** | `https://seoulpin.com/.well-known/mcp.json` |
| **ChatGPT App Directory** | https://chatgpt.com/plugins/plugin_asdk_app_6b059338ec8c8191963e454f2bff6505 |
| **Claude Connectors Directory** | https://claude.ai/directory/seoulpin |
| **Glama MCP Directory** | https://glama.ai/mcp/connectors/com.seoulpin/seoulpin-seoul-booking-concierge |
| **Web Form & WebMCP** (English / 日本語 / 繁體中文) | https://seoulpin.com/booking-help/ · https://seoulpin.com/ja/booking-help/ · https://seoulpin.com/zh-tw/booking-help/ |
| **Free Itinerary Checker** (up to 15 stops) | https://seoulpin.com/itinerary-check/ |
| **LINE Concierge** | https://seoulpin.com/line |
| **Privacy Policy** | https://seoulpin.com/privacy/#booking-help |
| **Terms** | https://seoulpin.com/terms/ |
| **Support** | `editor@seoulpin.com` |

- **Authentication:** None (`🔓` open, zero account or sign-up). Confirm via 1-tap LINE (zero email-inbox friction) or a 48-hour signed 1-tap email link.
- **Cost to visitors:** Always `₩0` (free), exact Korean local prices.
- **Instant feedback & reply:** Immediate Live Request Page (`/b/<id>`) with live venue-hours contact timing; human confirmation within 6 hours KST.

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http seoulpin https://seoulpin.com/mcp
```

### Cursor / VS Code / Generic `mcp.json`
```json
{
  "mcpServers": {
    "seoulpin": {
      "url": "https://seoulpin.com/mcp"
    }
  }
}
```

### ChatGPT / Claude.ai
- **ChatGPT:** Open **Seoulpin** directly from the [ChatGPT App Directory](https://chatgpt.com/plugins/plugin_asdk_app_6b059338ec8c8191963e454f2bff6505), or connect `https://seoulpin.com/mcp`.
- **Claude:** Add **Seoulpin** directly from the [Claude Connectors Directory](https://claude.ai/directory/seoulpin), or add `https://seoulpin.com/mcp` under **Settings → Connectors**.

## Tools (6)

| Tool | Read-Only | What it does |
|---|---|---|
| `search_seoul_spots` | Yes | Searches Seoulpin's independent Editor's Map, field-tested guides (including Seoul Digital Nomad 100), and verified K-beauty studios with checked dates, Naver Map links, and 1-click booking links (plus clinic concierge guidance without paid rankings). |
| `find_open_pharmacy` | Yes | Finds open, late-night (after 10pm), Sunday, and holiday pharmacies in Seoul using factual National Medical Center opening hours (separate from clinics and medication advice). |
| `check_seoul_itinerary` | Yes | Checks a Seoul itinerary (1 to 15 stops, free) live against Naver Map and CatchTable Global: closed days, opening hours, break times, last orders, real foreigner booking paths, distances, and 1-click booking links. |
| `check_booking_path` | Yes | Checks a single Seoul restaurant, bar, salon, clinic, class, or day plan: flags 30-day KST booking open windows, checks live Naver Place & CatchTable Global channels, and returns a 1-click `booking_prefill_url`. |
| `request_seoul_booking` | No | Submits a free (`₩0`), zero-signup Korean booking request (restaurants, beauty salons, dermatology/skin clinics `kind="clinic"`, classes, or multi-stop plans). Immediately returns a Live Request Page (`/b/<id>`) with live venue-hours contact timing and supports 1-tap LINE (`reply="line"`, email optional) or 1-tap email confirmation. |
| `get_booking_status` | Yes | Checks booking status and fetches the private Mobile Booking Pass (`/b/<id>`, with Korean phrase for staff, Korean taxi address, Naver Map link, `.ics` calendar file, and 1-tap change/cancel). Requires `tracking_id` and matching requester email. |

## Example Prompts

- **English:** *"Recommend verified personal color studios and local Korean BBQ spots in Hongdae or Seongsu, check their live hours, and help me book in Korean."*
- **English:** *"Which pharmacies are open right now on Sunday night near Myeongdong?"*
- **English:** *"Help me book a Gangnam dermatology clinic for a skin booster next Thursday at 2pm without a Korean phone number."*
- **日本語:** *「来週の土曜日にソウルで3軒回る予定があります。営業時間や定休日、予約ルールをチェックして、韓国語予約が必要な店を無料でお願いしたいです。」*
- **繁體中文:** *「幫我查明洞或弘大週日晚上還開的藥局，另外幫我檢查這份首爾3天行程的公休日跟代訂方式。」*

## Privacy & Safety

- No account, password, or OAuth login required.
- Two-track verification: LINE 1-tap (LINE account verification, no email inbox needed) or 48-hour signed email link (prevents third-party email impersonation).
- `get_booking_status` verifies both `tracking_id` and requester email (via server-side HMAC tag) before returning booking details.
- Booking passes contain no stored visitor email or phone number and expire automatically 90 days after the visit.

## About Seoulpin

[Seoulpin](https://seoulpin.com) is an independent Seoul travel guide and free Korean-language booking concierge operated by SYNTER in Seoul, South Korea.
