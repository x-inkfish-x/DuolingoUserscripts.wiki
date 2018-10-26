Using _DuolingoHelper_ in your own userscript is trivially easy. First, require the file in your header
```javascript
// @ require https://github.com/x-inkfish-x/DuolingoUserscripts/raw/Beta/DuolingoHelper*.*.js
```
Then, create an instance of DuolingoHelper
```javascript
var helper = new DuolingoHelper({
    onCaughtUserId: onCaughtUserId,
    onPageUpdate: onCaughtUserId
});
```
And that's pretty much it! In the next section I'll go into more depth about the construction of the helper, and the significance of the construction object used to create the helper, but it really is that easy!