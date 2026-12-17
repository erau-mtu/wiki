---
title: MeshCore vaatlejad
description: 
published: true
date: 2026-12-17T12:56:16.838Z
tags: 
editor: markdown
dateCreated: 2026-12-03T10:09:00.629Z
---

Navigeeri: [MeshCore](/et/meshcore) | [Riistvara](/et/meshcore/riistvara) | [Tarkvara](/et/meshcore/tarkvara) | [Repiiterid](/et/meshcore/repiiterid) | [Vaatlejad](/et/meshcore/vaatlejad) | [Botid](/et/meshcore/botid) | [Loendus](/et/meshcore/loendus)

Vaatleja ehk ***observer*** on MeshCore raadioseade, rakendus telefonis või arvutis, mis saadab kuuldud paketid edasi [MQTT](https://en.wikipedia.org/wiki/MQTT) **vahendaja**le Internetis. Vahendaja külge ühenduvad võrguanalüsaatorid (viited leiad [MeshCore esilehelt](/et/meshcore)) ning joonistavad vaatlejate saadetud andmete pealt ilusaid pilte ja tabeleid.

Vaatlejaks saab olla:
* [ESP protsessoriga](/et/meshcore/riistvara) [repiiter](/et/meshcore/repiiterid) millele on paigaldatud [õige tarkvara](https://observer.gessaman.com) ning evib internetiühendust ja püsitoidet (sest WiFi)
* [Home Assistant](https://www.home-assistant.io) [integratsioon](https://github.com/meshcore-dev/meshcore-ha)
* [KiekR](https://kiekr.app) moblaäpp (üle sinihamba *companion*i küljes)

# Seadistamine

Eesti vahendaja on majutatud ERAÜ andmekeskuses. Lugemine on kõigile avatud, kuid kirjutamiseks on vajalik kasutajanimi ja parool. Ligipääse haldab ES5KVLT (*es5kvlt ät erau punkt ee* või priva *Discord*is).

Vahendaja kuulab TCP portidel `1883` (MQTT), `8883` (MQTT+TLS) ja `9001` (WebSockets+TLS). Kas kasutada TLSi või mitte on isiklik eelistus. Praktikas tähendab see suuremat mälukasutust niigi kitsastes oludes tegutsevale repiiterile. Raadioeeter on avalik ruum ja MeshCore krüpto toimib sellest sõltumatult. Kasuta TLSi kui sa ei usalda internetiühenduse pakkujat repiiteri küljes.

[Ajaloolistel põhjustel](https://wiki.meshmapper.net/onboarding/) lahterdatakse Eesti MeshCore liiklus Tallinna lennujaama koodi **TLL** alla ja me ei saa seda muuta.

## Repiiter

```
set wifi.ssid SinuWifiNimi
set wifi.pwd SinuWifiParool
set wifi.powersave none

set mqtt.iata TLL
set mqtt.neighbors on

set mqtt1.preset custom
set mqtt1.server mqtt.meshcore.ee
set mqtt1.port 1883
set mqtt1.username kasutaja
set mqtt1.password parool

reboot
```

[MeshMapper](https://tll.meshmapper.net) vahendajaga ühenduse lisamine pole vajalik, sest Eesti vahendaja edastab kõik paketid ka neile.

Vaata ka [vaatleja tarkvara juhendit](https://observer.gessaman.com/docs).

## Home Assistant

TODO

## KiekR

TODO