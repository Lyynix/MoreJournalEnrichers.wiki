# How do I reference a document?
## ID
Each document (what i mean are scenes, actors, items, journals, etc) in your Foundry world has an ID. This ID is used internally to access data.

You can access the ID by opening a documents configuration menu.\
In the topmost bar you find the name of the document. To the right of the name, there is an icon with a little grid-sphere on a book.

![Topmost Bar](https://github.com/Lyynix/MoreJournalEnrichers/assets/12870445/7ee2597a-aacb-4c6b-bfe8-f9929876b76a)

When you click the icon, Foundry alerts you that the ID has been copied to your clipboard.\
Now you can paste the ID by using Ctrl+V.

## UUID
Another way to reference a document is by its UUID. The UUID is a combination of what a document is and the documents ID. For example, a scenes UUID might be `Scene.sceneID` with the sceneID being the same ID that you can copy to clipboard [earlier](#id)

An easy way to access the UUID is, by dragging an element into you texteditor and dropping it there. Foundry then generates the `@UUID` enricher like this: `@UUID[uuid]{name of the document}`

In this case you just need to exchange the `@UUID` with the enricher you want to use.

Note, that documents stored in a compendium pack can only be referenced by their UUID

## Name
The third option that is implemented for referencing a document is by its name. This is a very easy method, because the name is just written on the right sidebar.

Note that this only works for documents not in a compendium pack. Also using the name can cause unwanted documents to be referenced, if there is more than one with the given name.
