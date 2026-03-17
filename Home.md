# PXE-asennus
Silloin, kun halutaan asentaa suuri määrä työasemia, asennus voidaan tehdä siten, että kone hakee käynnistyessään asennusmedian verkossa olevalta palvelimelta. Samaa tekniikkaa voidaan käyttää myös erilaisten aktiivilaitteiden ja tiettyjen oheislaitteiden laiteohjelmistojen asentamiseen. Laitteessa on oltava verkkoliityntä, joka tukee **PXE**-verkkolatausta. PXE (Preboot Execution System, pixie) on vakiintunut menetelmä, jossa laite, jolla ei ole käyttöjärjestelmää saa **DHCP**-palvelimelta (Dynamic Host Configuration Protocol) käynnistyksen yhteydessä tiedon palvelimesta, jolta se voi ladata itselleen käyttöjärjestelmän ja tarvitsemansa asetukset. Palvelimena on yleensä **TFTP**-palvelin (Trivial File Trarsfer Protocol), mutta jotkut valmistajat ovat antaneet omille toteutuksilleen muita nimiä, esim. Microsoft kutsuu omaa ratkaisuaan **WDS**-palvelimeksi (Windows Deployment Server).

![PXE-asennuksen periaate](https://github.com/Raision-seudun-koulutuskuntayhtyma/Verkkoasennus/blob/main/PXEBoot.drawio.png)

# DHCP-palvelin



