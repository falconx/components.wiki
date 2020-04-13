Portals provide a first-class way to render children into a DOM node that exists outside the DOM hierarchy of the parent component.

* https://reactjs.org/docs/portals.html
* [Next.js](https://nextjs.org) compatible

### Usage

```JSX
const showContent = React.useState(false);

<Portal>
  {showContent && (
    <p>Content here!</p>
  )}
</Portal>
```

### API

| Prop      | PropType | Description
|-----------|----------|-------------------------------------------------|
| selector  | String   | Selector to determine where to mount the Portal |