
## 1. Pierwsze Uruchomienie (Konfiguracja WiFi)

Po pierwszym włączeniu (lub jeśli urządzenie nie może połączyć się ze znaną siecią), stworzy ono własną sieć Wi-Fi.
Połącz się z siecią: Na telefonie lub komputerze znajdź sieć Wi-Fi o nazwie "IrAlexa" i połącz się z nią. Ta sieć nie wymaga hasła.

Po połączeniu, otwórz przeglądarkę internetową i wejdź na adres http://4.4.4.4

Skonfiguruj WiFi i zapisz ustawienia
Urządzenie zrestartuje się i automatycznie połączy z Twoją domową siecią Wi-Fi. Przy kolejnych uruchomieniach urządzenie będzie łączyć się automatycznie.

## 2. Zarządzanie Urządzeniami (Dodawanie/Edycja Pilotów)

Aby dodać nowe urządzenie do sterowania (np. telewizor) lub edytować istniejące, musisz wejść w tryb konfiguracji.

Szybko naciśnij 3 razy przycisk podłączony do pinu 0 (zwykle jest to przycisk "Flash" lub "Boot" na płytce ESP).

Upewnij się, że Twój komputer/telefon jest w tej samej sieci Wi-Fi co urządzenie.
Znajdź adres IP urządzenia (możesz go sprawdzić np. na liście klientów w ustawieniach swojego routera lub odczytać z monitora portu szeregowego podczas uruchamiania).

W przeglądarce internetowej wpisz adres IP urządzenia (np. http://192.168.50.254:8080). Wymagane jest dopisanie portu 8080 do adresu IP

Zobaczysz interfejs webowy do zarządzania urządzeniami.

***

Aby dodać nowe urządzenie, wypełnij pola

Nazwę, pod jaką Alexa ma rozpoznawać urządzenie (np. "TV"). Używaj prostych nazw.

Kod podczerwieni dla komendy (np. włącz/wyłącz). Musisz znaleźć odpowiedni kod dla swojego sprzętu (np. w internecie, używając narzędzi do odczytu kodów IR). Wpisz go w formacie szesnastkowym (HEX), bez 0x na początku (np. E0E040BF).

Wybierz protokół IR używany przez Twój sprzęt SAMSUNG, Epson, Symphony (w przyszłości może być więcej), zapisz konfigurację.

Możesz tutaj również edytować lub usuwać istniejące urządzenia.

Ponownie naciśnij 3 razy przycisk. Urządzenie wróci do normalnego trybu działania (sterowanie Alexa zostanie włączone).

## 3. Sterowanie przez Alexa

Otwórz aplikację Alexa na telefonie. Przejdź do sekcji "Urządzenia", kliknij "+" (Dodaj urządzenie), wybierz "Inne", a następnie "Wykryj urządzenia".

Alexa powinna znaleźć nowe urządzenia dodane w interfejsie webowym pod podanymi przez Ciebie nazwami.

Wydawanie Poleceń: Możesz teraz sterować urządzeniami głosowo, np.:
"Alexa, włącz TV"
"Alexa, wyłącz TV"
(Uwaga: Każde polecenie (włącz/wyłącz) wysyła ten sam, zdefiniowany kod IR. Dla wielu urządzeń jest to kod przełączający zasilanie ON/OFF).

## 4. Pełny Przegląd Stanu LED

| Stan urządzenia                                                  | Miganie / świecenie LED               |
|------------------------------------------------------------------|---------------------------------------|
| **Brak zapisanych sieci / tryb AP WiFiManager**                  | LED ciągle świeci                     |
| **Połączenie z domową siecią Wi‑Fi**                             | 3× szybkie mrugnięcie, potem LED OFF  |
| **Wejście w konfigurator Web UI (3× kliknięcie przycisku BOOT)** | 3× szybkie mrugnięcie, potem LED ON   |
| **Zapis konfiguracji w Web UI**                                  | 5× szybkie mrugnięcie, potem LED ON   |
| **Normalne działanie (po połączeniu Wi‑Fi, poza konfiguracją)**  | LED OFF (HIGH na wyjściu)             |