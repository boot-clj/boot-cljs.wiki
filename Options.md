| Option | Description | Task option | `.cljs.edn` |
| ---    | ---         | --- | --- |
| `optimizations` | `:none` (default), `:advanced` | × | |
| `source-map` | Use source maps (default true for `:none` optimization) | × | |
| `ids` | Selected `.cljs.edn` files | × | |
| `require` | Namespaces to require on load | | × |
| `init-fns` | Functions to call on load | | × |
| `compiler-options` | Cljs compiler options | × | × |


The `cljs` task normally does a good job of figuring out which options to pass
to the compiler on its own. However, options can be provided via the `-c` or
`--compiler-options` option, to provide [specific options to the CLJS compiler][cljs-opts]:

```bash
boot cljs -c '{:target :nodejs}'
```