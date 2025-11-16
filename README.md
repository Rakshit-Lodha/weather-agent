# Personal Assistant Agent

An autonomous AI agent with real-time weather data, math operations

## Features

### Real APIs
- **OpenWeatherMap Integration**: Live weather data for any city worldwide
- **Geocoding**: City name → coordinates → weather data
- **Temperature Conversion**: Automatic Kelvin to Celsius

### 4 Intelligent Tools
1. **multiply(a, b)**: Multiply two numbers
2. **add(a, b)**: Add two numbers
3. **weather(city)**: Get real-time temperature
4. **search(query)**: Web search (mock)

### Agent Capabilities
- **Autonomous Tool Selection**: Agent decides which tool(s) to use
- **Multi-Step Reasoning**: Chains multiple tools automatically
- **Real-Time Data**: Live weather from OpenWeatherMap API
- **Conversation Memory**: Remembers context across messages

## Example Usage

**Simple Query:**
```
You: What's the temperature in Mumbai?
Assistant: Mumbai temperature is 32.4 degrees Celsius
```

**Complex Multi-Tool:**
```
You: Tell me the temperature of Jodhpur, multiply it by 2, and add 50
Assistant: The current temperature in Jodhpur is 23.12 degrees Celsius.
If we multiply by 2, we get 46. Adding 50 gives us 98.
```

**The agent:**
1. Called real weather API for Jodhpur
2. Got live temperature: 23.12°C
3. Multiplied: 23.12 × 2 = 46.24
4. Added: 46.24 + 50 = 96.24
5. Explained the complete process

## Technical Stack

**AI Framework:**
- LangChain Agents
- LangGraph Memory
- OpenAI GPT-3.5-turbo

**APIs:**
- OpenWeatherMap Geocoding API
- OpenWeatherMap Weather API

**Features:**
- Two-step API integration (city → coordinates → weather)
- Kelvin to Celsius conversion
- JSON parsing and error handling
- Environment variable management

## Architecture
```
User Query
    ↓
Agent Analysis (GPT-3.5-turbo)
    ↓
Tool Selection (autonomous)
    ↓
[Weather Tool]
  ├─ Geocoding API (city → lat/lon)
  └─ Weather API (lat/lon → temp)
    ↓
[Math Tools]
  ├─ multiply(temp, 2)
  └─ add(result, 50)
    ↓
Response Formation
    ↓
User
```
1. **No Manual Routing**: Agent autonomously selects tools
2. **Real-Time Data**: Live API integration, not mock data
3. **Multi-Step Chaining**: Combines weather + math seamlessly
4. **Production-Ready**: Proper error handling, env vars, data conversion
