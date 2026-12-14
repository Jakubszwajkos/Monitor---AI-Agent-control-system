# Environment & security / Środowisko i bezpieczeństwo

[← README](../README.md) · [Polski ↓](#pl)

This page describes how our environment is built and secured. It covers the principles only. Host names, addresses, key names and file paths are left out on purpose.

## Servers and network

- **Main server**: every app, demo, CRM and database runs in its own Docker container on its own Docker network (a separate subnet per project). Only **nginx** on the host faces the internet. It handles TLS (Let's Encrypt, auto-renewed) and routes subdomains to containers that listen on `127.0.0.1` only.
- **Client servers**: each client gets their **own VPS**, which keeps data, database and app separate from other clients. Every VPS has a firewall and fail2ban. Monitor checks each one every minute over SSH, including pending security updates.
- **Landing pages** are served from a Raspberry Pi in the office, exposed only through nginx on the main server.
- **External monitoring** (Down-alert) runs on a separate machine and checks availability from the internet, so it still works if the main server goes down.

## SSH keys

- **One key per server.** Each client server has its own key pair. A leaked key opens one machine, not all of them.
- **A dedicated, limited user** on client servers for agents, not root.
- **Agent keys are kept apart** from personal keys, in a separate SSH config that agents must name explicitly.
- **Git access uses deploy keys, one per repository.** This showcase repo is pushed with a key that can write to this one repo only, never to the whole GitHub account.
- New clients get new keys during onboarding (the `nowy-klient` skill). Keys are never reused across clients.

## Databases

- **No database is reachable from the internet.** MySQL runs inside Docker and is either bound to `127.0.0.1` or not published at all, so only the app container on the same network can reach it.
- **Admin access goes over SSH**: first SSH to the server, then a local connection. There is no remote MySQL port to attack.
- **A database per app and per client**, each with its own user. A demo never touches a client's data.
- **Every change is tested on a copy first.** Fixes for client systems are built on a separate branch and checked against a test copy of the database. Production changes only happen after an approval card.
- **Backups**: client app databases are dumped on a schedule and kept off the client's server (for example, 30 days of retention), and Monitor alerts when the latest backup is too old. We plan a full 3-2-1 backup setup.

## Secrets

- Secrets (API tokens, `.env` files, SSH keys) are files **readable only by their owner**. They are not committed to git and not baked into Docker images.
- **Agents can't read secrets.** The permission layer blocks reading key files and `.env` files and dumping environment variables. Agents reach external services through narrow backend endpoints and tools, never with raw keys.
- The Azure CLI token is loaded **only** for the Microsoft 365 agent, and every change it makes goes through an approval card.

## LLM access

- Our agents run on **Claude subscription accounts, not LLM API keys**. If someone broke in, they couldn't burn a huge number of tokens on our bill, because the accounts have fixed limits.
- **Client** API keys go through a **LiteLLM** proxy with budgets and rate limits per key. Client keys are never exposed and their spending is capped.
- A **local model** (Qwen on our own hardware) can take routine work at no cost and keeps that data in-house.

## Access to Monitor

- **Sign-in with Microsoft (OAuth 2.0 / OpenID Connect, Entra ID SSO)**: the CRM login uses the company Microsoft tenant, and **Microsoft enforces MFA**. An account is matched by its permanent Entra object ID (not by e-mail), against an allow-list. Other accounts, including ones from our own tenant, are refused. Error messages show only an internal code, never text from outside.
- **The password login is for emergencies only.** It works only from the server and office networks (for scripts, and in case Microsoft is down). A password session opened from anywhere else is killed on its first request.
- On top of that, a **second Monitor password** (scrypt hash, 5 attempts per 15 min, unlock expires after 12 h or when idle, "lock everywhere", access log).
- The executor talks to the backend over an **internal API with a shared secret**, which the browser can't reach.
- **Approval cards** for every change. Critical actions always ask, whatever the mode: deleting data or containers, force push, changes to Monitor itself, and sites outside the known list.

---

<a id="pl"></a>
# Środowisko i bezpieczeństwo (PL)

Ta strona opisuje zasady, a nie konkretne dane: nie ma tu nazw serwerów, adresów, nazw kluczy ani ścieżek.

## Serwery i sieć
- **Serwer główny**: każda aplikacja, demo, CRM i baza ma własny kontener Docker i własną sieć (osobna podsieć na projekt). Do internetu wychodzi tylko **nginx** na hoście. Obsługuje TLS (Let's Encrypt, odnawiany automatycznie) i kieruje subdomeny do kontenerów, które słuchają wyłącznie na `127.0.0.1`.
- **Serwery klientów**: każdy klient ma **własny VPS**, więc dane, baza i aplikacja są oddzielone od innych klientów. Każdy VPS ma zaporę i fail2ban. Monitor sprawdza każdy z nich co minutę przez SSH, także oczekujące aktualizacje bezpieczeństwa.
- **Landingi** serwuje Raspberry Pi w biurze, wystawione tylko przez nginx serwera głównego.
- **Monitoring zewnętrzny** (Down-alert) działa na osobnej maszynie i sprawdza dostępność z internetu, więc działa także wtedy, gdy padnie serwer główny.

## Klucze SSH
- **Jeden klucz na serwer.** Każdy serwer klienta ma osobną parę kluczy, więc wyciek jednego klucza otwiera jedną maszynę, a nie wszystkie.
- Agenci logują się na serwery klientów **osobnym, ograniczonym kontem**, nie rootem.
- **Klucze agentów są oddzielone** od kluczy osobistych, w osobnej konfiguracji SSH, którą agent musi wskazać wprost.
- **Do Gita używamy kluczy wdrożeniowych, osobnych dla każdego repozytorium.** To repo jest wypychane kluczem z prawem zapisu tylko do niego, a nie do całego konta GitHub.
- Nowy klient dostaje nowe klucze przy onboardingu (skill `nowy-klient`). Kluczy nie używamy u kilku klientów.

## Bazy danych
- **Żadna baza nie jest dostępna z internetu.** MySQL działa w Dockerze i albo słucha tylko na `127.0.0.1`, albo nie ma wystawionego portu, więc łączy się z nią tylko kontener aplikacji w tej samej sieci.
- **Dostęp administracyjny idzie przez SSH**: najpierw SSH na serwer, potem połączenie lokalne. Nie ma zdalnego portu MySQL do zaatakowania.
- **Osobna baza dla każdej aplikacji i każdego klienta**, każda z własnym użytkownikiem. Demo nigdy nie dotyka danych klienta.
- **Każdą zmianę najpierw testujemy na kopii.** Poprawki systemów klientów powstają na osobnej gałęzi i są sprawdzane na testowej kopii bazy. Zmiana na produkcji następuje dopiero po karcie zgody.
- **Kopie zapasowe**: bazy aplikacji klientów są zrzucane według harmonogramu i przechowywane poza serwerem klienta (np. przez 30 dni), a Monitor ostrzega, gdy ostatnia kopia jest za stara. Pełny układ 3-2-1 mamy w planach.

## Sekrety
- Sekrety (tokeny API, pliki `.env`, klucze SSH) to pliki **czytelne tylko dla właściciela**. Nie trafiają do gita ani do obrazów Dockera.
- **Agenci nie mają dostępu do sekretów.** Warstwa zgód blokuje czytanie kluczy i plików `.env` oraz wypisywanie zmiennych środowiskowych. Agenci korzystają z usług zewnętrznych przez wąskie endpointy i narzędzia backendu, nigdy przez surowe klucze.
- Token Azure CLI jest wczytywany **tylko** dla agenta Microsoft 365, a każda jego zmiana idzie przez kartę zgody.

## Dostęp do modeli językowych
- Nasi agenci pracują na **kontach Claude, a nie na kluczach API do modeli**. Gdyby ktoś się włamał, nie zużyje ogromnej liczby tokenów na nasz koszt, bo konta mają stałe limity.
- Klucze API **klientów** przechodzą przez **LiteLLM**, który nakłada budżety i limity zapytań na każdy klucz. Klucze klientów nie są wystawione na zewnątrz, a ich wydatki mają górną granicę.
- **Lokalny model** (Qwen na naszym sprzęcie) może przejąć rutynową pracę bez kosztów i trzyma te dane u nas.

## Dostęp do Monitora
- **Logowanie przez Microsoft (OAuth 2.0 / OpenID Connect, SSO Entra ID)**: do CRM logujemy się kontem firmowego tenanta Microsoft, a **MFA wymusza Microsoft**. Konto dopasowujemy po stałym identyfikatorze obiektu w Entra (nie po e-mailu) do listy dozwolonych. Inne konta, także z naszego tenanta, dostają odmowę. Komunikaty błędów pokazują tylko wewnętrzny kod, nigdy tekst z zewnątrz.
- **Hasło zostaje wyłącznie awaryjnie.** Działa tylko z sieci serwera i biura (dla skryptów i na wypadek awarii Microsoftu). Sesja otwarta hasłem z innej sieci jest kasowana przy pierwszym żądaniu.
- Do tego **drugie hasło Monitora** (skrót scrypt, 5 prób na 15 min, odblokowanie wygasa po 12 h lub po bezczynności, „zablokuj wszędzie”, dziennik wejść).
- Wykonawca łączy się z backendem przez **wewnętrzne API ze wspólnym sekretem**, do którego przeglądarka nie ma dostępu.
- **Karta zgody przy każdej zmianie.** Operacje krytyczne pytają zawsze, niezależnie od trybu: usuwanie danych lub kontenerów, force push, zmiany samego Monitora i strony spoza znanej listy.
