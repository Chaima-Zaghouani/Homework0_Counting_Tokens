# NLP Homework 0: Counting Tokens - Project Report

**Winter 2026 Semester**  
**Author**: Chaima Zaghouani

---

## 1. Overview

This assignment is designed to introduce fundamental text processing and analysis techniques in Natural Language Processing. The main goal is to experiment with text normalization methods and understand how different preprocessing choices affect token frequency distributions. Through this project, I built a flexible text processing tool that reads plain text files, applies various normalization techniques, counts token frequencies, and visualizes the results to observe patterns like Zipf's Law in natural language.

---

## 2. Requirements

The assignment is structured around four main steps that progressively build a complete text analysis pipeline:

### 2.1 Data

The first requirement was to download a plain text file containing natural language with at least 50,000 total tokens. I selected **Moby Dick** by Herman Melville from Project Gutenberg (https://www.gutenberg.org/ebooks/2701). This classic novel contains **259,381 tokens** in its raw form, well exceeding the minimum requirement.

The text file is available in my GitHub repository under the `Data/` folder, which contains:
- `moby-dick.txt` - The complete text of the novel
- `data_description.txt` - A description of the data source and basic statistics

I chose Moby Dick because it's a well-known literary work with rich maritime vocabulary and technical whaling terminology, making it interesting for linguistic analysis. The novel also provides a diverse vocabulary that goes beyond everyday language.

One challenge I encountered was that the Project Gutenberg file includes metadata (licensing information, legal notices, and production notes) at the beginning and end of the text. To handle this, I implemented a custom cleaning function that removes everything before "START OF THE PROJECT GUTENBERG EBOOK" and after "END OF THE PROJECT GUTENBERG EBOOK" markers, ensuring only the actual novel content is analyzed.

### 2.2 Methodology

The second requirement was to write code that normalizes (preprocesses) the text and counts tokens to produce a sorted frequency list. I implemented this using **Method 2** from the assignment options, which uses a function in an interactive notebook (`.ipynb` file).

#### Development Environment

I developed my solution using **Google Colab**, which provides a convenient cloud-based Jupyter notebook environment with pre-installed libraries. My complete implementation can be found in `Code/HW0_Counting_Tokens.ipynb` in the GitHub repository.

#### Implementation Approach

I chose Method 2 because I'm comfortable with notebook-based development and find it easier to test and visualize results interactively. The assignment also offered Method 1 (command-line arguments), but the notebook approach better suits my workflow and makes it simple to experiment with different configurations.

My implementation centers around a main function called `normalize_and_count()` that processes text through a pipeline of normalization steps. Here's how the function is called:
```python
results = normalize_and_count(raw_text,
                              lowercase=True,
                              remove_punctuation=True,
                              remove_numbers=True,
                              remove_stopwords=True,
                              use_stemming=False,
                              use_lemmatization=True,
                              min_length=2)
```

#### Normalization Options

The function provides several controllable preprocessing options:

**Required Options:**

1. **`lowercase` (bool)**: Converts all text to lowercase
   - Purpose: Ensures "Whale" and "whale" are counted as the same token
   - Example: "The Whale" → "the whale"

2. **`use_lemmatization` (bool)**: Reduces words to their dictionary base form
   - Purpose: Groups different forms of the same word together
   - Example: "running", "runs", "ran" → "run"
   - Uses NLTK's WordNet Lemmatizer for linguistically accurate results

3. **`use_stemming` (bool)**: Alternative to lemmatization using Porter Stemmer
   - Purpose: Faster but cruder word reduction
   - Example: "running" → "run", but "better" → "better" (less accurate)
   - Note: Only one of stemming or lemmatization should be used at a time

4. **`remove_stopwords` (bool)**: Removes common English words
   - Purpose: Filters out grammatical words that don't carry much meaning
   - Examples removed: "the", "a", "is", "and", "of"
   - Uses NLTK's pre-built stopword list specifically for the English language (since Moby Dick is written in English). NLTK provides stopword lists for multiple languages, but I selected 'english' to match the text's language.

**Additional Options (Beyond Requirements):**

5. **`remove_punctuation` (bool)**: Removes pure punctuation tokens
   - Purpose: Tokenization often separates punctuation into standalone tokens (e.g., ["whale", ","]) which don't contribute to semantic understanding
   - Why useful: Prevents clutter from commas, periods, and other punctuation marks appearing in frequency counts

6. **`remove_numbers` (bool)**: Removes purely numeric tokens
   - Purpose: Filters out chapter numbers, dates, page references, and other numeric artifacts
   - Why useful: For vocabulary analysis, numbers like "1851" or "42" don't contribute meaningful information about themes or content

7. **`min_length` (int)**: Keeps only tokens with at least N characters
   - Purpose: Removes single-character tokens and very short words that are often tokenization errors
   - Why useful: Single letters rarely carry meaning; setting min_length=2 removes noise while preserving short meaningful words like "ye" or "so"

#### Processing Pipeline

The function processes text through these sequential steps:
1. Tokenization using NLTK's `word_tokenize()`
2. Lowercase conversion (if enabled)
3. Punctuation filtering (if enabled)
4. Number removal (if enabled)
5. Stopword removal (if enabled)
6. Stemming or lemmatization (if enabled)
7. Minimum length filtering (if enabled)
8. Frequency counting using Python's `Counter` class
9. Sorting by frequency (highest to lowest)

This modular design allows users to easily experiment with different normalization combinations by simply changing the function parameters without modifying the code itself.

### 2.3 Visualization

The third requirement was to visualize the token frequency distribution to better understand the patterns in the data. I used **Matplotlib**, a standard Python plotting library, to create visualizations showing the relationship between token rank and frequency.

The assignment asked us to experiment with different axis scales (linear vs. logarithmic) to find the most interpretable visualization. I created four comparison plots:
- Linear scale (both axes)
- Log scale on X-axis only
- Log scale on Y-axis only
- Log-log scale (both axes)

**Key Finding**: The log-log scale proved to be the most informative. Here's why:

With linear axes, the plot was essentially unreadable - a huge spike at the left (high-frequency words) and then everything else compressed near zero. You couldn't see any pattern at all.

The log-log scale transformed the data into a roughly straight diagonal line, which reveals **Zipf's Law** - a fundamental pattern in natural language where word frequency is inversely proportional to rank. This means:
- The most common word appears ~2× as often as the 2nd most common
- The 2nd most common appears ~2× as often as the 4th most common
- And so on...

The log-log visualization makes this power-law relationship visible and interpretable. The straight line on a log-log plot is the signature of Zipf's Law, confirming that even after normalization, natural language maintains its characteristic frequency distribution.

![Token Frequency Distribution](Results/token_frequency_plot.png)

**Figure 1**: Token frequency distribution in Moby Dick plotted on log-log scale. The x-axis shows token rank (1st most common, 2nd most common, etc.) and the y-axis shows frequency. The roughly linear pattern demonstrates Zipf's Law in natural language.

### 2.4 Findings

The final requirement was to analyze the results and answer specific questions about patterns in the data.

#### Sample Output

After applying full normalization (lowercase, lemmatization, stopwords removed, punctuation removed, numbers removed, min_length=2), my results were:

**Statistics:**
- Total tokens processed: 110,311
- Unique token types: 18,004
- Reduction from raw text: ~57% of tokens filtered

**Top 10 Most Common Tokens:**

| Rank | Token  | Count |
|------|--------|-------|
| 1    | whale  | 1,338 |
| 2    | one    | 918   |
| 3    | like   | 579   |
| 4    | upon   | 567   |
| 5    | ship   | 537   |
| 6    | ahab   | 495   |
| 7    | man    | 483   |
| 8    | sea    | 461   |
| 9    | ye     | 456   |
| 10   | old    | 443   |

**Bottom 10 Least Common Tokens (appearing once):**
treatment, web, hart, originator, network, confirmed, pg, includes, subscribe, newsletter

#### Analysis: Top of the List

Looking at the most frequent tokens, "whale" dominates with 1,338 occurrences, which makes perfect sense for a book about whaling. Beyond just being common words, I noticed several interesting patterns:

**They're concrete nouns about the book's setting**: Words like "whale", "ship", "sea", and "man" are the physical subjects of the story. This shows that simple frequency counting can actually reveal a document's main topics without reading it.

**Character names appear frequently**: "Ahab" (the captain) appears 495 times, showing that important characters naturally generate high token counts in narrative text.

**Some generic words survived stopword removal**: Words like "one", "upon", and "like" made it through even though they're fairly generic. They're not in NLTK's standard stopword list, but they're still more about grammatical relationships than specific content.

**Most are short, simple words**: "man", "sea", "old", "ye" - these are basic Anglo-Saxon words, not complex vocabulary. Even in literary text, the most frequent words tend to be fundamental terms.

#### Analysis: Bottom of the List

The least common tokens (all appearing exactly once) tell a different story. Words like "treatment", "web", "network", "subscribe", and "newsletter" are clearly **not from the novel** - they're Project Gutenberg metadata that my cleaning function didn't catch.

This taught me an important lesson: text cleaning is iterative. Even with preprocessing, some noise can remain. These metadata tokens should have been filtered out more aggressively. In a more thorough analysis, I would improve the cleaning function to strip more of the header and footer content.

#### Comparison to Zipf's Law

After reading the Wikipedia page on word frequencies, I found that my results closely follow Zipf's Law. The log-log plot shows a roughly linear relationship between rank and frequency, which is exactly what the law predicts - the most common word appears about twice as often as the second most common, three times as often as the third, and so on.

The pattern isn't perfectly straight though. There's some curvature, especially at the extremes. This is normal - real text approximates Zipf's Law but doesn't follow it exactly.

One difference from typical Zipf's Law examples is that my distribution focuses on content words only (since I removed stopwords). Usually, Zipf's Law demonstrations include function words like "the" and "of" at the very top. By filtering those out, my top token is "whale" (a noun) instead. However, the overall power-law pattern remains the same.

#### Impact of Stopword Removal

This analysis clearly demonstrates why stopword removal is so powerful in NLP:

My token count went from **259,381** (raw) down to **110,311** (normalized) - a **57% reduction**. Most of this reduction came from removing stopwords.

If stopwords were included, words like "the" would completely dominate. In typical English text, "the" alone accounts for about 7% of all tokens. The top 10 stopwords combined can make up 25% or more of a corpus.

By contrast, "whale" (my most common content word) appears 1,338 times - only about 1.2% of the processed corpus. Even removing all my top 10 content words would only eliminate roughly 6,000 tokens (about 5% of the total).

**Key Insight**: Stopwords appear constantly but carry little semantic meaning. Content words (nouns, verbs, adjectives) appear less frequently but carry the actual information that distinguishes one text from another. This is why stopword removal is valuable for NLP tasks like topic modeling or document classification - you remove a lot of data but keep the meaningful content.

#### What I Learned

This assignment taught me several practical lessons that went beyond just the technical requirements:

**Text preprocessing is messier than expected.** Even after writing a cleaning function to remove Project Gutenberg metadata, some artifacts still appeared in my results. I learned that cleaning is iterative - you check your output, find problems, and refine your approach.

**Choosing the right normalization matters.** I decided to use lemmatization instead of stemming because lemmatization produces actual dictionary words ("whale") while stemming produces stems ("whal"). Lemmatization is slower but the results are more interpretable. I also had to decide on a minimum token length - I chose 2 to filter out single letters while keeping meaningful short words.

**Visualization choices are crucial.** My first plot with linear axes was completely useless - everything was compressed and unreadable. Only after trying log-log scale did Zipf's Law become visible. This taught me that understanding your data's mathematical properties helps you choose the right visualization.

**NLTK has both strengths and quirks.** It made tokenization and lemmatization easy with built-in functions, but I ran into some frustrations. I had to download multiple data packages (some with unclear error messages), and the stopword list wasn't comprehensive enough - it let through words like "upon" and "ye" that probably should have been filtered.

**Language has mathematical structure.** Seeing Zipf's Law emerge so clearly from real text was surprising. This isn't just a theoretical concept - it's a fundamental property of how language works. Understanding these patterns seems essential for effective NLP.

If I had more time, I would explore comparing different types of texts (scientific papers vs. novels, modern vs. classic literature) to see how their frequency distributions differ. I'd also improve my cleaning function to catch more metadata and experiment with more sophisticated normalization techniques.

---

## 3. Deliverables

This project submission includes:

1. **Code**: Complete implementation in Jupyter notebook format
   - Location: `Code/HW0_Counting_Tokens.ipynb`
   - Documentation: `Code/README.md`

2. **Report**: This document (REPORT.md) containing:
   - Data description and source
   - Methodology and implementation details
   - Sample output with visualizations
   - Findings and analysis
   - Learning reflections

3. **Data**: Input text file and description
   - Location: `Data/moby-dick.txt`
   - Description: `Data/data_description.txt`

4. **Results**: Visualization outputs
   - Location: `Results/token_frequency_plot.png`

**GitHub Repository**: [https://github.com/Chaima-Zaghouani/Homework0_Counting_Tokens](https://github.com/Chaima-Zaghouani/Homework0_Counting_Tokens)

All materials are organized in a clear directory structure for easy navigation and reproducibility.


