# Lab 6 - Wprowadzenie do CLI

## Zadanie 1 - Konfiguracja adresów IP na routerze i komputerach (Packet Tracer)

**Polecenie:** odtworzyć układ z routerem 2911 i trzema komputerami, skonfigurować adresy IP (po jednej sieci na każde połączenie: `192.168.0.0/24`, `192.168.1.0/24`, `192.168.2.0/24`), sprawdzić łączność komputerów z routerem i między sobą oraz porównać `show ip interface` z `show ip interface brief`.

### 1. Topologia

Router 2911 połączony bezpośrednio z trzema komputerami (PC1, PC2, PC3), każde połączenie to osobna sieć /24.

Plik projektu Packet Tracera: [zad1.pkt](zad1.pkt) (można otworzyć i sprawdzić całą konfigurację).

![Topologia](images/topology.png)

### 2. Plan adresacji

Interfejsom routera nadałem **ostatni adres użyteczny w sieci** (adres rozgłoszeniowy minus 1, czyli `.254`), a komputerom pierwszy adres (`.1`).

| Urządzenie | Interfejs | Sieć | Adres IP | Maska | Brama domyślna |
|------------|-----------|------|----------|-------|----------------|
| Router | Gi0/0 | 192.168.0.0/24 | 192.168.0.254 | 255.255.255.0 | - |
| Router | Gi0/1 | 192.168.1.0/24 | 192.168.1.254 | 255.255.255.0 | - |
| Router | Gi0/2 | 192.168.2.0/24 | 192.168.2.254 | 255.255.255.0 | - |
| PC1 | FastEthernet0 | 192.168.0.0/24 | 192.168.0.1 | 255.255.255.0 | 192.168.0.254 |
| PC2 | FastEthernet0 | 192.168.1.0/24 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC3 | FastEthernet0 | 192.168.2.0/24 | 192.168.2.1 | 255.255.255.0 | 192.168.2.254 |

### 3. Konfiguracja interfejsów routera (CLI)

Przed konfiguracją wszystkie interfejsy są wyłączone i bez adresu (`administratively down`). Poniżej pełny przebieg konfiguracji routera w CLI

```
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES unset  administratively down down 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
Router(config)#int g0/0
Router(config-if)#ip add 192.168.0.254 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#int g0/1
Router(config-if)#ip add 192.168.1.254 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#int g0/2
Router(config-if)#ip add 192.168.2.254 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#
Router(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.0.254   YES manual up                    up 
GigabitEthernet0/1     192.168.1.254   YES manual up                    up 
GigabitEthernet0/2     192.168.2.254   YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
Router(config)#
```

`no shutdown` jest konieczne, bo interfejsy routera Cisco są domyślnie wyłączone. Dopiero po jego użyciu i nadaniu adresu `show ip interface brief` pokazuje stan `up/up` dla `Gi0/0`, `Gi0/1` i `Gi0/2` (metoda `manual`, bo adresy ustawiłem ręcznie). Interfejs `Vlan1` zostaje nieużywany. Komenda `do wr` zapisuje konfigurację do pamięci.

### 4. Statyczne adresy IP na komputerach

Na każdym komputerze: zakładka **Config → FastEthernet0**, tryb **Static**, wpisany adres IPv4 i maska.

| PC1 | PC2 | PC3 |
|-----|-----|-----|
| ![PC1](images/pc1_static_ip.png) | ![PC2](images/pc2_static_ip.png) | ![PC3](images/pc3_static_ip.png) |

### 5. Test łączności bez bramy domyślnej

**Ping między komputerami z różnych sieci się nie udał.** PC3 (192.168.2.1) pingujący PC1 (192.168.0.1) dostał 4 razy `Request timed out`. Komputer nie miał skonfigurowanej bramy domyślnej, więc nie wiedział, dokąd wysłać pakiet przeznaczony do innej sieci.

![Ping bez bramy domyślnej](images/ping_error_between_pcs.png)

**Ping do routera w tej samej sieci działa.** PC3 pinguje interfejs routera `192.168.2.254` (4/4 odpowiedzi, TTL=255, czyli wartość domyślna routera), a router pinguje PC3 (`ping 192.168.2.1`, 5/5, `!!!!!`). Na zrzucie widać też `show ip interface brief` ze wszystkimi trzema interfejsami w stanie `up/up`.

![Ping komputer - router](images/ping_pc_and_router.png)

Komputer i router w jednej sieci komunikują się bezpośrednio (warstwa 2), więc brama domyślna nie jest do tego potrzebna.

### 6. Ustawienie bramy domyślnej

Na każdym komputerze: **Config → Settings → Default Gateway** ustawiona na adres interfejsu routera z jego sieci.

| PC1 (192.168.0.254) | PC2 (192.168.1.254) | PC3 (192.168.2.254) |
|---------------------|---------------------|---------------------|
| ![Brama PC1](images/default_gateway_pc1.png) | ![Brama PC2](images/default_gateway_pc2.png) | ![Brama PC3](images/default_gateway_pc3.png) |

### 7. Test łączności po ustawieniu bramy

Ping z PC2 (192.168.1.1) do PC1 (192.168.0.1) przez router: pierwszy pakiet zginął (`Request timed out`), kolejne trzy doszły (3/4, 25% strat).

![Ping między komputerami po naprawie](images/fixed_ping_between_pcs.png)

**Dlaczego pierwszy pakiet ICMP Echo Request nie doszedł?** Na początku tablice ARP urządzeń były puste. PC2 nie znał adresu MAC bramy (routera), więc najpierw musiał wysłać zapytanie ARP, a router również musiał użyć ARP, żeby poznać adres MAC PC1. Zanim ARP się zakończył, upłynął czas oczekiwania na odpowiedź i pakiet zaliczył timeout. Kolejne pakiety poszły już z wypełnionymi tablicami ARP, więc przeszły bez problemu.

Odpowiedzi mają **TTL=127**: komputery z Packet Tracera wysyłają pakiety z TTL=128, a router przy przekazywaniu pakietu między sieciami zmniejszył go o 1. To potwierdza, że ruch przechodzi przez router. Przy pingu do samego routera (punkt 5) było TTL=255, bo odpowiadał sam router.

### 8. `show ip interface` a `show ip interface brief`

```
Router# show ip interface
Router# show ip interface brief
```

- `show ip interface` jest **bardziej szczegółowe**: dla każdego interfejsu pokazuje m.in. adres z maską, adres rozgłoszeniowy, MTU, ustawienia ACL, proxy ARP i ICMP redirects.
- `show ip interface brief` jest **bardziej czytelne** i wygodniejsze podczas konfiguracji: jedna linia na interfejs (adres IP, metoda przypisania, status i stan protokołu), więc od razu widać, czy interfejsy mają adresy i są `up/up`.

### 9. Wnioski

- Interfejs routera trzeba skonfigurować (`ip address`) i włączyć (`no shutdown`), inaczej nie działa.
- Komunikacja w jednej sieci nie wymaga bramy domyślnej, komunikacja między sieciami już tak.
- Brama domyślna to adres interfejsu routera w sieci danego komputera.
- Pierwszy pakiet w nowej komunikacji bywa gubiony przez rozpoznawanie adresów MAC (ARP).
