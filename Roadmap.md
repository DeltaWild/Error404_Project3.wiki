## Roadmap for the inverted index:

**Add table listener to catch new file being added (?) and fire off a method to do the following:**

* Create the index if it does not exist
    * Access each file in the List (need fileID)
        * Update the modified file time (would need to implement methods for fileModDate)
        * Iterate over the file by word (discarding spaces/punctuation and non-word characters)
            * Add each word to a Map {word:Map(?)}
            * Get the position of the word in the file
            * Add the position to the nested Map {fileID:Set(?)}
    
Repeat for all files in List.

*Add any proposed changes/suggestions to roadmap in italics to differentiate from original.*