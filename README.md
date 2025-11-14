<!DOCTYPE html><html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Classe CM1</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f7fa;
      color: #333;
    }
    header {
      background: #1a73e8;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 20px;
      background: #fff;
      padding: 10px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    nav a {
      text-decoration: none;
      color: #1a73e8;
      font-weight: bold;
    }
    section {
      max-width: 900px;
      margin: 40px auto;
      background: #fff;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    h2 {
      color: #1a73e8;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 15px;
    }
    .gallery img {
      width: 100%;
      border-radius: 10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Classe de CM1</h1>
    <p>Site officiel de la classe</p>
  </header>  <nav>
    <a href="#programme">Programme</a>
    <a href="#devoirs">Devoirs</a>
    <a href="#emploi">Emploi du temps</a>
    <a href="#galerie">Galerie</a>
    <a href="#enseignant">Enseignant</a>
    <a href="#documents">Documents</a>
    <a href="#actus">Actualités</a>
  </nav>  <section id="programme">
    <h2>Programme scolaire</h2>
    <p>Contenu du programme du CM1...</p>
  </section>  <section id="devoirs">
    <h2>Devoirs</h2>
    <p>Liste des devoirs de la semaine...</p>
  </section>  <section id="emploi">
    <h2>Emploi du temps</h2>
    <p>Planning hebdomadaire...</p>
  </section>  <section id="galerie">
    <h2>Galerie photos</h2>
    <div class="gallery">
      <img src="https://via.placeholder.com/300" />
      <img src="https://via.placeholder.com/300" />
      <img src="https://via.placeholder.com/300" />
    </div>
  </section>  <section id="enseignant">
    <h2>Présentation de l'enseignant</h2>
    <p>Informations sur l'enseignant(e)...</p>
  </section>  <section id="documents">
    <h2>Documents à télécharger</h2>
    <ul>
      <li><a href="#">Document 1</a></li>
      <li><a href="#">Document 2</a></li>
    </ul>
  </section>  <section id="actus">
    <h2>Actualités</h2>
    <p>Dernières nouvelles de la classe...</p>
  </section>
</body>
</html>
