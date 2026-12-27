# Data-Mining
Project on data mining with python GUI .
The project contain many algorithms like naive bayes classifier , ID3 ,KNN ,K-MEANS . 
The project also contain  discretization , normalized with some types of them .
The project contain my implementation and scikit learn library code.

## Screenshots

Choose a dataset folder, a discretization method and an algorithm:

![Input screen with ID3 and equal-width discretization selected](docs/images/inputs.png)

The results show confusion matrices, accuracy, precision, recall and F-measure. This run uses a small made-up dataset:

![Results screen with confusion matrices and scores](docs/images/results.png)

## Run it

You need Python 3 with Tkinter.

    pip install numpy pandas scikit-learn pyitlib
    python MainFrame.py

The dataset folder must contain `train.csv`, `test.csv` and `Structure.txt`, with the target column named `class`.
