RaguDOM aims to fetch remote components from Ragu Server.

## Instalation

```bash
npm install ragu-dom
```

All you need to do is to register the ragu custom element:

```javascript
const {registerRaguComponent} = require("ragu-dom");
registerRaguComponent();
```

The script above required transpilation.

# CDN

If you don't want to setup the webpack by yourself, you can just use the [https://www.jsdelivr.com/package/npm/ragu-dom?version=latest](jsdelivr CDN).

```html
<script src="https://cdn.jsdelivr.net/npm/ragu-dom@latest/ragu-dom.js"></script>
<script>
  RaguDOM.registerRaguComponent();
</script>
```


## Rendering components:

You can just render a remote ragu component by adding this code fragment at you HTML.

```html
<ragu-component src="https://ragu-cart-vuejs.herokuapp.com/components/cart"></ragu-component>
```