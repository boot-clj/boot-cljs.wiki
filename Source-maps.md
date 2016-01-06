[Source maps](https://developer.chrome.com/devtools/docs/javascript-debugging#source-maps) associate locations in the compiled JavaScript file with
the corresponding line and column in the ClojureScript source files. When source
maps are enabled (the `-s` or `--source-map` option) the browser developer tools
will refer to locations in the ClojureScript source rather than the compiled
JavaScript.

```bash
boot cljs -s
```

> You may need to enable source maps in your browser's developer tools settings.