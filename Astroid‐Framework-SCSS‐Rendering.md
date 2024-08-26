# libraries\astroid\framework\library\astroid\Document.php::astroidCSS()
ruft mit $path = Pfad und Name des gewünschten CSS-Files:

# libraries\astroid\framework\library\astroid\Document.php::renderScss($path)
- Erhöht memory_limit
- Logt 'Rendering Scss'
- Holt $template-Objekt.
- Leert Teilbereich des Cache.

**HINT: Auch, wenn ich unten teils absolute Pfade oder verkürzte angebe, sind die im Code zumeist RELATIVE Würmer!**

## Boolean $isChild

Holt `Array` `$isChildTemplate` via Helper-Methode:

```
Array
(
    [isChild] => Boolean
    [parent] => String Pfad
)
```

Definiert damit `$isChild`.

## Optionale Pfade `$parentTemplateMediaPath` und `$parentTemplateMediaScssPath`

**Nur, wenn `$isChild` TRUE** (ansonsten beide Variablen leer):

Eine exist-Prüfung der Pfade findet hier noch nicht statt!

`$parentTemplateMediaPath` =>  `JPATH_ROOT/media/templates/site/PARENTNAME/`

`$parentTemplateMediaScssPath` => `JPATH_ROOT/media/templates/site/PARENTNAME/scss/`

## PFADE `$templatePath`, `$templateScssPath` und `$templateMediaPath`, `$templateMediaScssPath`

Egal, ob Child oder nicht. Halt das aktuelle Template.

Eine exist-Prüfung der Pfade findet hier noch nicht statt!

`$templatePath` => `JPATH_ROOT/templates/TEMPLATENAME`

`$templateScssPath` => `JPATH_ROOT/templates/TEMPLATENAME/scss`.

`$templateMediaPath` => `JPATH_ROOT/media/templates/site/TEMPLATENAME/`

`$templateMediaScssPath` => `JPATH_ROOT/media/templates/site/TEMPLATENAME/scss`

## Initiiert Compiler `$scss`.

## $scss->setImportPaths() und zugleich Pfad $mediaPath

Falls `JPATH_ROOT/media/templates/site/TEMPLATENAME/scss` (`$templateMediaScssPath`) exist, dann den importen.

Ansonsten ungeprüft `JPATH_ROOT/templates/TEMPLATENAME/scss` (`$templateScssPath`) importen.

`$mediaPath` => `JPATH_ROOT/media/astroid/assets`. In diesem befindet sich _**u.a.**_ `vendor/bootstrap/scss`, was aber auch überschrieben werden kann.

## Pfad `$bootstrapPath` und @import functions.scss

Für Laden `bootstrap.scss` bzw. zuerst `functions.scss`.

Vordefiniert: $bootstrapPath => `JPATH_ROOT/media/astroid/assets/vendor/bootstrap/scss/`

Oder wird mit `vendor/bootstrap` überschrieben, falls entweder Ordner `JPATH_ROOT/media/templates/site/TEMPLATENAME/scss/vendor/bootstrap` (also in `$templateMediaScssPath`) oder `JPATH_ROOT/templates/TEMPLATENAME/scss/vendor/bootstrap` (also in `$templateScssPath`) existiert.

Wenn letzteres NICHT und es sich aber um ein Child handelt UND ein `$parentTemplateMediaScssPath . '/vendor/bootstrap'` existiert, dann den (`$parentTemplateMediaScssPath . '/vendor/bootstrap'`):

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
