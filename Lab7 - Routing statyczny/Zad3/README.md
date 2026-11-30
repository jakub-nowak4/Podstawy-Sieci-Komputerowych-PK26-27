# Lab 7 - Podstawy Sieci Komputerowych 2026/27 GL03

## Zadanie 3 - Routing statyczny (Packet Tracer)

**Polecenie:** na układzie z Zadania 2 skonfigurować routing statyczny na obu routerach (R1 i R2), dodając informacje o sieciach, o których dany router jeszcze nie wie. Następnie sprawdzić, czy pakiety przechodzą między wszystkimi sieciami, przeanalizować tablicę routingu (`show ip route`) i zapisać konfigurację startową.

### 1. Topologia

Układ jest taki sam jak w Zadaniu 2. Dla wygody opisuję trzy sieci użytkowników jako NET1, NET2 i NET3:

| Nazwa | Adres sieci | Podłączona do | Komputery |
|-------|-------------|---------------|-----------|
| NET1 | 192.168.0.0/25 | R1, `Fa0/0` (`192.168.0.126`) | PC1 - PC4 |
| NET2 | 192.168.0.128/25 | R1, `Fa0/1` (`192.168.0.254`) | PC5 - PC8 |
| NET3 | 172.16.0.0/24 | R2, `Fa0/0` (`172.16.0.254`) | PC9 - PC12 (DHCP) |
| Łącze R1 - R2 | 10.0.0.0/30 | R1 `Fa1/0` (`10.0.0.1`), R2 `Fa1/0` (`10.0.0.2`) | - |

![Topologia](images/topology.png)

Plik projektu Packet Tracera: [zad3.pkt](zad3.pkt) (można otworzyć i sprawdzić całą konfigurację).

### 2. Stan wyjściowy: router zna tylko sieci podłączone bezpośrednio

Przed konfiguracją tablice routingu obu routerów zawierały wyłącznie trasy `C` (connected), czyli sieci podłączone do własnych interfejsów. Brakowało tras do sieci „po drugiej stronie":

| Router | Zna (trasy `C`) | Nie zna |
|--------|-----------------|---------|
| R1 | 10.0.0.0/30, NET1, NET2 | NET3 (172.16.0.0/24) |
| R2 | 10.0.0.0/30, NET3 | NET1 i NET2 (192.168.0.0/25 i 192.168.0.128/25) |

Dlatego w Zadaniu 2 ping między komputerami z różnych sieci kończył się komunikatem `Destination host unreachable`.

### 3. Dodane trasy statyczne

Składnia polecenia:

```
Router(config)# ip route <adres_sieci> <maska> <następny skok>
```

W miejscu `następny skok` podaje się adres routera z sieci łączącej R1 i R2, do którego ma zostać przesłany pakiet.

| Router | Sieć docelowa | Maska | Następny skok | Komenda |
|--------|---------------|-------|---------------|---------|
| R1 | 172.16.0.0 (NET3) | 255.255.255.0 | 10.0.0.2 (R2) | `ip route 172.16.0.0 255.255.255.0 10.0.0.2` |
| R2 | 192.168.0.0 (NET1) | 255.255.255.128 | 10.0.0.1 (R1) | `ip route 192.168.0.0 255.255.255.128 10.0.0.1` |
| R2 | 192.168.0.128 (NET2) | 255.255.255.128 | 10.0.0.1 (R1) | `ip route 192.168.0.128 255.255.255.128 10.0.0.1` |

Trasy trzeba dodać **po obu stronach**. R1 musi wiedzieć, jak dotrzeć do NET3, a R2 musi mieć trasę powrotną do NET1 i NET2, inaczej odpowiedź na ping nie wróciłaby do nadawcy.

### 4. Konfiguracja R1

Zapis sesji jest w pliku [r1_commands.txt](r1_commands.txt). Widać w nim tablicę routingu przed dodaniem trasy i po niej:

