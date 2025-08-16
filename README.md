# 🔮 Photomancy

*Magical workflows for your Apple Photos library*

Photomancy is a Python CLI that wraps [osxphotos](https://github.com/RhetTbull/osxphotos) with elegant, wizard-themed commands for common photo management tasks.

## ✨ Spells

### 🔍 `divine` (aliases: `find`, `detect`, `scan`)
Discover photos where filename dates don't match Photos app dates - perfect for finding Tinybeans imports that need attention.

```bash
photomancy divine --date 2025-07-07           # Single date
photomancy divine --from 2025-07-01 --to 2025-07-31  # Date range  
photomancy divine --all --album "Family Trip" # Entire album
photomancy divine --format json > misaligned.json
```

### ⏰ `warp` (aliases: `fix`, `timewarp`)
Fix photo timestamps using osxphotos timewarp with confirmation prompts.

```bash
photomancy warp --uuids-file misaligned.json --dry-run
photomancy warp --uuid ABC123 --confirm
```

### 📦 `enchant` (aliases: `export`, `pack`) 
Export album structures to JSON for backup or migration.

```bash
photomancy enchant --output albums.json
photomancy enchant --album "Vacation 2025" --format json
```

### 🎭 `conjure` (aliases: `import`, `unpack`)
Import album structures from JSON into another Photos library.

```bash
photomancy conjure --input albums.json --dry-run
photomancy conjure --input albums.json --confirm
```

## 🛠 Installation

```bash
git clone https://github.com/yourusername/photomancy
cd photomancy
pip install -e .
```

## 🎯 Philosophy

- **Safety first**: Dry-run mode and confirmation prompts protect your precious memories
- **Readable output**: Rich tables and colored output make results clear
- **Flexible formats**: JSON for automation, tables for humans
- **Magical UX**: Whimsical command names with practical aliases

## ⚡ Quick Start

1. Find misaligned photos from last month:
   ```bash
   photomancy divine --from 2025-07-01 --to 2025-07-31 --format table
   ```

2. Export your "Best of 2025" album:
   ```bash
   photomancy enchant --album "Best of 2025" --output best2025.json
   ```

3. Fix timestamps with confidence:
   ```bash
   photomancy warp --uuids-file misaligned.json --dry-run  # Preview first
   photomancy warp --uuids-file misaligned.json --confirm  # Apply changes
   ```

Built with ❤️ for the sentimental value of your photo memories.