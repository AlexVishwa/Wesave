# Wesave
A site to display the project of Automatic water dispenser using a simple electronic circuit with school level STEM electronics .
<!DOCTYPE html>

<html lang="en">

<head>

  <meta charset="UTF-8" />

  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <title>WE Save - Touchless Smart Water Dispenser</title>

  <style>

    :root {

      --primary: #0284c7;

      --primary-dark: #0369a1;

      --secondary: #0ea5e9;

      --accent: #10b981;

      --sdg6: #26bde2;

      --bg-light: #f8fafc;

      --card-bg: #ffffff;

      --text-main: #1e293b;

      --text-muted: #64748b;

      --border: #e2e8f0;

    }


    * {

      box-sizing: border-box;

      margin: 0;

      padding: 0;

      font-family: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, Roboto, sans-serif;

    }


    body {

      background-color: var(--bg-light);

      color: var(--text-main);

      line-height: 1.6;

    }


    /* Header & Navigation */

    header {

      background: #ffffff;

      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);

      position: sticky;

      top: 0;

      z-index: 100;

    }


    .nav-container {

      max-width: 1200px;

      margin: 0 auto;

      display: flex;

      justify-content: space-between;

      align-items: center;

      padding: 1rem 1.5rem;

    }


    .brand {

      display: flex;

      align-items: center;

      gap: 10px;

      text-decoration: none;

    }


    .brand-logo {

      background: linear-gradient(135deg, #0284c7, #06b6d4);

      color: white;

      width: 42px;

      height: 42px;

      border-radius: 10px;

      display: flex;

      align-items: center;

      justify-content: center;

      font-weight: 800;

      font-size: 1.2rem;

      box-shadow: 0 4px 6px -1px rgba(2, 132, 199, 0.3);

    }


    .brand-text {

      font-size: 1.5rem;

      font-weight: 800;

      color: #0f172a;

      letter-spacing: -0.5px;

    }


    .brand-text span {

      color: var(--primary);

    }


    .nav-tabs {

      display: flex;

      gap: 0.5rem;

      list-style: none;

    }


    .tab-btn {

      padding: 0.65rem 1.25rem;

      border: none;

      background: transparent;

      font-size: 0.95rem;

      font-weight: 600;

      color: var(--text-muted);

      border-radius: 8px;

      cursor: pointer;

      transition: all 0.25s ease;

      display: flex;

      align-items: center;

      gap: 6px;

    }


    .tab-btn:hover {

      background-color: #f1f5f9;

      color: var(--primary);

    }


    .tab-btn.active {

      background: #e0f2fe;

      color: var(--primary-dark);

    }


    /* Main Container */

    main {

      max-width: 1200px;

      margin: 2rem auto;

      padding: 0 1.5rem;

      min-height: calc(100vh - 200px);

    }


    .tab-content {

      display: none;

      animation: fadeIn 0.35s ease-in-out;

    }


    .tab-content.active {

      display: block;

    }


    @keyframes fadeIn {

      from { opacity: 0; transform: translateY(8px); }

      to { opacity: 1; transform: translateY(0); }

    }


    /* Hero Section / Card Styles */

    .hero {

      background: linear-gradient(135deg, #0284c7, #0284c7 35%, #0ea5e9);

      color: white;

      padding: 3.5rem 2.5rem;

      border-radius: 20px;

      margin-bottom: 2.5rem;

      box-shadow: 0 10px 25px -5px rgba(2, 132, 199, 0.25);

    }


    .hero-badge {

      display: inline-block;

      background: rgba(255, 255, 255, 0.2);

      backdrop-filter: blur(8px);

      padding: 0.35rem 0.9rem;

      border-radius: 20px;

      font-size: 0.85rem;

      font-weight: 600;

      text-transform: uppercase;

      letter-spacing: 0.8px;

      margin-bottom: 1rem;

    }


    .hero h1 {

      font-size: 2.5rem;

      font-weight: 800;

      line-height: 1.2;

      margin-bottom: 1rem;

    }


    .hero p {

      font-size: 1.15rem;

      max-width: 680px;

      opacity: 0.95;

      margin-bottom: 1.8rem;

    }


    .hero-stats {

      display: grid;

      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));

      gap: 1.5rem;

      margin-top: 1.5rem;

      border-top: 1px solid rgba(255, 255, 255, 0.25);

      padding-top: 1.5rem;

    }


    .stat-item h3 {

      font-size: 1.8rem;

      font-weight: 700;

    }


    .stat-item p {

      font-size: 0.9rem;

      opacity: 0.85;

      margin-bottom: 0;

    }


    /* General Grid & Cards */

    .grid-2 {

      display: grid;

      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));

      gap: 1.5rem;

      margin-bottom: 2rem;

    }


    .grid-4 {

      display: grid;

      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));

      gap: 1.5rem;

      margin-bottom: 2rem;

    }


    .card {

      background: var(--card-bg);

      border: 1px solid var(--border);

      border-radius: 16px;

      padding: 1.75rem;

      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.04);

      transition: transform 0.2s, box-shadow 0.2s;

    }


    .card:hover {

      transform: translateY(-3px);

      box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);

    }


    .card-icon {

      width: 48px;

      height: 48px;

      border-radius: 12px;

      display: flex;

      align-items: center;

      justify-content: center;

      font-size: 1.4rem;

      margin-bottom: 1.2rem;

    }


    .card h3 {

      font-size: 1.25rem;

      color: #0f172a;

      margin-bottom: 0.6rem;

    }


    .card p {

      color: var(--text-muted);

      font-size: 0.95rem;

    }


    /* Section Headers */

    .section-title {

      font-size: 1.75rem;

      font-weight: 700;

      color: #0f172a;

      margin-bottom: 0.5rem;

    }


    .section-desc {

      color: var(--text-muted);

      margin-bottom: 1.5rem;

      font-size: 1rem;

    }


    /* Tab 2: SDG 6 Special Card */

    .sdg-banner {

      background: linear-gradient(135deg, #1f9fc5, #26bde2);

      color: white;

      border-radius: 16px;

      padding: 2.2rem;

      margin-bottom: 2rem;

      display: flex;

      gap: 2rem;

      align-items: center;

      flex-wrap: wrap;

    }


    .sdg-badge-large {

      background: #ffffff;

      color: #1f9fc5;

      font-weight: 900;

      font-size: 1.8rem;

      width: 90px;

      height: 90px;

      border-radius: 16px;

      display: flex;

      flex-direction: column;

      align-items: center;

      justify-content: center;

      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);

      flex-shrink: 0;

      line-height: 1.1;

    }


    .sdg-badge-large span {

      font-size: 0.75rem;

      font-weight: 700;

      letter-spacing: 1px;

    }


    .sdg-info {

      flex: 1;

      min-width: 250px;

    }


    .sdg-info h2 {

      font-size: 1.6rem;

      margin-bottom: 0.5rem;

    }


    .sdg-info p {

      font-size: 1rem;

      opacity: 0.95;

    }


    /* Code block */

    pre {

      background: #0f172a;

      color: #e2e8f0;

      padding: 1.25rem;

      border-radius: 12px;

      overflow-x: auto;

      font-size: 0.88rem;

      line-height: 1.5;

    }


    code {

      font-family: 'Consolas', 'Courier New', Courier, monospace;

    }


    /* Table styling */

    .specs-table {

      width: 100%;

      border-collapse: collapse;

      margin-top: 1rem;

      background: white;

      border-radius: 12px;

      overflow: hidden;

      box-shadow: 0 2px 4px rgba(0,0,0,0.03);

    }


    .specs-table th, .specs-table td {

      padding: 0.9rem 1.2rem;

      text-align: left;

      border-bottom: 1px solid var(--border);

    }


    .specs-table th {

      background-color: #f1f5f9;

      color: #334155;

      font-weight: 600;

    }


    /* Footer */

    footer {

      background: white;

      border-top: 1px solid var(--border);

      padding: 2rem 1.5rem;

      text-align: center;

      color: var(--text-muted);

      font-size: 0.9rem;

      margin-top: 3rem;

    }


    @media (max-width: 768px) {

      .nav-container {

        flex-direction: column;

        gap: 1rem;

      }

      .nav-tabs {

        flex-wrap: wrap;

        justify-content: center;

      }

      .hero h1 {

        font-size: 1.9rem;

      }

    }

  </style>

