# Quests / Questy

[← README](../README.md) · [Polski ↓](#pl)

![Quests](../screenshots/06-questy.png)

Most agent tools let a human give work to an agent. **Quests work the other way round:** agents give work to humans, using the data they watch.

| Example quest | Raised by | Why |
|---|---|---|
| Call back the lead: building supplies wholesaler | Sales | A hot lead: budget and deadline given in the form |
| Send the form after the meeting | After meeting | We promised it by the end of the day (from the Fireflies transcript) |
| Publish 2 reels this week (progress 1/2) | Social media | For 3 weeks only 1 reel a week has gone out, the goal is 2 |
| Approve the kernel update on the main server | Servers | Security patches, with a plan and rollback ready |
| Top up the Meta Ads account | Social media | The balance runs out in about 9 days |

**How it works**

- An agent raises a quest with the `dodaj_quest` tool. Each quest has a title, a reason ("why"), a priority, a deadline, the person it is for (Jakub, Patryk or both), an optional numeric goal and progress, and a link to the conversation.
- Each quest has a stable key, so an agent can't open the same quest twice.
- People click **Taking it**, **Done**, **Ask the agent** or **Reject**. A rejected quest with a comment blocks the same quest for 14 days, so the agent learns what's not useful.
- Agents with a review schedule (for example Mon, Wed, Fri) get an automatic "quest review" conversation that updates progress.
- Quests from tickets: when a client reports a problem, the app agent finds the cause and tests a fix on a copy, and the quest shows the test result. **Hand to agent** deploys the fix, which still goes through an approval card.
- Quests from email: important messages in the shared inbox become quests that close themselves once a reply goes out.

---

<a id="pl"></a>
# Questy (PL)

Zwykle człowiek zleca pracę agentowi. **Questy działają odwrotnie:** agenci zlecają zadania ludziom na podstawie danych, które obserwują.

- Agent wystawia quest narzędziem `dodaj_quest`. Quest ma tytuł, powód („dlaczego”), priorytet, termin, adresata (Jakub, Patryk albo obaj), opcjonalny cel liczbowy i postęp oraz link do rozmowy.
- Jeden otwarty quest przypada na agenta i temat (stały klucz), więc nic się nie dubluje.
- Przyciski to **Biorę**, **Zrobione**, **Zapytaj agenta** i **Odrzuć**. Odrzucony quest z komentarzem blokuje powtórkę na 14 dni, więc agent uczy się, co nie jest potrzebne.
- Agenci z harmonogramem (np. pon, śr, pt) dostają automatyczną rozmowę „przegląd questów”, która aktualizuje postęp.
- Questy ze zgłoszeń: agent aplikacji szuka przyczyny i testuje poprawkę na kopii, a quest pokazuje wynik testów. **Przekaż agentowi** oznacza wdrożenie, i to nadal przez kartę zgody.
- Questy z poczty: ważne maile na wspólnej skrzynce stają się questami, które zamykają się same, gdy pójdzie odpowiedź.
