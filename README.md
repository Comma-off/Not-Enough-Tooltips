# Not Enough Tooltips for Horizon

[Not Enough Tooltips](https://modrinth.com/mod/notenoughtooltips) rewritten in Rust for
[Horizon](https://github.com/horizon-rust/horizon), a Minecraft: Java Edition client that doesn't run Java mods. The
Fabric mod is on the [`main`](https://github.com/Comma-off/Not-Enough-Tooltips/tree/main) branch.

When you change the item in your hand, a popup over the hotbar shows its enchantments, durability, damage, armour
values, potion effects or shulker box contents, and fades after three seconds. It's in English and Russian.

It doesn't work on [Horizon on PS4](https://github.com/Comma-off/Horizon-on-PS4) yet, which can't load separate code
mods.

## Building

You need [rustup](https://rustup.rs) and `cargo horizon-mod`, the mod tool in Horizon's repository
(`crates/cargo-horizon-mod`).

```sh
cargo horizon-mod build --wasm
```

Copy `target/horizon-mod/notenoughtooltips.hmod` into the game folder's `horizon-mods/`, and add the line
`mod.notenoughtooltips:true` to `horizon-mods.txt` beside `options.txt`.

A build runs only in versions of Horizon whose mod API matches the one named in `Cargo.toml`. If the game refuses it,
run `cargo horizon-mod update` and build again. `cargo test` tests the rules without the game.

## Differences from the Fabric mod

- The popup is lower, right over the armour bar: 52 pixels from the bottom of the screen instead of 80.
- Potions added by other mods show their name, not their effects.

## License

[MIT](LICENSE), as the Fabric mod.
