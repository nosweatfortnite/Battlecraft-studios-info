
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Battlecraft-Studios</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, sans-serif;
}

body {
    background: linear-gradient(135deg, #0f0f1a, #1a1a2e);
    color: #ffffff;
    line-height: 1.6;
}

header {
    background: rgba(0, 0, 0, 0.6);
    padding: 70px 20px;
    text-align: center;
    border-bottom: 2px solid #5da9ff;
}

header h1 {
    font-size: 3rem;
    letter-spacing: 2px;
    margin-bottom: 10px;
}

header p {
    font-size: 1.2rem;
    color: #bcdcff;
}

section {
    max-width: 1000px;
    margin: auto;
    padding: 60px 20px;
}

.card {
    background: rgba(255, 255, 255, 0.05);
    padding: 30px;
    margin-bottom: 30px;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

h2 {
    color: #5da9ff;
    margin-bottom: 15px;
    font-size: 2rem;
}

ul {
    margin-left: 20px;
}

ul li {
    margin: 10px 0;
}

/* FORMS */
form {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

input, textarea, select {
    padding: 12px;
    border-radius: 8px;
    border: none;
    background: #1c1c2e;
    color: white;
    font-size: 1rem;
}

textarea {
    resize: vertical;
    min-height: 110px;
}

button {
    background: #5da9ff;
    color: black;
    font-weight: bold;
    padding: 12px;
    border-radius: 10px;
    cursor: pointer;
    border: none;
    transition: 0.3s;
}

button:hover {
    background: #89c2ff;
}

footer {
    background: #0a0a14;
    text-align: center;
    padding: 25px;
    font-size: 0.9rem;
    color: #aaa;
}

footer span {
    color: #5da9ff;
}

@media (max-width: 768px) {
    header h1 {
        font-size: 2.2rem;
    }

    h2 {
        font-size: 1.6rem;
    }
}
</style>
</head>

<body>

<header>
    <h1>Battlecraft-Studios</h1>
    <p>Creative Gaming Filming & Production</p>
</header>

<!-- INFORMATION SECTION -->
<section>

<div class="card">
    <h2>🎬 Who We Are</h2>
    <p>
        Battlecraft-Studios is a gaming filming production channel dedicated to
        creating cinematic, high-quality content within popular gaming worlds.
        We focus on storytelling, action sequences, and creative visuals.
    </p>
</div>

<div class="card">
    <h2>🎮 What We Film</h2>
    <ul>
        <li>Fortnite cinematics & gameplay productions</li>
        <li>Roblox movies, shorts, and roleplay scenes</li>
        <li>Action-packed edits and creative storytelling</li>
    </ul>
</div>

<div class="card">
    <h2>🎥 Our Mission</h2>
    <p>
        Our mission is to turn games into movies. We aim to push the limits of
        in-game filming by combining creativity, timing, and professional editing
        to deliver unforgettable gaming films.
    </p>
</div>

</section>

<!-- APPLICATIONS & APPEALS -->
<section>

<div class="card">
    <h2>👥 Staff Application</h2>
    <form onsubmit="sendWebhook(event, STAFF)">
        <input placeholder="Discord Username" required>
        <input placeholder="Discord ID" required>
        <textarea placeholder="Why do you want to be part of our team?" required></textarea>
        <select required>
            <option value="">Select Role</option>
            <option>Script Writer</option>
            <option>Actor</option>
            <option>Discord Developer</option>
            <option>ERLC Server Support</option>
        </select>
        <button>Submit Application</button>
    </form>
</div>

<div class="card">
    <h2>🚫 Ban Appeal</h2>
    <form onsubmit="sendWebhook(event, BAN)">
        <input placeholder="Discord Username" required>
        <input placeholder="Roblox or Fortnite Username" required>
        <select required>
            <option value="">What service?</option>
            <option>Discord</option>
            <option>ERLC</option>
            <option>Fortnite</option>
        </select>
        <textarea placeholder="Why should we revoke this ban?" required></textarea>
        <button>Submit Appeal</button>
    </form>
</div>

<div class="card">
    <h2>🔇 Mute Appeal</h2>
    <form onsubmit="sendWebhook(event, MUTE)">
        <input placeholder="Discord Username" required>
        <input placeholder="Reason for mute?" required>
        <input placeholder="How long is the mute?" required>
        <textarea placeholder="Why should this mute be revoked?" required></textarea>
        <button>Submit Appeal</button>
    </form>
</div>

<div class="card">
    <h2>⚠️ Warning Appeal</h2>
    <form onsubmit="sendWebhook(event, WARNING)">
        <input placeholder="Discord Username" required>
        <select required>
            <option value="">Where was the warning given?</option>
            <option>Discord</option>
            <option>ERLC</option>
            <option>Fortnite</option>
        </select>
        <input placeholder="Who gave the warning?" required>
        <textarea placeholder="Why did you get it?" required></textarea>
        <textarea placeholder="Why should we revoke it?" required></textarea>
        <button>Submit Appeal</button>
    </form>
</div>

</section>

<footer>
© 2026 <span>Battlecraft-Studios</span> • All Rights Reserved
</footer>

<script>
const STAFF = "https://discord.com/api/webhooks/1457988304770437190/QbDgds_QIo2i4EPlWQ9Sh-lq0uGrvngS3B9i7qrUPv07QxK26yWma67hZ-WelVaX82vJ";
const BAN = "https://discord.com/api/webhooks/1457988328946139187/GqtQaOAr68nR61GkwaL7x9MhSXEmLdHZ9DGfD36qt6NWGqOFEGv61rCBO1BpifOy6vjv";
const MUTE = "https://discord.com/api/webhooks/1457988350123311124/jyC9rsqjby5tahU778wG2pixS6PtsNNKkUMhCCA6OqDlEOjx7Q8xOonAf9xt0fwXV1XR";
const WARNING = "https://discord.com/api/webhooks/1457988371979698316/tfgDxpTg10C5N89K-51E0l9yAo5STWzRIooP8q-AoECevNDra1JgUmcKdt82YKNeK3Es";

function sendWebhook(e, url) {
    e.preventDefault();
    const fields = e.target.querySelectorAll("input, textarea, select");
    let msg = "**New Submission**\n\n";
    fields.forEach(f => msg += `**${f.placeholder || "Field"}:** ${f.value}\n`);

    fetch(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ content: msg })
    }).then(() => {
        alert("Submission sent successfully!");
        e.target.reset();
    }).catch(() => alert("Error sending submission."));
}
</script>

</body>
</html>
