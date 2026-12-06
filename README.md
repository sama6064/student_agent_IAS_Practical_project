# Student Support Agent

AIM414 - Autonomous Intelligent Systems - practical project.

An LLM agent built with LangChain, in one notebook: `student_agent.ipynb`.

It can:
- answer questions about university regulations from a knowledge base (RAG), and show the source
- read a student record and calculate a GPA
- check free appointment slots and book one, after the student confirms

All university data in this project is invented.

## How it works

1. The question enters the agent and its memory (goal).
2. The model decides what to do (reason).
3. The model picks a tool and the agent runs it (act). Booking asks for confirmation first.
4. The result goes back to the model (observe).
5. This repeats until no tool is needed, or after 6 steps.
6. The final answer comes back with the sources.

## Tools

| Tool | What it does |
|---|---|
| `search_regulations` | RAG: top 4 chunks with their source |
| `get_student_record` | Reads a student record |
| `calculate_gpa` | Weighted GPA on the 4.0 scale |
| `list_available_slots` | Free times for a department and date |
| `book_appointment` | Saves a booking, after the student confirms |

## RAG settings

12 documents in `data/knowledge_base/`, chunk size 600, overlap 100, `gemini-embedding-001`, Chroma, top k = 4.

## Run

Open `student_agent.ipynb` in Jupyter or Google Colab and run the cells from top to bottom. The notebook asks for a Google AI Studio API key (it is not saved anywhere). If the `data` folder is missing, the notebook downloads it from this repository.

Example questions:
- What happens if I miss more than 25 percent of the lectures?
- I am S1002, can I register 15 credit hours?
- Book me an appointment with academic advising next Sunday. My ID is S1001.

## Files

```
student_agent.ipynb   all the code
data/knowledge_base/  the 12 regulation documents
report/               final report
```

## AI assistance

AI assistance was used to help write the code and the documents. The team reviewed everything and can explain every part.
