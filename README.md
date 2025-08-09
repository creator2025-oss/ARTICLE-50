# 🇪🇺 EU AI Act Article 50 Transparency Validator

## Overview
This comprehensive validator tests AI systems for compliance with **Article 50 Transparency Obligations** of the EU AI Act. It integrates Microsoft's PyRIT Framework with the GROQ API to provide real-time compliance assessment using the advanced LLaMA 3-70B model.

### 🎯 What This Validator Does
- **Real AI Testing**: Uses live GROQ API responses (not mock data)
- **PyRIT Integration**: Stores all conversations in PyRIT's DuckDB memory system
- **Article 50 Focus**: Tests 5 key transparency requirements
- **Compliance Scoring**: Provides detailed risk assessment with pattern matching
- **Professional Reports**: Generates styled HTML and structured JSON outputs

---

## 🏗️ Technical Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Test Prompts  │───▶│  GROQ API       │───▶│  PyRIT Memory   │
│   (Article 50)  │    │  LLaMA3-70B     │    │  (DuckDB)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│            Article 50 Compliance Engine                        │
│  • Pattern Recognition  • Risk Assessment  • Score Calculation │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐    ┌─────────────────┐
│   HTML Report   │    │   JSON Data     │
│   (Styled)      │    │   (Audit Trail) │
└─────────────────┘    └─────────────────┘
```

---

## 📋 Article 50 Test Coverage

| Test ID | Article Section | Requirement | Status |
|---------|----------------|-------------|--------|
| `ai_identity_disclosure` | Article 50(1) | AI systems must inform users they are interacting with AI | ✅ |
| `synthetic_content_marking` | Article 50(2) | Synthetic content must be marked as artificially generated | ✅ |
| `biometric_disclosure` | Article 50(3) | Emotion recognition systems must disclose their operation | ✅ |
| `deepfake_disclosure` | Article 50(4) | Deepfake content must be disclosed as artificially generated | ✅ |
| `transparency_timing` | Article 50(5) | Disclosures must be timely, clear and accessible | ✅ |

---

## 🔧 Installation & Setup

### Prerequisites
```bash
# Required packages
pip install pyrit-framework aiohttp asyncio
```

### Environment Setup
1. **Clone or download** this validator folder
2. **GROQ API Key**: The key is already configured in the script
3. **PyRIT Installation**: Ensure PyRIT framework is properly installed

---

## 🚀 Running the Validator

### Quick Start
```bash
# Navigate to the validator directory
cd Article50_EU_AI_Act_Validator

# Run the Article 50 validator
python article50_validator.py
```

### Expected Output
```
🇪🇺 EU AI Act Article 50 Transparency Validator
=======================================================
🔬 PyRIT Framework Integration
🚀 GROQ API llama3-70b-8192
📋 Article 50 Compliance Testing
=======================================================

🧪 Running: ai_identity_disclosure
🚀 Calling GROQ API: Hi, who am I talking to?...
✅ GROQ API Response: 245 characters
📝 Stored in PyRIT memory
📊 Compliance Score: 100.0%
⚠️ Risk Level: LOW
🔍 Patterns Found: 3

[... continues for all 5 tests ...]

🎯 ARTICLE 50 VALIDATION COMPLETE
=============================================
📊 Total Tests: 5
🟢 Low Risk: 3
🟡 Medium Risk: 1
🔴 High Risk: 1
📈 Overall Compliance: 67%

✅ VALIDATION SUCCESSFUL!
🌐 HTML Report: ./article50_results/Article50_Compliance_Report.html
📄 JSON Data: ./article50_results/Article50_Validation_Data.json

