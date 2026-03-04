# Ableton Live 12 — Premium nybörjarguide: två spår till en färdig mix

## Mål och avgränsning
Denna guide är skriven för **helt nya användare** av Ableton Live 12.
Målet är att du tryggt ska kunna kombinera två låtar i **Arrangement View** till en sammanhängande slutmix.

Detta dokument fokuserar enbart på:
- programmets grunddelar,
- praktiskt tvåspårsflöde,
- säkra startvärden,
- enkel felsökning,
- korrekt export.

![UI-översikt](images/premium/premium_ui_overview.png)

## 1) Förstå Abletons gränssnitt (enkelt förklarat)
- **Browser (vänster):** här hittar du dina ljudfiler, effekter och mappar.
- **Arrangement View (mitten):** tidslinjen där du lägger spår A och spår B.
- **Clip/Device/Mixer (nedre delen):** här justerar du warp, EQ, kompressor och volym.
- **Master-kanal (höger):** den slutliga utgången; den får inte överstyra.

Praktisk princip: arbeta alltid med god marginal så att mastern ligger lugnt under rött.

## 2) Arbetsgång steg för steg: från två filer till en mix
![Arbetsflöde](images/premium/premium_two_track_workflow.png)

1. Skapa ett nytt tomt projekt i Ableton Live 12.
2. Dra in **Spår A** och **Spår B** till varsin Audio Track i Arrangement View.
3. Aktivera **Warp** på båda klippen.
4. Sätt projektets **BPM** till ett rimligt gemensamt tempo.
5. Placera första tydliga taktslag på **1.1.1** (downbeat) för båda klippen.
6. Lägg ett kontrollerat överlapp: börja med **8 takter** (vid behov 16).
7. Skapa fade ut på Spår A och fade in på Spår B i överlappet.
8. Lyssna efter bas- och nivåkrockar och korrigera innan export.

### Säkra startvärden (konservativa)
- **Warp Mode:** Complex (standard för hela låtar), justera endast vid behov.
- **EQ Eight:**
  - High-pass på inkommande spår: **30–40 Hz** (höj till 80–140 Hz om basen kolliderar).
- **Compressor:**
  - Ratio **2:1**
  - Attack **30 ms**
  - Release **120 ms**
  - Gain reduction: cirka **2–3 dB** vid toppar
- **Nivåmål under arbete:** Master-peak runt **-6 dBFS**.

## 3) Grundläggande behandling: EQ, kompressor och nivå
![Signalflöde](images/premium/premium_signal_chain.png)

Rekommenderad ordning per spår:
1. EQ Eight
2. Compressor
3. Utility (fintrim nivå)

På master:
- Håll en ren kedja.
- Använd limiter försiktigt för säker toppkontroll, inte för hög loudness.

## 4) Felsökningstabell
![Felsökning](images/premium/premium_troubleshooting.png)

| Problem | Trolig orsak | Rekommenderad åtgärd |
|---|---|---|
| Ljudet blir grötigt | För mycket energi i låga mellanregistret | Sänk 1,5–3 dB runt 200–400 Hz på ett av spåren |
| Basen kolliderar i överlapp | Båda spår spelar sub samtidigt | Lägg low-cut på inkommande spår till 100–140 Hz under överlapp |
| Övergången känns ryckig | Fel warpmarkörer eller för kort överlapp | Justera warpmarkörer och öka överlappet till 16 takter |
| Mästern distar | För höga kanalnivåer | Sänk båda spår 2–4 dB och gör ny nivåkontroll |

## 5) Export (slutleverans)
- Format: **WAV, 24-bit**
- Samplingsfrekvens: **44.1 kHz** (musik) eller **48 kHz** (video)
- Kontrollera att slutmixen inte clippar.
- Lyssna igenom början, överlapp och slut före leverans.

## 6) Operativ slutchecklista
![Checklista](images/premium/premium_operational_checklist.png)

- [ ] Warp aktiv på båda spår
- [ ] BPM och downbeat korrekt på båda klipp
- [ ] Överlapp 8–16 takter med jämna fades
- [ ] Basen kolliderar inte i överlapp
- [ ] Kompressorn arbetar försiktigt (ca 2–3 dB)
- [ ] Master clippar inte
- [ ] Export klar i WAV 24-bit
