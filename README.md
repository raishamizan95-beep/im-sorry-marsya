# im-sorry-marsya

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}


body {
    min-height: 100vh;
    font-family: Georgia, serif;
    background: linear-gradient(135deg, #160d18, #301629, #160d18);
    color: white;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    overflow-x: hidden;
    overflow-y: auto;
    padding: 40px 20px;
}


.heart {
    position: fixed;
    bottom: -30px;
    color: #ff8eae;
    opacity: 0.5;
    animation: floatUp 8s linear infinite;
    pointer-events: none;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.container {
    width: 100%;
    max-width: 550px;
    text-align: center;
    position: relative;
    z-index: 2;
}

.small-title {
    color: #ff9fba;
    letter-spacing: 4px;
    font-size: 12px;
    text-transform: uppercase;
    margin-bottom: 15px;
}

h1 {
    font-size: clamp(30px, 7vw, 43px);
    margin-bottom: 12px;
}

.subtitle {
    color: #d8b8c7;
    font-size: 14px;
    margin-bottom: 30px;
}

.card {
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,170,195,0.3);
    border-radius: 22px;
    padding: 35px 28px;
    min-height: 320px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    box-shadow: 0 15px 50px rgba(0,0,0,0.3);
    backdrop-filter: blur(12px);
    transition: opacity 0.25s ease, transform 0.25s ease;
}

.note-number {
    color: #ff9fba;
    font-size: 12px;
    letter-spacing: 3px;
    margin-bottom: 20px;
}

.note-title {
    font-size: 27px;
    margin-bottom: 22px;
    color: #ffd6e2;
}

.note-text {
    font-size: 17px;
    line-height: 1.9;
    color: #f4e6ed;
    white-space: pre-line;
}

.heart-icon {
    font-size: 30px;
    margin-top: 25px;
}

.navigation {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 25px;
    margin-top: 28px;
}

button {
    border: 1px solid #ff9fba;
    background: transparent;
    color: white;
    padding: 12px 22px;
    border-radius: 30px;
    font-size: 14px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #ff9fba;
    color: #28121e;
}

button:disabled {
    opacity: 0.3;
    cursor: not-allowed;
}

.dots {
    display: flex;
    justify-content: center;
    gap: 9px;
    margin-top: 25px;
}

.dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: #765263;
    transition: 0.3s;
}

.dot.active {
    background: #ff9fba;
    transform: scale(1.3);
}

.footer {
    margin-top: 30px;
    color: #b995a6;
    font-size: 12px;
    letter-spacing: 1px;
}

@media(max-width: 480px) {
    .card {
        padding: 30px 22px;
        min-height: 350px;
    }

    .note-text {
        font-size: 15px;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="small-title">A letter from my heart</div>

    <h1>For You ❤️</h1>

    <p class="subtitle">
        There are some things I need you to know.
    </p>

    <div class="card" id="card">

        <div class="note-number" id="number">
            NOTE 01 / 03
        </div>

        <div class="note-title" id="title">
            I'm Sorry
        </div>

        <div class="note-text" id="message">
            My love, I know I've made mistakes...
        </div>

        <div class="heart-icon">♡</div>

    </div>

    <div class="navigation">

        <button id="previous" onclick="changeNote(-1)">
            ← Previous
        </button>

        <button id="next" onclick="changeNote(1)">
            Next →
        </button>

    </div>

    <div class="dots" id="dots"></div>

    <div class="footer">
        MADE WITH LOVE, JUST FOR YOU ❤️
    </div>

</div>

<script>

const notes = [

{
    title: "I'm Sorry, My Love",
    message: `I know I've messed things up more times than I should have.

I'm sorry for the times I've made you sad, for the moments I've disappointed you, and for the things I've done that made you question how much you mean to me.

I know that being a boyfriend isn't just about saying "I love you". It's about showing it through my actions, understanding your feelings and making you feel appreciated.

I hate knowing that someone I love so much has had to feel hurt because of me.

I'm not going to pretend that I'm perfect. I know I have a lot to work on, and I'm truly sorry for not being the boyfriend you deserve.`
},

{
    title: "I'm Sorry for Hiding Things",
    message: `I'm also sorry for hiding things from you.

I know that keeping things from you can hurt your trust in me, and I understand why you might feel disappointed or upset.

I never intended to hurt you or make you feel like you couldn't trust me. But I understand that my intentions don't erase the way my actions made you feel.

I should have been honest with you from the beginning. You deserve honesty, not excuses or half-truths.

I want to learn to communicate better, be more open with you and make sure that you never have to wonder whether I'm being truthful.`
},

{
    title: "Please Give Me a Chance",
    message: `I'm so sorry, my love.

I really don't want to lose you. I still want us, and I hope you can find it in your heart to consider accepting me back as your boyfriend.

I promise, on my mother's name, that I will do my best to become better. Not just through promises, but through my actions, honesty and the way I treat you every day.

I know I cannot demand forgiveness or expect you to trust me immediately. I know I have to earn that trust again.

Please don't leave without knowing how truly sorry I am and how much I still want to make things right.

I love you. I hope we can have another chance, but I will respect your feelings and your decision.

I'm sorry, from the bottom of my heart. ❤️`
}

];

let current = 0;

const card = document.getElementById("card");
const number = document.getElementById("number");
const title = document.getElementById("title");
const message = document.getElementById("message");
const previous = document.getElementById("previous");
const next = document.getElementById("next");
const dots = document.getElementById("dots");

function renderNote() {

    card.style.opacity = "0";
    card.style.transform = "translateX(15px)";

    setTimeout(() => {

        number.textContent =
            `NOTE 0${current + 1} / 03`;

        title.textContent = notes[current].title;
        message.textContent = notes[current].message;

        previous.disabled = current === 0;
        next.disabled = current === notes.length - 1;

        dots.innerHTML = "";

        notes.forEach((note, index) => {

            const dot = document.createElement("div");
            dot.className = "dot" +
                (index === current ? " active" : "");

            dots.appendChild(dot);

        });

        card.style.opacity = "1";
        card.style.transform = "translateX(0)";

    }, 180);
}

function changeNote(direction) {

    const newIndex = current + direction;

    if (newIndex < 0 || newIndex >= notes.length) {
        return;
    }

    current = newIndex;
    renderNote();

}

// Mobile swipe support

let touchStartX = 0;
let touchEndX = 0;

card.addEventListener("touchstart", (event) => {
    touchStartX = event.changedTouches[0].screenX;
});

card.addEventListener("touchend", (event) => {

    touchEndX = event.changedTouches[0].screenX;

    const distance = touchStartX - touchEndX;

    if (distance > 50) {
        changeNote(1);
    }

    if (distance < -50) {
        changeNote(-1);
    }

});

// Floating hearts

function createHeart() {

    const heart = document.createElement("div");

    heart.className = "heart";
    heart.textContent = "♥";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize =
        (12 + Math.random() * 20) + "px";

    heart.style.animationDuration =
        (5 + Math.random() * 6) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 11000);
}

setInterval(createHeart, 800);

renderNote();

</script>

</body>
</html>
