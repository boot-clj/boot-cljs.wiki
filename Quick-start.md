Add ClojureScript and `boot-cljs` to your `build.boot` dependencies and `require` the namespace:

```clj
(set-env! :dependencies '[[adzerk/boot-cljs "X.Y.Z" :scope "test"]])
(require '[adzerk.boot-cljs :refer :all])
```

You can see the options available on the command line:

```bash
boot cljs -h
```

Or in the REPL:

```clj
boot.user=> (doc cljs)
```

You can see debug level output from the task by setting boot's logging level:

```bash
boot -vv cljs
```

This will show the options being passed to the CLJS compiler.