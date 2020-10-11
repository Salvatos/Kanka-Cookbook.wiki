Campaign CSS is a set of CSS rules ([Wikipedia](https://en.wikipedia.org/wiki/CSS)) that allows you to customize the appearance of your campaign for every visitor. If you have no idea what CSS itself is, we recommend familiarizing yourself with it first, since this guide is more about how to use CSS _on Kanka_, and not about teaching CSS itself. The [W3C tutorial](https://www.w3schools.com/Css/) can be a good place to start.

To edit your campaign's CSS, go to your Dashboard and click **Find out more** to access your campaign's main page. There, click the **Edit Campaign** button and go to the **Boosted** tab. All CSS rules should be added to the **CSS** text box.

## CSS priority

One thing to keep in mind is that in CSS, when conflicting rules are found, there are two ways the browser chooses which one to apply. The most important one is specificity: the more specific a rule, the more importance it is given. [This W3C page](https://www.w3schools.com/css/css_specificity.asp) explains it simply while detailing the "weights" of various types of declaration. This prioritization is especially important when you attempt to style elements whose appearance is already set explicitly by Kanka's code. If Kanka has a built-in rule for `p {}`, you will need a rule that is at least equally specific to override it (for example, `body p {}`).

The second way CSS rules are prioritized is by order of appearance: if two rules are equally specific, the browser will apply the last one it finds, assuming that it is meant to override an earlier declaration. If you have a CSS file that looks like `p { color: black; } p { color: red; }`, your paragraph’s text will be red. We need to be aware of this because Kanka uses multiple stylesheets that it loads in a specific order, starting with some default framework styling, then adding Kanka-specific styles on top, then overriding some of that with the active theme and customizations, and finally some more specific stylesheets that shouldn’t be overridden by anything. When it comes to customizing your campaign, the cascading order you need to keep in mind is as follows:

1.  Kanka’s generic stylesheets
2.  Content-specific stylesheets (such as dashboard.css for the Dashboard or the Leaflet stylesheet for the maps module)
3.  The active theme’s stylesheet, if other than Default
4.  **campaign_plugin.styles for Marketplace themes**
5.  **campaign.styles for campaign CSS**
6.  High-priority styles like Font Awesome

As you can see, this means that 1) Marketplace themes override Kanka themes, and 2) your campaign’s CSS overrides both. This is great because it means you can build a community theme on top of a specific Kanka theme, and you can install Marketplace plugins to do most of the work for you but still tweak some rules to your liking. It’s also a reminder that your customizations may look different on certain pages such as the Dashboard because specific stylesheets are being loaded that aren’t used elsewhere.

It’s worth noting that you can cheat with priority by marking a rule as important, like so: `p {color: black !important; }`. This will supersede the priority check, but [it is considered bad practice](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity#The_!important_exception) and should only be used as a last resort (for example if you really need to override something related to Font Awesome, which is loaded after your own CSS, <span style="text-decoration:underline;">**and**</span> you can’t use a more specific declaration than what already exists). If you end up having multiple conflicting !important rules (a sign that things are really getting out of hand), specificity will once again be called into action to choose among them.

## Screen size

As is common practice, Kanka applies different CSS rules based on the user’s screen size. While that doesn’t matter to you if you’re only changing the color of an element, it can lead to undesirable results when you change the sizing or layout of entire blocks. Fortunately, Kanka keeps things simple with only two formats: 767px-wide or less (`@media (max-width:767px) {}`), and 768px-wide or more (`@media (min-width:768px) {}`). When you need to make changes that should only affect one of those views, wrap your declarations within a @media rule as appropriate:

```css
/* Change background color on small screens */
@media (max-width:767px) {
  .wrapper {
    background-color: blue;
  }
}
```

One thing that can lead to unexpected behavior is that Kanka also uses JavaScript to alter elements based on screen size or user interactions, so you may need to inspect elements in various states to find out how exactly they can change dynamically and account for those changes. One example is the **sidebar-collapse** class, detailed below (_[Sidebar classes](#sidebar-classes)_).

## Variable classes

Kanka probably uses hundreds of CSS classes, so we won’t go over all of them here, but there are a few important ones that you should be aware of in general. The following are classes that change depending on the content you are viewing, or the state of certain elements on the page, and can help you style things conditionally.  

### Entity classes

Three very useful classes can be present on the `body` element:

Entity type: Indicates the type of entity being viewed, for example **kanka-entity-journal** for a Journal.

Entity custom type: Indicates the type _assigned_ to an entity, for example **kanka-type-npc** on a Character given the "NPC" type. Note that it is all lowercase and spaces are replaced with hyphens.  

Entity id: Indicates the unique id of a specific entity, for example **kanka-entity-1**.

Those classes allow you to define rules that apply to all entities of a given type, or to customize a unique entity very specifically. The easiest way to ascertain the name of the class you are looking for is to look at the page’s source code in your browser and check the body tag’s classes, but you can also use the **Copy [] mention** button to see the entity’s id.

### Sidebar classes  

Sidebar state: When the sidebar is closed, the class **sidebar-collapse** is applied to the body tag. When it is open, no class is applied (so you can use `body:not(.sidebar-collapse) {}` to target that state).

User privileges: A class exists on the element `aside.main-sidebar` that indicates whether the user has editing rights to the campaign: **main-sidebar-member** or **main-sidebar-public**. This allows you to determine whether the quick creator button is being displayed, but also to hide sidebar elements from public viewers (for example, quick links that are only useful to your players).  

## Using custom fonts

A popular way to customize campaigns is to use different fonts than the Kanka defaults. To do so, you first need to import them using CSS [@import rules](https://www.w3schools.com/csSref/pr_import_rule.asp) to request them from services such as [Google Fonts](https://fonts.google.com/). Once you’ve selected your fonts, you can go to the Embed tab, select "@import" and copy the code between the ‹style› tags – for example: `@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@100&display=swap');`

Underneath, Google indicates the CSS rules you need to make use of those fonts, for example: `font-family: 'Roboto', sans-serif;`. Therefore, you can add a rule such as `p { font-family: 'Roboto', sans-serif; }` to replace the default paragraph font-family with your own.

However, always keep in mind that @import rules only work when they are placed at the top of a stylesheet (comments notwithstanding).

<table>
<tr>
<th style="background-color:#008000;color:#FFFFFF;">Valid</th>
<th style="background-color:#008000;color:#FFFFFF;">Valid</th>
<th style="background-color:#B00;color:#FFFFFF;">Invalid<br></th>
</tr>
<tr>
<td><pre lang=css>@import url('...');
body { ... }<br></pre></td>
<td><pre lang=css>/* Any number of comments */
@import url('...');<br>body { ... }</pre></td>
<td><pre lang=css>
@import url('...');
body { ... }</pre>
</tr>
</table>