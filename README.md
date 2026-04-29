# 🏛️ Auction House — Joc de Licitații în C++

> Întreci-te cu bot-ul **"Gigel"** într-o casă de licitații virtuală. Cumpără mai inteligent, cheltuie mai strategic!

---

## 📖 Conceptul Principal

Jocul te pune în pielea unui cumpărător cu un **buget inițial de 50.000 $**. În fiecare rundă, casa de licitații îți prezintă **4 obiecte** extrase aleatoriu dintr-o bază de date (un fișier text). Dacă îți dorești un obiect, va trebui să licitezi pentru el împotriva unui oponent controlat de calculator — bot-ul **"Gigel"**. Cel care oferă cel mai mult câștigă produsul.

---

## 🏗️ Arhitectura și Concepte POO (Tema 2)

Proiectul a fost refactorizat și structurat pe mai multe fișiere header (`.h`) și sursă (`.cpp`), aplicând concepte avansate de Programare Orientată pe Obiecte:

### 🧩 Interfețe și Moștenire (`AuctionParticipant`)
- **`AuctionParticipant`**: O interfață (clasă abstractă) ce definește metode virtuale pure precum `print()`, `getName()` și metoda pentru clonare `clone()`.
- **`player` și `bot`**: Ambele derivă din `AuctionParticipant` și implementează metodele virtuale, demonstrând **polimorfismul**.

### 🏛️ Gestiunea Memoriei și Smart Pointers (`AuctionHouse`)
- Clasa **`AuctionHouse`** gestionează oponentul (bot-ul) printr-un smart pointer (`std::unique_ptr<AuctionParticipant> opponent`).
- Implementează **idioma Copy-and-Swap** (prin suprapunerea operatorului `=` și funcția `friend swap`) pentru a asigura copierea în siguranță a resurselor și protecție împotriva excepțiilor (Strong Exception Safety).
- Se folosește **`dynamic_cast`** pentru a verifica la runtime dacă oponentul este un `bot`.

### 🚨 Tratarea Excepțiilor (`auction_exceptions.h`)
- Ierarhie proprie de excepții, bazată pe `std::runtime_error` (care derivă din `std::exception`).
- **`AuctionError`** este clasa de bază, iar din ea derivă **`FileError`**, **`PlayerError`** și **`ItemError`**. Acestea sunt folosite și prinse cu blocurile `try-catch` corespunzătoare în `main`.

### 📦 Alte Clase
- **`item`**: Obiectul licitat. Memorează `name`, `price`, `stock`. Include și un **atribut static** pentru a contoriza totalul de iteme instanțiate/clonate.
- **`lista`**: Gestionează toate produsele disponibile extrase din fișierul de configurare.

---

## 🎮 Fluxul Jocului

```
1. Inițializare       →   Se încarcă produsele din fișierul text
2. Demo / Tutorial    →   Demonstrație automată a jocului
3. Înregistrare       →   Îți ceri numele → primești 50.000 $ → se instanțiază casa de licitații și oponentul
4. Runde repetate     →   Licitezi, câștigi sau pierzi obiecte
5. Continuare?        →   La final de rundă poți ieși din joc
```

### 🔄 O rundă pas cu pas

| Etapă | Descriere |
|-------|-----------|
| 💰 Balanță | Se afișează profilul (nume și bani rămași) |
| 🛒 Oferte | Apar cele 4 produse ale rundei |
| ✋ Selecție | Alegi pentru câte obiecte vrei să licitezi |
| ⚔️ Licitație | Mini-joc ping-pong cu "Gigel": tu oferi, el plusează (sau se lasă bătut) |
| ✅ Validare | Nu poți licita mai mult decât ai în balanță |
| 🧹 Reset | Ecranul se curăță cu `system("cls")` și începe o nouă rundă |

---

## 📁 Format fișier `obiecte.txt`

```
Telefon@1500@10
Ceas de aur@2000@3
Laptop@3500@5
```

---

## ⚙️ Compilare & Rulare

Proiectul conține fișiere multiple care trebuie compilate împreună. Codul rulează pe Windows deoarece depinde de `<windows.h>` (`Sleep()`, `system("cls")`).

### Build manual

```bash
g++ -o auction proiect.cpp bot.cpp player.cpp item.cpp lista.cpp auction_house.cpp
./auction.exe
```

### Build cu CMake

```bash
cmake -S . -B build
cmake --build build --config Release
```

---

## SFML UI (Windows)

Există suport și pentru o interfață grafică (SFML) din experimentele anterioare:

1. Instalați SFML 2.5+ și setați `SFML_DIR` la locația cu `SFMLConfig.cmake`.
2. Compilați folosind comanda de CMake de mai sus.
3. Copiați `obiecte.txt` lângă executabil. Fontul implicit e `C:/Windows/Fonts/consola.ttf`.
