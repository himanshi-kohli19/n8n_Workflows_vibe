# n8n Cloud Meta Ads Campaign Queue

This workspace contains an importable n8n workflow for a Google Sheets-backed Meta Ads approval queue.

The workflow runs daily at 9:00 AM IST, drafts one paused Meta Sales campaign for each `NEW` sheet row, writes the Meta IDs back to Google Sheets, and publishes only rows marked `APPROVED`.

## Files

- `workflows/meta-ads-campaign-queue.json` - import this into n8n Cloud.
- `templates/campaign_queue_template.csv` - copy the header row into a Google Sheet tab named `campaign_queue`.

## What the Workflow Does

Statuses drive the queue:

- `NEW`: validate the row, create paused campaign/ad set/creative/ad, then write IDs and set `DRAFTED`.
- `DRAFTED`: ignored until a human reviews it.
- `APPROVED`: activate campaign, ad set, and ad, then set `PUBLISHED`.
- `PUBLISHED`: ignored.
- `ERROR`: ignored until you fix the row and set it back to `NEW` or `APPROVED`.

The workflow is designed for n8n Cloud. Queue mode is handled by n8n Cloud itself; the workflow avoids filesystem storage and uses row status plus Meta IDs to avoid duplicate campaign creation.

## Google Sheet Setup

Create a Google Sheet with a tab named exactly:

```text
campaign_queue
```

Add these columns:

```text
queue_id,status,campaign_name,ad_account_id,page_id,pixel_id,conversion_event,destination_url,creative_asset_url,primary_text,headline,description,cta,target_countries,age_min,age_max,daily_budget,currency,start_date,end_date,meta_campaign_id,meta_adset_id,meta_creative_id,meta_ad_id,draft_payload,published_at,last_run_at,last_error
```

Important field notes:

- `queue_id` must be unique and stable. The workflow uses it to update the correct row.
- `ad_account_id` should be the numeric ID only, without `act_`.
- `target_countries` is comma-separated ISO country codes, for example `IN` or `US,CA`.
- `daily_budget` is in major currency units. The workflow converts it to minor units for Meta, so `500` becomes `50000`.
- `start_date` and `end_date` should be ISO-like timestamps, for example `2026-05-20T09:00:00+05:30`.
- `conversion_event` should match Meta's expected event enum for your pixel, for example `PURCHASE` or `LEAD`.
- `cta` should be a Meta call-to-action type such as `SHOP_NOW`, `LEARN_MORE`, `SIGN_UP`, or `CONTACT_US`.

## n8n Cloud Setup

1. Import `workflows/meta-ads-campaign-queue.json` into n8n.
2. Open the workflow settings and confirm the timezone is `Asia/Kolkata`.
3. Connect every Google Sheets node to your Google Sheets credential.
4. Open each Google Sheets node, select your document/tab if n8n asks, and refresh the column mapping. Keep `queue_id` as the matching column for update nodes.
5. Create these n8n variables:

```text
GOOGLE_SHEET_ID
META_ACCESS_TOKEN
META_GRAPH_API_VERSION
```

Recommended `META_GRAPH_API_VERSION`:

```text
v25.0
```

If your n8n plan does not support variables, replace these expressions directly in the workflow nodes:

- `{{$vars.GOOGLE_SHEET_ID}}`
- `{{$vars.META_ACCESS_TOKEN}}`
- `{{$vars.META_GRAPH_API_VERSION}}`

## Meta Requirements

Your Meta access token must be allowed to manage ads for the target ad account and page. At minimum, expect to need permissions such as:

- `ads_management`
- access to the ad account
- access to the Facebook Page used in `page_id`
- access to the Pixel used in `pixel_id`

The first version assumes standard Sales campaigns only. Do not use it for credit, employment, housing, politics, elections, or social issue ads without adding Meta special ad category handling first.

## Human Review Flow

1. Add a row with `status` set to `NEW`.
2. Let the workflow run, or run it manually in n8n.
3. Confirm the row becomes `DRAFTED`.
4. Review the paused objects in Meta Ads Manager.
5. Change `status` to `APPROVED`.
6. On the next daily run, the workflow activates the campaign, ad set, and ad, then sets the row to `PUBLISHED`.

## Acceptance Test Checklist

- A valid `NEW` row becomes `DRAFTED`.
- The row gets `meta_campaign_id`, `meta_adset_id`, `meta_creative_id`, and `meta_ad_id`.
- Running the workflow again does not duplicate a `DRAFTED` row.
- An `APPROVED` row with all Meta IDs becomes `PUBLISHED`.
- A malformed row becomes `ERROR` with a useful `last_error`.

## Operational Notes

- Keep Meta objects paused until review. This workflow creates drafts in `PAUSED` status.
- If a Meta call succeeds but a later call fails, the row becomes `ERROR` and keeps any IDs already written in execution data. Check Meta Ads Manager before retrying.
- To retry a failed draft after fixing the issue, clear partial Meta ID columns if you want a fresh draft, then set status back to `NEW`.
- To retry a failed publish after fixing the issue, keep the Meta IDs and set status back to `APPROVED`.
