# SignalShield
<small>Data Science pilgrim path</small>

---

## 📋 Project Overview

SignalShield is a comprehensive data science project designed to help users understand and analyze various datasets through interactive visualizations and machine learning models. The project follows a structured approach to data science, from data collection to model deployment. It has fraud detection as its main focus.

## 🎯 Learning Path

This project serves as a complete learning path for data science enthusiasts, covering:

- Data collection and preprocessing
- Exploratory data analysis (EDA)
- Feature engineering
- Machine learning model development
- Model evaluation and optimization
- Data visualization
- Real-world application deployment

## 📁 Project Structure

```
SignalShield/
├── data/              # Dataset files
├── notebooks/         # Jupyter notebooks for analysis
├── src/              # Source code and utilities
├── models/           # Trained models
├── reports/          # Generated reports and visualizations
├── requirements.txt  # Python dependencies
└── README.md         # This file
```

## 🚀 Getting Started

### Data Analysis - Use case

#### Problem
As a risk analyst, I want to identify fraudulent transactions in real-time so that I can prevent financial losses and protect customers from fraud. The problem is that data is hosted on several different servers and databases, making it difficult to analyze and identify patterns. Although fraud is only 5% of all transactions, we must check how much this represents in monetary terms and how it affects our business.

#### Inputs
6 tables from different sources

| TABLE | GRAIN | ROLE IN PROJECT |
|--------|------|------------------|
| transacoes | 1 row per transaction | Purchase data |
| scores_comportamentais | 1 row per transaction | Scores block |
| scores_financeiros | 1 row per transaction | Scores block |
| scores_modelo | 1 row per transaction | Score + fraud label |
| dim_paises | 1 row per country | Supporting dimension |
| dim_categorias | 1 row per category | Supporting dimension |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the terms of the Creative Commons CC0 1.0 Universal License. See the [LICENSE](LICENSE) file for details.

## 📧 Contact

For questions or support, please open an issue on the GitHub repository.

## 🙏 Acknowledgments

- Dataset providers
- Open-source community
- Educational resources and tutorials
