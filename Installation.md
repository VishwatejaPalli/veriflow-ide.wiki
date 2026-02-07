# Installation Guide

This guide will help you set up VeriFlow IDE on your system.

## System Requirements

### Operating Systems
- ✅ **Linux** (Ubuntu 20.04+, Fedora, Arch, etc.)
- ✅ **macOS** (10.15+)
- ✅ **Windows** (10/11 with WSL2 recommended)

### Python Requirements
- **Python 3.8+** (Python 3.10+ recommended)
- **pip** package manager

### Disk Space
- ~500 MB for VeriFlow IDE and dependencies
- Additional space for EDA tools (varies by tool)

---

## Step 1: Install Python Dependencies

### On Ubuntu/Debian
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv git
```

### On Fedora
```bash
sudo dnf install python3 python3-pip git
```

### On macOS
```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python3 git
```

### On Windows (WSL2)
```bash
# Install WSL2 Ubuntu from PowerShell (as Administrator)
wsl --install

# Inside WSL Ubuntu terminal
sudo apt update
sudo apt install python3 python3-pip python3-venv git
```

---

## Step 2: Clone VeriFlow IDE

```bash
# Choose your installation directory
cd ~
mkdir -p code
cd code

# Clone the repository
git clone https://github.com/VishwatejaPalli/veriflow-ide.git
cd veriflow-ide
```

---

## Step 3: Set Up Python Virtual Environment (Recommended)

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # Linux/macOS
# OR
.\venv\Scripts\activate   # Windows
```

---

## Step 4: Install VeriFlow IDE Dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

**Requirements include:**
- `PySide6` - Qt6 Python bindings for UI
- `matplotlib` - Plotting and visualization
- `numpy` - Numerical operations

---

## Step 5: Install EDA Tools (Optional)

VeriFlow IDE integrates with various EDA tools. Install the ones you need:

### Icarus Verilog (Simulation)
```bash
# Ubuntu/Debian
sudo apt install iverilog

# macOS
brew install icarus-verilog

# Fedora
sudo dnf install iverilog
```

### GTKWave (Waveform Viewer)
```bash
# Ubuntu/Debian
sudo apt install gtkwave

# macOS
brew install gtkwave

# Fedora
sudo dnf install gtkwave
```

### Yosys (Synthesis)
```bash
# Ubuntu/Debian
sudo apt install yosys

# macOS
brew install yosys

# Fedora
sudo dnf install yosys
```

### Verilator (Simulation & Linting)
```bash
# Ubuntu/Debian (20.04+)
sudo apt install verilator

# macOS
brew install verilator

# From source (for latest version)
git clone https://github.com/verilator/verilator
cd verilator
autoconf && ./configure && make
sudo make install
```

### Verible (Linting & Formatting)
```bash
# Download from GitHub releases
wget https://github.com/chipsalliance/verible/releases/download/v0.0-3428-gcfcbb82b/verible-v0.0-3428-gcfcbb82b-Ubuntu-22.04-jammy-x86_64.tar.gz
tar -xzf verible-*.tar.gz
sudo mv verible-*/bin/* /usr/local/bin/
```

### NgSpice (SPICE Simulation)
```bash
# Ubuntu/Debian
sudo apt install ngspice

# macOS
brew install ngspice

# Fedora
sudo dnf install ngspice
```

### Magic (Layout Editor)
```bash
# Ubuntu/Debian
sudo apt install magic

# macOS
brew install magic

# Fedora
sudo dnf install magic
```

### OpenSTA (Timing Analysis)
```bash
# From source
git clone https://github.com/The-OpenROAD-Project/OpenSTA.git
cd OpenSTA
mkdir build && cd build
cmake ..
make
sudo make install
```

---

## Step 6: Launch VeriFlow IDE

```bash
# Make sure you're in the veriflow-ide directory
cd ~/code/veriflow-ide

# Activate virtual environment (if using)
source venv/bin/activate

# Run the IDE
python main.py
```

---

## Troubleshooting

### Import Error: No module named 'PySide6'
```bash
# Reinstall dependencies
pip install --upgrade -r requirements.txt
```

### Qt Platform Plugin Error
```bash
# Install Qt platform plugins (Linux)
sudo apt install libxcb-xinerama0 libxcb-cursor0

# macOS - reinstall PySide6
pip uninstall PySide6
pip install PySide6
```

### Tool Not Found Error
- Ensure EDA tools are installed and in your PATH
- Check installation: `which iverilog` or `which yosys`
- See [Tool Configuration](Tool-Configuration) for setup details

### Permission Denied
```bash
# Make scripts executable (Linux/macOS)
chmod +x scripts/*.sh
```

---

## Next Steps

✅ **Installation complete!** Continue to:
- [Getting Started](Getting-Started) - Create your first project
- [Tool Configuration](Tool-Configuration) - Configure EDA tools
- [Customization](Customization) - Personalize your workspace
