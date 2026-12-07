User (web browser)
        |  upload CSV / view results / download
        v
 +------------------ Streamlit application ------------------+
 |  Presentation: app.py                                     |
 |    upload, preview, charts, filters, session state        |
 |                          |                                |
 |  Logic: analyzer.py                                       |
 |    CSV validation -> PII masking -> batching              |
 |    output validation and retry -> pandas analytics        |
 +----------|------------------------------|-----------------+
            | reads                        | HTTPS (JSON)
            v                              v
   prompts/*.txt, API key        Groq API (openai/gpt-oss-20b)# mini_project
   CSV file
  -> Validate columns, IDs, ratings, dates   (invalid: show error)
  -> Preview and rating statistics
  -> Mask emails, phone numbers, names
  -> Send in batches of 10
  -> Check JSON, labels, aspects, IDs        (invalid: ask again, 3 attempts)
  -> Save results in session state
  -> Charts, mismatches, complaints, CSV download
