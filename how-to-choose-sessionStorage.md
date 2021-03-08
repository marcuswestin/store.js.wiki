this plugin is too simple to use, but some docs is still useful! I can't find a doc, until I searched the issues...

[Issue Link](https://github.com/marcuswestin/store.js/issues/53#issuecomment-283136781)
```js
// Example custom build usage:
var engine = require('../store-engine')
var storages = [require('store/storages/sessionStorage')
var plugins = []
var store = engine.createStore(storages, plugins)
store.set('foo', 'bar')
```