# 🚀 Quick Start Guide - AI Engineering Specialization

## Welcome! 👋

This guide will help you get started with your AI Engineering journey in 10 minutes.

---

## ✅ Pre-requisites Check

Before starting, make sure you have:

- [ ] **Python 3.10+** - Check: `python --version`
- [ ] **Node.js/npm** - Check: `node --version` and `npm --version`
- [ ] **Git** - Check: `git --version`
- [ ] **VS Code** - Installed and ready
- [ ] **OpenAI API Key** - From https://platform.openai.com/api-keys
- [ ] **Text Editor/IDE** - VS Code recommended

---

## 📦 Initial Setup

### 1. Create Virtual Environment (Python)

```bash
# Navigate to the AI ENGINEER folder
cd "AI ENGINEER"

# Create virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 2. Install Essential Python Packages

```bash
pip install --upgrade pip

# Core AI/ML packages
pip install openai langchain python-dotenv

# Data processing
pip install pandas numpy jupyter

# Additional utilities
pip install requests colorama
```

### 3. Set Up Environment Variables

Create a `.env` file in the `AI ENGINEER` folder:

```env
# .env file (NEVER commit this to git!)
OPENAI_API_KEY=sk-your-key-here
ENVIRONMENT=development
LOG_LEVEL=INFO
```

### 4. Create Project Structure

```bash
# Navigate to Course 1
cd 01_intro_to_ai_engineering

# Create subdirectories
mkdir code
cd code
mkdir examples exercises projects
```

---

## 🎯 Your First Project (Next 30 Minutes)

### Project: Your First LLM API Call

**File Location:** `01_intro_to_ai_engineering/code/examples/01_first_api_call.py`

```python
"""
Your First LLM API Call
========================
This script demonstrates how to make your first OpenAI API call.
"""

import os
from openai import OpenAI
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Initialize OpenAI client
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

def main():
    """Make a simple API call to OpenAI."""
    
    print("=" * 50)
    print("Your First LLM API Call")
    print("=" * 50)
    
    try:
        # Create a simple message
        message = client.messages.create(
            model="gpt-4",
            max_tokens=1024,
            messages=[
                {
                    "role": "user",
                    "content": "Explain AI Engineering in 2-3 sentences."
                }
            ]
        )
        
        # Extract and print response
        response_text = message.content[0].text
        print("\n✅ Response from GPT-4:")
        print("-" * 50)
        print(response_text)
        print("-" * 50)
        
        # Show token usage
        print(f"\n📊 Token Usage:")
        print(f"   Input tokens: {message.usage.input_tokens}")
        print(f"   Output tokens: {message.usage.output_tokens}")
        print(f"   Total: {message.usage.input_tokens + message.usage.output_tokens}")
        
    except Exception as e:
        print(f"❌ Error: {str(e)}")
        print("\nTroubleshooting tips:")
        print("1. Check if OPENAI_API_KEY is set correctly")
        print("2. Verify your API key has available credits")
        print("3. Check your internet connection")

if __name__ == "__main__":
    main()
```

### Running Your First Script

```bash
# Make sure you're in the right directory
cd "path/to/01_intro_to_ai_engineering/code/examples"

# Run the script
python 01_first_api_call.py
```

**Expected Output:**
```
==================================================
Your First LLM API Call
==================================================

✅ Response from GPT-4:
--------------------------------------------------
AI Engineering is the practice of building applications 
that leverage artificial intelligence and machine learning 
models, particularly large language models, to create 
intelligent, scalable solutions.
--------------------------------------------------

📊 Token Usage:
   Input tokens: 21
   Output tokens: 35
   Total: 56
