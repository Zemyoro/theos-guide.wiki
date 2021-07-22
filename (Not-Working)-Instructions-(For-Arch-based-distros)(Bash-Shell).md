Make sure to run all commands from the code blocks into terminal.

## THIS GUIDE DOES NOT WORK YET ([Disclaimer](https://github.com/Zemyoro/theos-guide/wiki))
## Enabling AUR (If not already enabled)

* Open: Add/Remove Software (pamac)
* Click: Top right 3 lines -> Preferences
* Click: Third Party or AUR
* Enable: Enable AUR Support

## Install required packages

`sudo pacman -S curl perl nano clang ncurses libedit libz3`


## Setting up THEOS Environment variable

`echo "export THEOS=~/theos" >> ~/.profile`

`echo "export THEOS=~/theos" >> ~/.bashrc`

`echo "export PATH=$THEOS/bin:$PATH" >> ~/.bashrc`

`echo "alias theos=$THEOS/bin/nic.pl" >> ~/.bashrc`

Optional: `echo "export THEOS_DEVICE_IP=yourdeviceIP" >> ~/.bashrc`

Note: Replace `yourdeviceIP` with your jailbroken device IP.

Restart the terminal before running the commands below

## Clone THEOS

`git clone --recursive https://github.com/theos/theos.git $THEOS`

`nano $THEOS/vendor/lib/CydiaSubstrate.framework/CydiaSubstrate.tbd` then on line 3, change`iphoneos` to `ios`.

Then, `ctrl + x`, press `y`, then press `enter`

## Get the toolchain


`curl -LO https://github.com/sbingner/llvm-project/releases/download/v10.0.0-1/linux-ios-arm64e-clang-toolchain.tar.lzma`

`xz -d linux-ios-arm64e-clang-toolchain.tar.lzma`

`tar -xvf linux-ios-arm64e-clang-toolchain.tar`

`mkdir -p $THEOS/toolchain/linux/iphone`

`mv ios-arm64e-clang-toolchain/* $THEOS/toolchain/linux/iphone/`

`rm -r ios-arm64e-clang-toolchain linux-ios-arm64e-clang-toolchain.tar`

## Get iOS SDKs

`curl -LO https://github.com/xybp888/iOS-SDKs/archive/master.zip`

`unzip master.zip`

`mv iOS-SDKs-master/*.sdk $THEOS/sdks`

`rm -r master.zip`

`rm -rf iOS-SDKs-master`

## We're Done! Let's run theos

`$THEOS/bin/nic.pl`
or
`theos`
