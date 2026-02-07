# Frequently Asked Questions (FAQ)

Common questions and solutions for VeriFlow IDE users.

---

## General Questions

### What is VeriFlow IDE?
VeriFlow IDE is an open-source integrated development environment for hardware description languages (Verilog, SystemVerilog) with support for various EDA tools and workflows.

### What operating systems are supported?
- ✅ **Linux** (Ubuntu, Fedora, Arch, etc.)
- ✅ **macOS** (10.15+)
- ✅ **Windows** (via WSL2 recommended)

### Is VeriFlow IDE free?
Yes! VeriFlow IDE is released under the MIT License and is completely free and open source.

### Can I use it for commercial projects?
Yes! The MIT License permits commercial use without restrictions.

---

## Installation Issues

### Q: "No module named 'PySide6'" error

**Solution:**
```bash
# Activate virtual environment (if using)
source venv/bin/activate

# Install/reinstall dependencies
pip install --upgrade -r requirements.txt

# Or install PySide6 directly
pip install PySide6
```

### Q: Qt platform plugin error on Linux

**Solution:**
```bash
# Install required Qt libraries
sudo apt install libxcb-xinerama0 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0

# For Wayland support
sudo apt install qtwayland5
```

### Q: Cannot launch VeriFlow IDE

**Check Python version:**
```bash
python3 --version  # Should be 3.8 or higher
```

**Verify installation:**
```bash
cd ~/code/veriflow-ide
ls -la  # Check files exist
python3 main.py  # Try running directly
```

---

## Tool Integration Issues

### Q: "iverilog: command not found"

**Solution:**
```bash
# Check if installed
which iverilog

# If not installed
sudo apt install iverilog        # Ubuntu/Debian
brew install icarus-verilog      # macOS
sudo dnf install iverilog        # Fedora
```

**Add to PATH if installed elsewhere:**
```bash
export PATH=$PATH:/path/to/iverilog/bin
# Add to ~/.bashrc to make permanent
```

### Q: "yosys: command not found"

**Solution:**
```bash
# Install Yosys
sudo apt install yosys           # Ubuntu/Debian
brew install yosys               # macOS

# Or build from source
git clone https://github.com/YosysHQ/yosys.git
cd yosys
make
sudo make install
```

### Q: GTKWave doesn't open waveforms

**Check installation:**
```bash
which gtkwave
gtkwave --version
```

**Install if missing:**
```bash
sudo apt install gtkwave         # Linux
brew install gtkwave             # macOS
```

**Verify VCD file exists:**
```bash
ls -lh *.vcd
# Should show your waveform file
```

### Q: Verilator linting not working

**Solution:**
```bash
# Install latest Verilator
sudo apt install verilator       # Ubuntu 22.04+

# Or from source for latest version
git clone https://github.com/verilator/verilator
cd verilator
autoconf && ./configure
make -j$(nproc)
sudo make install
```

---

## Compilation Errors

### Q: "syntax error" in valid Verilog code

**Check language standard:**
```bash
# Specify Verilog-2012
iverilog -g2012 design.v

# For SystemVerilog features
iverilog -g2012 -gassertions design.sv
```

### Q: Module not found during compilation

**Add include directories:**
```bash
iverilog -I./src -I./lib -o output.vvp testbench.v
```

**Check file paths:**
```verilog
// Use backticks for includes
`include "defines.v"

// Check relative paths are correct
```

### Q: Timing violations in synthesis

**Check constraints:**
```tcl
# In your .sdc file
create_clock -period 10.0 [get_ports clk]
set_input_delay 2.0 [all_inputs]
set_output_delay 2.0 [all_outputs]
```

**Optimize design:**
- Reduce critical path length
- Pipeline long combinational paths
- Increase clock period if possible

---

## Simulation Issues

### Q: Simulation produces no output

**Add display statements:**
```verilog
initial begin
    $monitor("Time=%0t value=%d", $time, signal);
end
```

**Check simulation time:**
```verilog
initial begin
    #1000;  // Run for 1000 time units
    $finish;
end
```

### Q: VCD file is empty or corrupt

**Ensure dumpvars is called:**
```verilog
initial begin
    $dumpfile("output.vcd");
    $dumpvars(0, testbench_module);  // 0 = dump all levels
end
```

**Check simulation completes:**
```verilog
initial begin
    #10000;  // Sufficient simulation time
    $finish;
end
```

### Q: "Format of data source not recognized" in GTKWave

**Use VCD instead of FST for compatibility:**
```verilog
// Change from
$dumpfile("output.fst");
// To
$dumpfile("output.vcd");
```

---

## File Tree & UI Issues

### Q: File tree doesn't show my files

**Refresh the view:**
- Press `F5` or refresh button
- Close and reopen the project

**Check file permissions:**
```bash
ls -la
# Files should be readable
```

### Q: Customization settings not saving

**Check configuration directory:**
```bash
# Linux
ls -la ~/.config/VeriFlow/

# macOS
defaults read com.veriflow.FileTreeSettings

