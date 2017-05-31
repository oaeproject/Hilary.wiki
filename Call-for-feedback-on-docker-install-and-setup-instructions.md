# Instructions to run docker

## Linux

Follow the instructions on [this README file](https://github.com/brecke/Hilary/tree/issue-1341) with a caveat: instead of running

```
git clone https://github.com/brecke/Hilary.git && cd Hilary
git submodule init
git submodule update
```

Please do the following (just the first command):

```
git clone https://github.com/brecke/Hilary.git && cd Hilary && git checkout issue-1341
```

Then edit the `.gitmodules` file, so that we make sure the `3akai-ux` module is pointing towards the fork. Make it look like this:

```
[submodule "3akai-ux"]
  path = 3akai-ux
  url = https://github.com/brecke/3akai-ux
```

And only then run

```
git submodule init
git submodule update
cd 3akai-ux
git checkout issue-1341
```

At this stage you may continue following the instructions on [the README file](https://github.com/brecke/Hilary/tree/issue-1341#customize-the-folder-paths)

## Mac OS

If you're using OSX, the instructions above will work, but will probably be too slow because of the volume mapping. For this reason, there's a workaround we describe here: https://github.com/brecke/Hilary/tree/issue-1341#booting-takes-too-much-time

It consists of installing docker-sync and using a slightly adapted `docker-compose.yml` file.