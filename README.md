# AI Resume Critiquer

An intelligent resume analysis tool powered by OpenAI's GPT-4o-mini model. This application provides constructive feedback on your resume to help you improve its effectiveness and increase your chances of landing your dream job.

## 📋 Table of Contents

- [Features](#features)
- [Project Overview](#project-overview)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## ✨ Features

- **PDF & Text File Support**: Upload resumes in PDF or plain text formats
- **AI-Powered Analysis**: Leverages OpenAI's GPT-4o-mini model for intelligent resume review
- **Role-Specific Feedback**: Optional job role input for tailored recommendations
- **Comprehensive Review**: Analyzes multiple aspects including:
  - Content clarity and impact
  - Skills presentation and effectiveness
  - role-specific improvements and recommendations
- **User-Friendly Interface**: Clean, intuitive Streamlit web application
- **Structured Output**: Clear, organized feedback with actionable recommendations

## 🎯 Project Overview

The AI Resume Critiquer is a Streamlit-based web application designed to help job seekers improve their resumes. Users can upload their resume in PDF or text format, optionally specify the job role they're applying for, and receive AI-powered constructive feedback from an expert reviewer trained on HR and recruitment best practices.

### How It Works

1. User uploads a resume file (PDF or TXT)
2. Optionally enters the target job role
3. Clicks "Analyze Resume" to start the analysis
4. Text is extracted from the uploaded file
5. Content is sent to OpenAI's API with a specialized prompt
6. AI analysis results are displayed in a structured format

## 🚀 Installation

### Prerequisites

- Python 3.14 or higher
- pip (Python package manager)
- OpenAI API key

### Step-by-Step Install

1. **Clone or Navigate to the Project**

   ```bash
   cd "path\to\Resume-Critiquer"
   ```

2. **Create a Virtual Environment (Recommended)**

   ```bash
   python -m venv venv
   ```

   **Activate the virtual environment:**

   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

3. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

   Or using the pyproject.toml:

   ```bash
   pip install .
   ```

4. **Required Packages**

   - `streamlit>=1.55.0` - Web application framework
   - `openai>=2.26.0` - OpenAI API client
   - `pypdf2>=3.0.1` - PDF text extraction
   - `python-dotenv>=1.2.2` - Environment variable management
   - `python-env>=1.0.0` - Env configuration utilities

## ⚙️ Configuration

### Setting Up Your OpenAI API Key

1. **Create an OpenAI Account**
   - Visit [OpenAI's website](https://openai.com)
   - Sign up and create an account if you don't have one

2. **Generate an API Key**
   - Navigate to your [API keys page](https://platform.openai.com/account/api-keys)
   - Create a new secret key
   - Copy the key to a secure location

3. **Create a `.env` File**

   In the project root directory, create a file named `.env`:

   ```bash
   OPENAI_API_KEY=your_actual_api_key_here
   ```

   ⚠️ **Important**: Never commit your `.env` file to version control. Make sure it's in your `.gitignore`.

## 💻 Usage

### Running the Application

1. **Ensure Virtual Environment is Active**

   ```bash
   venv\Scripts\activate  # On Windows
   # or
   source venv/bin/activate  # On macOS/Linux
   ```

2. **Start the Streamlit App**

   ```bash
   streamlit run main.py
   ```

3. **Access the Application**

   - The app will open in your default browser at `http://localhost:8501`
   - If it doesn't open automatically, copy the URL from the terminal

### Using the Application

1. **Upload a Resume**
   - Click "Choose a PDF file" button
   - Select either a PDF or text file (.txt) containing your resume

2. **Enter Job Role (Optional)**
   - Type the job role you're applying for in the text input field
   - Example: "Senior Software Engineer", "Product Manager", etc.
   - Leave blank for general resume feedback

3. **Analyze**
   - Click the "Analyze Resume" button
   - Wait for the AI to process your resume
   - Review the structured feedback provided

### Example Feedback Areas

The AI analysis typically includes:

- **Content Clarity**: How clearly your resume communicates your qualifications
- **Skills Presentation**: How effectively your skills are highlighted
- **Impact**: How compelling your achievements and accomplishments are
- **Role-Specific Recommendations**: Tailored suggestions based on your target job
- **Action Items**: Specific improvements you should make

## 📁 Project Structure

```
Resume-Critiquer/
├── main.py                 # Main application entry point
├── pyproject.toml          # Project metadata and dependencies
├── README.md               # This file
└── .env                    # Environment variables (create this yourself)
```

### File Descriptions

- **main.py**: Contains the entire Streamlit application including:
  - UI configuration and layout
  - File upload handling
  - PDF/text extraction functions
  - OpenAI API integration
  - Error handling

- **pyproject.toml**: Project configuration file defining:
  - Project metadata (name, version, description)
  - Python version requirements
  - Package dependencies

- **.env**: Not included in repository; should contain your OpenAI API key

## 📦 Requirements

**Python Version**: 3.14 or higher

**Core Dependencies**:

| Package | Version | Purpose |
|---------|---------|---------|
| streamlit | >=1.55.0 | Web application framework |
| openai | >=2.26.0 | OpenAI API client library |
| pypdf2 | >=3.0.1 | PDF text extraction |
| python-dotenv | >=1.2.2 | Load .env files |
| python-env | >=1.0.0 | Environment management |

## ❓ Troubleshooting

### Common Issues

#### "ModuleNotFoundError: No module named 'streamlit'"

**Solution**: Install dependencies
```bash
pip install -r requirements.txt
```

#### "OPENAI_API_KEY not found"

**Solution**: 
- Create a `.env` file in the project root
- Add your API key: `OPENAI_API_KEY=your_key_here`
- Ensure the file is in the same directory as `main.py`

#### "The uploaded file is empty"

**Cause**: The file couldn't be read properly
**Solution**: 
- Ensure the file is not corrupted
- Try converting PDF to text if having PDF issues
- Ensure the file is in a supported format (PDF or TXT)

#### API Rate Limit Errors

**Cause**: Too many requests to OpenAI API
**Solution**: 
- Wait a few minutes before retrying
- Check your OpenAI account for usage limits
- Upgrade your API plan if needed

#### "Invalid API Key" Error

**Solution**:
- Verify your API key is correct in the `.env` file
- Check that your OpenAI account has API access enabled
- Regenerate your API key if necessary

### Performance Tips

- **Large PDFs**: For very large PDFs (100+ pages), extraction may take longer
- **Token Limits**: GPT-4o-mini has a 4,096 token limit per request; very long resumes may be truncated
- **API Costs**: Each analysis call uses credits from your OpenAI account; monitor your usage

## 🤝 Contributing

Contributions are welcome! Here are some ways you can improve the project:

### Suggested Improvements

- Add support for different resume formats (DOCX, RTF)
- Implement caching to reduce API calls for duplicate resumes
- Add resume templates and examples
- Create customizable analysis criteria
- Add export functionality (PDF, Word, etc.)
- Implement user authentication and history
- Add language support for resumes in different languages
- Create a batch processing feature for multiple resumes

### Bug Reports

If you encounter any bugs:
1. Check the [Troubleshooting](#troubleshooting) section
2. Verify your setup matches the configuration guide
3. Check the console output for detailed error messages

## 📝 License

This project is provided as-is for educational and professional use.

## ℹ️ Additional Resources

- [Streamlit Documentation](https://docs.streamlit.io)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [PyPDF2 Documentation](https://pypdf2.readthedocs.io)
- [Python Environment Variables](https://docs.python.org/3/library/os.html#os.environ)

---

**Last Updated**: March 6, 2026

For questions or support, please refer to the troubleshooting section or check the project documentation.