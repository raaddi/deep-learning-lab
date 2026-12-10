# Deep Learning — laboratory

Materiały i rozwiązania ćwiczeń do przedmiotu **Uczenie głębokie i jego zastosowania**.

Radosław Lesiewicz.

Nr albumu: 112554.

wrx107323

## Laboratorium 1 — środowisko, tensory i gradienty

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab01_Srodowisko_tensory_gradient_rozwiazania.ipynb)

W notatniku rozwiązuję zadania z tensorów, gradientów i prostych modeli regresyjnych. Komórki uruchamiam po kolei.

California Housing pobiera się przy pierwszym uruchomieniu, więc wtedy potrzebny jest internet. Pozostałe ćwiczenia działają lokalnie na CPU; GPU jest opcjonalne.

## Laboratorium 2 — od perceptronu do MLP

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab02_Perceptron_MLP_rozwiazania.ipynb)

W notatniku rozwiązuję zadania z perceptronu, backpropagation i sieci MLP. Są tu przykłady w NumPy, Keras i PyTorch.

Kod działa również na CPU. Krótszy trening można włączyć zmienną `DL_FAST=1`.

## Laboratorium 3 — klasyfikacja, regresja i regularyzacja w Keras

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab03_Keras_klasyfikacja_regresja_rozwiazania.ipynb)

Ćwiczę tu klasyfikację i regresję w Keras oraz sprawdzam wpływ regularyzacji i callbacków. Komórki uruchamiam po kolei.

Fashion-MNIST i California Housing pobierają się przy pierwszym uruchomieniu, więc wtedy potrzebny jest internet.

## Laboratorium 4 — CNN i transfer learning

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab04_CNN_transfer_learning_rozwiazania.ipynb)

Trenuję tu sieci CNN, sprawdzam augmentację danych i wykorzystuję MobileNetV2 w transfer learningu. Komórki uruchamiam po kolei.

Fashion-MNIST, CIFAR-10 i wagi MobileNetV2 pobierają się przy pierwszym użyciu, więc wtedy potrzebny jest internet.

## Laboratorium 5 — sieci PyTorch dla danych tabelarycznych

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab05_PyTorch_tabelaryczne_analiza_wynikow_rozwiazania.ipynb)

Trenuję MLP na danych tabelarycznych i porównuję go z klasycznymi modelami. Analizuję metryki, wyciek danych oraz walidację krzyżową.

California Housing pobiera się przy pierwszym uruchomieniu, więc wtedy potrzebny jest internet. Kod działa również na CPU; krótszy trening można włączyć zmienną `DL_FAST=1`.

## Laboratorium 6 — autoenkodery i redukcja wymiarowości

[Notatnik z rozwiązaniami i wyjaśnieniami](laboratoria/Lab06_Autoenkodery_redukcja_wymiarowosci_rozwiazania.ipynb)

Porównuję PCA z autoenkoderami i sprawdzam ich użycie do klasteryzacji, odszumiania oraz wykrywania anomalii. Komórki uruchamiam po kolei.

MNIST pobiera się przy pierwszym uruchomieniu, więc wtedy potrzebny jest internet. Kod działa również na CPU; krótszy trening można włączyć zmienną `DL_FAST=1`.
