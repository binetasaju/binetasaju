<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bineta Saju — Spider-Verse Developer Profile</title>
  <style>
    :root {
      --bg: #060b1e;
      --bg-card: rgba(15, 29, 69, 0.55);
      --border: rgba(225, 29, 72, 0.35);
      --red: #e11d48;
      --blue: #3b82f6;
      --gold: #facc15;
      --text: #f1f5f9;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: radial-gradient(circle at top right, #162454 0%, var(--bg) 55%, #040714 100%);
      color: var(--text);
      line-height: 1.65;
      min-height: 100vh;
    }

    .container {
      max-width: 860px;
      margin: 0 auto;
      padding: 36px 96px 72px 24px;
    }

    .banner {
      width: 100%;
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid var(--border);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.45);
      margin-bottom: 24px;
      background: #060b1e;
    }

    .hero {
      text-align: center;
      margin-bottom: 32px;
    }

    h1 {
      font-size: 2.4rem;
      margin: 0 0 8px;
      letter-spacing: 0.5px;
    }

    .subtitle {
      font-style: italic;
      color: #cbd5e1;
      margin: 0 0 8px;
    }

    .tagline {
      color: var(--gold);
      font-size: 0.98rem;
      margin: 0;
    }

    hr {
      border: none;
      border-top: 1px solid rgba(148, 163, 184, 0.2);
      margin: 28px 0;
    }

    h2 {
      font-size: 1.45rem;
      margin: 34px 0 14px;
      padding-bottom: 6px;
      border-bottom: 1px solid rgba(225, 29, 72, 0.3);
    }

    h3 {
      font-size: 1.15rem;
      margin: 20px 0 8px;
    }

    a {
      color: #60a5fa;
      text-decoration: none;
    }

    a:hover {
      color: var(--red);
      text-decoration: underline;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid rgba(59, 130, 246, 0.22);
      border-radius: 12px;
      padding: 16px 20px;
      margin-bottom: 16px;
      backdrop-filter: blur(6px);
    }

    .card h3 {
      margin-top: 0;
    }

    .tech {
      font-size: 0.92rem;
      color: #cbd5e1;
      margin-bottom: 0;
    }

    ul {
      padding-left: 20px;
      margin: 8px 0;
    }

    li {
      margin: 6px 0;
    }

    .toolkit p {
      margin: 8px 0;
    }

    .connect,
    .footer-note {
      text-align: center;
    }

    .footer-note {
      margin-top: 24px;
      color: var(--muted);
      font-style: italic;
    }

    /* Scroll-Slinging Spider-Man Rig */
    #spidey-rig {
      position: fixed;
      top: 0;
      right: 24px;
      width: 64px;
      height: 100vh;
      pointer-events: none;
      z-index: 9999;
    }

    #spidey-web {
      position: absolute;
      top: 0;
      left: 50%;
      width: 2px;
      height: 22px;
      transform: translateX(-50%);
      background: linear-gradient(to bottom, rgba(255, 255, 255, 0.35), #f8fafc);
      box-shadow: 0 0 6px rgba(255, 255, 255, 0.55);
    }

    #spidey-character {
      position: absolute;
      top: 16px;
      left: 0;
      width: 64px;
      height: 72px;
      transform-origin: 32px 6px;
      will-change: transform;
      filter: drop-shadow(0 6px 10px rgba(0, 0, 0, 0.5));
    }

    @media (max-width: 640px) {
      .container {
        padding: 24px 72px 56px 16px;
      }

      #spidey-rig {
        right: 8px;
      }
    }
  </style>
