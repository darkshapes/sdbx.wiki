
### CLI commands
```
nnll-hash    - Hash the layer metadata from a directory of models and write out to console.
nnll-parse   - Process metadata headers from model file/directory and write to JSON files.
nnll-find    - Query model layer JSON/txt files (🤗 index.json, or JSON from `nnll-parse`)
nnll-index   - (run from root folder only) Generate a project table of contents
```

Each module contains 1-5 functions or 1-2 classes and its own test routines. There are multiple ways to integrate nnll into a project (sorted by level of involvement)

- *Recommended* : Add the project as a dependency including only modules that are needed with `"nnll[nnll_04,nnll_16]" @ git+https://github.com/darkshapes/nnll`
- Install the entire project as a dependency via `nnll @ git+https://github.com/darkshapes/nnll`
- Basic clone or fork of the project
-  Use a [submodule](https://github.blog/open-source/git/working-with-submodules/)
- [Filter](https://github.com/newren/git-filter-repo/) a clone of the project to a single subfolder and include it in your own

`nnll` is a 'living' project. Like a spoken language, it evolves over time. For this reason, 'living' duplications of the repo are better, but if you still prefer a static hard copy, follow the guidelines of the `LICENSE` file.<br><br>

Discussion topics, issue requests, reviews, and code updates are encouraged. Talk to us in our <A href="https://discord.gg/RYaJw9mPPe">Discord</a> to catch up-to-date information.
