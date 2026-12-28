# Vending-machine

An interactive command-line vending machine written in Python that serves both freshly made drinks and packaged snacks, styled with ANSI terminal colors.

## Features

- **Drinks menu (`MENU`):** `espresso` (\$1.5), `latte` (\$2.5), `cappuccino` (\$3.0), and `water` (\$1.0), with ingredient checks before payment
- **Snacks menu (`Stock`):** `chips`, `chocolate`, `cookies`, `soda`, and `instant noodles`, with live quantity tracking
- **Payment handling:** Validates numeric input, supports retries on invalid or short payments, calculates change, and adds sales to `revenue`
- **Operator and admin controls:** Hidden terminal commands for checking resources, refilling ingredients, resetting levels, and managing stock behind a `getpass` prompt

## Requirements

- Python 3 (uses only the built-in `getpass` and `time` modules; no external packages needed)
- A terminal that supports ANSI escape codes for colored output

## Setup and Usage

1. Clone the repository and open the project folder:

   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. Run the script (replace `main.py` with your script's filename if different):

   ```bash
   python3 main.py
   ```

3. Enter `y` when prompted to turn on the machine, then type the exact name of any drink or snack to buy it.

## Maintenance and Admin Commands

Type any of these at the `What would you like?` prompt:

| Command | Action |
| --- | --- |
| `report` | Prints current `water`, `milk`, `coffee`, and `revenue` values |
| `fill` | Prompts for integer amounts to add to `water`, `milk`, and `coffee` |
| `e000` | Resets `water`, `milk`, and `coffee` to `0` |
| `main` | Opens the password-protected Admin Menu via `getpass` |
| `off` | Powers down the machine and exits the loop |

Inside the **Admin Menu** (`main`):

1. **Collect revenue:** Displays total `revenue` and resets it to `0`
2. **Add Stock:** Increases quantity for an existing snack or adds a new item with a custom cost and quantity
3. **Remove Stock:** Subtracts quantity from an existing snack when enough stock is available
4. **Exit Admin Menu:** Returns to the main customer prompt

> **Note:** `Admin_pass` in the script is a hardcoded demo password (`admin@01#`). Change it or load it from an environment variable before using this outside local demos.

## Acknowledgments

The core vending machine logic, menus, and admin flow were written by me. AI tools were used selectively for cleanup and drafting this README, with all details checked by me.
