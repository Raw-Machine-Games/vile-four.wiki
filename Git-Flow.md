Short synopsis of [an article by Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/) of git branching model (with minor improvements)
* **feature/design/< id >** - for branches, where we developing some design things, such as textures, animation, and so on.
* **feature/sound/< id >** - for branches, where we developing some sound things, such as level sound tracks, voice-acting, ambient sounds, etc.
* **feature/core/< id >** - for branches, where we developing something, directly related to programming (game engine, external API, etc.).
* **develop** - protected branch, where do we merge into, when we finished the development of some feature and want to pass the review of our work.
* **release-< version_id >** - for branches, where we prepare a new release of the game (this branch occurs from __develop__).
* **bugfix-< id >** - for branches, where we fix some bugs. These branches are comes and merging into __develop__ and __release__ (rarely - __master__) branches.
* **master** - main branch, where do we merge from _release-_ branches
![Branching model](https://nvie.com/img/git-model@2x.png)