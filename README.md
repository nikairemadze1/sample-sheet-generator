# Ultima UG100 Sample Sheet Generator

A GUI application for generating sample sheets for sequencing on the Ultima UG100.

## Features

- **Global Metadata Configuration**: Set destinationTag, application, baseline_version, and CR0ID
- **Sample Management**: Add, edit, and remove samples in a tabular format
- **Barcode Management**: Auto-fill barcode sequences from a configurable database
- **Duplicate Detection**: Automatically highlights duplicate Sample IDs and barcodes
- **Optional Columns**: Add custom columns like application_type and sample_by_barcode
- **Import/Export**: Import samples from CSV or paste from Excel, export complete sample sheets
- **Configurable**: Manage applications, destinations, and barcodes via CSV files

## Requirements

- Python 3.6+
- tkinter (usually included with Python)

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd Sample\ Sheet\ Generator
   ```

2. Run the application:
   ```bash
   python "Sample Sheet Generator.py"
   ```

## Usage

1. **Configure Global Settings**: Enter destinationTag and application in the Global section
2. **Add Samples**: Fill in sample information and click "Add Sample"
   - Use Ctrl+V to paste multiple samples from clipboard
   - Import samples from CSV files
3. **Manage Optional Columns**: Add custom columns as needed (application_type, sample_by_barcode, etc.)
4. **Export**: Click "Export Sample Sheet" to save as CSV

## Configuration

The application uses CSV files in the `config/` folder to manage:
- **applications.csv**: List of available applications
- **destinations.csv**: List of destination options
- **barcodes.csv**: Barcode sequences (Index_Barcode_Num and Index_Barcode_Sequence)

Click "Manage Config Files" in the application to open the config folder.

## File Structure

```
Sample Sheet Generator/
├── Sample Sheet Generator.py  # Main application
├── config/                     # Configuration files
│   ├── applications.csv
│   ├── destinations.csv
│   └── barcodes.csv
└── README.md
```

## Author

Nika Iremadze

## Date

February 15, 2026
