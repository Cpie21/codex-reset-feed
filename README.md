# codex-reset-feed

Public, zero-credential announcement feed bridging **Dot**'s hourly Tibo (`@thsottiaux`) bonus-reset monitor to **Atoll** on macOS.

- **Raw URL (read by Atoll every 5 min + on wake):**
  `https://raw.githubusercontent.com/Cpie21/codex-reset-feed/main/codex-reset.json`
- **Privacy:** Only public announcements from X/Twitter are stored here. Personal quota values and account credentials never leave macOS.

## Schema (`codex-reset.json`, `schemaVersion: 1`)

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-20T15:20:00Z",
  "checkedAt": "2026-12-20T15:20:00Z",
  "source": "x/@thsottiaux",
  "active": {
    "postId": "1900000000000000000",
    "postUrl": "https://x.com/thsottiaux/status/1900000000000000000",
    "author": "thsottiaux",
    "expectedResetAt": "2026-12-22T00:00:00Z",
    "timing": "by",
    "appliesTo": ["plus", "pro"],
    "quotaScope": "weekly",
    "status": "announced",
    "announcedAt": "2026-12-21T16:00:00Z",
    "summary": "Tibo announced Codex weekly usage reset for Plus/Pro by 01:00 CET"
  },
  "lastAnnouncement": null
}
```

### Field Reference
| Field | Values / Format | Notes |
| --- | --- | --- |
| `active` | Object or `null` | Set to `null` when no upcoming bonus reset is announced. |
| `postId` | String | Unique X status ID (used by Atoll to track per-announcement reset confirmation). |
| `postUrl` | String (URL) | Direct link to the original public X post. |
| `expectedResetAt` | ISO-8601 UTC string | Expected reset timestamp in UTC (e.g. `2026-12-20T00:00:00Z`). |
| `timing` | `"by"` or `"at"` | `"by"` = 最晚此时前重置; `"at"` = 准点重置. |
| `appliesTo` | `["plus"]`, `["plus","pro"]`, `["all"]`, `["pro"]`, ... | Atoll filters strictly against the user's ChatGPT tier (Plus by default). |
| `quotaScope` | `"weekly"` \| `"both"` \| `"session"` | Only `"weekly"` / `"both"` adjusts the 7-day pace window. |
| `status` | `"announced"` \| `"cancelled"` \| `"expired"` | Use `"announced"` for active upcoming resets. |
