#### .js file
```javascript
$(document).ready(function()
{
	$('[data-length]').keyup(function(e){
		$("#"+$("#"+e.target.id).data('length')).val(e.target.value.length);
	});
});
```

#### You can have unlimited pairs of elements like this on a single page
```html
<!-- value -->
<textarea data-length="title_length"></textarea>

<!-- length of the value will be printed here -->
<input type="text" id="title_length">
```