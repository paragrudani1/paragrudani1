<img src="./art/night-shift.png" width="100%" alt="Parag Rudani, backend engineer. A pixel-art desk overlooking a city at night.">

I build **messaging and billing systems** for businesses that talk to customers on WhatsApp, Instagram, and Messenger. I care about what happens when messages arrive late, payments get retried, or a phone number changes hands.

## Projects you can explore

<table>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/replyly"><img src="./art/replyly.png" width="54" alt="Replyly"></a></td>
<td>

**[Replyly](https://github.com/paragrudani1/replyly)** &nbsp; `Kotlin` `Android`

AI drafts three replies above your keyboard. Only you can send one.

[The no-send rule](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/invariants/InvariantsTest.kt) · [A chat full of “ok”](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/history/HistoryMergePropertyTest.kt)

</td>
</tr>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/shotkeeper"><img src="./art/shotkeeper.png" width="54" alt="Shotkeeper"></a></td>
<td>

**[Shotkeeper](https://github.com/paragrudani1/shotkeeper)** &nbsp; `Swift` `macOS`

Find a screenshot by typing a few words you remember seeing in it. Shotkeeper handles the naming and indexing.

[The search index](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Index/ScreenshotIndex.swift) · [Filename collisions](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Files/NoReplaceRename.swift)

</td>
</tr>
<tr>
<td align="center" width="58"><a href="https://github.com/paragrudani1/bill-khata"><img src="./art/billkhata.png" width="54" alt="BillKhata"></a></td>
<td>

**[BillKhata](https://github.com/paragrudani1/bill-khata)** &nbsp; `TypeScript` `SQLite`

Indian shopkeepers can issue GST invoices even when the internet goes down.

[How the app counts in paise](https://github.com/paragrudani1/bill-khata/blob/main/src/utils/money.ts)

</td>
</tr>
</table>

## What I look for in a code review

I use coding agents to explore designs and write patches. Here are three questions I ask before shipping.

<details>
<summary><strong>A phone number changes hands. What moves with it?</strong></summary>

The number can move. The customer's conversation history stays with the customer.

A phone match alone is weak evidence that two people are the same. I'd rather keep two records for a returning customer than give a stranger access to someone's messages.

</details>

<details>
<summary><strong>How can a passing test hide a database lock?</strong></summary>

One connection locks a row. A second connection tries to save it. The first is waiting for the save to finish before it can release the lock.

Put the entire test inside one shared transaction and the second connection disappears. The test I want uses committed fixtures, separate connections, and a deadline. It should fail on the original code.

</details>

<details>
<summary><strong>A payment request timed out. Would you retry it?</strong></summary>

A timeout tells me the caller stopped waiting. The charge might already have gone through.

Before retrying, I'd check whether the provider can recognize the same operation. Then I'd test the awkward case where the charge succeeds, the response gets lost, and the customer taps Pay again. The ledger should show one charge.

</details>

**Backend toolkit** &nbsp; TypeScript · Node.js · Python · PostgreSQL · Redis · Docker · Google Cloud