</head>
<body>
  <!-- Scroll-Slinging Spider-Man -->
  <div id="spidey-rig" aria-hidden="true">
    <div id="spidey-web"></div>
    <svg id="spidey-character" viewBox="0 0 64 72" xmlns="http://www.w3.org/2000/svg">
      <!-- Arm holding web -->
      <path d="M 37 28 L 32 6" stroke="#e11d48" stroke-width="5.5" stroke-linecap="round" />
      <circle cx="32" cy="6" r="3" fill="#e11d48" stroke="#0f172a" stroke-width="1.2" />

      <!-- Legs in crouch/rappel pose -->
      <path d="M 27 46 L 15 54 L 22 65" fill="none" stroke="#1d4ed8" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round" />
      <path d="M 37 46 L 48 52 L 42 64" fill="none" stroke="#1d4ed8" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round" />
      <path d="M 19 60 L 22 65" stroke="#e11d48" stroke-width="5.5" stroke-linecap="round" />
      <path d="M 45 59 L 42 64" stroke="#e11d48" stroke-width="5.5" stroke-linecap="round" />

      <!-- Torso -->
      <rect x="24" y="29" width="16" height="19" rx="6" fill="#1d4ed8" stroke="#0f172a" stroke-width="1.5" />
      <path d="M 25 30 Q 32 37 39 30 L 37 41 L 27 41 Z" fill="#e11d48" />
      <circle cx="32" cy="36" r="2" fill="#0f172a" />

      <!-- Left arm -->
      <path d="M 24 34 L 13 39 L 10 32" fill="none" stroke="#e11d48" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />

      <!-- Mask / Head -->
      <ellipse cx="32" cy="21" rx="10.5" ry="11.5" fill="#e11d48" stroke="#0f172a" stroke-width="1.6" />
      <path d="M 32 10 L 32 32 M 22 21 L 42 21 M 24 13 L 40 29 M 40 13 L 24 29" stroke="#0f172a" stroke-width="0.6" opacity="0.45" />
      <path d="M 24 19 Q 27 24.5 30.5 22 Q 28 17 24 19 Z" fill="#ffffff" stroke="#0f172a" stroke-width="1.2" />
      <path d="M 40 19 Q 37 24.5 33.5 22 Q 36 17 40 19 Z" fill="#ffffff" stroke="#0f172a" stroke-width="1.2" />
    </svg>
  </div>

  <main class="container">
    <!-- Spider-Man Night City Banner -->
    <div class="banner">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 220" width="100%" role="img" aria-label="Spider-Man swinging through a night city">
        <defs>
          <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#060b1e" />
            <stop offset="100%" stop-color="#0f1d45" />
          </linearGradient>
          <style>
            .swing {
              transform-origin: 450px -40px;
              animation: webSwing 4.5s ease-in-out infinite;
            }
            @keyframes webSwing {
              0%   { transform: rotate(26deg); }
              50%  { transform: rotate(-26deg); }
              100% { transform: rotate(26deg); }
            }
            .twinkle {
              animation: blink 3s ease-in-out infinite alternate;
            }
            @keyframes blink {
              0% { opacity: 0.3; }
              100% { opacity: 1; }
            }
          </style>
        </defs>
        <rect width="900" height="220" fill="url(#sky)" />
        <g fill="#f8fafc">
          <circle class="twinkle" cx="80" cy="36" r="1.5" />
          <circle cx="190" cy="24" r="1.2" opacity="0.7" />
          <circle class="twinkle" cx="320" cy="42" r="1.6" />
          <circle cx="560" cy="28" r="1.3" opacity="0.8" />
          <circle class="twinkle" cx="720" cy="38" r="1.6" />
          <circle cx="830" cy="22" r="1.2" opacity="0.7" />
        </g>
        <g fill="#09122c">
          <rect x="0" y="105" width="75" height="115" />
          <rect x="85" y="75" width="90" height="145" />
          <rect x="185" y="120" width="70" height="100" />
          <rect x="265" y="65" width="95" height="155" />
          <rect x="370" y="95" width="80" height="125" />
          <rect x="460" y="55" width="105" height="165" />
          <rect x="575" y="110" width="75" height="110" />
          <rect x="660" y="70" width="95" height="150" />
          <rect x="765" y="95" width="135" height="125" />
        </g>
        <g fill="#facc15" opacity="0.85">
          <rect x="102" y="92" width="10" height="12" rx="1" />
          <rect x="122" y="92" width="10" height="12" rx="1" />
          <rect x="142" y="116" width="10" height="12" rx="1" />
          <rect x="282" y="84" width="10" height="12" rx="1" />
          <rect x="310" y="84" width="10" height="12" rx="1" />
          <rect x="282" y="110" width="10" height="12" rx="1" />
          <rect x="480" y="76" width="12" height="14" rx="1" />
          <rect x="510" y="76" width="12" height="14" rx="1" />
          <rect x="510" y="104" width="12" height="14" rx="1" />
          <rect x="680" y="90" width="10" height="12" rx="1" />
          <rect x="706" y="114" width="10" height="12" rx="1" />
          <rect x="790" y="114" width="10" height="12" rx="1" />
          <rect x="820" y="114" width="10" height="12" rx="1" />
        </g>
        <g class="swing">
          <line x1="450" y1="-40" x2="450" y2="112" stroke="#e2e8f0" stroke-width="2" />
          <g transform="translate(418, 106)">
            <path d="M 36 28 L 32 6" stroke="#e11d48" stroke-width="5" stroke-linecap="round" />
            <path d="M 27 46 L 16 54 L 22 64" fill="none" stroke="#1d4ed8" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M 37 46 L 47 52 L 42 63" fill="none" stroke="#1d4ed8" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M 19 59 L 22 64" stroke="#e11d48" stroke-width="5" stroke-linecap="round" />
            <path d="M 45 58 L 42 63" stroke="#e11d48" stroke-width="5" stroke-linecap="round" />
            <rect x="24" y="29" width="16" height="19" rx="6" fill="#1d4ed8" stroke="#0f172a" stroke-width="1.5" />
            <path d="M 25 30 Q 32 37 39 30 L 37 41 L 27 41 Z" fill="#e11d48" />
            <path d="M 24 34 L 13 38 L 10 31" fill="none" stroke="#e11d48" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" />
            <ellipse cx="32" cy="21" rx="10" ry="11" fill="#e11d48" stroke="#0f172a" stroke-width="1.5" />
            <path d="M 24 19 Q 27 24 30 22 Q 28 17 24 19 Z" fill="#ffffff" stroke="#0f172a" stroke-width="1" />
            <path d="M 40 19 Q 37 24 34 22 Q 36 17 40 19 Z" fill="#ffffff" stroke="#0f172a" stroke-width="1" />
          </g>
        </g>
      </svg>
    </div>

    <header class="hero">
      <h1>Bineta Saju</h1>
      <p class="subtitle">Full-stack developer · AI explorer · Turning ideas into useful products</p>
      <p class="tagline">🕸️ Spinning code · ⚡ Learning every day · 🏙️ Swinging through open source</p>
    </header>

    <hr />

    <section>
      <h2>🕷️ A little about me</h2>
      <p>Hey! I'm <strong>Bineta</strong>, a Computer Science undergraduate and full-stack developer who enjoys turning ideas into practical applications.</p>
      <ul>
        <li>⚡ Interested in AI-powered applications, full-stack development, and fintech.</li>
        <li>🕸️ Currently building <strong>Billy</strong>, an AI-powered bill-splitting mobile app.</li>
        <li>🦾 Exploring Agentic AI, automation, and intelligent workflows.</li>
        <li>🏙️ Campus Lead at TinkerHub Foundation, supporting a community of 800+ tech learners.</li>
        <li>🎯 I believe the best way to learn is to build, experiment, and keep improving.</li>
      </ul>
    </section>

    <section>
      <h2>💥 Things I've built</h2>

      <article class="card">
        <h3>💳 <a href="https://github.com/binetasaju/billy">Billy — AI-Powered Bill Splitting App</a></h3>
        <p>A mobile app in development that digitizes restaurant receipts using OCR and helps friends split expenses item by item.</p>
        <ul>
          <li>📷 Receipt scanning and item extraction.</li>
          <li>🔢 Item-level expense splitting and tax distribution.</li>
          <li>🤝 Payer management and contact integration workflows.</li>
        </ul>
        <p class="tech"><strong>Tech:</strong> React Native · Expo · TypeScript · OCR</p>
      </article>

      <article class="card">
        <h3>📡 <a href="https://github.com/binetasaju/Smart_Task">SmartTask — AI-Driven Administrative Dashboard</a></h3>
        <p>A full-stack application that converts meeting audio into structured tasks using Deepgram and Gemini AI, with a React dashboard for task management.</p>
        <ul>
          <li>🎙️ Meeting audio transcription.</li>
          <li>🧠 AI-powered task extraction.</li>
          <li>🗃️ Database-backed task management.</li>
        </ul>
        <p class="tech"><strong>Tech:</strong> React · Node.js · Deepgram · Gemini AI · Neon PostgreSQL</p>
      </article>

      <article class="card">
        <h3>📸 <a href="https://github.com/binetasaju/mern-image-search">Image Search Website</a></h3>
        <p>A MERN-stack image discovery app using the Unsplash API, with responsive UI theming and personal image collections.</p>
        <ul>
          <li>🔍 Real-time image search.</li>
          <li>🎭 Dynamic UI theming.</li>
          <li>🗂️ Personal image collection management.</li>
        </ul>
        <p class="tech"><strong>Tech:</strong> React · Node.js · Express.js · MongoDB · Tailwind CSS</p>
      </article>

      <article class="card">
        <h3>🧬 <a href="https://github.com/binetasaju/skill-tracker-final">Skill Tracker System</a></h3>
        <p>A web application for managing student skill records and validating teacher credentials, including certificate upload and verification.</p>
        <p class="tech"><strong>Tech:</strong> HTML · CSS · JavaScript · SQLite</p>
      </article>
    </section>

    <section class="toolkit">
      <h2>⚙️ My developer toolkit</h2>
      <p><strong>Languages:</strong> JavaScript · TypeScript · Python · C · SQL</p>
      <p><strong>Frontend:</strong> React.js · HTML · CSS · Tailwind CSS</p>
      <p><strong>Backend &amp; databases:</strong> Node.js · PostgreSQL · MySQL · MongoDB · SQLite</p>
      <p><strong>AI &amp; automation:</strong> Gemini AI · OCR · Deepgram · Automation Anywhere · UiPath</p>
      <p><strong>Tools &amp; design:</strong> Git · GitHub · Figma · Canva</p>
    </section>

    <section>
      <h2>🦸‍♀️ Beyond the code</h2>

      <div class="card">
        <h3>🏙️ Campus Lead — TinkerHub Foundation</h3>
        <p><em>2025–2026</em></p>
        <ul>
          <li>🕸️ Helped grow a technology-learning community of 800+ members.</li>
          <li>⚡ Curated and led 32+ workshops on full-stack development, machine learning, Git, and open source.</li>
          <li>🤝 Encouraged collaborative learning and experimentation.</li>
        </ul>
      </div>

      <div class="card">
        <h3>🏅 A few milestones</h3>
        <ul>
          <li>🥇 First Prize — Logo Design, IEEE SB GECW.</li>
          <li>💥 Finalist — Lumira: “She Deserves Better,” IEEE WIE MITS.</li>
          <li>🌍 Participated in the Indic Wikimedia Hackathon, Kochi.</li>
          <li>🦾 Agentic AI internship at Finesse Direct, exploring RPA workflows and intelligent automation.</li>
        </ul>
      </div>
    </section>

    <section>
      <h2>🚨 Currently working on</h2>
      <ul>
        <li>🕸️ Building and refining Billy.</li>
        <li>⚡ Deepening my full-stack and TypeScript skills.</li>
        <li>🧠 Exploring practical AI and automation use cases.</li>
        <li>🕷️ Learning through projects, collaboration, and open source.</li>
      </ul>
    </section>

    <section>
      <h2>📡 Let's connect</h2>
      <p class="connect">
        <a href="https://www.linkedin.com/in/bineta-saju">LinkedIn</a> ·
        <a href="mailto:binetasaju@gmail.com">Email</a> ·
        <a href="https://github.com/binetasaju">GitHub</a>
      </p>
      <p class="footer-note">🕷️ Keep building. Keep learning. Swing through your own corner of the city. 🕸️</p>
    </section>
  </main>

  <script>
    (() => {
      const web = document.getElementById("spidey-web");
      const spidey = document.getElementById("spidey-character");
      const restOffset = 16;

      let currentY = 0;
      let targetY = 0;

      function updateTarget() {
        const scrollable = document.documentElement.scrollHeight - window.innerHeight;
        const progress = scrollable > 0 ? Math.min(1, Math.max(0, window.scrollY / scrollable)) : 0;
        const maxDrop = Math.max(80, window.innerHeight - 110);
        targetY = progress * maxDrop;
      }

      function animate() {
        const velocity = targetY - currentY;
        currentY += velocity * 0.14;
        const tilt = Math.max(-14, Math.min(14, velocity * 0.3));

        web.style.height = `${restOffset + currentY + 6}px`;
        spidey.style.transform = `translateY(${currentY}px) rotate(${tilt}deg)`;

        requestAnimationFrame(animate);
      }

      window.addEventListener("scroll", updateTarget, { passive: true });
      window.addEventListener("resize", updateTarget);
      updateTarget();
      animate();
    })();
  </script>
</body>
</html>
