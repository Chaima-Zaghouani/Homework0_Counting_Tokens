# NLP Homework 0: Counting Tokens - Project Report
**Winter 2026 Semester**  
**Author**: Chaima Zaghouani

---

## 1. DATA

I selected *Moby Dick* by Herman Melville from Project Gutenberg (https://www.gutenberg.org/ebooks/2701) as my text source. This classic 19th-century novel, published in 1851, tells the story of Captain Ahab's obsessive quest to hunt the white whale, Moby Dick.

The text file contains **259,381 tokens** in its raw form, significantly exceeding the 50,000 token requirement. What I found particularly interesting about this text is its rich maritime vocabulary and technical whaling terminology. The novel includes detailed descriptions of whaling operations, ship anatomy, and oceanographic observations, providing a diverse and specialized vocabulary that makes it an excellent candidate for NLP analysis.

The file also contained Project Gutenberg metadata (licensing information, legal notices, and production notes at the beginning and end), which I removed using a custom cleaning function to ensure only the novel's actual content was analyzed. This preprocessing step was important to avoid having terms like "gutenberg," "ebook," and "license" artificially inflate the token counts.

---

## 2. METHODOLOGY

### High-Level Approach

I implemented **Method 2** (function in interactive notebook) using Google Colab as my development environment. My approach involved building a modular `normalize_and_count()` function that processes text through a sequential pipeline of normalization steps, each controlled by an optional boolean parameter or numerical threshold.

The core design philosophy was to make the function flexible and user-friendly: users can enable or disable any combination of preprocessing options by simply passing parameters to the function, rather than editing the code directly. This approach makes it easy to experiment with different normalization configurations to find the most informative results.

### Implementation Process

I developed the code incrementally:
1. Started with basic tokenization using NLTK's `word_tokenize()`
2. Added lowercase normalization
3. Implemented filtering for punctuation and numbers
4. Integrated stopword removal using NLTK's pre-built list
5. Added stemming and lemmatization options
6. Implemented minimum token length filtering
7. Used Python's `Counter` class for efficient frequency counting
8. Sorted results by frequency in descending order

I tested each feature after adding it to ensure correctness before moving to the next step.

### Normalization Options

The `normalize_and_count()` function provides the following user-controllable options:

**Required Options:**
- **`lowercase`** (bool): Converts all tokens to lowercase for case-insensitive analysis
- **`use_lemmatization`** (bool): Reduces words to their dictionary base form using WordNet Lemmatizer (e.g., "running" → "run", "better" → "good")
- **`use_stemming`** (bool): Applies Porter Stemmer to reduce words to stems (alternative to lemmatization)
- **`remove_stopwords`** (bool): Removes common English stopwords using NLTK's pre-built list

**Additional Options (Beyond Requirements):**

1. **`remove_punctuation`** (bool)
   - Removes tokens that consist entirely of punctuation marks
   - **Why useful**: Tokenization often separates punctuation into standalone tokens (e.g., "whale," becomes ["whale", ","]). These punctuation tokens are noise that don't contribute to semantic understanding and would clutter the frequency analysis.

2. **`remove_numbers`** (bool)
   - Removes tokens that are purely numeric (e.g., "1851", "42", "100")
   - **Why useful**: Text files often contain chapter numbers, page references, dates, and other numeric artifacts. For literary analysis focusing on vocabulary and themes, these numbers are not meaningful and can be safely filtered out.

3. **`min_length`** (int)
   - Filters out tokens shorter than the specified length (e.g., `min_length=2` removes single-character tokens)
   - **Why useful**: Single characters often result from tokenization errors, abbreviations, or other artifacts. They rarely carry semantic meaning in literary analysis. Setting a minimum length (typically 2-3 characters) removes this noise while preserving meaningful short words like "is", "an", "by".

### Final Configuration

After experimentation, I determined that the following configuration produced the most informative results for analyzing *Moby Dick*:
```python
results = normalize_and_count(cleaned_text,
                              lowercase=True,
                              remove_punctuation=True,
                              remove_numbers=True,
                              remove_stopwords=True,
                              use_lemmatization=True,  # NOT stemming
                              min_length=2)
```

This configuration:
- Reduced the corpus from 259,381 raw tokens to **108,638 processed tokens**
- Produced **18,004 unique token types**
- Removed ~58% of tokens while preserving semantic content
- Clearly revealed the novel's core themes and vocabulary

I chose **lemmatization over stemming** because lemmatization is linguistically more accurate, returning proper dictionary forms rather than crude stems.

---

## 3. SAMPLE OUTPUT

### Configuration Used
- Lowercase conversion
- Lemmatization (WordNet)
- Stopword removal
- Punctuation removal
- Number removal
- Minimum length: 2 characters
- Stemming: Not used

### Statistics
- **Total tokens processed**: 108,638
- **Unique token types**: 18,004
- **Reduction from raw text**: ~58% of tokens filtered

### Top 10 Most Common Tokens

| Rank | Token  | Count |
|------|--------|-------|
| 1    | whale  | 1,335 |
| 2    | one    | 917   |
| 3    | like   | 579   |
| 4    | upon   | 565   |
| 5    | ship   | 537   |
| 6    | ahab   | 495   |
| 7    | man    | 483   |
| 8    | sea    | 461   |
| 9    | ye     | 456   |
| 10   | old    | 441   |

### Bottom 10 Least Common Tokens

| Token              | Count |
|--------------------|-------|
| halfspent          | 1     |
| suction            | 1     |
| button-like        | 1     |
| ixion              | 1     |
| liberated          | 1     |
| dirgelike          | 1     |
| sheathed           | 1     |
| devious-cruising   | 1     |
| retracing          | 1     |
| —because           | 1     |

### Visualization

![Token Frequency Distribution](Results/token_frequency_plot.png)

**Figure 1**: Token frequency distribution in *Moby Dick* plotted on log-log scale. The x-axis shows token rank (1st most common, 2nd most common, etc.) and the y-axis shows frequency. The roughly linear pattern in the middle section demonstrates Zipf's Law, with deviations at the extremes due to stopword removal (top) and the long tail of rare words (bottom).

---
## 4. DISCUSSION

### Part A: Analysis of Results

#### What I noticed about the top words

The most common word is 'whale' with 1,335 occurrences, which makes perfect sense since the whole book is about hunting a whale. The other top words like 'ship', 'sea', 'ahab', and 'man' also fit with the story's theme. 

What's interesting is that after removing stopwords, the remaining frequent words actually tell you what the book is about without even reading it. They're all concrete things - whale, ship, sea - not abstract concepts. This shows that simple word counting can reveal a document's main topics.

#### What I noticed about the rare words

At the bottom of my list are words that appear only once. Many of them are unusual descriptive words like "halfspent", "button-like", "dirgelike", or "devious-cruising". Some are very specific technical terms or creative compound words that Melville made up. 

These rare words are longer and more complex than the common words. Melville used them for precise descriptions in specific moments, but they're not central to the story, which is why they only appear once.

#### Comparison to Zipf's Law

When I plotted my results on a log-log scale, I was honestly surprised to see such a clear straight line in the middle section. This is exactly what Zipf's Law predicts - that word frequency is inversely proportional to rank.

My top word 'whale' appears 1,335 times, and the 10th word 'old' appears 441 times, which is roughly a 3:1 ratio. Zipf's Law would predict closer to 10:1, but the deviation makes sense because I removed stopwords that would normally be at the very top.

The plot doesn't follow a perfect line at the extremes though. At the top, there's a steeper drop because I removed all the stopwords like 'the' and 'a'. At the bottom, the graph flattens out because thousands of words appear exactly once.

What really struck me is that this pattern appears naturally in the text. I didn't force it - it's just how language works.

#### Stopwords vs. content words

Removing stopwords had a HUGE impact. I went from about 259,000 tokens down to about 108,000 - that's removing almost 60% of the text! This happens because words like 'the', 'a', 'and', 'of' appear hundreds or thousands of times each.

In contrast, even removing 'whale' (the most common content word at 1,335 times) would only remove about 1% of my tokens. Most other words appear way less - maybe 10-50 times, or even just once.

This really shows Zipf's Law in action: a few words (stopwords) make up a huge percentage of the text, while thousands of different words (content words) are used rarely. That's why stopword removal is so powerful for NLP - you remove half the data but keep most of the meaning.

---

### Part B: What I Learned

This assignment taught me way more than I expected. Here's what actually stuck with me:

#### Working with NLTK

Before this, I'd never used NLTK. I learned the difference between stemming and lemmatization - stemming just chops off word endings (quick but crude), while lemmatization actually finds the dictionary form of words (slower but more accurate). I ended up using lemmatization because it gave better results.

I also learned to use their pre-built stopword lists instead of making my own tiny list. It makes sense to use a tested list of 100+ stopwords rather than trying to remember them myself.

#### The Project Gutenberg problem

This was frustrating at first. When I ran my initial analysis, words like "gutenberg", "license", and "ebook" were showing up in my results. I realized the text file had all this legal stuff at the beginning and end. 

I had to write a function to strip out everything before "START OF THE PROJECT GUTENBERG EBOOK" and after "END OF...". After cleaning the text, my results made way more sense. Lesson learned: always look at your actual data file, not just assume it's clean.

#### Visualization was harder than I thought

My first plot with normal scales was useless. Everything just looked like a huge spike on the left and then nothing. I couldn't see any pattern at all.

Then I tried log-log scale and suddenly it was obvious - a nearly straight line showing Zipf's Law. This taught me that sometimes the right visualization is everything. The data was always there, I just couldn't see it with the wrong axes.

#### How skewed language actually is

I knew in theory that some words are more common than others, but seeing it was different. 'Whale' appears 1,335 times. Thousands of words appear exactly once. That's wild. 

This isn't just a quirk of this book - it's how ALL language works. Understanding this skewed distribution seems really important for NLP. Like, if I'm training a model, most words in my vocabulary will have very few examples.

#### Building things step by step

I didn't write all the code at once. I started with just counting words, then added lowercase, then punctuation removal, then stopwords, etc. Testing after each step meant when something broke, I knew exactly what caused it.

This seems obvious now, but it saved me so much debugging time.

#### What surprised me

I was surprised that:
- Simple frequency counting actually reveals the book's topics (whales, ships, sea)
- Removing stopwords eliminates almost 60% of tokens
- Zipf's Law is SO clear in the data - I expected more noise
- Lemmatization actually changes results noticeably compared to stemming
- How much metadata was in the "plain text" file from Gutenberg

#### Skills I'll use again

- Text preprocessing pipelines (tokenization, normalization, filtering)
- When to use log scales in plots
- NLTK basics that I can build on for future assignments  
- How to handle messy real-world text files
- Python Counter for efficient counting

The biggest takeaway is that language has mathematical structure. Zipf's Law isn't just a random fact - it's a fundamental property that explains why stopword removal works, why vocabulary keeps growing with more text, and probably a lot of other NLP techniques I haven't learned yet.

---
