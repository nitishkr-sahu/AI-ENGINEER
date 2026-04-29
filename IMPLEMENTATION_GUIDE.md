# 🛠️ Implementation Guide - Best Practices & Code Structure

A comprehensive guide for implementing your AI Engineering projects effectively.

---

## 📂 Project Folder Structure Template

Use this structure for each of your projects:

```
project_name/
├── README.md                    # Project overview & instructions
├── requirements.txt             # Python dependencies
├── config.py                    # Configuration & constants
├── main.py                      # Entry point
│
├── src/                         # Source code
│   ├── __init__.py
│   ├── llm_handler.py          # LLM interactions
│   ├── data_processor.py        # Data processing
│   ├── embeddings.py            # Embedding logic
│   └── utils.py                 # Utility functions
│
├── data/                        # Data files
│   ├── input/                   # Input data
│   └── output/                  # Generated data
│
├── tests/                       # Unit tests
│   ├── __init__.py
│   ├── test_llm_handler.py
│   └── test_utils.py
│
└── notebooks/                   # Jupyter notebooks for exploration
    └── exploration.ipynb
```

---

## 🐍 Python Project Template

### Step 1: Create Project Folder

```bash
cd "01_intro_to_ai_engineering/code/projects"
mkdir my_chatbot
cd my_chatbot
```

### Step 2: Create main.py

```python
"""
My Chatbot - AI Engineering Course Project
==========================================
A simple chatbot that maintains conversation history.

Author: [Your Name]
Date: 2024
Course: Intro to AI Engineering
"""

import os
import sys
from dotenv import load_dotenv
from src.chatbot import Chatbot

# Load environment variables
load_dotenv()


def main():
    """Main entry point for the chatbot."""
    
    print("=" * 60)
    print("🤖 Welcome to My AI Chatbot")
    print("=" * 60)
    print("Type 'exit' to quit\n")
    
    try:
        # Initialize chatbot
        chatbot = Chatbot(
            model="gpt-4",
            max_tokens=1024,
            temperature=0.7
        )
        
        # Conversation loop
        while True:
            user_input = input("\nYou: ").strip()
            
            if user_input.lower() == 'exit':
                print("\n👋 Goodbye!")
                break
            
            if not user_input:
                print("Please enter a message.")
                continue
            
            # Get response
            response = chatbot.get_response(user_input)
            print(f"\n🤖 Bot: {response}")
            
    except KeyboardInterrupt:
        print("\n\nChatbot interrupted.")
    except Exception as e:
        print(f"❌ Error: {str(e)}")
        sys.exit(1)


if __name__ == "__main__":
    main()
```

### Step 3: Create src/chatbot.py

```python
"""
Chatbot Module
==============
Handles conversational AI logic.
"""

from typing import List, Dict
from openai import OpenAI


class Chatbot:
    """A simple AI chatbot using OpenAI's API."""
    
    def __init__(self, model: str = "gpt-4", max_tokens: int = 1024, 
                 temperature: float = 0.7):
        """
        Initialize the chatbot.
        
        Args:
            model: Model name (e.g., 'gpt-4', 'gpt-3.5-turbo')
            max_tokens: Maximum response length
            temperature: Creativity level (0-2)
        """
        self.client = OpenAI()
        self.model = model
        self.max_tokens = max_tokens
        self.temperature = temperature
        self.conversation_history: List[Dict[str, str]] = []
        
        # System prompt
        self.system_prompt = """You are a helpful AI assistant. 
        Provide clear, concise answers. Be friendly and engaging."""
    
    def get_response(self, user_message: str) -> str:
        """
        Get a response from the chatbot.
        
        Args:
            user_message: User's input message
            
        Returns:
            Chatbot's response
        """
        # Add user message to history
        self.conversation_history.append({
            "role": "user",
            "content": user_message
        })
        
        try:
            # Call OpenAI API
            response = self.client.messages.create(
                model=self.model,
                max_tokens=self.max_tokens,
                temperature=self.temperature,
                system=self.system_prompt,
                messages=self.conversation_history
            )
            
            # Extract response
            assistant_message = response.content[0].text
            
            # Add to history
            self.conversation_history.append({
                "role": "assistant",
                "content": assistant_message
            })
            
            return assistant_message
            
        except Exception as e:
            error_msg = f"Error calling API: {str(e)}"
            print(f"❌ {error_msg}")
            raise
    
    def clear_history(self):
        """Clear conversation history."""
        self.conversation_history = []
    
    def set_system_prompt(self, prompt: str):
        """Update the system prompt."""
        self.system_prompt = prompt
```

