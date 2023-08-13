If you’re hooked up on using [transclusion in Kanka](https://github.com/Salvatos/Kanka-Cookbook/wiki/%5BPower-Users%5D-Using-transclusion/), you may have run into some issues where content looks good in its original form but gets messy when constrained to a post, a dashboard widget or a sidebar. This guide will teach you to use a CSS feature called container queries ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries)) to control layout based on the available space for a specific element (as opposed to media queries, which measure the browser window as a whole and are often used to provide different layouts to mobile and desktop users).

# A short introduction to containers
In simple terms, a CSS container allows you to choose any HTML element on a page, give it a name and say "I want to use this element’s properties to determine the styling of its descendants". The most common use of this is looking at the container’s current width and applying one of several layouts to the elements within to make the best use of that space. There are other ways to use container queries, but for those I will let you peruse MDN and more generalized tutorials.

# How to set up a container query
Let’s see what creating a CSS container looks like in practical terms. For this example, I will use the `div.entity-main-block`, i.e. the area of an entity page that contains the entry and posts, and the `div#ability` element, which contains a single ability attached to the entity. Note that these two elements are present whether you are looking at the Abilities page or at abilities in a post on the Overview page, so we won’t have to make similar rules for a whole bunch of different selectors. We only care about the size of our container.

The first rule targets the container; it specifies the type of container it should be treated as and gives it a name of our choosing:
```css
.entity-main-block {
  container-type: inline-size;
  container-name: ability-container;
}
/* "Inline-size" basically means you want to know the width of the container.
   You don’t need to worry about other possible values, but MDN describes them in detail. */
```

The second rule starts with a container query (note the @ denoting a query). You can think of it as a conditional statement: *if this property on this container matches this condition, apply these CSS rules to its descendants.*

```css
@container ability-container (max-width: 399px) {
  /* Everything in here only applies when .entity-main-block is narrower than 400 pixels...
     ...and only if .entity-main-block is the target’s ancestor! */
  .ability h1 {
    font-size: 2em;
  }
  .ability img {
    margin-left: 0.5em;
  }
}
```
And that’s really all you need: set the element as a container, then use as many queries on it as you want to style its descendants based on various conditions. There’s one easy pitfall to keep in mind, though: container queries only affect the containing element’s <u>descendants</u>; the following would not work because `.entity-main-block` is not a descendant of a container named ability-container!
```css
@container ability-container (max-width: 399px) {
  /* I want the whole main block to have a different background... but this is not the way to do it :( */
  .entity-main-block {
    background-color: #333;
  }
}
```

You can also combine conditions with the `and`, `or` or `not` operators:
```css
@container ability-container (width > 399px) and (width < 1200) {
  /* Everything in here only applies when .entity-main-block is over 399 and below 1200 pixels-wide
}

# A practical example

Using CSS container queries to make content look good on a page, in a post or in a dashboard widget (or in a map sidebar or a marker’s tooltip)