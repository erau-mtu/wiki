---
title: Virtuaalne privaatserver (VPS)
description: 
published: true
date: 2027-01-01T23:04:39.684Z
tags: hosting
editor: markdown
dateCreated: 2026-08-31T13:04:50.991Z
---

ERAÜ liige saab aadressil [pilveportaal.erau.ee](https://pilveportaal.erau.ee) ise luua oma serverid. Teenuse kirjeldus, riistvara ja võrk on lehel [ERAÜ andmekeskus](/et/andmekeskus).

> **Lühidalt:** loo konto → lisa SSH võti → loo server → ühenda SSH-ga → ava vajalikud pordid.
{.is-success}

## Enne alustamist

Vaja on kolme asja:

- ERAÜ liikmesust
- telefoni autentimisrakendust (näiteks Aegis, Google Authenticator või Microsoft Authenticator)
- SSH võtit

Portaal töötab eesti, inglise ja vene keeles.

## 1. Loo konto

1. Ava [pilveportaal.erau.ee](https://pilveportaal.erau.ee) ja vali **Registreeru**.
2. Sisesta nimi, e-posti aadress ja kutsung. Kui kutsungit ei ole, kirjuta lühike selgitus, kes sa oled.
3. Vali parool.
4. Seadista kaheastmeline sisselogimine: skaneeri QR-kood autentimisrakendusega ja sisesta kuuekohaline kood.
5. Oota, kuni administraator konto kinnitab.

> Kuni kinnitamiseni saab sisse logida, aga servereid luua ei saa.
{.is-info}

## 2. Lisa SSH võti

SSH-ga pääseb serverisse ainult võtmega. Portaal paneb võtme serverisse loomise ajal, seega lisa see **enne esimese serveri tegemist**.

1. Kui võtit veel ei ole, tee see oma arvutis:

   ```bash
   ssh-keygen -t ed25519
   ```

2. Ava portaalis **SSH võtmed** ja vali **Lisa võti**.
3. Kleebi avaliku võtme faili sisu (`~/.ssh/id_ed25519.pub`).

> Privaatvõtit (fail ilma `.pub` lõputa) ära kellelegi anna.
{.is-warning}

## 3. Loo server

1. Ava **Minu serverid** ja vali **Uus server**.
2. Vali operatsioonisüsteem.
3. Vali suurus ja anna serverile nimi.
4. Vajuta **Loo server**. Server on mõne minutiga valmis ja saab automaatselt oma avaliku IPv4 aadressi.

| | Virtuaalmasin | Konteiner (LXC) |
|---|---|---|
| Sobib, kui | vajad oma kernelit või Dockerit | tahad kerget ja kiiresti käivituvat serverit |
| Süsteemid | Ubuntu 24.04, Ubuntu 26.04, Debian 13 | Debian 13, Ubuntu 24.04 |
| Suurim suurus | 4 vCPU, 8 GB mälu, 80 GB ketast | 4 vCPU, 4 GB mälu, 40 GB ketast |
{.dense}

> Korraga saab olla kuni **kolm serverit** ning kokku 4 vCPU-d, 8 GB mälu ja 80 GB ketast.
{.is-info}

## 4. Ühenda serveriga

- **SSH:** kopeeri käsk serveri lehelt. Kasutajanimi ja aadress peavad täpselt klappima.
- **Konsool:** nupp **Konsool** avab serveri ekraani brauseris. Sisse saab serveri lehel näidatud algparooliga. Konsool aitab ka siis, kui võrk või SSH serveris katki läheb.

## 5. Ava pordid

Uuel serveril on internetist lahti ainult SSH (port 22) ja ping. Kui paned käima näiteks veebiserveri, ava port serveri lehel jaotises **Tulemüür**.

- Avatud port on lahti kogu internetile, ka teistele liikmetele. Ava ainult see, mida päriselt vajad.
- E-kirju serverist otse saata ei saa, sest väljuv port 25 on suletud.

> Server on avalikus internetis. Hoia tarkvara uuendatud ja ära luba SSH-s parooliga sisselogimist.
{.is-warning}

## 6. Halda serverit

| Tegevus | Kus |
|---|---|
| Käivita, seiska, taaskäivita | serveri lehe nupud |
| Muuda suurust | serveri leht, oma kvoodi piires |
| Snapshot enne riskantset muudatust | serveri leht, **Snapshotid** |
| Koopia serverist | serveri leht, **Klooni** |
| Kustuta | server läheb esmalt prügikasti, kust selle saab taastada |
{.dense}

> Ka prügikastis olev server hoiab kinni kvooti ja IP-aadressi. Kustuta see lõplikult, kui seda enam vaja ei ole.
{.is-info}

## Reeglid

- Server on mitteäriliseks raadioamatöörluseks: nii nõuavad 44net aadresside kasutustingimused ([ARDC](https://www.ardc.net/about/)).
- Serveri sisu ja turvalisuse eest vastutab selle omanik.
- Varukoopiaid ERAÜ ei tee. Snapshot ei ole varukoopia, sest see asub samas salvestuses.
- Võrku häiriv või teisi ründav server pannakse kinni.

## Kui midagi ei tööta

| Mure | Mida teha |
|---|---|
| Parool ununes | Kirjuta administraatorile, kes saadab lingi uue parooli valimiseks. |
| Telefon või autentimisrakendus kadus | Kirjuta administraatorile. |
| SSH ei ühendu | Kontrolli, et kasutad serveri lehel olevat käsku ja õiget võtit. Vaata konsoolist, kas server töötab. |
| Uut serverit ei saa luua | Kvoot on täis või vabu aadresse ei ole. Tühjenda prügikast või küsi administraatorilt. |
| Muu mure | Kirjuta portaali vestlusse või aadressile [help@erau.ee](mailto:help@erau.ee). |
{.dense}
