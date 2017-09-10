###### Example:
```
JHtml::_('lessghsvs.addLessCss',
 'salvattore.less',
 array(
  'force' => false,
 )
);
```

Requires $lessplugin = array('system', 'lessghsvs'); but may be deactivated. See below $plgParas.

Removes after compiling all CSS from imported LESS files if provided by option `'importBefore'`.

Parameters:
```
 public static function addLessCss(
  $input,
  $options = array(),
  $folder = 'separateLessCompile'
 ){
```
Options:
```
$default_options = array(
 'inputDir' => $plgParas->get('tplPath') . '/less/' . $folder,
 'output' => $plgParas->get('tplPath') . '/css/' . $folder . '/' . $input . '.css',
 // Ein vom LESS abweichender CSS-Dateiname? Ohne .css anzugeben.
 'outputFile' => null,
 'force' => $plgParas->get('less_force', false),
 'relativeUrls' => true,
 'compress' => $plgParas->get('less_compress', false),
 'importDirs' => array($plgParas->get('tplPath') . '/less'),
 'variables' => array('@testghsvs1' => '4359px',),
 // @import less files. E.g. varaibles, mixins ...
 'importBefore' =>  array(
  'variables-paths.less',
  'import.less',
 ),
 // Process JFactory::getDocument()->addStyleSheet?
 'addStyleSheet' => true,
 // Return Array with input (less) and output (CSS) file.
 'returnInOut' => false,
);
```