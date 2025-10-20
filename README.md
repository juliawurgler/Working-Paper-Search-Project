# CV Analysis Tool

A powerful tool to upload professor CVs in PDF format and get AI-powered analysis using Google's Gemini API.

## Features

- 📄 **PDF Upload**: Upload CV files in PDF format
- 🔍 **Text Extraction**: Automatically extract text from PDF files
- 🤖 **AI Analysis**: Get comprehensive analysis using Google Gemini AI
- 📊 **Structured Output**: Organized analysis with clear sections
- 💾 **Download Results**: Save analysis results as text files

## Setup Instructions

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Get Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Copy the API key

### 3. Set Environment Variable

```bash
export GEMINI_API_KEY='your-api-key-here'
```

### 4. Run the Application

```bash
streamlit run projectbeginning.py
```

The application will open in your browser at `http://localhost:8501`

## Usage

1. **Upload PDF**: Use the file uploader to select a professor's CV
2. **Extract Text**: Click "Extract Text" to process the PDF
3. **Analyze**: Click "Analyze with Gemini AI" to get the AI analysis
4. **Download**: Save the analysis results as a text file

## Analysis Output

The tool provides comprehensive analysis including:

- Personal Information
- Professional Summary
- Education Details
- Work Experience
- Research Areas
- Skills & Expertise
- Publications
- Awards & Recognition
- Teaching Experience
- Overall Assessment

## Requirements

- Python 3.7+
- Google Gemini API key
- Internet connection for AI analysis

## Troubleshooting

- **API Key Error**: Make sure your `GEMINI_API_KEY` environment variable is set correctly
- **PDF Upload Issues**: Ensure the PDF file is not corrupted and contains extractable text
- **Analysis Errors**: Check your internet connection and API key validity
# Working-Paper-Search-Project
