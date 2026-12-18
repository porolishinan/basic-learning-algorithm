# Banknote Authentication
Implemented logistic regression and 2-layer neural network using python and numpy in google colab to classify banknotes as forged or genuine.

Dataset:-https://archive.ics.uci.edu/dataset/267/banknote+authentication

### Implementation:-
1. Logistic Regression
    - Sigmoid function
    - Binary cross-entropy loss
    - Manual backpropagation and gradient descent

2. 2-Layer Neural Network
    - Architecture: 4 → 16 → 1
    - ReLU hidden activation and sigmoid output
    - Manual forward propagation, backpropagation and gradient descent
### Observation:-
  Logistic Regression test accuracy :- 97.09%

  2-layer Neural Network test accuracy :- 99.64%

### Learning rate experiment:-
LR = 0.001: Loss decreased slowly (0.6931 → 0.5593).{small updates -> slower convergence}
  
LR = 0.1: Loss decreased faster (0.6931 → 0.0809). {large updates -> faster convergence}

LR = 10.0: Loss decreased the fastest (0.6931 → 0.0214). {lowest final loss in this experiment}

Although higher learning rate can cause instability in other situations

### Technologies :-
  - Python
  - NumPy
  - Scikit-Learm (train/test split only)
  - Matplotlib
  
    
