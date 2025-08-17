# Multi-Model Prompt Engine

A pure Python prompt generation engine that supports multiple LLM formats (DeepSeek-R1, Gemma, Llama3) using JSON-based templates and Jinja2 rendering.

**Author:** [hungnq1310](https://github.com/hungnq1310)
**Organization:** [pythera-ai](https://github.com/pythera-ai)  
**Repository:** [pythera-ai/mmpe](https://github.com/pythera-ai/mmpe.git)  
**License:** AGPL-3.0

## ✨ Features

- **Multi-Model Support**: Unified interface for DeepSeek-R1, Gemma, and Llama3
- **JSON Template Management**: File-based template storage and organization
- **Hierarchical Composition**: Global → Tenant → Application level template merging
- **Jinja2 Rendering**: Flexible prompt formatting with template inheritance
- **Tenant Customization**: Organization-specific template overrides
- **RESTful API**: HTTP interface for prompt generation services
- **Hot Reload**: Development-friendly template reloading

## 🚀 Quick Start

### Prerequisites
- Python 3.11+ (recommended)
- pip or conda

### Installation

```bash
# Clone repository
git clone https://github.com/pythera-ai/mmpe.git
cd mmpe

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run Demo

```bash
# Test the engine functionality
python demo.py

# Start the API server
python main.py
```

### API Usage

```bash
# Generate prompt
curl -X POST "http://localhost:8800/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model_id": "deepseek-r1-0528-qwen3-8b",
    "user_input": "Hello world",
    "prompt_type": "chat"
  }'

# Get supported models
curl "http://localhost:8800/models"

# Health check
curl "http://localhost:8800/health"
```

## 🏗️ Project Structure

```
mmpe/
├── src/                    # Source code
│   ├── engine.py          # Main prompt engine
│   ├── loader.py          # Template loader
│   ├── composer.py        # Template composer
│   ├── models.py          # Pydantic models
│   └── utils.py           # Utility functions
├── templates/             # Template files
│   ├── global/           # Global templates
│   ├── models/           # Model configurations
│   └── tenants/          # Tenant customizations
├── tests/                # Test suite
├── main.py               # FastAPI application
├── demo.py               # Demo script
├── requirements.txt      # Python dependencies
├── Dockerfile           # Container configuration
└── docker-compose.yml   # Development setup
```

## 🤖 Supported Models

| Model Family | Model ID | Max Context | Special Features |
|-------------|----------|-------------|------------------|
| DeepSeek-R1 | deepseek-r1-0528-qwen3-8b | 32,768 | Chinese support, reasoning |
| Gemma | gemma-2-9b-it | 8,192 | Instruction following |
| Llama3 | llama3-8b-instruct | 8,192 | Function calling |

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src

# Run specific test
pytest tests/test_engine.py -v
```

## 🐳 Docker

```bash
# Development with hot reload
docker-compose up --build

# Production build
docker build -t prompt-engine .
docker run -p 8800:8800 prompt-engine
```

## 📚 API Documentation

Once the server is running, visit:
- **Interactive API Docs**: http://localhost:8800/docs
- **ReDoc**: http://localhost:8800/redoc

## 🔧 Configuration

### Environment Variables

```bash
# Application settings
APP_HOST=0.0.0.0
APP_PORT=8800
APP_RELOAD=true

# Template settings
TEMPLATES_DIR=templates

# Logging
LOG_LEVEL=INFO
```

### Template Structure

Templates are organized in a hierarchical structure:
- **Global templates**: Base behavior, safety guidelines
- **Model configurations**: Model-specific tokens and settings
- **Tenant overrides**: Organization-specific customizations

## 🤝 Contributing

We welcome contributions from the community! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code follows our coding standards and includes appropriate tests.

## 📄 License

This project is licensed under the AGPL-3.0 License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you have any questions or need help:
- Create an [Issue](https://github.com/pythera-ai/mmpe/issues)
- Check our [Documentation](https://github.com/pythera-ai/mmpe#readme)
- Join our community discussions

## 🙏 Acknowledgments

- [FastAPI](https://fastapi.tiangolo.com/) for the web framework
- [Jinja2](https://jinja.palletsprojects.com/) for template rendering
- [Pydantic](https://docs.pydantic.dev/) for data validation
- The open-source community for inspiration and feedback

## 🌟 Star the Repository

If you find this project useful, please consider giving it a ⭐ star on GitHub!
