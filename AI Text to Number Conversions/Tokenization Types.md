**Tokenization** is the process of breaking a text down into smaller units, called **tokens** (such as words, characters, or subwords), before passing them to a machine learning or NLP model.

The three primary levels of tokenization are **word-level**, **character-level**, and **subword-level** tokenization.

---

Comparison of Tokenization Strategies

|Type|Unit|Pros|Cons|Popular Algorithms / Examples|
|---|---|---|---|---|
|**Word-level**|Full words|Simple, intuitive; preserves clear semantic meaning.|Explodes vocabulary size; completely fails at Out-of-Vocabulary (OOV) words.|Whitespace splitting, RegEx tokenizers, SpaCy, NLTK.|
|**Character-level**|Individual letters / symbols|Tiny vocabulary; virtually zero OOV issues; handles misspellings well.|Sequences become extremely long; loses word-level meaning; computationally heavy.|Character-based CNNs, basic string mapping.|
|**Subword-level**|High-frequency word parts|Best of both worlds; handles unseen words by breaking them into known chunks; manageable vocabulary.|Slightly more complex preprocessing pipeline.|**BPE**, **WordPiece**, **SentencePiece** (Used by Modern LLMs like GPT, BERT).|

---

Modern Subword Algorithms (Industry Standard)

Because modern language models rely heavily on subword tokenization, three algorithms dominate the field:

- **Byte-Pair Encoding (BPE):** Starts with character-level tokens and iteratively merges the most frequent adjacent pairs. (Used by **GPT models, RoBERTa, LLaMA**).
- **WordPiece:** Similar to BPE, but selects pair merges based on maximizing the likelihood of the training data according to a language model, rather than just raw frequency. (Used by **BERT**).
- **SentencePiece:** Treats the input as a raw byte stream (including spaces as a special character `_`), meaning it doesn't require a language-specific pre-tokenization step. Great for multilingual models. (Used by **T5, ALBERT**).

Other Specialized Tokenization Types

- **Sentence Tokenization:** Splitting a document into individual sentences (often looking for punctuation boundaries like periods, question marks, and exclamation points while handling abbreviations like "Mr.").
- **RegEx Tokenization:** Custom tokenization based on defined regular expression patterns (e.g., pulling out only hashtags, emojis, or phone numbers).

Would you like to explore **how subword algorithms handle a specific word** (like "unbelievable"), or see how to implement one of these tokenizers in **Hugging Face / Python**?