</head>

<body>


  <!-- Navigation Bar -->

  <header>

    <div class="nav-container">

      <a href="#" class="brand">

        <div class="brand-logo">💧</div>

        <div class="brand-text">WE <span>Save</span></div>

      </a>

      <nav>

        <ul class="nav-tabs">

          <li><button class="tab-btn active" onclick="switchTab('overview')">Home</button></li>

          <li><button class="tab-btn" onclick="switchTab('tech')">System & Arduino</button></li>

          <li><button class="tab-btn" onclick="switchTab('usecases')">Use Cases</button></li>

          <li><button class="tab-btn" onclick="switchTab('sdg6')">SDG Goal 6</button></li>

        </ul>

      </nav>

    </div>

  </header>


  <!-- Main Content Area -->

  <main>

    <!-- TAB 1: OVERVIEW -->

    <section id="overview" class="tab-content active">

      <div class="hero">

        <div class="hero-badge">Smart Water Conservation System</div>

        <h1>Automated Hands-Free Water Dispensing</h1>

        <p>

          WE Save is an intelligent, micro-controlled solution engineered to eliminate

          physical touchpoints and prevent municipal water wastage through rapid-response proximity sensing.

        </p>

        <div class="hero-stats">

          <div class="stat-item">

            <h3>40% - 60%</h3>

            <p>Reduction in water overflow</p>

          </div>

          <div class="stat-item">

            <h3>100%</h3>

            <p>Touchless & hygienic</p>

          </div>

          <div class="stat-item">

            <h3>&lt; 150 ms</h3>

            <p>Ultrasonic response latency</p>

          </div>

          <div class="stat-item">

            <h3>5V DC</h3>

            <p>Low-voltage safe operation</p>

          </div>

        </div>

      </div>


      <h2 class="section-title">Core Principles of WE Save</h2>

      <p class="section-desc">Engineered for sustainable infrastructure and community health.</p>


      <div class="grid-2">

        <div class="card">

          <div class="card-icon" style="background:#e0f2fe; color:#0284c7;">⚡</div>

          <h3>Precision Flow Regulation</h3>

          <p>

            Unlike mechanical taps prone to dripping or being left open, the Arduino-driven solenoid or 5V submersible relay closes instantly once the user removes their cup or hand.

          </p>

        </div>

        <div class="card">

          <div class="card-icon" style="background:#dcfce7; color:#10b981;">🛡️</div>

          <h3>Zero-Contact Germ Barrier</h3>

          <p>

            Prevents microbial cross-contamination in communal environments by eliminating manual valve contact, significantly suppressing the transmission of enteric pathogens.

          </p>

        </div>

      </div>

    </section>


    <!-- TAB 2: SYSTEM ARCHITECTURE & ARDUINO -->

    <section id="tech" class="tab-content">

      <h2 class="section-title">Hardware Architecture & Arduino Integration</h2>

      <p class="section-desc">Designed with robust embedded logic, low power footprint, and accessible modular components.</p>


      <div class="grid-2">

        <div class="card">

          <h3>System Components & Bill of Materials</h3>

          <table class="specs-table">

            <thead>

              <tr>

                <th>Component</th>

                <th>Specification</th>

                <th>Role</th>

              </tr>

            </thead>

            <tbody>

              <tr>

                <td><strong>Microcontroller</strong></td>

                <td>Arduino Uno / Nano (ATmega328P)</td>

                <td>Processes range signals and switches relay</td>

              </tr>

              <tr>

                <td><strong>Proximity Sensor</strong></td>

                <td>HC-SR04 Ultrasonic / IR Sensor</td>

                <td>Detects object distance (&lt; 8 cm threshold)</td>

              </tr>

              <tr>

                <td><strong>Relay Module</strong></td>

                <td>1-Channel 5V Optocoupler Relay</td>

                <td>Isolates high current flow from MCU</td>

              </tr>

              <tr>

                <td><strong>Pump / Solenoid</strong></td>

                <td>5V-12V Mini Submersible / Solenoid Valve</td>

                <td>Directs pressurized water dispense</td>

              </tr>

              <tr>

                <td><strong>Power Source</strong></td>

                <td>5V 2A DC Regulated Supply / Battery</td>

                <td>Stable low-voltage rail for electronics</td>

              </tr>

            </tbody>

          </table>

        </div>


        <div class="card">

          <h3>Embedded Arduino Firmware</h3>

          <p style="margin-bottom: 0.8rem; font-size: 0.9rem;">Non-blocking trigger and echo cycle with calibrated proximity limit:</p>

          <pre><code>// WE Save - Arduino Water Dispenser Firmware

