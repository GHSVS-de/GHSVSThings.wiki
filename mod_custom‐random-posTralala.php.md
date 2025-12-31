Modul Override von mod_custom, das 1 zufälliges Modul anzeigt; aus einer Gruppe von Modulen die sich in einer zu spezifizierenden Modulposition befinden.

- Denke dir eine noch nicht existierende Fantasie-Modulposition aus, die keine Unterstriche und Bindestriche enthält. Z.B. `tralala`.
- Lege ein paar Module an, die unter `Position` diese Fantasie-Modulposition, also `tralala`, erhalten. Ich nenne diese Module "Kind-Module".
- Nun brauchen wir noch ein "Mutter-Modul", das den Code enthalten wird, der eines der Kindmodule zufällig auswählt und anzeigt. Ich nehme ein Modul vom Typ `Eigenes Modul` und erstelle zuerst mal einen Override (ein eigenes Layout).
  - Lege dafür im Ordner deines Templates folgende, neue, erst mal leere, Datei an (= einen Override). `html/mod_custom/posTralala.php`. Nach dem `pos` im DateiNamen folgt also unsere Fantasie-Modulposition `tralala`.
  - Kopiere in diese neue Datei den Code von https://github.com/GHSVS-de/GHSVSThings/blob/master/relaterquatch/mod_custom-random/posTralala.php . Es gibt über dem Code auch einen kleinen Download-Button und einen Kopieren-Knopf, weil die Zeilennummern wollen wir natürlich nicht mitkopieren, was gerne mal passiert. Wies beliebt.
  - Prüfe, dass in Zeile 21 https://github.com/GHSVS-de/GHSVSThings/blob/master/relaterquatch/mod_custom-random/posTralala.php#L21 deine Fantasie-Modulposition, also `tralala`, eingetragen ist.
  - Lege ain Modul vom Typ `Eigenes Modul` an. Also das Muttermodul.
  - Im Editor vielleicht nur "Ich bin das Muttermodul für Position "tralala"". Wenn der Text angezeigt wird, musst noch mal alle Schritte prüfen.
  - Wähle im Feld `Layout` dein neues Override `posTralala` aus.
  - Vergiss nicht, dem Muttermodul eine Position des Templates auszuwählen. Also nicht `tralala`!!
  
Man sollte das Caching in den Module-Einstellungen deaktivieren, habe ich noch als Input bekommen, sonst wechseln die nicht jedes mal durch. Ich denke mal, gemeint war das Muttermodul.

Weitere so Wunder-Mutter-Kinder-Module indem du in obiger Anleitung das `tralala` überall durch eine andere Fantasie-Modulposition ersetzt.

