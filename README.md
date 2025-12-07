<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEOHABIT 3D — Construção & Design Instantâneo</title>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
/* ===== GLOBAL ===== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #f3f3f3;
    color: #222;
    line-height: 1.6;
}

/* ===== HEADER / MENU ===== */
header {
    background: #111;
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 1000;
    padding: 15px 30px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    color: #fdd835;
    font-size: 24px;
    letter-spacing: 1px;
}

nav a {
    color: #fff;
    margin-left: 20px;
    text-decoration: none;
    font-weight: 400;
    transition: 0.3s;
}

nav a:hover {
    color: #fdd835;
}

/* ===== HERO ===== */
.hero {
    margin-top: 80px;
    background: url('https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
    height: 80vh;
    display: flex;
    align-items: center;
    padding: 40px;
    color: white;
    text-shadow: 0 3px 10px #000;
}

.hero h2 {
    font-size: 45px;
    max-width: 600px;
    line-height: 1.2;
}

.hero p {
    margin-top: 15px;
    font-size: 20px;
    max-width: 500px;
}

/* ===== SECTIONS ===== */
section {
    padding: 60px 40px;
}

h2 {
    margin-bottom: 20px;
    font-size: 28px;
    color: #444;
}

/* ===== CARDS ===== */
.card {
    background: white;
    padding: 20px;
    margin: 15px 0;
    border-radius: 12px;
    box-shadow: 0 3px 10px #0001;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-3px);
    box-shadow: 0 5px 20px #0002;
}

.card h3 {
    margin-bottom: 10px;
}

/* ===== CATÁLOGO ===== */
.catalog ul {
    list-style: none;
}

.catalog li {
    background: white;
    padding: 15px;
    margin: 10px 0;
    border-radius: 10px;
    box-shadow: 0 2px 8px #0001;
    display: flex;
    justify-content: space-between;
}

/* ===== CONTATO ===== */
.contact-box {
    background: #fff;
    padding: 25px;
    max-width: 500px;
    border-radius: 15px;
    box-shadow: 0 3px 15px #0002;
}

.contact-box input,
.contact-box textarea {
    width: 100%;
    padding: 12px;
    margin: 10px 0;
    border-radius: 6px;
    border: 1px solid #ccc;
    font-size: 16px;
}

.contact-box button {
    background: #111;
    color: #fdd835;
    padding: 12px 20px;
    border: none;
    border-radius: 8px;
    font-size: 18px;
    cursor: pointer;
    width: 100%;
    transition: 0.3s;
}

.contact-box button:hover {
    background: #333;
}

/* ===== FOOTER ===== */
footer {
    background: #111;
    color: white;
    padding: 15px;
    text-align: center;
    margin-top: 40px;
}

/* ===== RESPONSIVO ===== */
@media (max-width: 768px) {
    nav { display: none; }
    .hero h2 { font-size: 32px; }
    .hero p { font-size: 18px; }
}
</style>
</head>
<body>

<!-- MENU -->
<header>
    <h1>NEOHABIT 3D</h1>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#servicos">Serviços</a>
        <a href="#catalogo">Catálogo</a>
        <a href="#contato">Contato</a>
    </nav>
</header>

<!-- HERO -->
<div class="hero">
    <div>
        <h2>Construção e Design 3D em Tempo Recorde</h2>
        <p>Casas, móveis e soluções arquitetônicas criadas com Impressão 3D Industrial de última geração.</p>
    </div>
</div>

<!-- SOBRE -->
<section id="sobre">
    <h2>Sobre Nós</h2>
    <p>
        A <strong>NEOHABIT 3D</strong> é pioneira na criação de casas e mobiliários impressos
        diretamente no local da construção, utilizando impressoras 3D industriais de altíssima performance.
        Nosso foco é velocidade, resistência e sustentabilidade.
    </p>
</section>

<!-- SERVIÇOS -->
<section id="servicos">
    <h2>Serviços</h2>

    <div class="card">
        <h3>Construção de Casas em 3D</h3>
        <p>Estruturas completas impressas em até 48 horas com concreto especial reforçado.</p>
    </div>

    <div class="card">
        <h3>Móveis Impressos na Hora</h3>
        <p>Sofás, camas, bancadas, estantes e soluções personalizadas criadas dentro da sua casa.</p>
    </div>

    <div class="card">
        <h3>Design Paramétrico</h3>
        <p>Projetos exclusivos gerados por algoritmos e modelagem avançada.</p>
    </div>

</section>

<!-- CATÁLOGO -->
<section id="catalogo" class="catalog">
    <h2>Catálogo de Móveis</h2>

    <ul>
        <li><span>Cama NeoDream</span> <strong>R$ 1.200</strong></li>
        <li><span>FlowLine Guarda-Roupa</span> <strong>R$ 1.500</strong></li>
        <li><span>MonoBlock Sofá</span> <strong>R$ 2.100</strong></li>
        <li><span>Bancada Hybrid</span> <strong>R$ 2.500</strong></li>
    </ul>
</section>

<!-- CONTATO -->
<section id="contato">
    <h2>Contato</h2>

    <div class="contact-box">
        <form onsubmit="sendWhatsApp(event)">
            <input type="text" id="nome" placeholder="Seu nome" required>
            <input type="text" id="whats" placeholder="Seu WhatsApp" required>
            <textarea id="msg" rows="4" placeholder="Mensagem" required></textarea>
            <button type="submit">Enviar via WhatsApp</button>
        </form>
    </div>
</section>

<script>
function sendWhatsApp(e) {
    e.preventDefault();
    const nome = document.getElementById("nome").value;
    const whats = document.getElementById("whats").value;
    const msg = document.getElementById("msg").value;

    const texto = `Olá, meu nome é ${nome}. Meu WhatsApp é ${whats}.%0A%0A${msg}`;
    const numero = "5599999999999"; // <- COLOQUE SEU NÚMERO AQUI COM DDI

    window.open(`https://wa.me/${numero}?text=${texto}`, "_blank");
}
</script>

<footer>
    © 2025 NEOHABIT 3D — Todos os direitos reservados.
</footer>

</body>
</html>
