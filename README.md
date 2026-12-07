# DSA495-moby-dick-word-frequency
This is the word frequency in the book Moby dick
1. Project Overview
This project uses text analysis to examine Moby-Dick; or, The Whale by Herman Melville. The goal is to identify the most frequently used words throughout the novel and look for patterns in the author's writing.
Python is used to extract, clean, and analyze the text. The project produces word frequency counts, a bar chart showing the 20 most common words, and a word cloud.
Team Members
Nicholas Grizales
3. Project Task
Using Moby Dick I will clean and analyze the text to identify the most frequently used words and display the results through tables and visualizations.
4. Input and Expected Output
Input: The EPUB version of Moby-Dick by Herman Melville.
Expected Output:
A cleaned version of the novel's text.
A count of how frequently each word appears.
A list of the 20 most frequently used words.
A bar chart showing the most common words.
A word cloud displaying frequently used words.
A CSV file containing all word frequency counts.
5. Background and Motivation
 My grandfather used to read this book to me when I was younger and I wanted to do something that reminded me of him and I wanted to explore how text analysis can identify repeated words and patterns in a novel.
6. Intended Output and Success
The project will produce word frequency counts, visualizations, and a CSV file containing the results. The results can be used by readers or researchers interested in examining language patterns in literature.
The project will be successful if it accurately counts word occurrences, removes common words that are less useful for interpretation, and clearly displays the most frequently used words.
7. Preferred Data
Dataset: Moby-Dick; or, The Whale
Author: Herman Melville Source: Project Gutenberg Data Format: EPUB Unit of Analysis: Individual words from the novel. Collection Process: I downloaded the EPUB version of Moby-Dick and uploaded it into Google Colab. I used Python to open the file and extract the text from the book. Relevant Text: The project uses the text from the novel. I converted the text to lowercase, removed punctuation and numbers, and removed common words like "the," "and," and "of" so I could focus on the words that appear most often. Approximate Size: The dataset contains the full novel. Python is used to calculate the total number of words and unique words. Access and Licensing: The book is available for free through Project Gutenberg. The original novel is in the public domain in the United States. I will give credit to the original source when using the text. The EPUB file does not need to be included in the GitHub repository because anyone can download the book directly from Project Gutenberg.
8. Feasibility and Immediate Next Steps

The project is manageable because I was able to download the EPUB file and successfully load the text into Google Colab.
Minimum Project Goals:
Load the text from the EPUB file.
Clean the text by converting it to lowercase and removing punctuation and numbers. Remove common English words that do not add much meaning. Count how often each word appears. Create a bar chart showing the 20 most frequently used words. Create a word cloud to display the results. Save the word frequency results as a CSV file. Largest Risk: One possible issue is that the EPUB file may contain extra text, such as introductions or other information that is not part of the actual novel. This could affect the results. Backup Plan: If extra text is included, I can remove it before running the analysis.
Immediate Next Steps: Finish organizing the notebook and results in GitHub. Save the charts and word frequency data. Make sure the notebook runs correctly from beginning to end.
9. Possible Methods and Evaluation I am using Python to analyze the text and find which words appear most often in the novel. The main steps include: Using EbookLib and BeautifulSoup to extract the text from the EPUB file. Using regular expressions to clean the text and remove punctuation and numbers. Removing common English stopwords.
Using Counter to count how many times each word appears. Using Pandas to organize the word frequency results. Using Matplotlib to create a bar chart.
11. AI-Use Statement

I used Gemmini to help with writing and organizing the Python code for this project. It helped me understand how to extract text from an EPUB file, clean the text, count word frequencies, and create visualizations.
I selected the project topic and obtained the novel before using AI assistance. I ran the code in Google Colab and checked that each step worked correctly. I reviewed the suggestions and used the ones that helped with the project.




Using WordCloud to create a word cloud.

I will check the results to make sure the word counts are accurate and that the charts correctly display the most frequently used words.
