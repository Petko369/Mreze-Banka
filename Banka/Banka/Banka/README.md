# Bankarski Sistem - Projektna Dokumentacija

## 1. Blok-dijagram sistema

### Osnovna arhitektura (jedan klijent, jedna filijala)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CENTRALNI SERVER                                   │
│                         (UDP Socket: port 5000)                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  - Registracija korisnika                                            │    │
│  │  - Autentifikacija                                                   │    │
│  │  - Upravljanje transakcijama (uplata, isplata, transfer)            │    │
│  │  - Evidencija svih transakcija                                       │    │
│  │  - Distribucija enkripcionog kljuca                                  │    │
│  │  - Polling model (Socket.Poll + neblokirajuci rezim)                │    │
│  │  - Programsko pokretanje filijala i klijenata                       │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ UDP Socket (SocketType.Dgram)
                                    │ SendTo() / ReceiveFrom()
                                    │ (sifrovane poruke - Vigenere)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              FILIJALA                                        │
│              (UDP Socket ka serveru + TCP Socket za klijente: 6001)         │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  - Posrednik izmedju klijenata i servera                            │    │
│  │  - Multipleksiranje (Socket.Poll + neblokirajuci Accept)            │    │
│  │  - Prosleđivanje zahteva serveru                                    │    │
│  │  - Distribucija kljuca klijentima                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ TCP Socket (SocketType.Stream)
                                    │ Send() / Receive()
                                    │ (sifrovane poruke - Vigenere)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                               KLIJENT                                        │
│                       (TCP Socket ka filijali)                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  - Prijava/Registracija korisnika                                   │    │
│  │  - Pregled stanja racuna                                            │    │
│  │  - Uplata/Isplata/Transfer sredstava                                │    │
│  │  - Poll za neblokirajuce cekanje odgovora                           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Proširena arhitektura (više filijala i klijenata)

```
                                 ┌──────────────────┐
                                 │  CENTRALNI       │
                                 │  SERVER          │
                                 │  UDP Socket:5000 │
                                 │                  │
                                 │  [Socket.Poll]   │
                                 └────────┬─────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    │                     │                     │
              UDP Socket            UDP Socket            UDP Socket
              SendTo/ReceiveFrom    SendTo/ReceiveFrom    SendTo/ReceiveFrom
                    │                     │                     │
           ┌────────▼────────┐   ┌────────▼────────┐   ┌────────▼────────┐
           │   FILIJALA 1    │   │   FILIJALA 2    │   │   FILIJALA N    │
           │   TCP: 6001     │   │   TCP: 6002     │   │   TCP: 600N     │
           │  [Socket.Poll]  │   │  [Socket.Poll]  │   │  [Socket.Poll]  │
           └───────┬─────────┘   └───────┬─────────┘   └───────┬─────────┘
                   │                     │                     │
          ┌────────┼────────┐    ┌───────┼───────┐     ┌───────┼───────┐
          │        │        │    │       │       │     │       │       │
      TCP Socket  ...      ...  ...     ...     ...   ...     ...     ...
      Send/Receive
          │        │        │    │       │       │     │       │       │
          ▼        ▼        ▼    ▼       ▼       ▼     ▼       ▼       ▼
       ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
       │ K1  │ │ K2  │ │ K3  │ │ K4  │ │ K5  │ │ K6  │ │ K7  │ │ K8  │ │ K9  │
       └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘
                              KLIJENTI
```

### Tok podataka

```
┌────────────┐              ┌────────────┐              ┌────────────┐
│  KLIJENT   │  TCP Socket  │  FILIJALA  │  UDP Socket  │   SERVER   │
│            │  ──────────► │            │  ──────────► │            │
│            │  Send()      │            │  SendTo()    │            │
│  Zahtev    │              │ Prosleđuje │              │  Obrađuje  │
│  (sifrovan)│              │  zahtev    │              │   zahtev   │
│            │              │            │              │            │
│            │  ◄────────── │            │  ◄────────── │            │
│  Odgovor   │  Receive()   │  Prima     │ ReceiveFrom()│  Šalje     │
│  (sifrovan)│  TCP Socket  │  odgovor   │  UDP Socket  │  odgovor   │
└────────────┘              └────────────┘              └────────────┘
```

