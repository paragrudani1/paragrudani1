# Parag Rudani

**Backend engineer working on messaging, billing, and applied AI.**

I build systems for businesses that talk to customers across WhatsApp, Instagram, and Messenger. My favorite engineering problems start with a product question.

> If a phone number changes hands, what should move with it?

The number can move. The customer's conversation history stays with the customer. That distinction shapes how I think about identity, data ownership, and what a system should do when the evidence is incomplete.

## Things I've built

<table>
<tr>
<td width="76" align="center"><img src="https://raw.githubusercontent.com/paragrudani1/replyly/main/assets/icon.svg" width="48" alt=""></td>
<td>

**[Replyly](https://github.com/paragrudani1/replyly)** · Android · Kotlin

An AI writing assistant that suggests three replies above the keyboard. It can put a draft in the text field. Only you can send it.

[How the no-send rule is tested](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/invariants/InvariantsTest.kt) · [How repeated messages are tested](https://github.com/paragrudani1/replyly/blob/main/app/src/test/kotlin/com/paragrudani/replyly/history/HistoryMergePropertyTest.kt)

</td>
</tr>
<tr>
<td width="76" align="center"><img src="https://raw.githubusercontent.com/paragrudani1/shotkeeper/main/design/icon/AppIcon.svg" width="48" alt=""></td>
<td>

**[Shotkeeper](https://github.com/paragrudani1/shotkeeper)** · macOS · Swift

A menu bar app that names and indexes screenshots. You can find a screenshot by remembering a few words that appeared in it, even if you forgot the filename.

[SQLite search index](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Index/ScreenshotIndex.swift) · [Renaming without overwriting files](https://github.com/paragrudani1/shotkeeper/blob/main/Sources/ShotkeeperCore/Files/NoReplaceRename.swift)

</td>
</tr>
<tr>
<td width="76" align="center"><img src="https://raw.githubusercontent.com/paragrudani1/bill-khata/main/assets/icon.png" width="48" alt=""></td>
<td>

**[BillKhata](https://github.com/paragrudani1/bill-khata)** · TypeScript · SQLite

An offline billing app for Indian shopkeepers. It creates GST invoices without a network connection and keeps amounts in integer paise.

[How BillKhata handles money](https://github.com/paragrudani1/bill-khata/blob/main/src/utils/money.ts)

</td>
</tr>
</table>

## How I work

I use coding agents to explore designs, implement changes, and review patches. I spend my review time on the cases where a plausible answer can still hurt a customer. Could a retry charge someone twice? Could a delayed event undo a newer decision?

One lesson I keep coming back to is that a test can hide the very condition it needs to exercise. If a bug takes two database connections to reproduce, a test that shares one transaction can stay green all day.

**Daily tools** &nbsp; TypeScript · Node.js · Python · PostgreSQL · Redis · Docker · Google Cloud
