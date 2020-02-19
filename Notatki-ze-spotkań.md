## 2020-02-18
### Cel spotkania:
* update postępów projektowych
* live-demo działania programu (gotowych części)
* prezentacja dotychczasowych rezultatów
* ustalenie zakresu danych i szczegółów wizualizacji w aplikacji

Ze względu na problemy z rozpoznawaniem niektórych twarzy powiększyliśmy zbiór danych kandydatów na prezydenta (ok. 10 zdjęć/os.), co pozwoliło znacznie poprawić wyniki ([testowe nagranie](https://drive.google.com/file/d/1DE4cV2yhn7uJy2yW7NKEzOZY8PDrTfXA/view?usp=sharing)). <br>
Strumienie video są pobierane przez tuner i Raspberry (obecnie TVP1, Polsat, TVN) i przetwarzane do kilkunastu klatek/s. Informacja o wykryciu danego kandydata zapisywana jest do bazy (MySQL), która posłuży do zasilenia aplikacji (Dash/Heroku).
Wspólnymi siłami wybraliśmy obszary, które chcemy pokazać w apce, pozostawiając możliwość dodania kolejnych modułów w razie potrzeby. Oprócz przygotowania wizualizacji planowane jest późniejsze wykorzystanie zgromaszonych danych np. podczas organizowanych warsztatów.

### Praca domowa
Dopracować funkcjonalności związane z zapisem danych i rozpocząć budowanie bazy. 

***

## 2020-01-21
### Cel spotkania:
* omówienie dotychczasowego kodu
* ustalenie sposobu prezentacji działania programu
* rozpisanie i rozdzielenie zadań do wykonania

Model do detekcji i rozpoznawania twarzy radzi sobie z płynnym przetwarzaniem video streamowanego z YouTuba w rozdzielczości 720p na przeciętnym laptopie bez większego problemu. Przy pominięciu wyświetlania rezultatów na ekranie (chyba najbardziej obciążająca część działania!) jesteśmy w stanie przetwarzać obraz z kilku źródeł równolegle. <br>
Ustaliliśmy, że ze względu na rozpoczynający się sezon wyborczy jako podsumowanie projektu przygotujemy aplikację śledzącą kilka głównych stacji telewizyjnych i rozpoznając przy tym obecność polityków różnych ugrupowań i kandydatów na prezydenta. Całość zbierzemy w interaktywnym raporcie dla porównania częstości pojawiania się różnych osób, wyłonienia sejmowych "gwiazd ekranu" i ew. różnic w czasie antenowym poszczególnych partii w zależności od stacji. <br> 
Lista zadań na ten moment (może ulec modyfikacjom) i osób, które deklarowały zajęcie się nimi (oczywiście pomoc innych w każdym z punktów jest mile widziana):
1. Przygotowanie opisanych zdjęć i encodingów twarzy jako bazy do rozpoznawania (Igor)
2. Uruchomienie i konfiguracja maszyny do analizy video i bazy do gromadzenia wyników 
3. Dostosowanie kodu do źródeł obrazu i sprawdzenie wydajności przy większej liczbie streamów (Łukasz)
4. Przygotowanie apki z wizualizacjami wyników (Darek)

### Praca domowa
Sprawdzamy zasoby sprzętowe i dostępne online stacje telewizyjne. Przydadzą się też szelkie interesujące przykłady wizualizacji, które mogą być inspiracją do apki (prawdopodobnie w Dash-u). Nieobecnych na ostatnim spotkaniu zapraszamy do włączania się w wybrane/wszystkie zadania - pracy dla każdego wystarczy ;) 

***

## 2020-01-07
### Cel spotkania:
* sprawdzenie nowej lokalizacji spotkań
* przetestowanie detekcji twarzy na obrazie z kamery
* porównanie wydajności używanego dotychczas modelu z alternatywnymi

Od początku 2020 roku spotykamy się na Wydziale Nauk Technicznych Uniwersytety Warmińsko-Mazurskiego.<br>
Na bazie tutoriali przygotowaliśmy skrypt do streamowania obrazu z kamery i zaznaczania obszarów wykrytych przez model twarzy. Dotychczasowy (używany przy zdjęciach) model działa wolniej i jest bardziej podatny na zmiany oświetlenia/pozycji twarzy, zatem jeśli pojawi się potrzeba wykorzystania czegoś wydajniejszego skorzystamy z alternatywnego (szczegóły [tutaj](https://www.pyimagesearch.com/2018/02/26/face-detection-with-opencv-and-deep-learning/)).

### Praca domowa
Przetestowanie tworzenia/zapisu encodingów z live-video i czasu potrzebnego do porównania ich między sobą. 

***

## 2019-12-04
### Cel spotkania:
* zastosowanie rozwiązań z tutoriali pod nasze potrzeby
* przetestowanie działania rozpoznawania twarzy na własnym datasecie

Wspólnie omówiliśmy kod obejmujący etapy: <br>
a) ładowania dowolnego zdjęcia jako input, <br>
b) zlokalizowania na nim twarzy i utworzenia dla nich encodingów (jako wzorca do wyszukiwania), <br>
c) wyszukania wszystkich zdjęć w wskazanej ścieżce, <br>
d) powtórzenia tworzenia encodingów dla kolejnych plików datasetu i porównywania wektorów z wyszukiwanymi, <br>
e) zwrócenia listy wszystkich zdjęć zawierających twarze znalezione w inpucie.

