![Graph of git submodules dependencies](https://github.com/avast-tl/retdec/raw/8c4b23dbbf0f2baaf6f2309fc189b054f58250ea/doc/git-submodule-deps/git-submodule-deps.png)

# Notes

* These are `git submodule` dependencies between repositories in [avast-tl](https://github.com/avast-tl).
* Repositories in [avast-tl](https://github.com/avast-tl) may have more 3rd party dependencies, which are not repositories in [avast-tl](https://github.com/avast-tl) and are not managed via `git submodule`. Such dependencies are not shown here. Example: `openssl` dependency of [fileformat](https://github.com/avast-tl/fileformat).
* Dot source is [here](https://github.com/avast-tl/retdec/blob/master/doc/git-submodule-deps/git-submodule-deps.dot).
* Full PNG is [here](https://github.com/avast-tl/retdec/blob/master/doc/git-submodule-deps/git-submodule-deps.png).
* You can generate PDF (and many other formats) by running `dot -Tpdf git-submodule-deps.dot -o git-submodule-deps.pdf`.

# FAQ

* WTF? How did this happen?
  * Originally, everything was in one giant internal repository. It was easy to develop.
  * Before open-sourcing, we wanted to split it into logical parts, but keep the original relationships.
  * We decided to use `git submodule`. It may not have been the best decision ever.
* What are you planing to do about it?
  * Short/Mid term:
    * Reduce the number of nodes (repositories):
      * Move some 3rd party libraries to prerequisites (e.g. `googletest`).
      * If possible, get rid of some libraries (e.g. `pdbparser`).
    * Reduce the number of edges (dependencies):
      * Copying small amounts of common code to multiple places.
  * Long term: Who knows ...