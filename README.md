# 🧠 AI Document Evaluator

Evaluate business-requirements documents (`.docx` / `.pdf`) against a set of
customisable rules using an LLM, then export a scored summary to Excel.

The tool reads evaluation criteria from `rules.json`, sends each document to the
OpenAI API for a per-rule score and justification, and writes the results to a
spreadsheet with a red → green gradient on the total score column.

---

## 🚀 Features

- 📄 Reads and processes `.docx` and `.pdf` files.
- ⚙️ Evaluates documents against structured rules defined in `rules.json`.
- 🤖 Uses the OpenAI API (`gpt-4o-mini` by default) for scoring and justifications.
- 📊 Exports a summary of scores and justifications to an Excel spreadsheet.
- 🎨 Applies conditional formatting so low scores stand out.
- 📎 Ships with a **synthetic sample document** so you can try it immediately.

---

## 📂 Project Structure

```
.
├── main.py                 # CLI entry point
├── rules.json              # Evaluation rules and scoring criteria
├── requirements.txt        # Python dependencies
├── samples/                # Synthetic sample document (safe to publish)
├── documents/              # Your .docx/.pdf files to evaluate (git-ignored)
├── .env                    # Your OpenAI API key (git-ignored)
└── evaluation.xlsx         # Generated output (git-ignored)
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/gabrielvidalsoda/requirements-evaluator.git
cd requirements-evaluator
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate    # macOS/Linux
venv\Scripts\activate       # Windows
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your API key

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=your_api_key_here
```

---

## ▶️ Usage

```bash
# Evaluate every .docx/.pdf inside ./documents
python main.py

# Or point the tool at your own folder / rules file / output file
python main.py --documents ./documents --rules rules.json --output evaluation.xlsx
```

| Flag | Default | Description |
| --- | --- | --- |
| `-d`, `--documents` | `documents` | Folder containing the `.docx`/`.pdf` files to evaluate. |
| `-r`, `--rules` | `rules.json` | JSON file containing the evaluation rules. |
| `-o`, `--output` | `evaluation.xlsx` | Path of the Excel file to write. |

Try it with the bundled sample:

```bash
mkdir documents
cp "samples/BRD - Sample Product Requirements.docx" documents/
python main.py
```

### Rule format

Each entry in `rules.json` describes one check:

```json
{
  "id": "A",
  "name": "Are the requirements written in plain, understandable English?",
  "description": "Evaluates if the requirements are simple and understandable.",
  "criteria": {
    "0": "No.",
    "1": "Occasionally consistent.",
    "2": "Mostly consistent.",
    "3": "Fully consistent."
  }
}
```

The `description` field becomes the column header in the exported spreadsheet,
so keep it short and unique.

---

## 📊 Output

`evaluation.xlsx` contains one row per document:

| Document Name | <rule description> | ... | Total Score |
| --- | --- | --- | --- |
| BRD - Sample Product Requirements.docx | 3 | ... | 12 |

The **Total Score** column gets a red → yellow → green colour scale so weak
documents are easy to spot.

---

## 🛡️ Privacy

Documents are sent to the OpenAI API for evaluation — only the first 8 000
characters of each document are included in the prompt. Do not evaluate
confidential material unless your API plan and compliance requirements allow
it. The sample document in `samples/` is synthetic and contains no real data.

---

## 📝 Notes

- `documents/` is git-ignored, so your real files never reach the repository.
- The scoring model is `gpt-4o-mini` by default — change it in `main.py` if you
  want a stronger model.

---

## 📄 License

[MIT](LICENSE) © Gabriel Vidal

Contact: [gabrielvidalsoda@gmail.com](mailto:gabrielvidalsoda@gmail.com)
