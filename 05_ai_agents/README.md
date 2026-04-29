# Course 5: Learn AI Agents

## 📚 Course Overview
**Duration:** 3 hours  
**Focus:** Build autonomous agents that can plan, decide, and take actions

### Key Concepts to Master
- [ ] Agent architecture and patterns
- [ ] Tool integration and definition
- [ ] Decision-making loops (ReAct pattern)
- [ ] Memory and context management
- [ ] Error handling and recovery

---

## 💡 Core Concept: Agent Loop

```
┌─────────────────────────────────────┐
│  1. Observe (Current State)         │
└────────────────┬────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│  2. Think (LLM Reasoning)           │
│     - Analyze situation              │
│     - Plan next action               │
└────────────────┬────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│  3. Act (Execute Tool/Action)       │
│     - Call APIs                      │
│     - Perform computations           │
└────────────────┬────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│  4. Observe (Result)                │
│     - Store in memory               │
│     - Loop or conclude               │
└─────────────────────────────────────┘
```

---

## 📝 Course Notes

### What I Learned:
```
Add your notes here as you progress through the course
```

---

## 💻 Project 1: Travel Agent

### Project Overview
Build an agent that can plan trips by booking flights, hotels, and activities.

### Agent Capabilities

```python
# Tools the agent can use:
AVAILABLE_TOOLS = {
    'search_flights': 'Find available flights',
    'book_flight': 'Book a flight',
    'search_hotels': 'Find available hotels', 
    'book_hotel': 'Book a hotel',
    'search_activities': 'Find activities and tours',
    'check_weather': 'Get weather forecast',
    'calculate_budget': 'Calculate trip costs'
}
```

### Implementation Stages

#### Stage 1: Tool Definitions
- [ ] Define flight search/booking tools
- [ ] Define hotel search/booking tools
- [ ] Define activity search tools
- [ ] Add weather and budget tools

```python
# Location: code/projects/travel_agent/stage1_tools.py
```

#### Stage 2: Tool Execution
- [ ] Implement mock/real tool executors
- [ ] Handle errors and edge cases
- [ ] Return structured results

```python
# Location: code/projects/travel_agent/stage2_execution.py
```

#### Stage 3: Agent Loop
- [ ] Create agent orchestration logic
- [ ] Implement reasoning with LLM
- [ ] Build decision-making logic
- [ ] Add memory management

```python
# Location: code/projects/travel_agent/stage3_agent_loop.py
```

#### Stage 4: Integration
- [ ] Create user-friendly interface
- [ ] Add conversation history
- [ ] Implement trip summarization

```python
# Location: code/projects/travel_agent/stage4_integration.py
```

### Example Conversation

```
User: "I want to go to Paris for 5 days next month. Budget: $5000"

Agent Thinking:
1. Search for flights from user's location to Paris
2. Search for hotels in Paris for 5 days
3. Get weather forecast for Paris
4. Search for activities and attractions
5. Calculate total budget
6. Present options

Agent Response:
"I found several options for your Paris trip! Here are my recommendations:

Flights: [Details]
Hotels: [Details]  
Activities: [Details]
Total Cost: $4,850

Would you like me to book any of these options?"
```

---

## 💻 Project 2: Personal Assistant

### Project Overview
Build an assistant that can manage schedules, set reminders, and help with tasks.

### Agent Capabilities

```python
AVAILABLE_TOOLS = {
    'get_calendar': 'View calendar events',
    'create_event': 'Schedule new events',
    'delete_event': 'Cancel events',
    'set_reminder': 'Create reminders',
    'search_email': 'Search emails',
    'draft_email': 'Draft email responses',
    'get_weather': 'Check weather',
    'set_timer': 'Set timers',
    'search_web': 'Quick web search'
}
```

### Implementation

```python
# Location: code/projects/personal_assistant/implementation.py
```

### Key Features
- [ ] Natural language understanding
- [ ] Multi-step task handling
- [ ] Context awareness
- [ ] Error recovery
- [ ] User preference learning

---

## 🧪 Experiments & Variations

### Experiment 1: Reasoning Styles
Test different agent patterns:
- [ ] ReAct (Reason + Act)
- [ ] Chain-of-Thought
- [ ] Self-Correction

### Experiment 2: Tool Selection
Compare approaches:
- [ ] Hardcoded tool selection
- [ ] LLM-based tool selection
- [ ] Probabilistic tool weighting

### Experiment 3: Memory Strategies
Try different memory approaches:
- [ ] Short-term only
- [ ] Long-term with summarization
- [ ] Semantic memory clustering

---

## 🔗 Resources & References

### Agent Frameworks
- [LangChain Agents](https://python.langchain.com/en/latest/modules/agents/)
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)
- [ReAct Pattern](https://react-lm.github.io/)

### Papers & Articles
- "ReAct: Synergizing Reasoning and Acting in Language Models"
- "Agent Simulation Environments"

---

## ✅ Progress Checklist

### Travel Agent
- [ ] Defined all tools
- [ ] Implemented tool execution
- [ ] Built agent loop
- [ ] Tested full workflow
- [ ] Added error handling

### Personal Assistant  
- [ ] Defined all tools
- [ ] Implemented tool execution
- [ ] Built agent loop
- [ ] Tested scheduling
- [ ] Added reminders

### General
- [ ] Ran Experiment 1 (Reasoning Styles)
- [ ] Ran Experiment 2 (Tool Selection)
- [ ] Ran Experiment 3 (Memory)
- [ ] Optimized agent performance
- [ ] Documented learnings

---

## 🎯 Key Takeaways

1. **Agents Are Loops:** Observe → Think → Act → Observe
2. **Tools Are Capabilities:** Well-defined tools make agents powerful
3. **Memory Matters:** What the agent remembers affects quality
4. **Iteration is Key:** Test, measure, improve

---

## 📊 Agent Metrics

- Success rate (tasks completed successfully)
- Token efficiency (cost per interaction)
- Response latency
- User satisfaction
- Error recovery rate

---

## 📌 Next Steps
- [ ] Move to Course 6: Model Context Protocol
- [ ] Combine agents with RAG systems
- [ ] Deploy agents as APIs
