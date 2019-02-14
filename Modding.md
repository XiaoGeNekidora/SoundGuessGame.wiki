This game supports modding. You can add your custom creatures into the game!

# Preparing
You need:
- JDK 1.8+
- the game jar file

# Modding
First, create a project and add the game jar file into the build path(or classpath or library etc..).

Then create a class names after your mod. For example `MyMod.java` . Let this mod extends `com.hhs.xgn.soundguess.game.Mod`. And writes an annotation before the class `@com.hhs.xiaomao.modloader.Mod(modid = "", name = "", version = "")` .So it looks like:
```java
import com.hhs.xgn.soundguess.game.Mod;

@com.hhs.xiaomao.modloader.Mod(modid = "", name = "", version = "")
public class PokemonMod extends Mod{

	@Override
	public String getModName() {

	}

	@Override
	public void init() {

	}

	@Override
	public URL getMusic(int id) {
		
	}

	@Override
	public boolean isIdOk(int id) {

	}

	@Override
	public int getLimit() {

	}

	@Override
	public Map<String, URL> onAcquired(int id) {
		

	}

	@Override
	public String isCorrect(int id, String name) { //Before Build Version 2, you should return a boolean
		
	}
	
}
```

All this functions should be implemented.

# Notes on function
- **getModName()** should returns a String that represents your mod name for displaying. In theorm, any mod name is acceptable.
- **init()** this function is called when the mod loader is loading your mod. Note that during this period, some mods are loaded and some are not.
- **getMusic(int)** this function should return a piece of sound denotes the creature #id in your mod.
- **isIdOk(int)** should return if #id is a valid id in your mod
- **getLimit()** should return the maximum possible id. This function is used to generate random ids by the system. See code examples and source for details.
- **onAcquired(int)** should return what will be given to the player after one correctly guessed the #id creature in your mod. For each entry, String is its name and URL is its position. Note: plz start your name with a identifier: "M" for a music resource, "P" for an image resource, "o" for other resource case sensetive! For example, a link to an image resources named "photo" should be named "Pphoto". See mod samples for details.
- **isCorrect(int,String)** should return whether the string is a possible name for #id creature. Note, after build 2, you need to return a string. The first letter of the string is the status or verdict. It should be a letter "C" for correct, "W" for incorrect, "U" for checker internal error. Then the last part of the string will be used as a comment and will be displayed to the user. If you are building a mod for games before build2, just return a boolean value. 
# Other Optional functions
- **supportVoice()** should return whether this mod supports voice guessing feature
- **supportPicture()** should return whether this mod supports picture guessing feature
You can see the version of build by `SoundGuess.build`

# Export
Finally, export your mod into a jar file and release and enjoy! Hooray!
