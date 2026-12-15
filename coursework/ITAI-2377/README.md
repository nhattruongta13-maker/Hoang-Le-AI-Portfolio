# ITAI 2377 Data Science Coursework

This folder collects six notebooks and the original portfolio presentation from coursework at Houston City College.

## Notebooks

| File | Focus | Data and setup |
| --- | --- | --- |
| `ITAI_L08_Student_Notebook.ipynb` | Video-game sales exploration and hit prediction | Downloads the public Video Game Sales dataset from Kaggle, with a CSV fallback. |
| `L05_updated_Starter_Notebook_ITAI2377.ipynb` | Text cleaning, tokenization, GloVe/BERT embeddings, and comparison | Requires `bbc-news-data.csv` (tab-separated) from the course materials; downloads NLTK resources and pretrained embedding/model data. |
| `ITAI_2377_Lab_09_Student.ipynb` | Efficient CNN input pipelines, augmentation, class imbalance, label noise, and drift | TensorFlow Datasets downloads `tf_flowers`; the digits dataset comes from scikit-learn. |
| `ITAI_2377_Lab_10_Student.ipynb` | Enterprise data ingestion, lake/warehouse transformations, validation, and orchestration | Generates sample orders and weather data in the notebook; no external dataset is needed. |
| `ITAI_2377_Lab_11_Student_1.ipynb` | Cloud workflow design, cost, permissions, and quality checks | Generates sample sales data and simulates storage and workflow behavior; a cloud account is not required. |
| `Final.ipynb` | Oil-well event data inspection, preprocessing, feature engineering, and assistant evaluation | Requires the Petrobras 3W dataset archive with Parquet files. In Google Colab, provide it as `/content/archive.zip`; it is not included here. |

## Run the notebooks

Open a notebook in Google Colab or Jupyter and run its cells from top to bottom. Public datasets and pretrained resources may require internet access and can take time to download. The final project also needs the separately obtained 3W dataset archive. The text-embedding lab requires the course BBC News file; neither dataset is redistributed in this repository. Install the libraries listed in each notebook's setup cells if your environment does not already provide them. Outputs can vary by library version, hardware, and model download availability.

## Presentation

- [`Pf_HoangLe_ITAI2377.pptx`](Pf_HoangLe_ITAI2377.pptx) is the original uploaded presentation, preserved unchanged.
- [`Pf_HoangLe_ITAI2377_with_screenshots.pptx`](Pf_HoangLe_ITAI2377_with_screenshots.pptx) preserves all original slides and appends two screenshot-only slides for CodeGremlin and Love Capsule.
- [`screenshots/`](screenshots/) contains the two captured project interfaces.