---

## 2. Opis klasa

### Korisnik
```
┌─────────────────────────────────────┐
│            KORISNIK                 │
├─────────────────────────────────────┤
│ + Id: int                           │
│ + Ime: string                       │
│ + Prezime: string                   │
│ + Lozinka: string                   │
│ + StanjeNaRacunu: decimal           │
├─────────────────────────────────────┤
│ + ToString(): string                │
└─────────────────────────────────────┘
```
**Lokacija:** `Common/Korisnik.cs`

### Transakcija
```
┌─────────────────────────────────────┐
│           TRANSAKCIJA               │
├─────────────────────────────────────┤
│ + Id: int                           │
│ + Tip: TipTransakcije               │
│   - Uplata                          │
│   - Isplata                         │
│   - Transfer                        │
│ + Iznos: decimal                    │
│ + Datum: DateTime                   │
│ + KorisnikId: int                   │
│ + PrimalacId: int? (za transfer)    │
├─────────────────────────────────────┤
│ + ToString(): string                │
└─────────────────────────────────────┘
```
**Lokacija:** `Common/Transakcija.cs`

### Enkriptor (Vigenère algoritam)
```
┌─────────────────────────────────────┐
│            ENKRIPTOR                │
├─────────────────────────────────────┤
│ - _kljuc: string                    │
│ - Karakteri: string (A-Z, a-z, 0-9, │
│              specijalni znaci)      │
├─────────────────────────────────────┤
│ + Sifruj(tekst): string             │
│ + Desifruj(sifrovaniTekst): string  │
│ + PostaviKljuc(noviKljuc): void     │
└─────────────────────────────────────┘
```
**Lokacija:** `Common/Enkriptor.cs`

---

## 3. Specifikacija implementacije po zadacima

### Zadatak 2: Osnovna funkcionalnost (4 poena)

| Zahtev | Implementirano | Lokacija |
|--------|----------------|----------|
| Registrovanje korisnika | ✓ | `Server/Program.cs` → `ObradiRegistracijuKorisnika()` |
| Pregled stanja računa | ✓ | `Server/Program.cs` → `ObradiProveriStanje()` |
| Provera validnosti transakcije | ✓ | `Server/Program.cs` → `ObradiIsplatu()` - provera negativnog salda |
| Klasa Korisnik | ✓ | `Common/Korisnik.cs` |
| Filijala - Uplata | ✓ | `Filijala/Program.cs` → prosleđuje serveru preko `ProslediServeru()` |
| Filijala - Isplata | ✓ | `Filijala/Program.cs` → prosleđuje serveru preko `ProslediServeru()` |
| Klasa Transakcija | ✓ | `Common/Transakcija.cs` |
| Klijent - Pregled stanja | ✓ | `Client/Program.cs` → `PregledStanja()` |
| Klijent - Prijava | ✓ | `Client/Program.cs` → `Prijava()` |
| UDP Socket (Server↔Filijala) | ✓ | `Socket(SocketType.Dgram, ProtocolType.Udp)` |
| TCP Socket (Filijala↔Klijent) | ✓ | `Socket(SocketType.Stream, ProtocolType.Tcp)` |

### Zadatak 3: Kompleksna funkcionalnost (3 poena)

| Zahtev | Implementirano | Lokacija |
|--------|----------------|----------|
| Transfer sredstava | ✓ | `Server/Program.cs` → `ObradiTransfer()` |
| Evidentiranje transakcija | ✓ | `Server/Program.cs` → `_transakcije.Add()` u svakoj operaciji |
| Provera validnosti zahteva | ✓ | Provera salda pre svake isplate/transfera |
| Programsko kreiranje filijala | ✓ | `Server/Program.cs` → `PokreniNovuFilijalu()` - komanda `1` |
| Programsko kreiranje klijenata | ✓ | `Server/Program.cs` → `PokreniNovogKlijenta()` - komanda `2` |

