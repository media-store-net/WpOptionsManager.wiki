## Example
 
`<form action="..." method="post">`

  `<label>Version</label>`

  `<input type="text" name="my_plugin_options[version]" value="<?= $optionsManager->getByName('version'); ?>">`

  `<label>DB Version</label>`

  `<input type="text" name="my_plugin_options[dbVersion]" value="<?= $optionsArray['dbVersion']; ?>">`

  `<?php submit_button('Save'); ?>`

`</form>`