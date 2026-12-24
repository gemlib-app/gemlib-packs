# Gemlib Starter Packs & Open Test Libraries (`gemlib-packs`)

> **100% open-licensed, commercially safe** test libraries and `.gbpack` resource bundles for **[Gemlib](https://gemlib.app)** — icons, Google Fonts, CC0 sound effects, PBR textures, NASA video/audio kits, interconnected Obsidian vaults, and AI agent starter templates.

Choose the option that fits your bandwidth and testing goal:

---

## Option 1: Full 12,353-Asset Stress-Test Library (`5.27 GiB` · Cloudflare R2 Direct Download)

Want to benchmark Gemlib's instant FTS5 search, 60fps masonry gallery, multi-window drag, 5-mode organization, and 10 Smart Directories at real-world scale? Download the complete audited **Gemlib Showcase** library hosted on **Cloudflare R2** (high-speed direct download, no multipart archive splitting):

| Archive | Resources | Types & Modes | Size | SHA-256 | Direct Download |
| --- | ---: | --- | :---: | --- | --- |
| **`Gemlib-Showcase-12k-en.zip`** | **12,353** | All 9 types · 5 modes · 10 Smart Directories · 373 Obsidian Notes | `5.27 GiB` | [`sha256`](https://download.gemlib.app/packs/Gemlib-Showcase-12k-en.zip.sha256) (`49d35b09eaf7…`) | **[Download from Cloudflare R2](https://download.gemlib.app/packs/Gemlib-Showcase-12k-en.zip)** |

### Quick Start (Option 1)
1. Install **Gemlib** for macOS or Windows (15-day full-featured free trial, no email required): https://gemlib.app/download
2. Unzip `Gemlib-Showcase-12k-en.zip` anywhere on disk.
3. In Gemlib, click **Open Existing Library…** and select `Gemlib Showcase.gblibrary`.
4. *(Tip)* Enable **Sound Effects** in **Settings ▸ Types** to browse all 1,223 included SFX alongside the default 8 types.

---

## Option 2: Lightweight Starter Library & Modular `.gbpack` Bundles (GitHub Releases `v1.0.0`)

Prefer a fast download to test core workflows immediately, or want to drop specific open-licensed asset packs into your own Gemlib library? Every file below is hosted directly on **[GitHub Releases (v1.0.0)](https://github.com/gemlib-app/gemlib-packs/releases/tag/v1.0.0)** and verified via official `gemlib gbpack-export --exportMode share` + round-trip `gemlib gbpack-import`:

### A. Lightweight Out-of-the-Box Test Library (Ready to Open)

| Archive | Resources | Breakdown | Size | Download |
| --- | ---: | --- | :---: | --- |
| **[`Gemlib-Starter-Showcase-en.zip`](packs/starter-showcase-library/README.md)** | **3,310** | graphic: 1,984, web: 510, note: 373, sound-effect: 185, image: 85, audio: 70, font: 49, document: 30, video: 24 + Collections + Favorites + 4 Smart Directories | `665.0 MiB` | **[Download (665 MiB)](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/Gemlib-Starter-Showcase-en.zip)** |

*(Zero third-party brand logos — pure `CC0-1.0`, `Public Domain`, `MIT`, `ISC`, and `SIL OFL 1.1` assets.)*

### B. Modular `.gbpack` Resource Packs & Starter Kits

| Pack | Format | Size | License | Download |
| --- | :---: | :---: | :---: | --- |
| **[Open-Source UI SVG Icons Pack (1,984 Icons)](packs/open-ui-svg-icons/README.md)** | `types` `.gbpack` | `32.0 MiB` | `MIT / ISC` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-open-ui-svg-icons.gbpack) |
| **[Free Commercial Fonts Starter Pack (1,372 Google Fonts)](packs/free-commercial-fonts/README.md)** | `types` `.gbpack` | `300.9 MiB` | `SIL OFL 1.1 / Apache-2.0` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-free-commercial-fonts.gbpack) |
| **[CC0 Sound Effects Library (1,223 SFX)](packs/cc0-sfx-library/README.md)** | `types` `.gbpack` | `194.0 MiB` | `CC0-1.0 / Public Domain` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-cc0-sfx-library.gbpack) |
| **[CC0 PBR Textures & Materials Pack (599 Maps)](packs/cc0-pbr-textures/README.md)** | `types` `.gbpack` | `832.8 MiB` | `CC0-1.0` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-cc0-pbr-textures.gbpack) |
| **[Interactive Audio & UI Project Kit (220 Mixed Assets)](packs/interactive-audio-ui-kit/README.md)** | `directory` `.gbpack` | `139.8 MiB` | `CC0-1.0 / MIT / ISC / SIL OFL 1.1` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-interactive-audio-ui-kit.gbpack) |
| **[Cosmos Documentary Production Kit (174 Mixed Assets)](packs/cosmos-documentary-kit/README.md)** | `directory` `.gbpack` | `404.9 MiB` | `Public Domain / CC0-1.0` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-cosmos-documentary-kit.gbpack) |
| **[Obsidian Open Studio Knowledge Vault (373 Linked Notes)](packs/obsidian-studio-vault/README.md)** | Obsidian Vault `.zip` | `8.4 MiB` | `CC0-1.0` | [Download](https://github.com/gemlib-app/gemlib-packs/releases/download/v1.0.0/gemlib-obsidian-studio-vault.zip) |
| **[AI Agent Skills, Prompts & `DESIGN.md` Starter Kit](packs/ai-agent-starter-kit/README.md)** | Git folder (drag-and-drop) | `< 1 MiB` | `CC0-1.0 / MIT` | [Browse in Repo](packs/ai-agent-starter-kit/) |

### How to Import Any `.gbpack`
- **Desktop GUI**: Drag a `.gbpack` file into Gemlib (or use **Import ▸ Import Package (`.gbpack`)…** in the matching mode: `Types` mode for single-type packs, `Directory` mode for project kits).
- **CLI / MCP**:
  ```bash
  # Example: import a Types-mode pack into Graphics
  printf '{"mode":"types","targetNodeId":"type-graphic","sourcePath":"./gemlib-open-ui-svg-icons.gbpack"}' \
    | gemlib gbpack-import --library "/path/to/My.gblibrary" --input -

  # Example: import a Directory-mode project kit
  printf '{"mode":"directory","sourcePath":"./gemlib-interactive-audio-ui-kit.gbpack"}' \
    | gemlib gbpack-import --library "/path/to/My.gblibrary" --input -
  ```

Verify checksums anytime against [`SHA256SUMS.txt`](SHA256SUMS.txt):
```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

---

## License Compliance & Verification

Every bundled asset was strictly audited to allow **only clear, redistributable, commercially usable open licenses**: `CC0-1.0`, `Public Domain`, `MIT`, `ISC`, `Apache-2.0`, and `SIL OFL 1.1`. Zero `CC BY`, `CC BY-NC`, `CC BY-SA`, `GPL`, or non-redistributable stock-platform files (Unsplash, Pexels, Pixabay, Envato, Adobe Stock) are included.

- Complete license breakdown & 23-source ledger: **[`LICENSES.md`](LICENSES.md)**
- Full third-party copyright notices (including **all 1,331 Google Fonts families**, SIL OFL 1.1 text, and all MIT/ISC/Apache-2.0 notices): **[`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt)**
- **Project Gutenberg™ verification**: All **165 / 165** public-domain works (`112 .txt` + `53 .epub`) in the 12k Showcase Library retain the complete, unmodified Project Gutenberg™ License (`Sections 1–5`) and are distributed strictly free of charge.

