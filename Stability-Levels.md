The latest versions of ModernFix introduce the concept of **stability levels**. These allow new improvements and optimizations to be rolled out gradually, reducing the risk of game-breaking bugs while making it easier for players to conduct real-world testing.

This system serves a similar purpose to the "Experiments" feature in vanilla Minecraft. Features can be exposed to interested users early in order to collect feedback and compatibility data. They are later promoted once considered to be reliable.

ModernFix currently defines two stability levels:

* **GA (General Availability)**
  
  The default stability level. This represents the standard ModernFix experience and is equivalent to a traditional stable release. Features are promoted to GA once they are proven to be reasonably reliable in modded environments.

* **Beta**
  
  Intended for users who want early access to the latest changes. Beta features may still contain bugs, compatibility issues, performance regressions, or edge cases that have not yet been discovered. Enabling Beta allows these features to receive broader real-world testing before they are promoted to GA.

Modpacks or users wanting maximum stability should remain on GA unless they are comfortable troubleshooting issues and providing feedback.

## Reporting issues

If you have selected a stability level other than GA, please mention this when reporting an issue.

## Configuring the stability level

By default, ModernFix runs with the `GA` stability level. Currently this can only be changed through a JVM system property. To enable Beta features, add the following JVM argument:

```text
-Dmodernfix.stabilityLevel=BETA
```

This can typically be added to the game's Java arguments in your launcher or server startup script.

In the future, I plan to make it possible to select stability levels via the regular `modernfix-mixins.properties` configuration file and/or an in-game option.