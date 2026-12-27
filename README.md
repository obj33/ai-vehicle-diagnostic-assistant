# MotorLens — AI Vehicle Diagnostic Assistant

A portfolio-oriented vehicle triage web application that combines deterministic OBD-II lookup, natural-language symptom retrieval and conservative safety rules. Runs fully in the browser.

## Demo

Enter a generic diagnostic trouble code (DTC) or symptom, select any observed safety warnings, and analyze. The example uses a generic 2016 Ford Mustang 2.3L turbo with P0299. It is fictional demonstration data, not an actual diagnosis.

## Features

- Exact OBD-II lookup across 11 generic codes and four symptom guides.
- TF-IDF symptom ranking with cosine similarity, distinct from exact matches.
- Conservative safety escalation for serious symptom reports.
- Explainable candidate causes and technician checks.
- Unknown-code and malformed-code handling.
- Searchable diagnostic library.
- Local report history and text report download.
- Responsive dark interface; no credentials, API keys or network calls for analysis.

## Architecture

```mermaid
flowchart LR
    A[Fault codes + symptoms] --> B[Normalize and validate]
    B --> C[Exact code lookup]
    B --> D[TF-IDF cosine ranking]
    E[Curated diagnostic library] --> C
    E --> D
    B --> F[Safety rules]
    C --> G[Explainable triage report]
    D --> G
    F --> G
    G --> H[Local report storage]
```

## Run and test

No install required. Open index.html or serve with `python -m http.server 8000`.

Run `node engine.js` to execute ten automated checks for code lookup, multiple codes, symptom retrieval, unrecognized inputs, malformed codes and safety escalation.

## Sources

Generic code definitions and safety guidance were informed by:
- [Wisconsin Vehicle Inspection Program – DTC overview](https://wivip-media.wisconsinvip2.org/PublicMedia/Summer2024.pdf)
- [New Jersey Motor Vehicle Commission – OBD guide](https://www.state.nj.us/mvc/pdf/inspections/OwnerEdBroch.pdf)
- [AAA – When to pull over](https://www.acg.aaa.com/connect/blogs/4c/auto/signs-that-you-need-to-pull-over)
- [EPA – Check Engine Light](https://nepis.epa.gov/Exe/ZyPURL.cgi?Dockey=P100MHPD.TXT)

## Limitations and privacy

This is not a professional diagnostic scan tool or roadworthiness assessment. It does not connect to a vehicle, read live sensors, verify manufacturer-specific codes, calculate repair probabilities or use a generative LLM. Candidate causes are hypotheses rather than diagnoses. Vehicle-specific repair guidance and qualified inspection remain necessary. Safety keyword rules cannot detect all dangerous situations. Report data stays in localStorage unless the user downloads it.

## Future improvements

A secure Python API, manufacturer-specific licensed code database, embedding search, evaluation dataset, LLM-generated evidence-grounded reports, and optional integration with an OBD-II reader.
