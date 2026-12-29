# eurostyle
```

<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="EUROSTYLE – Discover the best of Europe. Odkrywaj inspiracje do domu, stylu, urody i nowoczesnych gadżetów.">
<title>EUROSTYLE | Discover the Best of Europe</title>
<style>
:root {
  --green:#153c32;
  --green2:#214d40;
  --gold:#c5a66b;
  --cream:#f7f5ef;
  --white:#fff;
  --text:#26332d;
}
* { box-sizing:border-box; }
html { scroll-behavior:smooth; }
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--cream);
  color:var(--text);
}
header {
  background:var(--green);
  color:white;
  padding:22px 6%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:18px;
}
.logo {
  font-family:Georgia,serif;
  font-size:30px;
  letter-spacing:4px;
  color:var(--gold);
}
nav { display:flex; flex-wrap:wrap; gap:20px; }
nav a {
  color:white;
  text-decoration:none;
  font-size:13px;
  letter-spacing:1px;
}
select {
  padding:9px;
  border:1px solid var(--gold);
  background:var(--green);
  color:white;
}
.hero {
  min-height:470px;
  background:linear-gradient(120deg,#153c32,#376354);
  color:white;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:65px 20px;
}
.hero .eyebrow {
  color:var(--gold);
  letter-spacing:5px;
  font-size:12px;
}
h1 {
  font-family:Georgia,serif;
  font-size:clamp(42px,8vw,76px);
  font-weight:normal;
  margin:22px 0;
}
.hero p {
  max-width:620px;
  line-height:1.8;
  color:#e8e8df;
}
.gold-line {
  width:65px;
  height:2px;
  background:var(--gold);
  margin:15px auto;
}
.button {
  display:inline-block;
  margin-top:20px;
  padding:14px 28px;
  border:1px solid var(--gold);
  color:var(--gold);
  text-decoration:none;
  letter-spacing:2px;
  font-size:12px;
}
section {
  padding:75px 7%;
  text-align:center;
}
.section-title {
  font-family:Georgia,serif;
  font-size:36px;
  font-weight:normal;
  color:var(--green);
}
.intro {
  max-width:680px;
  margin:0 auto;
  line-height:1.8;
  color:#66716b;
}
.categories {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:22px;
  margin-top:45px;
}
.category {
  background:white;
  padding:38px 22px;
  border-bottom:3px solid var(--gold);
  min-height:210px;
  display:flex;
  flex-direction:column;
  justify-content:center;
}
.category .symbol {
  font-size:34px;
  margin-bottom:16px;
}
.category h3 {
  font-family:Georgia,serif;
  font-size:22px;
  font-weight:normal;
  color:var(--green);
}
.category p {
  font-size:13px;
  line-height:1.7;
  color:#758078;
}
.about {
  background:#eeeae0;
}
.about-content {
  max-width:760px;
  margin:auto;
  line-height:1.9;
}
.notice {
  max-width:800px;
  margin:30px auto 0;
  padding:20px;
  border:1px solid #d7c69e;
  font-size:13px;
  line-height:1.8;
  background:#fffdf8;
}
footer {
  background:var(--green);
  color:white;
  text-align:center;
  padding:40px 20px;
}
footer .logo { font-size:24px; }
footer p {
  font-size:12px;
  color:#d4ddd7;
  line-height:1.8;
}
footer a { color:var(--gold); }
@media(max-width:600px) {
  header { justify-content:center; }
  nav { justify-content:center; }
  .hero { min-height:400px; }
  section { padding:55px 6%; }
}
</style>
</head>
<body>

<header>
  <div class="logo">EUROSTYLE</div>
  <nav>
    <a href="#home" data-i="home">HOME</a>
    <a href="#categories" data-i="categories">KATEGORIE</a>
    <a href="#about" data-i="about">O NAS</a>
  </nav>
  <select id="language" aria-label="Choose language">
    <option value="pl">Polski</option>
    <option value="en">English</option>
    <option value="de">Deutsch</option>
    <option value="fr">Français</option>
    <option value="it">Italiano</option>
    <option value="es">Español</option>
    <option value="nl">Nederlands</option>
  </select>
</header>

<main>
<div class="hero" id="home">
  <div class="eyebrow">EUROPEAN INSPIRATION</div>
  <h1>DISCOVER THE<br>BEST OF EUROPE</h1>
  <div class="gold-line"></div>
  <p data-i="heroText">Odkrywaj wyjątkowe inspiracje, piękne produkty i nowoczesne rozwiązania z całej Europy.</p>
  <a href="#categories" class="button" data-i="discover">ODKRYWAJ</a>
</div>

<section id="categories">
  <div class="section-title" data-i="catTitle">Nasze kategorie</div>
  <div class="gold-line"></div>
  <p class="intro" data-i="catIntro">Starannie wybrane inspiracje, które łączą jakość, styl i funkcjonalność.</p>

  <div class="categories">
    <div class="category">
      <div class="symbol">⌂</div>
      <h3>Home & Living</h3>
      <p data-i="homeDesc">Inspiracje do pięknego i komfortowego domu.</p>
    </div>
    <div class="category">
      <div class="symbol">◇</div>
      <h3>Style & Accessories</h3>
      <p data-i="styleDesc">Moda, dodatki i ponadczasowa elegancja.</p>
    </div>
    <div class="category">
      <div class="symbol">✧</div>
      <h3>Beauty & Care</h3>
      <p data-i="beautyDesc">Pielęgnacja, uroda i codzienne rytuały.</p>
    </div>
    <div class="category">
      <div class="symbol">⌁</div>
      <h3>Gadgets</h3>
      <p data-i="gadgetsDesc">Nowoczesne technologie i praktyczne rozwiązania.</p>
    </div>
  </div>
</section>

<section class="about" id="about">
  <div class="section-title" data-i="aboutTitle">O EUROSTYLE</div>
  <div class="gold-line"></div>
  <div class="about-content">
    <p data-i="aboutText">EUROSTYLE to przestrzeń inspiracji dla osób, które cenią jakość, estetykę i nowoczesny styl życia. Odkrywamy interesujące produkty i rozwiązania dostępne w Europie.</p>
  </div>
  <div class="notice">
    <strong data-i="affiliateTitle">Informacja o linkach partnerskich</strong><br>
    <span data-i="affiliateText">EUROSTYLE może w przyszłości korzystać z linków afiliacyjnych. Jeśli dokonasz zakupu za pośrednictwem takiego linku, możemy otrzymać prowizję bez dodatkowych kosztów dla Ciebie. Zakup, płatność, dostawa i zwroty są obsługiwane przez odpowiedni sklep. Linki partnerskie zostaną dodane po zatwierdzeniu odpowiednich programów.</span>
  </div>
</section>
</main>

<footer>
  <div class="logo">EUROSTYLE</div>
  <div class="gold-line"></div>
  <p>DISCOVER THE BEST OF EUROPE</p>
  <p data-i="footerText">Inspiracje z całej Europy.</p>
  <p>© <span id="year"></span> EUROSTYLE. All rights reserved.</p>
</footer>

<script>
const translations = {
pl:{
home:"HOME",categories:"KATEGORIE",about:"O NAS",
heroText:"Odkrywaj wyjątkowe inspiracje, piękne produkty i nowoczesne rozwiązania z całej Europy.",
discover:"ODKRYWAJ",catTitle:"Nasze kategorie",
catIntro:"Starannie wybrane inspiracje, które łączą jakość, styl i funkcjonalność.",
homeDesc:"Inspiracje do pięknego i komfortowego domu.",
styleDesc:"Moda, dodatki i ponadczasowa elegancja.",
beautyDesc:"Pielęgnacja, uroda i codzienne rytuały.",
gadgetsDesc:"Nowoczesne technologie i praktyczne rozwiązania.",
aboutTitle:"O EUROSTYLE",
aboutText:"EUROSTYLE to przestrzeń inspiracji dla osób, które cenią jakość, estetykę i nowoczesny styl życia. Odkrywamy interesujące produkty i rozwiązania dostępne w Europie.",
affiliateTitle:"Informacja o linkach partnerskich",
affiliateText:"EUROSTYLE może w przyszłości korzystać z linków afiliacyjnych. Jeśli dokonasz zakupu za pośrednictwem takiego linku, możemy otrzymać prowizję bez dodatkowych kosztów dla Ciebie. Zakup, płatność, dostawa i zwroty są obsługiwane przez odpowiedni sklep. Linki partnerskie zostaną dodane po zatwierdzeniu odpowiednich programów.",
footerText:"Inspiracje z całej Europy."
},
en:{
home:"HOME",categories:"CATEGORIES",about:"ABOUT",
heroText:"Discover exceptional inspiration, beautiful products and modern solutions from across Europe.",
discover:"DISCOVER",catTitle:"Our Categories",
catIntro:"Carefully selected inspiration combining quality, style and functionality.",
homeDesc:"Inspiration for a beautiful and comfortable home.",
styleDesc:"Fashion, accessories and timeless elegance.",
beautyDesc:"Beauty, personal care and daily rituals.",
gadgetsDesc:"Modern technology and practical solutions.",
aboutTitle:"ABOUT EUROSTYLE",
aboutText:"EUROSTYLE is a place of inspiration for people who value quality, aesthetics and modern living. We discover interesting products and solutions available across Europe.",
affiliateTitle:"Affiliate Disclosure",
affiliateText:"EUROSTYLE may use affiliate links in the future. If you make a purchase through such a link, we may earn a commission at no extra cost to you. Purchases, payments, delivery and returns are handled by the relevant retailer. Affiliate links will be added after programme approval.",
footerText:"Inspiration from across Europe."
},
de:{
home:"START",categories:"KATEGORIEN",about:"ÜBER UNS",
heroText:"Entdecke besondere Inspirationen, schöne Produkte und moderne Lösungen aus ganz Europa.",
discover:"ENTDECKEN",catTitle:"Unsere Kategorien",
catIntro:"Sorgfältig ausgewählte Inspirationen, die Qualität, Stil und Funktion verbinden.",
homeDesc:"Inspiration für ein schönes und gemütliches Zuhause.",
styleDesc:"Mode, Accessoires und zeitlose Eleganz.",
beautyDesc:"Schönheit, Pflege und tägliche Rituale.",
gadgetsDesc:"Moderne Technologie und praktische Lösungen.",
aboutTitle:"ÜBER EUROSTYLE",
aboutText:"EUROSTYLE ist ein Ort der Inspiration für Menschen, die Qualität, Ästhetik und einen modernen Lebensstil schätzen. Wir entdecken interessante Produkte und Lösungen aus Europa.",
affiliateTitle:"Affiliate-Hinweis",
affiliateText:"EUROSTYLE kann künftig Affiliate-Links verwenden. Wenn du über einen solchen Link einkaufst, können wir eine Provision ohne zusätzliche Kosten für dich erhalten. Kauf, Zahlung, Lieferung und Rückgabe werden vom jeweiligen Händler abgewickelt. Affiliate-Links werden nach der Programmfreigabe hinzugefügt.",
footerText:"Inspiration aus ganz Europa."
},
fr:{
home:"ACCUEIL",categories:"CATÉGORIES",about:"À PROPOS",
heroText:"Découvrez des inspirations uniques, de beaux produits et des solutions modernes de toute l'Europe.",
discover:"DÉCOUVRIR",catTitle:"Nos catégories",
catIntro:"Des inspirations soigneusement sélectionnées alliant qualité, style et fonctionnalité.",
homeDesc:"Des idées pour une maison belle et confortable.",
styleDesc:"Mode, accessoires et élégance intemporelle.",
beautyDesc:"Beauté, soins et rituels quotidiens.",
gadgetsDesc:"Technologies modernes et solutions pratiques.",
aboutTitle:"À PROPOS D'EUROSTYLE",
aboutText:"EUROSTYLE est un espace d'inspiration pour ceux qui apprécient la qualité, l'esthétique et un mode de vie moderne. Nous découvrons des produits et solutions intéressants disponibles en Europe.",
affiliateTitle:"Information sur les liens affiliés",
affiliateText:"EUROSTYLE pourra utiliser des liens affiliés à l'avenir. Si vous effectuez un achat via un tel lien, nous pouvons recevoir une commission sans frais supplémentaires pour vous. Les achats, paiements, livraisons et retours sont gérés par le commerçant concerné. Les liens affiliés seront ajoutés après approbation des programmes.",
footerText:"L'inspiration de toute l'Europe."
},
it:{
home:"HOME",categories:"CATEGORIE",about:"CHI SIAMO",
heroText:"Scopri ispirazioni uniche, prodotti raffinati e soluzioni moderne da tutta Europa.",
discover:"SCOPRI",catTitle:"Le nostre categorie",
catIntro:"Ispirazioni selezionate con cura che uniscono qualità, stile e funzionalità.",
homeDesc:"Idee per una casa bella e confortevole.",
styleDesc:"Moda, accessori ed eleganza senza tempo.",
beautyDesc:"Bellezza, cura personale e rituali quotidiani.",
gadgetsDesc:"Tecnologie moderne e soluzioni pratiche.",
aboutTitle:"CHI È EUROSTYLE",
aboutText:"EUROSTYLE è uno spazio di ispirazione per chi apprezza qualità, estetica e stile di vita moderno. Scopriamo prodotti e soluzioni interessanti disponibili in Europa.",
affiliateTitle:"Informativa sui link affiliati",
affiliateText:"EUROSTYLE potrà utilizzare link affiliati in futuro. Se effettui un acquisto tramite uno di questi link, potremmo ricevere una commissione senza costi aggiuntivi per te. Acquisti, pagamenti, consegne e resi sono gestiti dal rispettivo negozio. I link affiliati saranno aggiunti dopo l'approvazione dei programmi.",
footerText:"Ispirazione da tutta Europa."
},
es:{
home:"INICIO",categories:"CATEGORÍAS",about:"NOSOTROS",
heroText:"Descubre inspiración única, productos especiales y soluciones modernas de toda Europa.",
discover:"DESCUBRIR",catTitle:"Nuestras categorías",
catIntro:"Inspiración cuidadosamente seleccionada que combina calidad, estilo y funcionalidad.",
homeDesc:"Ideas para un hogar bonito y confortable.",
styleDesc:"Moda, accesorios y elegancia atemporal.",
beautyDesc:"Belleza, cuidado personal y rituales diarios.",
gadgetsDesc:"Tecnología moderna y soluciones prácticas.",
aboutTitle:"SOBRE EUROSTYLE",
aboutText:"EUROSTYLE es un espacio de inspiración para quienes valoran la calidad, la estética y un estilo de vida moderno. Descubrimos productos y soluciones interesantes disponibles en Europa.",
affiliateTitle:"Información sobre enlaces de afiliados",
affiliateText:"EUROSTYLE podrá utilizar enlaces de afiliados en el futuro. Si realizas una compra a través de uno de estos enlaces, podemos recibir una comisión sin coste adicional para ti. Las compras, pagos, entregas y devoluciones son gestionados por la tienda correspondiente. Los enlaces de afiliados se añadirán tras la aprobación de los programas.",
footerText:"Inspiración de toda Europa."
},
nl:{
home:"HOME",categories:"CATEGORIEËN",about:"OVER ONS",
heroText:"Ontdek bijzondere inspiratie, mooie producten en moderne oplossingen uit heel Europa.",
discover:"ONTDEKKEN",catTitle:"Onze categorieën",
catIntro:"Zorgvuldig geselecteerde inspiratie die kwaliteit, stijl en functionaliteit combineert.",
homeDesc:"Inspiratie voor een mooi en comfortabel huis.",
styleDesc:"Mode, accessoires en tijdloze elegantie.",
beautyDesc:"Schoonheid, verzorging en dagelijkse rituelen.",
gadgetsDesc:"Moderne technologie en praktische oplossingen.",
aboutTitle:"OVER EUROSTYLE",
aboutText:"EUROSTYLE is een plek vol inspiratie voor mensen die waarde hechten aan kwaliteit, esthetiek en een moderne levensstijl. We ontdekken interessante producten en oplossingen uit Europa.",
affiliateTitle:"Affiliate-informatie",
affiliateText:"EUROSTYLE kan in de toekomst affiliate-links gebruiken. Als je via zo'n link een aankoop doet, kunnen we een commissie ontvangen zonder extra kosten voor jou. Aankopen, betalingen, levering en retouren worden afgehandeld door de betreffende winkel. Affiliate-links worden toegevoegd nadat de programma's zijn goedgekeurd.",
footerText:"Inspiratie uit heel Europa."
}
};

function setLanguage(lang) {
  const t = translations[lang] || translations.pl;
  document.documentElement.lang = lang;
  document.querySelectorAll("[data-i]").forEach(el => {
    const key = el.getAttribute("data-i");
    if (t[key]) el.textContent = t[key];
  });
}
document.getElementById("language").addEventListener("change",e=>setLanguage(e.target.value));
document.getElementById("year").textContent = new Date().getFullYear();
setLanguage("pl");
</script>
</body>
</html>

```
