<p align="center">
  <a href="README.md">English</a> · <b>Polski</b>
</p>

# Home Lab - Proxmox VE, OPNsense i segmentacja VLAN

Domowe laboratorium self-hosted, zbudowane po to, żeby uczyć się infrastruktury, sieci i bezpieczeństwa na żywym środowisku, a nie w kursowym sandboksie. To, co zaczęło się od starego Della OptiPlex z kilkoma kontenerami, jest dziś posegmentowaną siecią z własnym routerem, zarządzalnym switchem, NAS-em, SIEM-em, stosem monitoringu, CMDB i backupami off-site.

> **Uwaga:** Repozytorium zawiera wyłącznie dokumentację. Nie ma tu haseł, kluczy, planu adresacji, nazw hostów, wersji oprogramowania ani plików konfiguracyjnych. Szczegóły topologii są celowo uogólnione.

---

## Obecna architektura

```mermaid
flowchart LR
    ISP["ISP<br/>(HFC/DOCSIS)"] --> FW["OPNsense<br/>firewall / router"]
    FW --> SW["Switch zarządzalny<br/>(Omada)"]
    FW -. "łącze out-of-band" .- LAP["Laptop admina"]
    SW --> PVE["Host Proxmox VE<br/>LXC + VM"]
    SW --> NAS["TrueNAS SCALE<br/>NAS"]
    SW --> AP["Punkt dostępowy<br/>SSID → VLAN"]
    SW --> CL["Klienci przewodowi"]
    PVE <-. "dedykowana ścieżka L2 do storage" .-> NAS
    UPS["UPS + NUT"] -. zasilanie .- FW & SW & PVE & NAS & AP
```

Trzy fizyczne maszyny, jeden switch zarządzalny, jeden punkt dostępowy, osiem VLAN-ów, jeden UPS.

| Rola | Platforma |
|------|-----------|
| Hypervisor | Proxmox VE na Dell OptiPlex 7040 SFF (i5-6500, 32 GB DDR4, 1 TB NVMe) |
| Firewall / router | OPNsense na bezwentylatorowym mini-PC (Intel N150, 2.5 GbE) |
| Storage | TrueNAS SCALE na samodzielnie złożonym NAS-ie (płyta mini-ITX z N150, 6× SATA, obudowa na 8 dysków hot-swap, ZFS) |
| Przełączanie | Switch zarządzalny TP-Link Omada (2.5 GbE + SFP+), kontroler hostowany lokalnie |
| Wi-Fi | Punkt dostępowy TP-Link Omada, mapowanie SSID → VLAN |
| Zasilanie | UPS line-interactive z czystym sinusem i NUT - hypervisor jako master, firewall i NAS jako klienci sieciowi, etapowe wyłączanie |
| Pomiar energii | Gniazdko z pomiarem mocy zintegrowane z Home Assistant |

Usługi działają głównie jako **nieuprzywilejowane kontenery LXC** z Docker Compose w środku. Pełne **maszyny wirtualne** są używane tylko tam, gdzie naprawdę potrzebna jest izolacja na poziomie jądra - np. dla SIEM-a, którego indexer wymaga strojenia parametrów jądra całego hosta (niebezpieczne przy kontenerze współdzielącym kernel), oraz dla Home Assistant OS.

---

## Segmentacja sieci

Sieć podzielona jest na osiem VLAN-ów, każdy z własną podsiecią, zakresem DHCP i polityką firewalla. Cały routing między VLAN-ami odbywa się na OPNsense; switch obsługuje wyłącznie warstwę 2.

