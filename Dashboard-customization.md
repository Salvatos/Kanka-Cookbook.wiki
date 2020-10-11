The Campaign Dashboard (identified as `div#campaign-dashboard.content-wrapper`) consists of two distinct areas: the campaign presentation at the top (`div.campaign`) and the widgets (zero or more `div.row`, as necessary). There is also a final row at the bottom to hold the Dashboard Setup button.

# Presentation

The top section of the page (`div#campaign-dashboard > section.content > div.campaign > div.content`) contains the campaign title and image (in `div.title`), and an introduction text (in `div.preview`) that is set in the campaign’s settings under the **Dashboard** tab. This text is followed by a "Find out more" link (in `div.more`) that leads to the campaign settings and entry text. Administrators also see a few buttons underneath that lead to specific settings (in a `div.row`).

Even on non-boosted campaigns, a header image can be set as a backdrop to this entire area. If set, `div.campaign` gains the `.cover-background` class, which means you can not only control the background’s display, but also style any child element of `div.campaign` based on the presence or absence of a cover image. For example, you could increase the padding to show more of the image, or control the opacity of `div.content`’s background color.

# Widgets

Widgets come in a variety of types and sizes, each with a dedicated class that allows us to create specific rules based on both their content and their dimensions. Additionally, each widget has a unique ID, so you can design a very precise layout and give any single widget a distinct look.

## Layout

Before we dive into the various widget types, it’s important to know how the dashboard is laid out. Widgets are placed on rows (`div#campaign-dashboard > section.content > div.row`) that can contain from 1 to 4 widgets. Their positions can be set in the Dashboard Setup page. To accommodate for the various possible widths, each row is broken down into up to 12 virtual columns, and widgets occupy a certain number of columns based on their defined width. For example, a 100%-width widget occupies all 12 columns via the class `div.col-md-12`, while a 50%-width widget occupies 6 columns via `div.col-md-6`. Therefore, you can target all widgets of a given format with a rule such as **`.col-md-12 > .widget {}`**.

The following table shows each available widget size by name, percentage and class.

Format name | Tiny | Small | Half | Wide | Full
------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
**Format percentage** | 25% | 33% | 50% | 66% | 100%
**Column class** | col-md-3 | col-md-4 | col-md-6 | col-md-8 | col-md-12

It’s worth noting that those classes are ultimately used to determine the percentage of available width used (e.g. `.col-md-12 { width: 100%; }`). You can therefore easily change the relative width of those classes. For example, targeting a specific row with a simple `#campaign-dashboard > .content > .row:nth-of-type(2) > .col-md-12 { width: 50%; }` would allow you to place a single widget on the first row (by selecting the Full format) without actually letting it occupy the entire width of the content area.

## Widget types

All widgets have the `div.widget` class and an additional class based on their type. This div contains another div that specifies the widget’s ID (in the form `dashboard-widget-[id]`) as well as the `.panel` class and more specific widget subtypes.

Type and subtype | Widget classes | > | Panel classes
------------ | ------------ | ------------ | ------------ |
**Entity preview** | div.widget.widget-preview | > | div.panel.panel-default.widget-preview
**Random entity preview** | div.widget.widget-random | > | div.panel.panel-default.widget-preview
**Map (entity preview)** | div.widget.widget-preview | > | div.panel.panel-default.widget-preview.widget-map
**Calendar** | div.widget.widget-calendar | > | div.panel.panel-default
**Recently modified entities** | div.widget.widget-recent | > | div.panel.panel-default
**Unmentioned entities** | div.widget.widget-unmentioned | > | div.panel.panel-default

This gives us the flexibility to precisely target any combination of types and formats, but also specific rows and widgets:

