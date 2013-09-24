##### Sum array of numbers

```javascript
//+ Carlos R. L. Rodrigues
//@ http://jsfromhell.com/array/sum [rev. #1]
sum = function(o){for(var s=0,i=o.length;i;s+=o[--i]);return s;};
```