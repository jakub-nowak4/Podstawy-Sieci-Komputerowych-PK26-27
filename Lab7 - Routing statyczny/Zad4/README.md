# Lab 7 - Podstawy Sieci Komputerowych 2026/27 GL03

## Zadanie 4 - Routing statyczny i trasa domyślna na trzech routerach (Packet Tracer)

**Polecenie:** odtworzyć model z rysunku i go skonfigurować (urządzenia nazwać zgodnie z rysunkiem, komenda `hostname`), ustawić routing statyczny pomiędzy routerami w oparciu o adresy IP interfejsów i przetestować sieć. Następnie w tablicy routera R1 zastąpić wpis dotyczący sieci `192.168.1.0` wpisem z adresem `0.0.0.0` i maską `0.0.0.0` (trasa domyślna) oraz podmienić konfiguracje startowe aktualnymi konfiguracjami urządzeń.

### 1. Topologia

Trzy routery 2911 (R1, R2, R3) połączone łączami punkt-punkt `/30`. Na krańcach znajdują się dwie sieci LAN, każda z przełącznikiem 2960-24TT (S1, S2) i jednym komputerem (PC1, PC2).

![Topologia](images/topology.png)

Plik projektu Packet Tracera: [zad4.pkt](zad4.pkt) (można otworzyć i sprawdzić całą konfigurację).

### 2. Plan adresacji

| Urządzenie | Interfejs | Sieć | Adres IP | Maska | Brama domyślna |
|------------|-----------|------|----------|-------|----------------|
| R1 | G0/0 (do S1) | 192.168.4.0/24 | 192.168.4.254 | 255.255.255.0 | - |
| R1 | G0/1 (do R2) | 192.168.6.0/30 | 192.168.6.1 | 255.255.255.252 | - |
| R2 | G0/0 (do R1) | 192.168.6.0/30 | 192.168.6.2 | 255.255.255.252 | - |
| R2 | G0/1 (do R3) | 192.168.3.0/30 | 192.168.3.1 | 255.255.255.252 | - |
| R3 | G0/0 (do R2) | 192.168.3.0/30 | 192.168.3.2 | 255.255.255.252 | - |
| R3 | G0/1 (do S2) | 192.168.1.0/24 | 192.168.1.254 | 255.255.255.0 | - |
| PC1 | FastEthernet0 | 192.168.4.0/24 | 192.168.4.10 | 255.255.255.0 | 192.168.4.254 |
| PC2 | FastEthernet0 | 192.168.1.0/24 | 192.168.1.20 | 255.255.255.0 | 192.168.1.254 |

Routerom w sieciach LAN nadałem ostatni adres użyteczny (`.254`, czyli broadcast minus 1). W sieciach łączących routery (`/30`) mamy po dwa adresy dla hostów: `192.168.6.1 - 192.168.6.2` oraz `192.168.3.1 - 192.168.3.2`.

### 3. Konfiguracja routerów

Na każdym routerze zmieniłem nazwę (`hostname`), nadałem adresy interfejsom (`ip address`), włączyłem je (`no shutdown`) i zapisałem konfigurację (`do wr`). Sprawdziłem stan interfejsów komendą `show ip interface brief`. Pełne zapisy sesji (razem z trasami z kolejnych punktów) są w plikach [r1_commands.txt](r1_commands.txt), [r2_commands.txt](r2_commands.txt) i [r3_commands.txt](r3_commands.txt).

Dopóki sąsiedni router nie jest skonfigurowany, interfejs łączący routery ma stan `up/down` (np. `G0/1` na R1 zaraz po konfiguracji). Po skonfigurowaniu drugiej strony łącza przechodzi w `up/up`.

**Przykładowa konfiguracja routera (R1):**

```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip address 192.168.4.254 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#interface gigabitEthernet 0/1
R1(config-if)#ip address 192.168.6.1 255.255.255.252
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#do write
R1(config)#do show ip interface brief
```

### 4. Konfiguracja przełączników

Na S1 i S2 zmieniłem nazwę i wyłączyłem nieużywane porty `Fa0/3 - Fa0/24` (`shutdown`), oznaczając je opisem `## not in use ##`. Używane są `Fa0/1` i `Fa0/2` (komputer i router). Zapisy sesji: [s1.txt](s1.txt) i [s2.txt](s2.txt).

**Przykładowa konfiguracja przełącznika (S1):**

```
Switch>enable
Switch#configure terminal
Switch(config)#hostname S1
S1(config)#interface range fastEthernet 0/3 - 24
S1(config-if-range)#shutdown
S1(config-if-range)#description ## not in use ##
S1(config-if-range)#do write
```

### 5. Konfiguracja komputerów

Na każdym komputerze ustawiłem statyczny adres IP z maską (**Config → FastEthernet0**) oraz bramę domyślną (**Config → Settings**), będącą adresem routera z sieci komputera.

| | Adres IP i maska | Brama domyślna |
|--|------------------|----------------|
| PC1 | ![PC1 - IP](images/pc1_static_ip.png) | ![PC1 - brama](images/pc1_default_gateway.png) |
| PC2 | ![PC2 - IP](images/pc2_static_ip.png) | ![PC2 - brama](images/pc2_default_gateway.png) |

### 6. Test bez routingu: ping nie działa

