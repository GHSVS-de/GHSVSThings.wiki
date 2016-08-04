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