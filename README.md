# PlantVillage ML Baseline

This repository contains a TensorFlow/Keras baseline for plant leaf image classification. The training notebook builds a convolutional model using Conv2D and max-pooling layers, reads class-labeled images from directories, and saves a Keras model. The inference notebook loads the saved model to run predictions.

| Notebook | Purpose |
| --- | --- |
| [Baseline training](notebooks/Baseline_Training.ipynb) | Prepare PlantVillage image directories, train the CNN, and export a model. |
| [Model inference](notebooks/Model_Inference.ipynb) | Load a saved Keras checkpoint and classify a sample image. |

## Reproduce the workflow

Use a Python environment compatible with TensorFlow. Install the notebook dependencies with `python -m pip install -r requirements.txt` and open the notebooks with `python -m notebook`. Obtain the PlantVillage images separately, arrange them in class-labeled subdirectories, and edit the notebook paths for your dataset, output checkpoint, and inference image. Run training before inference unless you already have a compatible checkpoint.

The notebooks require external data, and the repository does not pin the Python dependency versions. Record your environment and data split when comparing runs.

## Related project

[Sonbola](https://github.com/AbdulrhmanHelmy/Sonbula) is the agricultural graduation project. Its separate [Hugging Face inference service](https://huggingface.co/spaces/abdulrhmanHelmy/plantvillage-disease-detectorr) runs the PyTorch ConvNeXt-Tiny classifier for 38 categories. Its prediction confidence scores are per-image outputs, and this repository does not establish the deployed model's accuracy.
