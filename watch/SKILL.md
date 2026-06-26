---
name: watch
description: Schau dir JEDES Video wirklich an — YouTube-/TikTok-/Instagram-/Vimeo-Link, direkte .mp4/.mov/.webm-URL oder lokale Datei — Frame für Frame, nicht nur den Transkript. Trigger immer wenn jemand sagt „schau dir das Video an", „guck dir das an", „analysier den Clip", „review das Reel", fragt was visuell gezeigt wird, wie geschnitten/getaktet/gefärbt wurde, wie der Hook ist, oder Videos vergleichen/kritisieren will. Lädt das Video (yt-dlp bei Links, direkter Download bei Datei-URLs), zerlegt es mit ffmpeg in Frames, sieht die Frames als Bilder an und analysiert Bild + Transkript.
---

# watch — Videos wirklich ansehen (Frame für Frame)

Wenn ausgelöst: Video laden, in Einzelbilder zerlegen, die Bilder mit dem **Read-Tool** ansehen und ehrlich + konkret analysieren. Braucht `ffmpeg`, `ffprobe` und `yt-dlp` im PATH (kostenlos, einmalig installieren). Läuft auf Windows, macOS und Linux — Pfad-Trennzeichen an dein System anpassen.

## 1. Quelle bestimmen
- **Direkte Datei-URL** (endet auf .mp4/.mov/.webm) → direkt herunterladen.
- **Website-Link** (YouTube/TikTok/Instagram/Vimeo/…) → mit `yt-dlp` laden.
- **Lokale Datei** → direkt nutzen.

## 2. Arbeitsordner (frisch pro Analyse)
Einen neuen Ordner pro Analyse anlegen (z. B. `watch/<kurzname>/`) und dort `video.mp4` + die Frames ablegen.

## 3. Download
- Direkte URL: nach `<ordner>/video.mp4` herunterladen.
- Website: `yt-dlp -f "mp4/best" -o "<ordner>/video.mp4" "<URL>"` (optional Untertitel: `--write-auto-subs --write-subs --sub-lang de,en --convert-subs srt`).

## 4. Dauer holen + Frame-Rate adaptiv
`ffprobe -v error -show_entries format=duration -of csv=p=0 "<ordner>/video.mp4"`
Zielanzahl Frames ≈ min(100, max(20, Dauer/8)). fps = Ziel / Dauer. Faustregel:
- ≤30 s → ~1 Frame/Sek (`fps=1`)
- 30 s–3 min → alle ~6–8 s (`fps=1/7`)
- länger → alle ~15–30 s

**Den Hook immer zusätzlich dicht abtasten** (erste 3 s, `fps=2`).

## 5. Frames extrahieren (auf 512 px skaliert = tokensparend)
Übersicht:
`ffmpeg -hide_banner -loglevel error -i "<ordner>/video.mp4" -vf "fps=<rate>,scale=512:-1" "<ordner>/f_%03d.jpg" -y`
Hook (erste 3 s):
`ffmpeg -hide_banner -loglevel error -ss 0 -t 3 -i "<ordner>/video.mp4" -vf "fps=2,scale=512:-1" "<ordner>/hook_%02d.jpg" -y`

## 6. Frames ansehen
Die `hook_*.jpg` + eine repräsentative Auswahl der `f_*.jpg` mit dem **Read-Tool** öffnen (zeigt Bilder direkt). Bei vielen Frames ~15–25 über das Video verteilt lesen — nicht alle.

## 7. Transkript (optional)
- yt-dlp-Untertitel (.srt) → lesen.
- Keine Untertitel, aber Whisper-API-Key vorhanden → transkribieren.
- Kein Key → rein visuell analysieren.

## 8. Analysieren & ehrlich berichten
Die konkrete Frage beantworten. Standard-Check (frame-bezogen, konkret, schonungslos ehrlich):
- **Hook (erste 2–3 s):** packt Frame 1? Bewegung / Text / Kontrast?
- **Tempo / Schnitt:** wie oft wechselt das Bild? zu langsam?
- **Farben / Look:** einheitlich? markenkonform?
- **Untertitel / On-Screen-Text:** lesbar, synchron, im Stil?
- **Bild-Text-Match:** passt das Gezeigte zum Gesprochenen?
- **Was konkret gezeigt wird** (pro relevantem Moment).

Bei Konkurrenz-/Viral-Analyse: warum wurde >3 Sek geschaut (erster Frame, Cuts, eingeblendete Texte) + konkrete Learnings.

## Hinweise
- Token sparen: 512 px, nicht jeden Frame lesen.
- Mehrere Videos? Reihum laden/analysieren, dann vergleichen.
- Use-Cases: eigene Renders beurteilen, Bug-/Screen-Recordings, Konkurrenz-Shorts, lange Videos zusammenfassen.
