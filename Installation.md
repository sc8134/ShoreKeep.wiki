# Installation

### Windows (easiest)

1. Go to the [Releases page](https://github.com/sc8134/ShoreKeep/releases)
2. Download the latest `Shorekeep-Setup-x.x.x.exe`
3. Run the installer

It installs for the current user only (no admin needed). After installing you’ll find it in the Start Menu.

Note: The installer is currently unsigned, so Windows SmartScreen might warn you the first time. That’s normal for now.

### Portable version

If you don’t want to install anything, you can also grab the portable build when available and just run the `.exe`.

### From source (for developers)

```bash
git clone https://github.com/sc8134/ShoreKeep.git
cd ShoreKeep
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS/Linux

pip install -e services/backend -e services/desktop