# Ensure writable
chmod -R u+w ~/.config/VeriFlow/
```

### Q: Icons not changing after applying theme

**Solution:**
1. Click **Apply** in the customization dialog
2. Collapse and expand folders in the file tree
3. Or restart VeriFlow IDE

---

## Performance Issues

### Q: IDE is slow with large projects

**Optimize file tree:**
- Exclude build directories
- Use `.gitignore` patterns

**Reduce console output:**
- Limit $display statements
- Use selective $dumpvars

**Close unused editor tabs:**
- Keep only active files open

### Q: Synthesis takes too long

**Use hierarchical synthesis:**
```tcl
# In Yosys
read_verilog -defer design.v
hierarchy -check
```

**Enable parallel processing:**
```bash
# Multi-threaded Verilator
verilator --threads 4 design.v
```

---

## Project Management

### Q: How do I create a new project?

**Two methods:**

1. **GUI**: File → New Project
2. **Manual**:
```bash
mkdir -p ~/veriflow_projects/my_project
cd ~/veriflow_projects/my_project
mkdir src tb scripts
```

### Q: How do I import an existing project?

**Open the project directory:**
1. File → Open
2. Navigate to project root
3. Select folder

**Or open directly:**
```bash
cd existing_project
python ~/code/veriflow-ide/main.py
```

### Q: Can I use Git with VeriFlow IDE?

Yes! VeriFlow IDE is Git-friendly:

```bash
cd my_project
git init
git add .
git commit -m "Initial commit"
```

**Recommended `.gitignore`:**
```
*.vvp
*.vcd
*.out
*.log
build/
__pycache__/
*.pyc
.veriflow/cache/
```

---

## Error Messages

### Q: "QMainWindow: Undefined interface identifier"

**Update PySide6:**
```bash
pip install --upgrade PySide6
```

### Q: "Segmentation fault" on startup

**Reinstall Qt dependencies:**
```bash
# Linux
sudo apt install --reinstall qtbase5-dev qt6-base-dev

# Clear cache
rm -rf ~/.cache/VeriFlow/
```

### Q: "Permission denied" when running scripts

**Make scripts executable:**
```bash
chmod +x script.sh
# Or run with explicit interpreter
bash script.sh
```

---

## Advanced Topics

### Q: Can I add custom EDA tools?

Yes! Create a new tool class in `tools/`:

```python
# tools/my_tool.py
from .tool_base import ToolBase

class MyTool(ToolBase):
    def __init__(self):
        super().__init__(
            name="My Tool",
            executable="mytool"
        )
    
    def run(self, args):
        # Implementation
        pass
```

### Q: How do I contribute to VeriFlow IDE?

See [CONTRIBUTING.md](https://github.com/VishwatejaPalli/veriflow-ide/blob/main/CONTRIBUTING.md) for:
- Development setup
- Code style guidelines
- Pull request process
- Bug reporting

### Q: Where can I get help?

**Community support:**
- 💬 [GitHub Discussions](https://github.com/VishwatejaPalli/veriflow-ide/discussions) - Q&A and ideas
- 🐛 [Issue Tracker](https://github.com/VishwatejaPalli/veriflow-ide/issues) - Bug reports
- 📖 [Wiki](https://github.com/VishwatejaPalli/veriflow-ide/wiki) - Documentation

---

## Tips & Tricks

### Tip 1: Keyboard Shortcuts
- `Ctrl+S` - Save file
- `F7` - Compile
- `F8` - Simulate
- `Ctrl+F` - Find
- `F3` - Find next

### Tip 2: Quick Simulation
```bash
# Single command for compile + simulate
iverilog -o design.vvp design.v tb.v && vvp design.vvp
```

### Tip 3: Watch Mode
Use a file watcher for automatic recompilation:
```bash
# Install inotifywait
sudo apt install inotify-tools

# Watch for changes
while inotifywait -e modify design.v; do
    iverilog -o design.vvp design.v testbench.v
done
```

### Tip 4: Custom Aliases
Add to `~/.bashrc`:
```bash
alias vflow='python ~/code/veriflow-ide/main.py'
alias vsim='iverilog -g2012 -Wall'
alias vview='gtkwave'
```

---

## Still Having Issues?

If your question isn't answered here:

1. **Search existing issues**: https://github.com/VishwatejaPalli/veriflow-ide/issues
2. **Ask in Discussions**: https://github.com/VishwatejaPalli/veriflow-ide/discussions
3. **Report a bug**: Use our [bug report template](https://github.com/VishwatejaPalli/veriflow-ide/issues/new?template=bug_report.md)

**When reporting issues, include:**
- VeriFlow IDE version
- Operating system and version
- Python version
- Full error message
- Steps to reproduce

---

## Useful Resources

- **Verilog Tutorial**: http://www.asic-world.com/verilog/
- **SystemVerilog Guide**: https://www.chipverify.com/systemverilog/systemverilog-tutorial
- **Yosys Manual**: http://yosyshq.net/yosys/documentation.html
- **Icarus Verilog Guide**: http://iverilog.icarus.com/
- **GTKWave Manual**: http://gtkwave.sourceforge.net/

---

**Last Updated:** February 2026
