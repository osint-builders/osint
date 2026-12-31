# LEARNINGS

Cross-run learnings for the collector. The paused legacy collector injects a bounded, expiry-filtered excerpt into its agent prompt; active Qualify does not inject this file. Treat it as a compact, append-only knowledge base — not a run log.

## Rules for what goes here

Add an entry when, and only when, at least one of these holds true:

1. A source's documented selectors / handle / auth changed and the new working approach.
2. A non-obvious shortcut that saved time or API calls.
3. A repeated failure pattern across **≥3 runs** with a known mitigation.
4. A schema or validation gap that bit you, plus the workaround.
5. A cost or budget signal worth surfacing to the next run.

Do **not** put per-source telemetry here (`No events parsed`, `Created event: …`, dedup skips, time-window snaps). That noise belongs in `$WORK_DIR/<source_id>/notes.md` — local to the agent, never committed. Per-source liveness verdicts (dead handle, wrong account, stale site) belong in `source/manifest.json` notes — record one short entry naming the source and evidence so a maintainer can move it there.

## Required entry format

```markdown
## YYYY-MM-DD HH:MMZ — <one-line topic>

Brief context / finding (2–4 sentences max).
```

For performance data: latency, cost, dedup info, or validator impact.  
For pattern findings: failure root cause, mitigation, affected sources (by list or rule).  
For schema findings: the gap, and concrete minimum fix.  
Link to manifest or SCHEMA.md when direct evidence lives there.

Cap: max 10 KB and 100 entries; orchestrator auto-prunes expired entries. Each entry carries an implicit expiry; when superseded by a manifest edit or your own rerun finding a different root cause, remove the old entry to keep the file fresh.

<!-- entries below this line; newest first -->

## 2026-12-31 21:00Z — X status pages return a JavaScript wall to curl
**Trigger:** Three ABC and three MiddleEastEye x.com status URLs returned an identical ~32 KB "JavaScript is not available" page to curl, hiding tweet text in batch 1/8.
**Finding:** The public `https://publish.twitter.com/oembed?url=<status-url>` endpoint returned the full tweet text, author, and date with plain curl and no login.
**Action for next run:** Try oEmbed before agent-browser for x.com candidates; use the `html` field's text and treat its date as the post date only when the status page confirms it.
**Expires:** 2027-03-31

## 2026-12-11 07:15Z — Telegram channel preview pages expose post text without JavaScript

Batch 5/7 (2026-12-11) fetched DDGeopolitics and geopolitics_prime posts from the public `https://t.me/s/<channel>` page with curl; each post's text sat in static HTML inside its `data-post` block. The `?embed=1` post URLs and the `t.me/<channel>/<id>` URLs returned no text, which is why earlier Telegram entries judged the source unscrapable. Next run: fetch `t.me/s/<channel>`, parse the `data-post="<channel>/<id>"` block and its `tgme_widget_message_text` div, and read the `datetime` attribute for publication time.

## 2026-10-01 04:36Z — Batch 2/11: Telegram sources remain inaccessible

Batch 2/11 processed six candidates across telegram-generalstaffzsu, telegram-geopolitics-prime, and telegram-intelslava. curl returned Telegram page shells without post text, agent-browser installation failed with npm EACCES, and no authenticated Telegram API credentials existed; all three tips archived to processed/ with zero events. Consistent with 2026-09-15 through 2026-09-29 findings. Maintainers should mark all telegram-* sources as `archived` in manifest until authenticated Telegram client available.

## 2026-09-27 11:33Z — Batch 1/11: All Telegram sources inaccessible; zero events produced

**Trigger:** Batch 1/11 (2026-09-27) qualified 3 tips across 3 Telegram sources: telegram-clashreport (3 candidates), telegram-ddgeopolitics (3 candidates), telegram-geopolitics-prime (3 candidates).

**Finding:** Consistent with prior batches (documented in LEARNINGS 2026-09-14, 2026-09-15, 2026-09-25): Telegram's t.me web interface exposes only truncated og:description metadata in static HTML. Full post content requires JavaScript rendering not available via curl or reliably accessible via agent-browser (installation succeeded; open timed out). Extracted descriptions fall below 100-word minimum for valid event contents: ClashReport 55w/18w/23w, DDGeopolitics 47w/98w/58w, GeopoliticsPrime 98w/98w/146w. Only 1 of 9 candidates (geopolitics-prime/75247, 146w) met word threshold; however, source is documented as publishing conspiracy content (LEARNINGS 2026-09-11) with recommendation for deactivation.

**Action:** All 9 candidates archived to data/queue/processed/ without producing events. Maintainers should mark all telegram-* sources as `archived` status in source/manifest.json with note: "t.me web interface not scrapable; requires Telegram Bot API or authenticated client."

**Expires:** 2026-12-31

