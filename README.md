# ML Experiment Tracker

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-MLOps-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Track experiments, compare versions, log artifacts with a custom Streamlit UI.

## Tech Stack
mlflow,dvc,streamlit,sklearn

## Project Structure
```
ml-experiment-tracker/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/ml-experiment-tracker.git
cd ml-experiment-tracker
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
