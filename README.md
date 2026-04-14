<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="LOCKIT, candau intel·ligent amb alarma i GPS per a bicicletes, patinets i motos." />
  <meta name="keywords" content="candau intel·ligent, seguretat per a bicicletes, GPS per a patinets, alarma per a motos, lockit" />
  <title>LOCKIT | Seguretat intel·ligent</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background-color: #f4f7fa;
      color: #1f2d3d;
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, #0b1f3a, #16b6c9);
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    .logo {
      width: 320px;
      max-width: 90%;
      height: auto;
      margin-bottom: 20px;
      display: block;
      margin-left: auto;
      margin-right: auto;
    }

    header h1 {
      font-size: 2.8rem;
      margin-bottom: 10px;
      letter-spacing: 2px;
    }

    header p {
      font-size: 1.1rem;
      max-width: 760px;
      margin: 0 auto;
    }

    nav {
      background-color: #0b1f3a;
      padding: 15px;
      text-align: center;
      position: sticky;
      top: 0;
      z-index: 20;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 12px;
      font-weight: bold;
      cursor: pointer;
    }

    nav a:hover {
      color: #16b6c9;
    }

    section {
      display: none;
      padding: 50px 20px;
      max-width: 1100px;
      margin: auto;
    }

    section.active {
      display: block;
    }

    h2 {
      color: #0b1f3a;
      margin-bottom: 20px;
      font-size: 2rem;
      text-align: center;
    }

    .intro, .about, .contact, .shop {
      text-align: center;
    }

    .cards, .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 4px 14px rgba(0,0,0,0.08);
      text-align: center;
    }

    .card h3 {
      color: #16b6c9;
      margin-bottom: 10px;
    }

    .price {
      font-size: 1.3rem;
      font-weight: bold;
      color: #0b1f3a;
      margin: 12px 0;
    }

    .features {
      text-align: left;
      margin: 15px 0;
      padding-left: 18px;
    }

    .btn {
      display: inline-block;
      background-color: #16b6c9;
      color: white;
      padding: 12px 20px;
      text-decoration: none;
      border: none;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
      margin-top: 10px;
    }

    .btn:hover {
      background-color: #1199aa;
    }

    .btn-secondary {
      background-color: #0b1f3a;
    }

    .btn-secondary:hover {
      background-color: #153b6b;
    }

    form {
      max-width: 600px;
      margin: 30px auto;
      display: flex;
      flex-direction: column;
      gap: 15px;
    }

    input, textarea, select {
      padding: 12px;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 1rem;
    }

    .social-links {
      margin-top: 20px;
    }

    .social-links {
      margin-top: 20px;
      display: flex;
      justify-content: center;
      gap: 18px;
      align-items: center;
    }

    .social-links a {
      width: 52px;
      height: 52px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: white;
      border-radius: 50%;
      text-decoration: none;
      font-size: 1.6rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.12);
      transition: transform 0.2s ease;
    }

    .social-links a:hover {
      transform: scale(1.1);
    }

    .footer-logo {
      width: 180px;
      max-width: 80%;
      height: auto;
      margin-bottom: 15px;
      display: block;
      margin-left: auto;
      margin-right: auto;
    }

    .cart-box {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 4px 14px rgba(0,0,0,0.08);
      max-width: 800px;
      margin: 30px auto 0;
      text-align: left;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #e5e5e5;
      padding: 12px 0;
      gap: 12px;
    }

    .cart-item:last-child {
      border-bottom: none;
    }

    .cart-total {
      font-size: 1.2rem;
      font-weight: bold;
      margin-top: 15px;
      text-align: right;
      color: #0b1f3a;
    }

    .empty-cart {
      text-align: center;
      color: #666;
    }

    footer {
      background-color: #0b1f3a;
      color: white;
      text-align: center;
      padding: 25px 15px;
      margin-top: 40px;
    }

    @media (max-width: 700px) {
      nav a {
        display: inline-block;
        margin: 6px 8px;
      }

      .cart-item {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <header>
    <img class="logo" src="0.png" alt="Logo LOCKIT" />
    <p>Seguretat intel·ligent per protegir bicicletes, patinets i motos amb candau, alarma i GPS en un únic dispositiu.</p>
  </header>

  <nav>
    <a onclick="showSection('inici')">Inici</a>
    <a onclick="showSection('productes')">Productes</a>
    <a onclick="showSection('funcionament')">Com funciona</a>
    <a onclick="showSection('empresa')">Sobre nosaltres</a>
    <a onclick="showSection('botiga')">Botiga online</a>
    <a onclick="showSection('contacte')">Contacte</a>
    <a onclick="showSection('carret')">Carret (<span id="cart-count">0</span>)</a>
  </nav>

  <section id="inici" class="intro active">
    <h2>Inici</h2>
    <p>LOCKIT és una empresa innovadora especialitzada en sistemes de seguretat per a la mobilitat urbana. El nostre objectiu és reduir els robatoris de bicicletes, patinets i motos amb una solució moderna, pràctica i eficaç.</p>
    <div class="cards">
      <div class="card">
        <h3>Protecció total</h3>
        <p>Candau, alarma i GPS integrats en un únic dispositiu.</p>
      </div>
      <div class="card">
        <h3>Control des del mòbil</h3>
        <p>Aplicació connectada per rebre avisos i localitzar el vehicle.</p>
      </div>
      <div class="card">
        <h3>Seguretat urbana</h3>
        <p>Dissenyat per protegir bicicletes, patinets i motos a la ciutat.</p>
      </div>
    </div>
  </section>

  <section id="productes">
    <h2>Productes</h2>
    <div class="products-grid">
      <div class="card">
        <h3>LOCKIT Basic</h3>
        <p class="price">79,99 €</p>
        <p>Candau intel·ligent amb alarma integrada per a bicicletes i patinets.</p>
        <ul class="features">
          <li>Bloqueig resistent</li>
          <li>Alarma sonora</li>
          <li>Bateria recarregable</li>
        </ul>
        <button class="btn" onclick="addToCart('LOCKIT Basic', 79.99)">Afegir al carret</button>
      </div>

      <div class="card">
        <h3>LOCKIT GPS</h3>
        <p class="price">119,99 €</p>
        <p>Model amb geolocalització en temps real i notificacions al mòbil.</p>
        <ul class="features">
          <li>GPS en temps real</li>
          <li>Alarma integrada</li>
          <li>App mòbil</li>
        </ul>
        <button class="btn" onclick="addToCart('LOCKIT GPS', 119.99)">Afegir al carret</button>
      </div>

      <div class="card">
        <h3>LOCKIT Moto</h3>
        <p class="price">149,99 €</p>
        <p>Versió reforçada per a motos amb màxima resistència i seguretat.</p>
        <ul class="features">
          <li>Estructura robusta</li>
          <li>GPS i alarma potent</li>
          <li>Control des de l’app</li>
        </ul>
        <button class="btn" onclick="addToCart('LOCKIT Moto', 149.99)">Afegir al carret</button>
      </div>

      <div class="card">
        <h3>Subscripció LOCKIT Care</h3>
        <p class="price">9,99 €/mes</p>
        <p>Servei de subscripció amb assistència tècnica, suport premium i actualitzacions.</p>
        <ul class="features">
          <li>Suport prioritari</li>
          <li>Ajuda tècnica</li>
          <li>Actualitzacions i avantatges</li>
        </ul>
        <button class="btn btn-secondary" onclick="addToCart('Subscripció LOCKIT Care', 9.99)">Contractar subscripció</button>
      </div>
    </div>
  </section>

  <section id="funcionament">
    <h2>Com funciona</h2>
    <div class="cards">
      <div class="card">
        <h3>Alarma</h3>
        <p>Quan algú intenta manipular el vehicle, l’alarma sonora s’activa immediatament.</p>
      </div>
      <div class="card">
        <h3>GPS</h3>
        <p>El sistema de geolocalització permet localitzar el vehicle en temps real.</p>
      </div>
      <div class="card">
        <h3>App mòbil</h3>
        <p>L’usuari pot controlar el dispositiu, rebre notificacions i consultar la ubicació des del mòbil.</p>
      </div>
    </div>
  </section>

  <section id="empresa" class="about">
    <h2>Sobre nosaltres</h2>
    <p><strong>Missió:</strong> oferir un sistema de seguretat intel·ligent que protegeixi bicicletes, patinets i motos mitjançant un candau amb alarma i GPS.</p>
    <p><strong>Visió:</strong> arribar a ser una marca de referència en el sector de la seguretat per a la mobilitat urbana.</p>
    <p><strong>Valors:</strong> seguretat, innovació, confiança, responsabilitat i sostenibilitat.</p>
  </section>

  <section id="botiga" class="shop">
    <h2>Botiga online</h2>
    <p>Compra directament els nostres productes i afegeix-los al carret. També pots contractar la subscripció LOCKIT Care.</p>
    <button class="btn" onclick="showSection('productes')">Veure productes</button>
    <button class="btn btn-secondary" onclick="showSection('carret')">Anar al carret</button>
  </section>

  <section id="carret">
    <h2>Carret de compra</h2>
    <div class="cart-box">
      <div id="cart-items" class="empty-cart">El carret està buit.</div>
      <div id="cart-total" class="cart-total">Total: 0,00 €</div>
      <div style="text-align:right; margin-top:20px;">
        <button class="btn btn-secondary" onclick="clearCart()">Buidar carret</button>
        <button class="btn" onclick="checkout()">Finalitzar compra</button>
      </div>
    </div>
  </section>

  <section id="contacte" class="contact">
    <h2>Contacte</h2>
    <p>Si vols més informació sobre LOCKIT, pots contactar amb nosaltres a través del formulari o dels nostres canals.</p>
    <form>
      <input type="text" placeholder="Nom" />
      <input type="email" placeholder="Correu electrònic" />
      <textarea placeholder="Escriu el teu missatge" rows="5"></textarea>
      <button type="button" class="btn">Enviar</button>
    </form>
    <p><strong>Email:</strong> info@lockit.com</p>
    <p><strong>Instagram:</strong> @lockit_official</p>
    <div class="social-links">
      <a href="https://www.instagram.com" target="_blank" title="Instagram">📷</a>
      <a href="https://www.tiktok.com" target="_blank" title="TikTok">🎵</a>
      <a href="https://www.facebook.com" target="_blank" title="Facebook">📘</a>
    </div>
  </section>

  <footer>
    <img class="footer-logo" src="0.png" alt="Logo LOCKIT" />
    <p>&copy; 2026 LOCKIT. Tots els drets reservats.</p>
  </footer>

  <script>
    const cart = [];

    function showSection(sectionId) {
      const sections = document.querySelectorAll('section');
      sections.forEach(section => section.classList.remove('active'));
      document.getElementById(sectionId).classList.add('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function addToCart(name, price) {
      cart.push({ name, price });
      renderCart();
      alert(name + ' s\'ha afegit al carret.');
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      renderCart();
    }

    function clearCart() {
      cart.length = 0;
      renderCart();
    }

    function renderCart() {
      const cartItems = document.getElementById('cart-items');
      const cartTotal = document.getElementById('cart-total');
      const cartCount = document.getElementById('cart-count');

      cartCount.textContent = cart.length;

      if (cart.length === 0) {
        cartItems.innerHTML = 'El carret està buit.';
        cartItems.className = 'empty-cart';
        cartTotal.textContent = 'Total: 0,00 €';
        return;
      }

      cartItems.className = '';
      let total = 0;
      cartItems.innerHTML = cart.map((item, index) => {
        total += item.price;
        return `
          <div class="cart-item">
            <div>
              <strong>${item.name}</strong><br>
              <span>${item.price.toFixed(2).replace('.', ',')} €</span>
            </div>
            <button class="btn btn-secondary" onclick="removeFromCart(${index})">Eliminar</button>
          </div>
        `;
      }).join('');

      cartTotal.textContent = 'Total: ' + total.toFixed(2).replace('.', ',') + ' €';
    }

    function checkout() {
      if (cart.length === 0) {
        alert('El carret està buit.');
        return;
      }
      alert('Compra simulada realitzada correctament.');
      clearCart();
    }
  </script>

</body>
</html>
