So you’ve just installed a fancy attribute template from the Marketplace, but the plugin creator didn’t include default values, or not the ones you need. It’s bothersome to fill in every attribute every time you create an entity when you know some values never (or rarely) change. Can we fix this? Yes we can!

## Initial setup

Let’s assume you’ve already found, installed and activated your plugin from the Marketplace. Your next step will be to create your own Attribute Template (at the bottom of your campaign’s menu – not to be confused with _community_ attribute templates from the Marketplace).

![Step 0](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/4324019b-fc71-4acc-bff0-9a2fc4686212.png)

At this stage, you don’t need to give it anything but a name, but feel free to set its other options as well.

![Step 1](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/73d54fa7-af40-4a9c-9d2d-dd9f7f6bd598.png)

Once saved, click the Apply an Attribute Template button.

![Step 2](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/684c3266-e60b-4e7b-b716-560672c97811.png)

Select the community template you will be using on your entities and click Apply.

![Step 3](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/f69c3a73-2829-4c2e-98bc-dae7e44cbde4.png)

You can see that your Attribute Template now looks the same as your actual entities would with the community template applied to them. It’s time to click the Manage button and edit the default attribute values to your liking.

![Step 4](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/6d1cb257-68f1-4009-b6c6-6489a1aee41a.png)

Make sure not to change the attribute names, though! The community template will be expecting those names. What you enter here will be the defaults for all entities you apply this template to in the future, so you can leave in any existing defaults you like and erase or edit the ones you don’t. Click Save when you’re done, and the initial setup is complete!

![Step 5](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/c4dd5e79-46cf-4043-9cdf-c891b038c831.png)

## Creating entities

Now that this is in place, creating entities with our template is going to work _very slightly_ differently: when you Apply an Attribute Template, choose your own Attribute Template, and **not** the community template (_of course, if you’re creating a new entity and you have your attribute template set to automatically apply to newly created entities of this type with the Entity Type field, you don’t have to do anything at this step_).

![Step 6](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/d083f01c-6f8c-436f-b42e-02c2321018a2.png)

Since the community template added its `_layout` attribute to your template, either of them will apply the same formatting to your entities’ attributes, but your template will have _your_ default values. As you may have guessed, this means you can have several different Attribute Templates based on the same community template, for various attribute presets!

![_layout](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/486d2cde-6a30-4dd5-b7b8-0dde44edb28c.png)

_**! Warning:** I’m not sure whether this attribute changes when a plugin is updated. If it does, you might need to redo the initial setup after you update the plugin, so that your Attribute Template is tied to the correct formatting rules._

You can see the result below: "My own default name" appears at the top of the template, but the bottom has the community template’s placeholder text because I did not edit those fields. Everything in between is empty because neither I nor the community template specified those values.

![Step 7](https://kanka-user-assets.s3.eu-central-1.amazonaws.com/campaigns/19153/0186ad99-5879-4067-946b-978f75bbeef7.png)

And now of course, as usual, you can edit the attributes on each specific entity to have all the right info! :)