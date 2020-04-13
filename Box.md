Many component libraries include a Box layout component, for example, [Rebass](https://rebassjs.org/box).

This abstraction avoids having to create lots of component wrappers which only serve the purpose of applying basic styles.

Consequently, code readability should be improved since a developer isn't required to scroll between JSX and styled component definitions to how the two fit together.

* Heavily influenced by [react-styled-box](https://github.com/Monar/react-styled-box)

### Usage

```JSX
<Box
  d="flex"
  b="2px solid"
  p={10}
>Content here!</Box>
```

### API

| Prop           | PropType                                                                          | Description
|----------------|-----------------------------------------------------------------------------------|------------
| d              | "block"\|"inline-block"\|"inline"\|"flex"\|"inline-flex"                          | CSS `display`
| m              | Number\|String                                                                    | CSS `margin`
| p              | Number\|String                                                                    | CSS `padding`
| w              | Number\|String                                                                    | CSS `width`
| h              | Number\|String                                                                    | CSS `height`
| b              | Number\|String                                                                    | CSS `border`
| color          | String                                                                            | CSS `background-colour`
| maxWidth       | Number\|String                                                                    | CSS `max-width`
| minWidth       | Number\|String                                                                    | CSS `min-width`
| maxHeight      | Number\|String                                                                    | CSS `max-height`
| minHeight      | Number\|String                                                                    | CSS `min-height`
| flexDirection  | "row"\|"row-reverse"\|"column"\|"column-reverse"                                  | CSS `flex direction`
| flexWrap       | "nowrap"\|"wrap"\|"wrap-reverse"                                                  | CSS `flex wrap`
| justifyContent | "flex-start"\|"flex-end"\|"center"\|"space-between"\|"space-around"\|"space-even" | CSS `justify-content`
| alignItems     | "flex-start"\|"flex-end"\|"center"\|"baseline"\|"stretch"                         | CSS `align-items`
| alignContent   | "flex-start"\|"flex-end"\|"center"\|"space-between"\|"space-around"\|"stretch"    | CSS `align-content`
| order          | Number                                                                            | CSS `order`
| flexGrow       | Number                                                                            | CSS `flex-grow`
| flexShrink     | Number                                                                            | CSS `flex-shrink`
| flexBasis      | Number\|String                                                                    | CSS `flex-basis`
| flex           | String                                                                            | CSS `flex`
| alignSelf      | "auto"\|"flex-start"\|"flex-end"\|"center"\|"baseline"\|"stretch"                 | CSS `align-self`
| overflow       | "visible"\|"hidden"\|"scroll"\|"auto"                                             | CSS `overflow`
| overflowX      | "visible"\|"hidden"\|"scroll"\|"auto"                                             | CSS `overflow-x`
| overflowY      | "visible"\|"hidden"\|"scroll"\|"auto"                                             | CSS `overflow-y`

\*Due to the frequency that `Box` is used, the most common props have been shorthanded.