### Step 4: Create tests/test_chatbot.py

```python
"""
Tests for Chatbot Module
========================
Unit tests to verify chatbot functionality.
"""

import pytest
from src.chatbot import Chatbot


class TestChatbot:
    """Test cases for the Chatbot class."""
    
    @pytest.fixture
    def chatbot(self):
        """Create a chatbot instance for testing."""
        return Chatbot(model="gpt-4", max_tokens=100)
    
    def test_initialization(self, chatbot):
        """Test chatbot initialization."""
        assert chatbot.model == "gpt-4"
        assert chatbot.max_tokens == 100
        assert len(chatbot.conversation_history) == 0
    
    def test_clear_history(self, chatbot):
        """Test clearing conversation history."""
        chatbot.conversation_history = [{"role": "user", "content": "Hi"}]
        chatbot.clear_history()
        assert len(chatbot.conversation_history) == 0
    
    def test_set_system_prompt(self, chatbot):
        """Test updating system prompt."""
        new_prompt = "You are an expert Python developer."
        chatbot.set_system_prompt(new_prompt)
        assert chatbot.system_prompt == new_prompt


if __name__ == "__main__":
    pytest.main([__file__, "-v"])
```

### Step 5: Create requirements.txt

```
openai>=1.0.0
python-dotenv>=1.0.0
pytest>=7.4.0
```

### Step 6: Create README.md

```markdown
# My Chatbot

A simple AI chatbot built with OpenAI's API during the 
Coursera AI Engineering Specialization.

## Setup

1. Install dependencies:
   \`\`\`bash
   pip install -r requirements.txt
   \`\`\`

2. Set up environment variables in `.env`:
   \`\`\`
   OPENAI_API_KEY=sk-...
   \`\`\`

3. Run the chatbot:
   \`\`\`bash
   python main.py
   \`\`\`

## Features

- ✅ Maintains conversation history
- ✅ Configurable model and parameters
- ✅ Error handling
- ✅ Clean CLI interface

## Project Structure

See template above

## What I Learned

- OpenAI API integration
- Conversation management
- Error handling in Python
- Project structure best practices
```

---

## 🎯 Best Practices for Implementation

### 1. Error Handling

```python
# ✅ GOOD
try:
    response = client.messages.create(...)
    return response.content[0].text
except ValueError as e:
    logging.error(f"Invalid input: {e}")
    return "I couldn't process that request."
except Exception as e:
    logging.error(f"Unexpected error: {e}")
    raise

# ❌ BAD
response = client.messages.create(...)  # No error handling
return response.content[0].text
```

### 2. Configuration Management

```python
# ✅ GOOD - Use config.py
CONFIG = {
    "MODEL": "gpt-4",
    "MAX_TOKENS": 1024,
    "TEMPERATURE": 0.7,
    "TIMEOUT": 30
}

# ❌ BAD - Hard-coded values
MODEL = "gpt-4"  # Scattered throughout code
```

### 3. API Key Management

```python
# ✅ GOOD
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")

# ❌ BAD
api_key = "sk-..."  # Hard-coded!
```

### 4. Logging

```python
# ✅ GOOD
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info("Starting chatbot")
logger.error("API error occurred")

# ❌ BAD
print("Starting chatbot")  # No structured logging
```

### 5. Documentation

```python
# ✅ GOOD
def process_text(text: str, max_length: int = 1000) -> str:
    """
    Process and clean text input.
    
    Args:
        text: Raw input text
        max_length: Maximum character length
        
    Returns:
        Processed text
        
    Raises:
        ValueError: If text is empty
    """
    if not text:
        raise ValueError("Text cannot be empty")
    return text[:max_length].strip()

# ❌ BAD
def process_text(text, max_length=1000):
    return text[:max_length]  # No documentation
```

### 6. Testing

```python
# ✅ GOOD - Write tests
import pytest

def test_api_response():
    response = get_response("Hello")
    assert response is not None
    assert isinstance(response, str)

# ❌ BAD - No tests
# Just run once manually and hope it works
```

---

## 📊 Token Usage Tracking

Track token usage to manage costs:

