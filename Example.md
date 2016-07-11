Create a new ClojureScript project, like so:

```
my-project
├── build.boot
├── html
│   └── index.html
└── src
    └── foop.cljs
```

And add the following contents to `build.boot`:

```clj
(set-env!
  :source-paths    #{"src"}
  :resource-paths    #{"html"}
  :dependencies ''[[adzerk/boot-cljs "0.0-X-Y" :scope "test"]])

(require '[adzerk.boot-cljs :refer :all])
```

Then in a terminal:

```bash
boot cljs -s -- target
```

The compiled JavaScript file will be `target/main.js`.

Compile with advanced optimizations and source maps:

```bash
boot cljs -sO advanced -- target
```

### Further Reading

- For an example project with a local web server, CLJS REPL, and live-reload,
check out [boot-cljs-example](https://github.com/adzerk/boot-cljs-example)!
- [Saapas example project](https://github.com/Deraen/saapas)
- [Tenzing project template](https://github.com/martinklepsch/tenzing)