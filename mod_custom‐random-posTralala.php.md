Modul Override von mod_custom, das 1 zufälliges Modul anzeigt; aus einer Gruppe von Modulen die sich in einer zu spezifizierenden Modulposition befinden.

- Denke dir eine noch nicht existierende Fantasie-Modulposition aus, die keine Unterstriche und Bindestriche enthält. Z.B. `tralala`.
- Lege ein paar Module an, die unter `Position` diese Fantasie-Modulposition, also `tralala`, erhalten. Ich nenne diese Module "Kind-Module".
- Nun brauchen wir noch ein "Mutter-Modul", das den Code enthalten wird, der eines der Kindmodule zufällig auswählt und anzeigt. Ich nehme ein Modul vom Typ `Eigenes Modul` und erstelle erst mal einen Override (ein eigenes Layout).
  - Lege im Ordner deines Templates folgende, neue Datei an (= einen Override). `html/mod_custom/posTralala.php`. Nach dem `pos` im Namen folgt also unsere Fantasie-Modulposition `tralala`.
  - Kopiere in diese neue Datei den Code von https://github.com/GHSVS-de/GHSVSThings/blob/master/relaterquatch/mod_custom-random/posTralala.php
  - Lege ain Modul vom Typ `Eigenes Modul` an.

