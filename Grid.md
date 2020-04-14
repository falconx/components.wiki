This component will likely be switched out for a React wrapper around [flexboxgrid](http://flexboxgrid.com) in the near future due to the size of the antd dependency.

I believe we should actually be striving to move away from responsive behaviour being dependent on media query breakpoints — like those offered by grid libraries — where possible. However, grid libraries are arguably easier for most developers to understand than working directly with CSS flex and grid.

* https://css-tricks.com/thinking-in-behaviors-not-screen-sizes

***

Acts as a proxy for [Ant Design Grid](https://ant.design/components/grid).

## Dependencies

* [antd/grid](https://ant.design/components/grid)

## Limitations

* The breakpoints of responsive grid follow [BootStrap 4 media queries rules](https://getbootstrap.com/docs/4.0/layout/overview/#responsive-breakpoints)

## Usage

```JSX
<Row gutter={20}>
  <Col xs={24} md={12} lg={8}>
    Column A
  </Col>
  <Col xs={24} md={12} lg={8}>
    Column B
  </Col>
  <Col xs={24} md={12} lg={8}>
    Column C
  </Col>
</Row>
```

Ensure you render the exported `<GridStyles />` into your application.