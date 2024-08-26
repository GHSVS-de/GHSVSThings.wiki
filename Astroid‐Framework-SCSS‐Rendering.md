# libraries\astroid\framework\library\astroid\Document.php::astroidCSS()
ruft mit $path = Pfad und Name des gewünschten CSS-Files:
# libraries\astroid\framework\library\astroid\Document.php::renderScss($path)
- Erhöht memory_limit
- Logt 'Rendering Scss'
- Holt $template-Objekt.
- Leert Teilbereich des Cache.

## Boolean $isChild

Holt `Array` `$isChildTemplate` via Helper-Methode:

```
Array
(
    [isChild] => Boolean
    [parent] => String Pfad
)
```

Ermittelt damit `$isChild`.

## Optionale Pfade `$parentTemplateMediaPath` und `$parentTemplateMediaScssPath`
Nur, wenn `$isChild` (ansonsten beide Variablen leer):

Eine exist-Prüfung der Pfade findet hier noch nicht statt!

`$parentTemplateMediaPath` =>  `.../media/templates/site/PARENTNAME/`

`$parentTemplateMediaScssPath` => `.../media/templates/site/PARENTNAME/scss/`

- Definiert `$templatePath` `JPATH_ROOT/templates/TEMPLATENAME`sowie `$templateScssPath` `JPATH_ROOT/templates/TEMPLATENAME/scss`.
- Ermittelt IMMER `$templateMediaPath` des aktuellen Templates, egal, ob parent oder child. In `.../media/templates/site/TEMPLATENAME/`
- Ermittelt IMMER `$templateMediaScssPath` des aktuellen Templates, egal, ob parent oder child. In `.../media/templates/site/TEMPLATENAME/scss`.

- Initiiert Compiler `$scss`.

- Wenn ein Ordner `$templateMediaPath/scss` existiert, wird der nun als ImportPath definiert.
- Wenn NICHT, wird als ImportPath ohne weitere Prüfung `$templatePath/scss` definiert.

- Definiert `$mediaPath` in `/media/astroid/assets`.
- Definiert $bootstrapPath in diesem `$mediaPath` als `/media/astroid/assets/vendor/bootstrap/scss/`.
- Oder überschreibt `$bootstrapPath` als `vendor/bootstrap` FALLS ein Pfad `$templateMediaScssPath . '/vendor/bootstrap'` ODER `$templateScssPath . '/vendor/bootstrap'` existiert.
- Wenn letzteres NICHT und es sich um ein Child handelt UND ein `$parentTemplateMediaScssPath . '/vendor/bootstrap'` existiert, dann den (`$parentTemplateMediaScssPath . '/vendor/bootstrap'`):

- Importiert dann IMMER `$bootstrapPath . '/functions`. Prüft das dann auch später noch mehrfach und lädt ggf. dann nach (aber immer als erstes).

## @import variable_overrides.scss
- Wenn exist `$templateMediaScssPath . '/variable_overrides.scss'` ODER `$templateScssPath . '/variable_overrides.scss'` Dann wird die importiert.
- Wenn aber nicht UND ein Child und exist `$parentTemplateMediaScssPath . '/variable_overrides.scss'` dann die.

## @import "' . $bootstrapPath . '/bootstrap.scss

## @import "' . $mediaPath . '/vendor/astroid/scss/astroid

Also KEIN Override möglich. Ist immer /media/astroid/assets/vendor/astroid/scss/astroid.scss

## @import style.scss
Je nachdem, welche Ordner oben ermittelt wurden bzw. welche existieren.

$templateMediaScssPath/style.scss

$parentTemplateMediaScssPath/style.scss

## @import custom/custom.scss

$templateMediaScssPath/custom/custom.scss'

$parentTemplateMediaScssPath/custom/custom.scss'

## $variables = $template->getThemeVariables();

Sowie @include Color-Modes, die im Plugin zu definieren sind.

## Schreibt CSS