| VLAN | Przeznaczenie |
|------|---------------|
| **Admin** | Wyłącznie dostęp administracyjny - ukryty SSID i jeden dedykowany port przewodowy. Z założenia nie działają tu żadne usługi. |
| **Home** | Urządzenia domowników. Dostęp do internetu i do określonego zestawu usług self-hosted; nic poza tym. |
| **IoT** | Niezaufane urządzenia smart. Wymuszony DNS, brak ruchu lateralnego - tylko jeden wąski wyjątek w stronę hosta automatyki domowej. |
| **Guest** | Wi-Fi dla gości. Internet i wymuszony DNS, pełna izolacja od wszystkich segmentów wewnętrznych. |
| **Services** | Wszystkie kontenery LXC i VM oraz interfejs zarządzania hypervisorem. |
| **DMZ** | Zarezerwowany pod przyszłe usługi wystawione do internetu; domyślnie odizolowany. |
| **Lab** | Izolowany segment na potrzeby studiów - pipeline'y CI/CD, celowo podatne cele do pentestów i laboratorium domeny Active Directory (DC, OU, GPO) do nauki administracji domeną Windows. Reszta sieci nie ufa niczemu z tego segmentu. |
| **Storage** | Tylko NAS. Hypervisor ma tu drugi interfejs, więc ruch do storage przełączany jest w warstwie 2, zamiast przechodzić przez router. Udziały plikowe działają wyłącznie po NFSv4 i są wyeksportowane tylko do hypervisora. |

Do tego dedykowane **łącze zarządzania out-of-band** - bezpośrednie połączenie punkt-punkt z laptopa do firewalla, całkowicie z pominięciem switcha. Istnieje po to, żeby błędna konfiguracja switcha czy zmiana VLAN-ów nigdy nie odcięła mnie od własnej sieci. Kilka razy już się opłaciło.

### Polityka firewalla - dwie warstwy

**Warstwa 1 - OPNsense (między segmentami).** Każdy interfejs ma ten sam schemat reguł:

```
1. pass    → jawne wyjątki (tylko to, czego segment naprawdę potrzebuje)
2. reject  → wszystkie pozostałe sieci wewnętrzne
3. pass    → internet
```

**Warstwa 2 - firewall Proxmoxa (wewnątrz segmentu Services).** Sama segmentacja nie powstrzyma przejętego kontenera przed komunikacją z sąsiadami w tym samym VLAN-ie. Dlatego niemal każda usługa ma własny firewall hosta z domyślnym deny, zbudowany z wielokrotnie używanych IP setów (hosty administracyjne, reverse proxy, monitoring, zarządzanie kontenerami, storage) i wspólnej bazowej grupy bezpieczeństwa. Kontener przyjmuje ruch tylko od ról, które faktycznie go potrzebują - np. port webowy tylko od reverse proxy, port eksportera tylko od hosta monitoringu.

Świadome decyzje stojące za tym układem:

- **`reject` zamiast `block` dla ruchu wewnętrznego** - klient dostaje natychmiastową odmowę zamiast czekać na timeout. `block` zostaje po stronie WAN, gdzie cisza jest właściwą odpowiedzią.
- **Domyślne deny wszędzie, wyjątki per port.** Scrapowanie metryk, DNS, udziały plikowe i zadania synchronizacji to osobne, wąskie reguły, a nie zbiorcze „allow".
- **Płaszczyzny zarządzania są niedostępne z segmentów użytkowników.** GUI/SSH firewalla i SSH hypervisora są blokowane z VLAN-ów innych niż administracyjny, a panele administracyjne dodatkowo ograniczają listy dostępu na reverse proxy.
- **Użytkownicy łączą się z usługami tylko po nazwie.** Wszystko idzie przez reverse proxy po HTTPS; bezpośredni dostęp po IP:port jest filtrowany.
- **DNS jest wymuszony, a nie sugerowany.** Każdy zakres DHCP - i każdy kontener - wskazuje na wewnętrzny resolver, a reguły firewalla ograniczają, dokąd może trafiać ruch DNS.

---

## Usługi

### Infrastruktura podstawowa

| Usługa | Rola |
|--------|------|
| **AdGuard Home** | Filtrowanie DNS dla całej sieci i rozwiązywanie nazw wewnętrznych, wymuszone w każdym VLAN-ie |
| **Nginx Proxy Manager** | Reverse proxy i jedyny punkt wejścia - wszystkie usługi po nazwie hosta przez HTTPS; sam zarządza certyfikatem wildcard |
| **Omada Controller** | Zarządzanie switchem i punktem dostępowym (lokalnie, nie w chmurze) |
| **Tailscale (na OPNsense)** | Zdalny dostęp oparty na WireGuard z 2FA, działający na firewallu jako subnet router - jedyna droga do labu z zewnątrz. Tailnet jest współdzielony z kilkoma znajomymi z ACL-ami per użytkownik: mają dostęp tylko do wybranych usług po nazwie, a porty administracyjne są zarezerwowane dla mojego konta |

