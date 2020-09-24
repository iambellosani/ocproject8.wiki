## Bug 1
A simple typo that disallowed adding new todos to the list located in the Controller.js file at line 95
> Controller.prototype.adddItem = function (title) { <br>

which I changed to <br>

> Controller.prototype.addItem = function (title) { <br>

by simply removing one `d` in addItem

## Bug 2
A bug which may leads to potential conflict between duplicate IDs located in store.js starting from line 84
> var newId = "";<br> 
var charset = "0123456789";<br>
for (var i = 0; i < 6; i++) {<br>
  newId += charset.charAt(Math.floor(Math.random() * charset.length));<br>
}<br>

Fixed using date instead as shown below;

> var newId = Date.now();

## Bug 3
Missing id in input tag for toggle-all label which prevent toggle all todos to completed works properly located in index.html at line 16
> input class="toggle-all" type="checkbox">

Was corrected to

> input id="toggle-all" class="toggle-all" type="checkbox">

