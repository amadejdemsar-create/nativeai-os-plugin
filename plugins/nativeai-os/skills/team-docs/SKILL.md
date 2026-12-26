---
name: team-docs
description: Find, read or edit a NativeAI team document (strategy, offer, prices, priorities, decisions, research, a client) through NativeAI OS, or write down a decision. Use when they ask what the team docs say about something, want a document changed, or say what was decided ("poglej v Docs", "zapiši v Docs", "zapiši odločitev").
---

1. Call `os_context` with the person's own words, and the same request in English on a second line when they wrote in another language. It brings the documents that answer, with the parts that fit, and the rules of the company. Open the rest of a text with `os_open` before the answer depends on it. `docs_tree` is only for looking through one folder.
2. Answer from the documents and name them by title. Do not add facts that are not in them. When two disagree, the newer decision holds: say which one and since when. Say also what is still open, unconfirmed or already finished.
3. To change a document: read it with `doc_read` right before, show the person the change, and save with `doc_update` passing the `sha` from that read, once they agree. The edit becomes a commit in the team docs repository signed as them.
4. If `doc_update` reports that the document changed, read it again, apply the change to the new text and save once more. Never paste over a newer version.
5. A decision gets a small file of its own with `decision_add`: what holds from now on, who decided it and why. Show it to the person first. Name the older decisions it replaces, they are marked in the same step, then correct the documents the answer lists.
6. A price stands only in `Strategy/prices.md`. Every other document links to it.

Follow the team docs' own rules: English, no dashes as punctuation, one topic per document, update the owner document instead of making a new one.
