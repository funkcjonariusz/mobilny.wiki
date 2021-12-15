Funkcjonariusz Mobilny zapisuje eksfiltrowane dane:
- na nośniku wewnętrznym (karcie pamięci w przypadku platform Raspberry Pi i NanoPi, albo dysku SSD w przypadku [innych platform](Polecany-sprzet) - jest to tzw. tryb "fallback storage")
- na zewnętrznym dysku USB SSD (zwanym dyskiem na dane, lub w niektórych miejscach "celem" - z ang. "target drive")

# Jak działa wykrywanie podłączanych dysków

Kiedy urządzenie klasy USB Mass Storage jest podłączane (lub odłączane) do komputera z Linuxem, jądro generuje całą serię różnych zdarzeń, które mechanizm `udev` przetwarza za pomocą reguł i we współpracy z demonem `systemd` konfiguruje odpowiednie interfejsy - np. pliki urządzeń w katalogu `/dev`, czy linki symboliczne w różnych katalogach.

Konkretnie w przypadku podsystemu "usb" i zdarzeń "add", dodawane są linki symboliczne dla poszczególnych partycji w katalogach `/dev/disk/by-uuid` i `/dev/disk/by-id` (i kilku innych, które nie są tutaj istotne).

Funkcjonariusz Mobilny rozszerza standardowe reguły `udev` o kilka własnych, które dla każdej nowo skonfigurowanej partycji tworzą dynamiczną usługę `systemd`, która z kolei uruchamia eksfiltrację danych z tej partycji. Szczegółowo wygląda to następująco:

- rozpoznanie typu i ustawień partycji
- sprawdzenie czy jest [zaszyfrowana](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow) (przy użyciu dokładnie tych samych mechanizmów i kluczy, co w przypadku Funkcjonariusza)
- odszyfrowanie (jeśli udało się znaleźć pasujący klucz)
- zamontowanie tylko do odczytu
- uruchomienie [hooków](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Hooki) (ponownie, dokładnie tych samych, co w przypadku Funkcjonariusza)
- właściwa eksfiltracja (z użyciem tych samych [repozytoriów konfiguracyjnych](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja), co w przypadku Funkcjonariusza)
- jeśli udało się [dopasować jakiś injector](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Modyfikacja-systemu-plikow):
   - przemontowanie partycji w tryb do zapisu (jeśli urządzenie pod spodem na to pozwala, a Linux obsługuje zapis do tego typu systemu plików)
   - uruchomienie injectora (jeśli udało się zamontować system plików do zapisu)
- odmontowanie

# Pliki `ignore.uuid`

Pliki `ignore.uuid` (dostarczane w [repozytoriach konfiguracyjnych](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja)) zawierają listy identyfikatorów partycji (UUID), po jednym w każdej linii:

```
2021-02-18-17-44-06-00
2021-02-18-17-16-26-00
1366-8586
FFFF-FFFF
```

Partycje zdefiniowane w tych plikach (może być ich wiele, dostarczonych przez kilka odrębnych repozytoriów) będą kompletnie ignorowane przez Funkcjonariusza Mobilnego.

Dostępne są 2 gotowe, publiczne repozytoria z plikami `ignore.uuid`:
- [ignore-known](https://github.com/drivebadger/ignore-known) - lista realnych, dobrze znanych identyfikatorów UUID różnych wersji partycji z Kali Linuxem Live (nie ma sensu eksfiltrować gotowych obrazów ISO) - repozytorium to jest domyślnie instalowane przez [przykładowy skrypt instalacyjny](Instalacja#przyk%C5%82adowy-skrypt-instalacyjny)
- [target-demo](https://github.com/drivebadger/target-demo) - repozytorium demonstracyjne (nie powinieneś go bezpośrednio instalować, ale przygotować na jego podstawie własne repozytorium prywatne), pokazujące jak skonfigurować swoje własne urządzenia z Funkcjonariuszem i Funkcjonariuszem Mobilnym

# Pliki `target.uuid`

Pliki `target.uuid` zawierają listy identyfikatorów partycji (UUID), po jednym w każdej linii - identycznie do plików `ignore.uuid`.

Partycje zdefiniowane w plikach `target.uuid` będą:
- automatycznie montowane w katalogach typu `/media/targets/sda1` (gdzie `sda1` jest identyfikatorem urządzenia i partycji w systemie, np. `/dev/sda1`)
- symlinkowane do `/media/target` (zawsze będzie to **najnowszy podłączony dysk**)

Jeśli podłączysz do Funkcjonariusza Mobilnego więcej niż 1 dysk na dane jednocześnie, wówczas:
- tylko ostatni podłączony i prawidłowo rozpoznany dysk będzie używany do zapisywania danych
- odłączenie **dowolnego** z dysków spowoduje przełączenie Funkcjonariusza Mobilnego w tryb "fallback storage"

Aby to naprawić, po prostu odłącz swój dysk na dane, poczekaj 10 sekund i podłącz go ponownie. Natomiast jeśli chcesz **zmienić dysk** (który się np. zapełnił), najpierw odłącz stary, potem podłącz nowy - nigdy odwrotnie.

# Skrypt `rebuild-uuid-lists.sh`

Pliki `ignore.uuid` i `target.uuid` nie są używane bezpośrednio - zamiast tego, po każdej aktualizacji urządzenia, pliki te są przetwarzane przez skrypt `/opt/drivebadger/internal/mobile/rebuild-uuid-lists.sh`, który generuje z nich docelowe pliki konfiguracyjne, nie zawierające już komentarzy ani pustych linii.

Jeśli wgrywasz aktualizacje na swoje urządzenia z Funkcjonariuszem Mobilnym inaczej niż za pomocą skryptu `/opt/drivebadger/update.sh` aktualizującego sklonowane repozytoria Git, pamiętaj aby na końcu procesu aktualizacji uruchomić skrypt `rebuild-uuid-lists.sh`.



# Additional requirements for target partitions:

1. For best performance, target partitions should be formatted as `ext4`, however it's not required. You can use any Linux-writable filesystem type. However, as opposite to Drive Badger persistent partitions, LUKS encryption is not supported here.

2. Target filesystem has to have already created one of the following directory chains:

```
.support/.files
.files/.data
files/data
```

Exfiltrated data is then saved to eg. `/media/target/.files/.data/20210723/$deviceserial/$partition` subdirectory.

If neither of these directory chains is found, then fallback storage will be used. This is a kind of "security by obscurity" mechanism, that at least prevents accidential showing names and serial numbers of exfiltrated devices, when someone accidentally attached your target drive to quickly inspect its contents. You can put eg. some movies or mp3 files inside its root directory, while `.files` directory will be hidden by many file managers.


# Can Drive Badger Kali persistent partitions can be used with Mobile Badger?

Yes, but only unencrypted ones. LUKS encryption is not supported.

Drive Badger device contains 3 partitions (or more):
- the first 2 are standard Kali Linux partitions - their UUIDs should be added to `ignore.uuid` file
- third partition (or in general, partition labeled `persistence`) should be added to `target.uuid` file
- if you created additional partitions (encrypted or not), their UUIDs should also be added to `ignore.uuid` file


# Fallback storage

When:

- no target drive is connected
- any previously active target drive was disconnected
- target drive doesn't contain any of required directories

then all exfiltrated data are saved to internal memory card or hard drive (depending on [your chosen hardware](Recommended-hardware)), in eg. `/media/fallback/20210723/$deviceserial/$partition` subdirectory.
