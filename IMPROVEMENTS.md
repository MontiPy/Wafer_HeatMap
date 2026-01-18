# Wafer_HeatMap - Improvement Outline

This document outlines potential improvements identified through code analysis.

---

## 1. Command-Line Interface (CLI) Improvements

### 1.1 Add CLI Arguments for SFC Input
**Current State**: The SFC (wafer identifier) is hardcoded in the script files.
```python
# TODO Add section for input SFC, maybe CLI arguments for this
sfc = 'R0EQLE'
```

**Improvement**: Implement `argparse` to accept SFC and other parameters via command line.
```python
# Example implementation
import argparse
parser = argparse.ArgumentParser(description='Generate Wafer HeatMaps')
parser.add_argument('--sfc', required=True, help='SFC identifier (6 characters)')
parser.add_argument('--output', '-o', help='Output directory path')
parser.add_argument('--config', '-c', default='configuration_app.json', help='Config file path')
```

**Benefits**:
- No need to edit source code for each wafer
- Enables batch processing via shell scripts
- Better automation integration

---

## 2. Cross-Platform Compatibility

### 2.1 Fix Windows-Specific Path Separators
**Current State**: Hardcoded Windows path separators throughout the code.
```python
# In parse_data.py
path = location + '\\**\\' + sfc + '*' + 'Die Test Baseline' + '*' + '.xml'

# In plot_wafers.py
fig.savefig(plot_path+r'\\'+f'{self.sfc} - {amb_key}', ...)
```

**Improvement**: Use `os.path.join()` or `pathlib.Path` for cross-platform support.
```python
from pathlib import Path
path = Path(location) / '**' / f'{sfc}*Die Test Baseline*.xml'
```

**Benefits**:
- Works on Linux, macOS, and Windows
- Cleaner, more readable code
- Follows Python best practices

---

## 3. Code Consolidation

### 3.1 Merge Duplicate Entry Point Scripts
**Current State**: Three nearly identical scripts with minor differences:
- `create_wafer_heatmap_comparison.py` (Tx + Rx)
- `create_wafer_heatmap_Tx_comparison.py` (Tx only)
- `create_wafer_heatmap_Rx_comparison.py` (Rx only)

**Improvement**: Consolidate into single script with mode selection.
```python
parser.add_argument('--mode', choices=['tx', 'rx', 'both'], default='both',
                    help='Plot mode: tx, rx, or both')
```

**Benefits**:
- Single source of truth
- Easier maintenance
- Reduced code duplication

### 3.2 Consolidate Plotter Classes
**Current State**: `Plotter_Tx` and `Plotter_Rx` share ~80% identical code.

**Improvement**: Create base `Plotter` class with shared functionality.
```python
class BasePlotter:
    def __init__(self, df_data, location, asic_list, sfc):
        # Common initialization
    
    def row_conv(self, row):
        # Shared method
    
    def _create_figure(self):
        # Shared figure setup

class PlotterTx(BasePlotter):
    # Tx-specific logic only

class PlotterRx(BasePlotter):
    # Rx-specific logic only
```

---

## 4. User Experience Improvements

### 4.1 Replace tkinter Dialog with CLI Option
**Current State**: Uses tkinter file dialog for output directory selection.
```python
root = Tk()
root.withdraw()
output_path = filedialog.askdirectory(title="Select Save Location", mustexist=True)
```

**Improvement**: Make GUI optional, support headless operation.
```python
if args.output:
    output_path = args.output
else:
    # Fall back to GUI if available
    try:
        from tkinter import Tk, filedialog
        root = Tk()
        root.withdraw()
        output_path = filedialog.askdirectory(...)
    except ImportError:
        output_path = os.getcwd()
```

**Benefits**:
- Enables server/headless execution
- Better for automation pipelines
- Maintains backward compatibility

### 4.2 Add Progress Indicators
**Current State**: Basic print statements for progress.

**Improvement**: Use `tqdm` for progress bars.
```python
from tqdm import tqdm
for f in tqdm(file_list, desc="Parsing XML files"):
    # process file
```

---

## 5. Error Handling and Validation

### 5.1 Improve Configuration File Handling
**Current State**: Minimal error handling for missing config.
```python
if not os.path.exists(json_file):
    print(f'File "{os.path.basename(json_file)}" does not exist...')
# Script continues anyway!
```

**Improvement**: Proper error handling with early exit.
```python
if not os.path.exists(json_file):
    raise FileNotFoundError(f'Configuration file not found: {json_file}')
```

### 5.2 Add Input Validation
**Current State**: Limited validation of SFC format and data integrity.