```css
/* Full-width entity previews, excluding maps: */
.col-md-12 > .widget-preview > .widget-preview:not(.widget-map) {}

/* Calendars that are at least 50% width: */
.col-md-12 > .widget-calendar,
.col-md-8 > .widget-calendar,
.col-md-6 > .widget-calendar {}

/* All widgets on the first row: */
.campaign + .row > div > .widget {}

/* Any list widget on the last row: */
#campaign-dashboard > .content > .row:nth-last-child(2) .widget-recent,
#campaign-dashboard > .content > .row:nth-last-child(2) .widget-unmentioned {}
/* (the last `div.row` in `.content` holds the Dashboard Setup button, hence we aim for the second-to-last row) */

/* A specific widget’ once we have determined its ID: */
#dashboard-widget-1 {}
```

## Widget structure

Every widget except map previews uses a similar content structure: `div.col-md-x (according to size) > div.widget > div.panel > div.panel-heading + div.panel-body`. The heading and body are structured according to a few different models which are detailed below. Those models are named only for convenience; they are not designated as such in Kanka.

### Simple heading  

The simplest heading is used on list widgets such as Unmentioned entities and Recently modified entities, as well as entity previews in their most basic form. It simply consists of an `h3.panel-title` and, on entity previews, a link to the entity and an optional icon for private entities and dead characters in an `i.pull-right` that is right-floated.

### Image heading  

On entity previews that are set to use the entity’s image or header image (and where such image exists), the top structure is slightly different: `div.panel-heading.panel-heading-entity > h3.panel-title > a`. The addition of `.panel-heading-entity` is accompanied by the background image in an inline style declaration and applies additional formatting to the heading’s child elements (most notably padding on the title anchor).

### No heading

On map entity previews, `div.panel-title` is completely absent, so workarounds are required for users wanting to add a title to those widgets.

### Entity preview body (default)  

On standard entity previews, `.panel-body`’s first child div has a specific ID as well as a pair of classes that indicate its expanded/collapsed state: `div#widget-preview-body-(id).pinned-entity.preview`. When expanded, those classes change to `.pinned-entity.full`, which removes the `max-height` from `.panel-body`. This div contains all of the entity’s content, and is followed by an anchor that toggles the preview’s expansion and collapse: `a#widget-preview-switch-(id).preview-switch`.  

### Entity preview body (short)  

On entities that are short enough to need less than 200px height, `.panel-body`’s first child keeps its ID but has no class: `div#widget-preview-body-(id)`. The `.preview-switch` toggle gains the class `.hidden` which removes it from the layout (`display: none;`).  

### Entity preview body (full)

When an entity preview is set to display its full content by default, `.panel-body` has no child div nor toggle and contains only the entity’s content.

### List body (Recently modified and Unmentioned)  

These list widgets contain up to ten rows (`div.flex`), each containing `a.entity-image` for the entity image, `a.name` for the entity name and `div.blame` for the name of the last editor and the timestamp. Additionally, a link in `div.text-center > a.widget-recent-more` loads the next set of results, where applicable. Once activated, this div remains present in the DOM but the anchor is removed. The div becomes empty and therefore has an effective height of 0, which should be kept in mind if you modify it. A new div is created for each new link, until no more results can be loaded, so multiple empty divs can be present after every ten rows and potentially used as an anchor point for paging-related styling.

### Calendar body

For calendars, `.panel-body` consists of three parts. `div#widget-date-(id).current-date` is a fairly simple div that shows the current in-campaign date surrounded by `i.widget-calendar-switch` buttons that navigate forward or backward in time. `div#widget-loading-(id).text-center.hidden` holds a simple spinning animation during date changes while the new set of events is loaded in. The final `div.row` holds a slightly more complex layout with two columns that hold unordered lists of previous and upcoming events (`div.col-md-12 col-lg-6 > ul.list-unstyled` and `div.col-md-6 col-lg-12 > ul.list-unstyled` respectively).

### Map preview body

Map previews are too complex to be explored in detail here, but `.panel-body` contains a single `div#mapx` (where x is the map ID, with no separation) with several classes: `map map-dashboard leaflet-container leaflet-touch leaflet-fade-anim leaflet-grab leaflet-touch-drag leaflet-touch-zoom`, as well as some important inline styles: `width: 100%; height: 100%; position: relative; outline: currentcolor none medium;`. This means that resizing is best done directly on this element by referencing it by ID.