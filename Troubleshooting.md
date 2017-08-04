This page doesn't try to list all common problems but lists some which are specific to Boot-cljs or are caused by differences to other common tools, such as Cljsbuild.

## Problems with advanced optimizations and external JavaScript

**`:output-wrapper` is enabled default for optimized builds since version 2.1.**

Closure compiler emits JavaScript globals such as `aE` in advanced optimization mode, often causing conflicts with external JavaScript code. See [this page](https://github.com/adzerk-oss/boot-cljs/wiki/Namespace-pollution) for details.