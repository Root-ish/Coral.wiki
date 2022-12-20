To initialise the slider we first need to install Coral.

Run `yarn add @root_ish/coral` to install Coral and include the core styling and the Coral Core js.
`@import url('@root_ish/coral/lib/coral-scroll.css');` for the styling and `import CoralScrollCore from '@root_ish/coral'` for the JS.

Coral is build with ES6+ in mind. So the core is exported JS Class.
In this case we will use Coral as a HTML extended element.

In the JS file you loaded the CoralScrollCore add the following.
``` JS
class CoralScrollElement extends HTMLElement {
  constructor() {
    super()

    const coralScrollElement = this

    new CoralScrollCore(coralScrollElement)
  }
}

// Check if element is defined, if not define it..
// eslint-disable-next-line no-undefined
if (customElements.get('coral-scroll') === undefined) {
  customElements.define('coral-scroll', CoralScrollElement)
}
```

In this snippet we extend the custom element `coral-scroll` with CoralScrollElement. 
In this element we initialise CoralScrollCore by creating a new instance of CoralScrollCore with the custom element. `new CoralScrollCore(coralScrollElement)`
`