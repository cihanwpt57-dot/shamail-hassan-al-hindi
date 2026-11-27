# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen (Fusha) Erklärung der *al-Shamā'il al-Muḥammadiyya*
von al-Tirmidhi durch فضيلة الشيخ حسان الهندي (Shaykh Hassan al-Hindi) (Stand: 20 von 40 VortrÃ¤gen (6.3 h Audio), der Rest folgt).
Der Nutzer fragt meist auf Deutsch. Ein Schwester-Repo `shamail-irshaad-sedick` enthält eine
englische Erklärung desselben Buches (Shaykh Irshaad Sedick).

## Wo was steht

- `vortraege/<playlist-nr>-vortrag.md` – ein Vortrag pro Datei; der arabische Kapiteltitel steht in
  der ersten Zeile und in `INHALT.md` (z. B. „باب ما جاء في خاتم رسول الله صلى الله عليه وسلم“).
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Für ein Thema zuerst in `INHALT.md` das passende Kapitel (باب) suchen.
- Im Text auf Arabisch suchen, ohne Vokalzeichen, z. B. „خاتم“, „نعل“, „عمامة“, „الطيب“, „السواك“.
  Whisper schreibt Hamza und Ta marbuta nicht immer einheitlich (أ/ا, ة/ه) – Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen.
- Nenne zu jeder Aussage den Vortrag (Nummer und Kapiteltitel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler, besonders bei
  Namen. Erkennbare Fehler stillschweigend richtig deuten, bei Unklarheit darauf hinweisen.
  Nichts erfinden, was nicht im Transkript steht.
