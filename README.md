# English RAG Colab Lab

This folder is the English adaptation of the RAG course. It is independent of the Chinese version in the parent directory and can be uploaded to Google Colab as a standalone lesson.

## Course Files

- `01_RAG_Student_EN.ipynb`: student notebook with two comprehensive tasks to complete.
- `01_RAG_Teacher_EN.ipynb`: completed reference notebook with instructor notes and troubleshooting guidance.
- `LECTURE_SCRIPT.md`: presenter-ready English script for about 50 minutes of instruction, plus a separate 15-minute student work and Q&A allocation.
- `data/camp_documents.json`: five synthetic English course documents.
- `data/rag_questions.json`: four answerable evaluation questions and one unanswerable question.
- `build_notebooks.py`: reproducibly builds both notebooks from shared English lesson content.
- `validate_english_course.py`: runs structural and end-to-end offline checks without contacting an API.
- `TEST_RECORD.md`: latest validation scope and results.

## Colab Workflow

1. Upload `01_RAG_Student_EN.ipynb` to Colab and open it.
2. Run Step 1. If Colab reports that `openai` is missing, set `INSTALL_OPENAI = True`, run the cell once, and then return it to `False`.
3. Run Step 2 to activate the hard limit of ten attempted API requests.
4. Run Step 3 and paste an OpenRouter API key into the hidden `getpass` prompt.
5. Continue through the local document, chunking, retrieval, visualization, evaluation, context, and refusal cells.
6. Run Step 13 once for the two-call question-only versus RAG comparison.
7. Complete Comprehensive Task 2 only after its local assertion confirms that the custom source ranks first. Its final action uses one API call.

The key is stored only in `os.environ["OPENROUTER_API_KEY"]` for the current runtime. It is not printed or written into the notebook. Restarting the runtime clears it.

## API Configuration

- Provider: OpenRouter
- Base URL: `https://openrouter.ai/api/v1`
- Default model: `deepseek/deepseek-v4-flash`
- Course route: `rag_generation`
- Hard limit: 10 attempted requests
- Automatic retries: disabled

Only synthetic course documents are sent in the RAG demonstration. The local validation script does not read a key and does not make network requests.

## English Adaptation Notes

The course is not a literal text-only translation. It uses an English dataset, English questions, an English refusal sentence, and an English-appropriate retrieval index:

```python
TfidfVectorizer(
    analyzer="word",
    ngram_range=(1, 2),
    stop_words="english",
)
```

The supplied corpus reaches 100% Recall@3 for all four answerable evaluation questions. The unanswerable host-city question has a top similarity score of 0.0 and triggers the fixed refusal rule.

## Rebuild and Validate Locally

From this directory, run:

```powershell
python build_notebooks.py
python validate_english_course.py
```

Validation compiles every code cell, checks unique cell IDs and empty outputs, scans for remaining Chinese text, exercises all local visual and retrieval logic, and replaces API calls with deterministic fake responses. It never contacts OpenRouter.

## Teaching Schedule

The lecture script contains approximately 50 minutes of instructor delivery. It separately reserves approximately 15 minutes for student work and Q&A:

- 5 minutes after Comprehensive Task 1 for a ranking-change exercise.
- 10 minutes after the final walkthrough for the end-to-end custom RAG task and questions.

Total planned class time is approximately 65 minutes.
