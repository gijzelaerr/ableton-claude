# Ableton Claude

Control Ableton Live with Claude Code using the [AbletonMCP](https://github.com/ahujasid/ableton-mcp) plugin.

## Prerequisites

- Ableton Live 10 or newer
- [Claude Code](https://claude.ai/claude-code) CLI
- [uv](https://docs.astral.sh/uv/) package manager

## Installation

### 1. Install uv package manager

**macOS (Homebrew):**
```bash
brew install uv
```

**Other platforms:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Clone this repository

```bash
git clone https://github.com/gijzelaerr/ableton-claude.git
cd ableton-claude
```

### 3. Install the Ableton Remote Script

Copy the Remote Script to your Ableton User Remote Scripts folder:

**macOS:**
```bash
# Find your Ableton version (e.g., "Live 12.3.2")
ls ~/Library/Preferences/Ableton/

# Create the AbletonMCP folder and copy the script
mkdir -p ~/Library/Preferences/Ableton/Live\ <VERSION>/User\ Remote\ Scripts/AbletonMCP
cp AbletonMCP_Remote_Script/__init__.py ~/Library/Preferences/Ableton/Live\ <VERSION>/User\ Remote\ Scripts/AbletonMCP/
```

**Windows:**
```powershell
# Copy to one of these locations:
# %APPDATA%\Ableton\Live <VERSION>\Preferences\User Remote Scripts\AbletonMCP\
# or
# C:\ProgramData\Ableton\Live <VERSION>\Resources\MIDI Remote Scripts\AbletonMCP\

mkdir "%APPDATA%\Ableton\Live <VERSION>\Preferences\User Remote Scripts\AbletonMCP"
copy AbletonMCP_Remote_Script\__init__.py "%APPDATA%\Ableton\Live <VERSION>\Preferences\User Remote Scripts\AbletonMCP\"
```

Replace `<VERSION>` with your Ableton Live version (e.g., `12.3.2`).

### 4. Configure Ableton Live

1. Launch (or restart) Ableton Live
2. Go to **Preferences → Link, Tempo & MIDI**
3. In the **Control Surface** dropdown, select **AbletonMCP**
4. Set both **Input** and **Output** to **None**
5. You should see: "AbletonMCP: Listening for commands on port 9877"

## Usage

1. Make sure Ableton Live is running with AbletonMCP enabled
2. Start Claude Code in this project folder:
   ```bash
   claude
   ```
3. The MCP server will automatically connect when you ask Claude to interact with Ableton

### Example commands

- "What's the current tempo?"
- "Create a new MIDI track"
- "Add a Wavetable synth to track 1"
- "Create a 4-bar clip with a C major chord progression"
- "Start playback"

## Troubleshooting

- **Connection issues:** Restart both Claude Code and Ableton Live
- **MCP server not found:** Ensure you're running Claude Code from this project directory
- **Remote Script not appearing:** Verify the `__init__.py` file is in the correct `AbletonMCP` folder and restart Ableton

## Credits

- [AbletonMCP](https://github.com/ahujasid/ableton-mcp) by [@ahujasid](https://github.com/ahujasid)
