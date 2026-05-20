# Proyecto-1-Ingles
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>English Class – Learning Resources</title>
  <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Poppins:wght@400;600;700;800&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --blue-dark:   #2e6fa3;
      --blue-mid:    #5b9fd4;
      --blue-light:  #9dcbec;
      --blue-pale:   #d6edf9;
      --blue-bg:     #eef6fd;
      --sky:         #bde0f5;
      --periwinkle:  #a8b8e8;
      --accent:      #f9c6d0;
      --accent2:     #fde9c0;
      --text-dark:   #1a3a58;
      --text-mid:    #3a6b96;
      --white:       #ffffff;
      --card-shadow: 0 4px 24px rgba(46,111,163,0.13);
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Quicksand', sans-serif;
      background: var(--blue-bg);
      color: var(--text-dark);
      min-height: 100vh;
    }

    /* ── HEADER ── */
    header {
      background: linear-gradient(135deg, var(--blue-dark) 0%, var(--blue-mid) 60%, var(--sky) 100%);
      padding: 48px 24px 56px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    header::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(ellipse at 20% 50%, rgba(255,255,255,0.12) 0%, transparent 60%),
                  radial-gradient(ellipse at 80% 20%, rgba(255,255,255,0.08) 0%, transparent 50%);
    }
    .header-icon { font-size: 3.2rem; margin-bottom: 10px; display: block; animation: float 3s ease-in-out infinite; }
    @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }
    header h1 {
      font-family: 'Poppins', sans-serif;
      font-size: clamp(1.6rem, 5vw, 2.8rem);
      color: var(--white);
      font-weight: 800;
      letter-spacing: -0.5px;
      position: relative;
      text-shadow: 0 2px 12px rgba(0,0,0,0.18);
    }
    header p {
      margin-top: 10px;
      color: var(--blue-pale);
      font-size: 1.05rem;
      position: relative;
    }

    /* ── NAV ── */
    nav {
      background: var(--white);
      box-shadow: 0 2px 12px rgba(46,111,163,0.10);
      position: sticky; top: 0; z-index: 100;
      display: flex; flex-wrap: wrap; justify-content: center; gap: 6px;
      padding: 12px 16px;
    }
    nav a {
      text-decoration: none;
      background: var(--blue-pale);
      color: var(--blue-dark);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 7px 16px;
      border-radius: 50px;
      transition: background 0.2s, color 0.2s, transform 0.15s;
    }
    nav a:hover {
      background: var(--blue-dark);
      color: var(--white);
      transform: translateY(-2px);
    }

    /* ── MAIN ── */
    main { max-width: 960px; margin: 0 auto; padding: 36px 16px 60px; }

    /* ── SECTION ── */
    .section { margin-bottom: 48px; animation: fadeUp 0.5s ease both; }
    @keyframes fadeUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }

    .section-header {
      display: flex; align-items: center; gap: 14px;
      background: linear-gradient(90deg, var(--blue-dark), var(--blue-mid));
      color: var(--white);
      padding: 16px 24px;
      border-radius: 18px 18px 0 0;
    }
    .section-number {
      background: rgba(255,255,255,0.22);
      border-radius: 50%;
      width: 38px; height: 38px;
      display: flex; align-items: center; justify-content: center;
      font-weight: 900; font-size: 1rem;
      flex-shrink: 0;
    }
    .section-header h2 { font-size: 1.05rem; font-weight: 700; line-height: 1.3; }
    .section-body {
      background: var(--white);
      border-radius: 0 0 18px 18px;
      padding: 20px;
      box-shadow: var(--card-shadow);
    }
    .section-desc {
      font-size: 0.92rem;
      color: var(--text-mid);
      margin-bottom: 18px;
      padding: 10px 14px;
      background: var(--blue-pale);
      border-left: 4px solid var(--blue-mid);
      border-radius: 0 10px 10px 0;
      line-height: 1.6;
    }
    .topics-pills {
      display: flex; flex-wrap: wrap; gap: 7px;
      margin-bottom: 16px;
    }
    .pill {
      background: var(--sky);
      color: var(--blue-dark);
      font-size: 0.76rem;
      font-weight: 700;
      padding: 4px 12px;
      border-radius: 50px;
    }

    /* ── GRID DE VIDEOS ── */
    .videos-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 16px;
    }
    .video-card {
      border-radius: 14px;
      overflow: hidden;
      border: 2px solid var(--blue-pale);
      background: var(--blue-bg);
      transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
    }
    .video-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 8px 28px rgba(46,111,163,0.18);
      border-color: var(--blue-mid);
    }
    .video-thumb {
      position: relative;
      width: 100%;
      padding-top: 56.25%;
      background: var(--blue-pale);
    }
    .video-thumb iframe {
      position: absolute; inset: 0;
      width: 100%; height: 100%;
      border: none;
    }
    .video-info { padding: 10px 12px; }
    .video-label {
      font-size: 0.75rem;
      font-weight: 800;
      color: var(--blue-dark);
      background: var(--blue-pale);
      display: inline-block;
      padding: 2px 10px;
      border-radius: 50px;
      margin-bottom: 5px;
    }
    .video-title {
      font-size: 0.85rem;
      color: var(--text-dark);
      font-weight: 600;
      line-height: 1.4;
    }
    .video-link {
      display: inline-flex; align-items: center; gap: 5px;
      margin-top: 7px;
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--blue-dark);
      text-decoration: none;
      background: var(--blue-pale);
      padding: 4px 11px;
      border-radius: 50px;
      transition: background 0.2s, color 0.2s;
    }
    .video-link:hover { background: var(--blue-dark); color: var(--white); }

    /* ── FOOTER ── */
    footer {
      text-align: center;
      padding: 28px 16px;
      background: var(--blue-dark);
      color: var(--blue-pale);
      font-size: 0.85rem;
    }
    footer span { color: var(--accent); font-weight: 700; }
    :focus-visible { outline: 3px solid var(--blue-mid); outline-offset: 3px; }
  </style>
