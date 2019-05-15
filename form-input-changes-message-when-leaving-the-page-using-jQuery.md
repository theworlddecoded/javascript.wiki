```javascript
$(document).ready(function() 
{
    $('form :input').change(function() 
    {
        $(this).closest('form').addClass('form-dirty');
    });

    $(window).bind('beforeunload', function() 
    {
        if($('form:not(.ignore-changes).form-dirty').length > 0) 
        {
            return 'You have unsaved changes, are you sure you want to discard them?';
        }
    });

    $('form').bind('submit',function() 
    {
        $(this).closest('form').removeClass('form-dirty');
        return true;
    });
	
});
```