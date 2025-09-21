# RKLLM Toolkit CLI

A command-line interface for converting HuggingFace models to RKLLM format for Rockchip NPUs (RK3588/RK3576).

## Installation and Usage Guide

### Prerequisites
- Python 3.10
- Linux operating system (x86_64)
- Internet access for downloading models

### Installation Methods

#### Method 1: Using UV (Recommended)

1. Install UV:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
```

2. Clone the project:
```bash
git clone <repository-url>
cd official-rkllm-toolkit-cli
```

3. Install dependencies (without rkllm-toolkit):
```bash
uv venv
source .venv/bin/activate
uv pip install inquirer typer huggingface-hub
```

#### Method 2: Using pip

1. Clone the project:
```bash
git clone <repository-url>
cd official-rkllm-toolkit-cli
```

2. Create virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install inquirer typer huggingface-hub
```

### Running the Application

To see help:
```bash
python3 -c "from src.rkllm_toolkit_cli import main; main()" --help
```

To convert a model:
```bash
python3 -c "from src.rkllm_toolkit_cli import main; main()" microsoft/DialoGPT-medium --qtypes w8a8 --platform rk3588
```

### Usage Examples

Convert a single model with default settings:
```bash
python3 -c "from src.rkllm_toolkit_cli import main; main()" microsoft/DialoGPT-medium
```

Convert multiple models with different quantization types:
```bash
python3 -c "from src.rkllm_toolkit_cli import main; main()" microsoft/DialoGPT-medium microsoft/DialoGPT-small --qtypes w8a8 w4a16 --platform rk3576
```

Convert with hybrid quantization:
```bash
python3 -c "from src.rkllm_toolkit_cli import main; main()" microsoft/DialoGPT-medium --hybrid-rates 0.5 --optimization
```

## Command Line Options

```console
Usage: rkllm-toolkit [OPTIONS] MODEL_IDS...

╭─ Arguments ───────────────────────────────────────────────────────────────────────────────────────────────╮
│ *    model_ids      MODEL_IDS...  HuggingFace model IDs [default: None] [required]                        │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Options ─────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --qtypes                                     TEXT             Quantization types [default: w8a8]          │
│ --hybrid-rates                               FLOAT            Hybrid rates [default: 0.0]                 │
│ --optimization          --no-optimization                     Optimization level [default: optimization]  │
│ --platform                                   [rk3588|rk3576]  Target platform [default: rk3588]           │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

### Supported Platforms and Quantization Types

#### RK3588
- `w8a8` (default)
- `w8a8_g128`
- `w8a8_g256`
- `w8a8_g512`

#### RK3576
- `w8a8` (default)
- `w4a16`
- `w4a16_g32`
- `w4a16_g64`
- `w4a16_g128`

## Important Notes

- The `rkllm-toolkit` dependency is currently not available at the specified URL and needs to be installed separately
- For full functionality, you need to install the RKLLM toolkit from the official Rockchip repository
- This tool only works on Linux x86_64 systems
- You may need to authenticate with HuggingFace for gated models

## Troubleshooting

### Missing rkllm-toolkit
If you encounter errors related to missing `rkllm-toolkit`, you need to:
1. Download the RKLLM toolkit from the official Rockchip repository
2. Install it manually using pip
3. Ensure it's compatible with your system

### Permission Issues
If you encounter permission issues, try:
```bash
pip install --user <package-name>
```

### HuggingFace Authentication
For gated models, you'll need to:
1. Create a HuggingFace account
2. Generate an access token
3. Run `huggingface-cli login` or set the `HF_TOKEN` environment variable

## Development

### Project Structure
```
official-rkllm-toolkit-cli/
├── src/
│   └── rkllm_toolkit_cli/
│       └── __init__.py          # Main CLI implementation
├── pyproject.toml               # Project configuration
├── uv.lock                      # UV lock file
├── devenv.nix                   # Nix development environment
└── README.md                    # This file
```

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Links

- [Official RKLLM GitHub](https://github.com/airockchip/rknn-llm)