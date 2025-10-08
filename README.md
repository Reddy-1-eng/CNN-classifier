# Car vs Bike Image Classification

This project demonstrates a Convolutional Neural Network (CNN) built with TensorFlow and Keras to classify images of cars and bikes.

## Project Structure

The code is organized into several steps, covering data loading, preprocessing, model building, training, and evaluation.

## Setup

1.  **Clone or download the code:** Get the notebook file.
2.  **Prepare your data:** You need a dataset of car and bike images. Organize them into two folders, for example, `Car` and `Bike`.
3.  **Upload data to Google Drive or Colab:** Make your `Car` and `Bike` image folders accessible to your Google Colab environment. The provided code assumes the data is in `/content/drive/MyDrive` or `/content/` after uploading to Colab's file manager. **Update the paths in the notebook code (`data_dir`, `car_src`, `bike_src`, `img_car`, `img_bike`) to match the location of your data.**
4.  **Open in Google Colab:** Upload the notebook file to Google Colab.

## Running the Code

Execute the code cells sequentially in the Google Colab environment.

### Step 1: Import Libraries

Imports necessary libraries for image processing, model building, and plotting.

### Step 2: Remove Corrupted/Non-Image Files

This step iterates through the image folders and removes any files that are not valid images. **Ensure the `data_dir` variable points to the directory containing your `Car` and `Bike` folders.**

### Step 3: Prepare Image Generators with Train/Validation Split

Sets up data augmentation and creates data generators for training and validation. It splits the data into 80% for training and 20% for validation. **Ensure `data_dir` is correctly set.**

### Step 4: Build CNN Model

Defines the architecture of the Convolutional Neural Network.

### Step 5: Train the Model

Trains the CNN model using the training data generator.

### Step 6: Evaluate Model

Evaluates the trained model's performance on the validation data.

### Step 7: Make Predictions on New Images

This section demonstrates how to load new images, preprocess them, and use the trained model to predict whether they are cars or bikes. **Remember to update the `img_car` and `img_bike` lists with the actual paths to your test images.**

## Dependencies

The main dependencies are:

*   TensorFlow
*   Keras
*   Pillow (PIL)
*   Matplotlib
*   NumPy

These libraries are typically pre-installed in Google Colab.
