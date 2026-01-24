# NLP Homework 0: Token Counting

## What This Does

This is my implementation for the first NLP assignment. It takes a text file, cleans it up using different normalization methods, counts how often each word appears, and makes some plots to visualize the results.

I used Moby Dick from Project Gutenberg as my text source.

## Files
```
Code/
├── README.md
└── HW0_Counting_Tokens.ipynb
```

The notebook has all my code organized into sections for the different parts of the assignment.

## Setup

You'll need Python 3.7+ and these libraries:
- nltk
- matplotlib  
- numpy

If you're using Google Colab (which I recommend), just run the first cell and it'll install everything. 

The notebook also downloads some NLTK data files automatically:
- punkt (for splitting text into words)
- stopwords (list of common words like "the", "a", etc)
- wordnet (for lemmatization)
- omw-1.4 (needed to make lemmatization work)

## Running the Code

### In Google Colab
1. Open the notebook in Colab
2. Run the cells in order from top to bottom
3. When you get to the upload cell, upload your text file (I used moby-dick.txt)
4. Keep running the rest of the cells
5. You'll see the token counts printed out and some plots at the end

### Running Locally
If you want to run this on your own machine:
1. Install the libraries listed above
2. Put your text file in the same folder as the notebook
3. In the file loading section, you'll need to comment out the upload part and just use the filename directly
4. Run all the cells

## How to Use the Main Function

The main function is called `normalize_and_count()` and it has a bunch of options you can turn on/off:
```python
normalize_and_count(text,
                   lowercase=False,
                   remove_punctuation=False,
                   remove_numbers=False,
                   remove_stopwords=False,
                   use_stemming=False,
                   use_lemmatization=False,
                   min_length=0)
```

Here's what I used for my final results:
```python
results = normalize_and_count(cleaned_text,
                              lowercase=True,
                              remove_punctuation=True,
                              remove_numbers=True,
                              remove_stopwords=True,
                              use_lemmatization=True,
                              min_length=2)
```

### What Each Option Does

**Required options:**
- `lowercase` - makes everything lowercase
- `use_lemmatization` - converts words to their base form (running → run)
- `use_stemming` - simpler version of lemmatization (don't use both at once!)
- `remove_stopwords` - removes common words like "the", "and", "is"

**My additional options:**
- `remove_punctuation` - gets rid of punctuation-only tokens 
- `remove_numbers` - removes pure number tokens like "123"
- `min_length` - only keeps tokens that are at least this many characters (I used 2 to filter out single letters)

I added these three extra options because when I first ran the code, I was getting a lot of junk in my results - random punctuation marks, numbers that weren't meaningful, and single letters. These filters cleaned that up.

## What You Get

The notebook outputs:
- How many unique words there are
- The top 10 most common words with their counts
- The 10 least common words  
- A bunch of plots showing the frequency distribution

The plots show the same data with different scales (linear, log on x, log on y, log on both). The log-log plot works best because it shows Zipf's law more clearly.

## Extra Function: Cleaning Gutenberg Files

I added a `clean_gutenberg_text()` function that strips out the Project Gutenberg header and footer. This is useful because otherwise you get words like "gutenberg" and "ebook" showing up in your results even though they're not actually part of the book.

## Input File Info

- Format: plain text (.txt file)
- Needs to be at least 50,000 tokens
- Should be actual natural language, not already processed

I used moby-dick.txt from Project Gutenberg which has about 260,000 tokens, so way more than the minimum.

## Troubleshooting

**NLTK errors**: If you get errors about missing NLTK data, run `nltk.download('all')` 

**Can't find the file**: Make sure the filename in the code matches your actual file name exactly

**Plots not showing**: They should show automatically in Colab. In regular Jupyter you might need to add `%matplotlib inline` at the top

## What I Used

- NLTK for all the text processing stuff
- Matplotlib for making the plots
- The text file is from Project Gutenberg
- I wrote all the code myself but used NLTK documentation when I wasn't sure how something worked

## Author
[Chaima Zaghouani]  
Winter 2026
