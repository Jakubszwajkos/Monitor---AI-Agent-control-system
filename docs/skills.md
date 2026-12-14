# Skills / Skille

[← README](../README.md) · [Polski ↓](#pl)

A **skill** is a packaged procedure: instructions, scripts and checklists that an agent loads only when it needs them. This keeps the base prompt of each agent short and cheap. In Monitor every agent has its own list of skills. When a conversation starts, the executor links those skills into the agent's working directory and turns them on in the Claude Agent SDK.

## Engineering and quality

| Skill | What it does | Used by |
|---|---|---|
| `qa` | Functional tests in a real browser (Playwright). It goes through every page and main flow, plus forms, empty states, errors and phone layout. It returns a health score from 0 to 100 and bugs with steps to reproduce and screenshots. | QA team, Demos |
| `przeglad-ui` | Design review on phone, tablet and desktop. It measures fonts, contrast, tap targets and speed, finds "AI slop" patterns, gives a grade from A to F and keeps a `DESIGN.md` file. | QA, Demos, Designer |
| `canary` | Watches a site for 10 to 15 minutes after a deploy: HTTP, console errors, broken assets, load time and container logs. It raises an alarm only after 2 failed rounds in a row. | Servers, Demos |
| `audyt-bezpieczenstwa` | Read-only security audit based on OWASP Top 10, OWASP API Top 10 and STRIDE. It covers secrets, dependencies, auth, injections, webhooks and open ports. | Security |
| `nowy-klient` | Onboards a new client: an interview first, then a proposal for the database and agents, then a deployment plan. | Main Agent |
| `zmiany-po-spotkaniu` | Turns notes from a client meeting into a step-by-step plan for the main Agent. | Main Agent, apps |
| `most-serwis`, `landingi-pi` | Long procedures for a single system: the ERP bridge on a client PC and the Raspberry Pi that serves landing pages. | Client agent, Landing pages |

## Marketing and sales

| Skill | What it does | Used by |
|---|---|---|
| `marka-codemade` | Facts about the company: offer, pricing model, audience, tone and things we never promise. | Social, Sales, Demos |
| `teksty-codemade` | Polish sales copy without an "AI" sound. A script flags clichés, em dashes and empty words. | Social, After meeting |
| `rolka-skrypt` | Reel script: 3 hooks scored by a script, voice-over split into shots with timings, on-screen captions and a loop. | Reels |
| `rolki` | Records reels from live demos with our own Playwright engine. Adds a voice-over (cloned voice), music and editing. | Reels |
| `opis-posta` | Captions for IG, FB and TikTok: first line, one CTA, max 5 hashtags, checked by a script. | Social |
| `karuzela`, `plan-social`, `post-social` | Carousels (5 schemes), a weekly content plan with history, and publishing to Facebook and Instagram (plus TikTok drafts). | Social |
| `formularz-word` | Word forms with clickable checkboxes and fields, for example briefs for clients after a meeting. | After meeting |

## Documents and research

`docx`, `xlsx`, `pptx`, `pdf` create and edit office files. `deep-research` does research across many sources. `skill-creator` lets an agent write and test new skills. `zwiezle` is the response style: work silently and give one short summary at the end.

---

<a id="pl"></a>
# Skille (PL)

**Skill** to spakowana procedura: instrukcje, skrypty i listy kontrolne, które agent wczytuje dopiero wtedy, gdy ich potrzebuje. Dzięki temu bazowy prompt każdego agenta jest krótki i tani. W Monitorze każdy agent ma własną listę skilli. Na starcie rozmowy wykonawca podpina je do katalogu roboczego agenta i włącza w Claude Agent SDK.

| Skill | Co robi |
|---|---|
| `qa` | Testy w prawdziwej przeglądarce: wszystkie podstrony, formularze, błędy i telefon. Wynik to ocena 0–100 i lista błędów ze zrzutami. |
| `przeglad-ui` | Przegląd wyglądu okiem projektanta: ocena A–F, wzorce „AI slop” i plik DESIGN.md. |
| `canary` | Obserwacja strony po wdrożeniu. Alarm podnosi dopiero po 2 nieudanych rundach z rzędu. |
| `audyt-bezpieczenstwa` | Audyt OWASP i STRIDE, tylko na odczyt. |
| `nowy-klient` | Onboarding klienta: wywiad, propozycja bazy i agentów, plan wdrożenia. |
| `zmiany-po-spotkaniu` | Plan zmian po spotkaniu z klientem dla głównego Agenta. |
| `marka-codemade`, `teksty-codemade` | Fakty o firmie i teksty bez sztucznego brzmienia AI. |
| `rolka-skrypt`, `rolki` | Scenariusz rolki oraz nagranie z dem z lektorem i montażem. |
| `opis-posta`, `karuzela`, `plan-social`, `post-social` | Opisy, karuzele, plan tygodnia i publikacja na FB, IG i TikToku. |
| `formularz-word` | Formularze Word do wypełnienia na komputerze. |
| `docx`, `xlsx`, `pptx`, `pdf`, `deep-research`, `skill-creator`, `zwiezle` | Dokumenty, research, tworzenie nowych skilli i styl odpowiedzi. |
