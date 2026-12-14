# Monitor – panel do sterowania agentami AI

[English](README.md) · **Polski**

Monitor to centrum dowodzenia, z którego w **Code-Made** prowadzimy sieć agentów AI. Agenci pilnują naszych serwerów, systemów klientów, sprzedaży, marketingu, dem i testów. Dwie osoby (Jakub i Patryk) widzą wszystkich agentów na jednej mapie. Rozmawiają z nimi na czacie i każdą zmianę zatwierdzają jednym kliknięciem.

![Mapa agentów](screenshots/02-mapa-agentow.png)

> Wszystkie zrzuty i film pokazują **fikcyjne dane**: wymyślonych klientów, serwery, zgłoszenia i leady.

▶ **[Zobacz 44-sekundowy film](media/monitor-reel.mp4)**

[![Film](media/poster.png)](media/monitor-reel.mp4)

## Co potrafi

| | |
|---|---|
| **Mapa agentów** | Żywy graf: w centrum główny Agent, wokół działy (Serwery, Wsparcie, Sprzedaż, Social media, Dema, QA), a klienci mają osobnego agenta dla każdego swojego systemu. Przerywana linia oznacza, że jeden agent zlecił pracę innemu. |
| **Kontrole bez AI** | Kolektor co minutę sprawdza serwery, kontenery Docker, usługi, crona, strony, certyfikaty SSL i VPS-y klientów przez SSH. Te kontrole nie używają AI. Każdą można przekazać agentowi, który za nią odpowiada. |
| **Czat z każdym agentem** | Agenci działają na Claude Agent SDK z prawdziwymi narzędziami: terminalem, plikami, SSH, siecią, zbiorami danych i skillami. W rozmowie widać każde wywołanie narzędzia, koszt i liczbę tokenów, a *mapa czatu* pokazuje zlecenia. |
| **Karty zgody** | Odczyt nie wymaga zgody. Każda zmiana pojawia się jako karta: *co zrobi* (opis od agenta), *ryzyko* (ocena Monitora) i zwinięte polecenie. Tryby: Pytaj (domyślny), Auto (niskie i średnie ryzyko) i Auto: wszystko. Operacje krytyczne pytają zawsze. |
| **Questy** | Agenci wystawiają zadania **ludziom**, np. „oddzwoń do gorącego leada” albo „opublikuj 2 rolki w tym tygodniu”, z priorytetem, terminem i postępem. Odrzucony quest uczy agenta, żeby nie wystawiał go ponownie przez 14 dni. → [docs/quests.md](docs/quests.md) |
| **Zespoły agentów** | Jednym kliknięciem rozmowa staje się zespołem: Prowadzący + Wykonawca + Kontrola. Każdy członek pracuje na innym koncie Claude, piszą do siebie wprost, a prowadzący dostaje kopię każdej wiadomości. |
| **Skille** | Każdy agent dostaje tylko potrzebne skille: QA w prawdziwej przeglądarce, przegląd UI, canary po wdrożeniu, rolki, teksty, formularze Word i inne. → [docs/skills.md](docs/skills.md) |
| **Integracje** | Meta Graph, Google Ads, Microsoft Graph i Azure, Fireflies, Clarity, SMSAPI, ElevenLabs, TikTok, GitHub, Mobbin (MCP), SSH i lokalny model językowy. → [docs/integrations.md](docs/integrations.md) |
| **Konta i modele** | Agenci pracują na 3 kontach Claude. Gdy na jednym skończy się limit, ta sama rozmowa wznawia się na następnym wolnym. Dla każdego agenta można wybrać model (Haiku, Sonnet, Opus albo lokalny Qwen) i moc myślenia. |
| **Bezpieczeństwo** | Monitor ma drugie hasło ponad logowaniem do CRM: scrypt, limit prób, blokada po bezczynności i dziennik wejść. Agenci nigdy nie czytają sekretów i nie wypisują zmiennych środowiskowych. |
| **Telefon i PWA** | Monitor instaluje się jak aplikacja na komputerze i ma układ na telefon z dolną nawigacją. |

## Zrzuty ekranu

| | |
|---|---|
| ![Pulpit](screenshots/01-pulpit.png) Pulpit: kontrole, mapa i zgody | ![Czat](screenshots/03-czat-z-agentem.png) Okno czatu otwarte z mapy |
| ![Karta zgody](screenshots/04-rozmowa-karta-zgody.png) Diagnoza i karta zgody | ![Zespół](screenshots/05-zespol-agentow.png) Zespół agentów |
| ![Questy](screenshots/06-questy.png) Questy dla ludzi | ![Zgody](screenshots/07-zgody.png) Wszystkie zgody |
| ![Modele](screenshots/08-modele-i-moc.png) Model i moc dla agenta | ![Powiadomienia](screenshots/09-powiadomienia.png) Powiadomienia i brief |
| ![Telefon](screenshots/10-telefon-pulpit.png) Telefon: pulpit | ![Telefon czat](screenshots/11-telefon-czat.png) Telefon: czat i zgoda |

## Architektura

```mermaid
flowchart LR
  U[Jakub i Patryk<br/>przeglądarka · PWA · telefon] --> UI[Monitor<br/>mapa · czat · zgody · questy]
  UI -->|/api/mag| API[Backend Flask<br/>+ MySQL, tabele mag_*]
  API <-->|/internal/mag| EX[Wykonawca<br/>usługa systemd]
  EX --> COL[kolektory<br/>kontrole co minutę, bez AI]
  EX --> SDK[Claude Agent SDK<br/>do 4 rozmów naraz]
  EX --> PERM[zasady zgód<br/>odczyt · zmiana · zakaz]
  SDK --> NET[Sieć agentów<br/>Serwery · Wsparcie · Sprzedaż · Social · Dema · QA · Klienci]
  NET --> INT[Integracje<br/>Meta · Google Ads · MS Graph · Fireflies · Clarity · SMS · ElevenLabs · SSH]
  COL --> INF[Serwery · VPS klientów · Raspberry Pi]
```

W folderze [`canvas/`](canvas/) są pełne schematy dla **Obsidiana** (JSON Canvas):

- `Monitor - architektura.canvas` pokazuje UI, backend, wykonawcę, sieć agentów, integracje i infrastrukturę.
- `Przepływ zgłoszenia - przykład.canvas` prowadzi zgłoszenie klienta od zgłoszenia przez diagnozę, zgodę, test i wdrożenie po canary.

Otwórz folder jako vault w Obsidianie albo przeciągnij do niego plik `.canvas`.

**Technologie:** Python (Flask), MySQL, czysty JS + SVG, Claude Agent SDK, systemd, Docker, nginx i Playwright (testy i nagrania).

## Zrobione z pomocą AI

Monitor powstał **razem z AI (Claude Code)**: backend, interfejs, wykonawca, zasady zgód, testy, skille, z których korzystają agenci, a nawet to repozytorium. Zrzuty z fikcyjnymi danymi, schematy do Obsidiana i film z napisami przygotował agent. My wyznaczaliśmy kierunek, podejmowaliśmy decyzje i zatwierdzaliśmy każdą zmianę. Tak samo działa sam Monitor.

---

To repozytorium jest **prezentacją**. Kod źródłowy jest prywatny, bo obsługuje systemy produkcyjne. Chcesz coś takiego u siebie? → [codemade.pl](https://codemade.pl)
