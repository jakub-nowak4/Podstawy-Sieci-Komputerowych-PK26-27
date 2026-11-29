# Lab 7 - Podstawy Sieci Komputerowych 2026/27 GL03

## Zadanie 2 - Rozbudowa układu o drugi router, sieć 10.0.0.0/30 i serwer DHCP (Packet Tracer)

**Polecenie:** rozbudować układ z Zadania 1 o drugi router i dodatkową sieć z puli `172.16.0.0/24`, skonfigurować w niej serwer DHCP, sieć między routerami zaadresować jako `10.0.0.0/30` (w razie braku wejść ethernetowych dodać moduł w zakładce Physical), a na końcu sprawdzić, co dzieje się z pakietem wysłanym między komputerami z pierwszej i ostatniej sieci.

### 1. Topologia

Do układu z Zadania 1 dołączyłem drugi router (R2) połączony z R1 siecią punkt-punkt `10.0.0.0/30`. R2 obsługuje trzecią sieć `172.16.0.0/24` z przełącznikiem SW3 i czterema komputerami (PC9 - PC12), które adresy dostają z serwera DHCP.

![Topologia](images/topology.png)

Plik projektu Packet Tracera: [zad2.pkt](zad2.pkt) (można otworzyć i sprawdzić całą konfigurację).

### 2. Moduł rozszerzający interfejsy

Router 2621XM ma dwa wbudowane interfejsy FastEthernet (`Fa0/0` i `Fa0/1`). Oba routery rozbudowałem w zakładce **Physical** (po wyłączeniu zasilania routera) o moduł z interfejsem FastEthernet. Dzięki temu pojawił się interfejs `Fa1/0`, którego użyłem do połączenia R1 z R2. Na R1 oba wbudowane interfejsy są już zajęte przez sieci z Zadania 1.

### 3. Plan adresacji

| Urządzenie | Interfejs | Sieć | Adres IP | Maska | Uwagi |
|------------|-----------|------|----------|-------|-------|
| R1 | Fa0/0 | 192.168.0.0/25 | 192.168.0.126 | 255.255.255.128 | do SW2 (Zadanie 1) |
| R1 | Fa0/1 | 192.168.0.128/25 | 192.168.0.254 | 255.255.255.128 | do SW1 (Zadanie 1) |
| R1 | Fa1/0 | 10.0.0.0/30 | 10.0.0.1 | 255.255.255.252 | do R2 |
| R2 | Fa1/0 | 10.0.0.0/30 | 10.0.0.2 | 255.255.255.252 | do R1 |
| R2 | Fa0/0 | 172.16.0.0/24 | 172.16.0.254 | 255.255.255.0 | do SW3, brama dla sieci DHCP |
| PC9 - PC12 | FastEthernet0 | 172.16.0.0/24 | z DHCP | 255.255.255.0 | brama `172.16.0.254` |

**Sieć między routerami: `10.0.0.0/30`**

| Adres sieci | Hosty | Broadcast |
|-------------|-------|-----------|
| 10.0.0.0 | 10.0.0.1 - 10.0.0.2 | 10.0.0.3 |

Maska `/30` daje dokładnie dwa adresy dla hostów, czyli tyle, ile potrzeba do połączenia dwóch routerów. Ponieważ jest to łącze typu **punkt-punkt**, można by użyć też maski `/31` (RFC 3021), która nie marnuje adresu sieci i broadcastu. Polecenie wymaga jednak `/30`.

### 4. Konfiguracja R1 (łącze do R2)

Na R1 dodałem tylko nowy interfejs `Fa1/0` w sieci łączącej routery. Zapis sesji jest w pliku [r1_commands.txt](r1_commands.txt):

```
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#hos
Router(config)#hostname R1
R1(config)#int f1/0
R1(config-if)#ip add
R1(config-if)#ip address 10.0.0.1 255.255.255.252
R1(config-if)#do wr
Building configuration...
[OK]
R1(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet1/0, changed state to up

R1(config-if)#no shu
R1(config-if)#no shutdown 
R1(config-if)#do wr
Building configuration...
[OK]
R1(config-if)#
```

### 5. Konfiguracja R2 (łącze do R1, sieć 172.16.0.0/24 i DHCP)

Na R2 skonfigurowałem oba interfejsy (`Fa1/0` do R1 i `Fa0/0` do nowej sieci), a potem serwer DHCP. Zapis sesji jest w pliku [r2_commands.txt](r2_commands.txt):

```
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#hostname R2
R2(config)#do sh ip int br
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
FastEthernet1/0        unassigned      YES unset  administratively down down
R2(config)#int f1/0
R2(config-if)#ip add
R2(config-if)#ip address 10.0.0.2 255.255.255.252
R2(config-if)#no shutdown

R2(config-if)#
%LINK-5-CHANGED: Interface FastEthernet1/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet1/0, changed state to up

R2(config-if)#do wr
Building configuration...
[OK]
R2(config-if)#exit
R2(config)#int f0/0
R2(config-if)#ip add
R2(config-if)#ip address 172.16.0.254 255.255.255.0
R2(config-if)#no shu
R2(config-if)#no shutdown 

R2(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R2(config-if)#do wr
Building configuration...
[OK]
R2(config-if)#
R2(config)#ip dhcp excluded-address 172.16.0.254
R2(config)#ip dhcp excluded-address 172.16.0.1 172.16.0.10
R2(config)#ip dhcp excluded-address 172.16.0.1 172.16.0.10
R2(config)#ip dhcp pool LAN3
R2(dhcp-config)#def
R2(dhcp-config)#default-router 172.16.0.254
R2(dhcp-config)#ne
R2(dhcp-config)#network 172.16.0.0 255.255.255.0
R2(dhcp-config)#exit
R2(config)#do wr
Building configuration...
[OK]
R2(config)#
```

