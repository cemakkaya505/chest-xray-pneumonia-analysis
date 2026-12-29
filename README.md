# Chest X-ray Pneumonia Analysis

An exploratory biomedical image analysis project using pretrained VGG16 features, dimensionality reduction, clustering and query-based image retrieval. The accompanying report presents the experiments and their interpretation.

## Repository contents
- [pneumonia_analysis.ipynb](pneumonia_analysis.ipynb) — Colab notebook; uploaded with outputs cleared.
- [pneumonia-analysis-report.pdf](pneumonia-analysis-report.pdf) — full report with figures and discussion.

## Dataset
The notebook uses the [Chest X-Ray Images (Pneumonia) dataset on Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia). It explores NORMAL and PNEUMONIA folders in the provided train, test and validation splits. The dataset is downloaded separately; consult its source for provenance and usage terms.

## Method
The notebook explores the images and extracts representations with pretrained VGG16. PCA and t-SNE reduce and visualize the feature space. K-means and agglomerative clustering are compared, with elbow and silhouette analyses used to examine cluster choices.

Cluster quality is assessed with silhouette score, adjusted Rand index (ARI) and normalized mutual information (NMI). Query-based retrieval is evaluated at k=3 using precision, recall and F1-score. See the notebook for implementation details and the report for plots and interpretation.

## Reported results
In the report, K-means achieved a silhouette score of 0.5026, ARI of 0.3157 and NMI of 0.3579. Agglomerative clustering achieved 0.4825, 0.2830 and 0.3440 respectively.

The report also shows average precision@3, recall@3 and F1@3 of 1.0000 for its retrieval experiment. Interpret these values in the context of the sampling and evaluation procedure, not as clinical performance.

## Running in Colab
Open the notebook in Google Colab and make a copy if you wish to edit it. The first cell installs the Kaggle client and prompts for your own `kaggle.json` API credential file. Supply it securely and never commit it to the repository.

Run the cells in order to download and extract the dataset, explore the splits and perform the analysis. Internet access is needed for the dataset and pretrained weights. Review paths, package versions and runtime resources when reproducing in another environment; results may vary.

## Scope
This is an academic exploration of image representations and clustering, not a validated diagnostic tool. Dataset limitations, evaluation design and generalization to other populations or imaging settings require further study.

**Author:** Cem Akkaya
