# FGP-02: Deadline Feeds

## Contact Information
- **Email**: sotto9304@gmail.com
- **GitHub**: [@chenyiheng162-byte](https://github.com/chenyiheng162-byte) (preferred; I do not use Telegram for this project)

## Summary
Calendar, Atom and JSON feeds of open veto windows and position expiries, each deadline read back from the contract. The first version is finished and running: https://chenyiheng162-byte.github.io/zchf-deadlines/. This proposal asks for CHF 600: for the finished version, for a daily on-chain search that would catch a proposal the API misses, and for maintenance until 31 July 2027.

## Motivation
Frankencoin governance works by veto, so a proposal nobody notices in time passes. From 24 December 2025 to 24 December 2026 the API lists 57 proposals: 43 original positions, 11 minters and 3 lead rate changes. The shortest window for a position was 3 days.

Two tools already help. The Telegram bot announces proposals when they appear and warns before positions expire, and the app exports your own expiries as a one-time calendar file. Three things are missing:

- a calendar you subscribe to once and that updates itself;
- a reminder before a veto window closes, not only when it opens;
- a channel that does not need a Telegram account.

## Benefit to the Frankencoin Ecosystem
- FCS and FPS holders see every open window in the calendar they already use.
- Borrowers get expiry dates that follow the chain. Example: six LsETH positions with about 2.1M ZCHF minted expire together on 31 January 2027.
- Frontends, wallets and bots can read `deadlines.json` instead of combining several API endpoints.
- Each deadline is compared with the contract, so an indexing error becomes visible.

## Specification
### Project Overview
- **Category**: Monitoring
- **Team Members**: chenyiheng162-byte, one person, pseudonymous. The GitHub account dates from July 2026, so the track record is short. Merged work: [ergodocs #843](https://github.com/ergoplatform/ergodocs/pull/843), [chain-love #6906](https://github.com/Chain-Love/chain-love/pull/6906).
- **Project Description**: A small Node script with no dependencies. A GitHub Action runs it every three hours and publishes static files. There is no server, no key and no user data.
- **Technical Approach**: The script reads the public Frankencoin API, then reads each deadline from the contract through a public RPC (`minters(address)`, `start()`, `expiration()`, `nextChange()`, `nextRatePPM()`). If a source fails, the build stops and the last good version stays online.
- **Expected Outcome**: Every proposal the API lists appears in the feeds within a few hours, and from Milestone 2 on a missing one is flagged within a day. On 24 December 2026 all 39 events matched the contracts, including the open "VCHF Bridge 2027" minter window on Base, which closes on 4 January 2027.

**Known limit today:** proposals are found through the API. One the API misses is missing in the feeds as well.

To see how much this matters, I compared the API with the contract events (`node bin/replay.mjs`, run on 24 December 2026):

- Ethereum, past 365 days: 43 original positions, 4 minters and 3 rate proposals;
- Gnosis, Polygon, Sonic and Arbitrum, full history: 3 minters each.

The API had missed none of them. Milestone 2 is therefore a safety net, not the repair of a known fault. Base, Optimism and Avalanche were not replayed, because I found no keyless RPC that serves their old logs in a reasonable number of requests. A daily search only needs recent blocks, which public RPCs do serve.

## Milestones & Deliverables

| Milestone | Deliverable | Estimated Completion |
|-----------|------------|----------------------|
| 1 | Public feeds, page, tests, replay script and source code (MIT) | Done |
| 2 | A daily search of the last three days of contract events (`MinterApplied`, `PositionOpened`, `RateProposed`) on Ethereum and the seven other chains. Any proposal the API does not list is added to the feeds and flagged. If a chain cannot be searched, the page says so | 2027-01-31 |
| 3 | Maintenance until the end of July: fixes for API or contract changes, and keeping the schedule running | 2027-07-31 |

## Funding Request
- **Total Grant Amount Requested**: 600 CHF, payable in ZCHF
- **Funding Breakdown**: development only; hosting is free.
  - 250 CHF for Milestone 1, on approval
  - 200 CHF for Milestone 2, on delivery
  - 150 CHF for Milestone 3, at the end

A different split, or payment only after delivery, is fine.

## Risks & Challenges
- **Calendar apps refresh slowly and often ignore reminders in subscribed calendars.** The README says so, and the Atom feed adds a separate entry when a window is about to close.
- **Public RPCs can be unavailable.** Affected events are marked as unverified, never as confirmed.
- **GitHub pauses scheduled jobs after 60 days without repository activity.** Keeping them running is part of Milestone 3, and the page warns when it is more than a day old.
- **Someone may mistake the feeds for an official source.** The page and README say they are unofficial.

## Community & Engagement
- **How will you involve the Frankencoin community?** Bug reports and requests through GitHub issues.
- **Will your project be open-source?** Yes, MIT. You are welcome to host it yourselves or move it into the Frankencoin organisation.
- **How do you plan to maintain the project post-grant?** I commit to maintenance until 31 July 2027, not beyond. After that it can run unchanged in any fork, because it needs no server or key.

## Additional Information
- Source: https://github.com/chenyiheng162-byte/zchf-deadlines
- The code and this proposal were written with AI assistance (Claude).

## Submission Checklist
- [x] The proposal follows the FGP format.
- [x] The proposal is submitted as a PR to the Frankencoin Grants repository.
- [x] The project aligns with the Frankencoin ecosystem goals.

---
**Disclaimer**: The Frankencoin Association reserves the right to review, request modifications, or reject any proposal at its discretion.


# Grant Decision & Results
(To be filled by Frankencoin Association Members)

## Date of Decision:
[YYYY-MM-DD]

## Status:
[Granted/Denied/Postponed]

## Amount Granted:
[Amount in CHF]

## Payment Schedule:
[Describe the payment plan]

## Comments:
[Additional remarks]
