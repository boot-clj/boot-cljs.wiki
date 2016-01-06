
To build the `boot-cljs` JAR and install to your local Maven repository:

```bash
boot build-jar
```

To start a repl server and build and install the JAR after each change:

```bash
boot watch repl -s build-jar
```

To run the tests:

```bash
boot run-tests
```

To deploy a snapshot to Clojars:

```bash
boot build-jar push-snapshot
```

To deploy a release to Clojars:

```bash
boot build-jar push-release
```