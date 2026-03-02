# 🐦 Bird Feeding Auto Monitor (Waste-Aware, Weather-Aware)

An automated Python-based feeding scheduler that:

- Schedules 4 feeding times per day
- Automatically assumes dry weather and zero leftovers
- Only prompts user when:
  - Weather is not dry
  - Previous leftovers were high (>= 20g)
- Prevents food waste using leftover-aware logic
- Supports OpenWeatherMap API for rain detection
- Logs all sessions to CSV
- Maintains lightweight state between sessions

---

## Why This Project Matters

This project demonstrates:

- Event scheduling logic
- Conditional user interaction design
- Stateful system architecture
- Rule-based decision engine
- Waste minimization logic
- External API integration
- Structured logging system
- Operational monitoring concepts

Conceptually similar to:
- Risk monitoring systems
- Liquidity event triggers
- Control frameworks
- Alert-based automation systems

---

## Configuration

Edit in the script:

```python
BASE_GRAMS_PER_SESSION = 30
LEFTOVER_PROMPT_THRESHOLD = 20
WEATHER_MODE = "openweathermap"