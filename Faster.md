Although Inlein itself is a program that starts up quickly, Clojure and the dependencies you drag in may use some time to load, causing slow startup times. If no `:jvm-opts` are specified, then running inlein is equivalent to adding the following jvm-opts:

```clj
:jvm-opts ["-XX:+TieredCompilation" "-XX:TieredStopAtLevel=1"]
```

The defaults may change from version to version, but it's only changed as an attempt to speed up programs even more. If the defaults change, only the performance will change, and should not affect the semantics of the program itself. 

There are several ways to reduce the startup time of Clojure scripts, mostly by enabling some JVM options. Although two of these are already used by default, we'll go over all mentionable for reference.

## Tiered Compilation

One common trick is to enable a JVM feature called Tiered Compilation. The feature allows the JVM to switch between compilation strategies at runtime; it can begin with a quick-start setting and switch to optimized compilation later once it has identified which sections of the code are hotspots. This can be done by adding the flag `-"XX:+TieredCompilation"` to `:jvm-opts`.

You can also get a speed boost by disabling the optimized compilation (which only benefits long-running processes) for your script by adding the setting `"-XX:TieredStopAtLevel=1"`.

Be aware that this can negatively affect performance in the long run. If you do have a long-running processes and want the JVM to fully optimize, you should not stop tiered compilation. This can be done by setting the jvm options to the empty vector:

```clj
:jvm-opts []
```

## Disable bytecode verification

You can disable bytecode verification by adding `"-XVerify:none"` to the jvm-opts:

```clj
:jvm-opts ["-Xverify:none"]
``` 

Technically this could open you up to problems where the results of loading corrupt bytecode would be undefined. Inlein already performs checksumming of jars when they are downloaded over the network, but there are other potential sources of corruption which could still affect you.

## Avoid Inlein Altogether

Although Inlein is fast, there are some issue that may cause performance issues:

* The daemon is not running, and the client may start it
* Calculating the classpath for many dependencies may be time consuming (usually negligible compared to load times)
* There is a small JVM running on top of the actual script JVM

If you rarely change your dependencies and jvm options, you can call the shell command directly instead, either by calling it from the command line, or via [["Trampolining"|Trampolining]]. Note that the command will not work on different machines, as the classpath is user-specific and assumes the dependencies are already downloaded. Also note that, if you change the dependencies or jvm-opts, the shell command will obviously change, and so the call has to be refreshed.