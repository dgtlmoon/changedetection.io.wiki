

What is a CSS Selector? Please read https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors

In the CSS Selector Filter field, you enter the **CSS Selector** - _not the HTML_

So for example if the HTML is

```html
<div class="points">
  <span id="interesting">
  57 points
  </span>
</div>
```

the selector would be `.points #interesting`

In this example

```html
<span class="chapter lastchapter">
  Chapter 53
</span>
```

these three selectors will match : `.chapter`, `.lastchapter`, `.chapter.lastchapter`. This last one will only match when both CSS classes match.
`.chapter lastchapter` is wrong in this case.

# Select/extract just the HREF from `<A>` tag using xpath

if you have
```
<h3>
  <a href..></a>
</h3>
```

filter: `//h3/parent::a//@href`


# Select all img "src" tag only with xPath filter

```
//img//@src
```

Select all `img` `src` tags and make it a list of text

```
xpath:string-join(//img/@src, codepoints-to-string(10))
```

# Select just the first instance of something
```
xpath:(//h3[contains(@class, 'PagePromo-title')])[1]
```
This selects just the first instance of an h3 that contains the class PagePromo-title

# Select by `data-` source

```
<div data-test-id="productSizeList"...
```

`//div[@data-test-id = 'productSizeList']`


# xPath and non-latin text getting garbled

This is likely fixed at https://github.com/dgtlmoon/changedetection.io/issues/3658 :)

`xpath:` type filters and non-UTF8 is incompatable, If you see that your text is garbled `Нема планираних искључења.` becomes `ÐÐµÐ¼Ð° Ð¿Ð»Ð°Ð½Ð¸ÑÐ°Ð½Ð¸Ñ Ð¸ÑÐºÑÑÑÐµÑÐ°.` then you should convert your xPath filter to CSS https://extendsclass.com/xpath-to-css.html

For example [#1546](https://github.com/dgtlmoon/changedetection.io/issues/1546)
