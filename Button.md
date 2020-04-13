By default, an HTML `button` has an implicit `type` of `submit`. Here we override that default to be `button`, since this is more common and often otherwise forgotten.

### Usage

```JSX
<Button onClick={Function.prototype}>Call to action!</Button>
```

Styled components also ships with the [as](https://www.styled-components.com/docs/api#as-polymorphic-prop) prop which in this case, for example, can allow you to render the component as a hyperlink instead of a button, whilst maintaining the button styles:

```JSX
<Button as="a" href="/">Go to page!</Button>
```

### API

| Prop    | PropType | Default  | Description
|---------|----------|----------|--------------------------------|
| type    | String   | "button" | HTML `button` `type` attribute |