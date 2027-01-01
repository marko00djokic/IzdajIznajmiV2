---
name: api-contract-change
description: Vodi promenu API ugovora kroz Laravel i Vue slojeve. Koristi kada se dodaje, menja ili uklanja ruta pod /api/v1, polje request-a ili response-a, autorizacija endpoint-a ili funkcija u frontend/src/services. Ne koristi za internu izmenu koja ne menja ugovor.
---

# Promena API ugovora

Cilj je da backend, oba frontend adaptera, testovi i dokumentacija ostanu
usklađeni. Primeni samo korake koje promena zaista dodiruje; ne pravi poseban
plan ili specifikaciju ako ih korisnik nije tražio.

## 1. Utvrdi obim

- Pročitaj `backend/AGENTS.md` i `frontend/AGENTS.md` za slojeve koje menjaš.
- Nađi rutu u `backend/routes/api.php`, pa njen kontroler, Form Request,
  Resource, Policy i feature test.
- Nađi sve potrošače: funkciju u `frontend/src/services/`, store-ove i stranice.
- Odredi da li je promena breaking. Uklanjanje ili preimenovanje polja, novo
  obavezno polje i promena statusa ili tipa jesu. Ako korisnik to nije izričito
  tražio, zastani i potvrdi pre izmene.

## 2. Backend

- Rutu dodaj u zajednički closure `$apiRoutes`, u odgovarajuću middleware grupu.
  Isti closure služi i `/api/v1` i tranzicioni `/api/*`; ne dodaj zasebnu
  neversionisanu rutu.
- Koristi Form Request za validaciju, Resource za response i Policy/Gate za
  pristup resursu. Prijava sama nije autorizacija: proveri i vlasništvo i ulogu.
- Novo osetljivo polje ne izlaži kroz javni Resource niti ga loguj.
- Promena šeme ide kroz novu migraciju.

## 3. Frontend

- Funkciju implementiraj u **oba** adaptera, `realApi.ts` i `mockApi.ts`, sa
  istim potpisom i oblikom rezultata, pa je izvezi kroz `index.ts` sa `pick()`.
- `pick()` bez greške pada na mock kada funkcija ne postoji u `realApi.ts`.
  Zato njeno postojanje u `realApi.ts` proveri direktno; ispravan UI nije dokaz.
- Uskladi TypeScript tipove i sve potrošače iz koraka 1.

## 4. Testovi

- Feature test pokriva uspeh i, gde važi, `401`, `403` za tuđi resurs ili
  pogrešnu ulogu i `422`. Proveri oblik response-a, ne samo status.
- Za novu frontend logiku dodaj Vitest spec. Playwright smoke radi nad mock
  API-jem i ne dokazuje backend ugovor.

```bash
cd backend
php artisan test --filter=RelevantTest
php artisan route:list --path=api/v1
./vendor/bin/pint --test

cd ../frontend
npm run build
npm run test
```

## 5. Dokumentacija

- Ažuriraj `docs/05-api/contract.md` i relevantan feature dokument; po potrebi i
  `docs/05-api/examples.md`, odnosno `docs/02-architecture/data-model.md`.
- Pokreni `php ops/check-docs-links.php`.

## Gotovo je kada

- ruta postoji pod `/api/v1`, a testovi pokrivaju autorizaciju;
- oba adaptera imaju funkciju sa istim oblikom rezultata;
- `contract.md` opisuje stvarno ponašanje;
- u izveštaju stoji šta je pokrenuto, šta nije i da li je promena breaking.
