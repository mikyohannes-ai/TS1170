# TS 1170.5 Hazard Tool – status file

`TS1170-5_Hazard_Tool.exe` reads **`status.json`** from this repository every time it starts. It runs only if all of the following hold:

| Field | Meaning |
|---|---|
| `enabled` | **Required.** `true` lets the tool run; `false` stops every copy at its next start (the kill switch). |
| `valid_until` | Optional, `YYYY-MM-DD`. The tool runs up to the end of this day, NZ time, judged on internet time rather than the PC clock. Remove the field for no end date. |
| `min_version` | Optional, e.g. `2.8.0`. Older versions are blocked with an "update required" message. |
| `message` | Optional. Shown on the blocked screen, or as a notice inside the tool while it runs. Set it to `""` for none. |
| `app` | Optional. It must be `ts1170-5-hazard-tool` if present, which guards against pointing the exe at the wrong file. |

To make a change, edit the file on github.com (pencil icon, then **Commit changes**). It takes effect at each PC's next start, usually within about 5 minutes because GitHub caches raw files.

If the file is missing, not valid JSON, or can't be downloaded, **the tool does not start**. Users see a Retry button. Check that the JSON is valid before committing; github.com flags syntax errors in `.json` files.
