# Deep Learning — laboratory

Materiały i rozwiązania ćwiczeń do przedmiotu **Uczenie głębokie i jego zastosowania**.

Radosław Lesiewicz.

Nr albumu: 112554.

wrx107323

## Laboratorium 1 — środowisko, tensory i gradienty

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab01_Srodowisko_tensory_gradient_rozwiazania.ipynb)

Notatnik zawiera rozwiązania i wyjaśnienia pomocne przy nauce. Uruchom komórki po kolei.

Komórka z California Housing pobiera zbiór danych przy pierwszym uruchomieniu, więc wymaga wtedy internetu. Pozostałe ćwiczenia można uruchomić lokalnie na CPU; GPU jest opcjonalne.

## Laboratorium 2 — od perceptronu do MLP

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab02_Perceptron_MLP_rozwiazania.ipynb)

Notatnik zawiera rozwiązania i wyjaśnienia pomocne przy nauce. Uruchom komórki po kolei.

Kod działa również na CPU. Krótszy trening można włączyć zmienną `DL_FAST=1`.

## Laboratorium 3 — klasyfikacja, regresja i regularyzacja w Keras

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab03_Keras_klasyfikacja_regresja_rozwiazania.ipynb)

Notatnik zawiera rozwiązania i wyjaśnienia pomocne przy nauce. Uruchom komórki po kolei.

Fashion-MNIST i California Housing są pobierane przy pierwszym uruchomieniu, więc wtedy potrzebny jest internet.

## Laboratorium 4 — CNN i transfer learning

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab04_CNN_transfer_learning_rozwiazania.ipynb)

Notatnik zawiera rozwiązania i wyjaśnienia pomocne przy nauce. Uruchom komórki po kolei.

Pobranie Fashion-MNIST, CIFAR-10 i wag MobileNetV2 wymaga internetu; trening CNN najlepiej uruchomić na GPU.

## Laboratorium 5 — sieci PyTorch dla danych tabelarycznych

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab05_PyTorch_tabelaryczne_analiza_wynikow_rozwiazania.ipynb)

Notatnik obejmuje trening MLP, analizę metryk, wyciek danych, walidację krzyżową i dobór hiperparametrów. Uruchom komórki po kolei.

California Housing jest pobierany przy pierwszym użyciu; pełny trening i wielokrotna walidacja mogą potrwać dłużej na CPU. Tryb skrócony można włączyć zmienną `DL_FAST=1`.

## Laboratorium 6 — autoenkodery i redukcja wymiarowości

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab06_Autoenkodery_redukcja_wymiarowosci_rozwiazania.ipynb)

Notatnik porównuje PCA i autoenkodery, obejmuje klasteryzację, odszumianie oraz wykrywanie anomalii. Uruchom komórki po kolei. Pierwsze uruchomienie pobiera MNIST. Na CPU można włączyć krótszy tryb przez `DL_FAST=1`; wyniki tego trybu są orientacyjne.
