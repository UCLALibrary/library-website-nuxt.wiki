The project includes an [SVG as component loader](https://vue-svg-loader.js.org/). This means you can use any SVG as you would a regular Vue component. For example:

```
// In script
import SvgLogoUcla from "~/assets/svg/logo-ucla" // By default, this is optimized with a package called SVGO
import SvgLogoUclaRaw from "~/assets/svg/logo-ucla?raw" // Note the ?raw. This will not be optimized.

export default {
    components: {
        SvgLogoUcla,
        SvgLogoUclaRaw
    }
}

// In template
<svg-logo-ucla class="svg" />
<svg-logo-ucla-raw class="svg" />
```

If you want to use an SVG in your CSS file, you can do it like below. Note you don't have to import the SVG, but you need `?url` on the end of the path.

```
.foo {
    background-image: url(~/assets/svg/logo-ucla.svg?url);
}
```

The included `ExampleComponent` shows how to use an SVG too.