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

The script above required transpilation. Take a look at the example repository: https://github.com/carlosmaniero/ragu-pokemon-ecommerce

## Rendering components:

You can just render a remote ragu component by adding this code fragment at you HTML.

```html
<ragu-component src="https://ragu-cart-vuejs.herokuapp.com/components/cart"></ragu-component>
```