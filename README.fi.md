# HomePuck: älynäyttö Home Assistantille ja Bambu Labille (ESPHome)

HomePuck on pieni pyöreä älykotinäyttö, jossa on 3D-tulostettu akkukotelo ja lataustelakka. Laite on **Waveshare ESP32-S3-Touch-AMOLED-1.75**.

🇬🇧 [In English](README.md) · 🖨️ [HomePuck MakerWorldissa](https://makerworld.com/en/models/3914911-homepuck-home-assistant-bambu-smart-display)

![Näyttö lataustelakassa](docs/images/photos/docked.jpg)

## Sivut

| Sivu | Sisältö |
|---|---|
| **Koti** | Kello, päiväys, ulko- ja sisälämpötila sekä kehällä sähkön hinta tai muu lukuarvo |
| ↕ **Sähkön hinta** | Pyyhkäise kotisivulla alas: vuorokauden hintakäyrä sekä alin ja ylin hinta |
| ↕ **Kalenteri** | Pyyhkäise kotisivulla ylös: seuraavat merkinnät Home Assistantin kalentereista |
| **Tulostin** | Bambu Lab -tulosteen eteneminen, jäljellä oleva aika, kerros ja lämpötilat |
| ↕ **Filamentit** | Pyyhkäise tulostinsivulla alas: AMS-paikkojen väri, materiaali ja jäljellä oleva määrä, kosteus ja kuivausaika |
| ↕ **Kuva** | Pyyhkäise tulostinsivulla ylös: tulosteen esikatselukuva |
| **Valo** | Virta, kirkkaus, tilanteet, tehosteet, valkoiset ja värit yhdelle valaisimelle |

Hinta-, kalenteri-, tulostin- ja valosivun voi piilottaa.

## Seinäkiinnike (valinnainen)

Kaksi tulostettavaa osaa kiinnittää näytön **akustiikkapaneeliin**, jonka säleiden väli on 13 mm. Ruuveja tai liimaa ei tarvita. Pidikkeestä on neljä kulmaa, 0°, 5°, 10° ja 15°, ja lataustelakalle on oma hylly.

![Pidikkeet neljässä kulmassa ja telakkahylly akustiikkapaneelissa](docs/images/wall/wall-options.png)

0° ja 15° pidikkeet ja telakkahylly on tulostettu, ja ne toimivat suunnitellusti. 5° ja 10° pidikkeet on tarkistettu vain 3D-mallissa.

| | |
|---|---|
| ![HomePuck telakassa seinällä](docs/images/photos/wall-dock.jpg) | ![HomePuck 15 asteen pidikkeessä](docs/images/photos/wall-15deg.jpg) |

Tiedostot, tulostusasetukset ja kokoaminen: [seinäkiinnikkeen ohje](docs/wall-mount.md) (englanniksi).

## Tarvikkeet

- Waveshare ESP32-S3-Touch-AMOLED-1.75 ilman alkuperäistä koteloa
- LiPo-akku 103454, enintään 34,5 × 55 × 10,3 mm, suojapiirillä ja MX1.25-liittimellä
- 8 × M3 × 10 uppokantaruuvi
- USB-C-kaapeli suoralla pistokkeella
- Kumijalat Ø 7 mm, 4 kpl (valinnainen)

> **Varoitus akusta.** Tarkista napaisuus yleismittarilla ennen kytkemistä. Väärin päin kytketty akku voi rikkoa piirilevyn ja aiheuttaa palovaaran.

## Ohjeet

Tarkat ohjeet ovat englanniksi: ensin [ohjelman asennus](docs/software.md), sitten [tulostus ja kokoaminen](docs/assembly.md). Seinäkiinnikkeelle on [oma ohje](docs/wall-mount.md).

Näytön tekstit ovat oletuksena englanniksi. Suomennos tehdään lisäämällä oman asetustiedoston `substitutions`-kohtaan esimerkiksi:

```yaml
  txt_outdoor: Ulkona
  txt_indoor: Sisällä
  txt_printing: Tulostaa
  txt_off: "Pois"
```

Kaikki tekstit löytyvät tiedoston `esphome/amoled-dashboard.yaml` alusta.

## Lisenssi

© 2026 olavii2. Lisenssinä on [CC BY-NC 4.0](LICENSE): projektia saa jakaa ja muokata ei-kaupallisesti, kun tekijä mainitaan ja tähän repoon linkitetään. Tiedostoja tai niistä tehtyjä tulosteita ei saa myydä.
