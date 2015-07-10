Here is where the compatibility of this plugin is documented. If a plugin is not listed here, then it most likely hasn't been tested or the incompatibility is too unlikely.

## Strategy

Since this plugin targets properties, it should be compatible if placed near the top.

The syntax is customisable so one can change the syntax to make this plugin even more compatible if required.

## Plugins

### [postcss-simple-vars]

When using the default options, the _postcss-define-property_ plugin must appear before _postcss-simple-vars_ as the latter will see the use of the `$` as a variable.

It will ignore any variables within a custom property definition if they are not parameters. The following is taken from one of the test cases:

```css
/* Input */
$zero: 0;

squashed: $width {
  height: $zero;
  width: $width;
}

$anchor-width: 100px;

a {
  squashed: $anchor-width;
}
```

```css
/* Output */
$zero: 0;
$anchor-width: 100px;

a {
  height: $zero;
  width: $anchor-width;
}
```

[postcss-simple-vars]: https://github.com/postcss/postcss-simple-vars