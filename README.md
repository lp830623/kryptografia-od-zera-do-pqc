# Kryptografia od zera do PQC — notatniki Colab

Ćwiczenia w Pythonie do kursu **„Kryptografia od zera do PQC”**: od arytmetyki modularnej i RSA po kryptografię postkwantową (ML-KEM, ML-DSA). Każdy notatnik otwiera się jednym kliknięciem w Google Colab, nie trzeba niczego instalować.

| Moduł | Temat | Czas | Notatnik |
|---|---|---|---|
| 7 | Klucz publiczny: Diffie–Hellman, Mateusz pośrodku, RSA, OAEP, szyfrowanie hybrydowe | ok. 70 min | [![Otwórz w Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lp830623/kryptografia-od-zera-do-pqc/blob/main/notebooks/m07-dh-rsa.ipynb) |
| 9 | Tablice tęczowe: kompromis czas–pamięć, sól, scrypt | ok. 60 min | [![Otwórz w Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lp830623/kryptografia-od-zera-do-pqc/blob/main/notebooks/m09-tablice-teczowe.ipynb) |
| 12 | Kraty, LWE, szyfrowanie Regeva, ML-KEM-768, ML-DSA-65, hybryda X25519MLKEM768 | ok. 75 min | [![Otwórz w Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lp830623/kryptografia-od-zera-do-pqc/blob/main/notebooks/m12-kraty-ml-kem.ipynb) |

Kolejne moduły będą dochodzić stopniowo.

## Jak pracować

1. Kliknij **Otwórz w Colab** przy wybranym module i zaloguj się kontem Google.
2. Wybierz **Plik → Zapisz kopię na Dysku**, żeby zachować swoje rozwiązania.
3. Uruchamiaj komórki po kolei (`Shift+Enter`). W komórkach ✏️ **Zadanie** zamień `...` na swój kod; komórka ✅ pod spodem od razu sprawdzi wynik.

W zadaniach występują te same postacie co w symulatorach kursu: **Matylda** wysyła wiadomości, **Leon** je odbiera, **Marta** podsłuchuje, a **Mateusz** przechwytuje i podmienia. W literaturze angielskiej te role nazywają się Alice, Bob, Eve i Mallory.

## Wymagania

Notatniki działają w standardowym środowisku Colab (Python 3). Potrzebne biblioteki to `cryptography` w wersji 47 lub nowszej (z ML-KEM i ML-DSA), `numpy` i `matplotlib`; pierwsza komórka każdego notatnika sama doinstaluje brakującą wersję. Każdy notatnik wykonuje się od początku do końca w mniej niż minutę.

## Dla prowadzących

W repozytorium są tylko wersje dla uczestników. Wersje z rozwiązaniami nie są publiczne.
