---
title: Andmekeskus
description: erau-datacenter
published: true
date: 2027-01-01T23:02:58.232Z
tags: 
editor: markdown
dateCreated: 2026-08-31T09:24:02.016Z
---

ERAÜ raadiosidevõrkude toimkonna (RSVT) käsutuses on oma serveririistvara, tulemüür ja avalik 44net võrk kiirusega **10 Gbit/s**. Seadmed asuvad Tallinnas TechnoTLN kesklinna linnaku serveriruumis. Andmekeskus majutab ERAÜ enda teenuseid ja liikmete servereid, et raadioamatööridele vajalikud digiteenused oleksid Eestis ja ühingu enda käes.

> **Soovid oma serverit?** Loo konto aadressil [pilveportaal.erau.ee](https://pilveportaal.erau.ee) ja loe [kasutusjuhendit](/et/andmekeskus/vps).
{.is-success}

## Pilveportaal ehk privaatserveri (VPS) teenus

ERAÜ liige saab aadressil [pilveportaal.erau.ee](https://pilveportaal.erau.ee) ise luua kuni kolm serverit, igaühel oma avalik 44net IPv4 aadress. Teenus on mõeldud raadioamatööri hobiprojektidele: vahendusjaamade ja digisidevõrkude teenused, APRS, DMR, katsetused ja õppimine.

| Mida liige saab | Väärtus |
|---|---|
| Servereid liikme kohta | kuni **3** |
| Ressursid liikme kohta kokku | **4 vCPU**, **8 GB** mälu, **80 GB** ketast |
| Virtuaalmasinad | Ubuntu 24.04, Ubuntu 26.04, Debian 13 |
| Konteinerid (LXC) | Debian 13, Ubuntu 24.04 (kuni 4 GB mälu ja 40 GB ketast) |
| Aadress | üks avalik IPv4 aadress serveri kohta vahemikust `44.30.195.0/24`, ilma NAT-ita |
| IPv6 | praegu ei ole |
| Ligipääs | SSH võtmega ja konsool brauseris |
| Serveri eluiga | server ei aegu ega seisku ise |
{.dense}

### Tingimused

- Konto saab ERAÜ liige. Iga uue konto kinnitab administraator ja kaheastmeline sisselogimine (2FA) on kohustuslik.
- Suuremat mahtu või erilahendust saab küsida RSVT-lt: [help@erau.ee](mailto:help@erau.ee).

> 44net aadresse tohib ARDC reeglite järgi kasutada ainult **mitteäriliseks raadioamatöörluseks**. Äriteenuseid serveris pidada ei tohi.
{.is-info}

> Teenust peetakse vabatahtlike jõul ja parima võimaluse piires. Hooldustööde ajal võib see katkeda ja tööaja garantiid ei ole. ERAÜ liikmete serveritest **varukoopiaid ei tee**: olulistest andmetest hoia koopiat mujal.
{.is-warning}

- [Pilveportaali kasutusjuhend *Konto loomisest esimese serverini, samm-sammult*](/et/andmekeskus/vps)
- [Ava pilveportaal *pilveportaal.erau.ee*](https://pilveportaal.erau.ee)
{.links-list}

## Riistvara

Serverid on HPE BladeSystem c7000 raamis töötavad HPE ProLiant BL460c Gen9 labaserverid, mille annetas K-Space. Pilveportaali liikmete servereid kannab kahest serverist koosnev Proxmox VE klaster.

| Osa | Kirjeldus |
|---|---|
| Pilveportaali klaster | 2 × HPE BL460c Gen9, kummaski 2 × Intel Xeon E5-2697 v3 (28 tuuma, 56 lõime) |
| Mälu | kokku umbes 1,2 TB |
| Salvestus | Ceph, igast kettast hoitakse kolme koopiat eri serverites |
| Virtualiseerimine | Proxmox VE: KVM virtuaalmasinad ja LXC konteinerid |
| Võrk | 10 Gbit/s ühendused, internet EENeti kaudu |
| Kellaaeg | oma GPS-iga NTP ajaserver |
{.dense}

## Võrk ja tulemüür

ERAÜ võrku kaitseb oma **Palo Alto Networksi PA-1410** tulemüür, mis on ühendatud nelja 10 Gbit/s liiniga. Liikmete serverite ees on lisaks eraldi värav, mis jagab aadresse ja filtreerib liiklust.

- **Oma avalik aadress.** Iga server saab 44net aadressi automaatselt (DHCP). Aadressi valib portaal ja see püsib serveril kogu selle eluea.
- **Oma tulemüür.** Igal serveril on tulemüür, mida liige juhib portaalis. Uuel serveril on väljast lahti ainult SSH (port 22) ja ping. Teised pordid avab liige ise.
- **Naabrid on nagu internet.** Liikmete serverid näevad üksteist samamoodi nagu ülejäänud internetti: pääseb ainult nendesse portidesse, mille omanik on avanud.
- **Suletud pordid.** Serverist välja on suletud e-posti saatmine (TCP 25) ja Windowsi failijagamise pordid (135, 139, 445). Sissepoole on suletud pordid 135, 137–139 ja 445.
- **Eraldatud sisevõrkudest.** Liikmete serveritest ei pääse ERAÜ sisevõrku, TechnoTLN võrkudesse ega serverite haldusvõrku.
- **Ainult HTTPS.** Portaal ise on kättesaadav ainult HTTPS-iga.

## Seos TechnoTLN-iga

ERAÜ andmekeskus töötab koostöös TechnoTLN-iga. Kool annab serveriruumi ja internetiühenduse EENeti kaudu, ERAÜ haldab oma seadmeid ja teenuseid ise.

- **Ühine ruum ja raam.** ERAÜ seadmed asuvad samas serveriruumis kooli IT-õppelaboriga ja kasutavad sama blade-raami ning sama tuumvõrku.
- **Ühine salvestus.** Liikmete serverite kettad asuvad kooli IT-labori Ceph salvestusklastris, kus ERAÜ-l on oma eraldatud maht.
- **Sama tarkvara.** Pilveportaali tarkvara on sama, millega TechnoTLN õpilased teevad oma õppelabori virtuaalmasinaid. ERAÜ-l on sellest eraldi paigaldus oma serveris, oma andmebaasi ja kasutajatega.
- **Lahus võrgud.** ERAÜ liiklus käib läbi ERAÜ enda tulemüüri ja kooli õppetööga ei segune. Liikmete serveritest kooli laborisse ei pääse.
- **44net.** Vahemiku `44.30.195.0/24` sai ERAÜ koostöös TechnoTLN ja EENetiga kasutamiseks just selles linnakus.

> Kuna salvestus ja võrk on jagatud, mõjutavad kooli labori suuremad hooldustööd ka ERAÜ teenuseid. Plaanilistest katkestustest anname võimalusel ette teada.
{.is-info}

## Avalikud teenused

ERAÜ majutuspind sai ehitatud selleks, et vajalikud teenused oleks majutatud Eestis kohapeal ja mitte kolmanda osapoole käes. ERAÜ plaanib majutada raadioamatööridele vajalikke digiteenuseid just oma majutuspinnal.

Näited hetkel majutatud avalikest teenustest on:

- Eksami test piletisüsteem: ticket.eru.ee
- NTP Ajaserver ehk täpne kellaaeg: ntp.erau.ee
- LDAP kataloogiteenus klubidele (üle tunneli): erau.local
- Monitooringuplatvormi teenus (Zabbix, LibreNMS), et silm peal hoida vahendusjaamadel ja muul taristul
- Arvutivõrguteenus vahendusjaamadele kasutades 44net BGP direct announce liidestust.

## 44NET

[44net](/et/andmekeskus/44net) (ehk AMPRNet, "Amateur Packet Radio Network") on ülemaailmne, avalikult ruuditav IP-aadresside plokk, mis on 1980ndatel eraldatud litsentseeritud raadioamatööridele kogu maailmas. Tegu on eraldiseisva "internetiga internetis" – kõik selle võrgu seadmed kannavad IP-aadresse, mis algavad numbriga 44 (44.0.0.0/8 vahemikus).

Võrku haldab organisatsioon nimega [ARDC](https://www.ardc.net/about/) (Amateur Radio Digital Communications). Algselt eraldati see 16,7 miljoni IP-aadressiga /8 võrgublokk Hank Magnuskile (kutsung KA6M) litsentseeritud raadioamatööride kasutamiseks; tänaseks hõlmab see enam kui 12 miljonit IP-aadressi.

ERAÜ koostöös TechnoTLN ja EENetiga on saanud ARDC käest 44.30.195.0/24 avaliku IP vahemiku TechnoTLN kesklinna linnakus kasutamiseks.

```plaintext
root@es1krm-ct01:/# speedtest -s 2610

   Speedtest by Ookla

      Server: Elisa - Tallinn (id: 2610)
         ISP: Amateur Radio Digital Communications
Idle Latency:     1.10 ms   (jitter: 0.05ms, low: 0.93ms, high: 1.13ms)
    Download:  8947.91 Mbps (data used: 4.3 GB)
                  1.59 ms   (jitter: 5.58ms, low: 1.28ms, high: 208.90ms)
      Upload:  7854.83 Mbps (data used: 9.4 GB)
                  1.22 ms   (jitter: 0.19ms, low: 0.87ms, high: 1.73ms)
 Packet Loss:     0.0%
  Result URL: https://www.speedtest.net/result/c/4146fa54-5411-4f53-97ed-d969cb212a65
root@es1krm-ct01:/# speedtest -s 17372

   Speedtest by Ookla

      Server: Telia Eesti AS - Tallinn (id: 17372)
         ISP: Amateur Radio Digital Communications
Idle Latency:     0.86 ms   (jitter: 0.06ms, low: 0.80ms, high: 0.92ms)
    Download:  8951.33 Mbps (data used: 4.0 GB)
                  7.92 ms   (jitter: 1.49ms, low: 0.92ms, high: 11.69ms)
      Upload:  7623.51 Mbps (data used: 7.3 GB)
                  1.27 ms   (jitter: 0.20ms, low: 0.92ms, high: 1.88ms)
 Packet Loss:     0.0%
  Result URL: https://www.speedtest.net/result/c/9b93e6df-d23b-4fe2-9aef-f3c703f77469
root@es1krm-ct01:/#
```
## Kasutusel olev riistvara

Kasutuses on K-Space poolt annetatud HPE blade platvormil serveririistvara.

![](/k-space_logotype_boxy_black.svg)