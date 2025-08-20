# LC-3 Calculator

A basic calculator implemented in LC-3 assembly language that performs arithmetic operations on single-digit numbers.

## 📋 Overview

A functional calculator in assembly language to deepen my understanding of low-level computing. This calculator runs on the LC-3 simulator and provides an interactive command-line interface for performing basic arithmetic operations. It supports addition, subtraction, multiplication, floor division, and modulo operations on single-digit numbers (0-9).

## ✨ Features

- **Interactive Interface**: Prompts user for operands and operations
- **Five Arithmetic Operations**:
    - Addition (+)
    - Subtraction (-)
    - Multiplication (*)
    - Floor Division (/)
    - Modulo/Remainder (%)
- **Input Validation**: Handles out-of-bounds results gracefully
- **Continuous Operation**: Allows multiple calculations until user exits
- **Well-Formatted Output**: Displays equations with results clearly

## 🚀 Getting Started

### Prerequisites

- LC-3 simulator 

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone [your-repo-url]
   cd LC-3-Calculator
   ```

2. **Load the program:**
    - Open the LC-3 simulator
    - Load the OS files
    - Load `LC-3.asm` (or your assembled `.obj` file)

3. **Run the calculator:**
    - Click "Continue" in the simulator
    - Click on the display area to focus for input
    - Follow the prompts to perform calculations

## 💻 Usage

### Input Format

The calculator prompts for three inputs in sequence:

1. **First Operand**: Enter a single digit (0-9)
2. **Operation Index**: Enter the operation number:
    - `1` for addition (+)
    - `2` for subtraction (-)
    - `3` for multiplication (*)
    - `4` for floor division (/)
    - `5` for modulo (%)
3. **Second Operand**: Enter a single digit (0-9)

### Example Session

```
Enter the first operand: 2
Enter the operation index: 3
Enter the second operand: 4
2 * 4 = 8

Enter the first operand: 4
Enter the operation index: 2
Enter the second operand: 7
4 - 7 = OUT OF BOUNDS

Enter the first operand: [Press Enter to exit]
```

### Stopping the Program

Press **Enter** at any input prompt to terminate the calculator.

## 📊 Operation Examples

### Addition
- `5 + 3 = 8`
- `9 + 1 = OUT OF BOUNDS` (result > 9)

### Subtraction
- `9 - 3 = 6`
- `4 - 9 = OUT OF BOUNDS` (result < 0)

### Multiplication
- `1 * 7 = 7`
- `2 * 5 = OUT OF BOUNDS` (result > 9)

### Floor Division
- `6 / 3 = 2`
- `9 / 5 = 1`
- `5 / 7 = 0`

### Modulo
- `6 % 3 = 0`
- `9 % 5 = 4`
- `5 % 7 = 5`

## 🔧 Technical Details

### Architecture

- **Language**: LC-3 Assembly
- **Registers Used**:
    - `R1`: First operand
    - `R2`: Operation index
    - `R3`: Second operand
    - `R4`: Result
    - `R5`: ASCII conversion offset (0x30)
    - `R6`: ASCII to number conversion offset (-0x30)

### Key Functions

- `SELECT`: Branches to appropriate arithmetic operation
- `F_PLUS`: Addition function
- `F_MINUS`: Subtraction function
- `F_TIMES`: Multiplication function (using repeated addition)
- `F_DIV`: Floor division function (using repeated subtraction)
- `F_MOD`: Modulo function (using repeated subtraction)
- `P_RES`: Result printing function with bounds checking

### Constraints

- **Single-digit operations**: Both operands and results must be 0-9
- **Out-of-bounds handling**: Results outside 0-9 range display "OUT OF BOUNDS"
- **No division by zero**: Assumes well-defined operations (handled gracefully)

## 🛠️ Development

- LC-3 assembly programming
- Branching and control flow
- Arithmetic operations in assembly
- Input/output handling
- User interface design in assembly language

---

**Thank you for reading! 😊💝 **