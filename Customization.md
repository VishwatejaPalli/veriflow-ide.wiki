# Customization

Personalize VeriFlow IDE with themes, icons, and preferences.

---

## File Tree Customization

VeriFlow IDE features a powerful file tree customization system with preset themes and custom options.

### Access Customization

**Right-click** on the file tree → **Customize Icons**

Or use the toolbar button (if available).

---

## Preset Themes

Choose from three carefully designed preset themes:

### 1. Modern Blue (Default)
Professional blue color scheme perfect for extended work sessions.

**Colors:**
- **Verilog/SystemVerilog**: Blue (#2196F3)
- **Scripts**: Teal (#009688)
- **Folders**: Blue (#1976D2)
- **Style**: Badge
- **Shape**: Rounded Rectangle

### 2. Vibrant
High-contrast, colorful theme for better visual distinction.

**Colors:**
- **Verilog/SystemVerilog**: Purple (#9C27B0)
- **Scripts**: Orange (#FF9800)
- **Folders**: Pink (#E91E63)
- **Style**: Gradient
- **Shape**: Circle

### 3. Minimal
Clean, subdued theme with flat design for distraction-free coding.

**Colors:**
- **Verilog/SystemVerilog**: Gray (#607D8B)
- **Scripts**: Blue-Gray (#546E7A)
- **Folders**: Gray (#757575)
- **Style**: Flat
- **Shape**: Square

---

## Custom Icon Configuration

### Icon Styles

#### Badge Style
Text labels ("V", "SV", "PY") on colored backgrounds with borders.
- **Use case**: Maximum clarity and file type recognition
- **Best for**: Large projects with many file types

#### Flat Style
Solid colored icons with minimal decoration.
- **Use case**: Clean, modern appearance
- **Best for**: Users who prefer simplicity

#### Gradient Style
Linear gradient fills from light to dark.
- **Use case**: Visually appealing, dimensional look
- **Best for**: Aesthetic-focused workflows

### Icon Shapes

#### Rounded Rectangle (Default)
Balanced, friendly appearance with rounded corners.
- **Use case**: General purpose, professional look
- **Radius**: 4px

#### Circle
Distinctive circular icons.
- **Use case**: Maximum visual distinction
- **Note**: Works well with badge and gradient styles

#### Square
Sharp, grid-aligned square icons.
- **Use case**: Compact, technical appearance
- **Best for**: Minimal or flat styles

---

## Color Customization

### HDL File Icons (Verilog/SystemVerilog)
Default: Blue (#2196F3)

**Recommended colors:**
- Blue: `#2196F3` - Professional, technical
- Purple: `#9C27B0` - Creative, distinctive
- Green: `#4CAF50` - Natural, hardware-oriented
- Red: `#F44336` - High visibility, critical files

### Script File Icons (Python, Shell, TCL)
Default: Teal (#009688)

**Recommended colors:**
- Teal: `#009688` - Technical, scripting
- Orange: `#FF9800` - Automation scripts
- Yellow: `#FFC107` - Build/test scripts
- Cyan: `#00BCD4` - Utility scripts

### Folder Icons
Default: Blue (#1976D2)

**Recommended colors:**
- Blue: `#1976D2` - Standard, professional
- Pink: `#E91E63` - Important directories
- Gray: `#757575` - Minimal, subdued
- Green: `#388E3C` - Source directories

**Note:** Folder icons maintain their traditional folder shape regardless of icon style/shape settings. Only the color changes.

---

## Configuration Storage

All customization settings are automatically saved using Qt's QSettings API:

**Linux**: `~/.config/VeriFlow/FileTreeSettings.conf`  
**macOS**: `~/Library/Preferences/com.veriflow.FileTreeSettings.plist`  
**Windows**: Registry under `HKEY_CURRENT_USER\Software\VeriFlow\FileTreeSettings`

Settings persist across IDE restarts.

---

## Live Preview

The customization dialog includes a **live preview** showing sample icons:
- `design.v` - Verilog file icon
- `testbench.sv` - SystemVerilog file icon
- `script.py` - Python script icon
- `src/` - Folder icon

Changes apply immediately in the preview, allowing you to experiment before applying.

---

## Resetting to Defaults

To restore default settings:

1. Open **Customize Icons** dialog
2. Select **Modern Blue** preset theme
3. Click **Apply**

Or manually delete the configuration file:
```bash
# Linux
rm ~/.config/VeriFlow/FileTreeSettings.conf

# macOS
defaults delete com.veriflow.FileTreeSettings

# Windows PowerShell
Remove-Item 'HKCU:\Software\VeriFlow\FileTreeSettings'
```

---

## Editor Preferences

### Syntax Highlighting

VeriFlow IDE provides syntax highlighting for:
- **Verilog** (`.v`)
- **SystemVerilog** (`.sv`)
- **VHDL** (`.vhd`, `.vhdl`)
- **SPICE** (`.cir`, `.sp`)
- **Python** (`.py`)
- **TCL** (`.tcl`)
- **Verilog-A** (`.va`)

Colors are automatically selected based on Qt's color scheme.

### Font Settings

Edit font preferences in the editor (future enhancement):
- Font family
- Font size
- Tab width
- Line spacing

---

## Console Customization

### Console Themes

The integrated console supports:
- Standard output (black text)
- Error messages (red text)
- Warnings (orange text)
- Success messages (green text)

### Console Font

Monospace fonts recommended:
- **Ubuntu Mono**
- **Fira Code**
- **JetBrains Mono**
- **Consolas** (Windows)
- **Menlo** (macOS)

---

## Keyboard Shortcuts

Customize shortcuts (future enhancement) for:
- File operations
- Build commands
- Navigation
- Search and replace
- Tool execution

---

## Toolbar Customization

### Current Toolbar Actions
- **Compile** - Run compiler (iverilog/verilator)
- **Simulate** - Execute simulation (vvp)
- **Synthesize** - Run synthesis (yosys)
- **View Waveforms** - Open GTKWave
- **View Schematic** - Display synthesis output
- **Clear Console** - Clear output window

---

## Project Settings

### Project-Specific Configuration

Create a `.veriflow` directory in your project root:

```bash
my_project/
├── .veriflow/
│   ├── project.json      # Project metadata
│   ├── tools.json        # Tool configurations
│   └── custom.json       # Custom settings
├── src/
├── tb/
└── scripts/
```

### Example: tools.json
```json
{
  "iverilog": {
    "flags": ["-g2012", "-Wall"],
    "include_dirs": ["src/", "lib/"],
    "defines": ["SIMULATION=1"]
  },
  "yosys": {
    "top_module": "top",
    "script": "scripts/synth.ys"
  }
}
```

---

## Color Picker Tips

When customizing colors in the dialog:

1. **Click the color button** to open the color picker
2. **Use the color wheel** for hue selection
3. **Adjust lightness/saturation** with the square selector
4. **Enter hex values** directly: `#RRGGBB`
5. **Pick from screen** (if supported by your OS)

### Accessible Color Combinations

For users with color vision deficiency:

**High contrast options:**
- Blue `#0000FF` + Orange `#FF8800`
- Purple `#8800FF` + Yellow `#FFCC00`
- Red `#FF0000` + Green `#00AA00` (avoid if red-green CVD)

**Colorblind-friendly palette:**
- Blue: `#0173B2`
- Orange: `#DE8F05`
- Green: `#029E73`
- Purple: `#CC78BC`

---

## Advanced Customization

### Custom Icon Provider

For developers wanting to extend the icon system:

Edit `gui/file_tree.py`:

```python
class ProjectIconProvider(QFileIconProvider):
    def icon(self, info):
        # Add custom logic here
        if info.suffix() == '.your_extension':
            return self._create_custom_icon()
        return super().icon(info)
```

### Custom File Extensions

Add support for new file types:

```python
# In ProjectIconProvider._get_icon_colors()
self.extension_map = {
    '.v': 'verilog',
    '.sv': 'systemverilog',
    '.your_ext': 'custom_type',  # Add here
    # ...
}
```

---

## Theme Gallery

### Community Themes

Share your custom themes! Template:

```markdown
## My Custom Theme Name
**Author:** Your Name
**Description:** Brief description

**Settings:**
- HDL Color: `#RRGGBB`
- Script Color: `#RRGGBB`
- Folder Color: `#RRGGBB`
- Icon Style: Badge/Flat/Gradient
- Icon Shape: Rounded/Circle/Square

**Screenshot:** [Optional image link]
```

Submit your theme to the [Discussions](https://github.com/VishwatejaPalli/veriflow-ide/discussions) page!

---

## Next Steps

- ✅ Experiment with different themes and styles
- ✅ Create your own custom color scheme
- ✅ Share your themes with the community
- ✅ Check [FAQ](FAQ) for customization troubleshooting
