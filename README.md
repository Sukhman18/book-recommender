# book recommendation engine

content-based recommender that suggests similar books using cosine similarity on text features.

## how it works

- loads book metadata (title, author, description) from CSV
- vectorizes the text using `CountVectorizer`
- computes pairwise cosine similarity between all books
- given a book title, returns the top-N most similar books

## setup

```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook book-recommender.ipynb
```

## what I learned

this was a good intro to recommendation systems — how feature vectors work, why cosine similarity makes sense for text, and where content-based filtering falls short compared to collaborative approaches.

---

*built as part of my AI coursework*
