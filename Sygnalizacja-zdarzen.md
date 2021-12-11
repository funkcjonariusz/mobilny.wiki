Funkcjonariusz Mobilny został zaprojektowany do działania w trybie "headless", czyli bez monitora i klawiatury. Zamiast nich, aby możliwa była kontrola bieżących aktywności urządzenia, używane są wyświetlacze LED/LCD:

| Model | Instalacja | Komentarze |
| --------------- | ---------- | ----- |
| [Adafruit PiTFT 2.2/2.8 inch LCD](https://learn.adafruit.com/adafruit-2-2-pitft-hat-320-240-primary-display-for-raspberry-pi) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/adafruit-pitft-2x-lcd) | sterownik oparty na buforowaniu ramek |
| [BakeBit NanoHat OLED](http://wiki.friendlyarm.com/wiki/index.php/NanoHat_OLED) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/bakebit-nanohat-oled) | dla [NanoPi NEO/NEO2](http://wiki.friendlyarm.com/wiki/index.php/NanoPi_NEO2), nie obsługuje Raspberry Pi |
| [BlinkStick Strip](https://www.blinkstick.com/products/blinkstick-strip) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/blinkstick-strip) | podłączany przez USB zamiast GPIO; nasz wybór |
| [Pimoroni Blinkt!](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-blinkt) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/pimoroni-blinkt) | nasz wybór |
| [Pimoroni Scroll HAT Mini](https://shop.pimoroni.com/products/scroll-hat-mini) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/pimoroni-scroll-hat-mini) |  |
| [Uctronics 3.5 inch Touchscreen](https://www.uctronics.com/display/uctronics-3-5-inch-touchscreen-for-raspberry-pi-with-case.html) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/uctronics-35inch-lcd) | sterownik oparty na buforowaniu ramek; raczej unikaj tego modelu |
| [Waveshare 1.44inch LCD display HAT](https://www.waveshare.com/1.44inch-lcd-hat.htm) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/waveshare-144inch-lcd-hat) |  |
| [Waveshare True color RGB LED HAT](https://www.waveshare.com/rgb-led-hat.htm) | [instrukcja](https://github.com/drivebadger/ext-mobile-drivers/tree/master/waveshare-rgb-led-hat) |  |

[To repozytorium](https://github.com/drivebadger/ext-mobile-drivers) zawiera najnowszą listę sterowników i ich dokumentacji.

## Idea

Eksfiltracja danych jest czasochłonna, zwłaszcza jeśli jest prowadzona na relatywnie powolnym urządzeniu, zamiast na normalnym komputerze. Dlatego też kluczowa jest wiedza, co się aktualnie dzieje na Twoim urządzeniu:

- czy podłączony dysk został prawidłowo rozpoznany?
- czy udało się dopasować prawidłowy klucz odzyskiwania do podłączonego zaszyfrowanego dysku?
- czy proces eksfiltracji nadal działa, czy już zakończył działanie?
- inne ważne zdarzenia?

Najprostszą metodą kontroli tego typu zdarzeń będąc w terenie, potencjalnie wśród osób, które nie powinny wiedzieć, co właściwie robisz, jest użycie prostego wyświetlacza LED, który za pomocą kilku kolorowych diod pokaże w dyskretny sposób, co się akurat dzieje z urządzeniem:

<img src="https://m.media-amazon.com/images/I/710Azn2ePJL._AC_SL1024_.jpg" width="300">


## Kanały

Funkcjonariusz Mobilny obsługuje wiele różnych modeli wyświetlaczy, o bardzo różnych możliwościach, a nawet różnych filozofiach działania. Interfejs do obsługi wyświetlaczy został przygotowany w taki sposób, aby umożliwić łatwą implementację obsługi kolejnych modeli, niezależnie od sposobu wyświetlania przez nie danych.

Dlatego też wymagania wobec każdego wyświetlacza są bardzo proste i zarazem bardzo ogólne: musi obsługiwać od 8 do 10 niezależnych kanałów, gdzie każdy kanał jest reprezentowany przez:

- wielokolorową diodę LED
- kolumnę jednokolorowych diod LED
- wiersz tekstu na wyświetlaczu LCD (lub LED, eInk i dowolnym innym)
- inny sposób sygnalizacji, który jest w stanie pokazać przynajmniej 6 różnych stanów (w tym stan domyślny - wyłączony)

Kanały są numerowane od 0 (do 7..8..9). W przypadku wymienionych wyżej wyświetlaczy, kanałem 0 jest pierwsza dioda LED albo pierwszy wiersz tekstu.

Każdy sterownik posiada moduł tłumaczący zdarzenia emitowane przez Funkcjonariusza Mobilnego na konkretne możliwości danego urządzenia - dla wyświetlacza Waveshare True color RGB LED HAT wygląda to następująco:

```
$events = array (
    "shutdown"                                 => array(-1, "off"),
    "ready"                                    => array(0, "yellow"),
    "target_ready"                             => array(0, "green"),
    "target_disconnected"                      => array(0, "yellow"),
    "media_device_detected"                    => array(7, "green"),
    "media_device_processed"                   => array(7, "off"),
    "operation_started"                        => array(-2, "green"),
    "operation_finished"                       => array(-2, "off"),
);
```

Gdzie same nazwy kolorów poszczególnych diod LED są następnie tłumaczone na składowe kolorów:

```
$colors = array (
    "off"    => array(  0,   0,   0),
    "red"    => array(255,   0,   0),
    "green"  => array(  0, 255,   0),
    "blue"   => array(  0,   0, 255),
    "orange" => array(255,  30,   0),
    "yellow" => array(255,  70,   0),
    "purple" => array(255,   0, 255),
    "white"  => array(255, 255, 255),
);
```





## Global and per-partition events

There are exactly 8 types of events, from which some are global (mapped to slot 0), while others are related to exfiltrated devices - where slot number is mapped to partition number. Thanks to it, a simple 8 LED display can show stages of up to 7 parallel operations.

Global events (slot 0):

- `shutdown` - turn of all display, disable all LED pixels etc., depending on device type
- `ready` - Mobile Badger device is ready to work after boot
- `target_ready` - target drive was connected, recognized and mounted
- `target_disconnected` - target drive was disconnected, fallback drive will be used

Per-partition events (slots 1 to 7..9):

- `media_device_detected` - MTP/PTP device was detected, and its exfiltration is about to start; represented by **last slot**
- `media_device_processed` - MTP/PTP exfiltration is done
- `operation_started` - hard drive was detected, and its exfiltration is about to start; each partition gets its own event, eg. `/dev/sdb1` is mapped to slot 1, `/dev/sdb2` mapped to slot 2 and so on
- `operation_finished` - partition exfiltration is done

This way, if you connect a modern Windows drive with many hidden/recovery/reserved partitions, you will always properly see, which operations are done, and which are still in progress.

# Kwestie techniczne
## Złącza i kompatybilność
## Sterowniki natywne i oparte na buforowaniu ramek obrazu
