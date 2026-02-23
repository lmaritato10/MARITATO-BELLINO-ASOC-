# MARITATO-BELLINO-ASOC-[index.htlm.txt](https://github.com/user-attachments/files/25474043/index.htlm.txt)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maritato - Bellino & Asoc.</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

<style>

body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  color: #1a1a1a;
  background: #ffffff;
}

h1, h2, h3 {
  font-family: 'Playfair Display', serif;
}

header {
  height: 100vh;
  background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)),
              url('https://images.unsplash.com/photo-1589829545856-d10d557cf95f');
  background-size: cover;
  background-position: center;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 20px;
}

header h1 {
  font-size: 48px;
  margin-bottom: 10px;
}

header p {
  font-size: 18px;
  margin-bottom: 30px;
}

.btn {
  background: #c5a880;
  color: white;
  padding: 12px 25px;
  border: none;
  text-decoration: none;
  border-radius: 5px;
}

section {
  padding: 80px 20px;
  max-width: 1100px;
  margin: auto;
}

.areas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 30px;
}

.card {
  padding: 25px;
  border: 1px solid #eee;
  border-radius: 8px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}

.nosotros {
  text-align: center;
  max-width: 700px;
}

.contacto {
  background: #f8f8f8;
  border-radius: 10px;
  padding: 40px;
}

form {
  display: grid;
  gap: 15px;
}

input, textarea {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

button {
  background: #1a1a1a;
  color: white;
  padding: 12px;
  border: none;
  cursor: pointer;
}

.whatsapp {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25D366;
  padding: 15px;
  border-radius: 50%;
  color: white;
  text-decoration: none;
  font-size: 20px;
}

footer {
  background: #111;
  color: #aaa;
  text-align: center;
  padding: 25px;
}

</style>
</head>

<body>

<header>
  <div>
    <h1>Maritato - Bellino & Asoc.</h1>
    <p>Abogados especializados en Derecho Civil, Laboral, Penal y de Familia</p>
    <a href="#contacto" class="btn">Solicitar Consulta</a>
  </div>
</header>

<section>
  <h2>Áreas de Práctica</h2>
  <div class="areas">
    <div class="card">
      <h3>Derecho Civil</h3>
      <p>Contratos, daños, sucesiones y responsabilidad civil.</p>
    </div>
    <div class="card">
      <h3>Derecho Laboral</h3>
      <p>Despidos, indemnizaciones y conflictos laborales complejos.</p>
    </div>
    <div class="card">
      <h3>Derecho Penal</h3>
      <p>Defensa penal estratégica en todas las instancias.</p>
    </div>
    <div class="card">
      <h3>Derecho de Familia</h3>
      <p>Divorcios, alimentos, cuidado personal y régimen de visitas.</p>
    </div>
  </div>
</section>

<section class="nosotros">
  <h2>El Estudio</h2>
  <p>
    Maritato - Bellino & Asoc. es un estudio jurídico orientado a brindar soluciones
    concretas con un enfoque estratégico y personalizado. Nuestra práctica se basa en la excelencia,
    la ética profesional y la defensa eficaz de los intereses de nuestros clientes.
  </p>
</section>

<section id="contacto">
  <div class="contacto">
    <h2>Solicitar Turno</h2>
    <form>
      <input type="text" placeholder="Nombre completo" required>
      <input type="email" placeholder="Email" required>
      <input type="tel" placeholder="Teléfono">
      <textarea rows="5" placeholder="Detalle de la consulta"></textarea>
      <button type="submit">Enviar consulta</button>
    </form>
  </div>
</section>

<a class="whatsapp" href="https://wa.me/549XXXXXXXXXX" target="_blank">💬</a>

<footer>
  © 2026 Maritato - Bellino & Asoc. | Todos los derechos reservados
</footer>

</body>
</html>
