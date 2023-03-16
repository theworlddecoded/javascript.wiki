```javascript
function toType(obj) 
{
  return ({}).toString.call(obj).match(/\s([a-zA-Z]+)/)[1].toLowerCase()
}

function toType2(obj)
{
  return Object.prototype.toString.call(obj)
}