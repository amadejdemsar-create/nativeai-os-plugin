---
name: company-research
description: Research a company for NativeAI with the team's full checklist (register, the real team on LinkedIn, socials, Meta and Google ads, every shop, signals) and write every result into the CRM. Use whenever someone asks to research, look up, check, enrich or add a company or a lead ("razišči podjetje", "poglej to firmo", "dodaj v CRM", "kdo so", "kok oglašujejo").
---

1. Call `doc_read` with path `SOPs/company-research.md`. It is the checklist and the source of truth: read it fresh every time, never from memory. When the OS offers `guidelines_get` with section `research`, that returns the same document.
2. Find the company first: `crm_companies` (search by name or domain) and `market_search` for the register. If it is already in the CRM, read it with `crm_company` and fill only what is missing or out of date.
3. Run every section of the checklist, in order. No section is optional. The most often missed ones are the LinkedIn People tab with a name search for each director and owner, and every Facebook page in the Meta Ad Library (country shops often have their own page).
4. A field you checked and found empty is written as `0` or "none". A field you could not check stays empty, and the note says why (for example a login wall).
5. Write the results into the CRM fields the checklist names, every decision maker as a person linked to the company, and one note `Raziskava <D. M. YYYY>` with the source link for each fact. NativeAI OS tools can today change only a company's domain, city and employees (`crm_company_update`) and add a note to a deal (`crm_note_create`). Write the other fields, the people and the company note with the Twenty connector when it is connected. Without it, give the person every field and value as a ready list, and say plainly what is not yet in the CRM.
6. Answer in the person's language: who they are, the real team, how much they advertise and where, the signal worth opening with, and what you could not check.
7. Never invent an email, phone or contact. LinkedIn and Instagram are read only in the person's own browser, with no click that changes anything. Lead data never goes into Docs.
