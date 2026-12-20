# InsaafAI

**Understand selected rights in Pakistan’s Constitution in English, Urdu, and Roman Urdu.**

InsaafAI is a small educational application built with Python, Streamlit, and Groq. It retrieves relevant constitutional articles, drafts a plain-language explanation, checks every quotation locally, and asks a second model to review whether the explanation is supported. If any required check fails, it displays source evidence without the generated explanation.

This is a focused MVP for general constitutional information. It is not a lawyer, a complete legal search engine, or a source of personalised advice. Model checks can make mistakes; check the cited text and obtain qualified advice for a real case.

## 1. What is included

The repository needs exactly these three files at its root:

| File | Purpose |
| --- | --- |
| `app.py` | Embedded source corpus, multilingual retrieval, Groq calls, validation, user interface, and command-line checks |
| `requirements.txt` | Pinned Streamlit and Groq dependencies |
| `readme.md` | Setup, deployment, operation, and maintenance instructions |

No database, vector service, PDF upload, additional API subscription, or runtime document download is required. The source text is embedded in `app.py`, so source browsing also works without a Groq key.

### Constitutional coverage

The app contains the **full text of these eight articles**, with editorial markers normalised. It uses the official **Fourteenth Edition**, incorporating the **Twenty-Seventh Amendment**, with a preface dated **21 November 2025**. This is a fixed source snapshot, not an automatically updated statement of current law.

