# Backend Files Detailed Explanation

## Project Overview
This is a Flask-based backend API for image tampering detection using the ManTraNet deep learning model. The system analyzes images and PDFs to detect forgery and manipulation traces, providing detailed analysis results with heatmaps and overlay visualizations.

## Root Directory Files

### app.py
**Purpose:** Main Flask application file containing the REST API endpoints and core logic.
**Key Features:**
- Flask web server with CORS enabled for frontend communication
- File upload handling with validation (PNG, JPG, JPEG, GIF, BMP, TIFF, PDF)
- Image processing pipeline using ManTraNet model
- PDF-to-image conversion for multi-page documents
- Result generation including heatmaps, overlays, and technical metadata
- Error handling and logging

**Main Endpoints:**
- `GET /`: Basic API information
- `GET /health`: Health check endpoint
- `POST /detect`: Main forgery detection endpoint
- `GET /results/<filename>`: Serve result images

**Key Functions:**
- `allowed_file()`: File type validation
- `get_enhanced_timestamps()`: Extract EXIF metadata from images
- `convert_pdf_to_images()`: PDF processing utility
- `detect()`: Core analysis endpoint with model inference

### requirements.txt
**Purpose:** Python dependencies specification file.
**Key Dependencies:**
- **Flask & Flask-CORS**: Web framework and cross-origin support
- **PyTorch & TorchVision**: Deep learning framework for model inference
- **OpenCV & Pillow**: Image processing libraries
- **pdf2image**: PDF to image conversion
- **NumPy & SciPy**: Numerical computing
- **Matplotlib**: Visualization (for testing)
- **PyQt5**: GUI components (likely for model dependencies)

### test.py
**Purpose:** Standalone testing script for the ManTraNet model.
**Functionality:**
- Loads pre-trained model weights
- Runs forgery detection on a test image
- Displays results with matplotlib visualization
- Shows original image, predicted mask, and suspicious regions

### README.md
**Purpose:** Project documentation and setup instructions.
**Content:** Contains information about installation, usage, and API documentation.

## model/ Directory (AI/ML Components)

### mantranet.py
**Purpose:** Implementation of the ManTraNet architecture for image manipulation detection.
**Key Components:**

**Custom Neural Network Layers:**
- `ConvLSTMCell` & `ConvLSTM`: Convolutional LSTM implementation for sequence processing
- `ConvGruCell` & `ConvGRU`: Convolutional GRU implementation
- `hardsigmoid()`: Custom activation function matching TensorFlow implementation

**Core Model Classes:**
- `IMTFE (Image Manipulation Trace Feature Extractor)`: Extracts manipulation traces using:
  - SRM (Spatial Rich Model) filters for noise analysis
  - Bayar convolution constraints for manipulation detection
  - Multi-layer CNN feature extraction

- `AnomalyDetector`: Detects local anomalies using:
  - Z-pool normalization at multiple scales (7x7, 15x15, 31x31, global)
  - Convolutional RNN (LSTM/GRU) for temporal feature processing
  - Final sigmoid classification layer

- `MantraNet`: Main model combining IMTFE and AnomalyDetector

**Utility Functions:**
- `pre_trained_model()`: Load model with pre-trained weights
- `check_forgery()`: Single image forgery detection with visualization
- `symm_pad()`: Symmetric padding implementation
- `batch_norm()`: Custom batch normalization

**Architecture Details:**
- Input: RGB images (3 channels)
- Feature extraction through multiple convolutional layers
- Multi-scale anomaly detection
- Output: Probability map of manipulated regions (0-1 range)

### utils.py
**Purpose:** Utility functions for data preprocessing.
**Key Function:**
- `convert_pdf_to_images()`: Converts PDF documents to PIL Image objects using pdf2image library

### Model Weight Files
- **MantraNetv4.pt**: Pre-trained weights for the complete ManTraNet model
- **IMTFEv4.pt**: Pre-trained weights for the feature extractor component
- **AnomalyDetectorv4.pt**: Pre-trained weights for the anomaly detection component

## static/ Directory
**Purpose:** Stores generated result images and visualizations.
**Contents:**
- `heatmap_*.png`: Heatmap visualizations showing forgery probabilities
- `overlay_*.png`: Overlay images with red highlighting on suspicious regions
- `original_*.png`: Processed copies of input images

## test_images/ Directory
**Purpose:** Sample images for testing and validation.
**Contents:**
- Various image formats (PNG, JPG) including manipulated examples
- PDF documents for multi-page testing
- Ground truth masks for evaluation

## uploads/ Directory
**Purpose:** Temporary storage for uploaded files during processing.
**Note:** Files are processed and results moved to static/, then uploads are cleaned up.

## Key Technologies and Architecture

### Flask Web Framework
- RESTful API design
- File upload handling with Werkzeug
- CORS support for frontend integration
- Error handling and logging

### PyTorch Deep Learning
- GPU acceleration support (CUDA)
- Custom neural network implementations
- Pre-trained model loading and inference
- Tensor operations for image processing

### Image Processing Pipeline
1. **Input Validation**: File type and size checking
2. **Preprocessing**: PDF conversion, resizing, normalization
3. **Feature Extraction**: SRM filters, Bayar constraints, CNN features
4. **Anomaly Detection**: Multi-scale analysis with RNN processing
5. **Post-processing**: Thresholding, mask generation, visualization

### Model Architecture Details
- **Input**: 3-channel RGB images
- **IMTFE Output**: 256-channel feature maps
- **AnomalyDetector Output**: Single-channel probability map
- **Training**: Pre-trained on manipulation detection datasets
- **Inference**: Real-time processing with batch normalization

## API Response Format
The `/detect` endpoint returns JSON with:
- Processing metadata (timestamps, image info, EXIF data)
- Analysis results (scores, pages analyzed)
- Result image paths (heatmap, overlay, original)
- Technical details (tensor shapes, processing info)
- Summary statistics (max/min scores, verdict)

## Development and Deployment
- **Local Development**: `python app.py` starts Flask dev server on port 5000
- **Dependencies**: Install via `pip install -r requirements.txt`
- **Model Loading**: Automatic loading of pre-trained weights on startup
- **GPU Support**: Automatic detection and utilization of CUDA devices

## Security and Performance
- File type validation and size limits (16MB max)
- Secure filename handling
- CORS configuration for specific origins
- Efficient memory management for large images
- Cleanup of temporary files after processing

This backend provides a robust, production-ready API for image forgery detection with detailed analysis capabilities and comprehensive result visualization.