```

---

## 🏗️ Folder Structure You'll Create

```
AI ENGINEER/
├── COURSERA_LEARNING_ROADMAP.md         (Main guide)
├── QUICK_START.md                        (You are here!)
├── .env                                  (API keys - never commit)
├── requirements.txt                      (Python dependencies)
├── venv/                                 (Virtual environment)
│
├── 01_intro_to_ai_engineering/
│   ├── README.md                        (Course guide)
│   ├── notes.md                         (Your notes)
│   └── code/
│       ├── examples/                    (Instructor code)
│       ├── exercises/                   (Your practice)
│       └── projects/                    (Your projects)
│
├── 02_deploy_with_cloudflare/
│   ├── README.md
│   └── ...
│
└── ... (Courses 3-9)
```

---

## 📚 Your Learning Path

### Week 1: Foundation
- [ ] **Day 1:** Setup environment + First API call
- [ ] **Day 2:** Explore prompt engineering
- [ ] **Day 3:** Build simple chatbot

### Week 2: Deployment
- [ ] **Day 4:** Learn Cloudflare basics
- [ ] **Day 5:** Deploy first app

### Week 3: Advanced Capabilities
- [ ] **Day 6:** RAG fundamentals
- [ ] **Day 7:** Build knowledge base

### Week 4: Agents & Orchestration
- [ ] **Day 8:** AI agents basics
- [ ] **Day 9:** Build travel agent

### Week 5-6: Advanced Topics
- [ ] **Day 10:** Multimodal AI (Dall-E, Vision)
- [ ] **Day 11:** Assistant API
- [ ] **Day 12:** LangChain mastery

### Week 7: Capstone
- [ ] **Days 13+:** Build and deploy capstone project

---

## 💡 Pro Tips for Success

### 1. **Code Along**
Don't just watch videos. Write code as you learn. Modify examples.

### 2. **Document Everything**
- Write comments in your code
- Keep notes in `notes.md` files
- Record what you learn

### 3. **Experiment Frequently**
- Try different prompts
- Test edge cases
- Break things on purpose to understand them

### 4. **Use Git**
```bash
# Initialize git in your course folder
git init

# Make commits after each project
git add .
git commit -m "Course 1: Built chatbot project"
```

### 5. **Save API Keys Safely**
```python
# ✅ GOOD: Use environment variables
from dotenv import load_dotenv
api_key = os.getenv("OPENAI_API_KEY")

# ❌ BAD: Hard-coded in code
api_key = "sk-..."  # NEVER DO THIS!
```

### 6. **Monitor Your Costs**
- Start with `gpt-3.5-turbo` (cheaper)
- Track token usage
- Set up billing alerts on OpenAI dashboard

---

## 🔗 Essential Links

| Resource | URL |
|----------|-----|
| OpenAI API | https://platform.openai.com/ |
| LangChain Docs | https://python.langchain.com/ |
| Pinecone (Vector DB) | https://www.pinecone.io/ |
| Hugging Face | https://huggingface.co/ |
| Coursera Course | https://www.coursera.org/programs/muj-online-mca-batch-7-n6rcp/specializations/ai-engineering |

---

## ❓ Common Issues & Solutions

### Issue: "ModuleNotFoundError: No module named 'openai'"
**Solution:**
```bash
pip install --upgrade openai
```

### Issue: "OpenAI API key not found"
**Solution:**
1. Create `.env` file in your project
2. Add: `OPENAI_API_KEY=sk-...`
3. Make sure to call `load_dotenv()` in your script

### Issue: "Invalid API key"
**Solution:**
1. Check your key format (should start with `sk-`)
2. Verify you copied it correctly (no spaces!)
3. Generate a new key if needed

### Issue: "Rate limit exceeded"
**Solution:**
- Wait a few minutes before retrying
- Check your API usage at https://platform.openai.com/account/billing/overview
- Consider upgrading your plan

---

## 🎓 Next Steps

1. **Right Now:** Run the first API call script above
2. **Next:** Create your chatbot (Project 2 in Course 1)
3. **Then:** Move through courses sequentially
4. **Eventually:** Build your capstone project combining multiple technologies

---

## 📞 Getting Help

### When You Get Stuck:
1. **Read the error message carefully** - It usually tells you what's wrong
2. **Check course notes** in each README.md
3. **Google the error** - Most errors have solutions online
4. **Review LangChain/OpenAI docs** - Official docs are very helpful
5. **Try a simpler version** - Break the problem down

---

## 🎉 Celebrate Your Progress!

Every step forward is progress. You're building the skills to create amazing AI applications.

**Now, let's build something great! 🚀**

---

**Questions?** Check the README.md files in each course folder for course-specific guidance.
