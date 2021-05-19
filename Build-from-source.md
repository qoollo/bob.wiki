# Build bob from source

You'll need to 
[install the rust tools](
https://www.rust-lang.org/learn/get-started).
Bob requires nightly rust channel.

Then clone repository:
```
git clone https://github.com/qoollo/bob
```

Build bob with cargo:
```
cargo build --release
```

Executables will be stored in `target/release` directory.

You can also build bob with musl C standart library.

Firstly you need to add musl component:
```
rustup target add x86_64-unknown-linux-musl
```

Then build bob with cargo:
```
cargo build --release --target x86_64-unknown-linux-musl
```
Executables will be stored in 
`target/x86_64-unknown-linux-musl/release` directory.