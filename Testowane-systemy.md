[Funkcjonariusz Mobilny](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Funkcjonariusz-Mobilny) został przetestowany z następującym sprzętem i systemami operacyjnymi:

| Typ     | Model    | Nazwa         | Wersja systemu | Komentarze |
| ------- | -------- | ------------- | -------------- | ---------- |
| telefon | A1778 | Apple iPhone 7 | iOS 14.7.1 | tylko iOS 14 (patrz niżej) |
|  | XT1955-4 | Motorola G7 Power | Android 10 | |
|  | XT2129-2 | Motorola G30 | Android 11 | |
|  | MEG7 | Xiaomi Redmi 5 Plus | Android 8.1 | |
|  | | Microsoft Lumia 640 XL Dual SIM | Windows Phone 8.1 Update 2 | tylko MTP |
|  | | Microsoft Lumia 650 Dual SIM | Windows 10 Mobile (wersja 1607) | tylko MTP |
|  | | Nokia 6220 Classic (2008) | Symbian 9.3 | tylko PTP, problem z identyfikacją modelu, ale działa |
| tablet | GT-P7100 | Samsung Galaxy Tab 10.1v (2011) | Android 4.0.4 | |
|  | SM-T590 | Samsung Galaxy Tab A (2018, 10.5) | Android 10 | błąd: często przechodzi samoczynnie w tryb PTP zamiast MTP |
| aparat cyfrowy | | Nikon P900 | | tylko PTP |
|  | YAS.1616.INT | XiaoYi Yi Action 4K |  | tylko MSC |

# Niekompatybilne systemy operacyjne

| Typ     | Model    | Nazwa         | Wersja systemu | Komentarze |
| ------- | -------- | ------------- | -------------- | ---------- |
| telefon | A1778 | Apple iPhone 7 | iOS 13.1-13.2.2 | manifest PTP jest poprawnie odczytywany, ale transfer się po chwili zawiesza |
|  |  | BlackBerry PlayBook | BlackBerry PlayBook OS (QNX) 2.1.0.1917 | identyfikuje się jako zgodny z MTP, ale kernel nie potrafi go obsłużyć |
|  | SQN100-3 | BlackBerry Q10 | BlackBerry 10 OS (10.3.3) | tryb MSC, ale kernel nie potrafi go obsłużyć |
|  | STL100-1 | BlackBerry Z10 | BlackBerry 10 OS (10.3.2) | tryb MSC, ale kernel nie potrafi go obsłużyć |
|  | GT-S6500D | Samsung Galaxy Mini 2 | Android 2.3.6 | własnościowy protokół komunikacyjny |
|  | LT26i | Sony XPeria S | Android 4.1.2 | MTP/PTP nie działa, własnościowy protokół komunikacyjny |