PC1 pinguje PC2 (`192.168.1.20`): 4 razy `Destination host unreachable`, a odpowiada **adres `192.168.4.254`, czyli R1**.

![Ping bez routingu](images/pc1_ping_error.png)

Pakiet dociera do bramy domyślnej (R1), ale ten nie ma w tablicy routingu trasy do sieci `192.168.1.0/24`. Zna tylko sieci podłączone bezpośrednio (`192.168.4.0/24` i `192.168.6.0/30`), więc odrzuca pakiet i odsyła ICMP *Destination host unreachable*. To samo dotyczy R2 i R3, które też znają tylko własne sieci.

### 7. Routing statyczny

Każdy router musi znać drogę do sieci LAN, których nie ma przy sobie, i to w obu kierunkach. Składnia: `ip route <adres_sieci> <maska> <następny skok>`, gdzie następny skok to adres sąsiedniego routera po drugiej stronie łącza.

| Router | Sieć docelowa | Następny skok | Komenda |
|--------|---------------|---------------|---------|
| R1 | 192.168.1.0/24 | 192.168.6.2 (R2) | `ip route 192.168.1.0 255.255.255.0 192.168.6.2` |
| R2 | 192.168.1.0/24 | 192.168.3.2 (R3) | `ip route 192.168.1.0 255.255.255.0 192.168.3.2` |
| R2 | 192.168.4.0/24 | 192.168.6.1 (R1) | `ip route 192.168.4.0 255.255.255.0 192.168.6.1` |
| R3 | 192.168.4.0/24 | 192.168.3.1 (R2) | `ip route 192.168.4.0 255.255.255.0 192.168.3.1` |

R2 leży pośrodku, więc potrzebuje tras do obu sieci LAN (każda w innym kierunku). R1 i R3 potrzebują po jednej trasie do sieci po przeciwnej stronie.

Po dodaniu tras w tablicach routingu pojawiły się wpisy `S` (static) z odległością administracyjną `1` i metryką `0` (`[1/0]`), np. na R2: `S 192.168.1.0/24 [1/0] via 192.168.3.2` oraz `S 192.168.4.0/24 [1/0] via 192.168.6.1`. Wpisy `C` to sieci podłączone bezpośrednio, a `L` (local) to adresy własnych interfejsów routera z maską `/32`.

Po skonfigurowaniu tras ping z PC1 do PC2 działa: 4/4 odpowiedzi, `TTL=125`. Komputer wysyła pakiet z TTL=128, a po drodze każdy z trzech routerów (R1, R2, R3) zmniejszył go o 1.

![Ping po skonfigurowaniu routingu](images/pc1_fixed_ping.png)

Animacja przejścia pakietu przez sieć (tryb Simulation):

![Animacja pingu](images/ping.gif)

### 8. Trasa domyślna na R1

R1 ma tylko jedno wyjście poza własną siecią LAN: łącze do R2. Dlatego zamiast trasy do konkretnej sieci `192.168.1.0/24` można ustawić trasę domyślną, która kieruje do R2 wszystko, czego R1 nie zna. Usunąłem więc trasę statyczną i dodałem trasę domyślną:

```
R1(config)#no ip route 192.168.1.0 255.255.255.0 192.168.6.2
R1(config)#ip route 0.0.0.0 0.0.0.0 192.168.6.2
R1(config)#do wr
```

Adres `0.0.0.0` z maską `0.0.0.0` pasuje do dowolnego adresu docelowego. Router sięga po taką trasę dopiero wtedy, gdy w tablicy nie ma bardziej szczegółowej. Tablica routingu R1 po zmianie (`show ip route`) zawiera już tylko sieci podłączone bezpośrednio i trasę domyślną:

```
Gateway of last resort is 192.168.6.2 to network 0.0.0.0

C       192.168.4.0/24 is directly connected, GigabitEthernet0/0
C       192.168.6.0/30 is directly connected, GigabitEthernet0/1
S*   0.0.0.0/0 [1/0] via 192.168.6.2
```

Wpis `S*` oznacza trasę statyczną będącą kandydatem na trasę domyślną (`Gateway of last resort`). Wpisy `L` (adresy własne interfejsów) pominąłem dla czytelności. Po tej zmianie komunikacja PC1 - PC2 nadal działa. Konfiguracje na wszystkich urządzeniach zapisałem komendą `do wr`, więc konfiguracje startowe są zastąpione aktualnymi.

Trasę domyślną da się zastosować w ten sam sposób na R3, który też ma jedno wyjście (przez `192.168.3.1`). Na R2 sama trasa domyślna nie wystarczy, bo ma dwa różne kierunki i musi wiedzieć, która sieć jest za którym łączem.

### 9. Wnioski

- Bez tras do zdalnych sieci router odrzuca pakiety i odsyła `Destination host unreachable`. Adres nadawcy takiego komunikatu (tu R1) pokazuje, który router nie zna drogi.
- Trasy statyczne trzeba skonfigurować po obu stronach, w obu kierunkach.
- Router leżący pośrodku (R2) potrzebuje osobnej trasy do każdej sieci, która jest za jednym z jego łączy.
- Trasa domyślna (`0.0.0.0/0`) upraszcza konfigurację routerów brzegowych z jednym wyjściem i zastępuje wiele tras jedną.
- `TTL=125` w odpowiedziach potwierdza, że pakiet przeszedł przez trzy routery.
