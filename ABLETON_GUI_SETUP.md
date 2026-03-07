# Ableton GUI Setup (semi-autonom styrning)

Detta är vår praktiska setup för att kunna styra Ableton så långt det går automatiskt.

## 1) macOS-rättigheter (måste vara ON)

Systeminställningar → Integritet och säkerhet:

- **Hjälpmedel (Accessibility)**
  - Terminal / iTerm
  - OpenClaw (om den visas)
- **Automatisering (Automation)**
  - Tillåt Terminal/OpenClaw att styra:
    - System Events
    - Live (Ableton)

## 2) Verktyg installerade

- `cliclick` (mus/tangent-automation i macOS)

Verifiera:

```bash
which cliclick
cliclick -v
```

## 3) Stabil arbetsyta i Ableton (för robust automation)

Innan automation:

1. Öppna Ableton i fullskärm eller alltid samma fönsterstorlek.
2. Jobba i **Arrangement View** för stem-arbete.
3. Låt Browser ligga i samma läge (vänsterpanel synlig/dold konsekvent).
4. Undvik att flytta paneler mitt under automation.

## 4) Standard för stem-projekt (viktigast)

- Sample Rate: **48 kHz**
- Auto-Warp Long Samples: **OFF**
- Stems importeras till 1.1.1
- Warp på stems: **OFF** (om originaltiming ska bevaras)

## 5) Vad som går bra att automatisera

- Öppna/fokusera Ableton
- Nytt projekt
- Öppna filer/mappar
- Importflöden
- Enklare enhetliga mixkedjor
- Export

## 6) Vad som kan kräva manuella klick ibland

- Vissa interna inställningsfönster
- Vissa plugin-/devicepaneler med dynamisk UI
- Precisionsredigering när layout ändrats

## 7) Felsökning

Om styrning slutar fungera:

```bash
openclaw gateway restart
```

Kontrollera sedan att rättigheter inte har stängts av efter OS-uppdatering.

---

Mål: Minimera friktion. Max automation där det är robust; manuella klick endast där UI-scripting är skört.
