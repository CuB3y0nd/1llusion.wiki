Sometimes for whatever reason, installing eww from my installer fails, and what you have to do is do it manually, so follow these steps:

Open a terminal with `Alt + Super + Enter` then paste the command one by one.

```bash
git clone https://github.com/elkowar/eww && cd eww
cargo build --release --no-default-features --features x11
cd target/release
chmod +x eww
sudo install -m 755 "$HOME/eww/target/release/eww" -t /usr/bin
```

Ready `eww` now is installed try again pressing the `F1` key.

Reference: https://elkowar.github.io/eww/#building