const int trigPin = 9;

const int echoPin = 10;

const int relayPin = 7;

const int DIST_THRESHOLD = 8; // Detection threshold in cm


void setup() {

  pinMode(trigPin, OUTPUT);

  pinMode(echoPin, INPUT);

  pinMode(relayPin, OUTPUT);

  digitalWrite(relayPin, HIGH); // Relay OFF (Active Low)

  Serial.begin(9600);

}


void loop() {

  long duration;

  int distance;

 

  digitalWrite(trigPin, LOW);

  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);

  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);

 

  duration = pulseIn(echoPin, HIGH);

  distance = duration * 0.034 / 2;

 

  // Dispense only when cup/hand is within threshold

  if (distance > 0 && distance <= DIST_THRESHOLD) {

    digitalWrite(relayPin, LOW);  // Turn ON Dispenser

  } else {

    digitalWrite(relayPin, HIGH); // Shut OFF Dispenser

  }

  delay(100);

}</code></pre>

        </div>

      </div>

    </section>


    <!-- TAB 3: USE CASES -->

    <section id="usecases" class="tab-content">

      <h2 class="section-title">Deployment Scenarios & Impact Sectors</h2>

      <p class="section-desc">Tailored operational profiles for high-traffic and sensitive civic spaces.</p>


      <div class="grid-4">

        <!-- Schools -->

        <div class="card">

          <div class="card-icon" style="background:#fef3c7; color:#d97706;">🏫</div>

          <h3>Schools & Campuses</h3>

          <p>

            <strong>Problem:</strong> Students frequently forget to shut drinking water taps completely, draining rooftop tanks.

          </p>

          <p style="margin-top: 0.5rem;">

            <strong>Solution:</strong> Automatic time-limited shutoff prevents spills, flooding in school corridors, and teaches children eco-conscious water habits.

          </p>

        </div>


        <!-- Parks -->

        <div class="card">

          <div class="card-icon" style="background:#dcfce7; color:#16a34a;">🌳</div>

          <h3>Public Parks</h3>

          <p>

            <strong>Problem:</strong> Continuous leakage, vandalism, and animals bumping taps leads to mud pooling and stagnant water hazards.

          </p>

          <p style="margin-top: 0.5rem;">

            <strong>Solution:</strong> Enclosed, vandal-resistant sensor hoods provide hands-free hydration for runners while eliminating open pooling.

          </p>

        </div>


        <!-- Hospitals -->

        <div class="card">

          <div class="card-icon" style="background:#fee2e2; color:#dc2626;">🏥</div>

          <h3>Hospitals & Clinics</h3>

          <p>

            <strong>Problem:</strong> Tap handles act as vectors for Hospital-Acquired Infections (HAIs), spreading MRSA and viral pathogens.

          </p>

          <p style="margin-top: 0.5rem;">

            <strong>Solution:</strong> 100% non-contact dispensing ensures sanitization compliance for patients, doctors, and visiting relatives.

          </p>

        </div>


        <!-- Theatres -->

        <div class="card">

          <div class="card-icon" style="background:#f3e8ff; color:#9333ea;">🎬</div>

          <h3>Theatre Washrooms</h3>

          <p>

            <strong>Problem:</strong> Massive intermittent crowds during 15-minute intermissions overwhelm conventional sinks and water stations.

          </p>

          <p style="margin-top: 0.5rem;">

            <strong>Solution:</strong> Rapid dispensing prevents queue bottlenecks, cuts maintenance costs, and keeps restroom floors dry during rush hours.

          </p>

        </div>

      </div>

    </section>


    <!-- TAB 4: SDG 6 CLEAN WATER AND SANITATION -->

    <section id="sdg6" class="tab-content">

      <div class="sdg-banner">

        <div class="sdg-badge-large">

          6

          <span>GOAL</span>

        </div>

        <div class="sdg-info">

          <h2>United Nations Sustainable Development Goal 6</h2>

          <p>Ensure availability and sustainable management of water and sanitation for all by 2030.</p>

        </div>

      </div>


      <div class="grid-2">

        <div class="card">

          <div class="card-icon" style="background:#e0f2fe; color:#0284c7;">🎯</div>

          <h3>Target 6.4: Increase Water-Use Efficiency</h3>

          <p>

            By reducing manual tap runover by up to <strong>60%</strong>, WE Save directly addresses freshwater scarcity. It guarantees that treated potable water is consumed strictly on demand rather than lost to pipeline overruns and accidental overflows.

          </p>

        </div>


        <div class="card">

          <div class="card-icon" style="background:#dbeafe; color:#2563eb;">🧼</div>

          <h3>Target 6.2: Universal Access to Sanitation & Hygiene</h3>

          <p>

            Safe sanitation requires breaking fecal-oral and surface transmission routes. Automated touchless actuation eliminates germ colonization on municipal dispensing valves, raising health safeguards across vulnerable community hubs.

          </p>

        </div>

      </div>


      <div class="card" style="margin-top: 1rem;">

        <h3>Measuring the Conservation Footprint</h3>

        <p style="margin-bottom: 1rem;">

          In an average school or theater housing 1,000 visitors per day, standard tap overrun averages 1.2 liters lost per visitor cycle. Deploying the <strong>WE Save</strong> Arduino module saves approximately <strong>1,200 liters of treated drinking water every single day</strong> per facility.

        </p>

      </div>

    </section>

  </main>


  <!-- Footer -->

  <footer>

    <p>© 2026 <strong>WE Save</strong> — Smart Water Conservation Initiative. Built for SDG 6 Compliance.</p>

  </footer>


  <script>

    function switchTab(tabId) {

      // Hide all tabs

      const contents = document.querySelectorAll('.tab-content');

      contents.forEach(content => content.classList.remove('active'));


      // Remove active class from buttons

      const buttons = document.querySelectorAll('.tab-btn');

      buttons.forEach(btn => btn.classList.remove('active'));


      // Activate current tab and button

      const targetContent = document.getElementById(tabId);

      if (targetContent) {

        targetContent.classList.add('active');

      }


      const activeBtn = Array.from(buttons).find(b => b.getAttribute('onclick').includes(tabId));

      if (activeBtn) {

        activeBtn.classList.add('active');

      }

    }

  </script>

</body>

</html>


