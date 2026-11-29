# Spanish (ISO Int)

A **Spanish keyboard layout for standard ISO hardware** (105 keys, with the ISO key left of Z). It optimizes everyday Spanish for **Spain and Latin America** on the form factor already common in those markets, so writing and coding stay comfortable and consistent on the same board.

ISO is the usual keyboard geometry in Europe and in much of the Spanish-speaking world. The project starts as a **software layout** and already has a **physical keycap template** (legend kit) so the same map can be printed on Cherry-profile caps for ISO boards.

System name: **Spanish (ISO Int)**. Layout id: `esiso`. Desktop bar indicator: **ESISO**.

Related: [Spanish (ANSI)](https://github.com/monbuco/spanish-keyboard-layout-ansi) for standard ANSI hardware.

| Platform | Files | Guide |
|---|---|---|
| Linux (XKB) | [`linux/xkb/`](linux/xkb/) | [`linux.md`](linux.md) |
| Windows | [`windows/esiso.klc`](windows/esiso.klc) | [`windows.md`](windows.md) |
| macOS | build with Ukelele | [`macos.md`](macos.md) |
| Physical keycaps | [Yuzu ESISO set](https://yuzukeycaps.com/c/b64f62a1-345e-47ac-9989-c7e3e8a26892) | [Physical keycaps](#physical-keycaps-yuzu) |

## Why this layout

The goal is a **Spanish-first ISO map** that balances **prose and coding** on one board for **Spain and LATAM**. Dead `´` `¨` sit on the letter row next to `p` (same row as `e` `i` `o` `u`), so accented vowels stay on one horizontal path; `ñ` stays off AltGr. Closing `!` `?` are unshifted to the right of `0`, with opening `¡` `¿` on AltGr of those keys and `+` `*` on Shift. Coding also gets `{` `}` unshifted (and `[` `]` on Shift) on the home row next to `ñ`, and path/pipe symbols nearby—so you write and program without switching layouts.

It also targets a wider regional context. **Portuguese**, **Catalan**, **Dutch**, and **French** are used in South America and among Spain’s European neighbours; covering their common letters and digraphs (`ç`, `æ` `œ`, the Portuguese dead accents clustered on the `´` key, and the shared Latin diacritic set) keeps one board useful across that neighbourhood.

**International scientific and financial notation** sits on the AltGr layers (operators, Greek letters, arrows, currencies, and related symbols), and the diacritics needed for **pinyin** and **IAST** are available for academic work.

## Goals

- Work on a **standard ISO** keyboard used in Spain and Latin America.
- Balance **Spanish prose and coding**: accents on the vowel row (R2); `ñ` and brackets on the home row (R3); common operators nearby without long reaches.
- Make **`!` `?`** easy unshifted; AltGr `¡` on `!` and AltGr `¿` on `?`; `+` `*` on Shift of those keys.
- Stay practical for **Portugal / Brazil** (`ç`, dead `~` on AltGr of `´`, dead `^` `` ` `` on AltGr+Shift), **France** (`æ` `œ`), **Catalan**, and **Dutch**, alongside Spanish.
- Expose **scientific and financial** notation on AltGr layers.
- Provide the **diacritics needed for pinyin and IAST** (macron, caron, dot above, dot below, and the usual acute / grave / diaeresis set).

Letter row stays QWERTY. Map essentials (see layers below):

- Dead `´` `¨` on the two keys right of `p` (vowel row); dead `~` on AltGr of `´`; `'` `"` on the next key (AltGr `×`)
- `ñ` `Ñ` on the home row; `{` `}` unshifted and `[` `]` on Shift on the two keys right of `ñ`; AltGr `¬` `©` on those keys
- `/` `\` on the ISO key left of Z; `|` on AltGr of that key; `÷` on AltGr+Shift of that key
- `!` `?` to the right of `0`; Shift `+` `*` on those keys; AltGr `¡` on `!` and AltGr `¿` on `?`
- Shift of `1` is `&`; Shift of `6`/`7` are `(` `)`; AltGr of `6`/`7` are `′` `″`; Shift of `8`/`9` are `<` `>`; AltGr of `8`/`9` are `≤` `≥`; Shift of `0` is `=`
- `ç` `Ç` on AltGr+C / AltGr+Shift+C; `æ` `œ` on AltGr+A / AltGr+O
- Dead `` ` `` and `^` on AltGr+Shift of `´` and `'` (Portuguese); `€` on AltGr+5

## Layers

### Normal

```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬─────────┐
│ ` │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 0 │ ! │ ? │ ◄─────  │
├───┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬───────┤
│ Tab │ q │ w │ e │ r │ t │ y │ u │ i │ o │ p │ ´ │ ' │ Enter │
├─────┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴─┐     │
│ Caps │ a │ s │ d │ f │ g │ h │ j │ k │ l │ ñ │ { │ } │     │
├────┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴───┴─────┤
│Shft│ / │ z │ x │ c │ v │ b │ n │ m │ , │ . │ - │   Shift    │
└────┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴────────────┘
```

### Shift

```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬─────────┐
│ ~ │ & │ @ │ # │ $ │ % │ ( │ ) │ < │ > │ = │ + │ * │ ◄─────  │
├───┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬───────┤
│ Tab │ Q │ W │ E │ R │ T │ Y │ U │ I │ O │ P │ ¨ │ " │ Enter │
├─────┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴─┐     │
│ Caps │ A │ S │ D │ F │ G │ H │ J │ K │ L │ Ñ │ [ │ ] │     │
├────┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴───┴─────┤
│Shft│ \ │ Z │ X │ C │ V │ B │ N │ M │ ; │ : │ _ │   Shift    │
└────┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴────────────┘
```

### AltGr

```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬─────────┐
│ ^ │ º │ ª │ · │ ¢ │ € │ ′ │ ″ │ ≤ │ ≥ │ ° │ ¡ │ ¿ │ ◄─────  │
├───┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬───────┤
│ Tab │ ∞ │ ω │ ε │ ρ │ τ │ ← │ → │ ∫ │ œ │ π │ ~ │ × │ Enter │
├─────┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴─┐     │
│ Caps │ æ │ σ │ δ │ φ │ γ │ θ │ ↓ │ ∂ │ λ │ ‰ │ ¬ │ © │     │
├────┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴───┴─────┤
│Shft│ | │ « │ » │ ç │ ∇ │ β │ ν │ μ │ ≈ │ ̣  │ ≠ │   Shift    │
└────┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴────────────┘
```

### AltGr + Shift

```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬─────────┐
│ ⁺ │ ¹ │ ² │ ³ │ ⁴ │ ⁵ │ ⁶ │ ⁷ │ ⁸ │ ⁹ │ ⁰ │ ± │ ⸮ │ ◄─────  │
├───┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬───────┤
│ Tab │ § │ ₩ │ Ω │ ® │ ™ │ ¥ │ ॐ │ ₹ │ Œ │ ∏ │ ` │ ^ │ Enter │
├─────┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴┬──┴─┐     │
│ Caps │ Æ │ ∑ │ Δ │ ƒ │ Γ │ α │ ↑ │ ¶ │ ₺ │ ‱ │ ¯ │ ˇ │     │
├────┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴───┴─────┤
│Shft│ ÷ │ “ │ ” │ Ç │ £ │ ₿ │ ₁ │ ₂ │ ₃ │ ˙ │ √ │   Shift    │
└────┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴────────────┘
```

## Usage notes

- **Dead keys:** `´`, `¨` on the keys right of `p` (vowel row). AltGr on `´` is dead tilde `~` (Portuguese `ã` `õ`). AltGr+Shift on `´` is dead grave `` ` `` (for `à`); AltGr+Shift on `'` is dead circumflex `^` (for `â` `ê` `ô`). Also: macron `¯`, caron `ˇ` on AltGr+Shift of `{` `}`, and dots `̣` / `˙`. Press the accent, then the letter (or space for the accent alone).
- **Literals on `` ` ``:** base `` ` ``, Shift `~`, and AltGr `^` are all literal (not dead). Dead `^` is only AltGr+Shift+`'`.
- **Portuguese:** AltGr+`´` then `a`/`o` → `ã`/`õ`; AltGr+Shift+`´` then `a` → `à`; AltGr+Shift+`'` then `a`/`e`/`o` → `â`/`ê`/`ô`. `ç` is AltGr+C.
- **AltGr** is Right Alt (Option on macOS).
- **Prose vs coding:** Accents on the vowel row next to `p`; brackets `{` `}` / `[` `]` on the home row next to `ñ` (AltGr `¬` `©` there). On `!` `?`: Shift `+` `*`, AltGr `¡` `¿`. `/` `\` `|` on the ISO key left of Z; `&` on Shift+`1`; `(` `)` on Shift+`6`/`7`; `<` `>` / `≤` `≥` on Shift/AltGr of `8`/`9`; `=` on Shift+`0`. `×` on AltGr+`'`; `÷` on AltGr+Shift+`/`.

## Physical keycaps (Yuzu)

Custom Cherry keycaps for ESISO are shared on [Yuzu](https://yuzukeycaps.com/c/b64f62a1-345e-47ac-9989-c7e3e8a26892). Open that link to fork the set, change colours, or edit legends before ordering.

The published template uses an **Ubuntu** logo on Super. Change that key to match your OS:

- **Linux / Ubuntu** — keep the Ubuntu mark, or use a generic Super / Tux legend
- **Windows** — Windows logo on Super / Win
- **macOS** — Command (⌘) and Option keys instead of Super / AltGr where your board needs them

Anyone can reuse the kit as a starting point; only the modifier legends usually need to change per platform.

## Quick install (Linux)

```bash
mkdir -p ~/.config/xkb/symbols ~/.config/xkb/rules
cp linux/xkb/symbols/esiso ~/.config/xkb/symbols/esiso
cp linux/xkb/rules/evdev.xml ~/.config/xkb/rules/evdev.xml
```

If `~/.config/xkb/rules/evdev.xml` already exists, do not replace it: add the `<layout>` block from this repo inside `<layoutList>`.

**Log out and back in.** In GNOME, open **Spanish** (language) and choose **Spanish (ISO Int)**. Full steps: [`linux.md`](linux.md).


## Upstream

The long-term path for Ubuntu and other distros is a submission to [xkeyboard-config](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config). Windows and macOS keep their platform-native packages beside the XKB sources.