### Zadatak 4: Neblokirajući režim (3 poena)

| Zahtev | Implementirano | Lokacija |
|--------|----------------|----------|
| Polling model na serveru | ✓ | `Server/Program.cs` → `Socket.Poll(0, SelectMode.SelectRead)` u `ProveriDolazneporuke()` + `Socket.Blocking = false` |
| Multipleksiranje na filijali | ✓ | `Filijala/Program.cs` → `Socket.Poll()` u `PrihvatajKlijente()` i `ObradiKlijenta()` + `Socket.Blocking = false` na listener soketu |

### Zadatak 5: Enkripcija (3 poena)

| Zahtev | Implementirano | Lokacija |
|--------|----------------|----------|
| Vigenère algoritam | ✓ | `Common/Enkriptor.cs` |
| Šifrovanje brojeva | ✓ | Karakteri uključuju `0-9` u Vigenère tabeli |
| Unos ključa na serveru | ✓ | `Server/Program.cs` → `Main()` - unos pri pokretanju |
| Distribucija filijalama | ✓ | `Server/Program.cs` → `DistribuirajKljuc()` preko UDP Socket-a |
| Distribucija klijentima | ✓ | `Filijala/Program.cs` → `ObradiKlijenta()` šalje kljuc pri konekciji |

---

## 4. Struktura projekta

```
Banka/
├── Banka.sln                 # Solution fajl
├── README.md                 # Ova dokumentacija
│
├── Common/                   # Deljene klase (biblioteka)
│   ├── Korisnik.cs          # Model korisnika
│   ├── Transakcija.cs       # Model transakcije
│   ├── Enkriptor.cs         # Vigenère enkripcija
│   ├── Poruka.cs            # Komunikaciona poruka
│   ├── Serijalizator.cs     # Serijalizacija objekata
│   └── Common.csproj
│
├── Server/                   # Centralni server
│   ├── Program.cs           # Glavna logika servera (UDP Socket)
│   ├── App.config
│   └── Server.csproj
│
├── Filijala/                 # Aplikacija filijale
│   ├── Program.cs           # Posrednik (UDP Socket + TCP Socket)
│   ├── App.config
│   └── Filijala.csproj
│
└── Client/                   # Klijentska aplikacija
    ├── Program.cs           # Korisnički interfejs (TCP Socket)
    ├── App.config
    └── Client.csproj
```

---

## 5. Korišćeni Socket-i

Sva mrežna komunikacija je implementirana direktno preko `System.Net.Sockets.Socket` klase.

### Server (UDP Socket)
```csharp
// Kreiranje
Socket udpSocket = new Socket(AddressFamily.InterNetwork, SocketType.Dgram, ProtocolType.Udp);
udpSocket.Bind(new IPEndPoint(IPAddress.Any, 5000));
udpSocket.Blocking = false;  // Neblokirajuci rezim

// Polling
udpSocket.Poll(0, SelectMode.SelectRead);  // Provera bez blokiranja

// Slanje/Primanje
udpSocket.ReceiveFrom(buffer, ref remoteEP);
udpSocket.SendTo(podaci, filijalaEndPoint);
```

### Filijala (UDP Socket + TCP Socket)
```csharp
// UDP ka serveru
Socket udpSocket = new Socket(AddressFamily.InterNetwork, SocketType.Dgram, ProtocolType.Udp);
udpSocket.SendTo(podaci, serverEndPoint);
udpSocket.Poll(100000, SelectMode.SelectRead);  // Poll sa 100ms timeout

// TCP listener za klijente
Socket tcpListener = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
tcpListener.Bind(new IPEndPoint(IPAddress.Any, tcpPort));
tcpListener.Listen(10);
tcpListener.Blocking = false;  // Neblokirajuci za multipleksiranje
tcpListener.Poll(50000, SelectMode.SelectRead);  // Multipleksiranje
Socket klijent = tcpListener.Accept();

// Komunikacija sa klijentom
klijent.Poll(10000, SelectMode.SelectRead);
klijent.Receive(buffer);
klijent.Send(podaci);
```

