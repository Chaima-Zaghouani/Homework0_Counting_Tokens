# Homework 0: Counting Tokens
**NLP - Winter 2026 Semester**

## Author
Chaima Zaghouani

---

## Overview
This repository contains my implementation of a text normalization and token counting tool for NLP. The project analyzes *Moby Dick* by Herman Melville, demonstrating various text preprocessing techniques and visualizing word frequency distributions.

---

## Repository Structure
```
Homework0_Counting_Tokens/
├── README.md                          # This file (overview)
├── REPORT.md                          # Complete project report
├── Code/
│   ├── HW0_Counting_Tokens.ipynb     # Main notebook
│   └── README.md                      # Code documentation
├── Data/
│   ├── moby-dick.txt                  # Input text file
│   └── data_description.txt           # Data description
└── Results/
    └── token_frequency_plot.png       # Visualization
```

---

## Quick Links
- 📊 **[Full Report](REPORT.md)** - Complete analysis with findings
- 💻 **[Code](Code/)** - Jupyter notebook and documentation
- 📁 **[Data](Data/)** - Input files and descriptions
- 📈 **[Results](Results/)** - Visualizations

---

## Project Summary

### Task
The assignment had four main steps:
- Download a text file containing natural language
- Normalize the text and count tokens to create a sorted list
- Visualize the token frequency counts
- Describe the findings and patterns observed

### Key Results
- **Text**: Moby Dick (259,381 raw tokens)
- **After normalization**: 108,638 tokens
- **Unique types**: 18,004
- **Most common token**: "whale" (1,335 occurrences)

### Visualization
![Token Frequency Distribution](Results/token_frequency_plot.png)

*Log-log plot showing Zipf's Law: word frequency is inversely proportional to rank*

---

## How to Run

### Google Colab (Recommended)
1. Download `Code/HW0_Counting_Tokens.ipynb`
2. Open in [Google Colab](https://colab.research.google.com/)
3. Upload `Data/moby-dick.txt` when prompted
4. Run all cells

### Local Jupyter
```bash
git clone https://github.com/Chaima-Zaghouani/Homework0_Counting_Tokens.git
cd Homework0_Counting_Tokens
pip install nltk matplotlib numpy
jupyter notebook Code/HW0_Counting_Tokens.ipynb
```

---

## Features

### Normalization Options
- Lowercase conversion
- Lemmatization (WordNet)
- Stopword removal
- Punctuation removal
- Number removal
- Minimum token length filter

### Technologies
- Python 3.7+
- NLTK - Text processing
- Matplotlib - Visualization
- Google Colab - Development

---

## Documentation
- **[REPORT.md](REPORT.md)** - Full project report (methodology, results, discussion)
- **[Code/README.md](Code/README.md)** - Code documentation and usage
- **[Data/data_description.txt](Data/data_description.txt)** - Data source info

---

## Contact
Chaima Zaghouani  
GitHub: [@Chaima-Zaghouani](https://github.com/Chaima-Zaghouani)

---

**Course**: NLP Winter 2026  
**Assignment**: Homework 0 - Counting Tokens