### Bezpieczeństwo i widoczność

| Usługa | Rola |
|--------|------|
| **Wazuh SIEM** | Dedykowana VM, single-node. Agenty na hypervisorze, firewallu, wybranych kontenerach o wysokiej wartości (menedżer haseł, reverse proxy, storage plików, CMDB, automatyzacja mediów) i na mojej stacji z Windows z Sysmonem. Służy do analizy logów, FIM i trwającego projektu detection engineering - własne reguły piszę dopiero po zebraniu prawdziwych logów i zweryfikowaniu ich w `wazuh-logtest`, celując w niski odsetek false positive. Pierwsze własne reguły wykrywają nieudane logowania do hypervisora - zarówno na etapie hasła (root i zwykłe konta), jak i drugiego składnika TOTP |
| **Suricata** | IDS na firewallu, analizujący ruch przechodzący przez OPNsense |
| **Nmap** | Weryfikacja reguł firewalla z prawdziwych pozycji wewnątrz każdego segmentu - co jest faktycznie osiągalne, a nie co twierdzi tabela reguł |
| **ClamAV** | Cykliczne skanowanie storage synchronizacji plików z automatycznym usuwaniem wykrytych plików i powiadomieniem przy następnym logowaniu |

### Monitoring i obserwowalność

| Usługa | Rola |
|--------|------|
| **Prometheus** | Metryki z hosta, każdego kontenera, firewalla i NAS-a |
| **Grafana** | Dashboardy odpowiadające grupom reguł alertów |
| **Alertmanager** | Kierowanie alertów na dedykowany kanał powiadomień |
| **node_exporter / cAdvisor** | Metryki zasobów hosta, kontenerów i maszyn wirtualnych |
| **smartctl_exporter** | Stan SMART, temperatura i zużycie **każdego fizycznego dysku** na wszystkich trzech maszynach (NVMe + SATA) |
| **graphite_exporter** | Most między natywnym raportowaniem NAS-a a Prometheusem (stan puli ZFS, ARC, obciążenie) |
| **Uptime Kuma** | Sprawdzanie dostępności na poziomie usług |
| **NUT** | Stan UPS-a, czas podtrzymania i skoordynowane wyłączanie |

Alerty są pogrupowane według domen - dostępność, zasoby hosta, kontenery, SMART dysków, firewall, NAS - z progami dostrojonymi na podstawie realnych incydentów, a nie wartości domyślnych. Rozszerzony zestaw reguł obejmuje błędy NVMe (spare/media errors), realokowane i oczekujące sektory SATA, OOM kille, systemy plików przełączone w read-only, przewidywane zapełnienie dysku i nieoczekiwane restarty. Pipeline alertów **monitoruje sam siebie**: dostępność Alertmanagera, nieudane powiadomienia, błędy ewaluacji reguł i przeładowania konfiguracji generują alerty. Alerty zależne od NAS-a odpalają się tylko wtedy, gdy NAS faktycznie działa. Każda zmiana reguł przechodzi przez `promtool` przed przeładowaniem na gorąco.

### Zarządzanie aktualizacjami

Obrazy kontenerów śledzi **What's Up Docker** w trybie tylko-powiadomień. Odczytuje zdalne hosty Dockera przez **socket proxy tylko do odczytu** (brak jakiegokolwiek API zapisu), a każde z nich przyjmuje połączenia wyłącznie od skanera. Aktualizacje zatwierdzam i wdrażam **ręcznie, per kontener**, przez Portainera. Zastąpiło to w pełni automatyczne aktualizacje Watchtowera - chcę sam decydować, kiedy usługa się zmienia.

### Dokumentacja

