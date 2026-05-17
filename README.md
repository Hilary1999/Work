# 📊 360 Product KPI Summary Generator

This Python script automates the generation of a comprehensive Key Performance Indicator (KPI) report from e-commerce or order management data. It reads an Excel file, analyzes product performance, and outputs a multi-sheet workbook with detailed metrics and rankings.

## ✨ Features

- **Automatic Column Detection** – Intelligently identifies product, status, and date columns.
- **Status Normalization** – Handles common typos and variations (e.g., `dispach` → `dispatched`).
- **KPI Calculations**:
  - Scheduling Rate
  - Delivery Rate
  - Cancellation Rate
  - Pending Rate
  - Buyout Rate (Delivered / Total)
  - Return Rate
- **Ranking Sheets**:
  - Overall Buyout & Return Rankings
  - Monthly Best-Performing Product Rankings (if date column exists)
- **Formatted Excel Output** – Clean, color-coded sheets with auto-adjusted columns and percentage formatting.

## 📁 Input File Requirements

Place an Excel file named **`360.xlsx`** in the same folder as the script, or modify the `input_file` parameter.

The script expects at minimum:
- A **product column** (names like `Product Item`, `Product Name`, etc.)
- A **status column** (names like `Status`, `Order Status`, `Stage`, etc.)

Optional but recommended:
- A **date column** (names like `Date`, `Order Date`, `Created At`) – enables monthly rankings.

### Accepted Status Values (after normalization)
| Original (case-insensitive) | Normalized |
|-----------------------------|------------|
| dispatch, dispach            | dispatched |
| outofstock, oos              | out of stock |
| canceled, cancel             | cancelled |
| expire, exp                  | expired |
| deliver, deliv               | delivered |
| pend                         | pending |
| schedule                     | scheduled |
| undispatch                   | undispatched |

> Add more mappings inside the `STATUS_NORMALIZATION` dictionary if needed.

## 🚀 How to Run

### 1. Install Dependencies

Make sure you have Python installed, then install the required packages:

```bash
pip install pandas openpyxl
