# VMWare kehitysympäristönä

Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro-versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot

Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest), se liitetään johonkin kolmesta VMWaren vakioverkoista. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan internet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare-host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare-guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWare NAT-palvelin vaihtaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osotteesta `192.168.196.2`. Se toimii samalla reitittimenä todelliseen lähiverkkoon.

![VMWare-verkon kaavio](https://github.com/HansumaeCecilia/VMWare-verkot/assets/122267926/3f138f82-7fec-4234-a479-ab6435dd550e)
