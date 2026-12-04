# Flower Image Similarity with Center Loss

This project trains image embeddings to verify whether two Oxford Flowers 102 photographs show the same species. The executed notebook compares pretrained ResNet-18 and ResNet-50 using cosine similarity.

**Best observed test ROC AUC: 0.9958**, with ResNet-50 trained using cross-entropy and center loss. On the fixed test pairs, this model reached 0.9960 average precision and 92.82% true-positive rate at up to 1% false-positive rate.

- [Executed notebook](Flower_Image_Similarity.ipynb) includes the recorded outputs and figures.
- [Technical report](REPORT.md) documents the protocol, results, and limitations.

## Reproduce the experiment

Open the notebook in Google Colab, select a GPU runtime, and run all cells. The notebook downloads [Oxford Flowers 102](https://www.robots.ox.ac.uk/~vgg/data/flowers/102/) and pretrained TorchVision weights. It uses PyTorch, TorchVision, NumPy, scikit-learn, SciPy, Pillow, and Matplotlib. The experiment evaluates 5,000 same-species and 5,000 different-species test pairs. Dataset images and model weights are fetched at runtime.
