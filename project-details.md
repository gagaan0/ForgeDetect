# ForgeGuard AI - Image Tampering Detection System

## Project Overview

This is a full-stack web application for image tampering detection called "ForgeGuard AI". It consists of a React-based frontend for user interaction and a Flask-based backend API that uses deep learning models to analyze images and PDFs for forgery detection. The system provides detailed analysis with heatmaps, overlays, and technical metadata.

## Frontend Architecture and Technologies

### Core Framework and Build Tools
- **React 19.1.0**: Modern JavaScript library for building user interfaces using functional components and hooks (useState, useEffect)
- **Vite 7.0.4**: Fast build tool and development server with hot module replacement and native ES modules support
- **Tailwind CSS 4.1.11**: Utility-first CSS framework for responsive design and dark theme implementation

### UI Components and Icons
- **Lucide React 0.525.0**: Icon library providing scalable, consistent icons for UI elements (upload, analysis, status indicators)

### Key Frontend Files and Structure

#### Configuration Files
- **package.json**: Project metadata with scripts for development (`npm run dev`), building (`npm run build`), linting (`npm run lint`), and previewing production builds
- **vite.config.js**: Vite configuration with Tailwind CSS plugin integration
- **tailwind.config.js**: Tailwind configuration specifying content paths for CSS purging
- **eslint.config.js**: Code quality linting configuration

#### Source Code (`src/` directory)
- **main.jsx**: Application entry point using React 18+ createRoot API to mount the App component
- **App.jsx**: Main component implementing:
  - Drag-and-drop file upload interface
  - Real-time analysis progress indicators
  - Color-coded score interpretation (green/yellow/red for safe/suspicious/tampered)
  - Image comparison display (original vs. tampered regions)
  - Technical details panel with EXIF metadata
  - API communication with backend `/detect` endpoint
- **App.css**: Component-specific styles complementing Tailwind classes
- **index.css**: Global styles importing Tailwind base, components, and utilities

#### Static Assets
- **public/vite.svg**: Default favicon and logo
- **src/assets/react.svg**: React logo asset

### Frontend Workflow
1. User uploads image/PDF via drag-and-drop or file selection
2. Client-side validation for file types (PNG, JPG, JPEG, GIF, BMP, TIFF, PDF) and size limits
3. FormData sent to backend API endpoint
4. Real-time progress display during analysis
5. Results visualization with score interpretation, heatmap overlays, and technical metadata
6. Option to analyze additional documents

## Backend Architecture and Technologies

### Web Framework
- **Flask**: Lightweight Python web framework for RESTful API development
- **Flask-CORS**: Cross-origin resource sharing support for frontend communication

### Deep Learning and AI Components

#### Core AI Framework
- **PyTorch & TorchVision**: Deep learning framework for model inference with GPU acceleration (CUDA) support

#### ManTraNet Model Architecture (implemented in `model/mantranet.py`)
- **IMTFE (Image Manipulation Trace Feature Extractor)**:
  - SRM (Spatial Rich Model) filters for noise analysis
  - Bayar convolution constraints for manipulation detection
  - Multi-layer CNN feature extraction outputting 256-channel feature maps
- **AnomalyDetector**:
  - Z-pool normalization at multiple scales (7x7, 15x15, 31x31, global)
  - Convolutional RNN (LSTM/GRU) for temporal feature processing
  - Final sigmoid classification layer
- **MantraNet**: Main model combining IMTFE and AnomalyDetector for end-to-end forgery detection

#### Custom Neural Network Layers
- **ConvLSTMCell & ConvLSTM**: Convolutional LSTM implementation for sequence processing
- **ConvGruCell & ConvGRU**: Convolutional GRU implementation
- **hardsigmoid()**: Custom activation function matching TensorFlow implementation

### Image Processing Libraries
- **OpenCV**: Computer vision library for image manipulation and analysis
- **Pillow (PIL)**: Python Imaging Library for image processing operations
- **pdf2image**: PDF to image conversion using Poppler library
- **NumPy & SciPy**: Numerical computing libraries for array operations and scientific computing

### Additional Dependencies
- **Matplotlib**: Visualization library (used in testing scripts)
- **PyQt5**: GUI components (likely required by pdf2image or other dependencies)

### Key Backend Files and Structure

#### Main Application
- **app.py**: Flask application with endpoints:
  - `GET /`: API information
  - `GET /health`: Health check
  - `POST /detect`: Main forgery detection with file upload handling
  - `GET /results/<filename>`: Serve result images
- **requirements.txt**: Python dependency specifications

#### AI Model Components (`model/` directory)
- **mantranet.py**: Complete ManTraNet implementation with custom layers and model classes
- **utils.py**: Utility functions including PDF-to-image conversion
- **Pre-trained weights**:
  - `MantraNetv4.pt`: Complete model weights
  - `IMTFEv4.pt`: Feature extractor weights
  - `AnomalyDetectorv4.pt`: Anomaly detector weights

#### Testing and Validation
- **test.py**: Standalone testing script with matplotlib visualization
- **test_images/**: Sample images and PDFs for validation
- **static/**: Generated result storage (heatmaps, overlays, originals)
- **uploads/**: Temporary file storage during processing

### Backend Processing Pipeline
1. **Input Validation**: File type checking and size limits (16MB max)
2. **Preprocessing**: PDF conversion to images, resizing, normalization
3. **Feature Extraction**: SRM filters, Bayar constraints, CNN processing
4. **Anomaly Detection**: Multi-scale analysis with RNN processing
5. **Post-processing**: Thresholding, mask generation, visualization creation
6. **Response Generation**: JSON with scores, metadata, and result image paths

### API Response Structure
The `/detect` endpoint returns comprehensive JSON including:
- Processing metadata (timestamps, image dimensions, EXIF data)
- Analysis results (forgery scores, page counts)
- Result visualization paths (heatmap, overlay, original images)
- Technical details (tensor shapes, processing statistics)
- Summary verdict with max/min scores

## Development and Deployment

### Frontend Setup
- Install dependencies: `npm install`
- Development server: `npm run dev` (connects to backend at `http://localhost:5000`)
- Production build: `npm run build`
- Code quality: `npm run lint`

### Backend Setup
- Install dependencies: `pip install -r requirements.txt`
- Start server: `python app.py` (runs on port 5000)
- Automatic GPU detection and model weight loading

## Security and Performance Features
- Secure filename handling and file type validation
- CORS configuration for frontend integration
- Memory-efficient processing for large images
- Automatic cleanup of temporary files
- Error handling and logging throughout the pipeline

## Project Structure Summary

```
image-tampering-detection/
├── frontend-files-explanation.md
├── backend-files-explanation.md
├── run.md
├── project-details.md (this file)
├── image-tampered-Frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── eslint.config.js
│   ├── index.html
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── assets/
│   │       └── react.svg
│   └── public/
│       └── vite.svg
└── image-tampering-backend/
    ├── app.py
    ├── requirements.txt
    ├── test.py
    ├── README.md
    ├── model/
    │   ├── mantranet.py
    │   ├── utils.py
    │   ├── MantraNetv4.pt
    │   ├── IMTFEv4.pt
    │   └── AnomalyDetectorv4.pt
    ├── static/
    │   ├── heatmap_*.png
    │   ├── overlay_*.png
    │   └── original_*.png
    ├── test_images/
    │   ├── *.png
    │   ├── *.jpg
    │   └── *.pdf
    └── uploads/
```

This application combines modern web technologies with state-of-the-art deep learning to provide a comprehensive image forgery detection system with both user-friendly interface and powerful analytical capabilities.
