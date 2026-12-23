---
description: Show the Neotask approvals waiting on the person and help them decide. Use when the person asks what is waiting for them, what needs approval, or about a specific Neotask approval.
argument-hint: "[approval id]"
---

Show what is waiting for the person's approval in Neotask. When the person named one approval, start with that one.

1. Call `neotask_approvals_list`, or `neotask_approvals_get` when the person named one approval.
2. List the ones still waiting, newest first: what the agent wants to do, which agent and company asked, and when it expires. Say plainly when nothing is waiting.
3. For an approval the person wants to look at, call `neotask_approvals_get` and explain what approving would allow, in plain words.
4. The person decides in Neotask, never Claude. Create a review link with `neotask_approvals_handoff_create` and give the person the link; it opens the approval and decides nothing. Where the Neotask view is open beside the conversation, the person can also approve or deny there with their own click. Neotask asks for a fresh confirmation code before a payment.
5. When the person says they have decided, call `neotask_approvals_get` once to show the result.
