Jars with `deps.cljs`, like the ones provided by [cljsjs](https://github.com/cljsjs/packages) can
be used to supply Javascript libraries. If you need to use local js files
you can manually create deps.cljs in your local project:

src/deps.cljs:
```clj
{:foreign-libs [{:file "bar.js"
                 :provides ["foo.bar"]}]
 :externs ["bar.ext.js"]}
```

src/bar.js:
```js
function foo() {
  console.log("Hello world from local js");
}
```

src/bar.ext.js:
```js
foo = function() {};
```