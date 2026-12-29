<p align="center">
  <img src="assets/cover.png" alt="Cover: a mannequin with body sensors sending signals to a gateway" width="100%" />
</p>

# Efficient Information Distribution in the Internet of Medical Things

Wearable medical sensors produce so much data that they can saturate a communication network. This project asks how much of that data really has to be sent. It shows that many signals carry the same information, and that a few of them are enough to recognize what a person is doing.

The full discussion is in the [report](tex/report.pdf), written with Tullia Fontana and Nicolás Ortiz de Zárate.

## Method

1. **Find the redundancy.** A principal component analysis measures how correlated the signals are.
2. **Reduce the data.** Clustering replaces many signals with a few representative ones.
3. **Check what is lost.** A classifier trained on the original data has to recognize the activity from the reduced data.

## Dataset

We use the [OPPORTUNITY Activity Recognition dataset](https://archive.ics.uci.edu/ml/datasets/OPPORTUNITY+Activity+Recognition), recorded by sensors worn during everyday activities. The sensors are placed as follows:

<p align="center">
  <img src="imgs/sensor_imgs.png" alt="Position of the sensors on the body" width="800" />
</p>

[`dfHelper.py`](dfHelper.py) contains the functions that load the data and organize it into a table.

## Results

### Principal component analysis

We run a PCA for each type of sensor and compute the explained variance, which tells how much of the original information each component keeps.

<p align="center">
  <img src="imgs/ppca.png" alt="Explained variance of the principal components for each sensor type" width="700" />
</p>

Signals from the same type of sensor are highly correlated, so a few sensors of each type are enough.

### Clustering

We consider two activities, walking and lying. For each millisecond we group the signals with k-means, using from 1 to 4 centers.

<p align="center">
  <img src="imgs/clustering.png" alt="Sensor signals and cluster centers" width="600" />
</p>

### Classification

Can we still tell walking from lying after the clustering? We train a classifier on part of the original data, then test it on the cluster centers. We try two models:

- **Logistic regression** on the amplitude of the signals
- **InceptionTime**, a neural network for time series, from the `tsai` library

The logistic regression keeps an accuracy between 0.86 and 0.97:

| Centers | IMU accelerometer | IMU gyroscope | Triaxial accelerometer |
| --- | --- | --- | --- |
| 1 | 0.97 | 0.95 | 0.86 |
| 2 | 0.95 | 0.94 | 0.92 |
| 3 | 0.95 | 0.95 | 0.93 |
| 4 | 0.96 | 0.95 | 0.93 |

## Getting started

```bash
git clone https://github.com/nicolezattarin/IoMT-efficient-information-distribution.git
cd IoMT-efficient-information-distribution
sh install.sh
```

Then download the [dataset](https://archive.ics.uci.edu/ml/datasets/OPPORTUNITY+Activity+Recognition).

| Path | Content |
| --- | --- |
| [`pca/pca.ipynb`](pca/pca.ipynb) | Principal component analysis |
| [`clustering/WalkingLaying_cluster.py`](clustering/WalkingLaying_cluster.py) | Clustering of one recording |
| [`clustering/run_clustering.sh`](clustering/run_clustering.sh) | Clustering of all subjects and runs |
| [`clustering/WalkingLaying_classifier_amplitude.ipynb`](clustering/WalkingLaying_classifier_amplitude.ipynb), [`WalkingLaying_classifier.ipynb`](clustering/WalkingLaying_classifier.ipynb) | Classifiers |
| [`network`](network) | Network simulations and their plots |
| [`slides`](slides), [`tex`](tex) | Presentation and report |

## License

Released under the [GNU General Public License](LICENSE).
