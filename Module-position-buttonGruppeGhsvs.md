`(Autor: Volli Schlothauer)`

Beachte häufiger mal Ausschluss für Robots `if (!JFactory::getApplication()->client->robot)` bzw. `if (!$isRobot)`: Nicht in den Plugin-Layouts, sondern besser Komponenten-Overrides (article/default.php usw.).

Dient bspw. der Darstellung von Dropdown-Buttons, deren Inhalte (meist $list oder $items) von einem Modul kommen.

- zum Wechseln der Kategorie.
- ToDo: Zum Navigieren zu anderem Beitrag der selben Kategorie.

Ist keine im Template (index.php) befindliche Position

Module mit dieser Position werden gerendert via Plugin-JHtml:
```
$output = ...;
$output .= JHtml::_('bs3ghsvs.rendermodules', 'buttonGruppeGhsvs');
$output .= ...;
echo echo '<div class="buttonGruppeGhsvs">' .$output. '</div>';;
```

## Bsp. eines Kategoriedropdowns

![](https://re-later.eu/images/GitHubWikBertmertGhsvsThingsi/04-08-_2016_23-44-33.jpg)

### Erstelle Modul _Beiträge - Kategorien_ (Joomla-Core)
- Wähle Position _buttonGruppeGhsvs_
- Wähle ein Alternatives Layout _dropdown.php_, das als Templateoverride erstellt wird

### Alternatives Layout _dropdown.php_
- **Muss nicht**, aber verwendet eines der im Template überschreibbaren Plugin-JLayouts.
```
<?php
/**
GHSVS Bootstrap 3
*/

defined('_JEXEC') or die;
echo JHtml::_(
   'bs3ghsvs.layout',
   'ghsvs.dropdown_categories',
   array(
    'items' => $list,
    'bootstrapsize' => false,
    'module' => $module
   )
  );
?>
```

### JLayout _ghsvs.dropdown_categories.php_
Wie gehabt. Erzeugt HTML-Code eines BS3-Dropdowns aus den Datensätzen ($list) des Moduls.
Ermöglicht weiterhin durch JText, die Übersetzung eines Sprachstrings im Modul-Titel (bspw. JCATEGORY) = Dropdownbeschriftung.