## Why

* The project is very small. There is no cost to having or operating on the entire codebase at once.
* The entire project is in JavaScript-land, so a monorepo allows for shared dependencies.
* I needed to submit it, and this makes everyone's job easier.

## How

Yarn Workspaces make JavaScript monorepos trivially easy to set up and use. For a more complex project, maybe there's another tool out there worth using, like Lerna, but even Lerna uses Yarn Workspaces. On the other hand, git subrepositories don't have benefit, and are objectively less useful for this case than Yarn.