| Usługa | Rola |
|--------|------|
| **NetBox** | CMDB jako źródło prawdy: sprzęt aż do poziomu komponentów, interfejsy, okablowanie, VLAN-y, prefiksy i adresy IP. Dane o VM/kontenerach i firewallu synchronizowane automatycznie z Proxmoxa i OPNsense według harmonogramu, z rotowanymi zrzutami bazy |

### Aplikacje

| Usługa | Rola |
|--------|------|
| **Vaultwarden** | Menedżer haseł self-hosted z własnym, osobnym, szyfrowanym backupem |
| **Seafile** | Synchronizacja plików self-hosted ze skanowaniem ClamAV |
| **Jellyfin** | Serwer multimediów ze sprzętowym transkodowaniem na iGPU; media montowane z NAS-a tylko do odczytu. Serwuje też muzykę dla klientów webowych i mobilnych |
| **Automatyzacja mediów** | Pakiet *arr + Seerr do zarządzania biblioteką i zgłoszeń |
| **Home Assistant** | Monitoring zużycia energii przez lab (moc, koszt, historia) i dane z UPS-a |
| **Zestaw narzędzi** | Stirling-PDF, IT-Tools, ConvertX - celowo wyspecjalizowane narzędzia zamiast jednej aplikacji „do wszystkiego" |
| **PriceBuddy** | Self-hosted śledzenie cen przy zakupach sprzętu |
| **Portainer** | Zarządzanie kontenerami i ręczne zatwierdzanie aktualizacji na wszystkich hostach |
| **Homarr** | Dashboard usług |

---

## Praktyki bezpieczeństwa

- **Dwuwarstwowe domyślne deny** - między VLAN-ami na firewallu oraz firewalle hostów per usługa wewnątrz segmentu Services
- **Wykrywanie włamań** - Suricata jako IDS na firewallu, detekcje nieudanych uwierzytelnień w SIEM
- **Żadnych otwartych portów przychodzących.** Zdalny dostęp wyłącznie przez Tailscale z 2FA i ACL-ami per użytkownik
- **Utwardzone SSH na każdym hoście** - tylko klucze, brak bezpośredniego logowania na roota, TOTP jako drugi składnik tam, gdzie to możliwe
- **2FA w panelu webowym hypervisora**, klucze odzyskiwania przechowywane offline
- **Panele administracyjne ograniczone podwójnie** - regułami firewalla i listami dostępu na reverse proxy
- **Socket Dockera nigdy nie jest montowany bezpośrednio** - socket proxy z filtrowaniem lub tylko do odczytu udostępniają wyłącznie potrzebne sekcje API
- **Publicznie zaufany TLS wewnątrz sieci** - certyfikat wildcard dla zarejestrowanej domeny przez DNS-01, wystawiany i automatycznie odnawiany przez reverse proxy; GUI firewalla ma własny certyfikat ACME z osobnym, wąsko ograniczonym tokenem API DNS (zastąpiło to wcześniejsze własne CA, które wymagało instalowania prywatnego roota na każdym urządzeniu)
- **Pokrycie SIEM hostów o wysokiej wartości**, z FIM na sekretach, reverse proxy i storage plików użytkowników
- **Automatyczne aktualizacje bezpieczeństwa** na wszystkich hostach; aktualizacje aplikacji przeglądane ręcznie
- **Ścieżka zarządzania out-of-band** niezależna od warstwy przełączania
- **Sekrety poza kontrolą wersji** - to repozytorium to wyłącznie dokumentacja

---

## Strategia backupu

| Warstwa | Podejście |
|---------|-----------|
| **Off-site** | Cotygodniowa, szyfrowana wysyłka backupów kontenerów/VM do Backblaze B2 własnym skryptem rclone - weryfikacja sum kontrolnych, retencja egzekwowana tylko po w pełni udanym przebiegu |
| **Przetestowane odtwarzanie** | Podczas migracji dysku hypervisora każdy kontener został odtworzony z backupu - backupy są sprawdzone, a nie zakładane |
| **Izolacja** | Menedżer haseł ma własny bucket, harmonogram i szyfrowanie, niezależne od głównego zadania |
| **SIEM** | Planowany backup samej konfiguracji - dane indexera nie są warte kopii całej VM |
| **Storage masowy** | ZFS na NAS-ie; dane niezastąpione (zdjęcia) dodatkowo trafiają na osobny dysk i do chmury |
| **Konfiguracja** | Konfiguracje firewalla, switcha i kontrolera eksportowane po każdej sesji zmian; baza CMDB zrzucana z rotacją |

