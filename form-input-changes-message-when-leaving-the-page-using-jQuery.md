#### .html file
```html
<form data-changed='true'>
```

#### .js file
```javascript
$(document).ready(function()
{
    $("form[data-changed='true'] :input").change(function() 
    {
        $(this).closest("form[data-changed='true']").addClass('form-dirty');
    });

    $(window).bind('beforeunload', function() 
    {
        if($("form[data-changed='true']:not(.ignore-changes).form-dirty").length > 0) 
        {
            return 'You have unsaved changes, are you sure you want to discard them?';
        }
    });

    $("form[data-changed='true']").bind('submit',function() 
    {
        $(this).closest("form[data-changed='true']").removeClass('form-dirty');
        return true;
    });
});
```