### 6. Serwer DHCP

Pula nie jest przypisana do interfejsu, tylko do konkretnej sieci. Router sam wykrywa, do którego interfejsu ta sieć jest podłączona.

| Komenda | Znaczenie |
|---------|-----------|
| `ip dhcp excluded-address 172.16.0.254` | wyklucza adres routera, bo nigdy nie może zostać przydzielony komputerowi |
| `ip dhcp excluded-address 172.16.0.1 172.16.0.10` | wyklucza pierwsze 10 adresów (zakres podaje się **przez spację**) |
| `ip dhcp pool LAN3` | tworzy nazwaną pulę adresową |
| `network 172.16.0.0 255.255.255.0` | sieć, z której pula przydziela adresy |
| `default-router 172.16.0.254` | brama domyślna przekazywana komputerom |

Do przydziału zostają adresy `172.16.0.11 - 172.16.0.253` (243 adresy). Adres `172.16.0.255` to broadcast, więc nigdy nie jest przydzielany.

Zapis zakresu z myślnikiem (`172.16.0.1 - 172.16.0.10`) kończy się błędem `Invalid input detected`, dlatego początek i koniec zakresu oddziela się spacją.

### 7. Przełącznik SW3

Na przełączniku SW3 zmieniłem nazwę (`hostname SW3`) i wyłączyłem nieużywane interfejsy `Fa0/6 - Fa0/24`, tak samo jak w Zadaniu 1. Używane porty to `Fa0/1` (połączenie z R2) oraz `Fa0/2 - Fa0/5` (komputery). Pełny zapis sesji jest w pliku [sw3_commands.txt](sw3_commands.txt). Najważniejszy fragment:

```
Switch>enable
Switch#conf t
Switch(config)#hostname SW3
SW3(config)#int range f0/6 - 24
SW3(config-if-range)#shutdown
SW3(config-if-range)#description ##not in use ##
SW3(config-if-range)#do wr
Building configuration...
[OK]
```

### 8. Komputery pobierają adresy z DHCP

Na komputerach PC9 - PC12 w zakładce **Desktop → IP Configuration** wybrałem **DHCP**. PC9 dostał pierwszy wolny adres z puli, czyli `172.16.0.11`, wraz z maską `255.255.255.0` i bramą domyślną `172.16.0.254`:

![PC9 - DHCP](images/pc9_dhcp.png)

Pierwszy przydzielony adres to `.11`, bo `.1 - .10` zostały wykluczone z puli.

### 9. Test działania sieci

**Ping w obrębie jednej sieci działa.** PC10 pinguje inny komputer w sieci `172.16.0.0/24` (`172.16.0.14`): 4/4 odpowiedzi, `TTL=128`. Pakiet nie przechodzi przez router, więc TTL nie jest zmniejszony.

![Ping w sieci 172.16.0.0/24](images/pc10_ping_lan.png)

**Ping do innej sieci nie działa.** PC10 pinguje PC1 (`192.168.0.1`) w pierwszej sieci: 4 razy `Destination host unreachable`, a odpowiada **adres `172.16.0.254`, czyli router R2**.

![Ping do innej sieci](images/pc10_ping_error.png)

**Jaki jest rezultat i dlaczego?** Pakiet dociera do bramy domyślnej (R2), bo komputer dostał ją poprawnie z DHCP. R2 nie wie jednak, gdzie wysłać pakiet dalej. Jego tablica routingu (`show ip route`, zrzut poniżej) zawiera tylko sieci bezpośrednio podłączone (`10.0.0.0/30` przez `Fa1/0` i `172.16.0.0/24` przez `Fa0/0`) i nie ma ustawionej trasy domyślnej (`Gateway of last resort is not set`). Router **odrzuca pakiet** i odsyła do nadawcy komunikat ICMP *Destination host unreachable*.

![Tablica routingu R2](images/r2_routing_table.png)

**Co trzeba dodać, żeby ruch zaczął działać (nie jest jeszcze skonfigurowane):** routing statyczny w obu kierunkach. Na R2 trasa do sieci pierwszej i drugiej (albo trasa domyślna przez `10.0.0.1`), a na R1 trasa powrotna do `172.16.0.0/24` przez `10.0.0.2`. Sama trasa na R2 nie wystarczy, bo odpowiedź nie wróciłaby przez R1.

### 10. Wnioski

- Do połączenia routerów wystarczy sieć `/30`, bo w łączu punkt-punkt potrzeba tylko dwóch adresów.
- Serwer DHCP na routerze przydziela adresy z puli przypisanej do sieci. Adres routera i adresy zarezerwowane trzeba wykluczyć (`ip dhcp excluded-address`).
- Router zna tylko sieci bezpośrednio podłączone. Do pozostałych potrzebuje tras (statycznych, domyślnej lub dynamicznych), inaczej odrzuca pakiety.
- Komunikat `Destination host unreachable` z adresem bramy oznacza, że pakiet dotarł do routera, ale ten nie ma trasy do celu.