---

## Energia i hałas

Lab stoi w sypialni, więc waty i decybele to realne ograniczenia:

- Cały lab jest mierzony gniazdkiem z pomiarem mocy w Home Assistant (ok. 2,5 kWh dziennie łącznie)
- Governor CPU i preferencja energy-performance dostrojone pod efektywność w spoczynku na hypervisorze; interwały zbierania metryk kontenerów wydłużone
- Dyski HDD w NAS-ie usypiają się przy bezczynności, a logi trzymane są na SSD, żeby ich nie wybudzać
- Wentylatory NAS-a wymienione na ciche modele PWM i sterowane krzywymi w BIOS-ie zamiast kruchych skryptów na poziomie systemu

---

## Czego się nauczyłem

Lab istnieje po to, żeby zdobywać doświadczenie, które przychodzi tylko wtedy, gdy psujesz coś, co potem sam musisz naprawić.

**Kolejność operacji ma większe znaczenie niż poprawność stanu końcowego.** Zmiana przypisań VLAN na portach switcha przed przeniesieniem VLAN-u zarządzającego samego switcha odcięła mi zdalny dostęp do urządzenia - choć płaszczyzna danych dalej przekazywała ruch bez zarzutu. Najpierw przenoś płaszczyznę zarządzania, zawsze, i nigdy nie polegaj na ścieżce, którą właśnie modyfikujesz.

**Narzędzia diagnostyczne potrafią kłamać przez przemilczenie.** Godziny poszły na trzy kolejne błędne hipotezy, bo przechwytywanie pakietów filtrowało po tagach VLAN - co po cichu ukrywa ruch nietagowany, czyli dokładnie to, co się działo. Teraz pierwsze przechwycenie jest zawsze bez filtra.

**Czytaj rzeczywisty stan, zamiast wnioskować go z drugiego końca kabla.** Prawdziwa konfiguracja portów switcha była dostępna przez cały czas. Zgadywanie jej z zachowania routera było wolniejsze i błędne.

**Weryfikacja musi pochodzić z miejsca, które faktycznie może zawieść.** Testowanie izolacji z interfejsu z regułą pass-any niczego nie dowodzi. Każdy segment jest sprawdzany z prawdziwego klienta wewnątrz niego.

**Najgroźniejsze są ciche błędy konfiguracji.** Alias firewalla wskazujący na złą sieć sprawił, że jeden VLAN był po cichu wyłączony ze wszystkich reguł izolacji - w tabeli reguł wszystko wyglądało poprawnie. Aliasy weryfikuję teraz po tym, na co faktycznie się rozwiązują, a nie po nazwie.

**Alert, który nie może się odpalić, jest gorszy niż brak alertu.** Audyt pokazał, że krytyczna reguła „pula ZFS zdegradowana" nigdy nie miała żadnych danych - kolektor, który ją zasilał, był wyłączony na NAS-ie - a reguły zdrowia dysków świeciły na zielono tylko dlatego, że scrapowany był jeden dysk z pięciu. Obie były „zdrowe", bo nie było czego ewaluować. Teraz sprawdzam, czy za każdym alertem stoją żywe dane, a pipeline alertów monitoruje sam siebie.

**Backupy psują się po cichu.** Po migracji hosta narzędzie do wysyłki po prostu nie było już zainstalowane i backupy off-site nie wykonywały się przez około tydzień, czego nikt nie zauważył. Weryfikacja przebiegów backupu jest teraz pierwszym punktem na roadmapie monitoringu.

**Jeden właściciel na certyfikat.** Certyfikat serwowany jako statyczna kopia wygasł, mimo że wystawca odnowił go na czas - nic nie skopiowało nowych plików. Odnawianie i serwowanie odbywają się teraz w tym samym miejscu.

