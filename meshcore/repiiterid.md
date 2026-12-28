---
title: MeshCore repiiterid
description: 
published: true
date: 2026-12-28T20:45:37.230Z
tags: 
editor: markdown
dateCreated: 2026-10-11T09:38:46.676Z
---

Navigeeri: [MeshCore](/et/meshcore) | [Riistvara](/et/meshcore/riistvara) | [Tarkvara](/et/meshcore/tarkvara) | [Repiiterid](/et/meshcore/repiiterid) | [Vaatlejad](/et/meshcore/vaatlejad) | [Botid](/et/meshcore/botid) | [Loendus](/et/meshcore/loendus)

MeshCore võrk toetub vabatahtlike paigaldatud autonoomsetele repiiteritele. Oluline märksõna on **autonoomsus**, sest ilma selleta ei ole *mesh*-tüüpi võrku üldse mõtet ehitada. Repiiteri asukoha valikul ja paigaldamisel tuleb silmas pidada paljusid nüansse, kuid kõige olulisemad on kõrgus ja korrektne antenni paigutus. Sellest ja teistest olulisematest detailidest repiiteri seadistamise, paigaldamise, ehitamise ja hooldamise ümber käesolevas tükis.

# Seadistamine

Alustame seadistamisest, sest eeldame, et oled kiiruga juba midagi [kokku ladunud](/et/meshcore/riistvara) ja tahad õiged parameetrid sisse sööta.

Esmane repiiteri seadistus tuleb teha üle USB kasutades ühte järgnevast:
* [config.meshcore.io](https://config.meshcore.io) (vali *Console*)
* [meshcore-cli](https://github.com/meshcore-dev/meshcore-cli)
* `minicom`, `screen`, `tio` või mistahes muu *serial* liidese utikas

Repiiterit saab seadistada ka *companion*i kaudu (MeshCore rakenduses *Log In*). Selleks tuleb repiiteris seadistada administraatori parool või lisada oma *companion*i avalik võti (*Public Key*) administraatori õigusega pääsunimekirja (*Access Control*). Võtmega autentimisel jäta parooli väli tühjaks.

Näituseks käsuread mille ükshaaval sisestamisel võiksid saada hästi käituva repiiteri:

```
clock sync

setperm S1NU4V4L1KV6TI 3
set owner.info sina@example.com

set name Endla 10A
set lat 59.429584
set lon 24.733158

set radio 869.618,62.5,8,5
set tx 22
set dutycycle 10

set path.hash.mode 1
set advert.interval 0
set flood.advert.interval 24
set loop.detect strict

region default ee
region put harjumaa
region put tallinn
region save

powersaving on
set repeat on
```

## Pane tähele

* `radio` parameetri viimane number on *Coding Rate* ehk veaparanduskoodi määr. Hea asukohaga ja hoolega ehitatud repiiterile on `5` õige valik. Kehvemates oludes võib mõelda selle tõstmisele (max `8`). Tõstmine pikendab paketi saatmiseks kuluvat aega kuni 60% ja voolu läheb ka natukene rohkem. *Companion*idel on soovituslik jääda `8` juurde, sest maapinna lähedal liikuval seadmel on veaparandus olulisem kui edastuskiirus.
* `path.hash.mode` on sama mis *companion*il *Default Path Hash Size*. Väärtus `0` ehk `1-byte` on halb, sest võimaldab vaid 254 identifitseeritavat repiiterit ja toob kaasa arusaamatud *trace*id ja valenegatiivid *loop detection*is. Väärtus `1` ehk `2-byte` võimaldab aga juba 65536, mis on mitmetuhande kilomeetri raadiuses piisav maht. Väärtus `2` ehk `3-byte` võimaldaks 16 miljonit identifikaatorit, aga see on meie ja Euroopa oludes juba liiga palju ning paisutab repiiterilt repiiterile leviva paketi mahtu reaalse kasuta.
* Peale igat repiiteri taaskäivitust võiks `clock sync` teha. Vale kellaaeg repiiteri kõhus ei mõjuta põhifunktsionaalsust, kuid võib tekitada segadust kui uurida mida repiiter kuuleb ja kuidas end reklaamib. Loe lähemalt [siit](https://swaits.com/does-repeater-time-matter-in-meshcore/) (inglise keeles).