**Improvement**: Add validation functions.
```python
def validate_sfc(sfc: str) -> bool:
    """Validate SFC is 6 alphanumeric characters."""
    return len(sfc) == 6 and sfc.isalnum()

def validate_asic_list(asic_list: list) -> bool:
    """Validate ASIC list format (XXX_XXX pattern)."""
    import re
    pattern = re.compile(r'^\d{3}_\d{3}$')
    return all(pattern.match(asic) for asic in asic_list)
```

---

## 6. Performance Improvements

### 6.1 Avoid Redundant File Operations
**Current State**: Files are copied to temp folder before processing.

**Improvement**: Process files directly from source if on local/fast storage, or make temp copy optional.
```python
parser.add_argument('--no-temp-copy', action='store_true',
                    help='Process files directly without copying to temp folder')
```

### 6.2 Add Parallel Processing
**Current State**: Sequential XML parsing.

**Improvement**: Use `concurrent.futures` for parallel parsing.
```python
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(parse_single_xml, file_list))
```

---

## 7. Code Quality

### 7.1 Add Type Hints
**Current State**: No type annotations.

**Improvement**: Add type hints for better IDE support and documentation.
```python
def collect_files(self, location: str, sfc: str) -> list[str]:
    """Gather files matching SFC in location."""
    ...

def process_data(self) -> tuple[dict, dict, dict]:
    """Process data and return DataFrames."""
    ...
```

### 7.2 Add Unit Tests
**Current State**: No test suite.

**Improvement**: Create test suite with pytest.
```
tests/
├── __init__.py
├── test_parse_data.py
├── test_plot_wafers.py
├── conftest.py
└── fixtures/
    └── sample_test_data.xml
```

### 7.3 Add Logging
**Current State**: Uses print statements.

**Improvement**: Implement proper logging.
```python
import logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info(f'Found {len(list_amb)} Baseline Test Data files.')
logger.debug(f'Processing file: {filename}')
```

---

## 8. Documentation

### 8.1 Add Docstrings
**Current State**: Inconsistent documentation.

**Improvement**: Add Google-style docstrings to all public methods.

### 8.2 Add Configuration Schema
**Current State**: JSON config format is only documented in README example.

**Improvement**: Add JSON schema validation.
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["input_directory", "asic_list"],
  "properties": {
    "input_directory": {"type": "string"},
    "asic_list": {
      "type": "array",
      "items": {"type": "string", "pattern": "^\\d{3}_\\d{3}$"}
    }
  }
}
```

---

## 9. Feature Additions

### 9.1 Batch Processing Mode
Add ability to process multiple wafers in one run.
```python
parser.add_argument('--sfc-list', nargs='+', help='Process multiple SFCs')
parser.add_argument('--sfc-file', help='File containing list of SFCs to process')
```

### 9.2 Export Data to CSV/Excel
Add option to export parsed data for further analysis.
```python
parser.add_argument('--export-data', choices=['csv', 'excel'],
                    help='Export parsed data to file')
```

### 9.3 Interactive HTML Output
Generate interactive plotly-based HTML reports for web viewing.

### 9.4 Configurable Color Scales
Allow users to customize heat map color ranges and palettes.
```json
{
  "visualization": {
    "tx_vmin": 0.75,
    "tx_vmax": 1.25,
    "rx_vmin": 0.5,
    "rx_vmax": 1.5,
    "colormap": "viridis"
  }
}
```

---

## Priority Matrix

| Improvement | Impact | Effort | Priority |
|-------------|--------|--------|----------|
| CLI Arguments (1.1) | High | Low | **P1** |
| Cross-Platform Paths (2.1) | High | Low | **P1** |
| Error Handling (5.1, 5.2) | High | Low | **P1** |
| Code Consolidation (3.1) | Medium | Medium | **P2** |
| Headless Operation (4.1) | Medium | Low | **P2** |
| Type Hints (7.1) | Medium | Medium | **P2** |
| Logging (7.3) | Medium | Low | **P2** |
| Plotter Refactor (3.2) | Medium | High | **P3** |
| Parallel Processing (6.2) | Low | Medium | **P3** |
| Unit Tests (7.2) | High | High | **P3** |
| Batch Processing (9.1) | Medium | Medium | **P3** |
| Interactive HTML (9.3) | Low | High | **P4** |

---

## Implementation Order Recommendation

1. **Phase 1 - Quick Wins**: CLI arguments, cross-platform paths, error handling
2. **Phase 2 - Code Quality**: Script consolidation, logging, type hints
3. **Phase 3 - Refactoring**: Class hierarchy refactor, unit tests
4. **Phase 4 - Features**: Batch processing, data export, interactive output
