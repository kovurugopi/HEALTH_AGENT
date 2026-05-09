# Health Food Agent 🥗🏃

A multi-agent AI health coach built with [Google ADK (Agent Development Kit)](https://google.github.io/adk-docs/) and powered by Gemini 2.5 Flash. It combines nutrition lookup, recipe suggestions, and step tracking into a single conversational assistant.

## What It Does

Ask natural questions about food, nutrition, recipes, or your daily activity — the system routes your query to the right specialist agent automatically.

**Examples:**
- "How many calories are in paneer?"
- "What can I cook with chicken?"
- "I walked 8000 steps today"
- "I have eggs and spinach, give me a recipe and calorie info"

## Architecture

```
┌─────────────────────────────────┐
│       Root Health Agent         │
│   (orchestrator / router)       │
└──────┬──────────┬──────────┬────┘
       │          │          │
┌──────▼──┐ ┌────▼─────┐ ┌──▼──────┐
│ Calorie │ │  Recipe  │ │  Step   │
│  Agent  │ │  Agent   │ │  Agent  │
└────┬────┘ └────┬─────┘ └────┬────┘
     │           │             │
     └───────────┼─────────────┘
                 │
        ┌────────▼────────┐
        │   MCP Server    │
        │ (Health-Service)│
        └─────────────────┘
```

### Sub-Agents

| Agent | Purpose | Data Source |
|-------|---------|-------------|
| **Calorie Agent** | Nutrition & calorie lookup | [Open Food Facts API](https://world.openfoodfacts.org/) |
| **Recipe Agent** | Meal ideas & cooking instructions | [TheMealDB API](https://www.themealdb.com/) |
| **Step Agent** | Daily step tracking (add/get/reset) | In-memory storage |

### MCP Server

A local [Model Context Protocol](https://modelcontextprotocol.io/) server (`mcp_health_server.py`) exposes three tools:
- `get_calories(food)` — fetches calorie data from Open Food Facts
- `get_recipe(ingredient, cuisine)` — fetches recipes from TheMealDB
- `manage_steps(action, value)` — tracks daily steps in memory

## Setup

### Prerequisites

- Python 3.10+
- A Google AI API key (for Gemini)

### Installation

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/health-food-agent.git
cd health-food-agent

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install google-adk requests mcp
```

### Configuration

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

> ⚠️ Never commit your `.env` file. It's already in `.gitignore`.

## Running

```bash
# Activate virtual environment
source venv/bin/activate

# Run with ADK
adk run health_food_agent
```

Or use the ADK web interface:

```bash
adk web
```

## Project Structure

```
health_food_agent/
├── agent.py                  # Root orchestrator agent
├── calorie_agent/
│   └── agent.py              # Nutrition/calorie specialist
├── recipe_agent/
│   └── agent.py              # Recipe/cooking specialist
├── step_agent/
│   └── agent.py              # Step tracking specialist
└── mcp_server/
    └── mcp_health_server.py  # MCP tool server (calories, recipes, steps)
```

## Tech Stack

- **Google ADK** — agent framework with multi-agent orchestration
- **Gemini 2.5 Flash** — LLM powering all agents
- **MCP (Model Context Protocol)** — tool communication layer
- **Open Food Facts API** — nutrition data
- **TheMealDB API** — recipe data

## License

MIT
