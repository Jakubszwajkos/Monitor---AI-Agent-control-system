# Integrations / Integracje

[← README](../README.md) · [Polski ↓](#pl)

Agents never get raw API keys. Integrations reach them in three ways:

1. **Data sets**: read-only endpoints in the backend, such as `leady` or `kampanie`, that an agent queries with the `dane` tool. Each agent can see only the sets on its list.
2. **Tools**: narrow actions such as `notatka_leada` (note on a lead card), `umow_spotkanie` (book a Teams meeting) or `formularz` (create a Word form).
3. **CLI, MCP and SSH**, gated by approval cards. Reads run freely, while changes need a click.

| Service | What agents can do | Agents |
|---|---|---|
| **Anthropic Claude Agent SDK** | Run every agent: tools, skills, sessions, resume after a limit, 3 accounts in rotation | all |
| **Meta Graph API** | Read FB and IG reach, posts, reels and comments; publish posts and reels; check ad campaigns and the prepaid balance | Social media, Analyst |
| **Google Ads API** | Campaigns, clicks to site and demos, account budget, how many days it will last | Social media, Analyst |
| **Microsoft Graph** | Shared inbox (important mail → quest), Jakub's and Patryk's calendars (free slots), Teams meetings with leads | Sales, Mail |
| **Azure CLI / Entra ID** | Tenant admin: users, groups, licences, app registrations (changes through approval cards) | Microsoft 365 |
| **Fireflies.ai** | Webhook after a recorded meeting → full transcript → draft follow-up email and form | After meeting |
| **Microsoft Clarity** | Session recordings, rage and dead clicks, JS errors, plain-language questions to Clarity | Social media, Demos |
| **SMSAPI** | Text messages about new leads and client tickets | Sales, Support |
| **ElevenLabs** | Voice-over with a cloned voice, background music, and a phone agent with transcripts | Reels, Sales |
| **TikTok** | Upload reels as drafts for manual publishing | Social media |
| **GitHub / CurseForge** | Repositories, branches and releases | app agents |
| **Mobbin (MCP)** | Search real-world UI patterns for screens and flows | Designer |
| **SSH** | Client VPSs, a Raspberry Pi with landing pages, the ERP bridge on a client PC | Servers, client agents |
| **ERP bridge** | Status, queue and errors of orders sent to the client's warehouse program | client agent |
| **Down-alert** | External uptime monitoring and detected attacks | Servers |
| **Local LLM (llama-server)** | A Qwen model on our own hardware: free, no account limits | any agent (selectable) |

---

<a id="pl"></a>
# Integracje (PL)

Agenci nigdy nie dostają kluczy API. Integracje docierają do nich na trzy sposoby:

1. **Zbiory danych** (`leady`, `spotkania`, `fireflies`, `wiadomosci`, `telefon`, `zgloszenia`, `social`, `kampanie`, `salda`, `strona`, `publikacje`, `monitoring`, `clarity`): endpointy tylko do odczytu. Każdy agent widzi tylko zbiory ze swojej listy.
2. **Narzędzia** o wąskim zakresie: notatka na karcie leada, umówienie spotkania Teams z wolnych terminów i formularz Word.
3. **CLI, MCP i SSH** za kartami zgody: odczyt bez pytania, zmiana po kliknięciu.

Z czym rozmawiają agenci: Claude Agent SDK, Meta Graph API (FB, IG, reklamy, saldo), Google Ads, Microsoft Graph (poczta, kalendarze, Teams), Azure CLI / Entra ID, Fireflies (transkrypcje spotkań), Microsoft Clarity (nagrania wizyt), SMSAPI, ElevenLabs (lektor, muzyka, agent telefoniczny), TikTok (szkice rolek), GitHub i CurseForge, Mobbin (MCP), SSH do serwerów klientów, most do programu ERP klienta, Down-alert i lokalny model Qwen.
