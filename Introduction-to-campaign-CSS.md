Campaign CSS is a set of *CSS rules*
([Wikipedia](https://en.wikipedia.org/wiki/CSS)) that allows you to
customize the appearance of your campaign for every visitor. If you have
no idea what CSS itself is, we recommend familiarizing yourself with it
first, since this guide is more about how to use CSS *on Kanka*, and not
about teaching CSS itself. The [W3C
tutorial](https://www.w3schools.com/Css/) can be a good place to start.

To edit your campaign's CSS, click the **Campaign** or **World** links
in the main sidebar to access your campaign's main page. There, click
the **Theming** button and create a new style. You can create as many as
you want to compartmentalize your CSS rules into logical groups, to make
them easier to locate and edit later on.

# CSS priority

One thing to keep in mind is that in CSS, when conflicting rules are
found, there are two ways the browser chooses which one to apply. The
most important one is specificity: the more specific a rule, the more
importance it is given. [This W3C
page](https://www.w3schools.com/css/css_specificity.asp) explains it
simply while detailing the "weights" of various types of declaration.
This prioritization is especially important when you attempt to style
elements whose appearance is already set explicitly by Kanka's code, or
by Marketplace themes you've installed. If Kanka has a built-in rule for
`p {}`, you will need a rule that is at least equally specific to
override it (for example, `p {}` or `body p {}`).

The second way CSS rules are prioritized is by order of appearance: if
two rules are equally specific, the browser will apply the last one it
finds, assuming that it is meant to override an earlier declaration. If
you have a CSS file that looks like
`p { color: black; } p { color: red; }`, your paragraph's text will be
red. We need to be aware of this because Kanka uses multiple stylesheets
that it loads in a specific order, starting with some default framework
styling, then adding Kanka-specific styles on top, then overriding some
of that with the active theme and customizations, and finally some more
specific stylesheets that shouldn't be overridden by anything. When it
comes to customizing your campaign, the cascading order you need to keep
in mind is as follows:

1.  Kanka's generic stylesheets (from frameworks, libraries and Kanka
    itself)
2.  Content-specific stylesheets (such as dashboard.css for the
    Dashboard or the Leaflet stylesheet for the maps module)
3.  The active theme's stylesheet, if other than Default
4.  **campaign_plugin.styles for Marketplace themes**
5.  **campaign.styles for campaign CSS**
6.  High-priority styles like Font Awesome

As you can see, this means that, at equal specificity, 1) Marketplace
themes override Kanka themes, and 2) your campaign's CSS overrides both.
This is great because it means you can build a community theme on top of
a specific Kanka theme, and you can install Marketplace plugins to do
most of the work for you but still tweak some rules to your liking. It's
also a reminder that your customizations may look different on certain
pages such as the Dashboard because specific stylesheets are being
loaded that aren't used elsewhere.

It's worth noting that you can cheat with priority by marking a rule as
important, like so: `p {color: black !important; }`. This will supersede
the priority check, but [it is considered bad
practice](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity#The_!important_exception)
and should only be used as a last resort (for example if you need to
override inline styling on an element,
<span style="text-decoration:underline;">**and**</span>
you can’t make a declaration specific enough to take precedence over
inline styling). If you end up having multiple conflicting !important
rules (a sign that things are really getting out of hand), specificity
and order of appearance will once again be called into action to choose
among them.

# Screen size

As is common practice, Kanka applies different CSS rules based on the
user's screen size. While that doesn't matter to you if you're only
changing the color of an element, it can lead to undesirable results
when you change the sizing or layout of entire blocks. Fortunately,
Kanka keeps things simple with only two formats: 767px-wide or less
(`@media (max-width:767px) {}`), and 768px-wide or more
(`@media (min-width:768px) {}`). When you need to make changes that
should only affect one of those views, wrap your declarations within a
@media rule as appropriate:

```css
/* Change background color on small screens */
@media(max-width:767px) {
  .wrapper {
    background-color: blue;
  }
}
```

One thing that can lead to unexpected behavior is that Kanka also uses
JavaScript to alter elements based on screen size or user interactions,
so you may need to inspect elements in various states to find out how
exactly they can change dynamically and account for those changes. One
example is the **sidebar-collapse** class, detailed below (*[Sidebar
classes](Introduction-to-campaign-CSS#sidebar-classes "wikilink")*).

# Themes and custom properties

Kanka proposes a few core themes (Base, Dark and Midnight Blue) out of
the box. Boosted campaigns can force one of these themes for all
visitors, but you can also let Kanka use whichever theme a user has
selected in their profile (or Base by default for logged out visitors).
If you go for the latter option, it may be tricky to set certain colors
in your campaign CSS, since they might not suit the active theme. The
solution? [CSS custom
properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties).

Those properties are like variables set by each Kanka theme and which
you can refer to in your campaign CSS instead of imposing a preset
value. For example, the official Dark theme sets
`--theme-main-text: #A4A4A4;`. If you want to make a given element that
normally uses a different color match the theme's main text color, you
can therefore use `color: var(--theme-main-text);` on that element
instead of giving it a specific color that might not look right in other
themes.

Similarly, your campaign CSS can *override* these custom properties'
values, to more easily customize official themes and those from the Marketplace. You might do so globally at
the `:root` level or, for example, in entities of a specific type for use
in multiple parts of your theme, but not everywhere:

```css
:root {
  --theme-main-text: darkblue;
}
body.kanka-entity-character {
  --theme-main-text: green;
}
```

This allows you to change only the variable's value and affect every element that refers to
it, instead of identifying and targeting all such elements individually.

To get the most up-to-date list of such variables, I suggest switching
to the Dark theme on your campaign and inspecting the *dark.css*
stylesheet. **Pro tip:** you can add `?_theme=dark` to any Kanka URL to
view the current page in a different theme without changing your user or
campaign preferences! The options are "base", "dark" and
"midnight".

# Context-specific classes

Kanka probably uses hundreds of CSS classes, so we won't go over all of
them here, but there are a few important ones that you will likely want
to make use of. The following are classes that change depending on the
content you are viewing, or the state of certain elements on the page,
and can help you style things conditionally.

## Entity classes

Several very useful classes can be present on the `body` element:

**Entity type:** Indicates the type of entity being viewed, for example
`kanka-entity-journal` for a Journal. Similarly, the main entity lists
each have a similar class such as `kanka-abilities` or
`kanka-characters`.

**Custom type:** Indicates the type *assigned* to an entity, for example
`kanka-type-npc` on a Character given the "NPC" type. Note that it
is all lowercase and spaces are replaced with hyphens.

**Entity id:** Indicates the unique id of a specific entity, for example
`kanka-entity-1`.

**kanka-tag:** An entity's tags are identified in two formats, namely
their unique IDs and their names in slug form, for example
`kanka-tag-245634 kanka-tag-classabilities` for a tag named "Class
Abilities". The surest way to have the right spelling of those slugs is
to examine the `body` of a relevant entity.

**entity-story:** Indicates that the current page is the main Overview
page of an entity, as opposed to its secondary pages or other parts of
Kanka.

Those classes allow you to define rules that apply to all entities of a
given type, or to customize a unique entity very specifically. The
easiest way to ascertain the name of the class you are looking for is to
look at the page's source code in your browser and check the `body`
tag's classes, but you can also use the **Copy [] mention** button to
find out the entity's id.

### Styling posts
Since Kanka 1.39.2, you can use the **CSS class** field on individual posts to effectively tag them as targets for custom CSS. For example, you could use this to give a standard style to a "Heraldry" post that you add to various organisations and families. Your space-delimited classes will be added to the outermost container of the post, so you could target all of those posts regardless of which entity they appear on with something like `.entity-posts .my-css-class {...}`.

## Mention attributes

Similarly, mention links include various HTML attributes that can be used to
style them based on what they link to. All of them also have the
`entity-mention` class.

**data-id:** Indicates the unique ID of the target entity. Example:
`data-id="12345"`, which could be targeted with
`.entity-mention[data-id="12345"] {}`.

**data-entity-tags:** Contains the ID and slug of each tag applied to
the mentioned entity. Example:
`data-entity-tags="id-41414 sandwich-recipes"`, which could be targeted
with either of:

-   `.entity-mention[data-entity-tags~="id-41414"] {}` (inclusive word
    match `~=`: this specific tag ID — and **not** "id-414141", for
    instance)
-   `.entity-mention[data-entity-tags*="recipes"] {}` (partial match `*=`:
    any tag that contains the word "recipes", including "badrecipes" and "goodrecipes")
-   `.entity-mention[data-entity-tags="id-41414 sandwich-recipes"] {}`
    (exact match `=`: this specific tag **and no other**)
-   etc.

For more details on attribute selector syntax, see
[MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors#syntax).

Note that other elements in Kanka may be similarly identified, such as
individual abilities in the Abilities subpage of an entity, allowing you
to use tags to apply different styles to different categories of content
of a similar nature. More of these are added over time as requested, so
take a look at the element you want to style to see if its tags are
identified, and feel free to send a feature request to have them added
otherwise.

## Sidebar classes

**Sidebar state:** When the sidebar is closed, the class
`sidebar-collapse` is applied to the `body` tag. When it is open, no
class is applied (so you can use `body:not(.sidebar-collapse) {}` to
target that state).

**User privileges:** A class exists on the element `aside.main-sidebar`
that indicates whether the user is a logged-in member of the campaign:
`main-sidebar-member` or `main-sidebar-public`. This allows you to
determine whether the quick creator button is being displayed, but also, for example:

```css
/* to hide sidebar elements from public viewers (for example, quick links that are only useful to your players) */
.main-sidebar-public .sidebar-quick-link-1 {
  display: none;
}
/* to hide or alter other interface elements that aren't as useful if someone isn't logged in, such as entity sidebars */
.main-sidebar-public ~ .content-wrapper .entity-menu-2 {
  display: none;
}
/* conversely, to add or restyle content for your members' eyes only */
.main-sidebar-member ~ #campaign-dashboard .campaign-title::after {
  content: "– the best campaign ever!";
}
```

# Other useful classes and IDs

-   **.entity-content** is used in all places that display the entry or
    post content of an entity, such as: the entity's landing page,
    entity preview widgets on the dashboard, map sidebars in Explore
    mode, timeline eras and elements, etc. It is very useful for
    consistently styling basic elements such as paragraphs and lists in
    user-generated content across all of Kanka without affecting the UI.

# Using custom fonts

A popular way to customize campaigns is to use different fonts than the
Kanka defaults. To do so, you first need to import them using CSS
[@import rules](https://www.w3schools.com/csSref/pr_import_rule.asp) to
request them from services such as [Google
Fonts](https://fonts.google.com/). Once you've selected your fonts, you
can click the **View selected fonts** button in the top right, select **@import** in the **Use on the web** section and copy the code between
the \<style\> tags -- for example:
`@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@100&display=swap)';`

Underneath, Google indicates the CSS rules you need to make use of those
fonts, for example: `font-family: 'Roboto', sans-serif;`. Therefore, you
can add a rule such as `p { font-family: 'Roboto', sans-serif; }` to
replace the default paragraph font-family with your own.

However, always keep in mind that @import rules only work when they are
placed at the top of a stylesheet (comments notwithstanding).

<table><tr>
<th>Valid ✅</th>
<th>Valid ✅</th>
<th>Invalid ❌</th>
</tr><tr>
<td><pre lang="css">@import url('...');
body { ... }</pre></td>
<td><pre lang="css">/* Any number of comments */
@import url('...');
body { ... }</pre></td>
<td><pre lang="css">body { ... }
@import url('...');</pre></td>
</tr></table>

Since all the styles you create in the **Theming** page are merged into
a single stylesheet, I recommend using a style specifically for fonts
and ensuring that it's always first in the list. Unfortunately, new
styles are placed at the top by default, so you will need to remember to
reorder them every time you add one.

<hr />

If this guide helped you, a tip goes a long way to keep me making more
of this kind of content =) I am also sometimes available for [commissions](https://kanka.io/en-US/campaign/132686)
to help directly with your templates or CSS. You can find me on Ko-fi:

<a href="https://ko-fi.com/K3K6BVTF4" target="_blank"><img src="https://ko-fi.com/img/githubbutton_sm.svg" /></a>