## Trademark & Brand Rights Disclaimer

Certain icon collections in the full 12,353-asset Showcase Library — specifically **svgl** (750 SVG icons), **Dashboard Icons PNG** (320 PNG icons), and **Cryptocurrency Icons PNG** (459 PNG icons) — depict third-party product, software, protocol, or company marks, and **Project Gutenberg** works carry the Project Gutenberg™ mark.

- **No Trademark Rights Granted**: The open-source licenses (`MIT`, `Apache-2.0`, `CC0-1.0`) apply strictly to the digital file artwork/packaging and **do not grant any trademark rights** in third-party brand names or logos.
- **Ownership**: All brand names, product names, logos, and registered trademarks remain the exclusive property of their respective owners.
- **Purpose**: These assets are included strictly for non-endorsing software demonstration, UI testing, and visual identification. Inclusion does not imply affiliation with, sponsorship by, or endorsement from any brand owner.
- **Rights-Holder Removal Requests**: If you are a trademark or copyright holder and would like any asset removed from this repository or from our R2 download mirror, please email **`support@gemlib.app`** with the asset filename or identifier; we will remove it promptly.

*(Note: All modular `.gbpack` packs and the Lightweight Starter Showcase Library under Option 2 exclude the 3 brand-logo icon collections completely.)*

## Contributing & Links

- Contributing a pack: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Gemlib Website & Free Trial: https://gemlib.app
- `.gbpack` Documentation: https://gemlib.app/docs/en/importing/websites-and-packs/
- Gemlib MCP Server: https://github.com/gemlib-app/gemlib-mcp
- Gemlib Agent Skill: https://github.com/gemlib-app/gemlib-agent-skill
