# Serwer pulsu: Flask i MQTT

Aplikacja webowa pokazująca na żywo puls odbierany przez MQTT. Dane widzą tylko zalogowani użytkownicy.

```
symulator_pulsu.py ── MQTT (test/puls) ── Mosquitto ── app.py (Flask) ── HTTPS ── przeglądarka
```

## Funkcje

- odbiór pomiarów z brokera MQTT w osobnym wątku
- rejestracja i logowanie (Flask-Login)
- hasła hashowane PBKDF2-HMAC-SHA256 z losową solą
- HTTPS i odświeżanie wyniku co sekundę
- symulator czujnika, więc sprzęt nie jest potrzebny

## Uruchomienie

Potrzebny jest działający lokalnie broker [Mosquitto](https://mosquitto.org/) na porcie 1883.

```bash
pip install -r requirements.txt
python serwer_python/symulator_pulsu.py   # pierwszy terminal
python serwer_python/app.py               # drugi terminal
```

Otwórz `https://localhost:5000` i załóż konto. Przeglądarka ostrzeże o certyfikacie, bo domyślnie jest on tymczasowy.

| Zmienna | Znaczenie |
|---|---|
| `SECRET_KEY` | klucz sesji; bez niej jest losowany przy każdym starcie |
| `TLS_CERT`, `TLS_KEY` | ścieżki do własnego certyfikatu i klucza |
| `HOST` | adres nasłuchu, domyślnie `127.0.0.1` |

## Ograniczenia

Konta są przechowywane w pamięci i znikają po restarcie, a połączenie z brokerem nie jest szyfrowane. `dokumentacja.pdf` opisuje pierwotną wersję z 2023 roku.

Projekt studencki (Politechnika Warszawska, BEMSI 2023), wykonany zespołowo.
