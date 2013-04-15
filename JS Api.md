##Forms 
Usage

Require the forms api anywhere in the HTML
```html
<script  type="text/javascript">
mw.require('forms.js', true);
</script>
```
 
###mw.form.post

The form post function uses the following parameters

`mw.form.post(selector,url,callback)`


You can post any form fields from given selector from from your  JavaScript functions
```javascript
mw.form.post($('#my_form_or_div') , 'my_url', function(){
var resp =  (this);
});
```