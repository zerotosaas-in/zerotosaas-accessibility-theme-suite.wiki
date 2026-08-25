# ZeroToSaaS Accessibility Theme Suite

<p align="center">
  <img src="https://raw.githubusercontent.com/zerotosaas-in/zerotosaas-accessibility-theme-suite/main/media/icon.png" width="128" height="128" alt="ZeroToSaaS Accessibility Theme Suite" />
</p>

An enterprise-grade suite of **20 medically optimized, mathematically verified accessible Themes** (10 light + 10 night) for Google Antigravity IDE, Windsurf / Cascade, Visual Studio Code, Cursor, VSCodium, and OpenVSX.

Featuring an active **Semantic Cognitive Status System** (`Safe 🟢` → `Caution 🟡` → `Warning 🟠` → `Panic 🔴`), a built-in **Accessible Error Lens**, **Debounced High-Performance Decoration Engine**, **Universal Alternating Indent Shading**, and **Contextual File Adaptation** across 19+ programming languages, configurations, and documentation formats.

---

## Quick Start

1. **Install** from [Open VSX Marketplace](https://open-vsx.org/extension/zerotosaas-in/zerotosaas-theme) or search "ZeroToSaaS" in your IDE's Extensions panel
2. **Select a theme** via `Ctrl+K Ctrl+T` (or `Cmd+K Cmd+T` on macOS) and pick any of the 20 variants
3. **Configure features** in Settings (`Ctrl+,` → Extensions → ZeroToSaaS) — Error Lens, Status Badges, Indent Shading, Rest Reminder, and more

---

## Wiki Pages

### Guides

| Page                            | Description                                                                                                                                                                                      |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[Themes-Reference]]            | All 20 theme variants (10 light + 10 night) with canvas colors, chromatic identities, CVD mappings, and day/night auto-switch setup                                                              |
| [[Health-and-Ergonomics]]       | Ophthalmological rationale for light-mode-first design, pupil constriction optics, astigmatism halation elimination, age-graded ergonomics, CVD inclusivity, and the 20-20-20 clinical checklist |
| [[Security-and-Human-Firewall]] | Semantic Cognitive Status System (Safe/Caution/Warning/Panic), secret detection regexes, code-smell prevention, and granular scanner toggles                                                     |
| [[IDE-Features]]                | Built-in Error Lens with Git blame, debounced decoration engine, indent shading, log file audit trails, recommended typography, supported IDEs, and installation instructions                    |
| [[Cross-Platform]]              | Design token exports (CSS, Tailwind v3/v4, Figma/Style Dictionary) and terminal color schemes (iTerm2, Terminal.app, Windows Terminal, Alacritty, Kitty, Ghostty, Warp) for all 20 themes        |

### Reports & References

| Page                         | Description                                                                                                         |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| [[Validation]]               | Empirical quad-system validation report with figures (OkLCH, Paul Tol CVD, ColorBrewer, FM 100-Hue, WCAG AAA, APCA) |
| [[Roadmap]]                  | Remaining work: wellness layer, status bar widget, settings UI grouping, APCA gap remediation                       |
| [[License-and-Contributing]] | AGPLv3 license terms, AGPL header templates for 6 language families, and Contributor License Agreements (ICLA/CCLA) |

---

## External Resources

- **[Interactive Gallery & Live Playground](https://zerotosaas-in.github.io/zerotosaas-accessibility-theme-suite/docs/previews/gallery.html)** — Live in-browser theme showcase
- **[Open VSX Marketplace](https://open-vsx.org/extension/zerotosaas-in/zerotosaas-theme)** — Install the extension
- **[GitHub Releases](https://github.com/zerotosaas-in/zerotosaas-accessibility-theme-suite/releases)** — Download VSIX packages
- **[CHANGELOG](https://github.com/zerotosaas-in/zerotosaas-accessibility-theme-suite/blob/main/CHANGELOG.md)** — Full version history
- **[APCA Gap Catalogue](https://github.com/zerotosaas-in/zerotosaas-accessibility-theme-suite/blob/main/docs/data/apca-gaps.json)** — Machine-readable catalogue of 400 APCA contrast gaps

---

## Quad-System Compatibility

| System                 | Standard                     | Implementation                                                                                            |
| :--------------------- | :--------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **OkLCH Color Space**  | Modern Web / Design Standard | Perceptual lightness invariant (L ≈ 42%–45% keywords, L ≈ 98.5% canvas), zero glare (C ≤ 0.010)           |
| **Paul Tol CVD-Safe**  | SRON / Medical Research      | Photoreceptor wavelength isolation (ΔE ≥ 0.10) across Deuteranopia, Protanopia, and Tritanopia            |
| **ColorBrewer Scales** | Information Architecture     | Qualitative (nominal AST balance), Sequential (Indent guides 1–6), Diverging (Cognitive status alerts)    |
| **FM 100-Hue System**  | Clinical Ophthalmology       | 4-Quadrant optometric separation (0°–90° Alerts, 90°–180° Safe, 180°–270° Structure, 270°–360° Functions) |

Plus **APCA 0.0.98G** (WCAG 3.0 draft) L^c perceptual contrast scoring with soft-gate gap tracking. See [[Validation]] for full details.

---

## Development & Build

```bash
git clone https://github.com/zerotosaas-in/zerotosaas-accessibility-theme-suite.git
cd zerotosaas-accessibility-theme-suite
pnpm install
pnpm run build       # Generate all 20 themes + tokens + terminals + gallery
pnpm run validate    # Run WCAG AAA + APCA contrast validation
pnpm run package     # Build VSIX extension bundle
```

---

## License

This project is free software licensed under the **GNU Affero General Public License v3.0 (AGPLv3)**. See [[License-and-Contributing]] for details.
