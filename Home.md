## Motivation

There's no such thing as a one-size-fits-all component library and you'll notice `Components` isn't a package you can depend on.

`Components` is intended to act as a framework which you can copy and modify to meet the requirements of your project.

* CSS is minimal — it's your job to personalise components
* SSR (server-side rendering) compatible
* Accessible — like actually accessible, unlike most libraries which claim this

## Common Dependencies

* [react](https://reactjs.org)
* [styled-components](https://www.styled-components.com)
* [styled-system](https://styled-system.com)

Any additional dependencies are listed for specific components.

## Useful Accessibility Resources

* https://www.w3.org/TR/wai-aria-1.1
* https://www.w3.org/TR/2019/NOTE-wai-aria-practices-1.1-20190814/examples
* https://www.w3.org/TR/2019/NOTE-wai-aria-practices-1.1-20190814/examples/landmarks
* https://inclusive-components.design

## Theme Specification

Some components, for example `Box` and `Spacer`, depend on [styled system](https://styled-system.com) — in order to override the default styles and scales that these implement, you'll want to familiarise yourself with their [Theme Specification](https://styled-system.com/theme-specification).