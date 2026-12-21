# Information Retrieval Systems

Implementations of the three classic information retrieval models (Boolean, vector space and probabilistic), evaluated on the Cranfield collection and served through a small Django web app. Built for the Information Retrieval course at the Universidad de La Habana.

Authors: Claudia Olavarrieta Martínez and Marcos Adrián Valdivié Rodríguez.

The original Spanish write-up is in [README.es.md](README.es.md).

## Design

All models share one set of base classes (`basics` module), so a new model only has to provide its own pieces:

- **`BasicModel`:** combines a storage, a vectorizer, a document processor, a query processor and a consultor. It provides `AddDocument` and an abstract `Consult` method.
- **`BasicProcessor` / `BasicQueryProcessor`:** turn documents and queries into vectors.
- **`BasicConsultor`:** returns the documents relevant to a query.
- **`BasicStorage`:** stores documents and their vector representations. `InMemoryStorage` is the implementation included.
- **`Vectorizer`:** stems terms with NLTK's `EnglishStemmer` and vectorizes with scikit-learn's `CountVectorizer` and `TfidfTransformer`.

The `boolean`, `vectorial` and `probabilistic` modules implement these classes for each model. `fileProcessing` parses the Cranfield (`cran`) dataset.

## Implementation notes

- **Stop words** are detected from the corpus itself: terms that appear in more than 85% of the documents are ignored (`max_df=0.85`).
- **Boolean and probabilistic models** use binary term vectors stored as SciPy sparse matrices (`csr_matrix`), to save time and memory.
- **Vector space model** uses tf-idf weights and cosine similarity.
- **Relaxed Boolean matching:** strict Boolean queries returned no results on Cranfield, because no document contains every query term. The query function was therefore extended to accept documents that are missing fewer query terms than a set threshold.

## Evaluation

The `metrics` module measures precision, recall and mean average precision (MAP, for the models that rank results) over the Cranfield queries. To run the full evaluation, which takes a few minutes, run this from the `core` folder:

```bash
python main.py
```

Results from earlier runs are recorded inside `main.py`.

## Web app

The Django app lets you pick a model, type a query and see the matching documents. The vector space and Boolean models show the top 20 results.

```bash
pip install -r requirements.txt
cd app
python manage.py runserver
```

Then open http://127.0.0.1:8000/.
