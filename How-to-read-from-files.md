## <a name="ReadFromFile">Reading from Files</a>
### Reading from files
We have an utility to read files defined as [FileUtils](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/FileUtils.java)
#### Steps to include and read a new file in the project
##### 1. Add the file to [/src/main/resources/data](https://github.com/DrunkDutch/comp-354/tree/master/src/main/resources/data)
1. If it is an image, place it inside the ./images/ folder
2. If it is a deck file place it inside the ./decks/ folder
#### 2. Use the FileUtils to read file and get what you need
**FileUtils abstracts the resources location for you so instead of passing `data/decks/deck1.txt` use only `decks/deck1.txt`**
1. For text files where each line is an entry, use `FileUtils.getFileContentsAsList(path)` which returns a List
2. For images use `FileUtils.getFileAsImageIcon(path, width, height)` which returns an ImageIcon resized to the specified dimensions 

