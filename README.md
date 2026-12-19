
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Guess the Number</title>

  <style>
    :root {
      --bg: #0b1220;
      --panel: #142035;
      --panel2: #1c2b43;
      --text: #f5f7fb;
      --muted: #c0cada;
      --accent: #ff9a35;
      --line: rgba(255,255,255,.13);
      --green: #79e2ad;
      --red: #ff9999;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      scroll-padding-top: 85px;
    }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.65;
      color: var(--text);
      background:
        radial-gradient(circle at 12% 8%, rgba(255,154,53,.13), transparent 28rem),
        var(--bg);
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 5;
      background: rgba(11,18,32,.95);
      border-bottom: 1px solid var(--line);
    }

    .nav {
      width: min(1050px, 92%);
      min-height: 68px;
      margin: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand {
      color: white;
      font-weight: bold;
      font-size: 1.15rem;
      text-decoration: none;
    }

    .brand span,
    h1 span,
    .eyebrow,
    .step {
      color: var(--accent);
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    nav a {
      color: var(--muted);
      text-decoration: none;
      padding: 8px 11px;
      border-radius: 20px;
    }

    nav a:hover {
      color: white;
      background: var(--panel2);
    }

    main {
      width: min(950px, 92%);
      margin: auto;
    }

    section {
      padding: 65px 0;
    }

    .hero {
      min-height: 440px;
      display: grid;
      align-content: center;
      text-align: center;
    }

    .eyebrow {
      font-size: .8rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      font-weight: bold;
    }

    h1 {
      font-size: clamp(2.6rem, 7vw, 4.5rem);
      line-height: 1.1;
      margin: 14px 0;
    }

    h2 {
      font-size: clamp(1.8rem, 4vw, 2.4rem);
      margin: 8px 0 16px;
    }

    h3 {
      margin: 8px 0;
    }

    p {
      color: var(--muted);
    }

    .hero p {
      max-width: 650px;
      margin: 0 auto 24px;
      font-size: 1.1rem;
    }

    .button {
      display: inline-block;
      border: 0;
      border-radius: 11px;
      padding: 12px 20px;
      background: var(--accent);
      color: #211406;
      font-weight: bold;
      font-size: 1rem;
      text-decoration: none;
      cursor: pointer;
    }

    .button:hover {
      filter: brightness(1.1);
    }

    .secondary {
      background: var(--panel2);
      color: white;
      border: 1px solid var(--line);
    }

    .panel {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 20px;
      padding: clamp(20px, 4vw, 32px);
    }

    .game {
      max-width: 640px;
      margin: auto;
      text-align: center;
    }

    form {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin: 22px 0 10px;
    }

    input {
      width: 210px;
      min-width: 0;
      padding: 12px;
      border: 1px solid #61718a;
      border-radius: 10px;
      background: #0b1424;
      color: white;
      font-size: 1rem;
    }

    input:focus {
      outline: 2px solid var(--accent);
    }

    #message {
      min-height: 30px;
      font-weight: bold;
    }

    #message.good {
      color: var(--green);
    }

    #message.bad {
      color: var(--red);
    }

    .attempts {
      margin: 4px 0 18px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
      margin-top: 22px;
    }

    .card {
      padding: 20px;
      border: 1px solid var(--line);
      border-radius: 15px;
      background: var(--panel);
    }

    .card p {
      margin-bottom: 0;
    }

    .step {
      font-size: 1.5rem;
      font-weight: bold;
    }

    .contact-link {
      color: var(--accent);
      font-weight: bold;
    }

    footer {
      border-top: 1px solid var(--line);
      text-align: center;
      padding: 22px;
      color: var(--muted);
    }

    @media(max-width: 650px) {
      .nav {
        align-items: flex-start;
        flex-direction: column;
        padding: 12px 0;
        gap: 5px;
      }

      nav a {
        padding: 7px 9px;
        font-size: .9rem;
      }

      section {
        padding: 48px 0;
      }

      form {
        flex-direction: column;
      }

      input {
        width: 100%;
      }

      .cards {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

<header class="topbar">
  <div class="nav">
    <a class="brand" href="#home">🎯 Guess<span>It!</span></a>

    <nav aria-label="Main menu">
      <a href="#home">Home</a>
      <a href="#about">About Me</a>
      <a href="#rules">Rules</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>

  <!-- HOME -->
  <section class="hero" id="home">
    <div class="eyebrow">Welcome to my website</div>

    <h1>Guess the <span>Number!</span></h1>

    <p>
      Hi! Welcome to my number guessing game.
      The computer has picked a number from 1 to 100.
      Can you guess it? Give it a try and have fun!
    </p>

    <div>
      <a class="button" href="#game">Start Playing</a>
    </div>
  </section>

  <!-- GAME -->
  <section id="game">
    <div class="panel game">

      <div class="eyebrow">Let's play</div>

      <h2>🎲 Find the secret number</h2>

      <p>Choose a number between 1 and 100.</p>

      <form id="guessForm">
        <input
          id="guessInput"
          type="number"
          min="1"
          max="100"
          placeholder="Your number"
          aria-label="Your guess"
          required
        >

        <button class="button" type="submit">
          Guess
        </button>
      </form>

      <p id="message" role="status" aria-live="polite">
        Good luck! Enter your first guess.
      </p>

      <p class="attempts">
        Your attempts:
        <strong id="attemptCount">0</strong>
      </p>

      <button class="button secondary" id="newGame" type="button">
        New Game
      </button>

    </div>
  </section>

  <!-- ABOUT ME -->
  <section id="about">

    <div class="eyebrow">Who made this?</div>

    <h2>About Me</h2>

    <div class="panel">

      <p>
        Hello! My name is Aruuke.
        I am a student and this is my website project.
      </p>

      <p>
        I wanted to make something interesting, so I decided
        to create a number guessing game.
        I think it is a fun game because everyone can try to
        find the secret number.
      </p>

      <p>
        While making this website, I learned more about
        HTML, CSS and JavaScript.
        Sometimes it was not easy, but I enjoyed working
        on my project.
      </p>

      <p>
        I hope you like my website.
        Thank you for visiting!
      </p>

    </div>
  </section>

  <!-- RULES -->
  <section id="rules">

    <div class="eyebrow">How to play</div>

    <h2>Game Rules</h2>

    <p>
      The rules are simple.
      Follow these steps to find the secret number.
    </p>

    <div class="cards">

      <article class="card">
        <div class="step">01</div>
        <h3>Pick a number</h3>
        <p>
          Type a whole number from 1 to 100 in the box.
        </p>
      </article>

      <article class="card">
        <div class="step">02</div>
        <h3>Check the hint</h3>
        <p>
          The game will say if your number is too high
          or too low.
        </p>
      </article>

      <article class="card">
        <div class="step">03</div>
        <h3>Try again</h3>
        <p>
          Keep guessing until you find the right number.
          Then start a new game!
        </p>
      </article>

    </div>

    <p>
      Please enter only numbers from 1 to 100.
      You can play as many times as you like.
    </p>

  </section>

  <!-- CONTACT -->
  <section id="contact">

    <div class="eyebrow">Thanks for visiting</div>

    <h2>Contact</h2>

    <div class="panel">

      <p>
        Thank you for looking at my website and playing
        my game. I hope you liked it!
      </p>

      <p>
        If you want to see the project files,
        you can visit my GitHub page:
      </p>

      <a
        class="contact-link"
        href="https://github.com/aruumoldobekova09-lgtm/guess-the-number1"
        target="_blank"
        rel="noopener noreferrer"
      >
        My GitHub project ↗
      </a>

    </div>
  </section>

</main>

<footer>
  Made by Aruuke · Guess the Number
</footer>

<script>

  let secretNumber = Math.floor(Math.random() * 100) + 1;
  let attempts = 0;
  let gameOver = false;

  const form = document.getElementById("guessForm");
  const input = document.getElementById("guessInput");
  const message = document.getElementById("message");
  const attemptCount = document.getElementById("attemptCount");

  form.addEventListener("submit", function(event) {

    event.preventDefault();

    if (gameOver) return;

    const guess = Number(input.value);

    if (
      !Number.isInteger(guess) ||
      guess < 1 ||
      guess > 100
    ) {
      showMessage(
        "Please choose a whole number from 1 to 100.",
        "bad"
      );
      return;
    }

    attempts++;
    attemptCount.textContent = attempts;

    if (guess === secretNumber) {

      showMessage(
        "Well done! You guessed the number in " +
        attempts + " tries!",
        "good"
      );

      gameOver = true;

    } else if (guess < secretNumber) {

      showMessage(
        "Too low! Try a bigger number.",
        ""
      );

    } else {

      showMessage(
        "Too high! Try a smaller number.",
        ""
      );

    }

    input.value = "";

    if (!gameOver) {
      input.focus();
    }

  });

  function showMessage(text, style) {
    message.textContent = text;
    message.className = style;
  }

  document.getElementById("newGame")
    .addEventListener("click", function() {

      secretNumber = Math.floor(Math.random() * 100) + 1;

      attempts = 0;
      gameOver = false;

      attemptCount.textContent = "0";
      input.value = "";

      showMessage(
        "A new number is ready. Good luck!",
        ""
      );

      input.focus();

    });

</script>

</body>
</html>
