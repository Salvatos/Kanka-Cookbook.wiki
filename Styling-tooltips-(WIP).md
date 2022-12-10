I have a bone to pick with Kanka’s tooltips. They’re ugly. The text is too small. They’re in the way. They don’t render all HTML tags. They can’t be interacted with. Sometimes I hide them completely, sometimes I replace them with [Extraordinary Tooltips](https://github.com/Salvatos/Kanka-Cookbook/wiki/Extraordinary-Tooltips-User-Guide). Sometimes I make them prettier.

That last one is what I did for my [DnD5 Condition Tooltips](https://marketplace.kanka.io/plugins/34348bc6-6782-444a-8a61-f4509cb2e565) content pack and theme, and what I’m going to help you do for your own campaign in this guide.
![D&D 5 condition tooltip](https://user-images.githubusercontent.com/1753500/206824042-ae1fe6d6-019c-4a2e-a661-cee6802af7bb.png)

# HTML structure of a tooltip
Since Kanka’s tooltips are created via JavaScript when you hover a link and disappear from the page source when you move your pointer away, they can be very difficult to inspect and style in real time. To save you the trouble, you can copy the one below (current as of Kanka 1.37 or December 2022) somewhere in your page inspector panel to see how your CSS changes affect it live. I’ll go over every part in the next section.

```html
<div class="tooltip fade bottom in" role="tooltip" id="tooltip797225" style="top: 187.5px; left: 233.333px; display: block;">
  <div class="tooltip-arrow" style="left: 50%;"></div>
  <div class="tooltip-inner tooltip-ajax">
    <div class="tooltip-content kanka-tag-41408 kanka-tag-arcadians kanka-tag-41412 kanka-tag-pc">
      <div class="entity-tooltip-avatar">
        <div class="entity-names">
          <span class="entity-name">Gortak Al’Lokra</span>
          <span class="entity-subtitle">Wolf Eye</span>
        </div>
      </div>
      <div class="tooltip-tags">
        <span class="tooltip-tag" data-id="519297" data-tag-slug="arcadians">
          <span class="badge label color-tag label-default">Arcadians</span>
        </span>
        <span class="tooltip-tag" data-id="519302" data-tag-slug="pc">
          <span class="badge label color-tag label-default">PC</span>
        </span>
      </div>
    <div class="tooltip-text">
      <p>Lorem</p>
      <p>ipsum...</p>
    </div>
  </div>
</div>
```
The first outer div is one you probably won’t need to worry about, unless you want to change the opacity. If you do, this is the default rule you need to override:

```css
.tooltip.in {
	filter: alpha(opacity=90);
	opacity: .9;
}

/* Unset opacity and filter */
.tooltip.in {
	filter: unset;
	opacity: initial;
}
```

On the second level, `.tooltip-inner` and `.tooltip-arrow` mainly control the background color, but you could also play with the arrow’s dimensions or positioning:
```css
.tooltip.bottom .tooltip-arrow {
	top: 0;
	left: 50%;
	margin-left: -5px; /* Change this to move off center */
	border-width: 0 5px 5px; /* Change this for a bigger or smaller arrow */
	border-bottom-color: #000; /* Change this for the arrow’s color */
}
```
`.tooltip-inner` is also where you would change the min- and max-width, the border radius and the overall padding, color, and text alignment:
```css
.tooltip-inner {
	min-width: 340px;
	max-width: 200px; /* Notice anything weird? Yeah, me too. Min-width is the only value that is actually applied in this scenario, but you could give them an actual range to work with */
	padding: 3px;
	color: #fff;
	text-align: center;
	background-color: #000;
	border-radius: 4px;
}

```
Next is an inner wrapper, `.tooltip-content`. It doesn’t do much styling of its own except for another round of padding:
```css
.tooltip-inner .tooltip-content {
	padding: 0 5px;
}
```

However, it can be extremely useful because it also has classes for each tag on the target entity, so you can have different tooltip styles for various tags. That’s a big part of how my D&D 5 tooltips work without interfering with the rest of a campaign’s tooltips. Tags are represented by their IDs and "slugs" (simplified names) –  `kanka-tag-41408 kanka-tag-arcadians kanka-tag-41412 kanka-tag-pc` – so you can target either using a CSS selector such as `.tooltip-content.kanka-tag-arcadians`.

It’s unfortunate that these classes aren’t on the outermost layer, but with support for the [:has() pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) increasing, in the not-too-distant future you could use something like `.tooltip.in:has(.tooltip-content.kanka-tag-arcadians)` to set the opacity on the main div based on tags.

WIP

```css
```

```css
```

```css
```

```css
```

# Conclusion
I hope this gave you some ideas, and if you would like to share screenshots of cool uses you find for transclusion, I would be happy to showcase them here! Oh, and if you want to go even farther with this concept, check out [Extraordinary Tooltips](https://github.com/Salvatos/Kanka-Cookbook/wiki/Extraordinary-Tooltips-User-Guide)!

If this guide helped you, please consider supporting my work with a tip on my Ko-fi page =) I am also sometimes available for [commissions](https://kanka.io/en-US/campaign/132686) to help directly with your plugins or CSS.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6BVTF4)