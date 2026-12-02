
PneumoniaMNIST Classification Using PyTorch

Overview: Convolutional Neural Network for classifying chest X-rays as normal or Pneumonia

Data: 28x28 grayscale Xray images
     Predefined grouping by MNIST:
     Train -4,708
     Validation -524
     Test -624

Model:
    2 convolutional layers 32 and 64 filters
    Batch size 128, 5 epochs, random seed: 42
    Overall accuracy on test data: 84%
    Results after class weights update: accuracy: 88%

Dependencies:
   Python, Pytorch, Torchvision, MedMNIST, NumPy, Matplotlib, Scikit-learn

Running:
Open the jupyter notebook in Google Colab and run in order. 
