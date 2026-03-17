# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. PXE (Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta (Dynamic Host Configuration Protocol) käynnistyksen yhteydessä tiedon palvelimesta, jolta se voi ladata itselleen käyttöjärjestelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Trarsfer Protocol), mutta jotkut valmistajat ovat antaneet omille toteutuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

![PXE-asennuksen periaate](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/blob/main/PXEBoot.drawio.png)

# DHCP-palvelin

DHCP-palvelin antaa työasemille niiden tarvitsemat IP-asetukset. PXE-käytössä on lisäksi määriteltävä, mistä osoitteesta asennusmedian sisältävät TFTP-palvelin löytyy sekä minkä niminen levykuvatiedosto on. Lisäksi voidaan määritellä asetustiedostoja, jotka neuvovat, miten käyttöjärjestelmä pitää asentaa. Asetukset määritellään DHCP-lisäasetuksissa (options). 
Linux- ja Windows-asetukset sisältävät samat asetukset, mutta tapa, jolla ne määritellään eroaa ulkoisesti ja nimityksiltää jonkin verran.

## DHCP-asetukset Linux-koneessa
Yleisimmät Debian Linux lisäasetukset ilmenevät seuraavasta taulukosta:

| Lisäasetus | Esimerkki |
|---|---|
| next-server | next-server 192.168.253.20
| filename | filename "pxelinux.0"

[Debian org:n ohje](https://wiki.debian.org/PXEBootInstall#Installing_Debian_using_network_booting)
Lisäksi tarvitaan tarkemmat määritykst käynnistystiedoston lataamiseksi. Seuraavassa esimerkissä on asetustiedosto `/etc/dhcp/dhcp.conf`: kokonaisuudessaan:

```shell
default-lease-time 600;
max-lease-time 7200;

allow booting;

# in this example, we serve DHCP requests from 192.168.253.(128 to 250)
# and we have a router at 192.168.253.2
subnet 192.168.253.0 netmask 255.255.255.0 {
  range 192.168.253.128 192.168.0.250;
  option broadcast-address 192.168.0.255;
  option routers 192.168.253.2;             # our router
  option domain-name-servers 192.168.253.10; # DNS-server address
  next-server 192.168.253.20;                # DHCP and TFTP server
  filename "pxelinux.0"; # setting a default, might be wrong for "non defaults"
}

group {
  next-server 192.168.253.20;                # DHCP and TFTP server
  host tftpclient {
    # attempt to provide better match for architecture and bootfile
    if option architecture-type = 00:07 {
      filename "debian-installer/amd64/bootnetx64.efi";
    } else {
      filename "pxelinux.0";
    }
  }
}
```

# TFTP-palvelin
Linux-järjestelmissä TFTP-palvelin asennetaan määrittelemällä sille konfiguraatiotiedosto. Windows-järjestelmässä voidaan käyttää graafista käyttöliittymää tai Powershell-skriptejä.

## Linux-pohjainen TFTP-palvelin





