# MediFlow

Aplikacja webowa do wystawiania i realizacji e-recept, stworzona jako zadanie na przedmiot **Organizacja usług komercyjnych w Internecie** na Politechnice Poznańskiej.

![Podgląd aplikacji MediFlow](docs/preview.jpg)

## Zakres funkcji

- **Portal Lekarza (`doctor.html`)** — wystawianie e-recept z walidacją numeru PESEL (11 cyfr), dodawanie leków (nazwa, ilość, cena, dawkowanie, refundacja) oraz generowanie 4-cyfrowego kodu PIN.
- **Portal Farmaceuty (`pharmacy.html`)** — wyszukiwanie recept po PESEL i PIN, częściowa lub pełna realizacja, drukowanie paragonu oraz naliczanie rabatów.
- **Panel Administratora (`admin.html`)** — statystyki na żywo, lista wszystkich recept z filtrowaniem i wyszukiwaniem oraz usuwanie wpisów.
- **Interfejs PL / EN** — przełącznik języka zapamiętywany w `localStorage` oraz własne powiadomienia i okna potwierdzenia.

## Zasady rabatów

Rabaty dotyczą wyłącznie leków refundowanych. Progi i kody nie łączą się — automatycznie stosowany jest wyższy rabat.

| Typ | Warunek / kod | Rabat |
| :--- | :--- | :--- |
| Próg systemowy | ≥ 200 PLN | 5% |
| Próg systemowy | ≥ 500 PLN | 15% |
| Próg systemowy | ≥ 1000 PLN | 25% |
| Kod rabatowy | `MEDI10` | 10% |
| Kod rabatowy | `RABAT20` | 20% |

## Uruchomienie

Wymagania: **Node.js 18+** oraz **MongoDB** (lokalnie lub MongoDB Atlas).

```bash
git clone https://github.com/kkamilll/MediFlow.git
cd MediFlow
npm install
npm start
```

Domyślnie serwer działa na `http://localhost:3000` i łączy się z `mongodb://127.0.0.1:27017/mediflow`. Własne ustawienia (`PORT`, `MONGO_URI`) można podać w pliku `.env` na podstawie `.env.example`.

Tryb deweloperski: `npm run dev` (na Windowsie dostępne są też `npm run win-start` i `npm run win-dev`).

## API

| Metoda | Endpoint | Opis |
| :--- | :--- | :--- |
| `GET` | `/api/prescriptions` | Lista wszystkich recept |
| `POST` | `/api/prescriptions` | Wystawienie recepty i zwrot kodu PIN |
| `GET` | `/api/prescriptions/:pesel/:pin` | Pobranie recepty po PESEL i PIN |
| `POST` | `/api/prescriptions/buy` | Realizacja wybranych leków |
| `GET` | `/api/prescriptions/stats/active` | Liczba aktywnych recept |
| `GET` | `/api/prescriptions/stats/used` | Liczba zrealizowanych recept |
| `DELETE` | `/api/prescriptions/used` | Usunięcie wszystkich zrealizowanych recept |
| `DELETE` | `/api/prescriptions/:id` | Usunięcie pojedynczej recepty |

## Technologie

Node.js, Express.js, MongoDB (Mongoose), HTML5, CSS3, JavaScript (ES6+).

## Licencja

Projekt udostępniany na licencji MIT. Autor: [Kamil](https://github.com/kkamilll).
