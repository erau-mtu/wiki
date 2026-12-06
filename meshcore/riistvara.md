---
title: MeshCore riistvara
description: 
published: true
date: 2026-12-06T20:23:39.088Z
tags: 
editor: markdown
dateCreated: 2026-10-26T11:12:53.025Z
---

Navigeeri: [MeshCore](/et/meshcore) | [Riistvara](/et/meshcore/riistvara) | [Tarkvara](/et/meshcore/tarkvara) | [Repiiterid](/et/meshcore/repiiterid) | [Vaatlejad](/et/meshcore/vaatlejad) | [Botid](/et/meshcore/botid) | [Loendus](/et/meshcore/loendus)

Kõik MeshCore seadmed koosnevad suuresti samadest komponentitest, sõltumata rollist (*companion*, repiiter, sensor või ruum). Samad kiibid leiab nii lõppkasutajale suunatud raadioseadme *aka **companion***i kui ka [repiiteri](/et/meshcore/repiiterid) seest. Seadme roll defineeritakse [tarkvara](/et/meshcore/tarkvara) abil. Natukene suunab valiku suunas ka tootja visioon. Kui teoorias saab *companion*ina kasutada kohmakat päikesepaneeliga karpi, siis praktikas pole see mobiilseks kasutamiseks kõige mugavam lahendus.

