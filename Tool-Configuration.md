# Tool Configuration

Configure and optimize EDA tools for VeriFlow IDE.

---

## Tool Architecture

VeriFlow IDE uses a modular tool system located in the `tools/` directory:
- `iverilog.py` - Icarus Verilog compiler
- `vvp.py` - VVP simulator
- `verilator.py` - Verilator linting and simulation
- `yosys.py` - Yosys synthesis
- `gtkwave.py` - GTKWave waveform viewer
- `tool_base.py` - Base class for all tools

---

## Icarus Verilog Configuration

### Installation Verification
```bash
# Check if installed
which iverilog
iverilog -v
```

### Common Options

Edit `tools/iverilog.py` to customize compilation flags:

```python
# Default flags
flags = [
    "-g2012",           # Verilog-2012 standard
    "-Wall",            # Enable all warnings
    "-Winfloop",        # Warn about infinite loops
    "-Wno-timescale",   # Suppress timescale warnings
]
```

### Custom Includes

Add include directories for external libraries:
```bash
iverilog -I/path/to/includes -o output.vvp design.v testbench.v
```

### Language Standards

- **Verilog-1995**: `-g1995`
- **Verilog-2001**: `-g2001`
- **Verilog-2005**: `-g2005`
- **Verilog-2012** (default): `-g2012`
- **SystemVerilog**: `-g2012 -gassertions`

---

## Verilator Configuration

### Installation
```bash
# Ubuntu 22.04+
sudo apt install verilator

# From source (latest)
git clone https://github.com/verilator/verilator
cd verilator
autoconf && ./configure && make
sudo make install
```

### Lint Configuration

Create `.verilator_config` in your project root:

```
// Verilator configuration file

// Ignore width warnings
lint_off -rule WIDTH

// Ignore unused signals in testbenches
lint_off -rule UNUSED -file "*_tb.v"

// Set severity levels
lint_off -rule DECLFILENAME
```

### Common Lint Options

```bash
# Basic linting
verilator --lint-only design.v

# With warnings
verilator --lint-only -Wall design.v

# Suppress specific warnings
verilator --lint-only -Wno-UNUSED design.v

# Generate lint report
verilator --lint-only --xml-report design.xml design.v
```

---

## Yosys Configuration

### Synthesis Scripts

Create a synthesis script `synth.ys`:

```tcl
# Read design files
read_verilog design.v

# Generic synthesis
synth -top top_module

# Technology-specific synthesis (for Sky130)
# synth -top top_module
# dfflibmap -liberty sky130_fd_sc_hd__tt_025C_1v80.lib
# abc -liberty sky130_fd_sc_hd__tt_025C_1v80.lib

# Write output
write_json output.json
write_verilog -noattr output.v

# Show statistics
stat

# Generate schematic
show -format dot -prefix schematic
```

Run with:
```bash
yosys -s synth.ys
```

### Common Yosys Commands

```bash
# Quick synthesis
yosys -p "read_verilog design.v; synth; stat"

# Technology mapping
yosys -p "read_verilog design.v; synth -top top; abc; stat"

# Generate netlist
yosys -p "read_verilog design.v; synth; write_verilog -noattr netlist.v"

# Show schematic
yosys -p "read_verilog design.v; synth; show"
```

### Optimization Levels

```tcl
# Basic synthesis
synth

# Area optimization
synth -run :fine
opt -full

# Speed optimization
synth -run :fine
opt_clean
opt -fast
```

---

## GTKWave Configuration

### Default Settings

Create `~/.gtkwaverc`:

```tcl
# Default window size
set initial_window_x 1200
set initial_window_y 800

# Waveform display
set use_big_fonts 0
set constant_marker_update 1
set enable_horiz_grid 1

# Colors
set color_back {#1e1e1e}
set color_value {#ffffff}
set color_time {#00ff00}

# Zoom settings
set zoom_pow10_snap 1
```

### Command Line Options

```bash
# Open with specific timescale
gtkwave -f counter.vcd --start 0 --end 1000ns

# Auto-load saved view
gtkwave counter.vcd counter.gtkw

# Export to image
gtkwave counter.vcd -r counter.gtkw -o output.png
```

### Creating Save Files

