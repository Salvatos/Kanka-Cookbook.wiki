Advice and tips for theme creators.

## Identify your plugin CSS

A common practice in modular or collaborative coding projects is to encase parts of code within comments to clearly indicate what each section does. Since all Marketplace themes use a common stylesheet, embracing this practice makes it easier for anyone inspecting the *campaign_plugin.styles* sheet of a given campaign to identify the origins of any troublesome rule and find the right creator to contact, or the right plugin to disable. Here is a suggested format for identification:

```css
/* BEGIN <plugin name> by <creator> */
...
/* END <plugin name> by <creator> */
```

Of course, it’s always helpful to include additional comments as you see fit to explain particular sections when your plugin is particularly extensive, or if you have rules whose purpose may not be clear. This helps others troubleshoot any issues that might arise with your plugin in the future, but also helps people using it as a basis for their own work.

## Choose your id’s and classes carefully

At the time of writing, the Marketplace is a recent addition to Kanka and overlap isn’t much of a concern, but keep in mind that users can have any number of plugins installed and you can’t foretell what other plugin creators will add to the mix. To avoid conflicting rules and unintended shared names, you should endeavor to use unique names that will stand the test of time. A fairly sure-fire way to achieve this is to include your username or an abbreviation of your plugin’s name in your classes and id’s; for example, `div.bobs-handwritten-quotes` is far safer than `div.quote`.

## @import rules

It is often desirable to use custom fonts in campaign CSS and themes, and the only way to add fonts that aren't already installed on Kanka is by using [@import rules](https://www.w3schools.com/csSref/pr_import_rule.asp) to request fonts from services such as Google Fonts. However, @import rules only work when they are placed at the top of a stylesheet (comments notwithstanding).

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

This creates a problem for Marketplace themes because even if you take care to place @import rules at the top of your theme, all themes use a single stylesheet (campaign_plugin.styles). Therefore, if your theme is not the first added to that stylesheet, your @import declarations will be invalid and users will not see your intended fonts. As of Kanka v0.45, the only workaround is to ask users, in your theme description, to manually add any necessary @import rules at the top of their campaign CSS.