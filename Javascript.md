##### Sum array of numbers

```javascript
//+ Carlos R. L. Rodrigues
//@ http://jsfromhell.com/array/sum [rev. #1]
sum = function(o){for(var s=0,i=o.length;i;s+=o[--i]);return s;};
```

#### Raise debug console before leaving a page
Useful when debugging a form that shouldn't be submitting but is (like, if intercepting JS is broken).
```javascript
window.onbeforeunload = function() { debugger; }
```

#### Run individual jest test file
```bash
npm run test -- test/unit/client/coupons/controllers/EditCouponsCtrl.spec.m.js
```
To focus on just one test in the file, temporarily change `it` to `fit`.