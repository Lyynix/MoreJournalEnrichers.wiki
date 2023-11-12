# Journal
## Variable
### Enricher
`@Var[key]`\
`@Replace[key]`

### Image

### Usage
You can use the `@Var` enricher, to insert text automatically. Use the button in the header with the "`</>`" icon to open the "Edit Variables" Dialog.

There you can add new Variables by setting a key and a value. In the Dropdown menu, you can find all previously set keys. If you select a key, you can edit its value or delete the variable completely.

Variables are stored in a world context. You cannot use a variable in different worlds without adding it in both seperately.

## Page
### Enricher
`@Page[pageID]`\
`@Page[pageID](journalID)`

### Image

### Usage
The `@Page` enricher can be used to insert the content of a page directly into another page. The `pageID` can ether be the name or the ID of the page you want to insert.

When using the name to insert a page, make sure that there is only one page with that name in your world. 

You can avoid confilcts, by further specifying the journal, your page is from. This can be done by adding `(journalID)` with the `journalID` being the Name, ID or UUID of the journal.

## ToC
### Enricher
``@ToC``\
``@ToC[journalID]``\
``@ToC(size)``\
``@ToC[journalID](size)``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/aba77451-46ab-48f5-a0b3-7cd914adc0d6)

### Usage
Using the ``@ToC`` adds the journal pages as a table of contents with linked headers. The Level of the journal page is translated into size and indentation of the table of contents links.

``@Toc[journalID]`` essentially does the same, but references another journals pages.

Adding a size in `()` changes the font size of the entries procedurally in five steps:\
`big`, `bigger`, `medium`, `smaller`, `small`


## Ordered ToC
### Enricher
``@OrderedToC``\
``@OrderedToC[journalID]``\
``@OrderedToC(size)``\
``@OrderedToC[journalID](size)``

### Image
![image](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/adbf10ba-e5e0-4966-808a-caeb26245248)

### Usage
Using the ``Ordered@ToC`` adds the journal pages as a table of contents with linked headers. The Level of the journal page is translated into size and indentation of the table of contents links.

``@OrderedToc[journalID]`` essentially does the same, but references another journals pages.

Adding a size in `()` changes the font size of the entries procedurally in five steps:\
`big`, `bigger`, `medium`, `smaller`, `small`
