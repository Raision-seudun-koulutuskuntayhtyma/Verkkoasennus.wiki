# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. PXE (Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta (Dynamic Host Configuration Protocol) käynnistyksen yhteydessä tiedon palvelimesta, jolta se voi ladata itselleen käyttöjärjestelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Trarsfer Protocol), mutta jotkut valmistajat ovat antaneet omille toteutuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

![PXE-asennuksen periaate](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/blob/main/PXEBoot.drawio.png)

## Materiaalia

Ohjeen taustamateriaaleina on käytetty mm. seuraavia lähteitä:
* [Debian Wiki: PXEBootInstall](https://wiki.debian.org/PXEBootInstall)
* [Debian Wiki: DebianInstaller/Preseed](https://wiki.debian.org/DebianInstaller/Preseed)
* [Debian Trixie installation manual: 4.5. Preparing Files for TFTP Net Booting](https://www.debian.org/releases/trixie/amd64/ch04s05.en.html) ja siitä seuraavat sivut

# DHCP-palvelin

DHCP-palvelin antaa työasemille niiden tarvitsemat IP-asetukset. PXE-käytössä on lisäksi määriteltävä, mistä osoitteesta asennusmedian sisältävät TFTP-palvelin löytyy sekä minkä niminen levykuvatiedosto on. Lisäksi voidaan määritellä asetustiedostoja, jotka neuvovat, miten käyttöjärjestelmä pitää asentaa. Asetukset määritellään DHCP-lisäasetuksissa (options). 
Linux- ja Windows-asetukset sisältävät samat asetukset, mutta tapa, jolla ne määritellään eroaa ulkoisesti ja nimityksiltää jonkin verran.

## DHCP-asetukset Linux-koneessa

Asetetaan asennuskoneelle kiinteäksi IP-osoitteeksi edellä `192.168.253.19` ja asennetaan suositeltu DHCP-palvelin: `sudo apt install isc-dhcp-server`.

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
  range 192.168.253.80 192.168.0.120;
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
sudo systemctl restart isc-dhcpd-server
```

## Netboot-imagen kustomointi

Oletuksena ylläolevilla asetuksilla koneet käynnistyvät vain Debianin käynnistysvalikkoon, josta voi valita asennuksen. Massa-asennuksissa yleensä halutaan, ettei 1) asennusta tarvitse erikseen käynnistää ja 2) ettei jokaiseen asennusohjelman kysymykseen tarvitse erikseen vastata, mieluiten ei yhteenkään ellei ole erityistä tarvetta.

Debian tarjoaa tätä varten `preseed.cfg`-tiedostoformaatin, jossa voi määritellä etukäteen vastauksia asennuksen tekemiin kysymyksiin.