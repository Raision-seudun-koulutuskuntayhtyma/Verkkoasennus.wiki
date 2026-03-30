# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. PXE (Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta (Dynamic Host Configuration Protocol) käynnistyksen yhteydessä tiedon palvelimesta, jolta se voi ladata itselleen käyttöjärjestelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Trarsfer Protocol), mutta jotkut valmistajat ovat antaneet omille toteutuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

![PXE-asennuksen periaate](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/blob/main/PXEBoot.drawio.png)

## Materiaalia

Ohjeen taustamateriaaleina on käytetty mm. seuraavia lähteitä:
* [Debian Wiki: PXEBootInstall](https://wiki.debian.org/PXEBootInstall)
* [Debian Wiki: DebianInstaller/Preseed](https://wiki.debian.org/DebianInstaller/Preseed)
* [Debian Trixie installation manual: 4.5. Preparing Files for TFTP Net Booting](https://www.debian.org/releases/trixie/amd64/ch04s05.en.html) ja siitä seuraavat sivut

> [!TIP]
> Pikaohje käyttäjän sudo-ryhmään lisäämiseksi:
> ```
> $ su -
> # usermod -a -G sudo käyttäjätunnus
> # reboot
> ```

# DHCP-palvelin

DHCP-palvelin antaa työasemille niiden tarvitsemat IP-asetukset. PXE-käytössä on lisäksi määriteltävä, mistä osoitteesta asennusmedian sisältävät TFTP-palvelin löytyy sekä minkä niminen levykuvatiedosto on. Lisäksi voidaan määritellä asetustiedostoja, jotka neuvovat, miten käyttöjärjestelmä pitää asentaa. Asetukset määritellään DHCP-lisäasetuksissa (options). 
Linux- ja Windows-asetukset sisältävät samat asetukset, mutta tapa, jolla ne määritellään eroaa ulkoisesti ja nimityksiltää jonkin verran.

## DHCP-asetukset Linux-koneessa

Asetetaan asennuskoneelle kiinteäksi IP-osoitteeksi `192.168.253.19` ja asennetaan suositeltu DHCP-palvelin: `sudo apt install isc-dhcp-server`.

DHCP-palvelimelle täytyy määrittää seuraavat asetukset lähetettäväksi asiakaskoneille.

| Lisäasetus | Esimerkki |
|---|---|
| next-server | next-server 192.168.253.19
| filename | filename "debian-installer/amd64/bootnetx64.efi"

Debianin asennusohjeen mukaisesti luodaan DHCP-palvelimelle sopiva konfiguraatio. Seuraavassa esimerkissä on asetustiedosto `/etc/dhcp/dhcpd.conf` kokonaisuudessaan, tässä esimerkkinä vain kolmelle koneelle tarjoillaan netbootia.

```shell
default-lease-time 600;
max-lease-time 7200;

allow booting;

# in this example, we serve DHCP requests from 192.168.253.(80 to 120)
# and we have a router at 192.168.253.1
subnet 192.168.253.0 netmask 255.255.255.0 {
  range 192.168.253.80 192.168.253.120;
  option broadcast-address 192.168.0.255;
  option routers 192.168.253.1;             # our router
  option domain-name-servers 10.66.0.2;     # DNS server address
  next-server 192.168.253.19;               # DHCP and TFTP server
  filename "pxelinux.0"; # setting a default, might be wrong for "non defaults"
}

group {
  next-server 192.168.253.19;                # our Server
  # A253-05
  host a253-05 {
      hardware ethernet 84:A9:3E:8C:24:9B;
      filename "debian-installer/amd64/bootnetx64.efi";
  }
  # A253-12
  host a253-12 {
      hardware ethernet 84:A9:3E:8C:1C:7F;
      filename "debian-installer/amd64/bootnetx64.efi";
  }
  # A253-19
  host a253-19 {
      hardware ethernet 84:A9:3E:8C:24:42;
      filename "debian-installer/amd64/bootnetx64.efi";
  }
}
```

Lisäksi pitää vielä konfiguroida verkkokortti, jota dhcp-palvelin kuuntelee. Muokkaa tiedostoon `/etc/default/isc-dhcp-server` riville `INTERFACESv4=""` lainausmerkkien sisään koneen verkkokortin nimi, esim. `ens0`. Voit katsoa koneen verkkokortin nimen komennolla `ip addr`.

> [!TIP] 
> Jos tässä kohdassa tulee jotain ongelmia, muista lokeja katsoessasi laittaa ennen `journalctl`-komentoa myös `sudo`, tai saatat saada tyhjän lokin.

## Linux-pohjainen TFTP-palvelin ja netboot-image

Asennetaan Debianin asennusohjeessa suositeltu paketti `tftpd-hpa` apt:ta käyttäen. Kyseisellä paketilla oletusjuurihakemisto tftp:n kautta tarjoiltaville tiedostoille on `/srv/tftp`.

Siirrytään kyseiseen hakemistoon (`cd`) ja ladataan [asennusohjeen](https://www.debian.org/releases/forky/amd64/ch04s02.en.html) ohjeen mukaan netbootia varten tarvittavat tiedostot, puretaan ne tar-komennolla (x=extract, a=auto detect compression, f=file).

```sh
sudo wget https://www.nic.funet.fi/debian/dists/trixie/main/installer-amd64/current/images/netboot/netboot.tar.gz
sudo tar xaf netboot.tar.gz
rm netboot.tar.gz
```

dhcpd:n ja tftpd:n asetusten muuttamisen jälkeen täytyy käynnistää uudelleen molemmat daimonit:
```sh
sudo systemctl restart tftpd-hpa
sudo systemctl restart isc-dhcp-server
```

## Netboot-imagen kustomointi

Oletuksena ylläolevilla asetuksilla koneet käynnistyvät vain Debianin käynnistysvalikkoon, josta voi valita asennuksen. Massa-asennuksissa yleensä halutaan, ettei 1) asennusta tarvitse erikseen käynnistää ja 2) ettei jokaiseen asennusohjelman kysymykseen tarvitse erikseen vastata, mieluiten ei yhteenkään ellei ole erityistä tarvetta.

Debian tarjoaa tätä varten `preseed.cfg`-tiedostoformaatin, jossa voi määritellä etukäteen vastauksia asennuksen tekemiin kysymyksiin. [Debianin oma esimerkkitiedosto](https://www.debian.org/releases/trixie/example-preseed.txt) sisältää lähes kaikki mahdolliset vastaukset; seuraava tiedosto on puolestaan sovellettu [netboot-assistant-projektin lyhyemmästä tiedostosta](https://salsa.debian.org/installer-team/netboot-assistant/-/blob/95e8d0038c66bd92ec3837fed93bf86c03966c5a/examples/preseed.cfg).

Tämä tiedosto tulee tftp-juureen, eli polkuun `/srv/tftp/preseed.cfg`.

```ini
## Preseeding only locale sets language, country and locale:
d-i debian-installer/locale string fi_FI.UTF-8
d-i keyboard-configuration/xkb-keymap select fi

## Use hostname assigned by DHCP:
d-i netcfg/get_hostname string unassigned-hostname
d-i netcfg/get_domain string unassigned-domain

## don't skip root account
d-i passwd/root-login boolean true
d-i passwd/root-password password Q2werty7
d-i passwd/root-password-again password Q2werty7

## If non-free firmware is needed for the network or other hardware, you can
## configure the installer to always try to load it, without prompting. Or
## change to false to disable asking.
d-i hw-detect/load_firmware boolean true

### Apt setup
d-i apt-setup/non-free-firmware boolean true
d-i apt-setup/non-free boolean true
d-i apt-setup/contrib boolean true

d-i mirror/country string manual
d-i mirror/http/hostname string www.nic.funet.fi
d-i mirror/http/directory string /debian
d-i mirror/http/proxy string

# Default user settings
d-i passwd/user-fullname string Testi Käyttäjä
d-i passwd/username string kayttaja
d-i passwd/user-password password Q2werty7
d-i passwd/user-password-again password Q2werty7

### Do not ask about support for non-efi systems:
d-i partman-efi/non_efi_system boolean true

### Leave this empty to use the only available hard drive:
d-i partman-auto/disk string
#d-i partman-auto/disk string /dev/sda
#d-i partman-auto/disk string /dev/vda

### Regular partitions:
d-i partman-auto/method string regular
d-i partman-auto/choose_recipe select atomic
## This makes partman automatically partition without confirmation:
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true

### Package selection
tasksel tasksel/first multiselect standard, ssh-server, gnome-desktop

### Individual additional packages to install
d-i pkgsel/include string firmware-linux git curl command-not-found

### GRUB on default disk:
d-i grub-installer/bootdev string default
```

Tämä konfiguraatio poistaa kaikki muut kyselyt, paitsi aivan asennuksen lopussa tulevan "Haluatko käynnistää uudelleen?"-kysymyksen. Jos halutaan, että järjestelmä käynnistyy uudestaan kirjautumisruutuun ilman tuota kysymystä, lisätään vielä seuraava rivi (tämä on example-preseed.cfg:stä):

```ini
# Avoid that last message about the install being complete.
d-i finish-install/reboot_in_progress note
```

Tai jos halutaan, että järjestelmä sammuttaa itsensä, lisätään vielä seuraava rivi (edellisen lisäksi):

```ini
# This is how to make the installer power off when finished, but not
# reboot into the installed system.
d-i debian-installer/exit/poweroff boolean true
```

## Grub-käynnistyslataajan valikon kustomointi

Vielä nytkään asennus ei käynnisty automaattisesti, eikä se vielä osaa hakea preseed-tiedostoa käyttöönsä. Tätä varten täytyy muokata käynnistyslataajan (`grub`) asetustiedostoa, joka löytyy polusta `/srv/tftp/debian-installer/amd64/grub/grub.cfg`. 

Lisätään aivan tiedoston alkuun seuraava rivi, joka saa käynnistyslataajan siirtymään ensimmäiseen valintaan (oletuksena `Install`) ajan (tässä 30 sek) päättyessä:
```
set timeout=30
```

Etsitään alempaa rivi, joka alkaa `menuentry 'Install'` (tämänhetkinen oletus) ja lisätään ennen sitä seuraavanlainen menuentry:
```
menuentry 'Install preseed' {
    set background_color=black
    linux    /debian-installer/amd64/linux vga=788 auto=true priority=critical url=tftp://192.168.253.19/preseed.cfg --- quiet
    initrd   /debian-installer/amd64/initrd.gz
}
```

Käynnistä varmuuden vuoksi vielä dhcpd ja ftpd uudelleen, vaikka periaatteessa mitään sitä vaativaa ei olla tehty. Katso ohje ylempää.

Kun käynnistät asennettavan tietokoneen, kannattaa ajaa ensin asennuskoneella seuraava komento, jotta voit seurata lokista, mitä tapahtuu:
```sh
sudo journalctl --follow
```

(Paina <kbd>Ctrl+C</kbd> sulkeaksesi)

### Grubin ulkonäkö

Jos grubista halutaan hieman paremmin näkyvä, esim. punataustainen, voidaan kommentoida `if background_image /isolinux/splash.png; then`-rivistä `fi`:hin saakka ja laittaa kommentoitujen rivien jälkeen seuraavat rivit:
```
set menu_color_normal=white/red
set menu_color_highlight=white/black
``` 

### Grub-konfiguraation testaaminen

Koska grubin konfiguraation virheellisyys johtaa siihen, ettei koko kone välttämättä käynnisty, ja koska käynnistelyyn tuhrautuu joka tapauksessa paljon aikaa, kannattaa tarkistaa jo etukäteen, että se on toimiva. Voidaan ladata apt:stä `grub-emu` ja komennolla `grub-emu -d /srv/tftp/debian-installer/amd64/grub/` simuloida/emuloida grubin toimintaa jo asennuskoneella. Jos valikko tulee näkyviin, kaikki lienee hyvin. Paina <kbd>C</kbd> ja kirjoita ilmestyvään kehotteeseen `exit` poistuaksesi `grub-emu`sta. Esimerkkikonfiguraation mukainen grub näyttää seuraavalta:

<img width="719" height="424" alt="kuva" src="https://github.com/user-attachments/assets/ce4c118d-5938-4b10-9d39-5282e4f5344e" />
