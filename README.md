# الشمائل المحمدية للترمذي – Shaykh Hassan al-Hindi – Transkripte

Automatische Transkripte der YouTube-Playlist
[الشمائل المحمدية](https://www.youtube.com/playlist?list=PLr7X7rIaev6JLEyfpR6BbOuZZ_WRyOkco)
von فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi): Erläuterung der *al-Shamā'il al-Muḥammadiyya*
von Imam al-Tirmidhi, Kapitel für Kapitel, auf Arabisch (Fusha).

- **40 Vorträge, rund 13.9 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), November 2026
- Inoffizielle, automatisch erzeugte Transkripte zum Studium. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge (arabische Kapiteltitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, `vortraege/<nr>-vortrag.md` (Nummer = Playlist-Position = Nummer im Videotitel). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `transcribe.py` (Kaggle-Skript) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

## Entstehung

- Audio: yt-dlp 2026.11.23, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, Kaggle mit 2× Tesla T4
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
  Die Zeitmarke ist der Start des ersten Segments.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“ (Vorträge 8, 23 und 36, jeweils am Ende).
- Zeitraum: 27.11.2026 (Teil 1) bis 28.11.2026 (Teil 2)

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Koranverse und Hadithe
  sind meist richtig erkannt, Namen von Überlieferern gelegentlich fehlerhaft.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob` (Median −0,10, sehr sicher),
  erfundene Schlusszeilen, Wiederholungen. Es wurde nichts angehört.
