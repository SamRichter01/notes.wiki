# Problem

I'd like to add a search function to the app that allows users to search for files by name and also search the content of files. When finished, I'd like the search function to:
* Find full and partial matches across both file names and their text content.
* Display the results in a (scrolling?) dropdown below the search bar.
* Automatically update the results whenever the search box is updated.

There are a few options for search algorithms. A naive search algorithm, which would only identify 1:1 matches in the text, would be easiest to implement. While that'd be nice, I'd really like to implement a [fuzzy string matching algorithm](https://en.wikipedia.org/wiki/Approximate_string_matching). 

[Here's a stackoverflow thread with people discussing this issue](https://stackoverflow.com/questions/32337135/fuzzy-search-algorithm-approximate-string-matching-algorithm)
 
# Plan

I have two days to complete this so I'm going to start by implementing a naive search, and then move forward from there. 

I'll break down the problem like so:
1. Build a searchable array of objects from the node names and their content.
    - Traverse the file system.
    - For each node, create an object that represents it, including its content and where to find it.
    - Store the object in an array
2. Implement a naive search algorithm
