<!-- TRACKING: add/remove issue keys below (auto-refreshed below the marker) -->
- sgl-project/sglang#31424
- vllm-project/vllm#48489
- vllm-project/vllm#48485
- vllm-project/vllm#48504
<!-- END TRACKING CONFIG -->

<!-- AUTOGEN: everything below is regenerated on each run -->

# Tracking

_4 issues tracked. Refreshed 2027-01-01 13:22 UTC._

## sgl-project/sglang#31424  [Perf] Speed up HiCache host buffer allocation: use `MAP_PRIVATE` + `madvise` instead of `MAP_SHARED | MAP_POPULATE`

✅ Status: **closed** (`completed`) — <https://github.com/sgl-project/sglang/issues/31424>

- 2026-07-16 05:50 🆕 opened by @DellCurry — as `CONTRIBUTOR`
- 2026-08-27 14:28 🔗 cross-referenced by @alphabetc1 — PR [https://github.com/sgl-project/sglang/pull/36705](https://github.com/sgl-project/sglang/pull/36705) (closed)
- 2026-08-28 03:54 ✅ closed by @alphabetc1 — as `completed`
- 2026-08-28 03:56 💬 commented by @alphabetc1 — @DellCurry Thanks for the report! https://github.com/sgl-project/sglang/pull/36705 merged, and I've 

## vllm-project/vllm#48489  [Bug]: Deferred block-free path loses per-group eviction ordering for hybrid KV cache configs

✅ Status: **closed** (`not_planned`) — <https://github.com/vllm-project/vllm/issues/48489>

- 2026-07-13 11:55 🆕 opened by @muhammadfawaz1 — as `CONTRIBUTOR`
- 2026-07-13 11:55 🏷 labeled by @muhammadfawaz1 — `bug`
- 2026-07-13 21:00 💬 commented by @woosebastian — working on this
- 2026-07-13 21:20 🔗 cross-referenced by @woosebastian — PR [https://github.com/vllm-project/vllm/pull/48532](https://github.com/vllm-project/vllm/pull/48532) (open)
- 2026-10-12 02:03 💬 commented by @github-actions[bot] — This issue has been automatically marked as stale because it has not had any activity within 90 days
- 2026-11-12 01:36 💬 commented by @github-actions[bot] — This issue has been automatically closed due to inactivity. Please feel free to reopen if you feel i
- 2026-11-12 01:36 ✅ closed by @github-actions[bot] — as `not_planned`

## vllm-project/vllm#48485  [RFC]: Waiting-Queue-Informed LRU for Prefix Cache Eviction

⏳ Status: **open** — <https://github.com/vllm-project/vllm/issues/48485>

- 2026-07-13 10:45 🆕 opened by @chaunceyjiang — as `MEMBER`
- 2026-07-13 10:45 🏷 labeled by @chaunceyjiang — `RFC`
- 2026-08-17 03:14 💬 commented by @IgniteGo — Thanks for sharing this — really nice idea. Using the waiting queue as a demand signal for eviction 
- 2026-08-29 17:24 🔗 cross-referenced by @SunnyZ24 — PR [https://github.com/vllm-project/vllm/pull/54366](https://github.com/vllm-project/vllm/pull/54366) (open)
- 2026-09-26 11:32 🔗 cross-referenced by @xiejian66 — PR [https://github.com/vllm-project/vllm/pull/58837](https://github.com/vllm-project/vllm/pull/58837) (open)
- 2026-10-27 21:54 🔗 cross-referenced by @yubofredwang — issue [https://github.com/vllm-project/vllm/issues/64150](https://github.com/vllm-project/vllm/issues/64150) (open)
- 2026-11-27 01:39 💬 commented by @github-actions[bot] — This issue has been automatically marked as stale because it has not had any activity within 90 days
- 2026-11-28 08:21 💬 commented by @stationeros — I’d like to try this on a workload with long shared prefixes and a tight KV cache. I’d compare it wi
- 2026-12-15 17:27 🔗 cross-referenced by @baichui2 — PR [https://github.com/vllm-project/vllm/pull/74694](https://github.com/vllm-project/vllm/pull/74694) (open)
- 2026-12-15 17:27 💬 commented by @baichui2 — Opened #74694 with a minimal opt-in implementation for this RFC (`--waiting-queue-eviction-protect-w
- 2026-12-27 14:05 💬 commented by @ptimizeroracle — measured the implementation of this rfc (#74694) under overload on an a40, rows here: https://github
- ⏳ **still open**

## vllm-project/vllm#48504  [RFC]: GDS support for filesystem KV-cache offloading

✅ Status: **closed** (`not_planned`) — <https://github.com/vllm-project/vllm/issues/48504>

- 2026-07-13 16:19 🆕 opened by @maheshrbapatu — as `NONE`
- 2026-07-14 18:59 🔗 cross-referenced by @maheshrbapatu — PR [https://github.com/maheshrbapatu/vllm/pull/2](https://github.com/maheshrbapatu/vllm/pull/2) (open)
- 2026-07-23 20:53 💬 commented by @mbapatu-spec — Hello can someone review this RFC?
- 2026-07-26 09:57 💬 commented by @effi-ofer — Hey @maheshrbapatu, great idea! We have been working on adding GDS support as part of kv offloading 
- 2026-07-26 12:47 💬 commented by @orozery — Thanks for the proposal @mbapatu-spec !
- 2026-07-27 00:12 💬 commented by @maheshrbapatu — Thanks @effi-ofer and @orozery. This decomposition makes sense. I have updated the RFC to align it w
- 2026-07-28 04:46 💬 commented by @maheshrbapatu — @effi-ofer is there any slack channel where this working is being discussing? It will great to know 
- 2026-07-28 07:51 💬 commented by @effi-ofer — Hey @maheshrbapatu send me your email please (effio@il.ibm.com) and I'll book a meeting.
- 2026-08-29 08:35 🔗 cross-referenced by @akalin9507 — PR [https://github.com/vllm-project/vllm/pull/54327](https://github.com/vllm-project/vllm/pull/54327) (open)
- 2026-09-01 13:22 🔗 cross-referenced by @effi-ofer — issue [https://github.com/vllm-project/vllm/issues/54777](https://github.com/vllm-project/vllm/issues/54777) (closed)
- 2026-09-01 13:52 🔗 cross-referenced by @akalin9507 — issue [https://github.com/vllm-project/vllm/issues/54779](https://github.com/vllm-project/vllm/issues/54779) (open)
- 2026-10-27 01:53 💬 commented by @github-actions[bot] — This issue has been automatically marked as stale because it has not had any activity within 90 days
- 2026-11-27 01:39 💬 commented by @github-actions[bot] — This issue has been automatically closed due to inactivity. Please feel free to reopen if you feel i
- 2026-11-27 01:39 ✅ closed by @github-actions[bot] — as `not_planned`
- 2026-12-30 16:12 🔗 cross-referenced by @lucamotz — PR [https://github.com/vllm-project/vllm/pull/77792](https://github.com/vllm-project/vllm/pull/77792) (open)
