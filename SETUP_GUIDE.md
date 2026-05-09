# Project Setup and Running Guide

Complete guide for setting up and running the Plant Disease Detection project.

## Prerequisites

- Windows 10/11 (or any OS with Python 3.10+)
- Python 3.10 or higher
- pip (Python package manager)
- 8GB RAM minimum (16GB recommended for GPU)
- NVIDIA GPU (optional, for faster training)

## Step 1: Install Python and Dependencies

### 1.1 Install Python
```bash
# Windows: Download from python.org and install
# Make sure to check "Add Python to PATH" during installation
python --version  # Should output 3.10+
```

### 1.2 Install Project Dependencies
```bash
# Navigate to project folder
cd "c:\Users\F3LX\Desktop\project folder"

# Install all requirements
pip install -r requirements.txt

# This installs:
# - torch (PyTorch core)
# - torchvision (image handling)
# - opencv-python (computer vision)
# - flask (web framework)
# - pillow (image processing)
# - numpy, matplotlib, scikit-learn (data science)
# - pandas (data manipulation)
# - jupyter (notebooks)
```

## Step 2: Download PlantVillage Dataset

### 2.1 Create Kaggle Account
1. Go to https://kaggle.com
2. Click "Sign Up" and create account
3. Verify email

### 2.2 Download Dataset
```bash
# Option 1: Using Kaggle API (recommended)
pip install kaggle

# Setup Kaggle credentials:
# 1. Go to https://kaggle.com/settings/account
# 2. Click "Create New API Token"
# 3. Save the kaggle.json file to: C:\Users\<YourUsername>\.kaggle\

# Download dataset
kaggle datasets download -d arjuntejaswi/plant-village
```

### 2.3 Extract and Organize Dataset
```powershell
# Extract the downloaded zip file
Expand-Archive plant-village.zip -DestinationPath "data\"

# The dataset structure should be:
# data/
   # |Maize_Healthy/├── train/
   #                ├── val/
   #                ├── test/
   # |Maize_Blight/├── train/
   #               ├── val/
   #               ├── test/
   # |(other diseases)├── train/
   #                  ├── val/
   #                  ├── test/
# 
```

## Step 3: Complete the Curriculum Week by Week

### Week 1: Environment Setup + OpenCV

**Notebooks to complete:**
1. Open `week_1_environment_opencv\01_python_basics.ipynb`
   - Learn Python fundamentals
   - Run all code cells

2. Open `week_1_environment_opencv\02_opencv_loading.ipynb`
   - Learn image loading
   - Load your first plant images

3. Open `week_1_environment_opencv\03_image_transformations.ipynb`
   - Practice resizing, cropping, rotating

4. Open `week_1_environment_opencv\04_image_preprocessing.ipynb`
   - Apply filters and normalization

5. Run the webcam script:
   ```bash
   python week_1_environment_opencv/webcam_capture.py
   ```

**Estimated time:** 7 days

### Week 2: PyTorch Deep Learning Fundamentals

**Notebooks to complete:**
1. `week_2_pytorch\01_tensors_basics.ipynb` - Tensor operations
2. `week_2_pytorch\04_training_loop.ipynb` - Training loops

**Estimated time:** 7 days

### Week 3: Data Preparation

**Test the data loader:**
```bash
cd week_3_data_preparation
python data_loader.py
```

This will:
- Load the PlantVillage dataset
- Display dataset statistics
- Show class distribution

**Estimated time:** 7 days

### Week 4: Model Training

**Train the model:**
```bash
cd week_4_model_training
python train.py
```

This will:
- Load the dataset
- Build ResNet50 model
- Train for 20 epochs
- Save the best model to `models/best_model.pth`

**Monitor training:**
- Check console output for loss and accuracy
- Training curves will be saved to `models/training_curves.png`

**Evaluate the model:**
```bash
python evaluate.py
```

This will:
- Compute accuracy on test set
- Display confusion matrix
- Save results to `models/evaluation_results.json`

**Estimated time:** 7-10 days (depends on GPU)

### Week 5: Flask API Backend

**Install Flask API dependencies:**
```bash
pip install -r week_5_flask_api/requirements_api.txt
```

**Start the Flask server:**
```bash
cd week_5_flask_api
python app.py
```

The API will be available at: `http://localhost:5000`

**API Endpoints:**
- `POST /predict` - Disease prediction from image
- `GET /history` - Scan history
- `GET /disease-info` - Disease treatment information
- `GET /model-info` - Model configuration and metrics

**Estimated time:** 7 days

### Week 6: Frontend (HTML/CSS/JS)

