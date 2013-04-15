
#PHP Api reference


##Content

###Function: pages_tree
You can use this function to print pages and subpages as UL tree.


The function works this way:
`pages_tree($params)`

the `$params` variable may be a sting or array





Usage of `pages_tree()`

```php
<?php 
//usage with $params as string
pages_tree('maxdepth=2'); //prints ul with li

//more complex usage with $params as string
pages_tree('maxdepth=1&ul_class=nav nav-list&include_categories=true');


//usage with params as array()
$pages_params = array();
// setting up the class names of the list
$pages_params['ul_class'] = 'nav nav-list';
$pages_params['ul_class_deep'] = 'nav-list-sub';
$pages_params['li_class'] = 'nav nav-list-item';
$pages_params['li_class_deep'] = 'nav-list-item-sub';


//set parent page
$pages_params['parent'] = '2';
//or you can also use
$pages_params['content_id'] = 2;


// how deep the tree goes
$pages_params['maxdepth'] = '2';
$pages_params['include_categories'] = true;

//if "true" returns the result as string instead of printig it
$pages_params['return_data'] = true;


//advanced params
$pages_params['link'] = "somewhere/{id}/{title}";
$pages_tree= pages_tree($pages_params);
print  $pages_tree;
?>
```
 
 
	



##Modules
Those functions allows you to work with modules from PHP


###Function: module_templates

`module_templates($module_name, $template_name = false)`

Returns all templates for given `$module_name`, 
or it can return the filename for single module template if the second parameter `$template_name` is set at the module template name.

Example to get all templates for the contact_form module

```php
<?php 
//returns array with all module skins
$template_files = module_templates('contact_form');
print_r($template_files);
?>
```

Example to get the filename of the "Dream" skin

```php
<?php 
//returns filename of the skin as string
$skin_file = module_templates('contact_form', 'dream');

//prints filename location such as C:\xampp\htdocs\Microweber\userfiles\modules\contact_form\templates\dream.php
var_dump($skin_file);
?>
```