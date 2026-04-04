Galaxy Image Classifier with KNN in Python

This is a galaxy image classification project using machine learning with the K-Nearest Neighbors (KNN) algorithm. The project uses the Galaxy10 dataset to train a model that can identify the type of galaxy from its image.

The goal of this project was to learn practical machine learning by visualizing real galaxy images and checking whether the model's predictions are correct.

Technologies Used
Python 3
Libraries:
numpy
matplotlib
seaborn
scikit-learn
h5py
astroNN
How to Run the Project
Clone the repository
git clone https://github.com/Jean-138/NOME-DO-REPOSITORIO.git
Install dependencies
pip install -r requirements.txt
Download the Galaxy10 dataset

The dataset can be automatically downloaded using the astroNN library. Run the following Python code to download the galaxy10.h5 file:

from astroNN.datasets import galaxy10
galaxy10.load_data()

This will save the dataset in the local astroNN cache. More details are available in the official Galaxy10 documentation.

Run the project
python main.py
Example Output

The project generates a confusion matrix to evaluate the model's performance.

It also displays real galaxy images with the true galaxy type and the predicted type by the model.

What I Learned
How to use KNN for image classification
How to handle .h5 file formats
How to visualize images with matplotlib
How to generate and interpret a confusion matrix
License

This project is licensed under the MIT License.
