# Faza 1: wybór odpowiedniej platformy, instalacja systemu

Zanim zabierzesz się za instalację czegokolwiek, musisz dokonać wyboru [platformy sprzętowej](Polecany-sprzet) - wybór ten determinuje zarówno możliwe systemy operacyjne, jak i sam sposób ich instalacji:

- platforma Raspberry Pi to Raspbian (obecnie [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/)), względnie [Ubuntu for Raspberry Pi](https://ubuntu.com/download/raspberry-pi) - pobrany obraz systemu musisz nagrać na kartę pamięci, a następnie, koniecznie przed pierwszym startem systemu, na pierwszej partycji [utworzyć pusty plik o nazwie "ssh"](https://linuxize.com/post/how-to-enable-ssh-on-raspberry-pi/) (bez rozszerzenia)
- platforma NanoPi ([NEO2](https://download.friendlyarm.com/nanopineo2) i [NEO3](https://download.friendlyarm.com/nanopineo3)) to Ubuntu w specjalnej wersji od FriendlyElec (pobrany obraz systemu po nagraniu na kartę pamięci jest gotowy do pracy)
- normalny komputer stacjonarny lub laptop - [Debian](https://www.debian.org/distrib/), [Ubuntu](https://ubuntu.com/download), [Kali Linux](https://www.kali.org/get-kali/) lub inny klon Debiana z [systemd w wersji 229](https://lwn.net/Articles/676160/) lub wyższej (czyli wydany w 2016 lub później) - pobrany obraz musisz nagrać na płytę CD lub pen drive'a i wykonać standardową instalację systemu
- Macbook (w tym z [procesorem M1](https://support.apple.com/en-us/HT211814)) - [Kali Linux](https://www.kali.org/get-kali/) (patrz niżej)

### Raspberry Pi - Raspbian czy Ubuntu?

[Wybierając platformę](Polecany-sprzet#sprz%C4%99t-mobilny-do-dzia%C5%82a%C5%84-w-ukryciu---co-wybra%C4%87-i-dlaczego) Raspberry Pi, masz do wyboru 2 systemy: Raspbian lub Ubuntu. Różnice między nimi:
- Raspbian (oryginalnie dostępny tylko w wersji 32-bitowej) - jest to system Debian, mocno zmodyfikowany pod Raspberry Pi, z różnymi dodatkowymi narzędziami i prekonfigurowany do działania w trybie graficznym
- Raspberry Pi OS (czyli [64-bitowy Raspbian](https://pimylifeup.com/raspberry-pi-64-bit/)) - tej wersji raczej unikaj, gdyż ma ona jeszcze (grudzień 2021) różne drobne niedoróbki
- Ubuntu 20.04 for Raspberry Pi - dostępne w wersjach 32- i 64-bit, obsługuje tylko model Raspberry Pi 4, jego potencjalną przewagą jest większa zgodność ze standardowym Ubuntu Server, oraz nieco nowsze wersje pakietów z oprogramowaniem, niż w przypadku Debiana

### Wersja 32- czy 64-bitowa?

Jeśli Twoja wybrana platforma ma 3 GB RAM lub mniej, a masz dla niej wybór pomiędzy 32- i 64-bitowym systemem operacyjnym, wybierz [wersję 32-bitową](https://www.lubby.org/ebooks/memory/32bit.htm), gdyż zarządza ona dużo efektywniej tak niewielką ilością pamięci. System 64-bitowy opłaca się dopiero od 4 GB RAM.

### Kali Linux - pełna instalacja czy tryb Live USB Persistence?

Decydując się na użycie Kali Linuxa masz dwie możliwości:

1. Pobrać [obraz instalacyjny](https://www.kali.org/get-kali/#kali-bare-metal) dla wybranej architektury sprzętowej i wykonać pełną instalację, jako podstawowy system na komputerze (albo jako multi-boot, czego jednak nie polecamy).

2. Pobrać [obraz Live](https://www.kali.org/get-kali/#kali-live):
- [zapisać go na dysk zewnętrzny](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Instalacja#faza-2-instalacja-kali-linuxa) 
- stworzyć na tym dysku dodatkową, trzecią, [szyfrowaną partycję](https://www.kali.org/docs/usb/usb-persistence/) na dane
- każdorazowo uruchamiać system z tego dysku w trybie Live USB Encrypted Persistence (prawie identycznie jak w przypadku [Funkcjonariusza](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Jak-zacz%C4%85%C4%87%3F), tyle że w kolejnych krokach zamiast Funkcjonariusza musisz zainstalować Funkcjonariusza Mobilnego)

Ten drugi tryb daje Ci największe możliwości: Kali Linux pracuje tak samo jak gdyby był normalnie zainstalowany na komputerze, pozwalając też na **zaszyfrowanie partycji z danymi** (co w ogóle nie jest możliwe na Raspberry Pi).

Z drugiej strony, uruchamianie Kali Linuxa w tym trybie (nawet bez szyfrowania partycji) wymaga użycia ekranu i klawiatury, aby manualnie wybrać czwartą lub piątą opcję w menu startowym - co jest z reguły bezproblemowe na laptopie, ale już może stanowić poważny problem na komputerze stacjonarnym działającym w trybie headless.

# Faza 2: instalacja Funkcjonariusza Mobilnego

### Instalacja podstawowa

Uruchom nowo zainstalowany system. Upewnij się, że masz połączenie z Internetem (podłącz kabel lub skonfiguruj sieć Wi-fi), po czym otwórz terminal tekstowy i wykonaj `sudo su -` aby przełączyć się na roota. Będąc już rootem, wykonaj kolejno:

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
git clone https://github.com/drivebadger/ext-veracrypt /opt/drivebadger/external/ext-veracrypt
```

(dlaczego [Drive Badger](https://github.com/funkcjonariusz/projekt/wiki/Pytania#funkcjonariusz-vs-drive-badger)?)

### Konfiguracja i dodatki funkcjonalne

Powyższe 3 repozytoria to wersja minimum - wystarczająca, aby uruchomić proces eksfiltracji danych, ale nie będzie on działał optymalnie. Do powyższego zestawu musisz jeszcze dorzucić wybrane [repozytoria konfiguracyjne](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) i [hooki](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Hooki) - klonując je do katalogów odpowiednio `/opt/drivebadger/config` i `/opt/drivebadger/hooks`:

- to dotyczy **również Twoich dodatkowych repozytoriów** (spoza przestrzeni nazw [github.com/drivebadger](https://github.com/drivebadger))
- możesz używać również repozytoriów prywatnych - [tutaj](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja#instalacja-repozytorium-prywatnego) masz instrukcję ich instalacji i późniejszej aktualizacji
- możesz też używać repozytoriów SVN - skrypt `/opt/drivebadger/update.sh` również je rozpoznaje i aktualizuje
- możesz też ręcznie (albo własnymi skryptami) tworzyć podkatalogi wewnątrz `/opt/drivebadger/config` i `/opt/drivebadger/hooks` - jesteś wówczas odpowiedzialny za zarządzanie zawartością tych podkatalogów

Upewnij się, że zainstalowałeś wszystkie komponenty, których zamierzasz używać (zobacz [ten artykuł](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) oraz poniższy przykład gotowego skryptu instalacyjnego jako przykłady komponentów, jakie masz do wyboru).

### Klucze szyfrujące

Funkcjonariusz Mobilny wspiera 4 najbardziej istotne metody szyfrowania: [Apple FileVault](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(FileVault)), [Bitlocker](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(Bitlocker)), [LUKS](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(LUKS)) i [VeraCrypt](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(VeraCrypt)).

Oczywiście aby odszyfrowanie czegokolwiek było możliwe, musisz jeszcze zainstalować repozytoria z hasłami i/lub kluczami odzyskiwania (jeśli posiadasz tylko te hasła/klucze) - lub wgrać klucze przypisane do dysków do katalogu `/etc/drivebadger/keys`. Dokładną instrukcję znajdziesz na [tej stronie](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow#przechowywanie-kluczy).

Prywatne repozytoria z kluczami [instalujesz podobnie](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja#instalacja-repozytorium-prywatnego) jak prywatne repozytoria konfiguracyjne:

```
GIT_SSH=/opt/drivebadger/internal/git/helper.sh \
	GIT_KEY=~/.ssh/id_github_nazwa-repozytorium \
	git clone \
	git@github.com:twoj-uzytkownik-github/nazwa-repozytorium.git \
	/opt/drivebadger/config/nazwa-repozytorium
```

### Modyfikatory systemy plików

Funkcjonariusz Mobilny posiada funkcjonalność [modyfikacji systemu plików](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Modyfikacja-systemu-plikow) w locie, zaraz po jego eksfiltracji. Aby z niej skorzystać, musisz najpierw stworzyć własny injector - zobacz [repozytorium z przykładami](https://github.com/drivebadger/injectors-playground). Mając gotowe repozytorium z injectorem, instalujesz je w katalogu `/opt/drivebadger/injectors` w sposób identyczny, jak instaluje się [hooki](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Hooki).

Pamiętaj, że **w Polsce dozwolone jest używanie tej funkcji tylko w celach testowych**, ew. technicznego przygotowania działań, które mają być prowadzone już poza polską jurysdykcją.

### Uzbrojenie dysku

W terminalu tekstowym, jako root, wykonaj:

`cd /opt/drivebadger/setup/mobile && ./install.sh`

Spowoduje to uzbrojenie komputera - od teraz, każde podłączenie i odłączenie urządzenia USB będzie generować zdarzenie, obsługiwane następnie przez skrypty Funkcjonariusza Mobilnego - najczęściej będzie to po prostu eksfiltracja danych.


Jeśli chcesz już po uzbrojeniu dysku, trwale przywrócić tryb graficzny, wykonaj na terminalu polecenie:

`systemctl set-default graphical.target`


# Przykładowy skrypt instalacyjny

Poniższy przykład powinien być uruchamiany na terminalu jako użytkownik `root`. Instaluje on wszystkie możliwe komponenty:

```
apt update
apt install git

git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/hook-wcxftp /opt/drivebadger/hooks/hook-wcxftp
git clone https://github.com/drivebadger/hook-fstab /opt/drivebadger/hooks/hook-fstab
git clone https://github.com/drivebadger/exclude-windows /opt/drivebadger/config/exclude-windows
git clone https://github.com/drivebadger/exclude-macos /opt/drivebadger/config/exclude-macos
git clone https://github.com/drivebadger/exclude-linux /opt/drivebadger/config/exclude-linux
git clone https://github.com/drivebadger/exclude-antivirus /opt/drivebadger/config/exclude-antivirus
git clone https://github.com/drivebadger/exclude-software /opt/drivebadger/config/exclude-software
git clone https://github.com/drivebadger/exclude-devel /opt/drivebadger/config/exclude-devel
git clone https://github.com/drivebadger/exclude-user /opt/drivebadger/config/exclude-user
git clone https://github.com/drivebadger/exclude-erp /opt/drivebadger/config/exclude-erp
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
git clone https://github.com/drivebadger/ext-veracrypt /opt/drivebadger/external/ext-veracrypt

# w tym miejscu instalujesz własne repozytoria:
# - paczki z kluczami szyfrującymi do dysków; przykład: https://github.com/drivebadger/keys-bitlocker-demo
# - ewentualne hooki, injectory i inne dodatki funkcjonalne

cd /opt/drivebadger/setup/mobile && ./install.sh
```












2. Now you need to clone all chosen Drive Badger [configuration repositories](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) and [hook repositories](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Hooki) into respectively `/opt/drivebadger/config` and `/opt/drivebadger/hooks` directories:

- this includes also your own (or 3rd party) repositories outside [github.com/drivebadger](https://github.com/drivebadger) namespace
- for Github private repositories, see scripts inside `/opt/drivebadger/internal/git` directory - you can use them to setup deployment keys, to update everything using `/opt/drivebadger/update.sh` script next time
- you can also use SVN repositories
- you can also manually create subdirectories there

3. Make sure that you cloned everything that you want to use (see our reference install script below, as checklist). Then execute:

`cd /opt/drivebadger/setup/mobile && ./install.sh`

This will:

- install all required external components
- "arm" your computer by enabling custom rules that intercept events of plugging in USB devices
