# im-sorry-marsya

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Letter For You ❤️</title>

<style>
* {
    box-sizing: border-box;
}

html {
    min-height: 100%;
    overflow-x: hidden;
    overflow-y: auto;
    scroll-behavior: smooth;
}

body {
    margin: 0;
    min-height: 100vh;
    padding: 35px 16px 60px;
    overflow-x: hidden;
    overflow-y: auto;
    font-family: Georgia, serif;
    color: #fff;
    text-align: center;
    background: linear-gradient(145deg, #160d18, #402039, #1b101d);
}

.container {
    width: 100%;
    max-width: 550px;
    margin: 0 auto;
    position: relative;
    z-index: 2;
}

h1 {
    font-size: clamp(26px, 7vw, 36px);
    color: #ffd6e7;
    margin: 15px 0;
}

.subtitle {
    color: #e8c6d5;
    font-size: 15px;
    line-height: 1.6;
}

/* ENVELOPE */

.envelope-area {
    margin: 65px auto 30px;
    width: 220px;
    height: 155px;
    position: relative;
    cursor: pointer;
    perspective: 800px;
    -webkit-tap-highlight-color: transparent;
}

.envelope {
    position: absolute;
    inset: 0;
    background: #d98ca9;
    border-radius: 5px;
    box-shadow: 0 12px 35px #0007;
}

.envelope::before {
    content: "";
    position: absolute;
    inset: 0;
    background: #f0b4cb;
    clip-path: polygon(0 0, 50% 58%, 100% 0);
    z-index: 4;
    transform-origin: top;
    transition: transform 0.8s ease;
}

.envelope::after {
    content: "";
    position: absolute;
    inset: 0;
    background: #c87596;
    clip-path: polygon(0 100%, 50% 43%, 100% 100%);
    z-index: 3;
}

.letter-inside {
    position: absolute;
    left: 12px;
    right: 12px;
    bottom: 10px;
    height: 125px;
    background: #fff5f7;
    border-radius: 4px;
    color: #9b526e;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 27px;
    transition: transform 0.9s ease;
    z-index: 2;
}

.heart-seal {
    position: absolute;
    z-index: 5;
    top: 55%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 34px;
    transition: opacity 0.3s ease;
}

.envelope.open::before {
    transform: rotateX(180deg);
    z-index: 1;
}

.envelope.open .heart-seal {
    opacity: 0;
}

.envelope.open .letter-inside {
    transform: translateY(-95px);
}

.click-hint {
    margin-top: 20px;
    color: #f5c7d9;
    font-size: 14px;
    animation: pulse 1.8s infinite;
}

@keyframes pulse {
    50% { opacity: 0.5; }
}

/* NOTES */

.notes-section {
    display: none;
    margin: 55px auto 0;
    animation: appear 1s ease forwards;
}

.notes-section.visible {
    display: block;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(25px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.note-card {
    display: none;
    background: #fff4f7;
    color: #4a2938;
    border-radius: 15px;
    padding: 30px 24px;
    text-align: left;
    box-shadow: 0 12px 35px #0005;
    line-height: 1.9;
    min-height: 220px;
}

.note-card.active {
    display: block;
    animation: appear 0.5s ease;
}

.note-number {
    color: #c16d8c;
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 15px;
}

.note-card h2 {
    color: #a94f72;
    font-size: 23px;
    margin-top: 0;
}

.note-card p {
    font-size: 16px;
    white-space: pre-line;
}

.navigation {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    margin: 25px 0;
    flex-wrap: wrap;
}

button {
    border: none;
    border-radius: 30px;
    padding: 12px 23px;
    font-family: Georgia, serif;
    font-size: 14px;
    cursor: pointer;
    transition: 0.2s;
}

button:active {
    transform: scale(0.96);
}

.nav-button {
    background: #e8a7c0;
    color: #351b29;
}

.nav-button:hover {
    background: #ffd0e0;
}

.nav-button:disabled {
    opacity: 0.35;
    cursor: not-allowed;
}

.progress {
    color: #f2c8d9;
    font-size: 13px;
    margin: 15px 0;
}

.closing {
    display: none;
    color: #ffd6e7;
    line-height: 1.8;
    margin: 35px 0;
    animation: appear 1s ease;
}

.closing.visible {
    display: block;
}

footer {
    margin-top: 60px;
    color: #cdaaba;
    font-size: 12px;
}

/* Small screens */

@media (max-width: 400px) {
    body {
        padding-left: 12px;
        padding-right: 12px;
    }

    .note-card {
        padding: 24px 19px;
    }

    .note-card p {
        font-size: 15px;
    }
}

</style>
</head>

<body>

<div class="container">

    <h1>A Little Something For You ❤️</h1>

    <p class="subtitle">
        There are a few things I want to tell you.<br>
        Take your time and read them whenever you're ready.
    </p>

    <!-- ENVELOPE SCREEN -->

    <div id="envelopeArea">
        <div class="envelope-area" onclick="openLetter()">
            <div class="envelope" id="envelope">
                <div class="letter-inside">For You ❤️</div>
                <div class="heart-seal">❤️</div>
            </div>
        </div>

        <p class="click-hint">Tap the envelope to open your letter</p>
    </div>

    <!-- NOTES SCREEN -->

    <section class="notes-section" id="notesSection">

        <h1>My Letters To You 💌</h1>

        <div class="note-card active">
            <div class="note-number">Letter 01 — I'm Sorry</div>
            <h2>I'm truly sorry.</h2>
            <p>
I know I've made mistakes, and I know that some of my actions have hurt you.

I'm sorry for the times I've made you sad, disappointed you, or made you feel like you weren't important to me.

I don't want to keep repeating the same mistakes and expecting everything to be okay. You deserve better than that, and I want to show you that I can do better.
            </p>
        </div>

        <div class="note-card">
            <div class="note-number">Letter 02 — The Truth</div>
            <h2>I should have been honest.</h2>
            <p>
I'm sorry for the things I've hidden from you.

Even if I never intended to hurt you, I understand that hiding things can damage your trust in me.

I know that saying sorry doesn't automatically fix everything. Trust takes time, honesty, and actions.

I want to become someone you can feel safe being honest with, just as I should have been with you.
            </p>
        </div>

        <div class="note-card">
            <div class="note-number">Letter 03 — One More Chance</div>
            <h2>Can I try again?</h2>
            <p>
I still want to be your boyfriend, and I still want to make beautiful memories with you.

I'm not promising that I'll become perfect overnight. But I promise to keep working on myself, to be more honest, and to think about how my actions affect you.

I swear on my mother's name that I want to become a better man, not just through my words, but through what I do.

I hope you'll consider giving me another chance. But I understand that the choice is yours, and I will respect whatever you decide.
            </p>
        </div>

        <div class="progress" id="progress">Letter 1 of 3</div>

        <div class="navigation">
            <button class="nav-button" id="previousButton"
                onclick="changeNote(-1)" disabled>
                ← Previous
            </button>

            <button class="nav-button" id="nextButton"
                onclick="changeNote(1)">
                Next →
            </button>
        </div>

        <div class="closing" id="closing">
            <h2>That's Everything ❤️</h2>
            <p>
                Thank you for taking the time to read my letters.<br>
                No matter what, I genuinely hope you know that<br>
                you mean a lot to me.
            </p>
            <p>With love, always. ❤️</p>
        </div>

    </section>

    <footer>
        Made with love ❤️
    </footer>

</div>

<script>
let currentNote = 0;

const notes = document.querySelectorAll(".note-card");
const progress = document.getElementById("progress");
const previousButton = document.getElementById("previousButton");
const nextButton = document.getElementById("nextButton");
const closing = document.getElementById("closing");

function openLetter() {
    const envelope = document.getElementById("envelope");
    const envelopeArea = document.getElementById("envelopeArea");
    const notesSection = document.getElementById("notesSection");

    if (notesSection.classList.contains("visible")) return;

    envelope.classList.add("open");

    setTimeout(() => {
        envelopeArea.style.display = "none";
        notesSection.classList.add("visible");

        notesSection.scrollIntoView({
            behavior: "smooth",
            block: "start"
        });
    }, 850);
}

function changeNote(direction) {
    notes[currentNote].classList.remove("active");

    currentNote += direction;

    notes[currentNote].classList.add("active");

    progress.textContent =
        "Letter " + (currentNote + 1) + " of " + notes.length;

    previousButton.disabled = currentNote === 0;
    nextButton.disabled = currentNote === notes.length - 1;

    closing.classList.toggle(
        "visible",
        currentNote === notes.length - 1
    );

    document.getElementById("notesSection").scrollIntoView({
        behavior: "smooth",
        block: "start"
    });
}
</script>

</body>
</html>
