# AI NourishBot – Smart Nutritional Assistant

AI NourishBot is an AI-powered nutrition assistant that analyzes food images to identify ingredients, estimate calories, and provide nutritional insights. It can also filter ingredients based on dietary preferences and suggest recipes using the available ingredients.

Built with **CrewAI and OpenAI**, the project uses specialized AI agents to handle different nutrition-related tasks.

## Features

- **Ingredient Detection:** Identifies ingredients from uploaded food images using a vision model.
- **Dietary Filtering:** Filters ingredients based on preferences such as vegan and gluten-free.
- **Calorie Estimation:** Estimates the calories in a meal.
- **Nutritional Analysis:** Provides insights into protein, carbohydrates, fats, vitamins, and minerals.
- **Health Evaluation:** Gives an overview of the meal's nutritional value.
- **Recipe Suggestions:** Recommends recipes based on available ingredients and dietary preferences.

## How It Works

The application uses CrewAI to coordinate specialized agents across two workflows:

**1. Recipe Workflow**
- Detects ingredients from a food image.
- Filters them according to dietary restrictions.
- Suggests recipes using the remaining ingredients.

**2. Food Analysis Workflow**
- Analyzes the uploaded food image.
- Estimates calories and nutritional values.
- Provides an overall health evaluation.

## Tech Stack

- **Python** – Core application logic
- **CrewAI** – Agent orchestration
- **OpenAI** – Vision and language model capabilities
- **LangChain** – Model integration and tools
- **Gradio** – User interface

## Installation

### Prerequisites

- Python 3.8+
- Git
- OpenAI API key

### Setup

1. Clone the repository:

```bash
git clone https://github.com/sourav664/Smart-Nutritional-Assistant.git
cd Smart-Nutritional-Assistant
```

2. Create and activate a virtual environment:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
```

## Usage

### Launch the application

If you're using the Gradio interface:

```bash
python app.py
```

### Run from the command line

**Recipe suggestions:**

```bash
python main.py food.jpg vegan recipe
```

**Food analysis:**

```bash
python main.py food.jpg analysis
```

## Project Structure

```text
Smart-Nutritional-Assistant/
│
├── config/
│   ├── agents.yaml
│   └── tasks.yaml
│
├── src/
│   ├── crew.py
│   ├── tools.py
│   └── main.py
│
├── app.py
├── requirements.txt
├── .env
└── README.md
```

## Future Improvements

- Improve portion-size detection and calorie estimation.
- Add support for more dietary preferences.
- Improve nutritional estimates using verified food databases.
- Add personalized meal recommendations.

## Contributing

Suggestions, bug reports, and contributions are welcome. Feel free to open an issue or submit a pull request.