**Zmiany utwardzające wymagają sprawdzenia zależności.** Wyłączenie NFSv3 wyglądało na czysty zysk dla bezpieczeństwa, dopóki hypervisor nie oznaczył storage jako offline - jego healthcheck po cichu polegał na usłudze z v3. Rozwiązaniem była jawna wersja protokołu w definicji storage, a nie wycofanie utwardzenia.

**Twarde montowania i uśpiony NAS się nie lubią.** Przy wyłączonym NAS-ie twardy mount NFS zostawiał procesy w nieprzerywalnym uśpieniu, a wyścig w liczeniu obciążenia w jądrze wypychał load average hosta w tysiące - przez co load average przestał być wiarygodnym sygnałem. Pomogły miękkie montowania, wyłączanie storage na czas, gdy NAS nie działa, i zawężenie zakresu alertu.

**Asymetryczny routing psuje rzeczy sporadycznie.** Klient UPS na NAS-ie zrywał połączenie co ~40 sekund, bo odpowiedzi wracały inną drogą przez router. Przeniesienie go na bezpośrednią ścieżkę L2 do storage rozwiązało problem na dobre.

---

## Roadmapa

- [x] Segmentacja VLAN z polityką firewalla per segment
- [x] Dedykowany firewall/router zamiast urządzenia od ISP
- [x] Automatyczne, przetestowane pod kątem odtwarzania backupy off-site
- [x] Scentralizowany monitoring i alerty, w tym samomonitorowanie pipeline'u alertów
- [x] Monitoring SMART każdego fizycznego dysku
- [x] Publicznie zaufany wewnętrzny TLS z automatycznym odnawianiem
- [x] CMDB jako źródło prawdy (NetBox) z automatyczną synchronizacją z Proxmoxa i OPNsense
- [x] SIEM (Wazuh) z agentami na hostach o wysokiej wartości
- [x] Firewall hosta per usługa wewnątrz segmentu Services
- [x] Suricata jako IDS na firewallu
- [x] Izolowany segment laboratoryjny na potrzeby studiów
- [x] Śledzenie aktualizacji w trybie powiadomień z ręcznym zatwierdzaniem per kontener
- [ ] Rozszerzyć firewall hosta na pozostałe węzły infrastruktury
- [ ] Dokończyć HTTPS end-to-end między reverse proxy a backendami (kluczowe usługi gotowe), z weryfikacją certyfikatów
- [ ] Zastąpić Tailscale WireGuardem na OPNsense - prawdziwe adresy źródłowe klientów dla precyzyjniejszych reguł administracyjnych i dokładniejszych danych w SIEM
- [ ] Zenarmor na firewallu i korelacja alertów Suricaty w Wazuh
- [ ] Skanowanie podatności z OpenVAS / Greenbone
- [ ] Monitoring weryfikacji backupów i sondy wygasania certyfikatów TLS
- [ ] Rozbudowa NAS-a do puli RAIDZ1 z 3 dysków, a potem wdrożenie Immich do backupu zdjęć
- [ ] Zapełnić segment DMZ usługami wystawionymi do internetu (własny resolver DNS i ścieżka reverse proxy)
- [ ] Zarządzanie sekretami - przejście z plików env na prawdziwy magazyn sekretów
- [ ] Repozytorium Git jako źródło prawdy dla wszystkich stacków Compose, a później CI/CD dla samej infrastruktury
- [ ] Konsolidacja w szafie rack

---

## Dlaczego

Jestem studentem informatyki i pracuję jako młodszy analityk SOC (L1) w środowisku usług zarządzanego bezpieczeństwa. Czytanie o segmentacji sieci to nie to samo, co odcięcie się od własnego switcha o 23:00 i odzyskiwanie dostępu przez konsolę szeregową. W tym labie teoria jest weryfikowana - i tu dowiaduję się, które jej części naprawdę zrozumiałem. Lab będzie też podstawą mojej pracy inżynierskiej.

---

## Autor

[@your-github-username](https://github.com/your-github-username)
