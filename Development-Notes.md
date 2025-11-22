# 10/23 - Project start #

## Notes ##

* Created basic UI mockup before class
<img width="400" height="225" alt="NotesAppMockup drawio" src="https://github.com/user-attachments/assets/8dc2f8ac-7701-490d-9791-2e18cfc34bdd" />

* Created git repo and basic file setup
* Attempted to get localStorage working. I did succeed. I had a problem where I was accessing the textContent of the textArea rather than its value. This meant that when I tried to edit the text it wouldn't save because **typing in a textArea changes the value rather than the textContent**.
* **I need to ensure I'm creating project branches for each feature rather than doing everything in main like I always do**

## To Do ##

* Get the basic layout of the page completed.
* Begin building the note data structures.
* Being working on a proper rich text editor.

***

# 10/24 - WYSIWYG Editor Work #

## Notes ##

### Working on saving and basic setup

* The [mozilla WYSIWYG editor](https://www-archive.mozilla.org/editor/midasdemo/) uses the deprecated execCommand function. execCommand is incredibly useful as it essentially allows for a rich text editor out of the box. This means I'll probably have to recreate all of that functionality from scratch. [This stackoverflow thread discussing WYSIWYG editors](https://stackoverflow.com/questions/60581285/execcommand-is-now-obsolete-whats-the-alternative) should prove useful.
* It will be best to start with basic functionality. I'll attempt to add a bold button.
* I immediately learned that **basic keyboard shortcuts like bold, underline, italics, and copy paste are all implemented out of the box in the iframe designmode.** The trouble will be in making buttons to do that.
* I expect to interact quite a bit with the [selection interface](https://w3c.github.io/selection-api/)
* The [editor spec in the HTML docs](https://html.spec.whatwg.org/multipage/interaction.html#dom-document-designmode-dev) will also be needed.
* Saving is going to get me in a great deal of trouble. The DOM can't easily be serialized to JSON so I'll have to write a custom converter that traverses the dom object and builds a JSON object from it.
* There's a method for stringifying DOM objects laid out in [this stackoverflow thread](https://stackoverflow.com/questions/46880822/how-to-json-stringify-a-dom-element)
* **UPDATE: I got it working by grabbing the outerhtml from the document body as described in one of the thread responses above and turning that into JSON.** The html document can be written to using a string so as soon as we retrieve the string from localStorage we can write it to the document as laid out in [this stackoverflow thread](https://stackoverflow.com/questions/10418644/how-do-i-create-an-iframe-element-and-set-the-html-of-it-dynamically)
* I need to learn how modules work.

### Working on the bold button

* I'll need to work with the selection object and ranges. 
* So far I've determined that calling `win.getSelection()` returns [a selection object](https://developer.mozilla.org/en-US/docs/Web/API/Selection). This contains a handful of values that I'll need to work with like ranges and the html nodes that are selected. I can also call `toString()` on the selection object to get the plaintext content.
* So it _mostly_ works. I can press the bold button on a completely unbolded string of text and it will turn bold. Because of the complex nature of where the start of the range is, where the end of the range is, whether or not it starts in a bold node or not, and a billion other things the behavior is funky.
* I need to fully classify the behavior or make a condition chart to understand how to deal with everything.
* Unbolding an already bold section of text is a whole other thing. I need to first figure out if there are any bold nodes in the selection when the button is pressed and then remove all of them.
* Bolding and unbolding also splits the text nodes into smaller nodes. I need a function to normalize them back into larger nodes.

# 10/30 - Thursday Class

## Recursion Plan 

* Iterate recursively with Node.nextSibling and Node.firstChild (probably cleaner) or childNodes and loops.
* Push all bold and text nodes into a stack/array.
* Handle the start and end containers separately.
* Check to see if the array contains all bold or not.
* Reconnect broken text nodes when unbolding.
* Attempt to modify only the nodes in the stack/array.
* Create new nodes and replace the previous ones instead of wrapping.
Adjust range start and stop points to include the new bold nodes.

## Notes

* I got the iterative bolding working, but not well. I need to take another step back and reevaluate.
* Because I need to get more done, I'll make a new branch to start making actual progress this week.

# 11/3 - Starting tagging and file system work

## Notes

* The goal for today will be to get a basic file system working. Perhaps with tags.
* I'll need to write the following features/functions
    - The note object
        * The note object should act as a node in the note tree.
        * It should store the node above it, and an array of pointers to its children.
        * It should also store a name, creation date, and the note's content.
    - A new note button
        * The new note button should create a new blank note object and populate the editor with it.
    - A delete button
        * The delete button should delete the current note in the editor.
    - A file list
        * The file list should display the notes currently in the tree and allow a user to select one.
* It looks like I'll need to learn about [inheritance, prototypes, and classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain) in JS.
* I also need to read [the explanation of how and when to use classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes)
* [Rest parameters!](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) 
* I got a crude file tree working. The file navigation is poor. I need to find a better way to populate it. It might be better to recursively search the tree to build an array of all of its elements and then operate on that array rather than doing everything recursively. 
* I'm quite tired. Better solutions will surely present themselves tomorrow.

# 11/4 - I feel good this morning.

## Notes (Before dinner)

* I spent an hour polishing up the file system and making sure everything works properly. As of noon today I've worked on:
    - Making the file system visibly select the current note
    - Finishing the delete button. It now searches the note tree and removes the specified note by splicing it out of its parent's children array
    - Figured out autosaving. We create a MutationObserver and set its target as the iframe's document. When the content of the document changes, it saves the note. 
    - We autosave changes to the document title as well by checking for input in the title field
* The code isn't very pretty, and I'm sure there are ways to make it more efficient. I'll have to take some time to do some minor refactors.
* A lot of the code needs to be commented.
* I still clearly don't understand recursion that well. How do you ensure that the recursive function returns the node you want? It seems like the other return options overwrite the return object that I want.
* [This blog post about the MutationObserver interface was very helpful](https://hacks.mozilla.org/2012/05/dom-mutationobserver-reacting-to-dom-changes-without-killing-browser-performance/)
* [I used this stackoverflow answer to grab every element in the file list to make it not bold.](https://stackoverflow.com/questions/8321874/how-to-get-all-childnodes-in-js-including-all-the-grandchildren)
    - It uses the [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) and a [ternary operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_operator) which I really need to work on understanding
* Instead of eating lunch I reworked the file list styling system and made the note's creation date appear in the editor.

## Notes (After dinner)

* I'm getting lazier and lazier when it comes to commenting and note taking while I write.
* I reworked parts of the file system so that now you can make folders as well as notes. noteNodes now have a type variable that denotes whether they're the root (bucket), a folder, or a note.
* **PROBLEM: Any change to the page triggers the mutationObserver. I don't know why but that needs to be fixed.**

## To Do

* Refactor and comment code
* Add dialogue box to confirm note deletion, and notify users that they can't delete the root note. (This behavior may need to change in the future)
* Begin work on a tagging and search system.
* ~~Eat lunch, vote, and finish Web II's assignment.~~ **DONE!**
* In the future I'd like to make it so you can drag around stuff in the file navigator using the [drag and drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)

# 11/6 - Thursday Class

## Notes

* I think I'm going to implement drag and drop first.
* Yay! I got it working without any note type checks. A good start.
* Working with [the drag data store](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/Drag_data_store) was very problematic, but I got it working anyways.
* I still need to prevent things from being dragged into themselves, allow things to be dragged into the root folder, [allow you to rearrange things by dragging](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/Kanban_board), and prevent you from dragging things into notes.
* All of my recursive functions either find a node or a find a node with a given child. I think I should replace those individual functions with two generic functions and operate outside of them.

# 11/13 - Thursday Class

## Notes

* I think I can totally add nodes to the html list elements in the file explorer as explained [in this stackoverflow thread.](https://stackoverflow.com/questions/1402693/is-there-a-good-way-to-attach-javascript-objects-to-html-elements) They're called "expando properties" apparently. Did I just not think of this before? I don't know.
* Yep. Just tried it and it works. [Here's the docs.](https://developer.mozilla.org/en-US/docs/Glossary/Expando) Time for a refactor!
* I'm trying to figure out a way to fix dragging and dropping. I think the recursive strategy isn't working for me. I'd like to store a separate, flat array of all of the nodes in the tree and use that for file system operations.
* The problem is that I'm unable to figure out a good way to prevent notes from being dragged into their children because I can't get a recursive function that returns the node itself. Every operation has to take place in the function, so I can't back out if I find a problem.
* Iterating over a general tree is still O(n) time so I don't think a flat array would hurt me.
* **This is just screwy and I need to rewrite the whole thing to achieve the following behavior:**
    - The target and origin cannot be the same
    - The target node cannot be a note
    - The target node cannot be within the origin node
    - A node dragged outside of the list becomes a child of the origin
* I will approach this with a clear head tomorrow.

# 11/20 - Thursday Class

## Notes
* No progress this past week.
* As of class time I haven't slept in 32 hours. I'm gonna go home.

# 11/21 - Multiselect Day

## Progress

* I was able to add a multiselected to the file explorer.
* Shift clicking selects files in a range, ctrl clicking adds individual files to the selection or removes files already selected.
* If one of the selected files is dragged, all selected files are moved upon dropping.
* If a file outside of the selection is dragged, only that files is moved.
* The delete button deletes all selected files.

## Notes

* I added buffer objects to the main scope that store a few different things.
    - `selectedNodeBuffer` is a flattened array that contains the selected file explorer elements
    - `dragBuffer` is an array that contains the highest level nodes being dragged 
    - `lastSelected` stores the node that was most recently selected so that we can use it as an anchor point for the next shift click
* Using these buffer objects allows us to bypass sending data in a drag event. While it may sound small this saves an insane amount of headache.
* I eliminated `dragRecursively()`, `dropRecursively()`, and `findRecursively()` because now we just store noteNode objects and don't have to go looking for them by their `creationDate` anymore. 
* I added the function `grabRecursively()` which, when given the flat array of list elements stored in `selectedNodeBuffer`, returns the chunk of the tree that they correspond to. This is used to populate `dragBuffer` and in a few other locations.
* Given what I've learned about recursion and everything, it might be wise to revisit the bold code, as my multiselect solution is similar to that problem.

## TODO

* Refactor the code so that node objects are referred to as 'files' to increase clarity
* Continue to think about drag and drop. I think most issues when using it stem from a lack of styling. You can't really tell what's going on.
* Add a function that reorganizes files in the tree alphabetically.
* Add a check so that dropping a file(s) drops them into the parent folder of a note if the note is target, rather than preventing dropping in the first place.
* Fix the serviceWorker
* Make folders expandable in the file explorer
* Search bar?
* Hyperlinks within notes (probably would come after implementing rich text)
* Tags? (No longer exciting me)
* Styling

