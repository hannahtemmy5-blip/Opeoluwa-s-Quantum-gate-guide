<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Understanding and Visualization of Quantum Gates</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;700;800&display=swap" rel="stylesheet">
    <style>
      :root {
        color-scheme: dark;
        --black: #050505;
        --black-soft: #111111;
        --gold: #d6aa3d;
        --gold-bright: #ffd76a;
        --gold-muted: #9e8246;
        --text: #fff8e6;
        --muted: #c9b985;
        --line: rgba(255, 215, 106, 0.28);
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        min-height: 100vh;
        background:
          radial-gradient(circle at 50% 0%, rgba(214, 170, 61, 0.18), transparent 34rem),
          linear-gradient(180deg, #090909 0%, var(--black) 58%);
        color: var(--text);
        font-family: "Open Sans", sans-serif;
        font-size: 14px;
      }

      main {
        min-height: 100vh;
        display: grid;
        place-items: center;
        padding: 32px;
      }

      .page {
        width: min(980px, 100%);
        border: 1px solid var(--line);
        border-radius: 8px;
        background: rgba(17, 17, 17, 0.82);
        box-shadow: 0 24px 80px rgba(0, 0, 0, 0.5);
        padding: clamp(28px, 6vw, 72px);
      }

      .kicker {
        margin: 0 0 12px;
        color: var(--gold-bright);
        font-size: 14px;
        font-weight: 800;
        letter-spacing: 0;
        text-transform: uppercase;
      }

      h1 {
        margin: 0;
        max-width: 760px;
        color: var(--text);
        font-size: 14px;
        line-height: 1.45;
        letter-spacing: 0;
      }

      p {
        margin: 22px 0 0;
        max-width: 680px;
        color: var(--muted);
        font-size: 14px;
        line-height: 1.65;
      }

      .gold-rule {
        width: min(340px, 70%);
        height: 2px;
        margin-top: 34px;
        background: linear-gradient(90deg, var(--gold-bright), var(--gold), transparent);
      }

      .sphere-stage {
        margin-top: 32px;
        display: grid;
        place-items: center;
      }

      .sphere-frame {
        width: min(520px, 100%);
        aspect-ratio: 1;
      }

      .button-row {
        margin-top: 24px;
        display: flex;
        justify-content: center;
        flex-wrap: wrap;
        gap: 12px;
      }

      .button-help {
        position: relative;
      }

      .sphere-button {
        width: 64px;
        aspect-ratio: 1;
        border: 1px solid rgba(255, 215, 106, 0.62);
        border-radius: 50%;
        background:
          radial-gradient(circle at 35% 25%, rgba(255, 215, 106, 0.32), transparent 34%),
          #090909;
        color: var(--gold-bright);
        font-family: "Open Sans", sans-serif;
        font-size: 14px;
        font-weight: 800;
        cursor: pointer;
        box-shadow: inset 0 0 18px rgba(214, 170, 61, 0.12), 0 10px 26px rgba(0, 0, 0, 0.35);
        transition: transform 160ms ease, border-color 160ms ease, background 160ms ease;
      }

      .sphere-button:hover,
      .sphere-button:focus-visible {
        border-color: var(--gold-bright);
        background:
          radial-gradient(circle at 35% 25%, rgba(255, 215, 106, 0.45), transparent 34%),
          #151006;
        transform: translateY(-2px);
        outline: none;
      }

      .tooltip {
        position: absolute;
        left: 50%;
        bottom: calc(100% + 10px);
        width: 190px;
        transform: translateX(-50%) translateY(6px);
        border: 1px solid var(--line);
        border-radius: 8px;
        background: #070707;
        color: var(--text);
        padding: 10px;
        font-size: 14px;
        line-height: 1.45;
        opacity: 0;
        pointer-events: none;
        transition: opacity 140ms ease, transform 140ms ease;
        z-index: 3;
      }

      .button-help:hover .tooltip,
      .sphere-button:focus-visible + .tooltip {
        opacity: 1;
        transform: translateX(-50%) translateY(0);
      }

      .phase-panel {
        width: min(440px, 100%);
        margin-top: 18px;
        display: none;
        grid-template-columns: 1fr auto auto;
        gap: 10px;
        align-items: center;
        border: 1px solid var(--line);
        border-radius: 8px;
        background: rgba(5, 5, 5, 0.78);
        padding: 12px;
      }

      .phase-panel.is-open {
        display: grid;
      }

      .phase-panel label {
        color: var(--gold-bright);
        font-weight: 700;
      }

      .phase-panel select,
      .phase-panel button {
        min-height: 38px;
        border: 1px solid rgba(255, 215, 106, 0.48);
        border-radius: 8px;
        background: #090909;
        color: var(--text);
        font-family: "Open Sans", sans-serif;
        font-size: 14px;
      }

      .phase-panel button {
        padding: 0 14px;
        color: var(--gold-bright);
        font-weight: 800;
        cursor: pointer;
      }

      .phase-panel button:hover,
      .phase-panel button:focus-visible {
        border-color: var(--gold-bright);
        outline: none;
      }

      .status {
        margin-top: 18px;
        width: min(520px, 100%);
        border: 1px solid var(--line);
        border-radius: 8px;
        background: rgba(5, 5, 5, 0.72);
        padding: 14px;
        text-align: left;
        color: var(--muted);
      }

      .status strong {
        display: block;
        margin-bottom: 6px;
        color: var(--gold-bright);
      }

      .status span {
        display: block;
        line-height: 1.6;
      }

      canvas {
        display: block;
        width: 100%;
        height: 100%;
      }
    </style>
  </head>
  <body>
    <main>
      <section class="page">
        <p class="kicker">Quantum gate guide</p>
        <h1>Understanding and visualization of Quantum Gates.</h1>
        <p>A Bloch sphere is a 3D map of a single qubit state. The top of the sphere represents |0&gt;, the bottom represents |1&gt;, and every other point shows a possible superposition. When a quantum gate is applied, the qubit's vector moves on the sphere, making it easier to see how the gate changes the state.</p>
        <div class="gold-rule" aria-hidden="true"></div>
        <div class="sphere-stage">
          <div class="sphere-frame">
            <canvas id="blochSphere" width="640" height="640" aria-label="Refined Bloch sphere with default vector pointing to ket zero"></canvas>
          </div>
          <div class="button-row" aria-label="Quantum gate controls">
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="x">X</button>
              <div class="tooltip" role="tooltip">Applies the Pauli-X gate, flipping |0&gt; and |1&gt;.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="z">Z</button>
              <div class="tooltip" role="tooltip">Applies the Pauli-Z gate, changing the phase of |1&gt;.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="h">H</button>
              <div class="tooltip" role="tooltip">Applies the Hadamard gate, creating superposition.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="p">P</button>
              <div class="tooltip" role="tooltip">Applies a phase gate to rotate the qubit around Z.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="i">I</button>
              <div class="tooltip" role="tooltip">Applies Identity, leaving the qubit unchanged.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="save">Save</button>
              <div class="tooltip" role="tooltip">Saves the current Bloch sphere view.</div>
            </div>
            <div class="button-help">
              <button class="sphere-button" type="button" data-action="reset" aria-label="Reset">&#8635;</button>
              <div class="tooltip" role="tooltip">Resets the qubit back to the default |0&gt; state.</div>
            </div>
          </div>
          <div class="phase-panel" id="phasePanel">
            <label for="phaseAngle">Phase angle</label>
            <select id="phaseAngle">
              <option value="45">45 deg</option>
              <option value="90" selected>90 deg</option>
              <option value="180">180 deg</option>
              <option value="270">270 deg</option>
              <option value="360">360 deg</option>
            </select>
            <button id="applyPhase" type="button">Apply</button>
          </div>
          <div class="status" aria-live="polite">
            <strong>Result</strong>
            <span id="status">Current state: |0&gt;. The vector points to the top of the sphere.</span>
            <span id="vectorStatus">Vector: (0.00, 0.00, 1.00)</span>
          </div>
        </div>
      </section>
    </main>
    <script>
      const canvas = document.getElementById("blochSphere");
      const ctx = canvas.getContext("2d");
      const status = document.getElementById("status");
      const vectorStatus = document.getElementById("vectorStatus");
      const phasePanel = document.getElementById("phasePanel");
      const phaseAngle = document.getElementById("phaseAngle");
      const applyPhase = document.getElementById("applyPhase");

      let state = [
        { re: 1, im: 0 },
        { re: 0, im: 0 }
      ];

      const gateMessages = {
        x: "Applied X gate. The state flips across the X axis.",
        z: "Applied Z gate. The |1> part changes phase.",
        h: "Applied H gate. The qubit moves into or out of superposition.",
        i: "Applied Identity gate. Nothing changes."
      };

      const gateMatrices = {
        x: [
          [{ re: 0, im: 0 }, { re: 1, im: 0 }],
          [{ re: 1, im: 0 }, { re: 0, im: 0 }]
        ],
        z: [
          [{ re: 1, im: 0 }, { re: 0, im: 0 }],
          [{ re: 0, im: 0 }, { re: -1, im: 0 }]
        ],
        h: [
          [{ re: Math.SQRT1_2, im: 0 }, { re: Math.SQRT1_2, im: 0 }],
          [{ re: Math.SQRT1_2, im: 0 }, { re: -Math.SQRT1_2, im: 0 }]
        ],
        i: [
          [{ re: 1, im: 0 }, { re: 0, im: 0 }],
          [{ re: 0, im: 0 }, { re: 1, im: 0 }]
        ]
      };

      function add(a, b) {
        return { re: a.re + b.re, im: a.im + b.im };
      }

      function mul(a, b) {
        return {
          re: a.re * b.re - a.im * b.im,
          im: a.re * b.im + a.im * b.re
        };
      }

      function conj(a) {
        return { re: a.re, im: -a.im };
      }

      function abs2(a) {
        return a.re * a.re + a.im * a.im;
      }

      function normalize(pair) {
        const norm = Math.sqrt(abs2(pair[0]) + abs2(pair[1])) || 1;
        return pair.map((value) => ({ re: value.re / norm, im: value.im / norm }));
      }

      function applyMatrix(matrix) {
        state = normalize([
          add(mul(matrix[0][0], state[0]), mul(matrix[0][1], state[1])),
          add(mul(matrix[1][0], state[0]), mul(matrix[1][1], state[1]))
        ]);
      }

      function phaseMatrix(degrees) {
        const radians = degrees * Math.PI / 180;
        return [
          [{ re: 1, im: 0 }, { re: 0, im: 0 }],
          [{ re: 0, im: 0 }, { re: Math.cos(radians), im: Math.sin(radians) }]
        ];
      }

      function blochVector() {
        const alpha = state[0];
        const beta = state[1];
        const phase = mul(conj(alpha), beta);
        return {
          x: 2 * phase.re,
          y: 2 * phase.im,
          z: abs2(alpha) - abs2(beta)
        };
      }

      function formatNumber(value) {
        const cleaned = Math.abs(value) < 0.00001 ? 0 : value;
        return cleaned.toFixed(2);
      }

      function describeState() {
        const vector = blochVector();
        return `Current vector: (${formatNumber(vector.x)}, ${formatNumber(vector.y)}, ${formatNumber(vector.z)}).`;
      }

      function setStatus(message) {
        status.textContent = message;
        vectorStatus.textContent = describeState();
      }

      function resizeCanvas() {
        const rect = canvas.getBoundingClientRect();
        const scale = window.devicePixelRatio || 1;
        canvas.width = Math.max(1, Math.floor(rect.width * scale));
        canvas.height = Math.max(1, Math.floor(rect.height * scale));
        ctx.setTransform(scale, 0, 0, scale, 0, 0);
        drawBlochSphere();
      }

      function project(point, centerX, centerY, radius) {
        return {
          x: centerX + point.y * radius - point.x * radius * 0.58,
          y: centerY - point.z * radius + point.y * radius * 0.12 + point.x * radius * 0.48
        };
      }

      function drawEllipse(centerX, centerY, radius, rotation, color, width = 1.2) {
        ctx.save();
        ctx.translate(centerX, centerY);
        ctx.rotate(rotation);
        ctx.strokeStyle = color;
        ctx.lineWidth = width;
        ctx.beginPath();
        ctx.ellipse(0, 0, radius, radius * 0.35, 0, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      function drawArrow(from, to, color, width = 2.5) {
        ctx.strokeStyle = color;
        ctx.fillStyle = color;
        ctx.lineWidth = width;
        ctx.lineCap = "round";
        ctx.beginPath();
        ctx.moveTo(from.x, from.y);
        ctx.lineTo(to.x, to.y);
        ctx.stroke();

        const angle = Math.atan2(to.y - from.y, to.x - from.x);
        const size = 12;
        ctx.beginPath();
        ctx.moveTo(to.x, to.y);
        ctx.lineTo(to.x - size * Math.cos(angle - Math.PI / 7), to.y - size * Math.sin(angle - Math.PI / 7));
        ctx.lineTo(to.x - size * Math.cos(angle + Math.PI / 7), to.y - size * Math.sin(angle + Math.PI / 7));
        ctx.closePath();
        ctx.fill();
      }

      function drawLabel(text, point, centerX, centerY, radius) {
        const pos = project(point, centerX, centerY, radius);
        ctx.fillStyle = "#fff8e6";
        ctx.font = "700 14px 'Open Sans', sans-serif";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText(text, pos.x, pos.y);
      }

      function drawBlochSphere() {
        const width = canvas.clientWidth;
        const height = canvas.clientHeight;
        ctx.clearRect(0, 0, width, height);

        const centerX = width / 2;
        const centerY = height / 2 + 8;
        const radius = Math.min(width, height) * 0.34;
        const glow = ctx.createRadialGradient(centerX - radius * 0.34, centerY - radius * 0.48, radius * 0.08, centerX, centerY, radius * 1.06);
        glow.addColorStop(0, "rgba(255, 215, 106, 0.32)");
        glow.addColorStop(0.56, "rgba(214, 170, 61, 0.12)");
        glow.addColorStop(1, "rgba(214, 170, 61, 0.02)");

        ctx.shadowColor = "rgba(255, 215, 106, 0.32)";
        ctx.shadowBlur = 20;
        ctx.fillStyle = glow;
        ctx.strokeStyle = "rgba(255, 215, 106, 0.72)";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(centerX, centerY, radius, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
        ctx.shadowBlur = 0;

        drawEllipse(centerX, centerY, radius, 0, "rgba(255, 215, 106, 0.34)");
        drawEllipse(centerX, centerY, radius, Math.PI / 2, "rgba(255, 215, 106, 0.18)");
        drawEllipse(centerX, centerY, radius, -0.48, "rgba(255, 215, 106, 0.24)");
        drawEllipse(centerX, centerY, radius * 0.72, 0, "rgba(255, 215, 106, 0.18)");
        drawEllipse(centerX, centerY, radius * 0.72, Math.PI / 2, "rgba(255, 215, 106, 0.12)");

        const axis = "rgba(255, 248, 230, 0.46)";
        drawArrow(project({ x: -1.12, y: 0, z: 0 }, centerX, centerY, radius), project({ x: 1.12, y: 0, z: 0 }, centerX, centerY, radius), axis, 1.7);
        drawArrow(project({ x: 0, y: -1.12, z: 0 }, centerX, centerY, radius), project({ x: 0, y: 1.12, z: 0 }, centerX, centerY, radius), axis, 1.7);
        drawArrow(project({ x: 0, y: 0, z: -1.12 }, centerX, centerY, radius), project({ x: 0, y: 0, z: 1.12 }, centerX, centerY, radius), axis, 1.7);

        drawLabel("+X", { x: 1.28, y: 0, z: 0 }, centerX, centerY, radius);
        drawLabel("+Y", { x: 0, y: 1.28, z: 0 }, centerX, centerY, radius);
        drawLabel("|0>", { x: 0, y: 0, z: 1.28 }, centerX, centerY, radius);
        drawLabel("|1>", { x: 0, y: 0, z: -1.28 }, centerX, centerY, radius);

        const vector = blochVector();
        const origin = project({ x: 0, y: 0, z: 0 }, centerX, centerY, radius);
        const tip = project({ x: vector.x * 0.94, y: vector.y * 0.94, z: vector.z * 0.94 }, centerX, centerY, radius);
        drawArrow(origin, tip, "#8b0000", 4);
      }

      function resetState() {
        state = [
          { re: 1, im: 0 },
          { re: 0, im: 0 }
        ];
        phasePanel.classList.remove("is-open");
        setStatus("Reset complete. The qubit is back at |0>.");
        drawBlochSphere();
      }

      function saveSphere() {
        const link = document.createElement("a");
        link.download = "bloch-sphere.png";
        link.href = canvas.toDataURL("image/png");
        link.click();
        setStatus("Saved the current Bloch sphere image.");
      }

      document.querySelectorAll("[data-action]").forEach((button) => {
        button.addEventListener("click", () => {
          const action = button.dataset.action;

          if (action === "p") {
            phasePanel.classList.toggle("is-open");
            setStatus("Select a phase angle, then press Apply.");
            return;
          }

          if (action === "save") {
            saveSphere();
            return;
          }

          if (action === "reset") {
            resetState();
            return;
          }

          applyMatrix(gateMatrices[action]);
          phasePanel.classList.remove("is-open");
          setStatus(gateMessages[action]);
          drawBlochSphere();
        });
      });

      applyPhase.addEventListener("click", () => {
        const degrees = Number(phaseAngle.value);
        applyMatrix(phaseMatrix(degrees));
        phasePanel.classList.remove("is-open");
        setStatus(`Applied P phase gate with a ${degrees} degree angle.`);
        drawBlochSphere();
      });

      window.addEventListener("resize", resizeCanvas);
      resizeCanvas();
      setStatus("Current state: |0>.");
    </script>
  </body>
</html>
