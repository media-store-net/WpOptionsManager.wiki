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
!!! By Default is this a serialized String of all the **$defaults** Array !!!

When you want store the data as a json string, you have to set the mode to json.

`$optionsManager->setMode('json');`
`$optionsManager->init('my_plugin_options', 'my_plugin_group', $defaults);`

Now the Array will be stored as a json string in the wp_options table.

## Read the Array
`$optionsArray = $optionsManager->getOptions();
 var_dump($optionsArray);`
### Output
`array(6) { ["version"]=> string(3) "1.0" ["dbVersion"]=> string(3) "1.1" ["title"]=> string(15) "My first Plugin" ["radioInput"]=> string(2) "on" ["selectColor"]=> string(3) "red" ["selectFont"]=> string(5) "Arial" }`

## Read and change one key of Array
`$version = $optionsManager->getByName('version');`

`$version = '1.1';`

`$optionsManager->saveByName('version', $version);`

`var_dump($optionsManager->getByName('version'));`

### Output

`string(3) "1.1"`

## Write a key

`$optionsManager->saveByName('dbVersion', '1.2');`

`var_dump($optionsManager->getByName('dbVersion'));`

### Output
`string(3) "1.2"`

## Change a key value in Array and save all

`$optionsArray['title'] = 'My changed Title';`

`$optionsManager->saveAll($optionsArray);`

`var_dump($optionsManager->getByName('title'));`

### Output
`string(16) "My changed Title"`

## Remove Options by delete the Plugin/Theme

`$optionsManager->deleteOptions();`

`var_dump(get_option('my_plugin_options'));`

### Output 
`false` because the optiions array is deleted now.