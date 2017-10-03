Inlein 0.3.0 (unreleased) and onwards ships with a REPL. The REPL is similar to the ones provided with Leiningen et al, except that it's intended to be standalone and not used by other tools.

Starting a default REPL can be done by calling `inlein --repl`:

```
$ inlein --repl
REPL-y 0.3.7, nREPL 0.2.8
Clojure 1.8.0
Java HotSpot(TM) 64-Bit Server VM 1.8.0_144-b01
        Exit: Control+D or (exit) or (quit)
    Commands: (user/help)
        Docs: (doc function-name-here)
              (find-doc "part-of-name-here")
Find by Name: (find-name "part-of-name-here")
      Source: (source function-name-here)
     Javadoc: (javadoc java-object-or-class-here)
    Examples from clojuredocs.org: [clojuredocs or cdoc]
              (user/clojuredocs name-here)
              (user/clojuredocs "ns-here" "name-here")
user=>
```

In addition, you can ask `inlein` to download and provide additional dependencies if you want to try out something. You can add multiple dependencies by comma-separating them:

```
$ inlein --repl --deps clj-time,cheshire
REPL-y 0.3.7, nREPL 0.2.8
Clojure 1.8.0
Java HotSpot(TM) 64-Bit Server VM 1.8.0_144-b01
        Exit: Control+D or (exit) or (quit)
    Commands: (user/help)
        Docs: (doc function-name-here)
              (find-doc "part-of-name-here")
Find by Name: (find-name "part-of-name-here")
      Source: (source function-name-here)
     Javadoc: (javadoc java-object-or-class-here)
    Examples from clojuredocs.org: [clojuredocs or cdoc]
              (user/clojuredocs name-here)
              (user/clojuredocs "ns-here" "name-here")
user=> (require '[clj-time.core :as t] '[cheshire.core :as cheshire] '[cheshire.generate :as cgen])
nil
user=> (class (t/now))
org.joda.time.DateTime
user=> (cgen/add-encoder org.joda.time.DateTime cgen/encode-str)
nil
user=> (cheshire/generate-string {:foo (t/now)})
"{\"foo\":\"2017-10-03T07:58:41.249Z\"}"
```

If your dependency has a different group name than its artifact name, you can add it by writing `group:project`, like `inlein --repl --deps me.raynes:conch`.

By default, the repl dependencies are always the latest versions. You can specify the version number if you want to use a specific version of the dependency: `inlein --repl --deps clj-time:0.13.0`. You can also combine group name and version number in the same string: `inlein --repl --deps org.clojure:clojure:1.9.0-beta1`.

For some old libraries, you may end up depending on an older version of clojure:

```
$ inlein --repl --deps com.hypirion:primes            
Exception in thread "main" java.lang.Exception: Unable to resolve symbol: ->fn in this context (shared.clj:21)
	at clojure.lang.Compiler.analyze(Compiler.java:5205)
	at clojure.lang.Compiler.analyze(Compiler.java:5151)
...
```

This causes the REPL additions to crash. In that case, you can add clojure as a dependency, and it should work fine again: `inlein --repl --deps com.hypirion:primes,org.clojure:clojure`.