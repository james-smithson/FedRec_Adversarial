# FedRec Adversarial Attacks

This repository contains a Jupyter notebook that simulates adversarial model update poisoning attacks against a federated learning system called FedRec.

The FedRec system was proposed by Mashhadi et al. in: https://arxiv.org/abs/2011.07271. The authors' code is available at: https://github.com/MahdiBoloursazMashhadi/FedRec.

The model replacement attack was proposed by Bagdasaryan et al. in: https://arxiv.org/abs/1807.00459.

This work formed part of an MEng Dissertation Research Project which was awarded the Rohde and Schwarz Prize for the best project in Communications and Signal Processing with a grade of 78%.

## Overview

The notebook `Adversarial_Attacks_with_Federated_Learning.ipynb` implements:
- a baseline FedRec federated learning experiment
- a noisy client update attack (an original method)
- a model replacement attack based on Bagdasaryan et al. (2018)

The experiment uses QAM symbol data and a simple 2D neural network classifier to evaluate how the attacks affect bit error rate (BER) on federated test data.

## Notebook Structure

1. Setup: install required packages and import libraries
2. Attack selection and configuration
3. Data loading and preprocessing
4. FedRec federated model definition and training loop
5. Attack implementations
6. Evaluation and plotting

## Usage

1. Open `Adversarial_Attacks_with_Federated_Learning.ipynb` in Jupyter or Google Colab.
2. Modify the `ATTACK` variable to choose the scenario:
   - `0` = no attack
   - `1` = noisy client update attack
   - `2` = model replacement attack
3. Update the data paths inside `load_data()` to point to your `TRAIN.mat` and `TEST.mat` dataset files.
4. Run the notebook cells in order.

## Requirements

The notebook installs and uses:
- Python 3.x
- `tensorflow`
- `tensorflow_federated`
- `nest_asyncio`
- `numpy`
- `scipy`
- `matplotlib`

If running locally, install the packages with pip:

```bash
pip install tensorflow tensorflow_federated nest_asyncio numpy scipy matplotlib
```

## Data

The notebook expects MATLAB `.mat` input files named `TRAIN.mat` and `TEST.mat`.

The `load_data()` function loads these files from the local repository directory by default.

```python
script_dir = os.getcwd()
train_path = os.path.join(script_dir, 'TRAIN.mat')
test_path = os.path.join(script_dir, 'TEST.mat')
```

If your dataset files are stored elsewhere, update the paths in `load_data()` accordingly.

## Attack Configuration

### Noisy client update attack
- `ADVERSARY_ID`: indices of compromised clients
- `ALPHA`: scaling factor schedule for each local epoch
- `COORDINATED`: whether the compromise is coordinated across clients

### Model replacement attack
- `THETA`: rotation angle used to alter training data
- `GAMMA`: scaling factor schedule for each local epoch

## Output

The notebook reports:
- BER per aggregation round
- mean trained BER across Monte Carlo trials
- decision map plots for classification boundaries

It also saves experiment results to CSV files when the final save section is executed.

## References

- FedRec: Mashhadi et al., arXiv:2011.07271
- Model replacement attack: Bagdasaryan et al., arXiv:1807.00459
