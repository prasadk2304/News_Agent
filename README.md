# News Agent

### An open-source AI-powered news intelligence and research platform.

[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](https://github.com/prasadk2304/News_Agent/issues)
[![GitHub Issues](https://img.shields.io/github/issues/prasadk2304/News_Agent)](https://github.com/prasadk2304/News_Agent/issues)
[![GitHub Stars](https://img.shields.io/github/stars/prasadk2304/News_Agent)](https://github.com/prasadk2304/News_Agent/stargazers)

**News Agent** is an open-source project exploring how AI, web search, and intelligent information processing can make news discovery and research smarter.

The goal is to build a platform that goes beyond simply collecting news articles. We want to make it easier to discover relevant information, extract meaningful insights, understand different perspectives, and track developments around topics that matter.

This project is being developed in the open, and we welcome developers, AI engineers, researchers, designers, and curious builders to contribute.

## Why News Agent?

The internet produces an enormous amount of information every day. Finding relevant news is easy, but understanding it, tracking developments, and extracting useful insights can be difficult.

News Agent aims to explore solutions to this problem through intelligent search, article extraction, NLP-based analysis, and automated research workflows.

## Project Goals

- Intelligent news discovery using semantic search.
- Fetching and extracting relevant article content.
- AI-assisted news summarization and analysis.
- News categorization and topic tracking.
- Sentiment analysis and named entity recognition.
- Keyword extraction and information processing.
- News analytics and research reports.
- An extensible architecture for future AI agent capabilities.

*Features and capabilities are evolving. Check the repository and roadmap for implementation status.*

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Web Search | Exa |
| Web Extraction | Firecrawl |
| Database | SQLite, SQLAlchemy |
| NLP | spaCy, TextBlob, scikit-learn |
| API | REST APIs |
| Frontend | See frontend directory |

## Project Structure

```text
News_Agent/
│
├── api/                  # API routes and schemas
├── config/               # Application configuration
├── database/             # Database models and connections
├── frontend/             # Frontend application
├── services/             # Search, scraping and NLP services
├── utils/                # Utility functions
│
├── main.py               # Application entry point
├── requirements.txt      # Python dependencies
├── .env.example          # Environment configuration template
│
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── README.md
```

## Getting Started

### 1. Fork the repository

Fork this repository to your GitHub account.

### 2. Clone your fork

```bash
git clone https://github.com/YOUR_USERNAME/News_Agent.git

cd News_Agent
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root and configure the required API credentials.

```env
EXA_API_KEY=your_exa_api_key
FIRECRAWL_API_KEY=your_firecrawl_api_key
```

Refer to `.env.example` for the configuration template. Additional settings may be required depending on the application configuration.

### 6. Run the application

```bash
uvicorn main:app --reload
```

Once running, explore the API documentation at:

```text
http://127.0.0.1:8000/docs
```

*Setup instructions may evolve as the project develops. Check the current configuration and dependencies if you encounter issues.*

## Contributing

News Agent is open to everyone who wants to build, experiment, learn, and contribute.

You can contribute through:

- Building new features.
- Improving existing functionality.
- Exploring AI and agentic workflows.
- Improving search and information retrieval.
- Optimizing backend performance.
- Improving the frontend and user experience.
- Fixing bugs and writing tests.
- Improving documentation.

Not sure where to start? Look for issues labelled `good first issue` or `help wanted`.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting your first pull request.

## Roadmap

We are exploring the following areas:

- [ ] Improve news discovery and search workflows.
- [ ] Enhance article extraction and processing.
- [ ] Develop better summarization and analysis.
- [ ] Introduce topic-based news tracking.
- [ ] Improve news analytics and visualizations.
- [ ] Explore multi-agent research workflows.
- [ ] Add source comparison and perspective analysis.
- [ ] Improve testing, documentation and deployment.

See [ROADMAP.md](docs/ROADMAP.md) for more details.

## Community

Have an idea? Found a bug? Want to build something interesting?

- Open an [Issue](https://github.com/prasadk2304/News_Agent/issues).
- Submit a [Pull Request](https://github.com/prasadk2304/News_Agent/pulls).
- Star the repository if you find the project interesting.

## Maintainer

Created and maintained by [Prasad Kumbhar](https://github.com/prasadk2304).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Built in the open. Improved together.** 🚀
