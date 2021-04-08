```javascript
document.querySelector("#id_of_element").addEventListener("click", function(event)
{ 
	console.log(event.target);
	alert(event.clientX+' '+event.clientY);
});