```python
class TokenTracker:
    """Track token usage across API calls."""
    
    def __init__(self):
        self.input_tokens = 0
        self.output_tokens = 0
    
    def log_usage(self, input_count: int, output_count: int):
        """Record token usage."""
        self.input_tokens += input_count
        self.output_tokens += output_count
    
    def get_cost(self, input_price: float = 0.003, 
                 output_price: float = 0.006) -> float:
        """Calculate approximate cost."""
        return (self.input_tokens * input_price / 1000 + 
                self.output_tokens * output_price / 1000)
    
    def print_summary(self):
        """Print usage summary."""
        print(f"\n📊 Token Usage Summary:")
        print(f"   Input tokens: {self.input_tokens}")
        print(f"   Output tokens: {self.output_tokens}")
        print(f"   Total: {self.input_tokens + self.output_tokens}")
        print(f"   Estimated cost: ${self.get_cost():.4f}")
```

---

## 🚀 Performance Optimization

### 1. Batch Processing

```python
# ✅ GOOD - Process multiple items efficiently
def batch_embed(texts: List[str], batch_size: int = 10):
    """Generate embeddings in batches."""
    embeddings = []
    for i in range(0, len(texts), batch_size):
        batch = texts[i:i + batch_size]
        batch_embeddings = client.embeddings.create(
            model="text-embedding-3-small",
            input=batch
        )
        embeddings.extend([e.embedding for e in batch_embeddings.data])
    return embeddings
```

### 2. Caching

```python
# ✅ GOOD - Cache responses
from functools import lru_cache

@lru_cache(maxsize=100)
def get_cached_response(query: str) -> str:
    """Get response with caching."""
    return client.messages.create(
        model="gpt-4",
        messages=[{"role": "user", "content": query}]
    ).content[0].text
```

### 3. Parallel Processing

```python
# ✅ GOOD - Use threading for I/O
from concurrent.futures import ThreadPoolExecutor

def process_multiple(texts: List[str]) -> List[str]:
    """Process multiple texts in parallel."""
    with ThreadPoolExecutor(max_workers=5) as executor:
        results = list(executor.map(process_single, texts))
    return results
```

---

## 📋 Code Review Checklist

Before submitting a project, check:

- [ ] Code follows PEP 8 style guide
- [ ] All functions have docstrings
- [ ] Error handling is comprehensive
- [ ] API keys are in .env, not hardcoded
- [ ] Logging is implemented
- [ ] Tests are written and passing
- [ ] README is clear and complete
- [ ] No hardcoded values or paths
- [ ] Comments explain "why", not "what"
- [ ] Code is DRY (Don't Repeat Yourself)

---

## 🐛 Debugging Tips

### 1. Enable Debug Logging

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

### 2. Use Breakpoints (Python)

```python
# In VS Code, set breakpoint and debug
import pdb
pdb.set_trace()  # Execution pauses here
```

### 3. Print API Responses

```python
import json

response = client.messages.create(...)
print(json.dumps(response.model_dump(), indent=2))
```

### 4. Test Small Parts First

```python
# Test each component independently
chatbot = Chatbot()
response = chatbot.get_response("Hello")
print(response)  # Verify output
```

---

## 📦 Version Control with Git

### Basic Git Workflow for Projects

```bash
# Initialize git (once)
cd my_project
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: basic chatbot structure"

# After making changes
git add .
git commit -m "Feature: Add conversation history"

# View history
git log --oneline
```

### Good Commit Messages

```
✅ GOOD:
- Add error handling for API timeouts
- Fix token calculation bug
- Refactor embeddings generation
- Update README with setup instructions

❌ BAD:
- "fixed stuff"
- "updates"
- "test"
- "working version"
```

---

## 🎓 Learning from Others

### Study Patterns

```python
# Look at LangChain's approach to chain building
# Look at OpenAI SDK's error handling
# Adapt patterns to your code

# Example: From LangChain
class Chain:
    def run(self, **inputs):
        return self.invoke(inputs)
    
    def invoke(self, inputs):
        raise NotImplementedError()
```

---

## 🎯 Remember

1. **Start Simple** - Get something working first
2. **Add Features Gradually** - Build incrementally
3. **Test Often** - Catch bugs early
4. **Document Well** - Future you will thank present you
5. **Get Feedback** - Share your code with others
6. **Refactor** - Clean up as you learn
7. **Have Fun** - This is about learning and building!

---

**Happy coding! 🚀**

