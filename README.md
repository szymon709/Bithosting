# Projekt BitHosting

> Hosting serwerów gier i nie tylko :)

[![Status](https://img.shields.io/badge/status-development-orange)](#fazy-budowy)
[![Website](https://img.shields.io/badge/website-bithosting.pl-blue)](https://bithosting.pl/)

### Czym jest projekt BitHosting?

- Jest to projekt całej infrastruktury potrzebnej do zbudowania prostego hostingu serwerów gier komputerowych i nie tylko.
- Nazwę wymyśliłem jako proste połączenie „bit" (związany z komputerami) oraz „hosting" (jako funkcjonalność projektu).
- Projekt zakłada budowę infrastruktury, zaczynając od samego sprzętu, czyli muszę najpierw mieć odpowiedni komputer/serwer, aby móc ten projekt zbudować. Co za tym idzie, projekt dostarczy dużo wiedzy jak i umiejętności, bo nie tylko zarządzane będą maszyny wirtualne, ale też sam fizyczny sprzęt — trzeba zadbać chociażby o to, by się nie przegrzał.
- Projekt ma kilka charakterów (opisane w skrócie):
    - infrastruktura – zaplanowanie, zbudowanie, skonfigurowanie całej infrastruktury pozwalającej na uruchomienie całego hostingu, m.in. skonfigurowanie VM, sieci itp.
    - aplikacje – gdy infrastruktura będzie gotowa, to będzie kolejny etap na aplikacje: prosta strona internetowa (marketing/oferta/możliwości), aplikacja Paymenter obsługująca płatności oraz aplikacja Pterodactyl obsługująca serwery gier.
    - bezpieczeństwo – chciałbym mocno postawić na bezpieczeństwo w tym projekcie, wykorzystując rozwiązania open-source, takie jak IPS: Snort3 lub Suricata, SIEM: Wazuh.
    - logi i analiza – planuję logować prawie wszystko, co się da: obciążenie serwerów, fizycznego hosta, ruch sieciowy, skanowanie IPv4 przez boty oraz wykrywanie takich skanów.
    - integracja AI – planuję wykonać pewne automatyzacje, wykorzystując systemy AI, i będę testował, w jakim stopniu (w jakich zadaniach) jest ona w stanie zastąpić człowieka.

---

### Krótki komentarz

Projekt jest już skończony funkcjonalnie – można przejrzeć ofertę, założyć konto, kupić serwer i korzystać z niego z całym panelem do zmiany ustawień. <br>
Jednak mimo to wolę przebudować projekt oraz prowadzić obszerną dokumentację, poprzednio głównie testowałem i sprawdzałem **czy to w ogóle zadziała**, bez większego dokumentowania. <br>
Na razie chciałbym się skupić na przebudowie projektu, by znów doprowadzić go do pełni funkcjonalności.

---

### Fazy budowy

Dla ułatwienia podzieliłem projekt na fazy; każda poprzednia faza powinna być ukończona przed startem następnej. **To jest tylko wstępny opis, nie twarde decyzje, których już nie zmienię.**

#### Faza 0: Sprzęt
- Trzeba przygotować fizyczny sprzęt do pracy, spisać jego podzespoły, zbudować, skonfigurować i zainstalować system Proxmox.
- Warto pomyśleć o ustawieniach BIOS, które powinny być skonfigurowane (np. limit temperatury, TDP, prędkość wentylatorów itp.).

#### Faza 1: Infrastruktura
- Wstępna konfiguracja pfSense: firewall, VLAN-y.
- Wybór dystrybucji Linuksa, na których oprę cały projekt:
    - Ubuntu Server
    - pfSense
- Instalacja i pełna konfiguracja template:
    - fail2ban
    - UFW
    - user
    - SSH
    - itd.

#### Faza 2: Konfiguracja aplikacji, środowiska i funkcjonalności
- Sklonowanie odpowiednich templatek, lekki tuning konfiguracji, np. zwiększenie zasobów, dostosowanie UFW, instalacja aplikacji.
- Dostosowanie firewalla w pfSense.

#### Faza 3: Konfiguracja zbierania danych, logów
- Instalacja Grafany i Wazuha.
- Konfiguracja zbierania logów z każdej VM, w tym pfSense i Proxmoxa.

#### Faza 4: Reguły detekcji
- Pierwsze proste reguły detekcji + test, czy działają.

#### Faza 5: Automatyzacja AI
- Automatyzacja lokalnego modelu AI, np. do podsumowania alertów (podsumuje alert, oceni FP/TP itd. oraz da rekomendacje, co można poprawić/zmienić) lub nawet rozwiązywania samemu części problemów.

---

### Zasady

#### 1. Dokumentacja
- Planuję dokumentować każdą decyzję, konfigurację oraz argumentować swoje wybory.