Tuntumad nimed on [Elecrow](https://www.elecrow.com), [Heltec](http://heltec.org), [LilyGo](https://lilygo.cc), [RAK](https://store.rakwireless.com) ja [Seeed Studio](https://seeedstudio.com). Valikut tegema asudes märkad ruttu kordumakippuvaid täheühendeid ja koode:
* nRF ja ESP on protsessorid. Nende versioone on mitmeid, aga peamine erinevus on energiatarbes. Esimene on viimasest kuni viis korda säästlikum. Kuid viimasega saab ka WiFi, mis võimaldab *companioni*t või repiiterit üle IP-võrgu näppida.
* SX1262, LR1110 jmt on LoRa raadiokivid. Esimene on odav ja populaarne, LRidel on sisseehitatud GPS/GNSS.

# Valmislahendused

Valik on turul kirju. Suurte akudega, väikeste akudega. Ekraaniga ja ekraanita. Tehases kaasa pandud (välised) antennid kipuvad enamasti kehvad olema ja eelpaigaldatud [tarkvaraks](/et/meshcore/tarkvara) on tihti hoopis *Meshtastic*, mis ei ole *MeshCore*ga ühilduv.

## *Companion*id

**Companion** on raadioseade MeshCore võrgu kasutamiseks. Mõni eelistab ühte seadet, mõni mitut - üks kaasaskandmiseks koos nutitelefoniga, teine kodus arvutis kasutamiseks. Mobiilsel kasutusel on oluline kompaktsus ja aku kestvus, mõnel juhul ka vastupidavus. Kodus laua taga istudes tuleb mõelda kuidas seda arvutis kasutada - USB või WiFi. Näiteks kui USB-C port asub seadme põhjal, siis ei saa kaabliühendusega (ka laadimisel) *companion*i püstiselt hoida (lahendus: tee ise alus). Saadaval on ka ekraani ja klaviatuuriga mudeleid, mida saab kasutada ilma mobiiltelefonita.

### Elecrow ThinkNode M1

Kompaktne nRF *companion* sinihambaga kasutamiseks. Väga kerge, vastavalt maitsele võib mõelda vutlarile. 1200 mAh aku kestab sõltuvalt kasutusest paarist päevast nädalani. Antenn võib lahjaks jääda. Uue antenni valimisel pane tähele, et ühendus on RP-SMA. Sisseehitatud GPSi saab füüsilisest lülitist sisse-välja lülitada.

* [Tootja koduleht](https://www.elecrow.com/thinknode-m1-meshtastic-lora-signal-transceiver-powered-by-nrf52840-with-154-screen-support-gps.html)
* [MeshCore Ninja](https://meshcore.ninja/device/thinknode-m1/)
* [Saksamaa Amazon](https://www.amazon.de/-/en/dp/B0FPLWYB8R/)
* [Vutlarikandidaat](https://www.amazon.de/-/en/dp/B092R5ZCPN) (lõika kääridega sobivad augud lisaks ja põleta narmad)

### RAK WisMesh Pocket V2

Tugeva korpusega (aga mitte veekindel) nRF *companion* sinihambaga kasutamiseks. Aku rekordid 3 nädala kanti, kuid pinge langemisel alla 3,6 voldi võib TX nõrgemaks jääda. Antenn on kehva, aga SMA ühendus teeb asendamise lihtsaks.

* [Tootja koduleht](https://store.rakwireless.com/products/wismesh-pocket)
* [MeshCore Ninja](https://meshcore.ninja/device/rak-wismesh-pocket-v2/)
* [Hollandi Hexaspot](https://hexaspot.com/products/wismesh-pocket-v2-ready-to-use-meshtastic-device)

### Heltec Mesh Node T1

Väike ja tubli ning tolmu- ja niiskuskindel (IP65) nRF *companion* sinihambaga kasutamiseks. Nupud on raskesti vajutatavad, kuid pika peale lähevad veidi pehmemaks. Antenn on nõrk, seega sobib kasutamiseks piirkonnas kus repiiterid ei asu kaugel. Aku kestus nädala kandis, vahel veidi rohkemgi. Hea seade testimaks reaalseid leviolusid, sest tegemist on just sellise formaadiga mida tavainimene või laps koolikotis kaasas kannaks.

* [Tootja koduleht](https://heltec.org/project/mesh-node-t1/)

### SenseCAP Card Tracker T1000-E

Krediitkaardi suurune veekindel (IP65) õhuke (6,5 mm) GPSiga ilma ekraanita seade, mida on mugav taskus kanda. 700 mAh aku peab ilma GPSita vastu mitu päeva. Laadimiseks on vaja spetsiaalset kaablit. Sisseehitatud väike antenn pole väga võimekas, aga lähedal asuva repiiteri levialas töötab kenasti.

* [Tootja koduleht](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html)

## Repiiterid

Repiiterite valmislahendused ei ole tegelikult päris valmis, vaid vajavad tihti natukene kohendamist. Kuid põhiline keerukus on sinu eest juba ära tehtud - kõik on ilusasti korpusesse laotud!

### Seeed Studio SenseCAP Solar Node P1

Populaarne kompaktne repiiter. Saadaval ka kallim *pro* versioon, mis tuleb akudega ja GPSiga. GPS aga sööb rohkem akut ja väga täpne kellaaeg pole repiiteril oluline (GPSi saab tarkvaraliselt välja lülitada). Akud leiab kohalikust kaubandusvõrgust. Kaasa pandud antenn sobib vaid katsetamiseks. N-tüüpi antenni saab paigaldada vaheklambri avadesse.

Kui metallmast, millele paigaldatakse, jääb antenni kõrvalt jooksma, siis sellel on negatiivne mõju antennile. Soovitav leida viis antenni mastist eemale viimiseks, näiteks tippu. Sobiv kaabel tuleb ise teha või panna adapter, sest korpusel on RP-SMA ühendus ja neid valmiskaableid on keeruline leida.

Seeed-i müüdavatel N pistikuga antennidel on 30 cm pikkune RP-SMA kaabel kaasas. Väikese vaevaga saab ka sisemise kaabli vahetada IPEX-SMA vastu, aga tähelepanu tuleb pöörata niiskuskindluse säilitamisele.

* [Tootja koduleht](https://www.seeedstudio.com/SenseCAP-Solar-Node-P1-for-Meshtastic-LoRa-p-6425.html)

### Heltec MeshTower V2

TODO

* [Tootja koduleht](https://heltec.org/project/meshtower/)

### RAK WisMesh Repeater

TODO

* [Tootja koduleht](https://store.rakwireless.com/products/wismesh-meshtastic-solar-repeater)

# Tee ise

Kui valid lõbusa meisterdamise tee, siis ei ole vahet millist rolli sihid, sest mõnusaks nokitsemiseks sobivad kõik plaadid. Küsimus on ainult nendes paljudes pisidetailides mis sul vastu ööd uinuda ei lase.

## Heltec T114

TODO

## Heltec V4

Ülipopulaarne, mitmekülgne ja kurikuulus ESP plaat, mis väärib eraldi [lehte](/et/meshcore/riistvara/heltecv4).

# Antennid

Järgnevad antennid on VNAga kontrollitud ja kvalifitseeruvad headeks:

* hexaspot.com: [Whip SMA/RP-SMA](https://hexaspot.com/products/flexible-lora-antenna-868mhz)
* hexaspot.com: [Tactical SMA](https://hexaspot.com/products/hexaspot-tactical-gooseneck-antenna-868mhz)
* getic.ee: [Alfa 868 5 dBi N-tüüp](https://www.getic.ee/product/alfa-lora-halow-antenna-868mhz-5-dbi)
* photopoint.ee: [Teadmata päritoluga pooleteisemeetrine N-tüüpi jalutuskepp mis kindlasti ei ole 12 dBi](https://www.photopoint.ee/vorguseadmed/2570888-lora-antenna-868mhz-12dbi-150cm) (tuntud kasutaja: ES5TV-R1)

# Kaablid ja ühendused

Eritellimusel erineva pikkuse ja pistikutega kaableid valmistavad:
* [TehnoTurg-T](https://www.tehnoturg.ee) Tallinnas
* [WiMo](https://www.wimo.com/en/cable-configurator) Saksamaal

Lühemaid, kuni kahemeetriseid, sabasid sobib teha järgnevast [TehnoTurg-T](https://www.tehnoturg.ee) pakutavast materjalist:
* [RG58 C/U MIL koaksiaalkaabel](https://www.tehnoturg.ee/et/rg58-c-u-mil-coaxial-cable-50ohm-o5mm-black)
*  [RP-SMA isane nurgaga pistik](https://www.tehnoturg.ee/et/catalog/product/view/id/9887/)
*  [SMA isane pistik](https://www.tehnoturg.ee/et/sma-male-connector-plug-crimp-solder-for-rg58-rf195)
*  [N emane pistik](https://www.tehnoturg.ee/et/n-female-jack-crimp-solder-rg58)

Vajalikud tööriistad:
* [Kaabli puhastaja](https://www.tehnoturg.ee/et/lisavarustus/workshop-tools/312s-3-blade-stripper-for-coaxial-cables-rg213-214-rf400)
* [Lõiketangid](https://www.tehnoturg.ee/et/lisavarustus/workshop-tools/pg-tr25-side-cutter-128mm)
* [Pistiku tangid](https://www.tehnoturg.ee/et/ht-336f2-crimp-pliers-rg58-174-316)

# Filtrid

* sysmocom.de: [863-870 MHz cavity filter](https://shop.sysmocom.de/868-863..870-MHz-cavity-filter-ISM-LoRa-SigFox-Helium/cf866.5-kt30)

# Akud

* oomipood.ee: [Li-ion Samsung 18650 3,6V 3,5Ah](https://www.oomipood.ee/product/liion_aku_18650_36v_3500mah_8a_samsung_sdi)
* akuladu.ee: [Li-ion  Xtar 18650 3,6V 3,5Ah](https://akuladu.ee/toode/li-ion-xtar18650-36v-35ah-panasonic/)

# Päikesepaneelid

* offgridtec.com: [10W 12V monokristallpaneel](https://www.offgridtec.com/en/offgridtecr-10w-mono-12v-solar-panel.html)
