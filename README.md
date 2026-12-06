![ImageClassifier original project banner](docs/assets/banner.svg)

# ImageClassifier

A TensorFlow/Keras CIFAR-10 classifier with a Streamlit image-upload interface and a separate training notebook.

![TensorFlow](docs/assets/badges/tensorflow.svg) ![Streamlit](docs/assets/badges/streamlit.svg) ![Python](docs/assets/badges/python.svg)

![Historical saved CIFAR-10 training plot](docs/assets/notebook-output.png)

*Existing notebook output, not a newly measured result or reproduced accuracy claim.*

## What it recognizes

The ten supported labels are airplane, automobile, bird, cat, deer, dog, frog, horse, ship and truck. The app converts an upload to RGB, resizes to 32 × 32, normalizes by 255 and batches it before loading the saved H5 model. A 0.5 confidence cutoff is a UI heuristic, not evidence that other images are detected reliably.

![ImageClassifier source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Train and infer separately

`Image_Tagging_using_TensorFlow.ipynb` loads CIFAR-10 through Keras, augments images, trains a convolutional network with batch normalization/dropout and early stopping, and saves `cifar10_cnn_model.h5`. The notebook reuses the test split for validation and evaluation, so its saved output is not an independent held-out model-selection benchmark. No new accuracy number is claimed.

```sh
git clone https://github.com/ShreySharma15/ImageClassifier.git
cd ImageClassifier
python -m venv .venv
# Activate .venv for your shell.
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Keep the trusted `cifar10_cnn_model.h5` next to `app.py`. The unpinned environment needs compatibility review; Pillow is imported directly but not explicitly listed in requirements. Training also uses notebook tooling. No nginx service or provider key is required.

Bundled `CIFAR-10/` training files are preserved and are not read by the inference app. The portfolio uses the completed sparse source snapshot rather than the incomplete original clone; it did not download the dataset again. The Keras training cell may independently request CIFAR data if executed. No training, inference, model deserialization or dataset download was run for these visuals. A new GUI screenshot was therefore deferred.


## Attribution and verification

Original author credit: Shrey Sharma. Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
