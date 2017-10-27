* [SmartGit](http://www.syntevo.com/smartgit/)
* [Git-Shell](https://git-for-windows.github.io/)
```
// generic

// intialize submodule -- do this once to set up
// add submodule to current directory
git submodule add <repo url.git> <submodule link>
git submodule init

// update submodule -- do this each time
// cd to submodule
cd <submodule link>

// checkout desired branch
git checkout master

// update
git pull

// up a folder
cd ..

// commit
git commit -am "Updated <submodule>"
```
```
// SpriteAnimator
// intialize submodule -- do this once to set up
// add submodule to current directory
git submodule add https://github.com/fatmanspanda/SpriteAnimator.git SpriteAnimator
git submodule init

// update submodule -- do this each time
// cd to submodule
cd SpriteAnimator

// checkout desired branch
git checkout master

// update
git pull

// up a folder
cd ..

// commit
git commit -am "Updated SpriteAnimator"
```