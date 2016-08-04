Dient bspw. der Darstellung von Dropdown-Buttons
- zum Wechseln der Kategorie.
- ToDo: Zum Navigieren zu anderem Beitrag der selben Kategorie.

Module an dieser Position werden gerendert via Plugin-JHtml:
```
$output = ...;
$output .= JHtml::_('bs3ghsvs.rendermodules', 'buttonGruppeGhsvs');
$output .= ...;
echo echo '<div class="buttonGruppeGhsvs">' .$output. '</div>';;
```

## Bsp. eines Kategoriedropdowns
### Erstelle Modul _Beiträge - Kategorien_
Wähle Position _buttonGruppeGhsvs_
Wähle ein Alternatives Layout _dropdown.php_, das als Templateoverride erstellt wird
### Alternatives Layout _dropdown.php_
**Muss nicht**, aber verwendet eines der im Template überschreibbaren Plugin-JLayouts.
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