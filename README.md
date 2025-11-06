# Multilingual Caption Generator - README

## Overview
This application generates short, meaningful captions/summaries for articles in multiple languages. It supports English, Spanish, French, German, Italian, Portuguese, Russian, and Telugu.

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step-by-Step Installation

1. **Clone the repository** (if applicable):
   ```bash
   git clone https://github.com/your-repository/multilingual-caption-generator.git
   cd multilingual-caption-generator
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install required dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

   If you don't have a requirements.txt file, install the packages manually:
   ```bash
   pip install streamlit transformers torch pandas scikit-learn beautifulsoup4 nltk requests
   ```

4. **Install optional dependencies** (for full functionality):
   ```bash
   pip install sumy langdetect
   ```

5. **Download NLTK data**:
   ```bash
   python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet')"
   ```

## Running the Application

### Command Line Interface (CLI) Version
To run the command-line version:
```bash
python caption_generator.py
```

### Streamlit Web Interface
To run the web interface:
```bash
streamlit run frontend.py
```

The application will start and you can access it in your browser at:
```
http://localhost:8501
```

## Usage Instructions

### Web Interface
1. Paste your article text in the input box
2. Select target languages from the sidebar
3. Click "Generate Captions"
4. View and copy the generated captions

### Command Line Interface
1. Run the program
2. When prompted, paste your article text (press Enter twice when finished)
3. Enter language codes separated by commas (or press Enter for default)
4. View the generated captions
5. Choose whether to generate captions for another article or exit

## Troubleshooting

### Common Issues

1. **Model download failures**:
   - Ensure you have a stable internet connection
   - Try running the script again
   - For large models, you might need to wait several minutes

2. **NLTK data not found**:
   - Run the NLTK download command again
   - Check your internet connection
   - Verify the data was downloaded to the correct location (usually in ~/nltk_data)

3. **CUDA/GPU issues**:
   - If you encounter GPU-related errors, you can force CPU usage by adding this at the top of your script:
     ```python
     import os
     os.environ['CUDA_VISIBLE_DEVICES'] = '-1'
     ```

### Memory Requirements
The application requires:
- At least 4GB RAM for basic functionality
- 8GB+ RAM recommended for better performance with large models
- Several GB of disk space for model storage (automatically downloaded on first run)

## License
[Specify your license here, e.g., MIT, Apache, etc.]

## Acknowledgements
- Uses HuggingFace Transformers library
- Incorporates Helsinki-NLP translation models
- Built with Streamlit for the web interface
