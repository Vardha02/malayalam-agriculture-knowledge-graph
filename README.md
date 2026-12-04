# Malayalam Agriculture Knowledge Graph

A Knowledge Graph-based approach to organizing Malayalam agricultural information using Natural Language Processing (NLP), Python, and Neo4j.

## Project Overview

Agricultural information is often available as unstructured text, making it difficult to identify connections between crops, pests, diseases, fertilizers, treatments, and agricultural practices.

This project transforms Malayalam agricultural text into a structured Knowledge Graph. It represents agricultural entities as nodes and their relationships as edges, making the information easier to explore and query.

## Objectives

- Process and normalize Malayalam agricultural text.
- Identify important agricultural entities.
- Extract relationships between agricultural concepts.
- Build a Knowledge Graph using Neo4j.
- Explore graph-based question answering through a Streamlit application.

## Technologies Used

- **Python** – Data processing and application development
- **Neo4j** – Knowledge Graph storage and querying
- **Cypher** – Graph query language
- **Indic NLP Library** – Malayalam text normalization
- **Streamlit** – Interactive question-answering interface
- **Pandas** – Dataset processing

## Dataset and Preprocessing

The project uses a Malayalam agricultural text dataset.

The preprocessing workflow includes:

1. Loading and inspecting the dataset.
2. Cleaning and filtering Malayalam text.
3. Malayalam Unicode validation.
4. Text normalization using Indic NLP.
5. Entity extraction and categorization.
6. Preparing structured information for graph construction.

The original dataset contained 466 records. After cleaning and normalization, 432 records were retained.

## Knowledge Graph Structure

The graph represents agricultural concepts through nodes and relationships.

### Entity Categories

| Entity | Description |
|---|---|
| Crops | Agricultural crops |
| Pests | Agricultural pests |
| Diseases | Crop diseases |
| Fertilizers | Fertilizer-related information |
| Treatments | Treatment methods |
| Practices | Agricultural practices |
| Conditions | Environmental and growing conditions |

### Relationship Types

The graph uses relationships such as:

- `CAUSES`
- `SHOWS_SYMPTOM`
- `PREVENTED_BY`
- `TREATED_WITH`
- `AFFECTS`
- `SPREADS_VIA`
- `GROWN_IN`
- `REQUIRES`
- `APPLIED_TO`
- `FOUND_IN`

## Application

A Streamlit-based question-answering prototype was developed to interact with the Neo4j Knowledge Graph.

The application connects user questions to graph queries and retrieves relevant agricultural information.

**Note:** The Streamlit deployment and database connection are currently under development.

## Project Structure

```text
malayalam-agriculture-knowledge-graph/
│
├── app.py
├── direct_qa.py
├── requirements.txt
├── .devcontainer/
└── README.md
```

## Future Improvements

- Improve Malayalam entity and relationship extraction.
- Expand the agricultural dataset.
- Improve question understanding and graph-based retrieval.
- Complete cloud deployment of the Streamlit application.
- Add more comprehensive evaluation of question-answering results.

## Author

**Zainabul Vardha**

MSc Data Science and Analytics

[LinkedIn](https://www.linkedin.com/in/zainabul-vardha/)

---

This project was developed as part of an academic project on Malayalam agricultural information extraction and Knowledge Graph construction.
