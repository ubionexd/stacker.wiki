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

