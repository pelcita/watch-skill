# watch: Skill für Claude Code

Lass Claude jedes Video **wirklich ansehen**, Bild für Bild, statt nur das Transkript zu lesen.
Egal ob YouTube-, TikTok- oder Instagram-Link, direkte .mp4-URL oder lokale Datei.

> Von Olga Reyes-Busch (@olgareyesbusch). **Nimm ihn dir und pass ihn an.**

## Was er macht
Claude lädt das Video, zerlegt es mit ffmpeg in Einzelbilder, sieht sich die Bilder an und sagt dir
ehrlich: Sitzt der Hook? Stimmt das Tempo? Ist der Look einheitlich? Passt das Bild zum Gesprochenen?

## Voraussetzungen
`ffmpeg`, `ffprobe` und `yt-dlp` im PATH (kostenlos):
- **Windows:** `winget install ffmpeg yt-dlp`
- **macOS:** `brew install ffmpeg yt-dlp`

Der Skill läuft in Claude Code (ab dem Pro-Plan). In der Claude-App funktioniert er nicht, weil die
Arbeitsumgebung dort keine Videoplattformen erreicht.

## Installieren: drei Wege
**1. Claude macht's (am einfachsten):** Sag in Claude Code:
> „Lade den Skill aus github.com/pelcita/watch-skill und leg ihn unter `~/.claude/skills/watch/` an."

**2. Von Hand:** Leg den Ordner `watch` unter `~/.claude/skills/` an und kopier die `SKILL.md` hinein. Fertig.

**3. Anpassen lassen:** Gib die `SKILL.md` in Claude Code und sag:
> „Pass diesen Skill für mich an und leg ihn unter `~/.claude/skills/watch/` an."

## Benutzen
Einfach sagen:
> **„Schau dir dieses Video an: <Link>"**

Claude macht den Rest: laden, in Bilder zerlegen, ansehen, ehrlich analysieren.

## Gut zu wissen
Was Claude sich ansieht, geht zur Auswertung an Anthropic. Lade nur Videos, die du verwenden darfst,
und keine Aufnahmen mit Kundendaten.

---
@olgareyesbusch · Kostenlose Claude Community: https://www.skool.com/ag3nt-c-2041/about
