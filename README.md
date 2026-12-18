# systembooklet2
CDT 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Step-by-step guide to building a Fake News Detection mobile application using Flutter, FastAPI and a Python machine-learning model.">
  <title>Fake News Detection | Mobile App Development Guide</title>
  <style>
    :root {
      --navy: #17365d;
      --blue: #2463a6;
      --blue-soft: #eaf2fb;
      --ink: #243247;
      --muted: #64748b;
      --line: #dbe3ec;
      --surface: #ffffff;
      --page: #f4f7fb;
      --green: #16805d;
      --shadow: 0 12px 32px rgba(23, 54, 93, .08);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; scroll-padding-top: 90px; }
    body {
      margin: 0;
      color: var(--ink);
      background: var(--page);
      font: 16px/1.65 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    a { color: var(--blue); }
    .topbar {
      position: sticky; top: 0; z-index: 10;
      background: rgba(255,255,255,.94); backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--line);
    }
    .topbar-inner {
      max-width: 1180px; margin: auto; padding: 12px 22px;
      display: flex; align-items: center; justify-content: space-between; gap: 18px;
    }
    .brand { color: var(--navy); font-weight: 800; letter-spacing: .02em; }
    .topbar a { text-decoration: none; font-size: .92rem; font-weight: 650; }
    .hero {
      color: white; background: linear-gradient(130deg, #142f52, #2463a6);
      padding: 76px 22px 68px;
    }
    .hero-inner { max-width: 1080px; margin: auto; }
    .eyebrow { text-transform: uppercase; letter-spacing: .16em; font-size: .78rem; font-weight: 800; opacity: .8; }
    h1 { max-width: 850px; margin: 12px 0; font-size: clamp(2.2rem, 5vw, 4.1rem); line-height: 1.08; }
    .hero p { max-width: 720px; margin: 18px 0 0; font-size: 1.12rem; color: #e5eef9; }
    .tagline { margin-top: 24px; font-weight: 750; letter-spacing: .08em; }
    .container { max-width: 1180px; margin: 34px auto 80px; padding: 0 22px; }
    .overview {
      display: grid; grid-template-columns: 1.25fr .75fr; gap: 22px; margin-bottom: 26px;
    }
    .panel, section {
      background: var(--surface); border: 1px solid var(--line);
      border-radius: 16px; box-shadow: var(--shadow);
    }
    .panel { padding: 24px; }
    .panel h2, section h2 { color: var(--navy); margin-top: 0; }
    .meta { width: 100%; border-collapse: collapse; }
    .meta th, .meta td { text-align: left; padding: 11px 12px; border-bottom: 1px solid var(--line); vertical-align: top; }
    .meta th { width: 34%; color: var(--navy); background: #f4f8fd; }
    .meta tr:last-child th, .meta tr:last-child td { border-bottom: 0; }
    .purpose { background: var(--blue-soft); border-left: 4px solid var(--blue); border-radius: 10px; padding: 16px 18px; }
    .purpose strong { color: var(--navy); }
    .layout { display: grid; grid-template-columns: 260px minmax(0, 1fr); gap: 24px; align-items: start; }
    nav {
      position: sticky; top: 78px; padding: 18px;
      background: white; border: 1px solid var(--line); border-radius: 14px;
    }
    nav h2 { margin: 0 0 10px; font-size: 1rem; color: var(--navy); }
    nav a { display: block; padding: 7px 8px; border-radius: 7px; text-decoration: none; color: #40536b; font-size: .91rem; }
    nav a:hover { background: var(--blue-soft); color: var(--blue); }
    main { min-width: 0; }
    section { padding: 28px clamp(20px, 4vw, 38px); margin-bottom: 22px; }
    section h2 { font-size: 1.55rem; line-height: 1.25; margin-bottom: 16px; }
    h3 { color: #245b91; margin: 24px 0 8px; font-size: 1.12rem; }
    p { margin: 10px 0; }
    ul, ol { padding-left: 1.35rem; }
    li { margin: 7px 0; }
    .note { padding: 14px 16px; margin: 16px 0; background: #f0f6fd; border: 1px solid #d7e6f6; border-radius: 10px; }
    .warning { background: #fff8e8; border-color: #f2dfad; }
    .steps { counter-reset: step; list-style: none; padding: 0; }
    .steps > li { counter-increment: step; position: relative; padding: 2px 0 18px 54px; margin: 0; }
    .steps > li::before {
      content: counter(step); position: absolute; left: 0; top: 0;
      width: 36px; height: 36px; display: grid; place-items: center;
      border-radius: 50%; background: var(--blue-soft); color: var(--blue); font-weight: 800;
    }
    .architecture {
      display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin: 18px 0;
    }
    .architecture div { padding: 15px 12px; border-radius: 10px; background: #eef4fb; border: 1px solid #d9e5f2; }
    .architecture strong { display: block; color: var(--navy); margin-bottom: 5px; }
    .architecture span { display: block; color: #52647a; font-size: .9rem; }
    pre {
      overflow-x: auto; padding: 16px 18px; border-radius: 10px;
      color: #e7edf6; background: #172638; font: .9rem/1.6 ui-monospace, SFMono-Regular, Consolas, monospace;
    }
    code { font-family: ui-monospace, SFMono-Regular, Consolas, monospace; }
    :not(pre) > code { background: #edf2f8; padding: 2px 5px; border-radius: 5px; color: #234b78; }
    .table-wrap { overflow-x: auto; }
    table.data { width: 100%; border-collapse: collapse; margin: 14px 0; }
    .data th, .data td { text-align: left; padding: 12px; border: 1px solid var(--line); vertical-align: top; }
    .data th { background: #edf3fa; color: var(--navy); }
    .checklist { list-style: none; padding: 0; }
    .checklist li { padding-left: 30px; position: relative; }
    .checklist li::before { content: "✓"; position: absolute; left: 3px; color: var(--green); font-weight: 900; }
    .workflow { padding: 18px; background: #edf4fc; border-radius: 10px; color: var(--navy); font-weight: 700; }
    footer { text-align: center; padding: 30px 20px; color: var(--muted); font-size: .9rem; }
    @media (max-width: 850px) {
      .layout { grid-template-columns: 1fr; }
      nav { position: static; }
      nav .navlinks { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .overview { grid-template-columns: 1fr; }
      .architecture { grid-template-columns: repeat(2, 1fr); }
    }
    @media (max-width: 520px) {
      .hero { padding: 54px 20px; }
      .container { padding: 0 14px; margin-top: 18px; }
      section, .panel { padding: 20px 17px; }
      nav .navlinks, .architecture { grid-template-columns: 1fr; }
      .meta th, .meta td { display: block; width: 100%; }
      .meta th { padding-bottom: 3px; border-bottom: 0; }
      .meta td { padding-top: 3px; }
    }
    @media print {
      body { background: white; }
      .topbar, nav { display: none; }
      .hero { padding: 30px; print-color-adjust: exact; }
      .container { margin: 15px auto; }
      .layout { display: block; }
      section, .panel { box-shadow: none; break-inside: avoid; }
      a { color: inherit; text-decoration: none; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">FAKE NEWS DETECTION</div>
      <a href="#workflow">Project workflow ↓</a>
    </div>
  </header>

  <div class="hero">
    <div class="hero-inner">
      <div class="eyebrow">Mobile application development guide</div>
      <h1>Fake News Detection System</h1>
      <p>A practical guide to converting a text-classification prototype into an Android/iOS mobile app while reusing its Python machine-learning model.</p>
      <div class="tagline">FLAG. ASSESS. VERIFY.</div>
    </div>
  </div>

  <div class="container">
    <div class="overview">
      <div class="panel">
        <h2>Project overview</h2>
        <table class="meta">
          <tr><th>Project domain</th><td>Artificial Intelligence / Machine Learning</td></tr>
          <tr><th>Subdomain</th><td>Natural Language Processing &amp; Text Classification</td></tr>
          <tr><th>Report technology stack</th><td>Python, Pandas, Scikit-learn, Streamlit</td></tr>
          <tr><th>Proposed mobile stack</th><td>Flutter (Dart) + Python API (FastAPI)</td></tr>
        </table>
      </div>
      <div class="panel">
        <h2>Purpose</h2>
        <div class="purpose"><strong>Convert the text-classification prototype</strong> described in the project report into a mobile app while reusing the existing Python machine-learning model.</div>
        <p>The mobile app provides screens for entering news text, sending it to the Python API, and displaying the model's prediction.</p>
      </div>
    </div>

    <div class="layout">
      <nav aria-label="Page navigation">
        <h2>On this page</h2>
        <div class="navlinks">
          <a href="#mobile-version">1. Mobile version</a>
          <a href="#tools">2. Software &amp; tools</a>
          <a href="#development">3. Development steps</a>
          <a href="#screens">4. App screens</a>
          <a href="#testing">5. Testing checklist</a>
          <a href="#limitations">6. Limitations</a>
          <a href="#workflow">7. Workflow</a>
          <a href="#deliverables">8. Deliverables</a>
        </div>
      </nav>

      <main>
        <section id="mobile-version">
          <h2>1. Understand the mobile version</h2>
          <p>The system is a text-based fake-news screening application. A user enters or pastes a news article. The system cleans the text, converts it into TF-IDF features, runs a trained classifier, and displays a <strong>Real News</strong> or <strong>Fake News</strong> prediction, with a confidence indicator when supported.</p>
          <div class="note">The project report names Streamlit as its interactive web interface. Streamlit is suitable for the web prototype, but it is not the native mobile interface in this guide. Use Flutter for the phone screens and connect it to the existing Python model through an API.</div>
          <h3>Recommended architecture</h3>
          <div class="architecture">
            <div><strong>Mobile user</strong><span>Enters or pastes news text</span></div>
            <div><strong>Flutter app</strong><span>Home, input, Analyze and result screens</span></div>
            <div><strong>Python API</strong><span>FastAPI endpoint loads saved model and vectorizer</span></div>
            <div><strong>ML pipeline</strong><span>Preprocess → TF-IDF → model → prediction</span></div>
          </div>
          <p><strong>Prediction flow:</strong> News text → input validation → consistent text preprocessing → TF-IDF transform → trained model → prediction → result screen.</p>
        </section>

        <section id="tools">
          <h2>2. Software and tools required</h2>
          <ul>
            <li><strong>Python:</strong> backend, data preparation and model training.</li>
            <li><strong>Pandas:</strong> load and clean the labelled news dataset.</li>
            <li><strong>Scikit-learn:</strong> TF-IDF, model training and evaluation.</li>
            <li><strong>Joblib:</strong> save and load the trained model and vectorizer.</li>
            <li><strong>FastAPI:</strong> provide an API endpoint for mobile predictions.</li>
            <li><strong>Flutter and Dart:</strong> build the Android/iOS mobile interface.</li>
            <li><strong>VS Code:</strong> edit Python and Flutter code.</li>
            <li><strong>Android Studio:</strong> Android SDK and emulator; a physical Android phone can also be used.</li>
          </ul>
          <div class="note">A Windows laptop is sufficient for Android development. Building an iOS app generally requires macOS and Xcode.</div>
        </section>

        <section id="development">
          <h2>3. Step-by-step development process</h2>
          <ol class="steps">
            <li>
              <h3>Step 1 — Prepare the project folder</h3>
              <p>Create separate folders for the Python backend and Flutter mobile app. Keep the dataset and saved model files organised.</p>
              <pre>fake_news_mobile/
├── backend/
│   ├── dataset/
│   ├── train_model.py
│   ├── api.py
│   └── model/
└── mobile_app/</pre>
            </li>
            <li>
              <h3>Step 2 — Prepare the labelled dataset</h3>
              <p>Use a dataset containing news text and Real/Fake labels. Check missing values, duplicates, incorrect labels and class imbalance. Record the dataset source, size and labelling process.</p>
              <p><strong>Possible fields:</strong> Title, Text, Label and Source (if available).</p>
            </li>
            <li>
              <h3>Step 3 — Clean and preprocess text</h3>
              <p>Apply consistent preparation to training articles and future user input. Typical operations include lowercase conversion, whitespace normalisation, punctuation/unwanted-symbol handling, tokenisation and optional stop-word removal or stemming/lemmatisation.</p>
              <div class="note warning"><strong>Important:</strong> Use the same preprocessing rules at training and prediction time.</div>
            </li>
            <li>
              <h3>Step 4 — Convert text using TF-IDF</h3>
              <p>Fit TF-IDF on training text only. Transform training and test text into numerical vectors. Save the fitted vectorizer so the API can transform new user input in the same way.</p>
              <div class="note warning">Do not fit a new TF-IDF vectorizer separately for each user article.</div>
            </li>
            <li>
              <h3>Step 5 — Train and compare classifiers</h3>
              <p>Split the dataset into training and testing sets; 80% training and 20% testing is a common starting point. Compare Multinomial Naive Bayes, Logistic Regression and Linear SVM. Choose based on actual test/validation results.</p>
              <p><strong>Evaluate:</strong> accuracy, precision, recall, F1-score and the confusion matrix.</p>
            </li>
            <li>
              <h3>Step 6 — Save the model and vectorizer</h3>
              <p>Save the selected classifier and fitted TF-IDF vectorizer using Joblib. Keep the matching model/vectorizer pair together.</p>
              <pre>joblib.dump(model, 'model/news_model.joblib')
joblib.dump(tfidf, 'model/tfidf.joblib')</pre>
            </li>
            <li>
              <h3>Step 7 — Create the Python API</h3>
              <p>Build a FastAPI service that loads the saved model and vectorizer. Add a prediction endpoint that validates non-empty text, transforms it, predicts the class and returns a structured response.</p>
              <p><strong>Endpoint:</strong> <code>POST /predict</code></p>
              <p><strong>Example request:</strong></p>
              <pre>{
  "text": "News article text..."
}</pre>
              <p><strong>Example response:</strong></p>
              <pre>{
  "prediction": "Fake News"
}</pre>
              <p>Include confidence only if supported by the chosen model.</p>
            </li>
            <li>
              <h3>Step 8 — Create the Flutter mobile app</h3>
              <p>Create a Flutter project. Build a simple interface with the project title, short description, large text-entry area, clear/reset option and Analyze button. Show a loading indicator while waiting for the API.</p>
              <p><strong>Suggested screens:</strong> Home, News Input, Processing, Result and About/Disclaimer. History can be added later.</p>
            </li>
            <li>
              <h3>Step 9 — Connect Flutter to the API</h3>
              <p>When the user taps Analyze, validate the text and send it to the API using an HTTP POST request over HTTPS. Display the returned category. Handle network errors, server errors and empty input.</p>
              <div class="note">The API address used by an emulator may differ from the address used by a physical phone. Configure a reachable backend address.</div>
            </li>
            <li>
              <h3>Step 10 — Design the result screen</h3>
              <p>Show Real News or Fake News clearly. Show a confidence indicator only when supported, and explain that confidence is not proof of factual truth. Include a reminder to check trusted sources independently.</p>
              <p><strong>Example:</strong> Prediction: Fake News | Confidence: only if supported | AI screening, not a definitive fact-check.</p>
            </li>
            <li>
              <h3>Step 11 — Test the full application</h3>
              <p>Test known and unseen articles, short headlines, long articles, blank text, punctuation, numbers, special characters, slow internet and an unavailable API. Confirm the same preprocessing and vectorizer are used.</p>
              <p>Evaluate on held-out test data. Do not report an accuracy figure until measured.</p>
            </li>
            <li>
              <h3>Step 12 — Build and install the Android app</h3>
              <p>After testing, create a release build and install the APK on an Android phone. Test the installed app with the deployed API. Keep API credentials and secrets out of the mobile app source code.</p>
              <pre>flutter build apk --release</pre>
              <p>The APK is generated in the Flutter project's build output folder.</p>
            </li>
          </ol>
        </section>

        <section id="screens">
          <h2>4. Suggested mobile application screens</h2>
          <div class="table-wrap">
            <table class="data">
              <thead><tr><th>Screen</th><th>What it should contain</th></tr></thead>
              <tbody>
                <tr><td><strong>1. Home</strong></td><td>App name, logo, short purpose statement and Start button.</td></tr>
                <tr><td><strong>2. News input</strong></td><td>Text area to paste/type an article, input validation and Analyze button.</td></tr>
                <tr><td><strong>3. Processing</strong></td><td>Loading indicator and a message such as “Analysing article…”</td></tr>
                <tr><td><strong>4. Result</strong></td><td>Real/Fake label, optional confidence, Try Another Article button and disclaimer.</td></tr>
                <tr><td><strong>5. About</strong></td><td>Project details, limitations, privacy note and reminder to verify independently.</td></tr>
              </tbody>
            </table>
          </div>
        </section>

        <section id="testing">
          <h2>5. Testing checklist</h2>
          <ul class="checklist">
            <li>The app rejects blank or whitespace-only input.</li>
            <li>The API receives the article and returns a valid prediction.</li>
            <li>The saved TF-IDF vectorizer and model are the matching pair used during training.</li>
            <li>Real and fake examples are checked against known labels.</li>
            <li>Short, long, unseen and special-character inputs are tested.</li>
            <li>Network failure and server error messages are handled.</li>
            <li>The app explains that predictions can be wrong and are not definitive fact-checks.</li>
          </ul>
        </section>

        <section id="limitations">
          <h2>6. Limitations and responsible use</h2>
          <p>The current system is limited to <strong>text-based news classification</strong>. It does not currently include:</p>
          <ul>
            <li>Automatic source verification.</li>
            <li>Live internet fact-checking.</li>
            <li>Image/video misinformation detection.</li>
            <li>Multilingual detection.</li>
            <li>Deepfake detection.</li>
          </ul>
          <p>These are future enhancements, not features to claim as already implemented.</p>
          <div class="note warning">
            A model can make false predictions because of dataset bias, changing news styles, missing context, sarcasm or poor-quality labels. A high confidence score is not proof that an article is true. Do not present the result as an absolute judgement about a person, publisher or event. Encourage users to consult reliable sources and human fact-checkers.
          </div>
        </section>

        <section id="workflow">
          <h2>7. Final project workflow</h2>
          <div class="workflow">Dataset collection → Data cleaning → Text preprocessing → Train/test split → TF-IDF → Model training → Evaluation → Save model + vectorizer → FastAPI backend → Flutter mobile UI → API integration → Testing → Android APK</div>
        </section>

        <section id="deliverables">
          <h2>8. Final deliverables</h2>
          <ul>
            <li>A trained and evaluated machine-learning model.</li>
            <li>A saved TF-IDF vectorizer matching the trained model.</li>
            <li>A working Python API for news-text predictions.</li>
            <li>A Flutter app with input, analysis and result screens.</li>
            <li>An Android APK tested on a phone.</li>
            <li>Documentation of dataset details, measured test results, limitations and future improvements.</li>
          </ul>
        </section>
      </main>
    </div>
  </div>

  <footer>
    Fake News Detection System · Mobile App Development Guide<br>
    Flag. Assess. Verify.
  </footer>
</body>
</html>