### Klijent (TCP Socket)
```csharp
// Kreiranje i povezivanje
Socket tcpSocket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
tcpSocket.Connect(new IPEndPoint(IPAddress.Parse("127.0.0.1"), filijalaPort));

// Slanje/Primanje sa Poll
tcpSocket.Send(podaci);
tcpSocket.Poll(100000, SelectMode.SelectRead);  // 100ms timeout
tcpSocket.Receive(buffer);
```

---

## 6. Pokretanje sistema

### Redosled pokretanja:

1. **Server** (prvo)
   ```
   Server.exe
   > Unesite enkripcioni kljuc: [kljuc ili ENTER za default]
   ```

2. **Filijala** (opcija A - ručno)
   ```
   Filijala.exe [ID] [TCP_PORT]
   Primer: Filijala.exe 1 6001
   ```

   **Filijala** (opcija B - programski sa servera)
   ```
   Na serveru pritisnite '1' za pokretanje nove filijale
   ```

3. **Klijent** (opcija A - ručno)
   ```
   Client.exe [FILIJALA_PORT]
   Primer: Client.exe 6001
   ```

   **Klijent** (opcija B - programski sa servera)
   ```
   Na serveru pritisnite '2' i unesite port filijale
   ```

### Komande servera:
- `K` - Prikaži korisnike
- `T` - Prikaži transakcije
- `F` - Prikaži povezane filijale
- `N` - Promeni enkripcioni ključ
- `1` - Pokreni novu filijalu
- `2` - Pokreni novog klijenta
- `Q` - Izlaz

### Test korisnici:
| ID | Ime | Prezime | Lozinka | Početno stanje |
|----|-----|---------|---------|----------------|
| 1 | Marko | Markovic | marko123 | 10,000 RSD |
| 2 | Jovan | Jovanovic | jovan123 | 25,000 RSD |
| 3 | Ana | Anic | ana123 | 15,000 RSD |

---

## 7. Protokoli komunikacije

### Server ↔ Filijala (UDP Socket)
- Socket tip: `SocketType.Dgram`, `ProtocolType.Udp`
- Port: 5000
- Metode: `SendTo()` / `ReceiveFrom()`
- Polling: `Socket.Poll(0, SelectMode.SelectRead)` + `Blocking = false`
- Format: Base64 enkodirana serijalizovana `Poruka`
- Enkripcija: Vigenère (nakon registracije filijale)

### Filijala ↔ Klijent (TCP Socket)
- Socket tip: `SocketType.Stream`, `ProtocolType.Tcp`
- Port: 6001+ (svaka filijala ima svoj port)
- Metode: `Send()` / `Receive()`, `Accept()` za nove konekcije
- Multipleksiranje: `Socket.Poll()` + `Blocking = false` na listener-u
- Format: Base64 enkodirana serijalizovana `Poruka`
- Enkripcija: Vigenère

### Tipovi poruka:
```csharp
enum TipPoruke {
    Prijava,            // Klijent → Filijala
    PregledStanja,      // Klijent → Filijala
    Odjava,             // Klijent → Filijala
    Registracija,       // Filijala/Klijent → Server
    Uplata,             // Filijala → Server
    Isplata,            // Filijala → Server
    Transfer,           // Filijala → Server
    ProveriStanje,      // Filijala → Server
    DohvatiKorisnika,   // Filijala → Server
    Uspeh,              // Server → Filijala
    Greska,             // Server → Filijala
    StanjeOdgovor,      // Server → Filijala
    KorisnikOdgovor,    // Server → Filijala
    DistribucijaKljuca  // Server → Filijala → Klijent
}
```
