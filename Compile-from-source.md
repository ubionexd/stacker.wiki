If you want to compile stacker from its source code, you can easily do that.  
To do that, make sure Rust is installed on your system (and all of its dependencies to build rust code), clone the repository, and build the executable.  

If you need platform specific help, please look for it down below. If you can't find any for your platform, please [create an issue](https://github.com/ubionexd/stacker/issues/new).

### Android
**To compile stacker to Android you will need:**
- An Android phone
- Termux installed on your Android phone

**Steps to compile stacker on Android:**
1. Open Termux and install `git` and `rust` with: `pkg install git rust`
2. Clone the repository: `git clone https://github.com/ubionexd/stacker`
3. Go to the directory of stacker using: `cd stacker`
4. Run `cargo build --release`
5. Done! Your built executable of stacker can be found in `./target/release`, named `stacker`