</head>
<body>

<header>
  <span class="header-icon" aria-hidden="true">📘</span>
  <h1>English Class — Learning Resources</h1>
  <p>Grammar, Vocabulary &amp; Communication Skills — Video Library</p>
</header>

<nav aria-label="Propósitos formativos">
  <a href="#pf1">📅 Daily Routines</a>
  <a href="#pf2">🎮 Free Time</a>
  <a href="#pf3">✅ Can / Can't</a>
  <a href="#pf4">👗 People &amp; Weather</a>
  <a href="#pf5">📊 Comparatives</a>
</nav>

<main>

  <!-- PF1 -->
  <section class="section" id="pf1">
    <div class="section-header">
      <div class="section-number">1</div>
      <h2>Propósito Formativo 1 — Daily Routines &amp; Everyday Activities</h2>
    </div>
    <div class="section-body">
      <p class="section-desc">
        Describe rutinas diarias y actividades cotidianas en casa, la escuela o la comunidad. Aprende a reconocer acciones frecuentes y a organizarlas en el tiempo usando el Presente Simple.
      </p>
      <div class="topics-pills">
        <span class="pill">Present Simple (affirmative)</span>
        <span class="pill">Frequency adverbs</span>
        <span class="pill">3rd person (he/she)</span>
        <span class="pill">Daily routines</span>
        <span class="pill">School activities</span>
        <span class="pill">Time expressions</span>
      </div>
      <div class="videos-grid">

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/KVuYDoZPGBQ"
              title="Daily Routines in English – Video 1.1"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video educativo en inglés sobre rutinas diarias y el presente simple"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.1</span>
            <p class="video-title">Daily Routines in English</p>
            <a class="video-link" href="https://youtu.be/KVuYDoZPGBQ?si=G68OIiA4P6YySdWy" target="_blank" rel="noopener" aria-label="Ver video 1.1 en YouTube: Daily Routines">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/J5cOgHAuYew"
              title="Present Simple – Daily Routines Video 1.2"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre el presente simple aplicado a rutinas diarias en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.2</span>
            <p class="video-title">Present Simple – Daily Routines</p>
            <a class="video-link" href="https://youtu.be/J5cOgHAuYew?si=wYuZvcPgz4O_L9a_" target="_blank" rel="noopener" aria-label="Ver video 1.2: Present Simple Daily Routines">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/MoO3D00z-ck"
              title="Frequency Adverbs – Video 1.3"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés sobre adverbios de frecuencia: always, usually, sometimes, never"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.3</span>
            <p class="video-title">Adverbs of Frequency (always, usually, sometimes, never)</p>
            <a class="video-link" href="https://youtu.be/MoO3D00z-ck?si=VJALZyfsylEdkI07" target="_blank" rel="noopener" aria-label="Ver video 1.3: Adverbs of Frequency">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/WC2tzXPIWMs"
              title="He/She Routines – Video 1.4"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre verbos en tercera persona en inglés aplicados a rutinas"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.4</span>
            <p class="video-title">3rd Person Verbs – He / She Routines</p>
            <a class="video-link" href="https://youtu.be/WC2tzXPIWMs?si=8a1XE8Y92vFa48AW" target="_blank" rel="noopener" aria-label="Ver video 1.4: 3rd Person Verbs">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/cL11bWQMuQU"
              title="School and Home Activities – Video 1.5"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés sobre actividades escolares y del hogar en presente simple"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.5</span>
            <p class="video-title">School and Home Activities</p>
            <a class="video-link" href="https://youtu.be/cL11bWQMuQU?si=-LPqSD3hS2wB3bx4" target="_blank" rel="noopener" aria-label="Ver video 1.5: School and Home Activities">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/6j3r452hbUA"
              title="Time Expressions – Video 1.6"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre expresiones de tiempo y horarios en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.6</span>
            <p class="video-title">Time Expressions and Schedules</p>
            <a class="video-link" href="https://youtu.be/6j3r452hbUA?si=Ii9O1qrCCvq1yynq" target="_blank" rel="noopener" aria-label="Ver video 1.6: Time Expressions">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Fr00BsHUmxU"
              title="Present Simple Practice – Video 1.7"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica del presente simple en inglés con ejercicios"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.7</span>
            <p class="video-title">Present Simple – Practice &amp; Examples</p>
            <a class="video-link" href="https://youtu.be/Fr00BsHUmxU?si=7o3r92rU2XdFyHOj" target="_blank" rel="noopener" aria-label="Ver video 1.7: Present Simple Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/7tLWlIPkMh0"
              title="My Daily Routine – Video 1.8"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés describiendo una rutina diaria completa"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.8</span>
            <p class="video-title">My Daily Routine</p>
            <a class="video-link" href="https://youtu.be/7tLWlIPkMh0?si=s_VeIjKEoLpOhacm" target="_blank" rel="noopener" aria-label="Ver video 1.8: My Daily Routine">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/qaYJICRTei8"
              title="Common Daily Verbs – Video 1.9"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con verbos comunes de rutinas diarias en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.9</span>
            <p class="video-title">Common Daily Verbs</p>
            <a class="video-link" href="https://youtu.be/qaYJICRTei8?si=-prGoUA4PSvSaMGc" target="_blank" rel="noopener" aria-label="Ver video 1.9: Common Daily Verbs">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/7tLWlIPkMh0"
              title="Daily Routine Extended – Video 1.10"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video extendido sobre rutina diaria en inglés con vocabulario adicional"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.10</span>
            <p class="video-title">Daily Routine – Extended</p>
            <a class="video-link" href="https://youtu.be/7tLWlIPkMh0?si=S2mD5Oz7Ywf_yeW8" target="_blank" rel="noopener" aria-label="Ver video 1.10: Daily Routine Extended">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/q4Fp3edXoPo"
              title="Frequency Adverbs in Sentences – Video 1.11"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre el uso de adverbios de frecuencia en oraciones en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.11</span>
            <p class="video-title">Frequency Adverbs in Sentences</p>
            <a class="video-link" href="https://youtu.be/q4Fp3edXoPo?si=i2jySdWMiUvMoLtw" target="_blank" rel="noopener" aria-label="Ver video 1.11: Frequency Adverbs in Sentences">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/zN2ft9UDvIw"
              title="Present Simple Full Lesson – Video 1.12"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Lección completa del presente simple en inglés con ejemplos y ejercicios"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.12</span>
            <p class="video-title">Present Simple – Full Lesson</p>
            <a class="video-link" href="https://youtu.be/zN2ft9UDvIw?si=SmI7FP_FDBiVBvM0" target="_blank" rel="noopener" aria-label="Ver video 1.12: Present Simple Full Lesson">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/kdHYbp5dB6Q"
              title="Routine Vocabulary – Video 1.13"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con vocabulario de rutinas cotidianas en inglés para principiantes"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 1.13</span>
            <p class="video-title">Routine Vocabulary</p>
            <a class="video-link" href="https://youtu.be/kdHYbp5dB6Q?si=KHCV9MUaz2t2qPmX" target="_blank" rel="noopener" aria-label="Ver video 1.13: Routine Vocabulary">▶ Watch on YouTube</a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- PF2 -->
  <section class="section" id="pf2">
    <div class="section-header">
      <div class="section-number">2</div>
      <h2>Propósito Formativo 2 — Free Time &amp; Hobbies</h2>
    </div>
    <div class="section-body">
      <p class="section-desc">
        Habla sobre lo que hacen otras personas en su tiempo libre y cuándo lo hacen. Aprende a relacionar actividades con momentos del día o la semana usando el Presente Simple negativo y preguntas con do/does.
      </p>
      <div class="topics-pills">
        <span class="pill">Present Simple (negative)</span>
        <span class="pill">Do / Does questions</span>
        <span class="pill">Short answers</span>
        <span class="pill">Hobbies &amp; leisure</span>
        <span class="pill">Days of the week</span>
        <span class="pill">in the morning / at night</span>
      </div>
      <div class="videos-grid">

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/zQC8-IuWXeI"
              title="Do / Does Questions – Video 2.1"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo hacer preguntas con do y does en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.1</span>
            <p class="video-title">Do / Does – Questions in English</p>
            <a class="video-link" href="https://youtu.be/zQC8-IuWXeI?si=aw0JQ9C8LgutfNeB" target="_blank" rel="noopener" aria-label="Ver video 2.1: Do/Does Questions">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Q8uM69aN95E"
              title="Present Simple Negative – Video 2.2"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre la forma negativa del presente simple en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.2</span>
            <p class="video-title">Present Simple – Negative Form</p>
            <a class="video-link" href="https://youtu.be/Q8uM69aN95E?si=DqAMNwUUZTUieqxf" target="_blank" rel="noopener" aria-label="Ver video 2.2: Present Simple Negative">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/6aS8yY3ujaI"
              title="Hobbies and Free Time – Video 2.3"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés sobre pasatiempos y actividades de tiempo libre"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.3</span>
            <p class="video-title">Hobbies and Free Time Activities</p>
            <a class="video-link" href="https://youtu.be/6aS8yY3ujaI?si=_E3dr0nclwkTkHyI" target="_blank" rel="noopener" aria-label="Ver video 2.3: Hobbies and Free Time">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/KQnVMMXAl30"
              title="Days of the Week and Times – Video 2.4"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre los días de la semana y momentos del día en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.4</span>
            <p class="video-title">Days of the Week &amp; Times of Day</p>
            <a class="video-link" href="https://youtu.be/KQnVMMXAl30?si=EJF1ugfGMbg1up62" target="_blank" rel="noopener" aria-label="Ver video 2.4: Days of the Week">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/o24tpCah7Q4"
              title="Short Answers Do/Does – Video 2.5"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre respuestas cortas con do y does en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.5</span>
            <p class="video-title">Short Answers with Do / Does</p>
            <a class="video-link" href="https://youtu.be/o24tpCah7Q4?si=ws1YSrRZCspJSxUy" target="_blank" rel="noopener" aria-label="Ver video 2.5: Short Answers Do/Does">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/jC26rSPQbuo"
              title="Free Time Vocabulary – Video 2.6"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con vocabulario de actividades de tiempo libre en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.6</span>
            <p class="video-title">Free Time Vocabulary</p>
            <a class="video-link" href="https://youtu.be/jC26rSPQbuo?si=SZMDld14Fwf4GmZa" target="_blank" rel="noopener" aria-label="Ver video 2.6: Free Time Vocabulary">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/jC26rSPQbuo"
              title="Free Time Vocabulary Extra – Video 2.7"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video adicional con vocabulario de tiempo libre y ocio en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.7</span>
            <p class="video-title">Free Time Vocabulary (Extra)</p>
            <a class="video-link" href="https://youtu.be/jC26rSPQbuo?si=lCc7ONGNLNZwUuVZ" target="_blank" rel="noopener" aria-label="Ver video 2.7: Free Time Extra">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/fUpt_nASmxo"
              title="What do you do in your free time – Video 2.8"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo hablar del tiempo libre en inglés usando do/does"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.8</span>
            <p class="video-title">What do you do in your free time?</p>
            <a class="video-link" href="https://youtu.be/fUpt_nASmxo?si=kynAR1eatg273RTp" target="_blank" rel="noopener" aria-label="Ver video 2.8: What do you do in free time">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/5ChpZ8D0UfU"
              title="Morning and Night Activities – Video 2.9"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre actividades de la mañana y la noche en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.9</span>
            <p class="video-title">Morning and Night Activities</p>
            <a class="video-link" href="https://youtu.be/5ChpZ8D0UfU?si=HIw99ACtuo6praz8" target="_blank" rel="noopener" aria-label="Ver video 2.9: Morning and Night Activities">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/9cFPTQIChUA"
              title="Leisure Activities Vocabulary – Video 2.10"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con vocabulario de actividades de ocio en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.10</span>
            <p class="video-title">Leisure Activities Vocabulary</p>
            <a class="video-link" href="https://youtu.be/9cFPTQIChUA?si=OU7QH4GG5UpeOAk6" target="_blank" rel="noopener" aria-label="Ver video 2.10: Leisure Activities">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/1tsZGkKH25w"
              title="Present Simple Questions Practice – Video 2.11"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica de preguntas en presente simple en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.11</span>
            <p class="video-title">Present Simple – Questions Practice</p>
            <a class="video-link" href="https://youtu.be/1tsZGkKH25w?si=neVkgpvrEljWfISW" target="_blank" rel="noopener" aria-label="Ver video 2.11: Questions Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/5QjpbmeEZ48"
              title="Hobbies Full Lesson – Video 2.12"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Lección completa sobre pasatiempos y tiempo libre en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 2.12</span>
            <p class="video-title">Hobbies – Full Lesson</p>
            <a class="video-link" href="https://youtu.be/5QjpbmeEZ48?si=I-6O5JTnLowAMjPF" target="_blank" rel="noopener" aria-label="Ver video 2.12: Hobbies Full Lesson">▶ Watch on YouTube</a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- PF3 -->
  <section class="section" id="pf3">
    <div class="section-header">
      <div class="section-number">3</div>
      <h2>Propósito Formativo 3 — Can / Can't: Abilities &amp; Permission</h2>
    </div>
    <div class="section-body">
      <p class="section-desc">
        Expresa habilidades y pide o da permiso en situaciones cotidianas. Aprende a reconocer lo que se puede o no se puede hacer usando can y can't.
      </p>
      <div class="topics-pills">
        <span class="pill">Can / Can't</span>
        <span class="pill">Ability &amp; permission</span>
        <span class="pill">Questions with can</span>
        <span class="pill">play the guitar, swim, cook</span>
        <span class="pill">Classroom rules</span>
      </div>
      <div class="videos-grid">

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/_ulG6fKv85g"
              title="Can and Can't – Ability – Video 3.1"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre el uso de can y can't para expresar habilidad en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.1</span>
            <p class="video-title">Can and Can't – Ability</p>
            <a class="video-link" href="https://youtu.be/_ulG6fKv85g?si=hVHR2_-45CERbWu5" target="_blank" rel="noopener" aria-label="Ver video 3.1: Can and Can't Ability">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/fjMHgniNCQc"
              title="Can for Permission – Video 3.2"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre el uso de can para pedir y dar permiso en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.2</span>
            <p class="video-title">Can – Asking and Giving Permission</p>
            <a class="video-link" href="https://youtu.be/fjMHgniNCQc?si=GcMZwoG_57sLORQT" target="_blank" rel="noopener" aria-label="Ver video 3.2: Can for Permission">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/EAFQ9Pj_hSM"
              title="Can and Can't Questions – Video 3.3"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre preguntas y respuestas con can y can't en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.3</span>
            <p class="video-title">Can – Questions and Short Answers</p>
            <a class="video-link" href="https://youtu.be/EAFQ9Pj_hSM?si=MCaHz_hcmK8dDl80" target="_blank" rel="noopener" aria-label="Ver video 3.3: Can Questions">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/3r2yNP4tNa8"
              title="Common Skills in English – Video 3.4"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés sobre habilidades comunes como tocar guitarra, nadar y cocinar"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.4</span>
            <p class="video-title">Common Skills – play, swim, cook...</p>
            <a class="video-link" href="https://www.youtube.com/live/3r2yNP4tNa8?si=t627WygcdJdXgzio" target="_blank" rel="noopener" aria-label="Ver video 3.4: Common Skills">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/JhfmfzE_-RE"
              title="Can/Can't Practice – Video 3.5"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica con can y can't en inglés para expresar habilidad y permiso"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.5</span>
            <p class="video-title">Can / Can't – Practice</p>
            <a class="video-link" href="https://youtu.be/JhfmfzE_-RE?si=edMR5FEzCFNLWRM8" target="_blank" rel="noopener" aria-label="Ver video 3.5: Can Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/_VcYCIAlpOE"
              title="Classroom Rules – Video 3.6"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre reglas del salón de clases y del hogar usando can y can't"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.6</span>
            <p class="video-title">Classroom and Home Rules</p>
            <a class="video-link" href="https://youtu.be/_VcYCIAlpOE?si=M1ywtB-MzsBEWKR0" target="_blank" rel="noopener" aria-label="Ver video 3.6: Classroom Rules">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Y98Don_3dRI"
              title="Can Ability Lesson – Video 3.7"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Lección sobre can para expresar habilidad con ejemplos prácticos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.7</span>
            <p class="video-title">Can – Ability Full Lesson</p>
            <a class="video-link" href="https://youtu.be/Y98Don_3dRI?si=vS9ANBcfaOobVJEX" target="_blank" rel="noopener" aria-label="Ver video 3.7: Can Ability Lesson">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Hl_gwY4x6gA"
              title="Can/Can't Activities – Video 3.8"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con actividades y ejercicios usando can y can't en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.8</span>
            <p class="video-title">Can / Can't – Activities &amp; Exercises</p>
            <a class="video-link" href="https://youtu.be/Hl_gwY4x6gA?si=jf_XDetRxDD3NLGr" target="_blank" rel="noopener" aria-label="Ver video 3.8: Can Activities">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/vZxByqDwNMQ"
              title="Permission Dialogue – Video 3.9"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con diálogos para pedir y dar permiso usando can en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.9</span>
            <p class="video-title">Permission Dialogues</p>
            <a class="video-link" href="https://youtu.be/vZxByqDwNMQ?si=ngNNpP1HJy72DiaE" target="_blank" rel="noopener" aria-label="Ver video 3.9: Permission Dialogues">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/xOXcnpCbr3I"
              title="Can/Can't Review – Video 3.10"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de repaso completo del uso de can y can't en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.10</span>
            <p class="video-title">Can / Can't – Review</p>
            <a class="video-link" href="https://youtu.be/xOXcnpCbr3I?si=NAwDSfi6nfHo8zmj" target="_blank" rel="noopener" aria-label="Ver video 3.10: Can Review">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/zS_fDkN6Xxs"
              title="School Activities – Video 3.11"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre actividades escolares con can y reglas del aula en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.11</span>
            <p class="video-title">School Activities &amp; Rules</p>
            <a class="video-link" href="https://youtu.be/zS_fDkN6Xxs?si=X117K78XiDPBORki" target="_blank" rel="noopener" aria-label="Ver video 3.11: School Activities Rules">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/L8EBdTtgqa8"
              title="Can Full Practice – Video 3.12"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica completa con can para habilidad y permiso en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 3.12</span>
            <p class="video-title">Can – Full Practice</p>
            <a class="video-link" href="https://youtu.be/L8EBdTtgqa8?si=ASYMdstQSz_61c6C" target="_blank" rel="noopener" aria-label="Ver video 3.12: Can Full Practice">▶ Watch on YouTube</a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- PF4 -->
  <section class="section" id="pf4">
    <div class="section-header">
      <div class="section-number">4</div>
      <h2>Propósito Formativo 4 — Describing People, Clothes &amp; Weather</h2>
    </div>
    <div class="section-body">
      <p class="section-desc">
        Describe personas, vestimenta y clima respetando la diversidad y el contexto cultural. Usa el lenguaje para observar sin juzgar, empleando el Present Continuous y adjetivos posesivos.
      </p>
      <div class="topics-pills">
        <span class="pill">Verb to be (review)</span>
        <span class="pill">Possessive adjectives his/her/their</span>
        <span class="pill">Present continuous (descriptions)</span>
        <span class="pill">Physical features &amp; clothing</span>
        <span class="pill">Weather &amp; seasons</span>
        <span class="pill">Weather adjectives</span>
      </div>
      <div class="videos-grid">

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/10ffzPn1rdw"
              title="Describing People – Video 4.1"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video en inglés sobre cómo describir personas físicamente"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.1</span>
            <p class="video-title">Describing People – Physical Appearance</p>
            <a class="video-link" href="https://youtu.be/10ffzPn1rdw?si=3UCo3tmZonTPcXFw" target="_blank" rel="noopener" aria-label="Ver video 4.1: Describing People">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/9p-_NhWuuZQ"
              title="Clothing Vocabulary – Video 4.2"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre vocabulario de ropa y vestimenta en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.2</span>
            <p class="video-title">Clothing Vocabulary</p>
            <a class="video-link" href="https://youtu.be/9p-_NhWuuZQ?si=-03UMFX9hj0fb1z5" target="_blank" rel="noopener" aria-label="Ver video 4.2: Clothing Vocabulary">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/O-pELo5MMkQ"
              title="Weather Vocabulary – Video 4.3"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre vocabulario del clima y tipos de tiempo atmosférico en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.3</span>
            <p class="video-title">Weather Vocabulary &amp; Expressions</p>
            <a class="video-link" href="https://youtu.be/O-pELo5MMkQ?si=uNUvgtGYJnsO9fwT" target="_blank" rel="noopener" aria-label="Ver video 4.3: Weather Vocabulary">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/k0gqw6U_5LA"
              title="Present Continuous Descriptions – Video 4.4"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre el presente continuo para hacer descripciones en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.4</span>
            <p class="video-title">Present Continuous for Descriptions</p>
            <a class="video-link" href="https://youtu.be/k0gqw6U_5LA?si=Je_RCcqzwFQJTx4c" target="_blank" rel="noopener" aria-label="Ver video 4.4: Present Continuous Descriptions">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/8CizVFqoBxs"
              title="Possessive Adjectives – Video 4.5"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre adjetivos posesivos en inglés: his, her y their"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.5</span>
            <p class="video-title">Possessive Adjectives – his, her, their</p>
            <a class="video-link" href="https://youtu.be/8CizVFqoBxs?si=-kG4Ods85IxS_qb5" target="_blank" rel="noopener" aria-label="Ver video 4.5: Possessive Adjectives">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/jni7wpcfn9s"
              title="Seasons of the Year – Video 4.6"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre las estaciones del año y el clima en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.6</span>
            <p class="video-title">Seasons of the Year &amp; Weather</p>
            <a class="video-link" href="https://youtu.be/jni7wpcfn9s?si=CapWDEISCvNn-lBs" target="_blank" rel="noopener" aria-label="Ver video 4.6: Seasons">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/LSq1ySdeqmY"
              title="Describing Clothes – Video 4.7"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo describir ropa y vestimenta en inglés usando adjetivos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.7</span>
            <p class="video-title">Describing Clothes</p>
            <a class="video-link" href="https://youtu.be/LSq1ySdeqmY?si=WNAXchtHVuMCq6KJ" target="_blank" rel="noopener" aria-label="Ver video 4.7: Describing Clothes">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/qfImtPRIRGc"
              title="Verb to Be Review – Video 4.8"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de repaso del verbo to be en inglés con ejemplos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.8</span>
            <p class="video-title">Verb To Be – Review</p>
            <a class="video-link" href="https://youtu.be/qfImtPRIRGc?si=k30smGtuPAyIMKWl" target="_blank" rel="noopener" aria-label="Ver video 4.8: Verb To Be Review">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/lGkxRXamy7Y"
              title="What's the weather like – Video 4.9"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo preguntar y responder sobre el clima en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.9</span>
            <p class="video-title">What's the weather like?</p>
            <a class="video-link" href="https://youtu.be/lGkxRXamy7Y?si=o1j0j6Szw39zCFfP" target="_blank" rel="noopener" aria-label="Ver video 4.9: What's the weather like">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/FbsdPGHeyOo"
              title="Physical Features Vocabulary – Video 4.10"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre vocabulario de características físicas en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.10</span>
            <p class="video-title">Physical Features Vocabulary</p>
            <a class="video-link" href="https://youtu.be/FbsdPGHeyOo?si=rHi7J0UND1ZfGwDq" target="_blank" rel="noopener" aria-label="Ver video 4.10: Physical Features">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/2yz0hmg2hQE"
              title="Adjectives for Weather and Clothes – Video 4.11"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre adjetivos relacionados con el clima y la ropa en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.11</span>
            <p class="video-title">Adjectives for Weather and Clothes</p>
            <a class="video-link" href="https://youtu.be/2yz0hmg2hQE?si=1Uo_jTFuE9ENL2su" target="_blank" rel="noopener" aria-label="Ver video 4.11: Adjectives Weather Clothes">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/TXR4uaBrGIM"
              title="Present Continuous Practice – Video 4.12"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica del presente continuo para hacer descripciones en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.12</span>
            <p class="video-title">Present Continuous – Practice</p>
            <a class="video-link" href="https://youtu.be/TXR4uaBrGIM?si=xCcMmsSUTIErN6xa" target="_blank" rel="noopener" aria-label="Ver video 4.12: Present Continuous Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/BpMicC0AWNE"
              title="Describing People Full – Video 4.13"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Lección completa sobre descripción de personas en inglés con ropa y rasgos físicos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.13</span>
            <p class="video-title">Describing People – Full Lesson</p>
            <a class="video-link" href="https://youtu.be/BpMicC0AWNE?si=7-CtGKNbU_nOUWuS" target="_blank" rel="noopener" aria-label="Ver video 4.13: Describing People Full">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/x26avfZR5XI"
              title="Weather Conversation – Video 4.14"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video con conversación sobre el clima en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.14</span>
            <p class="video-title">Weather – Conversation Practice</p>
            <a class="video-link" href="https://youtu.be/x26avfZR5XI?si=tl3Nm8C_J8lpEKgc" target="_blank" rel="noopener" aria-label="Ver video 4.14: Weather Conversation">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/QPdZ38r8lGU"
              title="Possessive Adjectives Practice – Video 4.15"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica de adjetivos posesivos en inglés con ejemplos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.15</span>
            <p class="video-title">Possessive Adjectives – Practice</p>
            <a class="video-link" href="https://youtu.be/QPdZ38r8lGU?si=g-7dNJEheAo2VyVV" target="_blank" rel="noopener" aria-label="Ver video 4.15: Possessive Adjectives Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/JBfJKA7EUug"
              title="Clothes and Seasons – Video 4.16"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre ropa apropiada para cada estación del año en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.16</span>
            <p class="video-title">Clothes and Seasons</p>
            <a class="video-link" href="https://youtu.be/JBfJKA7EUug?si=AJlS61DU1PzsP2cm" target="_blank" rel="noopener" aria-label="Ver video 4.16: Clothes and Seasons">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/F4-z7yl5pTI"
              title="Cultural Diversity and Descriptions – Video 4.17"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre diversidad cultural y cómo describir personas con respeto en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.17</span>
            <p class="video-title">Cultural Diversity &amp; Respectful Descriptions</p>
            <a class="video-link" href="https://youtu.be/F4-z7yl5pTI?si=h9Nu16LFQe-MI0yS" target="_blank" rel="noopener" aria-label="Ver video 4.17: Cultural Diversity">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/JDgExp6JZAA"
              title="Describing Appearance Review – Video 4.18"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de repaso sobre descripción de apariencia física y vestimenta en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 4.18</span>
            <p class="video-title">Describing Appearance – Review</p>
            <a class="video-link" href="https://youtu.be/JDgExp6JZAA?si=VVM2zDVm5Qozxuo1" target="_blank" rel="noopener" aria-label="Ver video 4.18: Describing Appearance Review">▶ Watch on YouTube</a>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- PF5 -->
  <section class="section" id="pf5">
    <div class="section-header">
      <div class="section-number">5</div>
      <h2>Propósito Formativo 5 — Comparatives</h2>
    </div>
    <div class="section-body">
      <p class="section-desc">
        Compara personas, lugares y objetos en contextos cercanos, usando adjetivos para expresar diferencias con respeto. Aprende comparativos de una y dos sílabas.
      </p>
      <div class="topics-pills">
        <span class="pill">Comparatives (bigger than)</span>
        <span class="pill">more interesting than</span>
        <span class="pill">1- and 2-syllable adjectives</span>
        <span class="pill">People, places &amp; objects</span>
        <span class="pill">Preferences &amp; choices</span>
      </div>
      <div class="videos-grid">

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/81mDpzz4rrE"
              title="Comparative Adjectives – Video 5.1"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video introductorio sobre adjetivos comparativos en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.1</span>
            <p class="video-title">Comparative Adjectives – Introduction</p>
            <a class="video-link" href="https://youtu.be/81mDpzz4rrE?si=hQi5oV9YpI_99OaY" target="_blank" rel="noopener" aria-label="Ver video 5.1: Comparative Adjectives">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/AQI0s6i6o1k"
              title="Bigger Than – One Syllable – Video 5.2"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre comparativos con adjetivos de una sílaba en inglés, como bigger than"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.2</span>
            <p class="video-title">Bigger Than – One-Syllable Adjectives</p>
            <a class="video-link" href="https://youtu.be/AQI0s6i6o1k?si=CTPEhlJVM7g9mqS7" target="_blank" rel="noopener" aria-label="Ver video 5.2: Bigger Than One Syllable">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/x2_-XmYDH04"
              title="More Interesting Than – Video 5.3"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre comparativos con adjetivos de dos sílabas como more interesting en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.3</span>
            <p class="video-title">More Interesting Than – Two-Syllable Adjectives</p>
            <a class="video-link" href="https://youtu.be/x2_-XmYDH04?si=-EtG5cSv71e6FKWw" target="_blank" rel="noopener" aria-label="Ver video 5.3: More Interesting Than">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/IE2PnyNAgFI"
              title="Comparatives Practice – Video 5.4"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de práctica de comparativos en inglés con ejemplos de personas y objetos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.4</span>
            <p class="video-title">Comparatives – Practice &amp; Examples</p>
            <a class="video-link" href="https://youtu.be/IE2PnyNAgFI?si=FfziEseGgj8Vs5jb" target="_blank" rel="noopener" aria-label="Ver video 5.4: Comparatives Practice">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/LwygDyu72Ew"
              title="Comparing People and Places – Video 5.5"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo comparar personas y lugares en inglés usando comparativos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.5</span>
            <p class="video-title">Comparing People and Places</p>
            <a class="video-link" href="https://youtu.be/LwygDyu72Ew?si=pA8FMD9AWjPAmgOl" target="_blank" rel="noopener" aria-label="Ver video 5.5: Comparing People and Places">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Mvt3Xjp3TyU"
              title="Comparatives Full Lesson – Video 5.6"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Lección completa de adjetivos comparativos en inglés con reglas y ejemplos"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.6</span>
            <p class="video-title">Comparative Adjectives – Full Lesson</p>
            <a class="video-link" href="https://youtu.be/Mvt3Xjp3TyU?si=rpZAeIoKoPp56uQq" target="_blank" rel="noopener" aria-label="Ver video 5.6: Comparatives Full Lesson">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/Ahj8Vr6MUBA"
              title="Preferences and Comparisons – Video 5.7"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video sobre cómo expresar preferencias y comparaciones en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.7</span>
            <p class="video-title">Expressing Preferences &amp; Comparisons</p>
            <a class="video-link" href="https://youtu.be/Ahj8Vr6MUBA?si=tVjAv9QpJJDiFDpz" target="_blank" rel="noopener" aria-label="Ver video 5.7: Preferences and Comparisons">▶ Watch on YouTube</a>
          </div>
        </div>

        <div class="video-card">
          <div class="video-thumb">
            <iframe src="https://www.youtube.com/embed/vkARosI9hCk"
              title="Comparatives Review – Video 5.8"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen loading="lazy"
              alt="Video de repaso completo de adjetivos comparativos en inglés"></iframe>
          </div>
          <div class="video-info">
            <span class="video-label">Video 5.8</span>
            <p class="video-title">Comparatives – Full Review</p>
            <a class="video-link" href="https://youtu.be/vkARosI9hCk?si=vSt90Ri_d9ZV4063" target="_blank" rel="noopener" aria-label="Ver video 5.8: Comparatives Full Review">▶ Watch on YouTube</a>
          </div>
        </div>

      </div>
    </div>
  </section>

</main>
