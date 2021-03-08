this plugin is so simple to use, but some docs is still useful!

[issue](https://github.com/marcuswestin/store.js/issues/53#issuecomment-283136781)
```js
// Example custom build usage:
var engine = require('../store-engine')
var storages = [require('store/storages/sessionStorage')
var plugins = []
var store = engine.createStore(storages, plugins)
store.set('foo', 'bar')
```