```
R1>en
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#do sh ip ro
R1(config)#do sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 1 subnets
C       10.0.0.0 is directly connected, FastEthernet1/0
     192.168.0.0/25 is subnetted, 2 subnets
C       192.168.0.0 is directly connected, FastEthernet0/0
C       192.168.0.128 is directly connected, FastEthernet0/1

R1(config)#ip route ?
  A.B.C.D  Destination prefix
R1(config)#ip route 172.16.0.0 255.255.255.0 10.0.0.2
R1(config)#do wr
Building configuration...
[OK]
R1(config)#do sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 1 subnets
C       10.0.0.0 is directly connected, FastEthernet1/0
     172.16.0.0/24 is subnetted, 1 subnets
S       172.16.0.0 [1/0] via 10.0.0.2
     192.168.0.0/25 is subnetted, 2 subnets
C       192.168.0.0 is directly connected, FastEthernet0/0
C       192.168.0.128 is directly connected, FastEthernet0/1

R1(config)#
```

### 5. Konfiguracja R2

Zapis sesji jest w pliku [r2_commands.txt](r2_commands.txt):

```
R2>en
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#do sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 1 subnets
C       10.0.0.0 is directly connected, FastEthernet1/0
     172.16.0.0/24 is subnetted, 1 subnets
C       172.16.0.0 is directly connected, FastEthernet0/0

R2(config)#ip route 192.168.0.0 255.255.255.128 10.0.0.1
R2(config)#ip route 192.168.0.128 255.255.255.128 10.0.0.1
R2(config)#do wr
Building configuration...
[OK]
R2(config)#do sh ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/30 is subnetted, 1 subnets
C       10.0.0.0 is directly connected, FastEthernet1/0
     172.16.0.0/24 is subnetted, 1 subnets
C       172.16.0.0 is directly connected, FastEthernet0/0
     192.168.0.0/25 is subnetted, 2 subnets
S       192.168.0.0 [1/0] via 10.0.0.1
S       192.168.0.128 [1/0] via 10.0.0.1

R2(config)#
```

### 6. Analiza tablicy routingu

Po dodaniu tras w tablicach pojawiły się wpisy z kodem `S` (static):

- **R1:** `S 172.16.0.0 [1/0] via 10.0.0.2`
- **R2:** `S 192.168.0.0 [1/0] via 10.0.0.1` i `S 192.168.0.128 [1/0] via 10.0.0.1`

Liczby w nawiasie `[1/0]` to kolejno **odległość administracyjna** (`1` jest domyślna dla tras statycznych z adresem następnego skoku, im mniejsza, tym bardziej zaufane źródło trasy) oraz **metryka** (`0`). Wpisy `C` (connected) zostały bez zmian. Wciąż nie jest ustawiona trasa domyślna (`Gateway of last resort is not set`), bo nie była potrzebna.

Konfigurację zapisałem w pamięci routerów komendą `do wr` (odpowiednik `copy running-config startup-config`), więc konfiguracja startowa jest zastąpiona aktualną.

### 7. Test działania

PC11 z sieci NET3 (`172.16.0.12`, adres z DHCP, brama `172.16.0.254`) pinguje PC1 z sieci NET1 (`192.168.0.1`): **4/4 odpowiedzi, 0% strat**.

![Ping PC11 - PC1](images/ping.png)

Odpowiedzi mają `TTL=126`. Komputer wysyła pakiet z TTL=128, a po drodze każdy z dwóch routerów (R2, a potem R1) zmniejszył go o 1. To potwierdza, że pakiet przechodzi przez oba routery.

Animacja przejścia pakietu przez sieć (tryb Simulation):

![Animacja pingu](images/ping.gif)

### 8. Wnioski

- Router zna automatycznie tylko sieci podłączone bezpośrednio. Do pozostałych potrzebuje tras, a przy routingu statycznym wpisuje się je ręcznie na każdym routerze.
- Trasa musi istnieć w obu kierunkach (do celu i z powrotem), inaczej komunikacja nie działa.
- Jako następny skok podaje się adres routera sąsiada w sieci łączącej routery (tu `10.0.0.1` i `10.0.0.2`).
- Dwie trasy na R2 do `192.168.0.0/25` i `192.168.0.128/25` można zastąpić jedną trasą zbiorczą `192.168.0.0/24`, bo te dwie podsieci razem tworzą całą sieć /24. W tym układzie za R1 nie ma innych sieci z tego zakresu, więc oba warianty działają tak samo.
- Routing statyczny jest prosty i przewidywalny, ale przy większej liczbie sieci wymaga dużo ręcznej pracy i nie reaguje na awarie łączy.
