# FitSphere - Smart Posture Detection System

A comprehensive web application for real-time posture analysis and monitoring using AI/ML models.

## Features

### 🎯 Core Features
- **Real-time Posture Detection**: Live camera feed with instant posture analysis
- **Image Upload Analysis**: Upload images for posture assessment
- **Progress Tracking**: Detailed analytics and progress monitoring
- **Smart Notifications**: Reminders and alerts for posture improvement
- **Achievement System**: Gamified experience with badges and milestones

### 🖥️ User Interface
- **Modern Dashboard**: Clean, intuitive interface with real-time statistics
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Interactive Charts**: Visual representation of posture trends and analytics
- **Live Activity Feed**: Real-time updates of posture checks and results

### 🤖 AI/ML Integration
- **Trained Model Support**: Easy integration with your custom trained models
- **Multiple Model Formats**: Support for TensorFlow, PyTorch, and scikit-learn models
- **Confidence Scoring**: Detailed confidence metrics for predictions
- **Recommendation Engine**: Personalized suggestions for posture improvement

## Quick Start

### Prerequisites
- Python 3.8 or higher
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Webcam (for live detection feature)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd posture-ai
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start the backend server**
   ```bash
   python api_server.py
   ```

4. **Open the application**
   - Open `login.html` in your web browser
   - Use demo credentials: `demo/demo123` or `admin/password`

## File Structure

```
posture-ai/
├── login.html              # Login page with authentication
├── dashboard.html           # Main dashboard with posture detection
├── progress.html           # Analytics and progress tracking
├── posture.html            # Live camera detection
├── settings.html           # User preferences and model configuration
├── api_server.py           # Flask backend API server
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Usage

### 1. Login
- Open `login.html` in your browser
- Use demo credentials:
  - Username: `demo`, Password: `demo123`
  - Username: `admin`, Password: `password`

### 2. Dashboard
- View real-time statistics and posture analysis
- Upload images for posture detection
- Monitor recent activity and trends

### 3. Live Detection
- Click "Start Camera" to begin live posture monitoring
- Automatic analysis every 3 seconds
- Real-time feedback and recommendations

### 4. Progress Analytics
- View detailed charts and trends
- Track accuracy improvements over time
- Monitor achievements and milestones

### 5. Settings
- Configure analysis frequency and sensitivity
- Upload custom trained models
- Adjust notification preferences

## API Endpoints

### Core Endpoints
- `GET /health` - Health check
- `POST /predict` - Analyze posture from image
- `GET /stats` - Get current statistics
- `POST /reset` - Reset all statistics

### Model Management
- `GET /model/info` - Get model information
- `POST /model/upload` - Upload new model file

### Example API Usage

```bash
# Health check
curl http://localhost:8000/health

# Upload image for analysis
curl -X POST -F "file=@image.jpg" http://localhost:8000/predict

# Get statistics
curl http://localhost:8000/stats
```

## Model Integration

### Supported Model Formats
- TensorFlow/Keras (.h5, .pb)
- PyTorch (.pth, .pkl)
- scikit-learn (.joblib, .pkl)

### Model Requirements
- Input: RGB image (224x224 pixels)
- Output: Binary classification (correct/incorrect posture)
- Confidence score (0.0 to 1.0)

### Custom Model Integration

1. **Replace the mock model in `api_server.py`**:
   ```python
   def load_model():
       import tensorflow as tf
       global model
       model = tf.keras.models.load_model('path/to/your/model.h5')
   ```

2. **Update the prediction function**:
   ```python
   def predict_posture(image_array):
       prediction = model.predict(image_array)
       # Process prediction results...
   ```

## Configuration

### Environment Variables
Create a `.env` file in the project root:
```
FLASK_ENV=development
MODEL_PATH=models/posture_model.h5
DEBUG=True
```

### Settings
- Analysis frequency: 1-10 seconds
- Confidence threshold: 0.5-0.95
- Notification preferences
- Data retention policies

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Troubleshooting

### Common Issues

1. **Camera not working**
   - Ensure HTTPS is enabled for camera access
   - Check browser permissions
   - Try a different browser

2. **Model loading errors**
   - Verify model file format
   - Check file permissions
   - Ensure all dependencies are installed

3. **API connection issues**
   - Verify backend server is running
   - Check CORS settings
   - Ensure correct port (8000)

### Debug Mode
Enable debug mode for detailed logging:
```python
app.run(debug=True)
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review the API documentation

## Roadmap

### Upcoming Features
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Multi-user support
- [ ] Cloud deployment options
- [ ] Integration with fitness trackers
- [ ] Voice notifications
- [ ] Posture exercise recommendations

### Version History
- v1.0.0 - Initial release with basic posture detection
- v1.1.0 - Added live camera detection
- v1.2.0 - Enhanced analytics and progress tracking
- v2.0.0 - Complete UI redesign and model integration

---

**FitSphere** - Making better posture accessible to everyone! 🧘‍♀️✨
