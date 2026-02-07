# Getting Started with VeriFlow IDE

Learn how to create and run your first HDL project in VeriFlow IDE.

---

## 1. Launch VeriFlow IDE

```bash
cd ~/code/veriflow-ide
python main.py
```

The IDE will open with:
- **Menu bar** at the top
- **Toolbar** with common actions
- **File tree** on the left
- **Editor** in the center
- **Console** at the bottom

---

## 2. Create a Project

### Using the GUI:
1. **File** → **New Project**
2. Enter project name: `my_first_project`
3. Choose location: `/home/yourusername/veriflow_projects/`
4. Click **Create**

### Manual Setup:
```bash
mkdir -p ~/veriflow_projects/my_first_project
cd ~/veriflow_projects/my_first_project
```

---

## 3. Create a Verilog Module

### Example: Simple Counter

Create a new file: **File** → **New File** or `counter.v`

```verilog
// counter.v - Simple 4-bit up counter
module counter (
    input wire clk,
    input wire rst,
    output reg [3:0] count
);

    always @(posedge clk or posedge rst) begin
        if (rst)
            count <= 4'b0000;
        else
            count <= count + 1;
    end

endmodule
```

**Save**: `Ctrl+S` or **File** → **Save**

---

## 4. Create a Testbench

Create `counter_tb.v`:

```verilog
// counter_tb.v - Testbench for counter
`timescale 1ns/1ps

module counter_tb;
    reg clk;
    reg rst;
    wire [3:0] count;

    // Instantiate the counter
    counter uut (
        .clk(clk),
        .rst(rst),
        .count(count)
    );

    // Clock generation (10ns period = 100MHz)
    always #5 clk = ~clk;

    // Test stimulus
    initial begin
        // Initialize signals
        clk = 0;
        rst = 1;
        
        // Create VCD file for waveform viewing
        $dumpfile("counter.vcd");
        $dumpvars(0, counter_tb);
        
        // Release reset after 20ns
        #20 rst = 0;
        
        // Run simulation for 200ns
        #200;
        
        // End simulation
        $display("Simulation completed!");
        $finish;
    end

    // Monitor output
    initial begin
        $monitor("Time=%0t rst=%b count=%d", $time, rst, count);
    end

endmodule
```

---

## 5. Compile the Design

### Using the Toolbar:
1. Select `counter_tb.v` in the file tree
2. Click the **Compile** button (or `F7`)

### Using the Console:
```bash
iverilog -o counter.vvp counter.v counter_tb.v
```

**Expected output:**
```
✓ Compilation successful!
```

---

## 6. Run Simulation

### Using the Toolbar:
1. Click the **Simulate** button (or `F8`)

### Using the Console:
```bash
vvp counter.vvp
```

**Expected output:**
```
Time=0 rst=1 count=0
Time=20 rst=0 count=0
Time=25 rst=0 count=1
Time=35 rst=0 count=2
Time=45 rst=0 count=3
...
Simulation completed!
```

---

## 7. View Waveforms

### Using the Toolbar:
1. Click the **View Waveforms** button
2. GTKWave will open with `counter.vcd`

### Manually:
```bash
gtkwave counter.vcd
```

**In GTKWave:**
1. In the **SST** (Signal Search Tree) window, select `counter_tb`
2. Select signals: `clk`, `rst`, `count`
3. Click **Insert** to add them to the waveform viewer
4. Use **Zoom Fit** to see the entire simulation

You should see:
- Clock toggling every 5ns
- Reset pulse for 20ns
- Counter incrementing 0→1→2→3→...→15→0→1...

---

## 8. Synthesize the Design

### Using the Toolbar:
1. Select `counter.v` in the file tree
2. Click the **Synthesize** button

### Manual Synthesis with Yosys:
```bash
yosys -p "read_verilog counter.v; synth; write_json counter.json"
```

---

## 9. View Schematic

### Using the Toolbar:
1. After synthesis, click **View Schematic**

### Manual Schematic Generation:
```bash
# Generate DOT file
yosys -p "read_verilog counter.v; proc; opt; show -format dot -prefix counter"

# View with xdot (or convert to PNG)
xdot counter.dot
# OR
dot -Tpng counter.dot -o counter.png
```

---

## Common Workflows

### Simulation Workflow
```
Write Code → Compile → Simulate → View Waveforms → Debug → Repeat
```

### Synthesis Workflow
```
Write RTL → Synthesize → View Schematic → Check Timing → Optimize
```

### Full ASIC Flow
```
RTL → Synthesis → Floor Planning → Placement → Routing → Verification
```

---

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| New File | `Ctrl+N` |
| Open File | `Ctrl+O` |
| Save File | `Ctrl+S` |
| Compile | `F7` |
| Simulate | `F8` |
| Find | `Ctrl+F` |
| Find Next | `F3` |
| Zoom In | `Ctrl++` |
| Zoom Out | `Ctrl+-` |

---

## Next Steps

Now that you've created your first project:

- ✅ [Tool Configuration](Tool-Configuration) - Fine-tune your EDA tools
- ✅ [Customization](Customization) - Personalize your workspace
- ✅ Explore the demo projects in `examples/` folder
- ✅ Check out [FAQ](FAQ) for common issues

---

## Demo Projects

VeriFlow IDE includes several demo projects in the `examples/` directory:

### 1. Simple Counter (`examples/simple_counter/`)
Basic 4-bit counter with testbench - perfect for learning!

### 2. Demo ALU (`examples/demo_alu/`)
8-bit Arithmetic Logic Unit with multiple operations

### 3. Demo SPICE (`examples/demo_spice/`)
Analog circuit simulation examples (inverter, RC circuits)

### 4. Demo Timing (`examples/demo_timing/`)
OpenSTA timing analysis demonstrations

### 5. Demo Layout (`examples/demo_layout/`)
Magic and KLayout layout examples

**Try them out:**
1. **File** → **Open** → Navigate to `examples/simple_counter/`
2. Open `simple_counter.v` and `simple_counter_tb.v`
3. Click **Compile** → **Simulate** → **View Waveforms**
