---
name: fontverdict
description: Generate a real TrueType font from parametric glyphs with a weight parameter, plus an SVG specimen sheet. Pure Rust binary, zero crates. Use when a user wants a custom font, logo lettering font, or font files generated headlessly.
---

# fontverdict

```bash
cargo build --release
./target/release/fontverdict --name MyFont --weight 90 --out MyFont.ttf --specimen specimen.svg
```

Weight 20 (thin) to 220 (black). Glyphs A-Z a-z 0-9 punctuation.
Honest limit: angular style, no kerning/hinting/ligatures yet.
