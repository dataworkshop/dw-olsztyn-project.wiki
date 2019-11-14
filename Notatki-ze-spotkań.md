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