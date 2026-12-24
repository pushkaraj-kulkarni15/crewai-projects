# CrewAI Projects

Small projects I'm building to learn [CrewAI](https://docs.crewai.com).

## Projects

| Project | What it does | API keys |
|---|---|---|
| [researcher](researcher/) | Two agents that research a topic and write a markdown report | `GEMINI_API_KEY` |
| [debate](debate/) | Two agents argue for and against a topic, and a judge summarizes and scores the debate | `GEMINI_API_KEY` |
| [financial_researcher](financial_researcher/) | A researcher with web search gathers a company's financials, and an analyst writes a report with a recommendation | `OPENAI_API_KEY`, `SERPER_API_KEY` |

## Running a project

You need [uv](https://docs.astral.sh/uv/) and the CrewAI CLI (`uv tool install crewai`).

1. Go to the project folder, for example `cd researcher`.
2. Create a `.env` file with the API keys listed for that project in the table above, for example:

   ```
   GEMINI_API_KEY=your_key_here
   ```

3. Run `crewai run`.
