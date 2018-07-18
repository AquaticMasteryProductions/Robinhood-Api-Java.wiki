Any pull requests will be looked over and (likely) accepted given they follow
a few guidelines:

- Documentation
    - Classes & methods must have docs, unless they are increadibly
    intuituve (e.g. ``getAccountId()``).
    - We cant accept your code if we don't know what's going on, and we don't
    have time to decrypt your methods, as good as they might be.
- Adding new Dependencies
    - If you use an external library, it should be available from the
    maven/gradle repositories or a reputable library wtih gradle compatablity,
    since this library is built from gradle.
    - Try to keep any new external dependencies to a minimum. We will accept
    most things from reputable sources (Apache, Google, etc), but we
    still reserve the right to deny any pull requests that add too many and/or
     unreliable dependencies.
- Prettyness
    - Since the codebase is constantly being updated, we won't blame you
    if your contribution is a few commits behind (unless it's a big
    change). Whenever possible, we will update the needed parts, just
    don't make it too much work...
    - We're pretty open to coding styles here, everyone has their prefered way
    to code, but at some point...*ya gotta look consistant*.
    1. ``for``, ``if``, ``while``, etc should have curly braces. We know it
    looks so *minimalistic* without them, but it helps code reading a ton!
    3. If a method is too long (throws or multiple parameters) try and
    move part of it to the next line like this:
    ```java
    protected static syncronized SuperCoolObject
    superCoolMethod(int a, int b, boolean YOUCANTHANDLETHETRUTH) {
        ...
    }
    //or
    protected static syncronized SuperCoolObject superCoolMethod()
    throws Exception {
    ...
    }
    ```
    4. Ternary operators are fine (& pretty when sized correctly).
    ```java
    return this.hasString() ? this.string : "backup";
    ```
    2. Try your best to keep lines under ``80`` characters and *must* be under
    ``90``. Yes, most moitors can handle plenty more text than that,
    but side-by-side views get to be a PItA when the lines are too long.
    If you use any modern IDE it's super easy to set an automatic
    code-wrapping or guidelines to help you stay within readable spaces.
    If a method or constructor is called and it ends up being too long,
    let it span across multiple lines, like so (no need to be perfect,
    just similar)...
    ```java
    Thing thisThing = new Thing(param, other param,
                                more param, so much param);
    //or
    thisThing.superCoolMethod(
                "Wow this param is such a stupid long string wow...maybe too long?"
    );
    ```
    - If you find anything in the existing code, feel free to correct or point
    it out, nobody's perfect...

