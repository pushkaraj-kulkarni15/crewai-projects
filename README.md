# CrewAI Projects

Small projects I'm building to learn [CrewAI](https://docs.crewai.com).

## Projects

| Project | What it does |
|---|---|
| [researcher](researcher/) | Two agents that research a topic and write a markdown report |
| [debate](debate/) | Two agents argue for and against a topic, and a judge summarizes and scores the debate |

## Running a project

You need [uv](https://docs.astral.sh/uv/) and the CrewAI CLI (`uv tool install crewai`).

1. Go to the project folder, for example `cd researcher`.
2. Create a `.env` file with your own API key:

   ```
   GEMINI_API_KEY=your_key_here
   ```

3. Run `crewai run`.