[Official National Assembly PDF](https://na.gov.pk/uploads/documents/6926e060076ed_467.pdf)

| Article | Topic | Printed page(s) | PDF page(s), counted from 1 |
| --- | --- | --- | --- |
| 9 | Security of person | 8 | 30 |
| 10 | Safeguards concerning arrest and detention | 8–10 | 30–32 |
| 10A | Fair trial and due process | 10 | 32 |
| 14 | Dignity, privacy of home, and torture to extract evidence | 11 | 33 |
| 19 | Freedom of speech and press, including stated restrictions | 13 | 35 |
| 19A | Access to information in matters of public importance | 13 | 35 |
| 25 | Equality of citizens | 15 | 37 |
| 25A | Free and compulsory education for children aged 5–16 | 15 | 37 |

English quotations preserve the substantive wording, with whitespace and editorial amendment markers normalised. They are not certified transcriptions or official Urdu translations. Generated Urdu and Roman Urdu explanations are labelled as AI explanations. The original English evidence and official PDF remain available for comparison.

**Outside this MVP:** other constitutional articles, judgments, criminal or civil procedure beyond the embedded text, employment disputes, family law, taxes, document drafting, case predictions, and advice about an individual’s situation. For example, Article 9A is outside the eight-article corpus even though the source edition includes it.

## 2. How an answer is produced

1. The user chooses an answer language and enters a general question.
2. Local retrieval matches article numbers and curated English, Urdu, and Roman Urdu aliases against the embedded corpus.
3. If there is relevant evidence, a user who has opted into external processing can request an AI explanation.
4. Groq’s `openai/gpt-oss-20b` returns a structured answer using the retrieved evidence.
5. Local validation checks the response structure, allowed article references, and quotation matches.
6. A separate `openai/gpt-oss-120b` call reviews semantic support, including important qualifications and exceptions.
7. An explanation is displayed only when all required checks pass. Otherwise, the app provides the retrieved evidence alone or says that the question is outside its supported scope.

**QanoonGuard** is the name for these checks. Exact quotation matching establishes that a quotation occurs in the selected source. It does not prove that the interpretation is correct, the answer is complete, or the source remains current. A second model review is also fallible.

## 3. Deploy free without using a terminal

You need GitHub, Groq, and Streamlit Community Cloud accounts. Community Cloud offers free hosting; Groq offers a limited free tier. Availability, quotas, and account eligibility can change. This guide does not require activating paid billing.

### A. Create a Groq key

1. Sign in at [Groq Console](https://console.groq.com/).
2. Open [API Keys](https://console.groq.com/keys) and create a key.
3. Keep it private. Do not paste it into GitHub files, screenshots, issue discussions, or the app’s question box.

### B. Upload the three files to GitHub

1. Sign in to your [qamarUn GitHub account](https://github.com/qamarUn/).
2. Create a repository named `insaaf-ai`. This is a proposed name; the repository has not been created by these instructions.
3. A public repository is convenient for your portfolio. Create it empty so GitHub does not generate extra files.
4. Select **Add file → Upload files** and upload the three supplied files together.
5. Check that `app.py` and `requirements.txt` are at the repository root, not inside another folder. Commit the upload to `main`.

### C. Deploy on Streamlit

1. Open [Streamlit Community Cloud](https://share.streamlit.io/) and connect GitHub.
2. Choose **Create app → Yup, I have an app**.
3. Select repository `qamarUn/insaaf-ai`, branch `main`, and main file `app.py`.
4. Open **Advanced settings** and choose **Python 3.12**.
5. In **Secrets**, enter the following TOML, replacing the placeholder with your actual key:

   ```toml
   GROQ_API_KEY = "your-actual-groq-key"
   ```

6. Save and deploy. Streamlit installs the dependencies and assigns a `streamlit.app` address.
7. Open **Browse articles**, or select **Read source text** in the sidebar and ask a question. For generation, select **AI explanation**, tick the consent checkbox, and choose **Find an answer**.

The API key is the only required secret. Advanced users can optionally set `GROQ_MODEL` and `GROQ_REVIEW_MODEL` through environment variables or Secrets; their defaults are `openai/gpt-oss-20b` and `openai/gpt-oss-120b`, respectively. Only these two IDs are allowed, and generator and reviewer must differ. Do not substitute older Llama IDs: Groq retired their Free/Developer availability in August 2026.

Keep the key in Community Cloud **Secrets**. No secrets file needs to be committed. To update the app, commit revised code to the same GitHub branch. To rotate the key, update the app’s secrets and restart it if necessary.

## 4. Run locally on macOS

Install Python 3.12 from [python.org](https://www.python.org/downloads/) if needed. Put the three files into a folder, open Terminal, and move into that folder. Replace the example path with its actual location:

```bash
cd ~/Downloads/insaaf-ai
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py --self-test
```

For source browsing without AI, launch immediately:

```bash
python -m streamlit run app.py --browser.gatherUsageStats false
```

For AI answers, set the key in the current terminal environment. The following uses Bash, which is available on macOS, and hides the key as you type:

```bash
bash
read -r -s -p "Groq API key: " GROQ_API_KEY
export GROQ_API_KEY
printf '\n'
python -m streamlit run app.py --browser.gatherUsageStats false
```

Open the local address printed by Streamlit, normally `http://localhost:8501`. Press **Control+C** to stop. Run `unset GROQ_API_KEY` to remove the key from that shell, or close the terminal. The `.venv` directory is local development infrastructure and should not be uploaded with the three application files.

## 5. Run locally on Windows

Install Python 3.12, save the three files in one folder, and open PowerShell there. These commands use the virtual environment directly, so changing PowerShell’s activation policy is unnecessary:

```powershell
cd "$HOME\Downloads\insaaf-ai"
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py --self-test
```

To enable AI, enter the key through a hidden prompt and assign it to the process environment:

```powershell
$env:GROQ_API_KEY = [System.Net.NetworkCredential]::new("", (Read-Host "Groq API key" -AsSecureString)).Password
.\.venv\Scripts\python.exe -m streamlit run app.py --browser.gatherUsageStats false
```

For source browsing without AI, omit the key command. Press **Control+C** to stop. Run `Remove-Item Env:GROQ_API_KEY` or close PowerShell to clear the process environment variable.

## 6. Check the installation

### Offline checks

```bash
python app.py --self-test
```

This uses Python’s standard library and does not require Streamlit, Groq, an API key, or network access. It checks corpus and application invariants, retrieval examples, and rejection of unsupported or malformed generated content. It does not certify legal accuracy or demonstrate that Groq is reachable.

### Optional live check

After installing dependencies and setting `GROQ_API_KEY`:

```bash
python app.py --check-live
```

This sends a built-in education-rights question and source evidence to Groq. A passing check makes **two API calls**, one for generation and one for review; a failed generation or local check can stop earlier. It consumes quota. This command reads the key from the environment, not Community Cloud Secrets. On Windows, replace `python` with `.\.venv\Scripts\python.exe` if the environment is not activated.

### Try the interface

| Question | Expected evidence |
| --- | --- |
| What does Article 10A say about a fair trial? | Article 10A |
| کیا بچوں کو مفت تعلیم کا حق حاصل ہے؟ | Article 25A |
| Kya tamam shehri qanoon ke samne barabar hain? | Article 25 |
| Is freedom of speech unlimited? | Article 19, including its restrictions |
| How much tax should I pay? | Outside the supported corpus |

Try all three output languages. Questions are limited to 700 characters and retrieval to three articles per question. Confirm the PDF links, page references, English quotations, and distinction between source text and generated explanation. Use **Clear question and answer** to clear the current session’s question, result, and consent. A plausible answer still needs human review.

**Validation status:** all 20 offline acceptance tests passed during authoring, including nine multilingual retrieval examples and additional English/Urdu article-number regressions. Python syntax validation also passed. The Streamlit interface and real Groq calls were not executed in the authoring environment: dependencies could not be fetched from the package index, and no API key was supplied. No deployment was performed. Run the installation and live checks with your own key before sharing a demonstration.

## 7. Free usage and privacy

The application limits AI attempts to **one every 60 seconds and 30 in a rolling 24-hour window per running process**. Attempts can consume the allowance even if an external call fails. All visitors to that process share its allowance and configured API key.

This is a small demonstration budget. It is not persistent abuse protection: restarting resets the in-memory counters, multiple processes do not coordinate them, and there is no user authentication. Groq’s own organization-level rate limits also apply. Check your [actual account limits](https://console.groq.com/settings/limits); avoid assuming a free plan supports unrestricted public traffic.

Before AI generation, users must opt into sending the current question and retrieved source text to Groq. The second request also includes the proposed answer. The app has no database, saved conversation history, or application query logs; it does not cache questions or AI answers globally. It retains the current result in the user’s Streamlit session, which is held in server memory, and only quota timestamps are shared globally.

Hosting and API providers have their own policies. Groq may retain certain data for reliability or abuse monitoring; see [Groq’s data policy](https://console.groq.com/docs/your-data) and available retention controls. Ask general questions and avoid names, identity numbers, addresses, confidential documents, or personal case details.

## 8. Troubleshooting

| Problem | What to check |
| --- | --- |
| Source evidence works but AI is unavailable | Add a valid `GROQ_API_KEY` through the process environment or Community Cloud Secrets; opt into external processing. |
| Rate-limit or budget message | Wait for the stated cooldown or allowance window. Check Groq limits; do not repeatedly resubmit. |
| Invalid key or unauthorized model | Check the key, Groq project permissions, and the two configured model IDs. |
| Only evidence is returned | A required grounding or review check failed, or the API was unavailable. Read the source and try a simpler in-scope question. |
| A relevant question finds no article | Try the article number or a simpler phrase. Alias retrieval has limited vocabulary and is not multilingual semantic search. |
| Deployment cannot find a file or module | Confirm the root-level filenames, selected branch, Python 3.12, and installed requirements; inspect Streamlit deployment logs. |
| PDF viewer shows another page number | PDF page indices count cover and preliminary pages; printed page labels differ. Use the table above. |

## 9. Maintain the source and code

1. Check the National Assembly for a newer official consolidated edition before relying on this snapshot.
2. Compare the full wording of each covered article, including exceptions and cross-references. Obtain qualified review for public legal use.
3. Update the embedded corpus, edition metadata, source URL, and printed/PDF page mappings together in `app.py`. Remove only editorial markers; do not silently simplify substantive law.
4. Review aliases and language examples when adding topics. An unreviewed new article should not enter the corpus merely because a model mentions it.
5. Run offline checks, the optional live check, and multilingual manual examples. Recheck failure handling and evidence-only responses.
6. Commit the reviewed update. Retest after changing dependency pins or model IDs.

## Official documentation

- [Streamlit deployment](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy)
- [Streamlit secrets](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/secrets-management)
- [Groq Python SDK](https://github.com/groq/groq-python)
- [Groq structured outputs](https://console.groq.com/docs/structured-outputs)
- [Groq model availability and deprecations](https://console.groq.com/docs/deprecations)
- [Groq rate limits](https://console.groq.com/docs/rate-limits)

Technical service documentation checked on **20 December 2026**. The constitutional source snapshot is separately dated **21 November 2025**.
