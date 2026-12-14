<img src="./art/night-shift.png" width="100%" alt="Parag Rudani, backend engineer. A pixel-art desk overlooking a city at night.">

Hi, I’m **Parag Rudani**. I build messaging systems, billing infrastructure, and AI agents. Occasionally, I spend three days automating an eight-minute task.

It’ll pay for itself in 180 runs. I’ve automated that calculation too.

In 2022, I changed one line of React. When a customer’s name was missing, the chat header would show their phone number.

Four years later, I was working on a harder version of the same question. **When that number belongs to someone new, whose conversation is it?**

My call was to let the number move and keep the messages with their original owner. I’d rather give a returning customer a duplicate contact record than give a stranger their chat history.

## What I work on

**Messaging across WhatsApp, Instagram, and Messenger.** I work on the full path from an incoming webhook to a conversation in a shared inbox. That includes customer identity, real-time updates, campaign scheduling, and the background jobs that handle late or repeated events.

**Billing and payments.** A message can be accepted now, delivered hours later, or fail altogether. I work out when to reserve funds, when to settle a charge, and what to do when two events disagree. I use load tests to check both how fast the system runs and whether every wallet still balances.

**Applied AI.** If a bot says “I’ve passed this to a teammate,” someone should actually have the ticket. I work on the retrieval, tool calls, and evaluations that connect what an agent says to what it did. I also build creative tools that use language and vision models to plan social content and select visual references.

## My own projects

<table>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/replyly"><img src="./art/replyly.png" width="54" alt="Replyly"></a></td>
<td>

**[Replyly](https://github.com/paragrudani1/replyly)** &nbsp; `Kotlin` `Android`

I wanted a writing assistant that sounded like me. Replyly drafts three replies above my keyboard, then tracks how much I edit them so I can compare prompts. I still press Send.

[The no-send rule](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/invariants/InvariantsTest.kt) · [A chat full of “ok”](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/history/HistoryMergePropertyTest.kt)

</td>
</tr>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/shotkeeper"><img src="./art/shotkeeper.png" width="54" alt="Shotkeeper"></a></td>
<td>

**[Shotkeeper](https://github.com/paragrudani1/shotkeeper)** &nbsp; `Swift` `macOS`

I can remember the error message in a screenshot long after I’ve forgotten the filename. Shotkeeper combines vision models, on-device text recognition, and full-text search so I can find it again.

[The search index](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Index/ScreenshotIndex.swift) · [Filename collisions](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Files/NoReplaceRename.swift)

</td>
</tr>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/bill-khata"><img src="./art/billkhata.png" width="54" alt="BillKhata"></a></td>
<td>

**[BillKhata](https://github.com/paragrudani1/bill-khata)** &nbsp; `TypeScript` `SQLite`

A shopkeeper can make the first sale before setting up a catalog. BillKhata learns items and prices as they bill, stores amounts in paise, and creates GST invoices offline.

[How the app counts in paise](https://github.com/paragrudani1/bill-khata/blob/main/src/utils/money.ts)

</td>
</tr>
</table>

## How I work with AI

One agent writes the patch. A second reviews it. The first fixes the findings. I get a message asking me to settle a disagreement between two colleagues who both bill by the token.

Somewhere along the way, I accidentally became middle management.

When I catch myself repeating an instruction, I look for a way to turn it into a check. For example, before an agent can reply “fixed in this commit” on a pull request, our review tooling verifies that the commit is actually on the remote branch.

<details>
<summary><strong>One debugging lesson I keep coming back to</strong></summary>

A request locked a database row on one connection, then tried to save it on another. The save waited for the lock. The first connection waited for the save.

The tests passed because they wrapped everything in one transaction. The test setup had quietly removed the second connection.

The regression test needed committed data, two connections, and a deadline. Now when I see a long list of passing tests, I ask myself, **“What did the test setup make impossible?”**

</details>

## Five opinions I’ll defend in a code review

- Retrying a payment without an idempotency key is a great way to test your refund process.
- The best place to wait for an HTTP response is outside a database transaction.
- Before adding a queue, decide what happens when it fills up.
- If the support team needs a developer to run a command every Friday, that’s a missing button.
- Every abstraction should come with the name of the problem it solved.

<details>
<summary><strong>Known issues with Parag</strong></summary>

- Asks “one last question” recursively.
- Has a workflow for simplifying workflows.
- Will happily delete a week’s work. May need a short walk first.

</details>

## What I write about

I write about AI, databases, and the kind of engineering judgment I look for in teammates.

- [Where I look when an AI agent fails in production](https://www.linkedin.com/posts/parag-rudani_aiagents-distributedsystems-softwareengineering-activity-7507662749372493824-EXGB)
- [Why a bigger database connection pool can make requests slower](https://www.linkedin.com/posts/parag-rudani_databaseengineering-backendengineering-activity-7511039917678833664-y4Ws)
- [What a vector search can miss, and how to measure it](https://www.linkedin.com/posts/parag-rudani_vectorsearch-rag-aiengineering-activity-7511613695735812096-tEK6)
- [Why I value engineers who question the feature request](https://www.linkedin.com/posts/parag-rudani_i-used-to-think-that-the-perfect-hire-was-activity-7427570059578929154-MyHm)

## Tools I reach for

| Area | Tools and techniques |
| --- | --- |
| APIs and real-time systems | TypeScript, Node.js, AdonisJS, Python, FastAPI, WebSockets |
| Data and background jobs | PostgreSQL, Redis, Bull, SQLite, SQLAlchemy, schema migrations |
| Applied AI | Google ADK, LiteLLM, retrieval-augmented generation (RAG), embeddings, pgvector, prompt evaluation |
| Web, mobile, and desktop | React, React Native, Expo, Kotlin, Swift |
| Delivery and observability | Google Cloud, Docker, GitHub Actions, OpenTelemetry, SigNoz, k6 |

Building an AI product? [Tell me on LinkedIn](https://www.linkedin.com/in/parag-rudani/) about the first thing you decided the model **wasn’t allowed to do**. For Replyly, it was pressing Send.

---

<p align="center"><strong>I write code for a living. I delete code for personal satisfaction.</strong></p>

<p align="center">
  <img src="./art/reviewer.png" width="216" alt="The orange cat from the banner reviewing code on a laptop and giving it a red X.">
  <br>
  <strong>Last reviewed by the cat.</strong>
  <br>
  <em>Requested changes. Refused to elaborate.</em>
</p>