**Start a local web server:**
```bash
# Option 1: Using Python
cd week_6_frontend
python -m http.server 8000

# Option 2: Using VS Code Live Server extension
# Right-click index.html > Open with Live Server
```

**Access the application:**
1. Make sure Flask API is running (from Week 5)
2. Open browser to: `http://localhost:8000`
3. Upload images or use webcam to test

**Features:**
- Upload images for disease detection
- Real-time webcam capture and analysis
- Scan history tracking
- Disease information and treatments

**Estimated time:** 7 days

## Complete End-to-End Testing

Once all components are ready:

```bash
# Terminal 1: Start Flask API
cd week_5_flask_api
python app.py

# Terminal 2: Start web server
cd week_6_frontend
python -m http.server 8000

# Terminal 3: Open browser
# Go to http://localhost:8000
```

## Troubleshooting

### Issue: "No module named 'torch'"
**Solution:**
```bash
pip install torch torchvision
```

### Issue: Webcam not working
**Solution:**
- Check browser permissions (Settings > Privacy > Camera)
- Try different browser (Chrome/Firefox)
- Make sure webcam is not in use by another app

### Issue: Out of memory during training
**Solution:**
- Reduce batch size in `week_4_model_training/train.py`
- Reduce number of epochs
- Use CPU instead of GPU

### Issue: Flask API connection refused
**Solution:**
```bash
# Make sure Flask is running on localhost:5000
# Check firewall settings
# Try: http://127.0.0.1:5000
```

### Issue: "Dataset not found"
**Solution:**
- Verify dataset is in `data/` folder
- Check folder structure matches expected format
- Run `week_3_data_preparation/data_loader.py` to debug

## Performance Tips

1. **GPU Acceleration:**
   - Install CUDA: https://developer.nvidia.com/cuda-downloads
   - Install cuDNN: https://developer.nvidia.com/cudnn
   - PyTorch will automatically use GPU

2. **Faster Training:**
   - Reduce image resolution (from 224x224 to 128x128)
   - Reduce batch size (from 32 to 16)
   - Use fewer epochs (from 20 to 10)

3. **Better Accuracy:**
   - Increase training epochs (to 30-50)
   - Use larger batch size (32-64)
   - Enable data augmentation

## Project Structure Summary

```
project folder/
├── README.md                          # Main curriculum and setup doc
├── requirements.txt                   # Python packages
├── setup_guide.md                     # This file
│
├── week_1_environment_opencv/
│   ├── 01_python_basics.ipynb
│   ├── 02_opencv_loading.ipynb
│   ├── 03_image_transformations.ipynb
│   ├── 04_image_preprocessing.ipynb
│   └── webcam_capture.py
│
├── week_2_pytorch/
│   ├── 01_tensors_basics.ipynb
│   └── 04_training_loop.ipynb
│
├── week_3_data_preparation/
│   └── data_loader.py                 # Dataset loading script
│
├── week_4_model_training/
│   ├── train.py                       # Training script
│   └── evaluate.py                    # Evaluation script
│
├── week_5_flask_api/
│   ├── app.py                         # Flask application
│   └── requirements_api.txt
│
├── week_6_frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── data/
│   ├── train/                         # Training images (by disease class)
│   ├── val/                           # Validation images
│   └── test/                          # Test images
│
└── models/                            # Saved model checkpoints
    ├── best_model.pth
    ├── config.json
    ├── training_history.json
    └── evaluation_results.json
```

## Key Files to Monitor

During training and testing, watch these files:

1. **`models/training_curves.png`** - Visual training progress
2. **`models/training_history.json`** - Detailed metrics per epoch
3. **`models/evaluation_results.json`** - Final accuracy scores
4. **`scan_history.db`** - SQLite database of web predictions

## Next Steps After Completion

1. **Deploy to Cloud:**
   - Use Heroku, AWS, or Google Cloud
   - Follow cloud provider Flask deployment guides

2. **Mobile App:**
   - Convert to React Native or Flutter
   - Use the same Flask API backend

3. **Real-World Data:**
   - Test with your own plant photos
   - Collect new disease samples
   - Fine-tune model

4. **Advanced Features:**
   - Add multiple image batch processing
   - Implement confidence threshold filtering
   - Add disease treatment recommendations
   - Create farmer mobile app

## Support and Resources

- **PyTorch Docs:** https://pytorch.org/docs/stable/index.html
- **Fast.ai Course:** https://fast.ai
- **Kaggle Competitions:** https://kaggle.com/competitions
- **Stack Overflow:** Tag your questions with `pytorch`, `flask`, `opencv`

Good luck with your project! 🌾🤖
