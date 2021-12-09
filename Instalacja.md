# Faza 1: wybór odpowiedniej platformy, instalacja systemu

Zanim zabierzesz się za instalację czegokolwiek, musisz dokonać wyboru [platformy sprzętowej](Polecany-sprzet) - wybór ten determinuje zarówno możliwe systemy operacyjne, jak i sam sposób ich instalacji:

- platforma Raspberry Pi to Raspbian (obecnie [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/)), względnie [Ubuntu for Raspberry Pi](https://ubuntu.com/download/raspberry-pi) - pobrany obraz systemu musisz nagrać na kartę pamięci, a następnie, koniecznie przed pierwszym startem systemu, na pierwszej partycji [utworzyć pusty plik o nazwie "ssh"](https://linuxize.com/post/how-to-enable-ssh-on-raspberry-pi/) (bez rozszerzenia)
- platforma NanoPi ([NEO2](https://download.friendlyarm.com/nanopineo2) i [NEO3](https://download.friendlyarm.com/nanopineo3)) to Ubuntu w specjalnej wersji od FriendlyElec (pobrany obraz systemu po nagraniu na kartę pamięci jest gotowy do pracy)
- normalny komputer stacjonarny lub laptop - [Debian](https://www.debian.org/distrib/), [Ubuntu](https://ubuntu.com/download), [Kali Linux](https://www.kali.org/get-kali/) lub inny klon Debiana z [systemd w wersji 229](https://lwn.net/Articles/676160/) lub wyższej (czyli wydany w 2016 lub później) - pobrany obraz musisz nagrać na płytę CD lub pen drive'a i wykonać standardową instalację systemu
- Macbook z [procesorem M1](https://support.apple.com/en-us/HT211814) - w przypadku Kali Linuxa masz dwie możliwości:
   - pobrać [obraz instalacyjny](https://www.kali.org/get-kali/#kali-bare-metal) i go zainstalować zamiast Mac OS
   - pobrać [obraz Live](https://www.kali.org/get-kali/#kali-live) i go każdorazowo [uruchamiać](https://support.apple.com/pl-pl/guide/mac-help/mchlp1034/mac) w trybie Live USB Encrypted Persistence (podobnie jak w przypadku [Funkcjonariusza](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Jak-zacz%C4%85%C4%87%3F), tyle że zamiast Funkcjonariusza musisz zainstalować Funkcjonariusza Mobilnego) - zaletą tego trybu jest możliwość [zaszyfrowania partycji z danymi](https://www.kali.org/docs/usb/usb-persistence/)


### First stage - installing your chosen Debian/Ubuntu version

1. Choose your hardware. Of course you are not bound to the [recommended hardware](Polecany-sprzet) - if you eg. have existing Raspberry Pi device, you can use it. Just test, if it gives you expected performance.

2. Choose your Linux distribution. Mobile Badger can work on any Linux distribution that uses [systemd version 229](https://lwn.net/Articles/676160/) or newer, however is tested with Debian, Ubuntu and Raspbian.

If your chosen hardware has 3 GB RAM or less, we advise that you choose 32-bit version (if you have 32- and 64-bit version to choose). Also, if you choosed specialized hardware like Raspberry Pi, it is better to use a specialized distribution (eg. Raspbian), with dedicated kernel version and additional userland tools, than generic Ubuntu for ARM.

3. Install and configure your Linux.


### Second stage - installing and configuring Mobile Badger

1. Open the terminal, execute `sudo su -` to become root, and execute:

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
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
