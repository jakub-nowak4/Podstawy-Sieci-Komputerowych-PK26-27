# Lab 7 - Podstawy Sieci Komputerowych 2026/27 GL03

## Zadanie 1 - Podział sieci 192.168.0.0/24 na dwie podsieci /25, router i przełączniki (Packet Tracer)

**Polecenie:** odtworzyć układ z routerem tego samego modelu (2621XM), podzielić sieć `192.168.0.0/24` na dwie równe podsieci, skonfigurować interfejsy routera i adresy komputerów, sprawdzić, co dzieje się z pakietem wysłanym między komputerami z różnych podsieci, a następnie uzupełnić konfigurację o brakujące elementy.

### 1. Topologia

Router 2621XM połączony z dwoma przełącznikami 2950-24 (SW1 i SW2). Do każdego przełącznika podłączone są cztery komputery, każdy przełącznik obsługuje osobną podsieć.

![Topologia](images/topology.png)

Plik projektu Packet Tracera: [zad1.pkt](zad1.pkt) (można otworzyć i sprawdzić całą konfigurację).

### 2. Podział sieci na podsieci

Sieć `192.168.0.0/24` podzieliłem na **dwie równe podsieci**. Pożyczyłem 1 bit z części hostowej, więc maska zmienia się z `/24` na `/25` (`255.255.255.128`). Każda podsieć ma 2^7 - 2 = 126 adresów dla hostów.

| Podsieć | Adres sieci | Maska | Zakres hostów | Broadcast | Podłączona do |
|---------|-------------|-------|---------------|-----------|----------------|
| Pierwsza | 192.168.0.0/25 | 255.255.255.128 | 192.168.0.1 - 192.168.0.126 | 192.168.0.127 | SW2 (PC1 - PC4) |
| Druga | 192.168.0.128/25 | 255.255.255.128 | 192.168.0.129 - 192.168.0.254 | 192.168.0.255 | SW1 (PC5 - PC8) |

### 3. Plan adresacji

Interfejsom routera nadałem **ostatni adres użyteczny w podsieci** (adres rozgłoszeniowy minus 1), a komputerom kolejne adresy od początku zakresu.

| Urządzenie | Interfejs | Adres IP | Maska | Brama domyślna |
|------------|-----------|----------|-------|----------------|
| Router | Fa0/0 (do SW2) | 192.168.0.126 | 255.255.255.128 | - |
| Router | Fa0/1 (do SW1) | 192.168.0.254 | 255.255.255.128 | - |
| PC1 - PC4 | FastEthernet0 | 192.168.0.1 - 192.168.0.4 | 255.255.255.128 | 192.168.0.126 |
| PC5 - PC8 | FastEthernet0 | 192.168.0.129 - 192.168.0.132 | 255.255.255.128 | 192.168.0.254 |

### 4. Konfiguracja interfejsów routera (CLI)

Każdy interfejs routera leży w innej podsieci i jest bramą dla komputerów ze swojej podsieci. Opis (`description`) wskazuje, do którego przełącznika prowadzi dany interfejs. Poniżej pełny przebieg sesji

```
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int f0/0
Router(config-if)#ip add 192.168.0.126 255.255.255.128
Router(config-if)#no shutdown

Router(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

Router(config-if)#desc
Router(config-if)#description ## to SW2 ##
Router(config-if)#int f0/1

Router(config-if)#ip add 192.168.0.254 255.255.255.128
Router(config-if)#no shutdown

Router(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up

Router(config-if)#desc
Router(config-if)#description ## to SW1 ##
Router(config-if)#do wr
Building configuration...
[OK]
Router(config-if)#
Router(config-if)#exit
Router(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        192.168.0.126   YES manual up                    up 
FastEthernet0/1        192.168.0.254   YES manual up                    up
Router(config)#
```

### 5. Statyczne adresy IP na komputerach

Na każdym komputerze: zakładka **Config → FastEthernet0**, tryb **Static**, wpisany adres IPv4 i maska `255.255.255.128`. Poniżej przykłady po jednym komputerze z każdej podsieci, pozostałe skonfigurowałem analogicznie.

| PC1 (192.168.0.1) | PC5 (192.168.0.129) |
|-------------------|---------------------|
| ![PC1](images/pc1_static_ip.png) | ![PC5](images/pc5_static_ip.png) |

