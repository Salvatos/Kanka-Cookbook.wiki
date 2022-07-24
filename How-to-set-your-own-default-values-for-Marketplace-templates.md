So you’ve just installed a fancy character sheet from the Marketplace, but the plugin creator didn’t include default values, or not the ones you need. It’s bothersome to fill in every attribute every time you create an entity when you know some values never (or rarely) change. Can we fix this? Yes we can!

## Initial setup

Let’s assume you’ve already found, installed and activated your plugin from the Marketplace. Your next step will be to create your own Attribute Template (at the bottom of your campaign’s menu).

![Step 0](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/4324019b-fc71-4acc-bff0-9a2fc4686212.png)

At this stage, you don’t need to give it anything but a name, but feel free to set its other options as well.

![Step 1](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/73d54fa7-af40-4a9c-9d2d-dd9f7f6bd598.png)

Once saved, click the Apply an Attribute Template button in the top right.

![Step 2](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/10bcb154-d278-4e20-9d2c-69bbe8cc8385.png)

Select the character sheet (here referred to as Marketplace Template) you will be using on your entities and click Apply.

![Step 3](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/2534a15a-cb0b-4e92-81dc-5d62f4571576.png)

You can see that your Attribute Template now looks the same as your actual entities would with the character sheet applied to them. It’s time to click the Manage button and edit the default attribute values to your liking.

![Step 4](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/10bcb154-d278-4e20-9d2c-69bbe8cc8385.png)

Make sure not to change the attribute names, though! The Marketplace Template will be expecting those names. What you enter here will be the defaults for all entities you apply your Attribute Template to in the future, so you can leave in any existing defaults you like from the plugin, and erase or edit the ones you don’t. Click Save when you’re done, and the initial setup is complete!

![Step 5](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/c4dd5e79-46cf-4043-9cdf-c891b038c831.png)

## Creating entities

Now that this is in place, creating entities with our template is going to work _very slightly_ differently: when you Apply an Attribute Template, choose your own Attribute Template, and **not** the Marketplace Template. (_Of course, if you’re creating a new entity and you have your attribute template set to automatically apply to newly created entities of this type via the Entity Type option, you don’t have to do anything at this step._)

![Step 6](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/b32d2852-5cfd-46c6-992d-b5c69c09a4df.png)

Since the Marketplace Template added its `_layout` attribute to your template, either of them will apply the same formatting to your entities’ attributes, but your template will have _your_ default values. As you may have guessed, this means you can have several different Attribute Templates based on the same Marketplace Template, for various attribute presets!

![_layout](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/486d2cde-6a30-4dd5-b7b8-0dde44edb28c.png)

<!-- _**! Warning:** I’m not sure whether this attribute changes when a plugin is updated. If it does, you might need to redo the initial setup after you update the plugin, so that your Attribute Template is tied to the correct formatting rules._ -->

You can see the result below: "My own default name/type" appear at the top of the template, but the bottom has the Marketplace Template’s placeholder text because I did not edit those fields. Everything in between is empty because neither I nor the Marketplace Template specified those values.

![Step 7](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/0186ad99-5879-4067-946b-978f75bbeef7.png)

And now of course, as usual, you can edit the attributes on each specific entity to have all the right info! :)


***

If this guide helped you, a tip goes a long way to keep me making more of this kind of content :) I am also sometimes available for commissions to help directly with your templates or CSS. You can find me on Ko-fi:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6BVTF4)