# MiauMenu — strona informacyjna

Strona informacyjna aplikacji MiauMenu dla właścicieli kotów (wersja przedpremierowa)
oraz polityka prywatności. Publikowana przez GitHub Pages.

- Strona: https://xwithin.github.io/miaumenu-landing/
- Polityka prywatności: https://xwithin.github.io/miaumenu-landing/polityka-prywatnosci.html

## Pliki

| Plik | Rola |
| --- | --- |
| `index.html` | strona główna: hero, jak działa, ekrany, linki afiliacyjne, prywatność, FAQ |
| `polityka-prywatnosci.html` | polityka prywatności (wymagana przez Awin i sklepy partnerskie) |
| `favicon.svg` | ikona karty przeglądarki |

Strona jest w pełni statyczna: bez builda, bez zależności JS, bez plików cookie i analityki.
Jedyne zewnętrzne zasoby to fonty Google (Fraunces + Inter).

## Przed użyciem w zgłoszeniu do Awin

1. Podmień `kontakt@miaumenu.app` w obu plikach HTML na realny adres w swojej domenie.
2. Uzupełnij dane wydawcy w `polityka-prywatnosci.html` (sekcja 1 — obecnie „wydawca aplikacji”).
3. Opcjonalnie dodaj własną domenę w Settings → Pages → Custom domain.

## Publikacja

Pages jest włączone dla brancha `main`, katalog `/ (root)`. Każdy commit w `main` odbudowuje
stronę w ciągu około minuty (Actions → `pages build and deployment`).

## Zasady treści

- Linki afiliacyjne są opisane wprost, w osobnej sekcji.
- Brak obietnic rabatów, rankingu karm i fikcyjnych odznak sklepów.
- Aplikacja jest opisana jako „premiera w przygotowaniu”, bo nie ma jej jeszcze w App Store
  ani Google Play.
