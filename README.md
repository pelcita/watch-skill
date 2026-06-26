# watch — Skill für Claude Code

Lass Claude jedes Video **wirklich ansehen** — Frame für Frame, statt nur den Transkript zu lesen.
Egal ob YouTube-/TikTok-/Instagram-Link, direkte .mp4-URL oder lokale Datei.

> Original von Olga Reyes-Busch (@miss.agent.c) — **nimm ihn dir und pass ihn an.**

## Was er macht
Claude lädt das Video, zerlegt es mit ffmpeg in Einzelbilder, sieht sich die Frames an und sagt dir
ehrlich: Sitzt der Hook? Stimmt das Tempo? Ist der Look einheitlich? Passt das Bild zum Gesprochenen?

## Voraussetzungen
`ffmpeg`, `ffprobe` und `yt-dlp` im PATH (kostenlos):
- **Windows:** `winget install ffmpeg yt-dlp`
- **macOS:** `brew install ffmpeg yt-dlp`

## Installieren — zwei Wege
**1. Von Hand:** Leg den Ordner `watch` unter `~/.claude/skills/` an und kopier die `SKILL.md` hinein. Fertig.

**2. Claude macht's:** Gib die `SKILL.md` in Claude Code und sag:
> „Pass diesen Skill für mich an und leg ihn unter `~/.claude/skills/watch/` an."

## Benutzen
Einfach sagen:
> **„Schau dir dieses Video an: <Link>"**

…und Claude macht den Rest — laden, in Frames zerlegen, ansehen, ehrlich analysieren.

---
@miss.agent.c · Community: skool.com/ag3nt-c-2041