1. Open VCD in GTKWave
2. Add signals you want
3. Arrange and zoom as desired
4. **File** → **Write Save File** → `design.gtkw`
5. Reload: `gtkwave design.vcd design.gtkw`

---

## Verible Configuration

### Formatting

Create `.verible-format-config`:

```
# Verible formatter configuration
--indentation_spaces=4
--wrap_spaces=4
--port_declarations_indentation=2
--line_break_penalty=2
--over_column_limit_penalty=100
```

Format files:
```bash
verible-verilog-format --inplace design.v
```

### Linting

```bash
# Basic linting
verible-verilog-lint design.v

# With configuration
verible-verilog-lint --rules_config=.verible_lint.rules design.v

# Generate lint report
verible-verilog-lint --lint_fatal design.v
```

---

## NgSpice Configuration

### Basic SPICE Simulation

Create a SPICE netlist `circuit.cir`:

```spice
* Simple Inverter Circuit

.title CMOS Inverter

* Power supply
Vdd vdd 0 DC 1.8V
Vin in 0 PWL(0 0 1n 0 1.1n 1.8 5n 1.8)

* CMOS Inverter (simplified)
Mp out in vdd vdd PMOS W=2u L=0.18u
Mn out in 0 0 NMOS W=1u L=0.18u

* Load capacitance
Cload out 0 10f

* Models
.model NMOS NMOS (LEVEL=1 VTO=0.4)
.model PMOS PMOS (LEVEL=1 VTO=-0.4)

* Analysis
.tran 0.01n 5n

* Control
.control
run
plot v(in) v(out)
.endc

.end
```

Run simulation:
```bash
ngspice -b circuit.cir -o output.log
```

---

## OpenSTA Configuration

### SDC Constraints

Create `constraints.sdc`:

```tcl
# Clock definitions
create_clock -name clk -period 10.0 [get_ports clk]

# Input/output delays
set_input_delay -clock clk 2.0 [all_inputs]
set_output_delay -clock clk 2.0 [all_outputs]

# Load capacitance
set_load 0.1 [all_outputs]

# Drive strength
set_driving_cell -lib_cell BUF_X1 [all_inputs]

# Clock uncertainty
set_clock_uncertainty 0.5 [get_clocks clk]

# Max transition
set_max_transition 0.5 [current_design]
```

Run timing analysis:
```bash
sta -f run_sta.tcl
```

---

## Tool Path Configuration

If tools are not in your PATH, configure them in VeriFlow IDE:

### Option 1: Update System PATH

Add to `~/.bashrc` or `~/.zshrc`:
```bash
export PATH=$PATH:/opt/eda-tools/bin
export PATH=$PATH:/usr/local/iverilog/bin
```

### Option 2: Modify Tool Classes

Edit tool files in `tools/`:

```python
# tools/iverilog.py
class IcarusVerilog(ToolBase):
    def __init__(self):
        super().__init__(
            name="Icarus Verilog",
            executable="/usr/local/bin/iverilog"  # Full path
        )
```

---

## Performance Tuning

### Parallel Compilation

For large designs, enable parallel compilation:

```bash
# Verilator with threads
verilator --threads 4 design.v

# Yosys parallel processing
yosys -p "read_verilog -defer design.v; hierarchy; synth -run :fine"
```

### Memory Optimization

For memory-constrained systems:

```bash
# Limit Verilator memory
verilator --output-split 5000 design.v

# Yosys memory reduction
yosys -p "memory -nomap; opt"
```

---

## Troubleshooting

### Tool Not Found
```bash
# Check if tool is installed
which iverilog
which yosys
which verilator

# Add to PATH if installed elsewhere
export PATH=$PATH:/path/to/tool/bin
```

### Permission Denied
```bash
# Make script executable
chmod +x script.sh

# Run with explicit interpreter
bash script.sh
```

### Library Missing
```bash
# Ubuntu/Debian
sudo apt install build-essential

# Install missing libraries
sudo apt install libreadline-dev libffi-dev
```

---

## Next Steps

- ✅ [Getting Started](Getting-Started) - Create your first project
- ✅ [Customization](Customization) - Personalize VeriFlow IDE
- ✅ [FAQ](FAQ) - Common issues and solutions
