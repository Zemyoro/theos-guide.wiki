## Installing THEOS dependencies
**It is recommended to have a AUR helper installed! We will use `yay` in this guide, but `paru` or any other AUR helper should work fine.**

So getting started, we must install the dependencies. 

`sudo pacman -S base-devel` \
`yay -S git rsync ncurses ncurses5-compat-libs zstd libedit`

Yay! We have all the dependencies! Time to install theos.

## Setting up THEOS Environment variables
**Before you setup your variable, you need to know if you are using zsh or bash. To find out type `echo $SHELL` in your terminal.**

If you get Bash type: `echo "export THEOS=~/theos" >> ~/.bashrc` and `echo "alias theos=$THEOS/bin/nic.pl" >> ~/.bashrc`\
If you get ZSH type: `echo "export THEOS=~/theos" >> ~/.zshrc` and `echo "alias theos=$THEOS/bin/nic.pl" >> ~/.zshrc`

Your done! However, you _**must**_ restart your shell (bad things can and will happen!). This can be done by closing your terminal and re-opening it again.

## Installing Toolchain, THEOS, and SDKS.
**Before you install, check that THEOS environment variables have setup properly. Type `echo $THEOS`. The result should be `home/user/theos`. `user` being your username. If it is empty, try setting up the variables again.**

Run these code blocks, and dont be alarmed by Ubuntu being in the archive name.

Theos:\
`git clone --recursive https://github.com/theos/theos.git $THEOS`

Toolchain:\
`curl -LO https://github.com/CRKatri/llvm-project/releases/download/swift-5.3.2-RELEASE/swift-5.3.2-RELEASE-ubuntu18.04.tar.zst`\
`TMP=$(mktemp -d)`\
`tar -xvf swift-5.3.2-RELEASE-ubuntu18.04.tar.zst -C $TMP`\
`mkdir -p $THEOS/toolchain/linux/iphone $THEOS/toolchain/swift`\
`mv $TMP/swift-5.3.2-RELEASE-ubuntu18.04/* $THEOS/toolchain/linux/iphone/`\
`ln -s $THEOS/toolchain/linux/iphone $THEOS/toolchain/swift`\
`rm -r swift-5.3.2-RELEASE-ubuntu18.04.tar.zst $TMP`

SDK:\
`curl -LO https://github.com/theos/sdks/archive/master.zip`\
`unzip master.zip`\
`rm -rf $THEOS/sdks`\
`mv iOS-SDKs-master/*.sdk $THEOS/sdks`\
`rm -r master.zip`\
`rm -rf iOS-SDKs-master`

Link libedit:\
`cd /usr/lib/`\
`sudo ln -s libedit.so.0.0.66 libedit.so.2` (If this fails, where the `66` is, put the highest number. you can see this with `ls /usr/lib | grep edit`.)

# Done! run theos!
`theos` or `$THEOS/bin/nic.pl`