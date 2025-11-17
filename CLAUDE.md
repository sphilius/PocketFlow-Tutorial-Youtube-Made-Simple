# CLAUDE.md - AI Assistant Guide

**Last Updated**: 2025-11-17
**Purpose**: Guide AI assistants working with the PocketFlow-Tutorial-Youtube-Made-Simple codebase

---

## Project Overview

This is an LLM-powered application that transforms YouTube videos into child-friendly summaries using the **PocketFlow framework**. The application extracts transcripts, identifies interesting topics, generates questions, and provides ELI5 (Explain Like I'm 5) answers in a beautiful HTML format.

### Key Information
- **Framework**: PocketFlow (minimalist 100-line LLM workflow framework)
- **Primary Language**: Python
- **LLM Provider**: Anthropic Claude (via Vertex AI)
- **Total Code**: ~584 lines across all Python files
- **Status**: Production-ready demo/tutorial

---

## Codebase Structure

### Directory Layout

```
PocketFlow-Tutorial-Youtube-Made-Simple/
├── main.py                     # Entry point - CLI argument parsing
├── flow.py                     # PocketFlow workflow (4 nodes connected)
├── requirements.txt            # Dependencies
├── README.md                   # User-facing documentation
├── LICENSE                     # MIT License
├── .gitignore                  # Git ignore patterns
├── .cursorrules               # PocketFlow framework documentation (62KB)
├── demo.ipynb                 # Google Colab demo notebook
│
├── docs/
│   └── design.md              # Architecture documentation
│
├── utils/
│   ├── __init__.py            # Empty init file
│   ├── call_llm.py            # LLM wrapper (Anthropic Vertex AI)
│   ├── youtube_processor.py   # Video info extraction
│   └── html_generator.py      # HTML template generation
│
├── assets/
│   ├── front.png              # Screenshot
│   └── youtube.png            # YouTube tutorial thumbnail
│
└── examples/                   # 18+ example HTML outputs
    └── *.html                 # Generated reports
```

---

## Core Components

### 1. Main Entry Point (`main.py`)

**Lines**: 60
**Purpose**: CLI interface and workflow orchestration

**Key Functions**:
- `main()`: Parse arguments, create flow, run processing

**Usage Pattern**:
```python
python main.py --url "https://www.youtube.com/watch?v=VIDEO_ID"
```

**Shared Memory Initialization**:
```python
shared = {
    "url": url  # Only URL is needed to start
}
```

**Output**: Creates `output.html` in project root

---

### 2. Workflow Definition (`flow.py`)

**Lines**: 326
**Purpose**: Define PocketFlow nodes and connect them

#### Node Architecture

```
ProcessYouTubeURL → ExtractTopicsAndQuestions → ProcessContent → GenerateHTML
```

#### Node Details

##### **ProcessYouTubeURL** (Regular Node)
- **Purpose**: Extract video metadata and transcript
- **Input** (prep): `shared["url"]`
- **Processing** (exec): Calls `get_video_info(url)`
- **Output** (post): `shared["video_info"]`
- **Retry**: max_retries=2, wait=10s

**Shared Memory After**:
```python
shared["video_info"] = {
    "title": str,
    "transcript": str,
    "thumbnail_url": str,
    "video_id": str
}
```

##### **ExtractTopicsAndQuestions** (Regular Node)
- **Purpose**: Identify topics and generate questions using LLM
- **Input** (prep): `shared["video_info"]["transcript"]`, `shared["video_info"]["title"]`
- **Processing** (exec):
  - Calls LLM with prompt to extract topics
  - Parses YAML response
  - Generates up to 5 topics with up to 3 questions each
- **Output** (post): `shared["topics"]`
- **Retry**: max_retries=2, wait=10s

**Shared Memory After**:
```python
shared["topics"] = [
    {
        "title": str,
        "questions": [
            {"original": str, "rephrased": "", "answer": ""},
            ...
        ]
    },
    ...
]
```

##### **ProcessContent** (BatchNode)
- **Purpose**: Process each topic in parallel (rephrase + generate answers)
- **Input** (prep): List of topics with transcript
- **Processing** (exec):
  - Batch processes each topic independently
  - Rephrases topic title
  - Rephrases questions
  - Generates ELI5 answers with HTML formatting
- **Output** (post): Updates `shared["topics"]` with rephrased content
- **Retry**: max_retries=2, wait=10s

**Shared Memory After**:
```python
shared["topics"] = [
    {
        "title": str,
        "rephrased_title": str,
        "questions": [
            {
                "original": str,
                "rephrased": str,
                "answer": str  # HTML-formatted ELI5 answer
            },
            ...
        ]
    },
    ...
]
```

##### **GenerateHTML** (Regular Node)
- **Purpose**: Create final HTML output
- **Input** (prep): `shared["video_info"]`, `shared["topics"]`
- **Processing** (exec): Calls `html_generator()`
- **Output** (post): Writes to `output.html`
- **Retry**: max_retries=2, wait=10s

---

### 3. Utility Modules

#### `utils/call_llm.py` (19 lines)

**Purpose**: Wrapper for LLM calls

**Key Function**:
```python
def call_llm(prompt: str) -> str:
    # Uses Anthropic Vertex AI
    # Model: claude-3-7-sonnet@20250219
    # Region: from ANTHROPIC_REGION env var (default: us-east5)
    # Project: from ANTHROPIC_PROJECT_ID env var (required)
```

**Environment Variables Required**:
- `ANTHROPIC_REGION` (optional, default: "us-east5")
- `ANTHROPIC_PROJECT_ID` (required)

**Testing**:
```bash
python utils/call_llm.py
```

#### `utils/youtube_processor.py` (46 lines)

**Purpose**: Extract YouTube video information

**Key Functions**:
```python
def extract_video_id(url: str) -> str:
    # Regex pattern: r'(?:v=|\/)([0-9A-Za-z_-]{11})'

def get_video_info(url: str) -> dict:
    # Returns: {title, transcript, thumbnail_url, video_id}
    # Or: {error: str}
```

**Dependencies**:
- `youtube_transcript_api`: Transcript extraction
- `beautifulsoup4`: HTML parsing for title
- `requests`: HTTP requests

**Testing**:
```bash
python utils/youtube_processor.py
```

#### `utils/html_generator.py` (133 lines)

**Purpose**: Generate HTML output from processed data

**Key Function**:
```python
def html_generator(title: str, thumbnail_url: str, sections: list) -> str:
    # sections = [
    #     {
    #         "title": str,
    #         "bullets": [(question, answer), ...]
    #     },
    #     ...
    # ]
```

**Styling**:
- Tailwind CSS (via CDN)
- Google Fonts: "Patrick Hand" (handwriting style)
- Responsive design
- Mobile-friendly

---

## Development Workflows

### Adding a New Node

1. **Define the Node Class** in `flow.py`:
   ```python
   class MyNewNode(Node):  # or BatchNode, AsyncNode
       def prep(self, shared):
           # Extract data from shared memory
           return data_for_exec

       def exec(self, data):
           # Process the data
           return result

       def post(self, shared, prep_res, exec_res):
           # Update shared memory
           shared["my_result"] = exec_res
           return "default"  # or other edge name
   ```

2. **Instantiate in `create_youtube_processor_flow()`**:
   ```python
   my_node = MyNewNode(max_retries=2, wait=10)
   ```

3. **Connect to Flow**:
   ```python
   existing_node >> my_node >> next_node
   ```

4. **Update Shared Memory Documentation** in this file

### Modifying LLM Prompts

**Location**: Inside `exec()` methods in `flow.py`

**Pattern**:
```python
prompt = f"""
You are [role]. Given [context], perform [task].

[Context data]

Format your response in YAML:

```yaml
field1: |
    value
field2:
  - item1
  - item2
```
"""

response = call_llm(prompt)
yaml_content = response.split("```yaml")[1].split("```")[0].strip()
parsed = yaml.safe_load(yaml_content)
```

**Best Practices**:
- Always specify output format (YAML preferred for structure)
- Include example format in prompt
- Use `|` for multiline strings in YAML
- Validate parsed output before using

### Adding LLM Provider Support

**Current**: Anthropic Vertex AI only

**To Add New Provider**:

1. **Update `utils/call_llm.py`**:
   ```python
   def call_llm(prompt: str, provider: str = "anthropic") -> str:
       if provider == "anthropic":
           # existing code
       elif provider == "openai":
           # new implementation
   ```

2. **Add Provider Detection**:
   - Use environment variable (e.g., `LLM_PROVIDER`)
   - Or add to configuration file

3. **Update Requirements**:
   - Add provider SDK to `requirements.txt`

4. **Document in README**:
   - Add setup instructions for new provider

### Running Tests

**Current State**: No automated tests exist

**To Add Tests**:

1. **Create `tests/` directory**:
   ```
   tests/
   ├── __init__.py
   ├── test_youtube_processor.py
   ├── test_html_generator.py
   └── test_flow.py
   ```

2. **Example Test** (`tests/test_youtube_processor.py`):
   ```python
   import pytest
   from utils.youtube_processor import extract_video_id

   def test_extract_video_id():
       url = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
       assert extract_video_id(url) == "dQw4w9WgXcQ"
   ```

3. **Run Tests**:
   ```bash
   pip install pytest
   pytest tests/
   ```

---

## Key Conventions

### Code Style

1. **Type Hints**: Use for function signatures
   ```python
   def my_function(param: str) -> dict:
   ```

2. **Docstrings**: Add for classes and major functions
   ```python
   def my_function(param):
       """Brief description of what this does"""
   ```

3. **Logging**: Use throughout for debugging
   ```python
   import logging
   logger = logging.getLogger(__name__)
   logger.info("Processing started")
   ```

4. **Error Handling**: Try/except with informative messages
   ```python
   try:
       result = risky_operation()
   except Exception as e:
       logger.error(f"Operation failed: {e}")
       return {"error": str(e)}
   ```

### PocketFlow Patterns

#### Node Types

1. **Regular Node**: Single input → single output
   ```python
   class MyNode(Node):
       def prep(self, shared): ...
       def exec(self, data): ...
       def post(self, shared, prep_res, exec_res): ...
   ```

2. **BatchNode**: Process list items in parallel
   ```python
   class MyBatchNode(BatchNode):
       def prep(self, shared):
           return [item1, item2, item3]  # List

       def exec(self, item):
           # Process single item
           return processed_item

       def post(self, shared, prep_res, exec_res_list):
           # exec_res_list contains results from all items
   ```

3. **AsyncNode**: For I/O-bound operations (not used in this project)

#### Connecting Nodes

```python
# Linear flow
node1 >> node2 >> node3

# Conditional flow
node1["success"] >> node2
node1["failure"] >> error_handler

# Create flow
flow = Flow(start=node1)
```

#### Shared Memory

- **Pattern**: Dictionary passed between nodes
- **Best Practice**: Update in `post()` method
- **Access**: Read in `prep()`, write in `post()`

### File Naming

- **Modules**: lowercase with underscores (`youtube_processor.py`)
- **Classes**: PascalCase (`ProcessYouTubeURL`)
- **Functions**: lowercase with underscores (`get_video_info`)
- **Constants**: UPPERCASE (`MAX_RETRIES`)

### Git Workflow

**Branch Pattern**: `claude/description-SESSION_ID`

**Current Branch**: `claude/document-repo-status-01RwQZBbQns9WcmFiGFHiNqG`

**Commit Messages**:
- Use imperative mood: "Add feature" not "Added feature"
- Be descriptive: "Add batch processing for topics" not "Update flow.py"

**Pushing**:
```bash
git add .
git commit -m "Descriptive message"
git push -u origin claude/document-repo-status-01RwQZBbQns9WcmFiGFHiNqG
```

---

## Common Tasks

### Task 1: Process a YouTube Video

```bash
python main.py --url "https://www.youtube.com/watch?v=VIDEO_ID"
```

**Output**: `output.html` in project root

### Task 2: Test LLM Connection

```bash
export ANTHROPIC_PROJECT_ID="your-project-id"
export ANTHROPIC_REGION="us-east5"
python utils/call_llm.py
```

### Task 3: Extract Video Info Only

```bash
python utils/youtube_processor.py
# Edit the test_url in the file first
```

### Task 4: Modify Number of Topics

**File**: `flow.py`
**Location**: `ExtractTopicsAndQuestions.exec()` method, line ~95

```python
# Change this line:
raw_topics = raw_topics[:5]  # Currently max 5 topics
# To:
raw_topics = raw_topics[:10]  # Max 10 topics
```

### Task 5: Change LLM Model

**File**: `utils/call_llm.py`
**Location**: Line 12

```python
# Change this line:
model="claude-3-7-sonnet@20250219"
# To:
model="claude-3-5-sonnet@20241022"  # Different version
```

### Task 6: Customize HTML Template

**File**: `utils/html_generator.py`
**Location**: `html_generator()` function

**Modify**:
- Colors: Search for `bg-` and `text-` classes
- Font: Change `font-['Patrick_Hand']` to another Google Font
- Layout: Modify Tailwind classes

---

## Troubleshooting

### Issue: "No YouTube URL provided"

**Cause**: URL not passed via `--url` argument
**Solution**: Either provide `--url` or enter when prompted

### Issue: "Error processing video: [transcript error]"

**Possible Causes**:
1. Video has no transcript/captions
2. Video is private or restricted
3. Invalid video ID

**Solution**: Try a different public video with captions enabled

### Issue: LLM API errors

**Possible Causes**:
1. `ANTHROPIC_PROJECT_ID` not set
2. `ANTHROPIC_REGION` incorrect
3. Insufficient permissions/quota

**Solution**:
```bash
# Check environment variables
echo $ANTHROPIC_PROJECT_ID
echo $ANTHROPIC_REGION

# Test LLM directly
python utils/call_llm.py
```

### Issue: YAML parsing errors

**Cause**: LLM returned malformed YAML
**Solution**:
- Check prompt formatting
- LLM sometimes wraps YAML in markdown code blocks
- Code already handles this: `response.split("```yaml")[1].split("```")[0]`

### Issue: Empty HTML output

**Possible Causes**:
1. No topics extracted
2. No questions generated
3. Processing failed silently

**Solution**: Check `youtube_processor.log` for errors

---

## Dependencies

### Python Packages (requirements.txt)

```
pocketflow>=0.0.1          # Core framework
anthropic>=0.5.0           # Claude API client
youtube-transcript-api>=0.6.0  # Transcript extraction
beautifulsoup4>=4.11.0     # HTML parsing
requests>=2.28.0           # HTTP requests
pyyaml>=6.0                # YAML parsing
openai>=1.0.0              # Listed but not used
```

### External Services

1. **Anthropic Vertex AI**: LLM processing
2. **YouTube**: Video metadata and transcripts
3. **Google Fonts CDN**: Patrick Hand font
4. **Tailwind CSS CDN**: Styling

---

## Architecture Decisions

### Why PocketFlow?

- Minimalist framework (100 lines)
- Clear node-based architecture
- Built-in retry logic
- Easy to understand and modify
- Perfect for tutorial purposes

### Why YAML for LLM Output?

- Structured format
- Better than JSON for multiline strings
- LLMs trained on YAML
- Easy to parse with `yaml.safe_load()`

### Why Batch Processing?

- Process multiple topics in parallel
- Reduces total processing time
- Each topic is independent
- Better resource utilization

### Why Anthropic Vertex AI?

- High-quality outputs
- Good at following instructions
- Structured output capability
- Project creator's choice

---

## Extension Points

### 1. Add Configuration File

Create `config.yaml`:
```yaml
llm:
  provider: anthropic
  model: claude-3-7-sonnet@20250219
  region: us-east5

processing:
  max_topics: 5
  questions_per_topic: 3

output:
  format: html
  template: default
```

Load in `main.py`:
```python
import yaml
with open("config.yaml") as f:
    config = yaml.safe_load(f)
```

### 2. Add Multiple Output Formats

**Files to Modify**:
- `flow.py`: Add new generator nodes
- `utils/`: Add `pdf_generator.py`, `markdown_generator.py`

**Pattern**:
```python
class GeneratePDF(Node):
    def exec(self, data):
        # Generate PDF from topics
        return pdf_bytes
```

### 3. Add Caching

**Location**: `ProcessYouTubeURL` node

**Implementation**:
```python
import hashlib
import json

def exec(self, url):
    # Check cache
    cache_key = hashlib.md5(url.encode()).hexdigest()
    cache_file = f".cache/{cache_key}.json"

    if os.path.exists(cache_file):
        with open(cache_file) as f:
            return json.load(f)

    # Process and cache
    result = get_video_info(url)
    os.makedirs(".cache", exist_ok=True)
    with open(cache_file, "w") as f:
        json.dump(result, f)

    return result
```

### 4. Add Progress Indicators

**Use**: `tqdm` library

```python
from tqdm import tqdm

# In BatchNode
def exec(self, item):
    with tqdm(total=len(items)) as pbar:
        for item in items:
            result = process(item)
            pbar.update(1)
```

---

## Performance Optimization

### Current Bottlenecks

1. **LLM Calls**: 30-60 seconds per video
2. **Transcript Extraction**: 1-2 seconds
3. **HTML Generation**: <1 second

### Optimization Opportunities

1. **Batch Processing**: Already implemented ✅
2. **Caching**: Not implemented ❌
3. **Streaming**: Not implemented ❌
4. **Parallel Videos**: Not supported ❌

### Recommended Optimizations

1. **Add Transcript Caching**:
   - Cache transcripts by video ID
   - Avoid re-downloading

2. **Implement LLM Streaming**:
   - Stream responses for better UX
   - Show progress in real-time

3. **Batch Multiple Videos**:
   - Process multiple URLs at once
   - Share transcript extraction overhead

---

## Security Considerations

### Current Security Posture

✅ **Good**:
- No SQL injection (no database)
- No XSS in HTML output (escaped by default)
- No arbitrary code execution
- Environment variables for credentials

⚠️ **Could Improve**:
- URL validation (only regex check)
- Rate limiting (none)
- Input sanitization (minimal)
- Error messages (could leak info)

### Recommendations

1. **Add URL Validation**:
   ```python
   from urllib.parse import urlparse

   def is_valid_youtube_url(url):
       parsed = urlparse(url)
       return parsed.netloc in ["www.youtube.com", "youtube.com", "youtu.be"]
   ```

2. **Add Rate Limiting**:
   ```python
   import time
   from functools import wraps

   def rate_limit(calls_per_minute):
       # Implementation
   ```

3. **Sanitize HTML Output**:
   - Already safe (no user input directly in HTML)
   - Questions/answers from LLM (trusted source)

---

## Related Resources

### Documentation

- **README.md**: User-facing setup and usage
- **docs/design.md**: Architecture and flow design
- **.cursorrules**: Complete PocketFlow documentation (62KB)
- **demo.ipynb**: Interactive Google Colab demo

### External Links

- [PocketFlow Framework](https://github.com/The-Pocket/PocketFlow)
- [PocketFlow Documentation](https://the-pocket.github.io/PocketFlow/)
- [YouTube Tutorial](https://youtu.be/wc9O-9mcObc)
- [Example Outputs](https://the-pocket.github.io/Tutorial-Youtube-Made-Simple/)

### Example Videos

See `examples/` directory for 18+ processed videos including:
- Tech interviews (Jensen Huang, Demis Hassabis)
- Political discussions
- Technical deep-dives

---

## Quick Reference

### File Locations

| Purpose | File Path |
|---------|-----------|
| Entry point | `main.py` |
| Workflow definition | `flow.py` |
| LLM calls | `utils/call_llm.py` |
| Video processing | `utils/youtube_processor.py` |
| HTML generation | `utils/html_generator.py` |
| Architecture docs | `docs/design.md` |
| Examples | `examples/*.html` |

### Environment Variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `ANTHROPIC_PROJECT_ID` | Yes | - | GCP project ID for Vertex AI |
| `ANTHROPIC_REGION` | No | `us-east5` | Vertex AI region |

### Command Reference

```bash
# Run application
python main.py --url "YOUTUBE_URL"

# Test LLM
python utils/call_llm.py

# Test YouTube processor
python utils/youtube_processor.py

# Install dependencies
pip install -r requirements.txt

# View logs
tail -f youtube_processor.log
```

---

## For AI Assistants

### When Modifying This Codebase

1. **Always Read First**: Use Read tool before Edit tool
2. **Preserve Structure**: Follow PocketFlow patterns
3. **Test Utilities**: Each utility file has `if __name__ == "__main__"` test
4. **Update Documentation**: Keep this file in sync with code changes
5. **Follow Conventions**: Match existing code style

### Common Modification Patterns

**Adding New Utility Function**:
1. Create in appropriate `utils/*.py` file
2. Add docstring
3. Add test in `if __name__ == "__main__"` block
4. Import in `flow.py` if needed

**Modifying Node Behavior**:
1. Read `flow.py` first
2. Locate node class
3. Modify `prep()`, `exec()`, or `post()` method
4. Update shared memory documentation in this file
5. Test full workflow

**Changing LLM Behavior**:
1. Modify prompt in node's `exec()` method
2. Test with sample video
3. Verify YAML parsing still works
4. Check HTML output quality

### Important Files to Know

1. **flow.py**: Core workflow logic (modify most often)
2. **utils/call_llm.py**: LLM interface (change provider here)
3. **utils/html_generator.py**: Output formatting (customize UI here)
4. **main.py**: Entry point (add CLI args here)

---

**End of CLAUDE.md**

This guide should provide everything needed to understand, modify, and extend this codebase effectively. For questions or updates, modify this file to keep it current with the codebase.
