
(function () {
  "use strict";

  const SUPABASE_URL =
    "https://gznkhobtkykspuqntzpq.supabase.co";

  const SUPABASE_KEY = "sb_publishable_8HXlC6kFjVUrlMYiLOkYeQ_14DCupTp";

  const FLAG_SESSION_KEY = "zenin_ctf_session";

  const reduceMotion = window.matchMedia(
    "(prefers-reduced-motion: reduce)"
  ).matches;

  // Create a persistent visitor session.
  let sessionId = localStorage.getItem(FLAG_SESSION_KEY);

  if (!sessionId) {
    sessionId = crypto.randomUUID();
    localStorage.setItem(FLAG_SESSION_KEY, sessionId);
  }

  const $ = (selector, root = document) =>
    root.querySelector(selector);

  const progressText = $("#progressText");
  const progressBar = $("#progressBar");
  const segments = progressBar.querySelectorAll(".seg");

  const victory = $("#victory");
  const victoryTitle = $("#victoryTitle");
  const log = $("#log");
  const flagElement = $("#flag");
  const copyBtn = $("#copyBtn");
  const copyMsg = $("#copyMsg");

  let flagValue = "";
  let won = false;
  let completed = { 1: false, 2: false };

  function updateProgress() {
    const count =
      Number(completed[1]) + Number(completed[2]);

    progressText.textContent = count + "/2";

    progressBar.setAttribute(
      "aria-valuenow",
      String(count)
    );

    segments.forEach((segment, index) => {
      segment.classList.toggle("on", index < count);
    });
  }

  function markCompleted(id) {
    const card = document.querySelector(
      `.card[data-id="${id}"]`
    );

    if (!card) return;

    card.classList.add("done");

    $(".tag", card).textContent = "COMPLETED ✓";

    $("input", card).disabled = true;
    $("button", card).disabled = true;

    const result = $(".result", card);
    result.className = "result granted";
    result.textContent = "ACCESS GRANTED ✓";
  }

  async function checkAnswer(challenge, answer) {
    const response = await fetch(
      `${SUPABASE_URL}/functions/v1/check-challenge`,
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "apikey": SUPABASE_KEY
        },
        body: JSON.stringify({
          challenge: Number(challenge),
          answer: answer,
          session_id: sessionId
        })
      }
    );

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.error || "Server error");
    }

    return data;
  }

  // Challenge submission.
  document.querySelectorAll(".card").forEach(card => {
    const id = card.dataset.id;
    const form = $("form", card);
    const input = $("input", card);
    const button = $("button", card);
    const result = $(".result", card);

    form.addEventListener("submit", async event => {
      event.preventDefault();

      if (completed[id] || button.disabled) return;

      const answer = input.value.trim();

      if (!answer) {
        result.className = "result warn";
        result.textContent = "ENTER AN ANSWER FIRST";
        input.focus();
        return;
      }

      button.disabled = true;
      result.className = "result warn";
      result.textContent = "> CONNECTING TO SERVER...";

      try {
        const data = await checkAnswer(id, answer);

        completed[1] = data.challenge_1;
        completed[2] = data.challenge_2;

        [1, 2].forEach(number => {
          if (completed[number]) {
            markCompleted(number);
          }
        });

        updateProgress();

        if (!data.correct) {
          result.className = "result denied";
          result.textContent = "ACCESS DENIED ✗";

          card.classList.remove("shake");
          void card.offsetWidth;
          card.classList.add("shake");

          input.select();
          return;
        }

        result.className = "result granted";
        result.textContent = "ACCESS GRANTED ✓";

        if (data.completed && data.flag) {
          flagValue = data.flag;
          showVictory();
        }

      } catch (error) {
        result.className = "result denied";
        result.textContent =
          "> CONNECTION ERROR — TRY AGAIN";

        console.error(error);

      } finally {
        button.disabled = completed[id];
      }
    });
  });

  // Victory screen.
  function showVictory() {
    if (won || !flagValue) return;

    won = true;

    victory.hidden = false;
    document.body.classList.add("won");

    void victory.offsetWidth;
    victory.classList.add("show");

    const lines = [
      "> CHALLENGE_01 ... VERIFIED",
      "> CHALLENGE_02 ... VERIFIED",
      "> ALL CHALLENGES COMPLETED",
      "> FLAG AUTHORIZED ... DONE"
    ];

    if (reduceMotion) {
      log.textContent = lines.join("\n");
      flagElement.textContent = flagValue;
      flagElement.setAttribute("aria-busy", "false");
    } else {
      typeLines(lines).then(() => {
        flagElement.textContent = flagValue;
        flagElement.setAttribute("aria-busy", "false");
        burstAt(
          window.innerWidth / 2,
          window.innerHeight / 2,
          100
        );
      });
    }

    setTimeout(() => {
      victory.scrollIntoView({
        behavior: reduceMotion ? "auto" : "smooth",
        block: "center"
      });

      victoryTitle.focus({ preventScroll: true });
    }, 150);
  }

  // Terminal typing animation.
  function typeLines(lines) {
    return new Promise(resolve => {
      let lineIndex = 0;
      let charIndex = 0;

      log.textContent = "";

      function tick() {
        if (lineIndex >= lines.length) {
          resolve();
          return;
        }

        const line = lines[lineIndex];

        if (charIndex < line.length) {
          log.textContent += line[charIndex++];
          setTimeout(tick, 15);
        } else {
          log.textContent += "\n";
          lineIndex++;
          charIndex = 0;
          setTimeout(tick, 200);
        }
      }

      tick();
    });
  }

  // Copy flag.
  async function copyFlag() {
    if (!flagValue) return;

    try {
      await navigator.clipboard.writeText(flagValue);

      copyMsg.className = "copy-msg ok";
      copyMsg.textContent = "FLAG COPIED SUCCESSFULLY!";

      burstAt(
        window.innerWidth / 2,
        window.innerHeight / 2,
        30
      );

    } catch {
      copyMsg.className = "copy-msg fail";
      copyMsg.textContent =
        "COPY FAILED — SELECT THE FLAG MANUALLY";
    }
  }

  copyBtn.addEventListener("click", copyFlag);

  // Matrix rain.
  (function matrixRain() {
    const canvas = $("#rain");
    const ctx = canvas.getContext("2d");

    const chars =
      "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ{}<>/";

    const size = 16;
    let width, height, columns, drops;

    function resize() {
      const dpr = Math.min(devicePixelRatio || 1, 2);

      width = innerWidth;
      height = innerHeight;

      canvas.width = width * dpr;
      canvas.height = height * dpr;

      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      columns = Math.ceil(width / size);
      drops = Array.from(
        { length: columns },
        () => Math.random() * -height / size
      );
    }

    resize();
    addEventListener("resize", resize);

    if (reduceMotion) return;

    function draw() {
      ctx.fillStyle = "rgba(2,10,6,0.12)";
      ctx.fillRect(0, 0, width, height);

      ctx.font = size + "px monospace";

      drops.forEach((drop, i) => {
        const char = chars[
          Math.floor(Math.random() * chars.length)
        ];

        ctx.fillStyle = "#00ff88";
        ctx.fillText(char, i * size, drop * size);

        if (drop * size > height && Math.random() > 0.975) {
          drops[i] = 0;
        }

        drops[i]++;
      });

      requestAnimationFrame(draw);
    }

    requestAnimationFrame(draw);
  })();

  // Victory particle effects.
  const fx = $("#fx");
  const ctx = fx.getContext("2d");
  let particles = [];

  function resizeFx() {
    const dpr = Math.min(devicePixelRatio || 1, 2);

    fx.width = innerWidth * dpr;
    fx.height = innerHeight * dpr;

    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }

  resizeFx();
  addEventListener("resize", resizeFx);

  function burstAt(x, y, count) {
    if (reduceMotion) return;

    const chars = "01{}<>ZENIN";

    for (let i = 0; i < count; i++) {
      const angle = Math.random() * Math.PI * 2;
      const speed = 2 + Math.random() * 6;

      particles.push({
        x, y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        life: 1,
        char: chars[
          Math.floor(Math.random() * chars.length)
        ]
      });
    }

    if (!particles.running) {
      particles.running = true;
      requestAnimationFrame(animateParticles);
    }
  }

  function animateParticles() {
    ctx.clearRect(0, 0, innerWidth, innerHeight);

    particles = particles.filter(p => p.life > 0);

    particles.forEach(p => {
      p.x += p.vx;
      p.y += p.vy;
      p.vy += 0.1;
      p.life -= 0.015;

      ctx.globalAlpha = p.life;
      ctx.fillStyle = "#00ff88";
      ctx.font = "15px monospace";
      ctx.fillText(p.char, p.x, p.y);
    });

    ctx.globalAlpha = 1;

    if (particles.length) {
      requestAnimationFrame(animateParticles);
    } else {
      particles.running = false;
    }
  }

  updateProgress();

})();
