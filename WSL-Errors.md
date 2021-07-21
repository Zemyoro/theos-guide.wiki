# WSL Errors
Make sure to run all commands from the code blocks into terminal.

## Unable to locate package clang

`wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -`

`sudo apt-add-repository "deb http://apt.llvm.org/bionic/ llvm-toolchain-bionic-6.0 main"`

`sudo apt update && sudo apt install clang-6.0`