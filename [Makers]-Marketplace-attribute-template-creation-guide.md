This guide will introduce you to the basics of creating a Marketplace attribute template (or "character sheet" as it is broadly named nowadays). For simplicity, I will refer to them as _MATs_ or simply _templates_. It is recommended to know the basics of HTML before you look into creating a template, and a minimal understanding of what CSS is would also be beneficial. Rather than try to be a crash course in HTML and CSS, this guide focuses on the structure and functionality of MATs and dives into the more advanced capabilities offered by the Blade syntax, such as conditional operations and loops. It will be most beneficial to those who can already build simple web pages but are not familiar with programming languages.

# The basics
First, let’s review what MATs can do, especially in contrast to the [attribute templates](https://docs.kanka.io/en/latest/entities/attribute-templates.html) you can create directly on your campaign. The creation interface essentially comes in three parts; in reverse order, these are:
1. **Attributes.** Just like on your campaign, you can define a series of attribute names and types, and optionally their default values. Those will be added to any entity you apply the template to. However, unlike campaign attribute templates, you cannot apply multiple MATs to an entity, because they control how the [Attributes page](https://docs.kanka.io/en/latest/features/attributes.html) is formatted and are mutually exclusive. You can also make some attributes _hidden_, meaning they won’t show up in the Attributes tab when editing the entity, unless the user specifically asks to see them. This is great to avoid cluttering the interface if you use attributes for behind-the-scenes calculations.
1. **CSS.** Your MAT has its own dedicated stylesheet that is loaded exclusively on the Attributes page of the entities it is applied to. Otherwise, this works similarly to the stylesheets you can create in the [Theming page](https://docs.kanka.io/en/latest/features/campaigns/theming.html) of your campaign’s settings.
1. **HTML.** The contents of this field will completely replace the attribute listing that you normally see in the Attributes page. The markup you enter here will define the layout of the main content area, including which attributes are displayed in what order and how. Even more importantly, it allows a limited set of logic operations and "control structures" such as conditional statements (if, else if, else) and loops.

Before we get ahead of ourselves, let’s quickly run through some general tips and caveats for the simpler aspects of creating a MAT:
* A good thing to know as you start developing your plugin is that you can install it to your campaign while it’s still a draft. Then apply it to a test entity and your changes will automatically be synced to your campaign – just refresh the page to see the updated results.
* Note however that the default attributes will not be reset on the entity if they change in the MAT. For those changes, it’s best to delete all attributes and reapply the template.
* The Marketplace editor will warn you if your plugin contains invalid variable names and some other errors. Most errors however will be reported on the entity itself. Generally these will tell you roughly what’s wrong, and the line number that caused it, though sometimes the root cause of a crash lies earlier in the code.

## A simple example
Without going into the details of HTML and CSS, here is a simple example of how the three fields come together.

### Attributes
| Name        | Type     | Default value |
|-------------|----------|---------------|
| displayName | Standard  | Ziggy        |
| charAge | Number  | (null)        |

### HTML
```blade
<p>Welcome to <span class="display-name">{{$displayName}}</span>’s character sheet!</p>
```

### CSS
```css
.display-name {
	font-weight: bold;
	font-style: italic;
}
```

### Result
> <p>Welcome to <em><strong>Ziggy</strong></em>’s character sheet!</p>

As you can see, `charAge` isn’t displayed at all even if the entity defines its value, because it is not part of our template’s HTML. If the entity has a different value for `displayName` than the default "Ziggy", that value will be displayed instead.

# Variables
All right, so let’s start talking about the interesting stuff. First, you’ll need to know exactly how to handle variables to manipulate your attributes as needed. MATs use the [Blade](https://laravel.com/docs/7.x/blade) syntax, which is a limited and simplified layer on top of the PHP programming language. Using that syntax, Kanka provides you with one variable per attribute in your template, and they look like this: `$displayName`.

* Note that you _cannot_ create additional variables in your code for behind-the-scenes operations. If you need a variable, you must create a corresponding attribute. This is where hidden attributes can come in handy. _(This is not technically true at the time of writing, but what is intended, so I will stick to that assumption.)_

Those variables are used in three ways, or formats:
1. **Displayed as plain text:** Use this syntax: `{{ $displayName }}` to display the attribute as plain text, meaning that any HTML in the value will not be interpreted as such. Example: `<em>Not italicized</em>` will show `<em>Not italicized</em>`.
1. **Displayed as HTML:** Use this syntax: `{!! $displayName !!}` to display the attribute as formatted HTML. Example: `<em>Italicized</em>` will show _Italicized_.
1. **Used in Blade statements:** When used inside comparisons, loops, etc., the variable does not need to be wrapped in anything. Example: `@if ($displayName == "Ziggy")...`.

## Meta Variables
As stated in the [plugin helper page](https://marketplace.kanka.io/helpers/template-html), Kanka provides several variables about the environment that your MAT can use to make certain decisions when the page is rendered or show information beyond its attributes:

| Variable           | Description  | Example value |
|--------------------|--------------|---------------|
| $_locale           | The user’s current language setting for Kanka     | "en", with the same format as Kanka URLs, so you can test for an exact match with `@if($_locale == "en")` |
| $_entity_name      | The entity’s name     | "Zuper Wario" |
| $_entity_type | The _custom_ type given to the entity  | "Faction leader" – you could test it with `@if` or a `@switch` depending on how many options you support |
| $_entity_entity_type | The all lowercase type of entity (_not_ the custom Type field)     | "character" or "journal" – you could test it with `@if` or a `@switch` depending on how many options you support |
| $_tags             | An array of all tags on the entity, with slugs as keys and the full names as values     | `['auburncrown' => 'Auburn Crown', 'accentedtagname' => 'Accënted Täg Nàme']`, so if you know what tag name to expect, you can test it with `@isset($_tags['mytag'])` |
| $_abilities     | An array of the entity’s attached Abilities and their data     | The array’s properties are described in the [plugin helper page](https://marketplace.kanka.io/helpers/template-html#abilities); see [@foreach – Abilities](#abilities) for an example |
|**For characters only**:|||
| $_character_title      | The character’s title     | "Queen of Blades" |
| $_character_age        | The character’s age       | "25", as a string (not a number!) |
| $_character_gender     | The character’s gender    | "Female" |
| $_character_pronouns   | The character’s pronouns  | "She/Her" |
| $_character_traits     | An array of the character’s traits     | `['Vice' => 'Greed', 'Virtue' => 'Courage']` |
| $_character_appearances| An array of the character’s appearance entries     | `['Eyes' => 'Grey', 'Height' => '1 meter and 32 inches']` |

Tags in particular could be very useful as configuration options to style your sheet differently if the entity belongs to a certain category, hide or add entire sections that are marked as relevant or not, or even display completely different templates using a single plugin based on tags.

Note that many of these fields are optional and may return a `null` value, so it is safer to test them with `@isset` or `@empty` before doing anything else with them. See [Testing variables](#testing-variables) and what happens when using `@if` on a missing attribute (and in this case, a null variable).

# Working with Blade
Here are a few more general tips regarding Blade syntax:

* You can write comments in the HTML field that will not show up on the final page, to help you remember what everything does if you come back to edit your MAT months later. The Blade syntax for comments is `{{-- For my eyes only --}}`. HTML comments `<!-- like this -->` will not be saved when you submit the form.
* If you have experience with programming languages but not templating engines, keep in mind that you don’t need functions like `echo()` or `print()` to display HTML. Rather, everything that isn’t part of a Blade statement is meant to be printed. HTML is the default, and programming logic the exception.
* Spaces aren’t necessary when displaying variables (i.e. `{{$displayName}}` will work as well as `{{ $displayName }}`), but are necessary before @ statements. For example, `@if(1 == 1)Show this@endif` will fail but `@if(1 == 1)Show this @endif` will work.

And now, let’s dive into the various statements available to us.

## Testing variables
Since your MAT will be used by other people and they can edit their entities’ attributes anytime, one important thing you will need to do is ensure the validity of not only attribute values, but the attributes themselves. As developers say, _never trust user input_. What happens if the attribute has been deleted or changed to the wrong type? What if it’s present but empty, and you need its value to proceed? What if it’s there but doesn’t match one of the values you were expecting? Since you’re not building an actual application that could delete or corrupt anyone’s data, you don’t have to be super diligent about this, but this section explains the problems you can expect and ways to mitigate them.

Below, I will show three ways to test variables and the results they give in different scenarios. To represent these scenarios, we will use the following variables/attribute values:
* `$Set` is a standard, numeric or multiline attribute with a value set.
* `$Empty` is an attribute with no value set. The program knows it _exists_, but it does not currently have a value.
* `$Missing` is an attribute that doesn’t exist at all on the entity. Perhaps it was deleted or renamed by a user, or there is a typo in your code, or you simply forgot to create it. [Meta variables](#meta-variables) based on optional fields, like a character’s age, may also fall under this category.
* `$Checkbox` is a checkbox attribute, which can be on or off.
* `$SectionName` is a section attribute, and exists without an associated value.
* `$Array` is a collection of variables, such as the Kanka-provided `$_tags`, `$_abilities`, `$_character_traits` and `$_character_appearances`. Those cannot be displayed directly with the `{{ $Array }}` syntax because they are only containers for other values, so you will often want to test them first, then use them in a [@foreach loop](#foreach-continue-endforeach). Note that only Character entities have traits and appearances. On other entity types, `$_character_traits` and `$_character_appearances` will behave like `$Missing`.

Feel free to recreate those attributes in a test entity to reproduce or adapt the examples that follow and see for yourself.

Each method has three possible outcomes:
* **true** (the condition is considered positive and executes the associated code);
* **false** (the condition is considered negative and the associated code is ignored, skipping to the @else clause if any);
* **invalid** (the condition fails to execute and triggers an error).

The following table summarizes the results detailed in the next paragraphs:
| Test   | $Set  | $Empty | $Missing    | $Checkbox (on) | $Checkbox (off) | $SectionName | $Array (empty) | $Array (with values) |
|--------|-------|--------|-------------|----------------|-----------------|--------------|----------------|----------------------|
| @isset | true  | true   | false       | true           | true            | true         | true           | true                 |
| @empty | false | true   | true        | false          | true            | true         | true           | false                |
| @if    | true* | false  | **invalid** | true           | false           | false        | false          | true                 |

### @isset
One of the most reliable tests, @isset will tell you if an attribute exists, and will not throw an error otherwise, but doesn’t care whether it has a value. It returns `true` for `$Set`, `$Empty` and `$SectionName`, and `false` for `$Missing`. It also returns `true` for `$Checkbox` regardless of whether it is ticked. So it’s a good choice if you only want to know whether the attribute _exists_ on the entity.
```blade
@isset($Empty) isset is true for $Empty @else but false for $Missing @endisset
```

On the other hand, it’s useless to test for the presence of tags and character traits or appearances since those arrays exist even when no tags, traits or appearances have been set. Of course, you can test a specific variable inside an array if you know what name to expect, for example:
```blade
@isset($_tags['keyword']) expected tag has been found @else expected tag is missing @endisset
```

### @empty
@empty takes a nearly opposite approach and will give a positive result when an attribute has no value, including if it’s completely absent. It returns `true` for `$Missing`, `$Empty` and `$SectionName` (which has no value), and `false` for `$Set`. It also returns `true` for `$Checkbox` if unticked, or `false` if ticked. Useful when you want to do something when a value is not set, for example display a notice to the user. However, it doesn’t distinguish missing attributes from merely empty values.
```blade
@empty($Missing) empty is true for $Missing @else but false for $Set @endempty
```

It’s also the safest approach when dealing with arrays like `$_character_traits` and `$_character_appearances`, since it won’t cause errors if the array doesn’t exist at all, which can happen if your template is used on entities other than Characters.
```blade
@empty($_character_traits) either there are no traits or this isn’t even a Character entity
@else values exist, you can go ahead and use them in a "foreach"
@endempty
```

### @if
@if can also be used to test variables without its typical "equal to / greater than / lower than" comparison operators, but works a little more implicitly. It only returns `true` for `$Set` and a ticked `$Checkbox`, and `false` for `$Empty`, `$SectionName` (which has no value), and an unticked `$Checkbox`. That makes it more or less the opposite of @empty, meaning you can use it to do something when a value is present.
```blade
@if($Empty)
	{{-- @if is false for $Empty so this is not executed --}}
@else
	but we can execute this instead
@endif
```
**However**, you’ll run into problems with @if when the attribute does not exist: `Error: Undefined variable $Missing` will crash your template altogether. Therefore, if you want to perform an action only if an attribute has a value, the safest approach is to use either of @isset or @empty before @if:
```blade
{{-- @isset is false for $Missing so everything within is ignored, and the @if below will not be executed nor throw an error --}}
@isset($Missing)
	@if($Missing)
		this is displayed if the attribute exists and has a value
	@else
		this is displayed if the attribute exists but has no value
	@endif
@endisset
```
The same can also happen if you are testing for character traits or appearances and the entity is not a Character. If you are checking a specific tag, trait or appearance name, you will instead see `Error: Undefined array key "name"`, and you could mitigate that with:
```blade
@empty($_character_appearances['Eye Color'])
	{{-- do nothing if the appearance is missing or empty --}}
@else
	this is displayed if the appearance exists AND has a value (equivalent to Set)
	{{-- now @if can safely be used --}}
	@if($_character_appearances['Eye Color'] == "Green")
		Green eyes!
	@endif
@endempty
```

Another quirk can become apparent when using @if to test number attributes. Without going into too much detail, it doesn’t actually check the *existence* of a value, but rather whether an expression is "truthy" or "falsy". In an attribute, `0` is a perfectly reasonable value, but it’s considered falsy in Blade (think of it as 0 = off, 1+ = on). So if you ask `@if(0) A @else B @endif` (or the equivalent with a variable whose value is 0), you will get `B`. For this reason, @empty may be a better choice when dealing when numbers.

### Bonus round: default values using the ternary operator
There is also another trick you can use when you want to revert to a default value when an attribute is empty. Say you have a `ChallengeLevel` attribute with only five possible values ranging from Trivial to Impossible, and you want Trivial to be the default when a user doesn’t specify. The following syntax basically means "Show the value of `$ChallengeLevel` if it’s set, or 'Trivial' if it’s not":
```blade
{{$ChallengeLevel ?: "Trivial"}}
```
In many cases, this is way faster than testing each attribute and running different code blocks based on their status. It’s especially convenient if you want to use attributes in calculations and want to avoid running into errors due to missing values, as it lets you define a safety net without a bunch of wordy conditions. For example, the following calculates a Perception score with a default of 0 for each possible bonus involved, all on a single line:
```blade
@if ($Perception = ($WisMod ?: 0) + ($PerceptionProficiency ?: 0) + ($PerceptionItemBonus ?: 0)) @endif
{{-- Display the result outside of @if, because a total of 0 would be falsy and not execute the content of the block --}}
Total Perception is: {{$Perception}}
```
Note however that it will still generate an error when attributes are missing altogether, so you may want to test them with @isset first.

## Comparisons, conditions and loops
Now that we know how to ensure that our attributes are set as expected, let’s continue with a detailed look at our various options for conditional logic and loops. We’ve already seen a bit of @if in action, which is likely the statement you will use the most. In addition to just testing if a variable is "true", @if is frequently used to compare a variable’s value with the ones we expect, using the operators that follow. However, these are not specific to @if and you will also see them in various examples below.

### Comparison operators
* `$var == "text"`: true if the value matches "text" exactly. Note that text strings require quotation marks (single or double).
* `$var != "text"`: true if the value does not match "text" exactly.
* `$var == 5`: true if the value is 5. Note that numbers do not use quotation marks. `"5"` is not equal to `5`.
* `$var < 5`: true if the value is lower than 5.
* `$var > 5`: true if the value is greater than 5.
* `$var <= 5`: true if the value is 5 or less.
* `$var >= 5`: true if the value is 5 or more.
* `$var == false` or `!$var`: true if the value is empty but the attribute exists. This lets you test for a missing value, similarly to @empty, but will still throw an error if the attribute simply does not exist. Note that as discussed above, `0` in a number attribute is falsy, so `@if(!$var) Not set @endif` will return `Not set` when the attribute `var` is in fact explicitly set to 0.

What’s more, you can combine comparisons with `AND` and `OR` (or respectively `&&` and `||` if you prefer), as well as group them with parentheses:
* `@if ($a > $b AND $b > $c)`, or `@if ($a > $b && $b > $c)`, will only be true if both conditions are met;
* `@if ($a > $b OR $b > $c)`, or `@if ($a > $b || $b > $c)`, will be true if **either** condition is met, _or both_;
* `@if (($a > $b OR $b > $c) && ($d > $c || $c > $e))`, will be true if **either** condition is met in **both** groups of comparisons delimited by parentheses.

All of those options give you vast possibilities to style things based on their value, hide or show entire sections depending on whether certain attributes are present, etc.

### @if, @elseif, @else, @endif
When it comes to @if specifically, you can make a simple, one-off check:
```blade
@if($var == "This is it")
	This is the only outcome I care about; nothing happens for any other value
@endif
```

You can respond to two possibilities of a binary state with @else:
```blade
@if($Checkbox)
	Do something if ticked
@else
	Or something else if not
@endif
```

And you can handle an arbitrary number of possible values with @elseif:
```blade
@if($class == "Mage")
	Do something for Mages
@elseif($class == "Accountant")
	Do something for Accountants
@else
	Do something for everyone else
@endif
```

### @switch, @case, @break, @default, @endswitch
@switch is essentially the same as a series of @if and @elseif written differently. But where @if can test a whole bunch of comparisons at once, @switch tests the value of a single variable (as with `==`) and does something based on what it matches:
```blade
@switch($class)
	@case("Mage")
		Do something for Mages
		@break
	@case("Accountant")
		Do something for Accountants
		@break
	@default
		Do something for everyone else
@endswitch
```
* If a case is matched, the associated code will be executed. If that block ends with `@break`, the rest of the switch will be ignored. But if there is no `@break`, every subsequent case will **also** be executed (until a `@break` happens, at least)!
* If no case is matched, the optional `@default` block will be executed, if provided.
* You can write several empty cases in a row to give them a shared block to execute:
```blade
@switch($level)
	@case(1)
	@case(2)
	@case(3)
		Do something for level 1-3
		@break
	@case(4)
	@case(5)
	@case(6)
		Do something for level 4-6
		@break
@endswitch
```

### @for, @continue, @endfor
**Warning:** The `@for (` syntax with a space is broken at the time of writing and does not produce a helpful error message. Instead, use `@for(` without a space.

@for produces a loop, which means it repeats a set of operations a certain number of times – typically, incrementing a variable to track your progress and determine when to stop. It takes three arguments:
1. An expression to execute _before_ starting the loop;
1. A condition that determines whether the current iteration should cause the _included code_’s execution (if not, the loop ends).
1. An expression to execute _after_ each iteration.

Thus, a typical @for loop looks like this:
```blade
@for($i = 0; $i < 10; $i++)
    The current value is {{ $i }}.<br>
@endfor
```
Here, an "iterator" (`$i`) is created to keep track of how many times the loop has executed, starting at zero times. `$i < 10` means it runs until `$i` reaches a value of 9, inclusively (when `$i` is *not under 10*, the loop stops). And `$i++` increments the value of our tracker by 1 after each iteration. Therefore, the text will be displayed 10 times with an increasing number from 0 to 9. The last iteration will see that `$i` is not lower than 10 and end the loop.

For MATs, @for has very limited uses since we don’t have access to advanced functions to manipulate arrays of variables and determine when to stop processing. But for the sake of giving an example, suppose you had an attribute named `RowsToShow` and you wanted to use that to determine how many empty lines to provide for note-taking in a template meant for printing, you could then do:
```blade
@for($i = 0; $i < $RowsToShow; $i++)
    ___________________________________<br />
@endfor
```

Another possible use is if you have attributes with similar names, for example an organization with a fixed number of members specified in attributes `Member1`, `Member2` and so on. You could then use *concatenation* in the variable names to run the same logic on all attributes instead of targeting each one’s name specifically:
```blade
@for($i = 1; $i <= 5; $i++)
    {{ ${"Member".$i} }}<br />
@endfor
```
Here, the `${}` syntax allows us to combine multiple elements into a single variable name. In this case, we have a string `"Member"` concatenated using the `.` operator with a variable `$i`, resulting in *Member1* through *Member5* as the loop progresses.

For a more complex example: say you wanted to highlight a character’s current level in a list, but also the ones immediately before and after, based on a `Level` attribute. You could print all 20 levels in one @for loop, with an @if condition to give a different CSS class (either "special" or "normal") to the desired levels:
```blade
@for($i = 1; $i <= 20; $i++)
    <span class="
    @if ($i > $Level -2 && $i < $Level + 2) special
    @else normal
    @endif
    ">Level {{$i}}</span><br />
@endfor
```

Lastly, you can use the @continue statement, which lets you tell a loop to not do anything on the current iteration, but continue to cycle through. So if we wanted to handle a list kind of like above, but instead show everything _except_ the value of an attribute like `Path`, it could look like this:
```blade
<h3>Paths you didn’t take:</h3>
@for($i = 1; $i <= 5; $i++)
	@if ($Path == $i)
		{{-- When $Path matches our current iteration, --}}
		{{-- everything after @continue is ignored and the loop proceeds to the next iteration --}}
		@continue
	@endif
	<a href...>Click here to see what you are missing out on in Path {{$i}}</a><br />
@endfor
```

### @foreach, @continue, @endforeach
@foreach was implemented with Kanka 1.37 and makes it easier to loop through discrete sets of attributes than with @for. Instead of relying on a single incrementing variable, @foreach iterates over arrays – in other words, it takes a collection of variables and does something _for each of them_, stopping when there are no more variables to process. Currently, you can use it with the meta variables `$_tags`, `$_abilities` (or its child array `$_abilities['tags']`), `$_character_traits` and `$_character_appearances` – or with `$attributes` to go over every attribute.

#### Character traits
Let’s try a simple example and say we want to display all of the character’s traits in our character sheet. We don’t know their names, nor even how many there are, so @foreach is exactly the tool for this job.

Note that @foreach will not fail or throw errors if the array is empty (for example, if a character has no traits). It will simply execute 0 times. However, since traits and appearances only exist on Character entities, it can be prudent to test those two with @isset first if you suspect your template could be used on other entity types, since it _will_ throw an error if the array is missing entirely.
```blade
@isset ($_character_traits)
    @foreach ($_character_traits as $trait => $value)
        @if ($value == "")
            @continue
        @endif
        <p>{{ $loop -> iteration }}. The character’s {{ $trait }} is {{ $value }}.</p>
    @endforeach
@endisset
```
So the way this works, if you look at the parentheses, is that you first state which array you are working with, then define the variable names by which you want to refer to each pair of key-value. It’s good practice to pick names that make it clear what information you are working with, but I could have used anything instead of "trait" and "value".

And just like with @for, we can use the @continue directive to skip undesirable items. Here, we want to omit traits that have no value but weren’t deleted from the entity. The rest of the code block is only executed if that condition is not met, listing all traits that *do* have a value.

#### Abilities
Since `$_abilities` contains both strings and arrays, and some may be null, iterating through it is a little trickier. The following example shows how to set up a convenient loop and display the most useful info, so you can just copy the parts you need.

```blade
@foreach($_abilities as $ability)
	{{-- Set up a more convenient array name --}}
	@if($ability = $_abilities[$loop->index]) @endif

	{{-- Ability name (and type) --}}
	<h4>{{ $ability["name"] }} @isset($ability["type"]) ({{ $ability["type"] }}) @endisset</h4>

	{{-- Link to Ability; use {!! !!} to parse HTML --}}
	{!! $ability["link"] !!} 

	{{-- Parent Ability --}}
	@isset($ability["parent"]) has a parent Ability named <b>{{ $ability["parent"]["name"] }}</b>. 
	@else has no parent Ability. 
	@endisset

	{{-- Ability tags --}}
	@if($ability["tags"]) It has the following tags: <i>
		{{-- This array only has names, not key-value pairs, so we only need "as $tag" --}}
		@foreach($ability["tags"] as $tag)
			{{-- We’ll add a period at the end, or a comma in between tags --}}
			@if($loop->last){{ $tag }}.
			@else{{ $tag }}, 
			@endif
		@endforeach </i><br>
	@else It has no tags.<br>
	@endif

	{{-- Ability charges --}}
	Charges: 
	{{-- Used charges can be null, but we want them to default to 0 if max charges are set, so we use "?: 0" --}}
	@isset($ability["charges"]) {{ $ability["used_charges"] ?: 0 }} used out of {{ $ability["charges"] }}.<br>
	@else N/A.<br>
	@endisset

	{{-- Ability entry and image; use {!! !!} to parse HTML --}}
	Description:<br>
	{!! $ability["entry"] !!}<br>
	{!! $ability["thumb"] !!}
@endforeach
```

#### Bonus lap: the $loop variable
Inside @foreach loops, Blade provides a handy [$loop variable](https://laravel.com/docs/9.x/blade#the-loop-variable) that gives you access to various information about the overall loop and the current iteration, such as how many items are in the array, whether this is the first or last iteration, or an odd- or even-numbered iteration, etc. This can be very useful for lists or table rows with alternating styles, or cases where you need different logic at the start or end of a section, and the Blade documentation linked above describes each available property.

In the first example above, we used `{{ $loop -> iteration }}` to preface each character trait with an index number. The spaces surrounding the arrow are necessary when outputting a property because of Kanka’s checks on variable names (hyphens are not allowed in variable names), but not necessary in statements like `@if ($loop->first)`.

In the second example, we used `$loop->last` to determine whether to add a comma or a period after each tag. We also used `$ability = $abilities[$loop->index]` to make `$ability` a shorthand for "the current ability’s sub-properties". This is because the `$_abilities` array is structured as follows:
* $_abilities
   * 0
       * name
       * etc.
   * 1
       * name
       * etc.

If you only loop through the first level with `@foreach($_abilities as $ability)`, `$ability` will equal 0, 1, etc. What you want is `$ability[0]["name"]` and such, and the loop index matches that array index on every iteration. By reassigning it to `$ability` on each iteration, we’re simply making it more convenient for us to refer to those properties as just `$ability["name"]` in the rest of our code.

# Troubleshooting, tips and things of note
## Attributes
* Pay attention to the naming limitations listed on the [MAT helper page](https://marketplace.kanka.io/helpers/template-html) to avoid errors, especially when it comes to special characters, spaces and capital letters. That page also explains how to deal with numeric attributes with limited ranges of accepted values and the live editing feature, which are themselves explained in the [attribute documentation](https://docs.kanka.io/en/latest/features/attributes.html), so I won’t go over those in this guide.
* One thing the helper page actually gets partly wrong is spaces in attribute names. You _can_ use them just fine in the attributes themselves, as long as you omit them in Blade code. So for example, you would refer to `Attribute one` as `$Attributeone`. So you can have more human-readable attribute names in your templates!
* Similarly, hyphens in attribute names won’t cause issues if you only use them as part of live attributes, e.g. `@liveAttribute('Attribute-One')`. However, `$Attribute-One` is indeed an invalid variable name in PHP.

## CSS
* I recommend wrapping your template in a container with a unique ID or class and prefacing every CSS declaration with that ID/class to avoid conflicts with other Marketplace themes or campaign CSS. For example, use `#my-awesome-template table {}` rather than just `table {}`. Even though you don’t have to worry about affecting tables outside the Attributes page because your MAT’s stylesheet is not loaded elsewhere, those other stylesheets could mess with _your_ design.
* As usual, to import fonts from services like Google Fonts, your `@import` rules need to be at the top of the stylesheet. Since every character sheet has a dedicated stylesheet, you don’t have to worry about conflicts with other themes or templates; just make sure to put them at the top of the CSS field.
* Kanka dynamically injects custom properties for each attribute at the bottom of the stylesheet when serving an Attributes page (for example, if you have an attribute named `clan_color`, it will inject `:root { --attribute-clan-color: value;}` with the value set on the specific entity). You can leverage this to let a user customize their character sheet’s aesthetics with parameters such as colors or background image sources, though I recommend also specifying a [fallback value](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties#custom_property_fallback_values). In particular, note that you cannot use a syntax like `background: url(var(--attribute-image));` — var() cannot be parsed inside url(), so the attribute value must correspond to the entire CSS property (`url(http...)`).

## HTML & Blade
* MATs are subjected to the same HTML and CSS filters as the rest of Kanka. If you try to include tags or properties that are not allowed, they will be automatically removed without any sort of notice and likely break your output. You can find the current whitelists on Kanka’s Github [here](https://github.com/owlchester/kanka/blob/develop/config/purify.php).
* In addition, there is a filter for the Blade syntax, and if it finds something it doesn’t like, it will rip it out without warning. So **make a backup of your code every time you’re about to save** to avoid losing large chunks of it without recourse (and to help you track down what exactly got ripped out so you can try to fix it).
* Any attributes that you don’t specifically output in the HTML field will not appear at all on Attributes pages. This is intentional, so that you can use attributes purely for calculations without displaying them. If you don’t see an attribute you think should be there, you probably misspelled its name, or something in your HTML or CSS is hiding it from view.

> **_Why does my attribute’s value show HTML tags instead of rendering them?_**

If you display a Multiline attribute, remember to use this syntax: `{!! $attribute !!}` to render HTML formatting. With the regular brackets-only syntax, even line breaks in the text field will be turned into plain-text HTML tags.

> **_Why does my list keep getting messed up in @for or @foreach blocks?_**

This one is caused by the HTML filter, which doesn’t really understand the interaction between HTML and Blade code. If you try to open a list (UL or OL), then make a loop inside it to display each element as a list item (LI), then close the list after the loop, the HTML filter thinks some tags are where they don’t belong and tries to fix them but just makes a mess.

Starting with v1.42, Kanka provides a few variables out of the box so we can circumvent this by outputting variables instead of HTML tags, thus preventing the filter from intervening. Basically, wherever you would normally put a list-related HTML tag, you can use the corresponding variable instead: `$openOL, $closeOL, $openUL, $closeUL, $openLI, $closeLI`, making sure to use the `{!! !!}` syntax to parse HTML. For example:
```blade
{{-- List all attribute names and values --}}
{!!$openOL!!}
@foreach($attributes as $att => $value)
	{!!$openLI!!}{{ $att }} is {{ $value }}.{!!$closeLI!!}
@endforeach
{!!$closeOL!!}
```

> **_Why do my live attributes show their code like `@liveAttribute("Origin")` instead of rendering their value?_**

Only single quotes `'` are accepted with the `@liveAttribute()` method.

## See also
* [This guide](https://github.com/Salvatos/Kanka-Cookbook/wiki/%5BCSS%5D-Adapting-layout-to-context) about using different layouts based on a container’s width, useful to account for cases where your sheet is displayed in a dashboard widget or to set breakpoints for your various layouts using more specific measurements than total window size.
* My [guide to localizing character sheets](https://github.com/Salvatos/Kanka-Cookbook/wiki/%5BMakers%5D-Localizing-character-sheets) using either the official `@i18n()` method or my custom approach.

# Conclusion
And that’s about all I have for now! If you have any questions, feel free to ask me on Discord or open an Issue here on Github.

A lot of time and effort went into creating this guide. If it helped you, please consider supporting my work with a tip on my Ko-fi page =) I am also sometimes available for [commissions](https://kanka.io/en-US/campaign/132686) to help directly with your templates or CSS.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K6BVTF4)