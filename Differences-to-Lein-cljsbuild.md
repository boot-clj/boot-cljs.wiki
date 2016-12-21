Boot has many differences to Leiningen which influence how Boot-cljs works. This page doesn't try to list all the differences, but seeks to especially list differences in default configuration which might lead to hard to debug problems.

## `:output-wrapper` default value

Default value for `:output-wrapper` option is `false` in ClojureScript compiler and in boot-cljs, whereas `lein cljsbuild` has the default value `true`. This can cause differences with [advanced optimized code and external JavaScript](https://github.com/adzerk-oss/boot-cljs/wiki/Namespace-pollution)