### 6. Konfiguracja przełączników

Na obu przełącznikach zmieniłem nazwę (`hostname`) i **wyłączyłem nieużywane interfejsy** (`shutdown`), oznaczając je opisem `## not in use ##`. Używane porty to `Fa0/1` (połączenie z routerem) oraz `Fa0/2 - Fa0/5` (komputery).

Fragment konfiguracji SW2 (pełny zapis w pliku [sw2_commands.txt](sw2_commands.txt)):

```
Switch>enable
Switch#conf t
Switch(config)#hostname SW2
SW2(config)#int range f0/6 - 24
SW2(config-if-range)#shutdown
SW2(config-if-range)#description ## not in use ##
SW2(config-if-range)#do wr
Building configuration...
[OK]
```

SW1 skonfigurowałem w ten sam sposób (`hostname SW1`, wyłączone `Fa0/6 - Fa0/24`). Przełączniki pracują w warstwie 2, więc nie potrzebują adresu IP, żeby przekazywać ramki między komputerami.

### 7. Test łączności bez bramy domyślnej

- **W tej samej podsieci ping działa.** PC1 pinguje PC4 (`192.168.0.4`): 4/4 odpowiedzi, `TTL=128`. Pakiet nie przechodzi przez router, dlatego TTL nie jest zmniejszony.
- **W innej podsieci ping nie działa.** PC1 pinguje PC5 (`192.168.0.129`): 4 razy `Request timed out`.

![Ping bez bramy domyślnej](images/ping_error.png)

**Co dzieje się z pakietem i dlaczego?** Adresy `192.168.0.1` i `192.168.0.129` leżą wprawdzie w tej samej sieci /24, ale przy masce `/25` PC1 uznaje `192.168.0.129` za adres spoza swojej podsieci. Komputer nie ma skonfigurowanej bramy domyślnej, więc nie wie, dokąd taki pakiet wysłać. Pakiet **nie dociera do routera** i nie przechodzi do drugiej podsieci.

### 8. Ustawienie bram domyślnych

Brakującym elementem była brama domyślna. Na każdym komputerze: **Config → Settings → Default Gateway** ustawiona na adres interfejsu routera z jego podsieci.

| PC1 (brama 192.168.0.126) | PC5 (brama 192.168.0.254) |
|---------------------------|---------------------------|
| ![Brama PC1](images/pc1_default_gateway.png) | ![Brama PC5](images/pc5_default_gateway.png) |

### 9. Test łączności po ustawieniu bramy

Ping z PC1 do PC5 (`192.168.0.129`) przez router: pierwszy pakiet zginął (`Request timed out`), kolejne trzy doszły (3/4, 25% strat), z `TTL=127`.

![Ping po ustawieniu bramy](images/fixed_ping.png)

Animacja pingu z PC1 do PC5:

![Ping PC1 - PC5](images/ping.gif)

**Dlaczego pierwszy pakiet ICMP Echo Request nie doszedł?** Na początku tablice ARP były puste. PC1 nie znał adresu MAC bramy (`192.168.0.126`), więc najpierw wysłał zapytanie ARP, a router musiał użyć ARP, żeby poznać adres MAC PC5. Zanim ARP się zakończył, minął czas oczekiwania i pakiet zaliczył timeout. Kolejne pakiety poszły już z wypełnionymi tablicami ARP.

**Czy pakiet przechodzi przez router?** Tak. `TTL=127` (komputery wysyłają z TTL=128) pokazuje, że router zmniejszył go o 1 przy przekazywaniu pakietu z jednej podsieci do drugiej.

### 10. Wnioski

- Maska `/25` dzieli sieć `/24` na dwie osobne podsieci. Komputery z różnych podsieci mogą mieć adresy z tej samej sieci /24 i nadal potrzebować routera, żeby się porozumieć.
- Komunikacja między podsieciami wymaga bramy domyślnej, czyli adresu interfejsu routera w podsieci danego komputera.
- Każdy interfejs routera musi należeć do innej podsieci.
- Przełączniki działają w warstwie 2 i nie dzielą sieci na podsieci. Nieużywane porty warto wyłączać (`shutdown`).
- Pierwszy pakiet w nowej komunikacji bywa gubiony przez rozpoznawanie adresów MAC (ARP).
