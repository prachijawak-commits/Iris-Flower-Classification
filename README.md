# 🌸 Flower Image Classification Using CNN

An image classification project that uses a Convolutional Neural Network (CNN) to classify flower images into five categories: Daisy, Dandelion, Rose, Sunflower and Tulip.

The model is trained using resized 150 × 150 images and evaluated using test accuracy, classification reports and ROC curves.

## 📂 Dataset

- Approximately 4,317 flower images.
- Five categories: Daisy, Dandelion, Rose, Sunflower and Tulip.
- Images organised into labelled directories.

## 🛠️ Tech Stack

- **Programming:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** NumPy, Pandas, OpenCV
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** Scikit-learn

## 📊 Model Performance

- Training Accuracy: Approximately 83%
- Validation Accuracy: Approximately 50–54%
- Test Accuracy: Approximately 50%

The difference between training and validation accuracy indicates overfitting, highlighting opportunities for further model optimisation.

## ⚙️ How to Run

1. Clone the repository.
2. Ensure the `flowers/` dataset directory is available.
3. Install the required dependencies:

   ```bash
   pip install numpy pandas opencv-python matplotlib seaborn scikit-learn tensorflow
   ```

4. Open `Iris_Flower.ipynb` using Jupyter Notebook or JupyterLab.
5. Run the notebook cells sequentially.

## 🚀 Future Improvements

- Apply data augmentation.
- Experiment with different CNN architectures.
- Implement regularization techniques to reduce overfitting.
- Improve validation and test accuracy.
