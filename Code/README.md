# Code Documentation
Main notebook is in this folder.
# Code Documentation

## File
- `HW0_Counting_Tokens.ipynb` - Main Jupyter notebook containing all code

---

## Implementation Notes

This project was developed using **Google Colab** as the primary development environment following **Method 2** (function in interactive notebook).

### Libraries and Tools Used

**Core NLP Library:**
- **NLTK (Natural Language Toolkit)** - All text processing:
  - `word_tokenize()` - Tokenization
  - `PorterStemmer()` - Stemming (available but not used in final analysis)
  - `WordNetLemmatizer()` - Lemmatization (used in final analysis)
  - `stopwords.words('english')` - Pre-built English stopword list

**Data Processing:**
- **collections.Counter** - Efficient frequency counting
- **string.punctuation** - Built-in punctuation character set
- **re** (regular expressions) - Text cleaning

**Visualization:**
- **Matplotlib** - All plots and figures
  - Log-scale plotting for Zipf's Law
  - Subplots for comparing visualization options

**Development:**
- **Google Colab** - Interactive notebook environment
- **NumPy** - Numerical operations support

### Why These Libraries?

- **NLTK**: Industry-standard NLP library - used existing implementations rather than writing custom stemmer/lemmatizer
- **Pre-built stopword list**: Used NLTK's comprehensive English stopword list (not a custom 3-5 word list)
- **Counter**: Built-in Python class for efficient token counting
- **Matplotlib**: Standard plotting library for publication-quality figures

---

## Setup Instructions

### Requirements
- Python 3.7+
- Required libraries: `nltk`, `matplotlib`, `numpy`

### Running in Google Colab (Recommended)
1. Download `HW0_Counting_Tokens.ipynb` from this folder
2. Go to [Google Colab](https://colab.research.google.com/)
3. Upload the notebook: **File → Upload notebook**
4. Run cells in order:
   - **Cell 1.1**: Install dependencies
   - **Cell 1.2**: Upload `moby-dick.txt` when prompted (exists under folder Data in the github)
   - **Cell 1.3**: Define and test the normalization function
   - **Cell 1.4**: Generate visualizations
5. Or run all at once: **Runtime → Run all**

### Running Locally
```bash
# Install dependencies
pip install nltk matplotlib numpy

# Download NLTK data (run in Python)
import nltk
nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')

# Open notebook
jupyter notebook HW0_Counting_Tokens.ipynb
```

---

## Notebook Structure

### 1.1 Setup / Installs
- Installs NLTK library
- Downloads required NLTK data packages
- Imports all necessary libraries

### 1.2 Text File
- Uploads plain text file (moby-dick.txt)
- Verifies file loaded correctly
- Counts total tokens
- Confirms meets 50,000+ token requirement

### 1.3 Normalize and Count

#### Function: `normalize_and_count()`

Main function that normalizes text and counts token frequencies.

**Parameters:**
- `text` (str): Raw text to process
- `lowercase` (bool): Convert all tokens to lowercase
- `remove_punctuation` (bool): Remove punctuation-only tokens **(ADDITIONAL OPTION 1)**
- `remove_numbers` (bool): Remove numeric-only tokens **(ADDITIONAL OPTION 2)**
- `remove_stopwords` (bool): Remove common English stopwords
- `use_stemming` (bool): Apply Porter Stemmer
- `use_lemmatization` (bool): Apply lemmatization
- `min_length` (int): Minimum token length (0 = keep all) **(ADDITIONAL OPTION 3)**

**Returns:**
- List of tuples: `[(token, count), ...]` sorted by frequency (descending)

**Processing Order:**
1. Tokenization
2. Lowercase conversion (if enabled)
3. Punctuation removal (if enabled)
4. Number removal (if enabled)
5. Stopword removal (if enabled)
6. Stemming (if enabled)
7. Lemmatization (if enabled)
8. Minimum length filter (if enabled)
9. Count tokens with Counter
10. Sort by frequency

**Usage Example:**
```python
results = normalize_and_count(cleaned_text,
                              lowercase=True,
                              remove_punctuation=True,
                              remove_numbers=True,
                              remove_stopwords=True,
                              use_lemmatization=True,
                              min_length=2)
```

**Sample Output:**
```
Total unique tokens (types): 18004
Total tokens processed: 108638

TOP 10 MOST COMMON TOKENS:
whale                    1335
one                       917
like                      579
upon                      565
ship                      537
ahab                      495
man                       483
sea                       461
ye                        456
old                       441
```

#### Function: `clean_gutenberg_text()`

Removes Project Gutenberg header and footer metadata.

**Parameters:**
- `text` (str): Raw text from Project Gutenberg

**Returns:**
- `str`: Cleaned text with only novel content

**Usage:**
```python
cleaned_text = clean_gutenberg_text(raw_text)
```

### 1.4 Visualization
- Creates comparison plots (4 subplots with different scales)
- Generates final log-log plot for report
- Demonstrates Zipf's Law

---

## Configuration Used for Final Results

The final analysis used these settings:
```python
results = normalize_and_count(cleaned_text,
                              lowercase=True,           # Case-insensitive
                              remove_punctuation=True,  # Clean tokens
                              remove_numbers=True,      # Remove numeric noise
                              remove_stopwords=True,    # Focus on content words
                              use_stemming=False,       # Not used
                              use_lemmatization=True,   # Reduce to base forms
                              min_length=2)             # Remove single chars
```

**Why these options:**
- **Lowercase**: Treats "Whale" and "whale" as the same token
- **Remove punctuation**: Eliminates noise like standalone commas and periods
- **Remove numbers**: Filters chapter numbers and page references
- **Remove stopwords**: Removes high-frequency but low-content words
- **Lemmatization**: More accurate than stemming (e.g., "better" → "good")
- **Min length 2**: Removes single-character artifacts

**Results:**
- Reduced from 259,381 raw tokens to 108,638 normalized tokens
- 18,004 unique token types
- Most common: "whale" (1,335 occurrences)

---

## Additional Notes

### Method Used
This implementation uses **Method 2** from the assignment: a function in an interactive notebook where users control preprocessing by modifying function parameters (not command-line arguments).

### Development Approach
Built incrementally following best practices:
1. Started with simple tokenization and counting
2. Added lowercase normalization
3. Added filtering options (punctuation, numbers)
4. Added stopword removal
5. Added stemming/lemmatization options
6. Added minimum length filter
7. Tested after each addition

### Gutenberg Metadata Handling
The notebook includes a `clean_gutenberg_text()` function to remove Project Gutenberg licensing headers and footers, ensuring analysis focuses only on the novel's actual content.

---

## Files Referenced
- **Input**: `../Data/moby-dick.txt` - Plain text from Project Gutenberg
- **Output**: ../Results/token_frequency_plot.png - Token frequency counts and visualization plots
