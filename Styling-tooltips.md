I have a bone to pick with Kanka’s tooltips. They’re ugly. The text is too small. They get in the way. They run off-screen and get cropped by parts of the interface. They don’t render all HTML tags. They can’t be interacted with. Sometimes I hide them completely, sometimes I replace them with [Extraordinary Tooltips](https://github.com/Salvatos/Kanka-Cookbook/wiki/Extraordinary-Tooltips-User-Guide). Sometimes I make them prettier.

That last one is what I did for my [DnD5 Condition Tooltips](https://marketplace.kanka.io/plugins/34348bc6-6782-444a-8a61-f4509cb2e565) content pack and theme, and what I’m going to help you do for your own campaign in this guide.

![D&D 5 condition tooltip](https://user-images.githubusercontent.com/1753500/206824042-ae1fe6d6-019c-4a2e-a661-cee6802af7bb.png)

# HTML structure of a tooltip
Since Kanka’s tooltips are created via JavaScript when you hover a link and disappear from the page source when you move your pointer away, they can be very difficult to inspect and style in real time. To save you the trouble, you can copy the one below (current as of Kanka 1.37 or December 2022) and paste it somewhere in your page inspector panel to see how your CSS changes affect it in real time. I will detail each component below.

```html
<div class="tooltip fade bottom in" role="tooltip" id="tooltip797225" style="top: 187.5px; left: 233.333px; display: block;">
  <div class="tooltip-arrow" style="left: 50%;"></div>
  <div class="tooltip-inner tooltip-ajax">
    <div class="tooltip-content kanka-tag-41408 kanka-tag-arcadians kanka-tag-41412 kanka-tag-pc">
      <div class="entity-tooltip-avatar">
        <div class="entity-image" style="background-image: url('https://images.kanka.io/user/....png ');"></div>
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
	opacity: initial; /* Or unset, or 1... */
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
.tooltip.top .tooltip-arrow {
	bottom:0;
	left:50%;
	margin-left:-5px;
	border-width:5px 5px 0;
	border-top-color:#000
}
```
Note that `.tooltip.bottom` is the combination of classes that applies when the arrow is at the top, meaning the tooltip was generated under the pointer. When the tooltip is generated above the pointer, `.tooltip.top` applies instead, with different settings to position the arrow under the box (`bottom: 0` instead of `top: 0`, and different border widths).

`.tooltip-inner` is where you would change the min- and max-width, the border radius and the overall padding, color, and text alignment:
```css
.tooltip-inner {
	min-width: 340px;
	max-width: 200px; /* Notice anything weird? Yeah, me too.
                          Min-width is the only value that is actually applied in this scenario,
                          but you could give them an actual range to work with */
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

However, it can be extremely useful because it also has classes for each tag on the target entity, so you can have different tooltip styles for various tags. That’s a big part of how my D&D 5 tooltips work without interfering with the rest of a campaign’s tooltips. Tags are represented by both their IDs and "slugs" (simplified names) –  `kanka-tag-41408 kanka-tag-arcadians kanka-tag-41412 kanka-tag-pc` – so you can target either using a CSS selector such as `.tooltip-content.kanka-tag-arcadians`.

It’s unfortunate that these classes aren’t on the outermost layer, but with support for the [:has() pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) increasing, in the not-too-distant future you could use something like `.tooltip.in:has(.tooltip-content.kanka-tag-arcadians)` to set the opacity on the main div based on tags, and likewise for other wrappers above this one. If you look at the CSS for _DnD5 Condition Tooltips_, you’ll see I chose not to do that yet because it’s not fully supported on Firefox and mobile browsers yet, but we’re getting there.

The next layer starts with `.entity-tooltip-avatar`, which includes the entity’s image, name and title (for characters). If you have the **Entity's image** setting set to _Hidden_ in your campaign’s Interface preferences, no image will be shown. Otherwise, its background-image is set inline and it is subject to the following rules, which you can override to alter the sizing, position, etc.:

```css
.tooltip-ajax .entity-tooltip-avatar .entity-image {
	height: 60px;
	margin: 0 10px 0 2px;
	width: 60px;
}
.entity-image {
	background-position: 50% 50%;
	background-repeat: no-repeat;
	background-size: cover;
	border-radius: 50%;
	display: block;
}
```
Note that `.entity-image` is used in other places in Kanka, so you probably don’t want to use just that selector to make tooltip-specific changes.

`.entity-names`, `.entity-name` and `.entity-subtitle` don’t have anything too special on them other than `display: block`, and you can target them to change the font styling, center the text, etc.

After the heading section, you have `.tooltip-tags`, which simply shows the entity’s tags. You may want to hide them entirely or change their size or margins.

```css
.tooltip-tags {
	font-size: 1rem;
	line-height: 1.2;
}
.tooltip-ajax .tooltip-tags {
	margin-bottom: .3rem;
}
.tooltip-tags span {
	display: inline-block;
}
```

And lastly, `.tooltip-text` contains the actual excerpt from the entity and is the class you would target for font styling that differs from the rest of the tooltip, or perhaps add a border. Note that depending on your campaign’s CSS, you may need to target specifically `.tooltip-text p` or other elements to override global rules.

And that’s about it! If this guide helped you, please consider supporting my work with a tip on my Ko-fi page =) I am also sometimes available for [commissions](https://kanka.io/en-US/campaign/132686) to help directly with your plugins or CSS.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6BVTF4)