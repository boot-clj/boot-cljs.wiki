The Google Closure compiler assumes that it owns the global Javascript namespace. When using `:optimizations simple` or `:optimizations :advanced`, this can cause problems, as the names it chooses for JavaScript functions often collide with those used in JavaScript libraries.

For example, with advanced optimizations, Closure picks two-letter combinations like `window.fb` and `window.dt`, clobbering functions from popular frameworks. This results in hard-to-trace JavaScript errors. What's more, these problems can appear as the result of unrelated changes, which accidentally influence Closure's naming scheme.

For boot-cljs, the solution is to set the `:output-wrapper true` compiler option. A `main.edn` may look like this:

```clojure
{:require  [app.core]
 :init-fns [app.core/main]
 :compiler-options {:optimizations :advanced
                    :output-wrapper true}}
```

See the Google Closure [FAQ item](https://github.com/google/closure-compiler/wiki/FAQ#when-using-advanced-optimizations-closure-compiler-adds-new-variables-to-the-global-scope-how-do-i-make-sure-my-variables-dont-collide-with-other-scripts-on-the-page) for more details.

Note that currently `:output-wrapper true` cannot be used with `:optimizations :whitespace` ([ticket](http://dev.clojure.org/jira/browse/CLJS-510)).