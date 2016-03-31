# Installation

**Simple:**

Just download JavaKara from [here](http://www.swisseduc.ch/informatik/karatojava/javakara/) and the [files](https://github.com/Haeki/JavaKara_PathFinder/archive/master.zip) from the repository.  
Open a labyrinth from the example world and enter the following code in the editor:

``` Java
PathFinder pathFinder;
public void myProgram() {
  pathFinder = new PathFinder(tools, world, kara);
  pathFinder.start();
}
```

You must save your program in the same directory as the _PathFinder_ source Files.  

***
  
**Advanced:**

Since there is no function in kara to get the direction kara is facing it can cause some troubles if kara isn't facing in the right directon at the start.  
The solution to fix this is to manipulate some code in the _javakara.jar_

1. get the relevant file out of the _javakara.jar_ and decompile it.  
  * open the _javakara.jar_ with for example _7zip_.
  * go into the javakara diretory and copy the _JavaKaraProgram$JavaKara.class_ file.
  * decompile it (for example [here](http://www.javadecompilers.com/))
2. modify the file and recompile it.
  * in the decompieled file search for `private Kara kara` and change `private` to `public`.
  * recompile the file using:   
   `javac -classpath pathToThe/javakara.jar pathToThe/ModifiedClass`
3. put the new file back in the _javakara.jar_ and replace the old one.
4. now you can use `PathFinderModded` instead of `PathFinder`.