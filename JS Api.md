#forms.js
--- 
Usage

Require the forms api anywhere in the HTML
```html
<script  type="text/javascript">
mw.require('forms.js', true);
</script>
```
 
##Function: mw.form.post
---
Allows you to post form fields found in some DOM element by AJAX


The form post function uses the following parameters

`mw.form.post(selector,url,callback)`


You can post any form fields found in given selector from from your  JavaScript functions
```javascript
mw.form.post($('#my_form_or_div') , 'my_url', function(){
var resp =  (this);
});
```


#utils.js
---
Gives you manu useful functions.

Usage

Require the utils api anywhere in the HTML
```html
<script  type="text/javascript">
mw.require('utils.js', true);
</script>
```

##Function: mw.notification
--------
Allows you to show notifications to the user's' screen. 

It comes with several methods.

  
 
```javascript
 mw.notification.success("My message.");
 mw.notification.warning("My warning");
 mw.notification.error("Some error!");

```