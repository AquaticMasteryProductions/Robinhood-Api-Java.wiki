
### Thank you in advance for contributing! 
[See everyone who has helped so far!](https://github.com/AquaticMasteryProductions/Robinhood-Api-Java/graphs/contributors)

Any pull requests will be looked over and (likely) accepted given they follow
a few guidelines:

- [Prettyness](#PRET)
- [Documentation](#DOCS)
- [External Dependecies](#DEPEN)
- [JUnit Tests](#UNIT)

Note: Since the source code is constantly being updated, we won't blame your if your contribution is a few commits behind (unless it's a big  change). Whenever possible, we will update the needed parts, just don't make it too much work.

<a name='PRET'></a>
## Prettyness
We're pretty open to coding styles here, everyone has their preferred way to write, but at some point...*ya gotta look consistant*:
1. Classes, Methods, ``for``, ``if``, ``while``, etc should have end-of-line curly braces. We know it looks so *minimalistic* without them, but it helps code reading a ton!
    ```java
	class Foo {
	    void method() {
	        if (true) {
		}
	    }
	}
    ```
2. Try your best to keep lines under ``80`` characters and *must* be under
    ``90``. Yes, most moitors can handle plenty more text than that,
    but side-by-side views get to be a PItA when the lines are too long.
    If you use any modern IDE it's super easy to set an automatic
    code-wrapping or guidelines to help you stay within readable spaces.
    If a method or constructor is called and it ends up being too long,
    let it span across multiple lines.  
    *<sub>We know there are many classes & methods with stupidly long names, we're working on fixing that.</sub>
    ```java
    protected static syncronized SuperCoolObject
    superCoolMethod(int a, int b, boolean YOUCANTHANDLETHETRUTH) {
    }
    
    protected static syncronized SuperCoolObject superCoolMethod()
    throws Exception {
    }

    Thing thisThing = new Thing(param, other param,
                                more param, so much param);
    
    thisThing.superCoolMethod(
                "Wow this param is such a stupid long string wow...maybe too long?"
    );
    ```
3. Some small things that don't deserve their own number:
	- Ternary operators are fine (& pretty when sized correctly).
     ```java
    return this.hasString() ? this.string : "backup";
   ```
   
If you find anything in the existing code, feel free to correct or point it out, nobody's perfect.
    
<a name='DOCS'></a>
## Documentation
Classes & methods must have docs, unless they are *incredibly* intuitive (e.g. ``getAccountId()``). We cant accept your code if we don't know what's going on, and we don't have time to decrypt your methods, as good as they might be. Here is an example of a well documented class:
```java
/**
 * The Foo class represents/does/holds this, 
 * {@link these}, {@link this} and {@link that}.
 * 
 * @author Gal McKool
 * @since 0.8.3 
 * (since is optional but appreciated. Just use the version of the last release)
 */
class Foo {
	/** How many foos are there? */
	public static int NUM_FOO;
	
	/** The name of the foo */
	private String name;
	
	/** The fooness of the foo */
	private String fooness;
	
	/**
	 * Construct a Foo instance with a predefined name
	 * and fooness.
	 * 
	 * @param name The name of the Foo
	 * @param fooness Just how Foo this Foo can Foo
	 */
	public Foo(String name, float fooness) {
	}

	/**
	 * Do the foo thing, use it when ___ in order to ___.
	 * 
	 * @param foos How many foos should be fooed
	 * @return The number of foos performed as an int
	 * @throws NotEnoughFooException If there isn't enough Foo
	 */
	public int doTheFoo(int foos) throws NotEnoughFooExceptio {
	}
	
	/** @return The name of the Foo */
	public String getName() {
	}

	/**
	 * Set the name of the foo.
	 * @param newName The new name of the foo
	 */
	public void setName(String newName) {
	}
}
```

<a name='DEPEN'></a>
## Adding New Dependencies
If you use an external library, it should be available from the maven/gradle repositories or a reputable library with gradle compatibility (since this project is built from gradle). Try to keep any new external dependencies to a minimum; we will accept most things from reputable sources (Apache, Google, etc), but we still reserve the right to deny any pull requests that adds too many and/or unreliable dependencies.

<a name='UNIT'></a>
## JUnit
If you add *anything*, make sure you test it with JUnit tests. If there isn't a JUnit class testing what you've made, make one before you send the pull request. If you are unfamiliar with JUnit, there are many examples in the ``src/test/java`` path. To run the tests on the command line (or if you have gradle integration) use ``gradle test`` (or ``gradlew`` if you are using the wrapper). JUnit classes/methods do not require documentation, but as always docs are very appreciated.

---

Thank you for your hard work and contributions,

-AMPro team