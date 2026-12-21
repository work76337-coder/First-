# First-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Living Face</title>
  <style>
    :root {
      --bg: #14213d;
      --skin: #fca311;
      --cheek: #e8890c;
      --ink: #14213d;
      --white: #ffffff;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at 50% 35%, #22345f, var(--bg) 70%);
      font-family: system-ui, sans-serif;
      color: var(--white);
    }
    .stage { text-align: center; padding: 1.5rem; }

    /* Head */
    .face {
      --px: 0; --py: 0;
      position: relative;
      width: 16em; height: 16em;
      font-size: min(1rem, 4.5vw);
      margin: 0 auto;
      background: var(--skin);
      border-radius: 50%;
      cursor: pointer;
      animation: float 4s ease-in-out infinite;
    }
    @keyframes float {
      50% { transform: translateY(-0.6em); }
    }

    /* Eyes */
    .eye {
      position: absolute; top: 30%;
      width: 18%; height: 22%;
      background: var(--white);
      border-radius: 50%;
      overflow: hidden;
    }
    .eye.left  { left: 24%; }
    .eye.right { right: 24%; }
    .pupil {
      position: absolute; top: 50%; left: 50%;
      width: 50%; height: 50%;
      background: var(--ink);
      border-radius: 50%;
      transform: translate(
        calc(-50% + var(--px) * 0.6em),
        calc(-50% + var(--py) * 0.6em)
      );
    }
    .lid {
      position: absolute; top: 0; left: 0;
      width: 100%; height: 0;
      background: var(--skin);
      transition: height 0.1s;
    }
    .face.blink .lid { height: 100%; }
    .face[data-mood="sleepy"] .lid { height: 60%; }

    /* Cheeks */
    .cheek {
      position: absolute; bottom: 30%;
      width: 14%; height: 14%;
      background: var(--cheek);
      border-radius: 50%;
    }
    .cheek.left  { left: 12%; }
    .cheek.right { right: 12%; }

    /* Mouth (shape changes with the mood) */
    .mouth {
      position: absolute; left: 50%; bottom: 22%;
      width: 46%; height: 22%;
      transform: translateX(-50%);
      border: 0 solid var(--ink);
      border-bottom-width: 0.6em;
      border-radius: 0 0 999px 999px;
      transition: all 0.25s;
    }
    .face[data-mood="surprised"] .mouth {
      width: 16%; height: 20%;
      border-width: 0.6em;
      border-radius: 50%;
    }
    .face[data-mood="sleepy"] .mouth {
      width: 26%; height: 0;
      border-radius: 0;
    }
    .face[data-mood="grumpy"] .mouth {
      bottom: 24%;
      border-bottom-width: 0;
      border-top-width: 0.6em;
      border-radius: 999px 999px 0 0;
    }

    /* Speech and buttons */
    .say {
      min-height: 1.6em;
      margin: 2.5rem 0 1.25rem;
      font-size: 1.25rem;
    }
    .moods {
      display: flex; flex-wrap: wrap;
      gap: 0.6rem; justify-content: center;
    }
    button {
      font: inherit;
      padding: 0.6rem 1.2rem;
      color: var(--white);
      background: transparent;
      border: 2px solid var(--skin);
      border-radius: 999px;
      cursor: pointer;
    }
    button[aria-pressed="true"] { background: var(--skin); color: var(--ink); }
    button:focus-visible { outline: 3px solid var(--white); outline-offset: 3px; }

    @media (prefers-reduced-motion: reduce) {
      .face { animation: none; }
      .mouth, .lid { transition: none; }
    }
  </style>
</head>

<body>
  <div class="stage">
    <div class="face" id="face" data-mood="happy" role="img" aria-label="A friendly face">
      <div class="eye left"><div class="pupil"></div><div class="lid"></div></div>
      <div class="eye right"><div class="pupil"></div><div class="lid"></div></div>
      <div class="cheek left"></div>
      <div class="cheek right"></div>
      <div class="mouth"></div>
    </div>

    <p class="say" id="say" aria-live="polite"></p>

    <div class="moods" role="group" aria-label="Choose a mood">
      <button data-mood="happy">Happy</button>
      <button data-mood="surprised">Surprised</button>
      <button data-mood="sleepy">Sleepy</button>
      <button data-mood="grumpy">Grumpy</button>
    </div>
  </div>

  <script>
    const face = document.getElementById("face");
    const say = document.getElementById("say");
    const buttons = document.querySelectorAll(".moods button");

    const lines = {
      happy: "Hi! I’m happy to see you.",
      surprised: "Whoa! Where did you come from?",
      sleepy: "So sleepy… five more minutes.",
      grumpy: "Hmph. Who woke me up?"
    };

    function setMood(mood) {
      face.dataset.mood = mood;
      say.textContent = lines[mood];
      buttons.forEach(b =>
        b.setAttribute("aria-pressed", b.dataset.mood === mood)
      );
    }

    buttons.forEach(b =>
      b.addEventListener("click", () => setMood(b.dataset.mood))
    );

    // The eyes follow your finger or mouse.
    window.addEventListener("pointermove", e => {
      const box = face.getBoundingClientRect();
      const dx = (e.clientX - (box.left + box.width / 2)) / (window.innerWidth / 2);
      const dy = (e.clientY - (box.top + box.height / 2)) / (window.innerHeight / 2);
      face.style.setProperty("--px", Math.max(-1, Math.min(1, dx)));
      face.style.setProperty("--py", Math.max(-1, Math.min(1, dy)));
    });

    // Random blinking.
    function blink() {
      face.classList.add("blink");
      setTimeout(() => face.classList.remove("blink"), 120);
      setTimeout(blink, 2000 + Math.random() * 3000);
    }
    setTimeout(blink, 2000);

    // Tap the face to poke it.
    face.addEventListener("click", () => {
      const before = face.dataset.mood;
      setMood("surprised");
      say.textContent = "Hey! That tickles!";
      setTimeout(() => setMood(before), 1500);
    });

    setMood("happy");
  </script>
</body>
</html>
