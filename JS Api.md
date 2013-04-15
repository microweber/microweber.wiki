##Forms 
Usage

Require the forms api anywhere in the HTML
```html
<script  type="text/javascript">
mw.require('forms.js', true);
</script>
```
 
###mw.form.post
Allows you to post form fields found in some DOM element by AJAX


The form post function uses the following parameters

`mw.form.post(selector,url,callback)`


You can post any form fields found in given selector from from your  JavaScript functions
```javascript
mw.form.post($('#my_form_or_div') , 'my_url', function(){
var resp =  (this);
});
```