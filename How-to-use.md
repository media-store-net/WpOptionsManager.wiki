# How to use 

## Create a Instance of WpOptions Class

`use MediaStoreNet\WpOptionsManager\WpOptions;`

`$optionsManager = WpOptions::getInstance();`

## Initialisation

**Info:** initialisation should call at once by bootstraping your Code!

`$defaults = [`
  `'version'     => '1.0',`
  `'dbVersion'   => '1.1',`
  `'title'       => 'My first Plugin',`
  `'radioInput'  => 'on',`
  `'selectColor' => 'red',`
  `'selectFont'  => 'Arial'`
`];`

`$optionsManager->init('my_plugin_options', 'my_plugin_group', $defaults);`

!!! This create a new entry in the default **'wp_options'** table with the name **"my_plugin_options"** !!!