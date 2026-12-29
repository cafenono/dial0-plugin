---
name: support-report
description: Report on customer support in dial0. Use when the user asks about support conversations, first reply time, ratings, unassigned or overdue chats, AI resolution, or answered and missed calls, for a day, a week, a month or a comparison between periods. 상담 통계, 첫 답변 시간, 만족도, 부재중 전화, 주간·월간 상담 리포트를 물을 때 쓴다.
---

Use the dial0 tools `get_conversation_report` (chats and messages) and `get_call_report` (inbound phone calls).

The user may have connected several dial0 workspaces. Call `list_workspaces` first. If it returns more than one, pass the `id` of the one the user means as `workspace` on every call, and name the workspace in the answer. If the user means all of them or compares them, call the tools once for each. If it isn't clear, ask.

1. Settle the dates. Both tools need `from` and `to` as `YYYY-MM-DD`, include both days, and use the workspace time zone returned as `timezone`. If the user gave no period, use the last 7 full days and say so. One call covers up to 93 days, so split longer periods.
2. Call only what the question needs. For a general support report, call both. If the workspace has no calls in the period, leave the call section out.
3. To say whether something went up or down, call the same tool for the previous period of the same length.
4. Read the numbers as they are defined:
    - `closed` counts conversations opened in the period that are closed now, not conversations closed in the period.
    - `firstReplySeconds` is the average time to the first reply by a person. When AI handled the conversation first, it counts from the handoff.
    - `aiResolved` counts conversations that AI finished without a reply by a person.
    - `current` (`unassigned`, `overdue`) is the state right now, whatever the dates are.
    - `withinTarget` counts calls answered within 20 seconds. Call hours (0 to 23) are arrival hours added up over the whole period.
    - An average of `null` means there was nothing to average. Don't show it as 0.
5. Answer in the user's language. Start with the one or two findings that matter most, then a short table. Show times in minutes and seconds. State the dates and time zone.

Don't guess reasons that the numbers don't show. The reports are totals: they have no message text, phone numbers, customers or individual agents, so say so if the user asks for those.