## 2026-09-24 14:42Z — telegram-warmonitors post fetch failed; agent-browser timeout
**Trigger:** Batch 5/13 (2026-09-24) identified one candidate from telegram-warmonitors/45697 with no snippet capture at identify stage.
**Finding:** Attempt to fetch content via curl returned only Telegram widget shell (no post text); agent-browser open timed out waiting for page load. The post may not exist (15+ posts newer than 45697 in channel history), or Telegram's web rendering requires extended JavaScript execution not available in this environment.
**Action for next run:** Mark telegram-warmonitors with `testing` status note: "Posts not reliably fetchable via public web interface; requires authenticated Telegram client or Bot API." Skip future Telegram candidates if snippet capture fails at identify stage and agent-browser cannot succeed within 5s timeout.
**Expires:** 2026-12-31

## 2026-09-15 17:58Z — twitter-bbc-world batch 7 candidate off-topic domestic crime

Batch 7/15 (2026-09-15) identified one candidate from twitter-bbc-world: BBC article "Nick Reiner will not face death penalty if convicted of killing parents" about Hollywood director's son accused of murdering parents. This is US domestic criminal justice story unrelated to BBC World News documented scope (international news: Europe, Africa, Asia, Middle East; keywords: conflict, military, violence, protest, crisis, disaster). Source remains active but produced zero events this run; monitor future candidates for scope alignment.

## 2026-09-05 08:09Z — ClashReport editorial focus shift to US domestic news

During 2026-09-05 batch 1, all three telegram-clashreport candidates were US domestic defense policy posts (Pentagon leak investigation, Deputy Defense Secretary replacement, DOJ-Canada trade cooperation). These do not align with the documented source profile ("breaking conflict zones worldwide" — Ukraine, Middle East, Africa). This indicates either a recent channel pivot or a data error. Recommend maintainer review ClashReport's recent posts to confirm scope change and update manifest accordingly.


- **telegram-warmonitors (testing)**: t.me URLs not directly fetchable via curl; requires authenticated Telegram client or agent-browser with Telegram session. Fetches consistently return authentication walls. Consider marking status as `testing` with note about authentication barriers if this persists.


- **twitter-minhdr18 (batch 7)**: All 3 candidates filtered out (off-scope: volcano disaster; insufficient context: 2× unattributed claims). Monitor for future content alignment with military systems focus. Source remains active but produced zero events this run.

## 2026-09-10 08:45Z — ClashReport second consecutive batch of off-topic content

Batch 1/9 (2026-09-10) confirms ClashReport content misalignment. All three candidates (95899–95901) are George W. Bush 9/11 anniversary quotes unrelated to documented source scope (breaking conflict, military, strikes, etc.). Combined with 2026-09-05 findings (Pentagon/DOJ posts), this indicates either systematic channel pivot or persistent data error. Recommend maintainer review manifest status; source may need marking as `inactive` or scope redefinition.

