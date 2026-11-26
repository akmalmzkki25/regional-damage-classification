# Regional Damage Classification

Analysis of the damage level of a region after a disaster from satellite imagery, using a BigTransfer (BiT-M) vision model and a representation learning approach. The whole workflow is in one notebook.

## Notebook

`Regional Damage Analysis.ipynb`:

- Data collection of the xBD satellite imagery dataset and organisation into train, validation and test folders with pre-disaster and post-disaster images.
- Building dataframes of image paths and labels.
- Exploratory data analysis: label distribution, unique values, duplicate-file checks and image visualization.
- Model training with Keras, using BiT from TensorFlow Hub, AUC / precision / recall metrics, a learning-rate scheduler and checkpointing.

## Tech stack

Python, TensorFlow / Keras, TensorFlow Hub, pandas, NumPy, Matplotlib, Jupyter.

## Notes

The dataset is downloaded inside the notebook and is not part of the repository. There is no requirements file; install the libraries imported at the top of the notebook.
