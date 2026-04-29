# Course 3: Open-source AI Models

## 📚 Course Overview
**Duration:** 1 hour  
**Focus:** Work with open-source LLMs and understand their advantages

### Key Concepts to Master
- [ ] Popular open-source models (Llama, Mistral, etc.)
- [ ] Model comparison and selection
- [ ] Local vs cloud deployment
- [ ] Quantization and optimization
- [ ] Hugging Face ecosystem

---

## 📊 Model Comparison

| Model | Size | License | Strengths | Use Cases |
|-------|------|---------|-----------|-----------|
| Llama 2 | 7B-70B | Community | Strong reasoning | General purpose |
| Mistral 7B | 7B | Apache 2.0 | Fast, efficient | Real-time apps |
| Zephyr | 7B | MIT | Conversation | Chatbots |
| CodeLlama | 7B-34B | Community | Code generation | Programming |
| GPT2 | 1.5B | MIT | Small, fast | Education |

---

## 📝 Course Notes

### What I Learned:
```
Add your notes here as you progress through the course
```

---

## 💻 Implementation Projects

### Project 1: Local Model Inference

**Objective:** Download and run an open-source model locally

```python
# Location: code/projects/local_inference/
# Tools: Ollama, Hugging Face Transformers, LLaMA.cpp

# Example: Using Ollama
# ollama pull mistral
# ollama run mistral "Tell me about AI"
```

**Steps:**
- [ ] Install model framework (Ollama, LLaMA.cpp, etc.)
- [ ] Download a model
- [ ] Run inference
- [ ] Measure performance (speed, memory)

### Project 2: Model Comparison

**Objective:** Compare different models on the same tasks

**Comparison Metrics:**
- [ ] Response quality
- [ ] Speed (tokens/sec)
- [ ] Memory usage
- [ ] Cost (if cloud-hosted)

```python
# Location: code/projects/model_comparison/benchmark.py
```

### Project 3: Fine-tuning (Optional)

**Objective:** Adapt an open-source model to your domain

```python
# Location: code/projects/fine_tuning/
```

**Steps:**
- [ ] Prepare training data
- [ ] Set up training pipeline
- [ ] Fine-tune the model
- [ ] Evaluate and compare

---

## 🛠️ Tools & Frameworks

### Inference Engines
- **Ollama** - Easiest for local models
- **LLaMA.cpp** - Fast CPU inference
- **vLLM** - Production inference
- **GPT4All** - User-friendly interface
- **Hugging Face Transformers** - Most flexible

### Model Sources
- [Hugging Face Model Hub](https://huggingface.co/models)
- [Ollama Library](https://ollama.ai/library)
- [TheBloke Models](https://huggingface.co/TheBloke)

---

## ✅ Progress Checklist

- [ ] Watched all course videos
- [ ] Installed a model framework
- [ ] Completed Project 1 (Local Inference)
- [ ] Completed Project 2 (Model Comparison)
- [ ] Completed Project 3 (Fine-tuning - optional)
- [ ] Documented findings

---

## 🎯 Key Takeaways

1. **Open-source Models:** Freely available, great for learning
2. **Privacy:** Models can run locally, no data sent to cloud
3. **Customization:** Can be fine-tuned for specific tasks
4. **Trade-offs:** Size vs quality vs speed

---

## 📊 Performance Considerations

- Model size vs hardware requirements
- Quantization impact on quality
- Batch processing efficiency
- Cost comparison (local vs cloud)

---

## 📌 Next Steps
- [ ] Move to Course 4: RAG & Embeddings
- [ ] Integrate open-source models with your applications
- [ ] Explore fine-tuning for your domain
