## Dodawanie nowego protokołu IR (IRremoteESP8266)

Poniższy przewodnik opisuje **minimalne** kroki dodania protokołu obsługiwanego przez bibliotekę **IRremoteESP8266** w Twoim projekcie.

---

### 1. Dodaj wrapper w `Protocols.cpp`
W pliku `Protocols.cpp` utwórz prostą funkcję wywołującą metodę z `irsend`:

```cpp

// Aktualne Wrappery
static void sendSamsung( uint32_t c, uint8_t b ) { irsend.sendSAMSUNG(c, b); }
static void sendEpson(   uint32_t c, uint8_t b ) { irsend.sendEpson(  c, b); }
static void sendSymphony(uint32_t c, uint8_t b ) { irsend.sendSymphony(c, b); }

// Wrapper dla nowego protokołu
static void sendNEC(uint32_t code, uint8_t bits) { irsend.sendNEC(code, bits); }
```

- `sendNEC` – nazwa wrappera, możesz użyć dowolnej.
- `irsend.sendNEC` – metoda z IRremoteESP8266 odpowiadająca protokołowi.

---

### 2. Dodaj wpis do tablicy `PROTOCOLS[]`
W tym samym pliku, znajdź deklarację tablicy:

```cpp
const ProtocolInfo PROTOCOLS[] = {
  { "SAMSUNG",  32, sendSamsung  },
  { "EPSON",    32, sendEpson    },
  { "SYMPHONY", 12, sendSymphony },
  // …
};
```

i dopisz swój protokół:

```cpp
  { "NEC", 32, sendNEC },  // nowy wpis
```

- **"NEC"** – wyświetlana nazwa w interfejsie.
- **32** – domyślna liczba bitów sygnału (zazwyczaj taka, jak wymaga protokół).
- **sendNEC** – Twój wrapper.


---

### 3. (Opcjonalnie) Aktualizacja `ALLOWED_BITS`
Jeśli domyślna liczba bitów protokołu nie znajduje się w `ALLOWED_BITS[]`, nie będzie wyświetlać się na liście wyboru w Webinterfejsie, więc w `Protocols.h` dopisz ją:

```cpp
const uint16_t ALLOWED_BITS[] = {
  12, 13, 15, 16, 24, 28, 32, 36, 48, /* nowy: 32 opcjonalnie bez zmian */
};
```

Nie zapomnij zwiększyć `ALLOWED_BITS_COUNT`, jeśli dodałeś nową wartość. (prawdopodobnie niewymagane)

---

### 4. Przykład: dodanie protokołu NEC

```cpp
// Protocols.cpp
extern IRsend irsend;
static void sendNEC(uint32_t c, uint8_t b) { irsend.sendNEC(c, b); }

const ProtocolInfo PROTOCOLS[] = {
  { "SAMSUNG", 32, sendSamsung },
  { "EPSON",   32, sendEpson   },
  { "NEC",     32, sendNEC     },  // dodano
};
```

Po przebudowaniu projektu nowy protokół pojawi się w interfejsie dodawania urządzeń.

