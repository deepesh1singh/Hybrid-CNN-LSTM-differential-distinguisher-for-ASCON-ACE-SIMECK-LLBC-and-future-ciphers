# Machine Learning-Based Differential Cryptanalysis of Lightweight Ciphers

A notebook-based research project that studies whether machine-learning models can distinguish reduced-round lightweight cryptographic outputs from random outputs using differential patterns.

The project implements a **hybrid CNN–LSTM differential distinguisher** for ASCON, ACE, FUTURE, Simeck, and LLBC (128-bit and 256-bit key variants). It also contains separate ASCON experiments using CNN, recurrent, transformer-based, and MLP architectures.

## Table of Contents

- [Overview](#overview)
- [Research Objective](#research-objective)
- [Ciphers Evaluated](#ciphers-evaluated)
- [Repository Structure](#repository-structure)
- [Methodology](#methodology)
- [Hybrid CNN–LSTM Architecture](#hybrid-cnnlstm-architecture)
- [Dataset Generation](#dataset-generation)
- [Preprocessing and Data Splitting](#preprocessing-and-data-splitting)
- [Training and Evaluation](#training-and-evaluation)
- [Experimental Results](#experimental-results)
- [Requirements](#requirements)
- [Running the Notebooks](#running-the-notebooks)
- [Reproducibility Notes](#reproducibility-notes)
- [Limitations and Scope](#limitations-and-scope)
- [References](#references)

## Overview

Differential cryptanalysis studies how an input difference propagates through a cryptographic transformation. A differential distinguisher attempts to classify whether a pair of outputs comes from inputs with a prescribed difference or from independently generated random inputs.

This project formulates that task as supervised binary classification:

| Label | Meaning |
|---|---|
| `1` | Output pair generated from inputs with a fixed 1-bit difference |
| `0` | Output pair generated from independent random inputs |

For each reduced-round setting, the notebooks generate a balanced dataset, convert ciphertext pairs into bit-level representations, train neural classifiers, and evaluate their ability to identify differential structure.

The BTP-II study expands an earlier ASCON-focused investigation to additional lightweight ciphers and introduces a dual-branch CNN–LSTM architecture to learn spatial and sequential features jointly.

## Research Objective

The main objectives are to:

1. Generate balanced differential datasets for configurable reduced-round versions of lightweight ciphers.
2. Represent ciphertext pairs and their XOR differences in formats suitable for neural networks.
3. Train and evaluate a hybrid CNN–LSTM model across multiple ciphers.
4. Compare several neural architectures on ASCON.
5. Measure how distinguisher accuracy changes as the number of rounds increases.
6. Use accuracy, true-positive rate (TPR), and true-negative rate (TNR) to assess classification performance.

The experiments concern **reduced-round distinguishers**. They do not demonstrate recovery of secret keys or a practical attack on the full-round standardized cipher.

## Ciphers Evaluated

| Cipher | Primitive/state or block size | Configurations in the study |
|---|---:|---|
| ASCON permutation | 320-bit state (40 bytes) | Reduced rounds 1–6 |
| ACE permutation | 320-bit state (40 bytes) | Reduced steps/round settings 1–6 |
| FUTURE | 64-bit block (8 bytes) | Reduced rounds 1–6 |
| Simeck | 32-bit block (4 bytes) | Reduced rounds 1–19 |
| LLBC | 128-bit block (16 bytes) | 128-bit and 256-bit key variants; reduced rounds 1–10 and 1–4 respectively |

The exact round-specific configurations and hyperparameters are defined in the corresponding notebooks.

## Repository Structure

The repository is organized by cipher. Each round-specific notebook contains the cipher implementation and dataset-generation code, preprocessing, model definition, training, and evaluation.

```text
.
├── ACE Permutation/
│   ├── ROUND_1.ipynb
│   ├── ROUND_2.ipynb
│   └── ...
├── ASCON Permutation/
│   ├── AlexNet/
│   ├── LSTM-CNN/
│   ├── LSTM/
│   ├── LbEC/
│   ├── LeNet/
│   ├── MLP/
│   ├── TbEC/
│   ├── VGG-11/
│   └── VGG-13/
├── FUTURE Cipher/
│   ├── ROUND_1.ipynb
│   └── ...
├── LLBC Cipher/
│   ├── 128 Bit/
│   └── 256 Bit/
└── SIMECK Cipher/
    ├── ROUND_1.ipynb
    └── ...
```

> The archive is notebook-centric: it does not include a shared Python package, a top-level training script, or a single centralized configuration file. Dataset and model settings are defined inside the individual notebooks.

## Methodology

The experimental pipeline follows these stages:

1. **Cipher execution:** implement the relevant cipher/permutation and apply the selected number of rounds.
2. **Pair construction:** create structured input pairs with a fixed 1-bit input difference, and construct a random-pair class.
3. **Dataset creation:** save the ciphertext pair, XOR difference, and binary label in CSV format.
4. **Bit conversion:** parse byte strings and expand bytes into binary features.
5. **Dual representation:** create a sequence input for the LSTM branch and a three-channel image input for the CNN branch.
6. **Model training:** train the two branches jointly and fuse their learned features.
7. **Evaluation:** calculate test accuracy, TPR, TNR, and the confusion matrix for each round setting.

## Hybrid CNN–LSTM Architecture

The proposed model has two parallel input branches.

### 1. LSTM branch — sequential features

The LSTM receives the bit sequence of `C1 XOR C2`.

- Input shape: `(sequence_length, 1)`
- One LSTM layer with 64 units
- Dropout (0.2)
- Dense layer with 32 ReLU units
- Dropout (0.2)

The sequence length depends on the cipher: 320 for ASCON, 64 for ACE and FUTURE, 128 for LLBC, and 32 for Simeck.

### 2. CNN branch — spatial features

The CNN receives a three-channel representation formed from `C1`, `C2`, and `C1 XOR C2`.

Its AlexNet-inspired feature extractor uses:

- Conv2D: 32 filters, 3×3, ReLU; Local Response Normalization (LRN); max pooling
- Conv2D: 64 filters, 3×3, ReLU; LRN; max pooling
- Three Conv2D layers with 128 filters each, 3×3, ReLU
- Max pooling and flattening
- Dense layer with 128 ReLU units
- Dropout (cipher-specific, generally in the 0.2–0.5 range)

LRN is implemented as a custom TensorFlow/Keras layer.

### 3. Feature fusion and classification

The 32-dimensional LSTM feature vector and 128-dimensional CNN feature vector are concatenated into a joint representation. The classification head consists of:

- Dense layer: 128 units, ReLU
- Dropout
- Dense layer: 64 units, ReLU
- Dropout
- Dense layer: 1 unit, sigmoid

The sigmoid output estimates the probability that the sample belongs to the differential class.

**Simeck variation:** its notebook uses additional regularization, including L2 regularization and batch normalization in the recurrent branch, to help control overfitting on the smaller 32-bit block representation.

## Dataset Generation

Each round-specific notebook generates data for its corresponding cipher and round configuration.

The dataset contains the following logical fields:

| Field | Description |
|---|---|
| `C1` | First ciphertext/output, stored as comma-separated byte values |
| `C2` | Second ciphertext/output, stored as comma-separated byte values |
| `C1_xor_C2` | Byte-wise XOR difference between the two outputs |
| `Label` | Binary class label: `1` for structured differential pairs, `0` for random pairs |

The report describes **50,000 samples per class**, giving 100,000 samples per round-specific dataset. The generation code uses `os.urandom` for random byte generation and constructs the differential class using a fixed input difference.

For ASCON, the notebooks implement the 320-bit permutation using its round constants, 5-bit S-box, and word-wise rotation/XOR diffusion. The other cipher notebooks contain their respective cipher-specific operations and reduced-round execution.

> Dataset generation is performed in the notebooks. CSV files are generated as notebook outputs/runtime artifacts and are not included as a centralized dataset directory in the supplied repository archive.

## Preprocessing and Data Splitting

The byte strings are parsed into `uint8` arrays and expanded into bits using NumPy.

### LSTM input

Only the XOR difference is used:

```text
C1_xor_C2
    → bytes
    → bits
    → reshape to (samples, sequence_length, 1)
    → scale from {0, 1} to {-1, +1}
```

### CNN input

The two ciphertexts and their XOR difference form three image channels:

```text
Channel 1: C1
Channel 2: C2
Channel 3: C1_xor_C2
```

The bit arrays are reshaped into cipher-specific image dimensions. Zero-padding is applied where needed.

| Cipher | CNN image dimensions |
|---|---:|
| ASCON | 18 × 18 × 3 |
| ACE | 18 × 18 × 3 |
| FUTURE | 8 × 8 × 3 |
| LLBC | 12 × 12 × 3 |
| Simeck | 8 × 4 × 3 |

CNN values are also scaled from `{0, 1}` to `{-1, +1}`.

### Train/validation/test split

The report specifies a stratified split of:

- 70% training
- 15% validation
- 15% testing

This preserves the class balance in each subset. In the ASCON hybrid notebook, the split uses `train_test_split` with stratification and `random_state=42`.

## Training and Evaluation

The notebooks use TensorFlow/Keras for neural-network construction and training.

The common training setup includes:

- Optimizer: Adam
- Loss: binary cross-entropy
- Output activation: sigmoid
- Early stopping based on validation performance/loss
- ReduceLROnPlateau to lower the learning rate when progress stalls
- ModelCheckpoint to retain the best-performing model

Epoch counts, batch sizes, learning rates, and callback patience values vary by cipher and round. Refer to the relevant notebook rather than assuming one global configuration.

### Evaluation metrics

- **Accuracy:** fraction of correctly classified test examples.
- **TPR (True Positive Rate):** `TP / (TP + FN)`, measuring detection of differential samples.
- **TNR (True Negative Rate):** `TN / (TN + FP)`, measuring recognition of random samples.
- **Confusion matrix:** counts of true negatives, false positives, false negatives, and true positives.

The notebooks also plot training/validation accuracy and loss and display confusion matrices. The model checkpoint is saved as `best_hybrid.keras` in the notebook's working directory.

## Experimental Results

The following are the test accuracies reported in the BTP-II report for the hybrid CNN–LSTM model. They summarize the observed transition from learnable differential structure at lower rounds toward random-guessing performance as rounds increase.

| Cipher/configuration | Selected test results | Interpretation reported in the study |
|---|---|---|
| ASCON | R1: 100.00%; R2: 100.00%; R3: 99.13%; R4: 50.25%; R5: 50.16%; R6: 50.11% | Strong distinguisher through round 3; approximately random from round 4 |
| ACE | R1: 100.00%; R2: 100.00%; R3: 99.99%; R4: 50.59%; R5: 50.20%; R6: 50.57% | Strong distinguisher through round 3; approximately random thereafter |
| FUTURE | R1: 100.00%; R2: 100.00%; R3: 81.65%; R4: 50.19%; R5: 50.50%; R6: 50.13% | Partial distinguishability at round 3; approximately random from round 4 |
| LLBC, 128-bit key | R1: 100.00%; R2: 100.00%; R3: 99.99%; R4: 56.02%; R5: 50.23%; R10: 50.35% | Strong through round 3; sharp degradation at round 4 |
| LLBC, 256-bit key | R1: 100.00%; R2: 99.99%; R3: 63.82%; R4: 50.33% | Distinguishability degrades earlier than the 128-bit-key experiment |
| Simeck | R1–R4: 100.00%; R5: 99.87%; R6: 98.97%; R7: 94.32%; R8: 73.00%; R9: 50.29% | Gradual degradation, approaching random from round 9 |

### ASCON architecture comparison

The report also evaluates AlexNet, LeNet-5, VGG-11, VGG-13, LSTM, MLP, LbEC, and TbEC on ASCON. Most architectures achieve near-perfect results in the first two rounds. Several retain high accuracy at round 3, while the reported results generally approach random-guessing levels at round 4 and beyond.

For the hybrid CNN–LSTM, the report records 50.11% test accuracy at ASCON round 6. This should be interpreted as a tested round setting, not evidence of a useful distinguisher at that round.

## Requirements

The notebooks use the following Python ecosystem:

- Python 3
- Jupyter Notebook
- NumPy
- pandas
- Matplotlib
- Seaborn
- TensorFlow / Keras
- scikit-learn

Install the commonly used dependencies with:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn tensorflow notebook
```

TensorFlow installation and GPU support depend on the operating system, Python version, CUDA/cuDNN compatibility, and the TensorFlow release. Consult the official TensorFlow installation instructions for the environment being used.

## Running the Notebooks

1. Clone or download this repository.
2. Create and activate a Python environment.
3. Install the dependencies listed above.
4. Start Jupyter from the repository root:

   ```bash
   jupyter notebook
   ```

5. Open the folder for the cipher and the required round.
6. Open the relevant `.ipynb` file.
7. Run the notebook cells **in order**. The first part of each experiment implements the cipher and generates its CSV dataset; later cells load the CSV, preprocess the inputs, build the model, train it, and evaluate it.
8. Check the notebook's `DATA_FILENAME` setting if you want to load an existing dataset instead of generating it again. Ensure that the CSV is in the notebook's current working directory or update the path accordingly.

For the proposed hybrid model, use the `LSTM-CNN` directory under `ASCON Permutation`, or the corresponding round notebook under ACE, FUTURE, LLBC, or SIMECK.

For ASCON model comparisons, select the relevant architecture directory (`AlexNet`, `LeNet`, `VGG-11`, `VGG-13`, `LSTM`, `MLP`, `LbEC`, or `TbEC`).

### Running a single notebook

```bash
cd "ASCON Permutation/LSTM-CNN"
jupyter notebook ROUND_1.ipynb
```

Run other round notebooks by replacing the filename. Paths and filenames are case-sensitive on Linux.

## Reproducibility Notes

- The notebooks use cryptographically secure random bytes through `os.urandom` for data generation.
- The ASCON hybrid notebook uses stratified splitting with `random_state=42`; other notebooks should be checked individually for their split settings.
- Dataset generation is stochastic. Re-running a notebook can create a different dataset and therefore slightly different results.
- Round-specific hyperparameters are not uniform across the repository. Preserve the notebook's configuration when reproducing a reported experiment.
- The notebook code and the report are the sources of truth for implementation details and reported metrics. Do not assume that all notebooks use identical preprocessing, regularization, or training settings.

## Limitations and Scope

- The experiments focus on machine-learning differential distinguishers for selected reduced-round configurations.
- A test accuracy close to 50% on a balanced dataset indicates performance near random guessing for that experiment; it is not a formal proof of security.
- High accuracy on reduced-round instances does not imply an attack on the full-round cipher.
- Results depend on the chosen input difference, dataset construction, round count, train/test split, and model hyperparameters.
- The supplied archive is composed of Jupyter notebooks; it does not provide a unified command-line pipeline or a pinned dependency lockfile.

## References

The project report discusses the cipher designs and prior neural-distinguisher work. Please consult the references section of the accompanying BTP-II report for the complete bibliographic entries, including the cited works on ASCON, ACE, FUTURE, Simeck, LLBC, and prior neural distinguishers.

---

**Research project:** *Application of Machine Learning in Cryptanalysis*  
**Institution:** Department of Computer Science and Engineering, Indian Institute of Technology Kharagpur  
**Project phase:** BTP-II, Spring Semester 2025–26
