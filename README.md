# Seoulpin — Free Seoul Booking Concierge & Itinerary Checker (Remote MCP)

**Seoulpin** is a free (`₩0` for visitors), zero-signup remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for foreign travelers visiting Seoul, South Korea.

Connect any MCP-compatible AI assistant to check full Seoul trip itineraries live on Naver Map & CatchTable Global (up to 15 stops, free) and submit Korean-language reservation requests for Seoul restaurants, bars, hair/nail/head-spa/personal-color salons, and local classes — including venues that only accept Korean phone numbers, Naver Booking, Korean CatchTable, or KakaoTalk.

> **Non-medical scope:** Seoulpin never accepts bookings for clinics, hospitals, dermatology, plastic/cosmetic surgery, or any medical procedure. All medical requests are automatically rejected (`medical_blocked`).

## Live Endpoints

| Resource | URL |
|---|---|
| **Remote MCP Endpoint** (Streamable HTTP, JSON-RPC 2.0) | `https://seoulpin.com/mcp` |
| **MCP Discovery Metadata** | `https://seoulpin.com/.well-known/mcp.json` |
| **Claude Connectors Directory** | https://claude.ai/directory/seoulpin |
| **Web Form & WebMCP** (English / 日本語 / 繁體中文) | https://seoulpin.com/booking-help/ · https://seoulpin.com/ja/booking-help/ · https://seoulpin.com/zh-tw/booking-help/ |
| **Free Itinerary Checker** (up to 15 stops) | https://seoulpin.com/itinerary-check/ |
| **LINE Concierge** | https://seoulpin.com/line |
| **Privacy Policy** | https://seoulpin.com/privacy/#booking-help |
| **Terms** | https://seoulpin.com/terms/ |
| **Support** | `editor@seoulpin.com` |

- **Authentication:** None (`🔓` open, zero account or sign-up). Booking submissions require a 48-hour HMAC-signed 1-tap email confirmation from the visitor before our Seoul editors make the Korean reservation.
- **Cost to visitors:** Always `₩0` (free).
- **Reply time:** Within 6 hours (Korea Standard Time, KST) after confirmation.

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

### Claude.ai / ChatGPT
- **Claude:** Add **Seoulpin** directly from the [Claude Connectors Directory](https://claude.ai/directory/seoulpin), or add `https://seoulpin.com/mcp` under **Settings → Connectors**.
- **ChatGPT:** Add `https://seoulpin.com/mcp` as a Custom Connector (ChatGPT App Directory listing pending review).

## Tools

| Tool | Read-Only | What it does |
|---|---|---|
| `check_seoul_itinerary` | Yes | Checks a Seoul itinerary (1 to 15 stops, free) live against Naver Map and CatchTable Global: regular closed days, opening hours, break times, last orders, listed temporary closures, real foreigner booking path, straight-line distance between stops, and 1-click prefilled Seoulpin booking links. |
| `check_booking_path` | Yes | Checks a single Seoul restaurant, bar, salon, spa, class, or day plan: verifies non-medical eligibility, flags 30-day KST booking open windows, checks live Naver Place & CatchTable Global channels, and returns a 1-click prefilled `booking_prefill_url`. |
| `request_seoul_booking` | No | Submits a free (`₩0`), zero-signup Korean booking request (single place or multi-stop plan). Emails the visitor a 1-tap confirmation link (valid 48 hours) and returns a `tracking_id` (`spb_...`). |
| `get_booking_status` | Yes | Checks booking status and fetches the private Mobile Booking Pass (`/b/<id>`, with Korean phrase for staff, Korean taxi address, Naver Map link, `.ics` calendar file, and 1-tap change/cancel). Requires both `tracking_id` and the matching requester email. |

## Example Prompts

- **English:** *"Check my Seoul itinerary for Saturday: 12:00 Woo Lae Oak, 15:00 personal color analysis in Hongdae, 19:00 Korean BBQ in Seongsu — flag closures and show which spots need Korean booking help."*
- **English:** *"Can I book a dinner table for 6 in Myeongdong next Friday at 7pm without a Korean phone number?"*
- **日本語:** *「来週の土曜日にソウルで3軒回る予定があります。営業時間や定休日、日本語・英語で予約できるかをチェックして、韓国語予約が必要な店だけ無料でお願いしたいです。」*
- **繁體中文:** *「幫我檢查這份首爾3天行程裡每家店的公休日、午休時間跟外國人訂位方式，只收韓國電話或NAVER預約的餐廳幫我免費代訂。」*

## Privacy & Safety

- No account, password, or OAuth login required.
- Booking requests are only forwarded to Seoulpin editors after the visitor clicks their 48-hour signed confirmation email.
- `get_booking_status` verifies both `tracking_id` and requester email (via server-side HMAC tag) before returning any booking details or Mobile Booking Pass URL.
- Booking passes contain no stored visitor email or phone number and expire automatically 90 days after the visit.

## About Seoulpin

[Seoulpin](https://seoulpin.com) is an independent Seoul travel guide and free Korean-language booking concierge operated by SYNTER in Seoul, South Korea.
