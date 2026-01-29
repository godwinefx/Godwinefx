<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Godwine FX | Site Officiel</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- STYLE CSS -->
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: #0f0f0f;
            color: white;
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, #000, #1a1a1a);
            padding: 40px 20px;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            color: #00ffcc;
        }

        header p {
            margin-top: 10px;
            color: #ccc;
        }

        nav {
            background: #111;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #00ffcc;
        }

        section {
            padding: 40px 20px;
            max-width: 1000px;
            margin: auto;
        }

        .card {
            background: #1c1c1c;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,255,204,0.1);
        }

        h2 {
            color: #00ffcc;
            margin-bottom: 15px;
        }

        ul li {
            margin-left: 20px;
            margin-bottom: 8px;
        }

        button {
            background: #00ffcc;
            color: black;
            border: none;
            padding: 12px 25px;
            font-size: 16px;
            border-radius: 25px;
            cursor: pointer;
            margin-top: 15px;
        }

        button:hover {
            background: white;
        }

        footer {
            background: #000;
            text-align: center;
            padding: 20px;
            color: #aaa;
        }

        /* Animation */
        .fade {
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.8s ease;
        }

        .fade.show {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>

<body>

<header>
    <h1>Godwine FX</h1>
    <p>Trader • Créateur • Apprenant du code</p>
</header>

<nav>
    <a href="#accueil">Accueil</a>
    <a href="#apropos">À propos</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section id="accueil" class="fade">
    <div class="card">
        <h2>Bienvenue</h2>
        <p>
            Bienvenue sur mon site officiel.  
            Ici je partage le trading, le savoir et la discipline.
        </p>
        <button onclick="salut()">Clique ici</button>
    </div>
</section>

<section id="apropos" class="fade">
    <div class="card">
        <h2>À propos de moi</h2>
        <p>
            Je m'appelle <strong>Godwine</strong>.  
            Je m'intéresse au trading (Forex, crypto), à la technologie
            et au développement personnel.
        </p>
    </div>
</section>

<section id="services" class="fade">
    <div class="card">
        <h2>Mes services</h2>
        <ul>
            <li>Initiation au trading</li>
            <li>Analyse de marché</li>
            <li>Création de sites simples</li>
            <li>Motivation & discipline</li>
        </ul>
    </div>
</section>

<section id="contact" class="fade">
    <div class="card">
        <h2>Contact</h2>
        <p>Email : assogbagodwinevignonjean@gmail.com</p>
        <p>WhatsApp : +229 0144233429</p>
    </div>
</section>

<footer>
    <p>© 2026 - Godwine FX | Tous droits réservés</p>
</footer>

<!-- JAVASCRIPT -->
<script>
    function salut() {
        alert("Bienvenue sur le site de Godwine FX 🚀");
    }

    // Animation au scroll
    const fades = document.querySelectorAll('.fade');

    function reveal() {
        fades.forEach(el => {
            const top = el.getBoundingClientRect().top;
            const windowHeight = window.innerHeight;

            if (top < windowHeight - 100) {
                el.classList.add('show');
            }
        });
    }

    window.addEventListener('scroll', reveal);
    reveal();
</script>

</body>
</html>