Pierwszy problem, który napotkaliśmy wiąże się z dość dużymi wymaganiami sprzętowymi w przypadku wykorzystania modelu CNN do lokalizacji twarzy (powolne działanie bez GPU) i pracy na zdjęciach w pełnej rozdzielczości (potrzebna znacznie większa ilość pamięci). Jeśli program ma być stosunkowo uniwersalny i działać lokalnie na różnych maszynach następnym krokiem będzie zmiana rozmiaru obrazów "w locie" i sprawdzenie czy nie ucierpi na tym dokładność wyszukiwań. <br>
Następnie zabierzemy się za testowanie na większych zbiorach (obecny, roboczy zestaw zawierał od 0 do 3 twarzy na wzorcu i kilkanaście zdjęć testowych) i tworzenie wersji .exe programu.

### Praca domowa
Fork repozytorium projektu, utworzenie środowiska z minimalnym zestawem bibliotek, uzupełnienie brakujących fragmentów kodu (resize, zrzut wyników) i sprawdzenie różnych wariantów input/dataset.  

***

## 2019-11-13
### Cel spotkania:
* ustalić podstawową funkcjonalność programu
* rozwiązać ewentualne problemy z instalacją bibliotek

Podczas spotkania przedyskutowaliśmy pomysły na formę programu (aplikacja online vs pracująca na maszynie lokalnej) i potencjalne komplikacje, które mogą się pojawić podczas użytkowania przez końcowego odbiorcę. Ustaliliśmy, że w pierwszej kolejności skupiamy się na stworzeniu działającego prototypu, a pozostałe decyzje podejmiejmy po sprawdzeniu wydajności i wymagań sprzętowych na większej ilości/jakości zdjęć. 

Plan w "wersji minimalnej" projektu zakłada:
* możliwość załadowania obrazu przez użytkownika
* wyszukanie twarzy jako wzór do porównywania 
* znalezienie w podanej lokalizacji wszystkich obrazów z poszukiwaną osobą
* zapis wyniku wyszukiwania (na początek ścieżek do plików)

Dodatkowe elementy do rozważenia:
* wyszukiwanie więcej niż jednej twarzy jako wzorca (np. wszystkie zdjęcia pary)
* możliwość zapisu wszystkich znalezionych zdjęć do wskazanej lokalizacji (+ ew. resize do wspólnej rozdzielczości)
* zmiana nazw plików na podstawie metadanych obrazu i porządkowanie chronologiczne
* nienadzorowane klastrowanie (bez wzorca) i rozdzielenie do katalogów zdjęć poszczególnych osób

### Praca domowa
Przejść od początku do końca tutorial: [Face recognition with OpenCV, Python, and deep learning](https://www.pyimagesearch.com/2018/06/18/face-recognition-with-opencv-python-and-deep-learning/)