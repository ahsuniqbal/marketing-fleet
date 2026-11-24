# Launch checklist — <NN> <campaign>

For the person launching. Agents prepared these files; **you** import, check, and publish.
Do not start until `approval/approval.md` shows client sign-off.

## Before importing

- [ ] Client sign-off recorded in `approval/approval.md` — name: · date:
- [ ] `tracking-check.md` verdict pass (or blockers accepted by: )
- [ ] Ad account, payment method, and Page / profile access confirmed

## Meta (Ads Manager)

- [ ] Create every audience in `ads/plan.md` → *Audiences to create*, with the exact name (the
      import references them by name):
- [ ] Optimisation event (custom conversion) from the plan exists and is receiving events
- [ ] Upload every image and video listed in `ads/asset-map.md` to the ad account's media library
- [ ] Ads Manager → Import → `ads/meta-bulk-import.csv`
- [ ] Every campaign, ad set, and ad shows **Paused**
- [ ] Spot-check 3 ads in preview: creative, primary text, headline, URL with UTMs
- [ ] Budgets and schedule match `ads/plan.md`
- [ ] Pixel / dataset selected for conversion objectives

## TikTok (Ads Manager)

- [ ] Pixel / Events API connected and the optimisation event receiving events
- [ ] Spark Ads: authorisation code from the client for each post listed in the plan:
- [ ] Bulk import → `ads/tiktok-bulk-import.*`; upload the videos in `ads/asset-map.md`
- [ ] Every campaign, ad group, and ad off / paused
- [ ] Spot-check 3 ads in preview: video, ad text, CTA, URL with UTMs; music is commercial-safe
- [ ] Budgets meet TikTok minimums and match `ads/plan.md`

## YouTube — upload first

Google Ads serves YouTube ads from videos on the client's channel.

- [ ] Upload each render below to the client's YouTube channel as **Unlisted**:
- [ ] Record each video's URL in `ads/asset-map.md` (and the Ads Editor CSV video-ID column)

## Google Ads (Ads Editor)

- [ ] Get recent changes → Import → `ads/google-ads-editor.csv`
- [ ] Review the import summary: no errors, warnings read
- [ ] Every campaign Paused; budgets, keywords, negatives match the plan
- [ ] YouTube campaigns: each ad shows the right video; skippable ads show the brand before 5 s
- [ ] Post changes

## Go live

- [ ] Un-pause in this order:
- [ ] Record launch in `approval/approval.md` — date, who, platforms, anything changed from the pack
- [ ] 24 hours later: delivery started, no disapprovals, spend pacing as planned
- [ ] Retargeting ad sets stay paused until their pool reaches the plan's minimum size
- [ ] No pausing, budget moves, or edits inside a running A/B test until its end date

## If something is rejected

Note the ad and the platform's reason in `approval/approval.md` and send it back to
`performance-marketer` / `copywriter` — do not edit creative inside the platform.
