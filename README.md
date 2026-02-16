# Ultima UG100 Sample Sheet Generator

A robust GUI application for generating sample sheets for sequencing on the Ultima UG100 platform.

## Features

- **Global Metadata Configuration**: Set destinationTag, application, baseline_version, and CR0ID
- **Sample Management**: Add, edit, and remove samples in a tabular format
- **Barcode Management**: Auto-fill barcode sequences from a configurable database
- **Duplicate Detection**: Automatically highlights duplicate Sample IDs and barcodes in real-time
- **Optional Columns**: Add custom columns like application_type and sample_by_barcode
- **Smart Auto-Population**: 
  - Application types automatically populate based on selected application
  - Pasted/imported samples inherit application_type from Global settings
  - New samples auto-populate application_type when column is active
- **Import/Export**: 
  - Import samples from CSV files
  - Paste multiple samples from clipboard (Excel/spreadsheet compatible)
  - Export complete sample sheets in proper UG100 format
- **Configurable**: Manage applications, destinations, and barcodes via CSV files
- **Robust Path Handling**: Config folder is always found relative to script location

## Requirements

- Python 3.6+
- tkinter (usually included with Python)

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd "Sample Sheet Generator"
   ```

2. Run the application:
   ```bash
   python "Sample Sheet Generator.py"
   ```

## Usage

### Basic Workflow

1. **Configure Global Settings**: 
   - Select or enter destinationTag (where data will be sent)
   - Choose application from dropdown or enter custom
   - Optionally set baseline_version and CR0ID

2. **Add Samples**: 
   - Fill in sample information and click "Add Sample"
   - Or use Ctrl+V to paste multiple samples from clipboard
   - Or click "Import from CSV" to load samples from a file
   
3. **Optional Columns** (if needed):
   - Click "+ Add application_type" to track application types per sample
   - Click "+ Add sample_by_barcode" for barcode-based sample identification
   - Click "+ Add Custom Column" for any additional metadata
   
4. **Review & Export**: 
   - Check for duplicate warnings (highlighted in red)
   - Click "Export Sample Sheet" to save as CSV

### Smart Application Type Handling

When using the `application_type` column:
- **New samples**: Automatically inherit application_type from the Global application setting
- **Pasted samples**: If application_type is blank/missing, auto-populates from Global setting
- **Imported samples**: Same auto-population behavior as pasted samples
- **Manual override**: You can manually set different application_type values per sample

Example: If Global application is set to "WGS Native" (type: "native"), all new/pasted samples will get "native" as their application_type.

## Configuration

The application uses CSV files in the `config/` folder (created automatically next to the script):

### applications.csv
Format: `application_name, description, application_type`

Example:
```csv
application_name,description,application_type
WGS Native,Whole genome sequencing native workflow,native
WGS RapidAmp,Whole genome sequencing with amplification,rapid_amp
```

### destinations.csv
Format: `destination, description`

Example:
```csv
destination,description
localNas,Upload to local NAS storage
customer,Direct customer delivery
```

### barcodes.csv
Format: `Index_Barcode_Num, Index_Barcode_Sequence`

Example:
```csv
Index_Barcode_Num,Index_Barcode_Sequence
Z0145,CATGCTATAGCAATGAT
Z0146,CATCTGCACATGGCGAT
```

Click "Manage Config Files" in the application to open the config folder and edit these files.

## File Structure

```
Sample Sheet Generator/
├── Sample Sheet Generator.py  # Main application
├── config/                     # Configuration files (auto-created)
│   ├── applications.csv
│   ├── destinations.csv
│   └── barcodes.csv
├── .gitignore
└── README.md
```

## Tips & Tricks

- **Keyboard Shortcut**: Press Ctrl+V when the sample table has focus to paste samples
- **Duplicate Detection**: Duplicates are highlighted in red automatically
- **Config Location**: The config folder is always relative to the script, so you can move the entire folder anywhere
- **Custom Columns**: Add as many custom columns as needed for your workflow
- **Validation**: Sample IDs are validated to only allow letters, numbers, hyphens, and underscores

## Troubleshooting

**Config files not found?**
- Click "Manage Config Files" button to see where the config folder should be
- The app will create default config files automatically on first run

**Application types not showing?**
- Make sure your applications.csv has the `application_type` column
- Edit the CSV to add application_type values for each application

## Author

Nika Iremadze

## Version

1.0.0 - February 15, 2026
