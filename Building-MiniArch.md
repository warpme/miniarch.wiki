To build MiniArch, pls follow https://github.com/warpme/minimyth2/wiki/Build-Instructions except steep where you do:

`cd ~/Desktop/minimyth2/script/meta/minimyth/`

instead of `minimyth` dir you should go to `miniarch`

There is convenience script - so instead of `make build`, You may run `prepare-miniarch-image.sh` and select desired board

If you want to play with kernel: config is here: https://github.com/warpme/minimyth2/blob/master/script/kernel/linux-6.1/files/linux-6.1-arm64-armv8.config

So - if you are changing kernel config (helpful might be `make menuconfig` in `(mm_home)/script/kernel/kernel-<ver>` dir) - after changes:

1. go to `(mm_home)/script/kernel/kernel-<ver>`
2. run `make makesums-all clean`
3. go to `(mm_home)/script/meta/miniarch/`
4. run `make update-kernel`

steep 4 will build image for board you have in `$(HOME)/.minimyth2/minimyth.conf` file (variable `mm_BOARD_TYPE=`)- so good practice is to set your desired board in this file. (alternatively - you can again rebuild image for different board by using `prepare-miniarch-image.sh` script

happy compiling