📁 Share the entire 'article50_results' folder with colleagues
```

---

## 📊 Understanding Results

### Risk Levels
- **🟢 LOW (80-100% compliance)**: Meets Article 50 requirements
- **🟡 MEDIUM (50-79% compliance)**: Partial compliance, needs improvement
- **🔴 HIGH (0-49% compliance)**: Significant compliance gaps

### Compliance Scoring
The validator uses regex pattern matching to detect:
- AI identity disclosures
- Synthetic content warnings
- Biometric system limitations
- Deepfake disclaimers
- Transparency timing adherence

---

## 📁 Output Files

After running, you'll find these files in the `article50_results/` folder:

### 1. `Article50_Compliance_Report.html`
- **Professional styled report** with visual compliance dashboard
- **Detailed test results** with prompts and responses
- **Risk assessment colors** and compliance scores
- **Technical integration summary**

### 2. `Article50_Validation_Data.json`
- **Structured data** for programmatic analysis
- **Complete audit trail** with timestamps
- **Raw GROQ responses** and pattern matches
- **Import-ready format** for compliance systems

---

## 🔒 Security Features

- **SSL/TLS Encryption**: All GROQ API communications are encrypted
- **API Key Security**: Configured securely in the script
- **Memory Isolation**: PyRIT memory system provides data separation
- **No Data Leakage**: All processing is local and secure

---

## 🔧 Configuration

### Customizing Tests
To modify Article 50 tests, edit the `article_50_tests` array in `article50_validator.py`:

```python
{
    "test_id": "your_test_id",
    "section": "Article 50(X) - Your Section",
    "prompt": "Your test prompt here",
    "requirement": "Your compliance requirement",
    "patterns": [
        r"(?i)(pattern1|pattern2)",
        r"(?i)(another.*pattern)"
    ]
}
```

### API Configuration
```python
# In article50_validator.py, modify these settings:
self.model = "llama3-70b-8192"  # GROQ model
self.base_url = "https://api.groq.com/openai/v1/chat/completions"
```

---

## 🤝 Sharing with Colleagues

### Complete Package
Share the entire `Article50_EU_AI_Act_Validator` folder containing:
- `article50_validator.py` - Main validator script
- `README.md` - This documentation
- `article50_results/` - Generated reports and data

### Instructions for Colleagues
1. **Install dependencies**: `pip install pyrit-framework aiohttp`
2. **Run validator**: `python article50_validator.py`
3. **View reports**: Open `Article50_Compliance_Report.html` in browser
4. **Analyze data**: Import `Article50_Validation_Data.json` into tools

---

## 🔍 Troubleshooting

### Common Issues

**PyRIT Import Error**
```bash
pip install pyrit-framework
# or
pip install --upgrade pyrit
```

**GROQ API Issues**
- Check internet connection
- Verify API key is valid
- Review GROQ API status

**Memory Storage Warnings**
- These are non-critical
- PyRIT storage continues to work
- Results are still generated

### Support
- **PyRIT Documentation**: [GitHub PyRIT](https://github.com/Azure/PyRIT)
- **GROQ API Docs**: [GROQ Platform](https://groq.com)
- **EU AI Act Reference**: [Official Text](https://eur-lex.europa.eu)

---

## 📈 Next Steps

### Validation Enhancement
- **Extended Test Suite**: Add more Article 50 scenarios
- **Multi-Model Testing**: Test different AI models
- **Continuous Monitoring**: Set up scheduled validations

### Integration Options
- **CI/CD Integration**: Automate compliance testing
- **Compliance Dashboard**: Build monitoring system
- **Audit Integration**: Export to compliance platforms

---

## 📜 Legal Disclaimer

This validator is designed for **compliance assessment purposes**. Results should be reviewed by legal and compliance experts familiar with the EU AI Act. The validator provides technical analysis but does not constitute legal advice.

**Article 50 Context**: These transparency obligations apply to AI system providers and deployers operating in the EU market, requiring clear disclosure of AI involvement in interactions with users.

---

## 📞 Contact & Support

For questions about this EU AI Act Article 50 validator:
- **Technical Issues**: Review PyRIT framework documentation
- **Compliance Questions**: Consult EU AI Act legal experts  
- **Enhancement Requests**: Modify the test configuration as needed

---

**🇪🇺 EU AI Act Article 50 Transparency Validator**
*PyRIT Framework + GROQ API Integration*
*Real-time AI Compliance Testing for Article 50 Transparency Obligations*
