# Frontend milestones

These are descriptions for manual setup in **pixsift/web**. Together they cover M3 in the [system plan](https://github.com/pixsift/pixsift/blob/main/docs/milestones.md). M3 is a coordination label. Create W1–W4 here. W2 and W3 can run in parallel after W1.

## W1 — Web foundation and mock client

Set up React, TypeScript, Vite and a typed client with local fixtures. Run the build and browser smoke test from a clean checkout without the backend.

**Day 1 · M1 handoff.** Document local startup, lock dependencies and verify a ready dataset and a failed request. Record the contract revision.

## W2 — Dataset explorer and inspection

Build upload, dataset counts, paginated browsing, filters, histogram inspection and selection across pages. Explain each tag and handle stale selections without changing the approved subset.

**Days 2–4 · FR01–FR05.** Verify a broken JPEG, empty results, threshold equality and exclusion of one silhouette. Complete the flow by keyboard.

## W3 — Processing and results

Build recipe preview, job tracking, cancellation, before-and-after comparison and CSV or image downloads. Handle invalid settings, late previews and partial results.

**Days 2–4 · FR06–FR10.** Exercise the flow with a fixed selection fixture. Confirm a delayed first preview cannot replace a newer one. Test metadata-only export.

## W4 — Live integration and release

Connect the HTTP and SSE adapter to a compatible platform build. Verify a complete review session, progress recovery and export, then publish a tagged web build with its API version.

**Days 5–7 · M5 and M6 handoff.** Requires W2, W3 and a working platform. Exercise direct upload, reconnect and partial failure with real services. Record demo results and setup instructions.