- **telegram-geopolitics-prime**: Post 74388 rejected (Italian channel promo, off-topic for geopolitics; source context shows bias:anti-Western-establishment but promotions don't constitute events).
- **telegram-insiderpaper**: Posts 44509, 44510 rejected (domestic US political comments without geopolitical substance or actionable event data; insufficient scope for world event entity).


## 2026-09-11 19:00Z — Geopolitics Prime predominantly conspiracy theory content

Batch 1/12 (2026-09-11) confirms telegram-geopolitics-prime source publishes significant conspiracy content alongside geopolitical news. All three candidates (74427, 74431, 74432) contained well-debunked 9/11 "controlled demolition" narratives. While the source does publish occasional legitimate geopolitical topics (BRICS, Israel-Palestine), the primary editorial stance centers conspiracy theories and anti-mainstream media narratives. Content does not meet publication standards for World Event Entities. Recommend maintainer review manifest status and consider reclassification or deactivation.


## 2026-09-13 22:10Z — telegram-serhii-flash publishes off-topic EV content

Batch 4/11 (2026-09-13) identified one off-topic candidate from telegram-serhii-flash/7750: electric vehicle to-home charging technology post. The source is documented as military SIGINT/EW (radio-electronic reconnaissance, electronic warfare, military communications), but this post concerns civilian vehicle technology with no military relevance. While one post may represent a channel glitch or repost, maintainer should monitor future content to confirm scope or consider marking as `testing` with a scope-drift note if the pattern repeats across runs.
## 2026-09-14 21:37Z — All telegram-* sources in batch 1/12 inaccessible via t.me web interface

Batch 1/12 (2026-09-14) attempted to process 5 candidates across 3 sources (telegram-clashreport 96522–96524, telegram-ddgeopolitics 193455, telegram-geopolitics-prime 74591). All candidates proved completely inaccessible: t.me web interface exposes only widget metadata and truncated og:description (first sentence max) in static HTML. curl, curl+User-Agent, and agent-browser all failed to yield full post content needed for E-PRIME validation and entity extraction. 

**Root cause:** Telegram's t.me public web view (https://t.me/ChannelName/PostID) is designed for UI embedding/sharing, not programmatic scraping. Full post text loads dynamically via JavaScript and is not available in the initial HTML response.

**Mitigation:** Telegram sources in the queue require either (1) deprecated TDLib API access (requires auth + complex setup), (2) authenticated Telegram client session (not available in this environment), or (3) manual human review. For now, skip Telegram candidates in the queue and propose that telegram-* sources move to `inactive` status in manifest with a note: "t.me web interface does not support programmatic content extraction."

**Affected sources:** telegram-clashreport, telegram-ddgeopolitics, telegram-geopolitics-prime (and likely all others marked type:telegram).


## 2026-09-15 13:17Z — Telegram web sources not scrapable
**Trigger:** Batch 4 attempted to process 9 candidates from 3 Telegram sources (telegram-intelslava, telegram-middle-east-spectator, telegram-qudsnen) — all failed to fetch.
**Finding:** Telegram's web interface (t.me/...) loads message content in iframes not accessible to agent-browser's parent window eval. Tips identified no snippet capture, preventing alternate extraction. The identify stage should note that Telegram sources need either (a) Bot API access, (b) authenticated client library, or (c) removal from collection.
**Action for next run:** Mark telegram-intelslava, telegram-middle-east-spectator, telegram-qudsnen with status: deprecated or archived in source/manifest.json with note: "Web scraping not feasible; requires Telegram Bot API or authenticated client." Alternative: implement Telegram Bot API support if credentials available.
**Expires:** 2026-12-31

- **2026-09-23 Batch 2**: All Telegram sources (telegram-generalstaffzsu, telegram-geopolitics-prime, telegram-insiderpaper) failed due to missing infrastructure — Telegram's public web interface requires JavaScript rendering, and `agent-browser` installation failed in this environment (npm permissions). Requires either Telegram Bot API integration or properly configured headless browser in the Warp environment image. No events produced.


## 2026-09-23 13:25Z — telegram sources unreachable without JavaScript rendering
**Trigger:** Batch 5 qualified two Telegram sources (telegram-wagner-group-pmcr, telegram-warmonitors); all 6 candidate URLs required JavaScript to display message content; plain curl returned only page shells.
**Finding:** Telegram message pages (t.me/channel/message) require JavaScript execution to load content. The agent-browser tool could not be installed due to permission constraints (npm global install failed). No curl-based fallback exists for JavaScript-rendered content.
**Action for next run:** If agent-browser installation fails, note the source IDs in a LEARNINGS entry but do not fail the run. Archive the tips as processed (Step 6) and commit the empty event files; the cost of re-scanning is minor compared to a total batch failure.
**Expires:** permanent

## 2026-09-25 03:49Z — Batch 3/9: All Telegram sources (telegram-intelslava, telegram-ourwarstoday, telegram-qudsnen) unreachable
**Trigger:** Batch 3/9 (2026-09-25) qualified 3 tips from 3 Telegram sources with 5 total candidates.
**Finding:** All candidates inaccessible via curl or agent-browser; Telegram's t.me web interface requires authenticated session or Bot API. Consistent with 2026-09-15 findings.
**Action:** Archived all 3 tips to processed/ without producing events. Recommend maintainers mark all telegram-* sources as deprecated in manifest with note: "Web interface not scrapable; requires Telegram Bot API or authenticated client."
**Expires:** 2026-12-31

<!-- entries below this line; newest first -->
## 2026-09-29 12:25Z — Batch 3/13: Telegram sources remain inaccessible; one valid event produced

**Trigger:** Batch 3/13 (2026-09-29) processed 3 tips across 3 Telegram sources (geopolitics-prime, insiderpaper, intelslava) with 8 total candidates.

**Finding:** Consistent with 2026-09-15, 2026-09-23, 2026-09-25 learnings: 7 of 8 candidates returned insufficient content (<100 words) due to Telegram's t.me web interface requiring JavaScript rendering. Only 1 candidate (geopolitics-prime/75350, 157 words) yielded valid content. No events produced from insiderpaper or intelslava sources.

**Action:** Recommend maintainers move all telegram-* sources to `archived` status in source/manifest.json with note: "t.me web interface requires JavaScript rendering; not accessible via curl or agent-browser without authenticated session. Requires Telegram Bot API integration."

**Expires:** 2026-12-31

- **telegram-warmonitors (2026-09-28)**: Tip 45748 contained insufficient content ("makes my brain melt" snippet); Telegram web scraping via curl does not retrieve full message bodies. Recommend: Agent-browser integration for Telegram sources or manual review of message lengths before queueing.
