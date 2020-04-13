Acts as a proxy for [Ant Design Grid](https://ant.design/components/grid).

### Dependencies

* [antd/grid](https://ant.design/components/grid)

### Limitations

* The breakpoints of responsive grid follow [BootStrap 4 media queries rules](https://getbootstrap.com/docs/4.0/layout/overview/#responsive-breakpoints)

### Usage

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