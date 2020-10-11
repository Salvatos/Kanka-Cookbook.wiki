A collection of known limitations, quirks and workarounds for the Summernote editor.

# Bugs

* If you save your entry while in Code View, your changes made there will not be saved. You need to return to WYSIWYG View for the changes to be saved.

# Quirks

## Tables
* Summernote does not allow setting vertical headers directly, or defining specific cells as headers (`th`). You will need to go into Code View and replace the intended `td` tags manually.

## HTML tags
* HTML tags can be written in plain text in the WYSIWYG editor and will be saved and displayed correctly initially. However, the next time you edit your entry, the editor will try to render your code as part of its normal process and you may lose sight of certain elements, or it may try to complete them for you. Unfortunately, even the Code (`pre` or `code`) format does not prevent this behavior, nor does using HTML entities to "obscure" the tags (unless you do so in Code View). The only workarounds, currently, are therefore to copy and re-enter all code snippets in the WYSIWYG editor every time you edit the entry, or type your code using HTML entities such as `&lt;` in Code View.