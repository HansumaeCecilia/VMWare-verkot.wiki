# VMWare kehitysympäristönä

Mahdollistaa ns. puhtaan tietokoneen luomisen projektia varten. VMWare Pro-versiossa on myös mahdollisuus tallentaa virtuaalikoneen (Virtual Machine, VM) tila, jolloin on käytettävissä koko tietokonetta koskeva historiatieto (snapshot), joka vastaa ohjelmakoodin versiohallintaa.

## VMWare-verkot

Kun tietokoneeseen (host) luodaan uusi virtuaalikone (guest), se liitetään johonkin kolmesta VMWaren vakioverkoista. Oletuksena uusi kone luodaan NAT-verkkoon (Network Address Translation). Siinä virtuaalikoneelle annetaan internet-osoite. Koulussa se on vakioitu siten, että NAT-verkossa osoitesarjana on `192.168.196.0/24`. Se kannattaa muuttaa samaksi myös kotona, jolloin koulusta tuodut virtuaalikoneet toimivat suoraan kotikoneessa ilman verkkoasetusmuutoksia. Oikea tietokone eli VMWare-host käyttää silloin IP-osoitetta `192.168.196.1` ja virtuaalikone eli VMWare-guest saa osoitteensa NAT-verkon DHCP-palvelimelta (Dynamic Host Configuration Protocol). Jos se on ensimmäinen VM, se saa osoitteekseen `192.168.196.128`. Kun VM liikennöi internettiin, VMWare NAT-palvelin vaihtaa sen IP-osoitteen oikean tietokoneen todelliseksi IP-osoitteeksi. NAT-palvelin löytyy osotteesta `192.168.196.2`. Se toimii samalla reitittimenä todelliseen lähiverkkoon.

![VMWare-verkon kaavio](https://github.com/HansumaeCecilia/VMWare-verkot/assets/122267926/3f138f82-7fec-4234-a479-ab6435dd550e)

## DHCP-palvelin

DHCP (Dynamic Host Configuration Protocol) on palvelu- ja protokollamääritys siitä, miten tietokone saa automaattisesti toimivat IP-asetukset. VMWaren DHCP jakaa virtuaalikoneille osoitetta välillä `192.168.196.128`- `192.168.196.250`. Verkkopeitteenä (net mask) on oletuksena `255.255.255.0`. Sen avulla koneet saavat tiedon siitä, mikä osa IP-osoitteesta kuuluu verkko-osaan ja mikä koneosaan. `255`, joka on binäärimuodossa `11111111` kertoo, että vastaavat osoitteen 8 bittiä (octet) kuuluvat verkko-osaan. `0`, joka on binäärimuodossa `00000000` puolestaan kertoo, että oktetti kuuluu koneosaan. Esimerkin tapauksessa koneen `192.168.196.128` IP-osoitteesta `192.168.196` kuuluu verkko-osaan eli verkon osoite on `192.168.196.0`. Koneosa osoitteesta on viimeinen oktetti `128`. Tietoliikenteessä puhutaan okteteista, kun kyseessä on 8 bitin kokonaisuus. Tämä siksi, että eri aikoina tavun (byte) pituus on vaihdellut viidestä kahdeksaan bittiin. Koneelle ei voi koskaan antaa osoitetta, jonka koneosa on `0` tai `255`. IP-osoitetta, jossa kaikki koneosan bitit olisivat `-1`-bittejä ei voi myöskään antaa koneelle. Osoitetta kutsutaan suunnatuksi levitysosoitteeksi (directed broadcast address). IP-osoite `255.255.255.255` on puolestaan yleislevitysosoite (broadcast address), jolla paketin voi lähettää kaikkien verkkojen kaikille koneille. Jokaisen reitittimen ja palomuurin tehtävä on suodattaa nämä yleislevitysosoitteella varustetut paketit.

Nykyisin ei ole tarvetta jakaa verkko- ja koneosaa pisteen kohdalta (8 bitin välein), vaan jakaminen voidaan tehdä vapaasti välillä 2 - 30 bittiä. Tällöin puhutaan ns. CIDR-merkinnästä (Classless Inter Domain Routing) tai luokattomista IP-osoitteista. Maski määritellään verkko-osaan kuuluvien bittien määrän perusteella, virtuaalikoneemme tapauksessa se olisi 192.168.196.128/24.

Esimerkkejä verkkopeitteistä:

<html>
<body>
<!--StartFragment-->

192.168.196.128 | 255.255.255.0 | 24 | 192.168.196 | 128 | 254
-- | -- | -- | -- | -- | --
172.16.184.250 | 255.255.0.0 | 16 | 172.16 | 184.250 | 65534
10.54.27.144 | 255.0.0.0 | 8 | 10 | 54.27.144 | 16 miljoonaa

<!--EndFragment-->
</body>
</html>

Alunperin verkkopeitettä ei tarvittu, vaan IP-osoitteen ensimmäisestä oktetista voitiin päätellä verkko- ja koneosien välinen raja. Kyseessä ovat ns. luokalliset osoitteet (class based addressing scheme).

* A-luokka 1 - 127 16 miljoonaa konetta / verkko, järjetön määrä yhteen verkkoon
* B-Luokka 128 - 191, 65 tuhatta konetta / verkko, edelleen liian suuri määrä koneita yhteen verkkoon
* C-luokka 192 - 223, 254 konetta / verkko, useimille suuryrityksille liian pieni
* D-luokka 224 -239, ryhmälähetysosoitteet (multicast group)
* E-luokka 240 - 255, kokeilut ja kehitysprojektit (experimental)

> 😄 Ja ymmärsivät aikoinaan varata oman koneen sisäiseen liikenteeseen viimeisen A-luokan. Windows-koneiden reititystaulussa ohjataan kaikki `127`-alkuisiin osoitteisiin liikenteen yhteen loopback-osoitteeseen `127.0.0.1` eli vedettiin 16 miljoonaa osoitetaa kankkulankaivoon.