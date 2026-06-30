<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>La Esquina Doctrinal</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: Arial, sans-serif;
    }

    body {
        line-height: 1.6;
        background: #f5f5f5;
        color: #222;
    }

    header {
        background: #0b3d2e;
        color: white;
        padding: 15px 20px;
        position: sticky;
        top: 0;
        z-index: 1000;
    }

    .container {
        max-width: 1100px;
        margin: auto;
        padding: 20px;
    }

    nav {
        display: flex;
        justify-content: space-between;
        align-items: center;
        flex-wrap: wrap;
    }

    nav a {
        color: white;
        margin: 5px 10px;
        text-decoration: none;
        font-weight: bold;
        cursor: pointer;
    }

    .hero {
        text-align: center;
        padding: 80px 20px;
        background: white;
    }

    .hero h1 {
        font-size: 2.5rem;
        color: #0b3d2e;
    }

    .hero p {
        margin-top: 10px;
        font-size: 1.2rem;
    }

    .btn {
        display: inline-block;
        margin-top: 20px;
        padding: 10px 20px;
        background: #0b3d2e;
        color: white;
        border-radius: 5px;
        text-decoration: none;
    }

    section {
        padding: 60px 20px;
        background: white;
        margin-top: 10px;
    }

    h2 {
        color: #0b3d2e;
        margin-bottom: 20px;
    }

    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
        gap: 15px;
    }

    .card {
        background: #f0f0f0;
        padding: 15px;
        border-radius: 10px;
    }

    footer {
        text-align: center;
        padding: 20px;
        background: #0b3d2e;
        color: white;
        margin-top: 20px;
    }

    .lang-btn {
        background: #fff;
        color: #0b3d2e;
        padding: 5px 10px;
        border-radius: 5px;
        cursor: pointer;
        font-weight: bold;
    }
</style>
</head>

<body>

<header>
    <nav class="container">
        <div><strong>La Esquina Doctrinal</strong></div>
        <div>
            <a onclick="show('home')">Home</a>
            <a onclick="show('salvacion')">Salvación</a>
            <a onclick="show('temas')">Temas</a>
            <a onclick="show('contacto')">Contacto</a>
            <span class="lang-btn" onclick="toggleLang()">ES / EN</span>
        </div>
    </nav>
</header>

<!-- HOME -->
<section id="home" class="container">
    <div class="hero">
        <h1 id="title">Bienvenidos a La Esquina Doctrinal</h1>
        <p id="subtitle">Enseñanza bíblica clara centrada en la Palabra de Dios</p>
        <a class="btn" onclick="show('salvacion')" id="btn1">Ver Plan de Salvación</a>
    </div>
</section>

<!-- SALVACION -->
<section id="salvacion" class="container" style="display:none;">
    <h2 id="s1">Plan de Salvación</h2>
    <p id="s2">
        Dios nos ama y envió a su Hijo Jesucristo para salvarnos del pecado.
        La salvación es un regalo que se recibe por fe.
    </p>
</section>

<!-- TEMAS -->
<section id="temas" class="container" style="display:none;">
    <h2 id="t1">Temas del Evangelio - Principios Básicos</h2>

    <div class="grid">
        <div class="card"><strong>Fe</strong><p id="t2">Creer en Dios y confiar en Su Palabra.</p></div>
        <div class="card"><strong>Arrepentimiento</strong><p id="t3">Dejar el pecado y volver a Dios.</p></div>
        <div class="card"><strong>Bautismo</strong><p id="t4">Obediencia pública a Cristo.</p></div>
        <div class="card"><strong>Espíritu Santo</strong><p id="t5">Recibir poder y guía de Dios.</p></div>
        <div class="card"><strong>Perseverancia</strong><p id="t6">Permanecer fiel hasta el fin.</p></div>
    </div>
</section>

<!-- CONTACTO -->
<section id="contacto" class="container" style="display:none;">
    <h2 id="c1">Contacto</h2>
    <p>Email: contacto@laesquinadoctrinal.org</p>
</section>

<footer>
    <p>© 2026 La Esquina Doctrinal</p>
</footer>

<script>
let lang = "es";

function show(id){
    document.querySelectorAll("section").forEach(s => s.style.display="none");
    document.getElementById(id).style.display="block";
}

function toggleLang(){
    lang = (lang === "es") ? "en" : "es";

    if(lang === "en"){
        document.getElementById("title").innerText = "Welcome to The Doctrinal Corner";
        document.getElementById("subtitle").innerText = "Clear biblical teaching centered on God's Word";
        document.getElementById("btn1").innerText = "View Salvation Plan";

        document.getElementById("s1").innerText = "Salvation Plan";
        document.getElementById("s2").innerText = "God loves us and sent Jesus to save us from sin.";

        document.getElementById("t1").innerText = "Gospel Topics - Basic Principles";
        document.getElementById("t2").innerText = "Believe in God and His Word.";
        document.getElementById("t3").innerText = "Turn away from sin and return to God.";
        document.getElementById("t4").innerText = "Public obedience to Christ.";
        document.getElementById("t5").innerText = "Receive God’s power and guidance.";
        document.getElementById("t6").innerText = "Remain faithful until the end.";

        document.getElementById("c1").innerText = "Contact";
    } else {
        location.reload();
    }
}
</script>

</body>
</html>
🚀 LO QUE YA TIENES

✔ Sitio profesional base
