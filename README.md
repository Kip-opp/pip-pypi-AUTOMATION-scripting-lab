# Log Generator

A Python utility for generating timestamped log files with configurable entries.

## Overview

Log Generator is a lightweight automation tool that creates dated log files from a list of entries. It demonstrates best practices in Python scripting including modular design, input validation, proper file I/O handling, and comprehensive test coverage.

## Features

- **Timestamped Output**: Generates log files with automatic date-based naming (`log_YYYYMMDD.txt`)
- **Input Validation**: Validates that input is a proper list before processing
- **UTF-8 Encoding**: Handles log entries with proper character encoding
- **CLI-Ready**: Executable from the command line with `if __name__ == "__main__"` pattern
- **Well-Tested**: Includes pytest test suite with fixtures and edge case coverage

## Project Structure

```
pip-pypi-AUTOMATION-scripting-lab/
├── lib/
│   ├── __init__.py
│   └── generate_log.py       # Main module
├── testing/
│   ├── __init__.py
│   └── test_generate_log.py  # Test suite
├── requirements.txt           # Project dependencies
├── Pipfile                    # Pipenv lock file
├── pytest.ini                 # Pytest configuration
├── LICENSE.md
└── README.md
```

## Installation

### Prerequisites

- Python 3.7+
- pip

### Setup

1. Clone the repository:

```bash
git clone <repository-url>
cd pip-pypi-AUTOMATION-scripting-lab
```

2. Create and activate a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate   # Windows
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### As a Python Module

```python
from lib.generate_log import generate_log

# Create a log file with entries
entries = [
    "User logged in",
    "User updated profile",
    "Report exported"
]

filename = generate_log(entries)
# Output: Log written to log_20260304.txt
```

### From Command Line

```bash
python lib/generate_log.py
```

This creates a log file named `log_YYYYMMDD.txt` with sample entries.

## API Reference

### `generate_log(log_entries)`

Creates a timestamped log file from a list of entries.

**Parameters:**
- `log_entries` (list): A list of string log entries

**Returns:**
- `str`: The filename that was created

**Raises:**
- `ValueError`: If `log_entries` is not a list

**Notes:**
- Filename format: `log_YYYYMMDD.txt`
- Each entry is written on its own line
- Supports empty lists (creates an empty log file)

## Testing

Run the test suite with pytest:

```bash
pytest testing/
```

Or with verbose output:

```bash
pytest -v testing/
```

### Test Coverage

- Log file creation with correct naming convention
- Log file content matches input
- Input validation (raises ValueError for non-list input)
- Empty list handling

## Dependencies

- `requests` - HTTP library for external API calls (future enhancements)

View all dependencies in [`requirements.txt`](requirements.txt).

## License

See [`LICENSE.md`](LICENSE.md) for details.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution guidelines.
