[index.html](https://github.com/user-attachments/files/36765247/index.html)
# lavinslot<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Kişisel web sitem">
  <title>Merhaba, Slot Dünyama Hoşgeldiniz</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="[https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap](https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1100&q=85)" rel="stylesheet">
  <style>
    :root{--ink:#292820;--muted:#777568;--cream:#f7f4ed;--sand:#e9e1d3;--accent:#9b8064}
    *{box-sizing:border-box} html{scroll-behavior:smooth}
    body{margin:0;background:var(--cream);color:var(--ink);font-family:'DM Sans',sans-serif}
    a{color:inherit;text-decoration:none}
    .wrap{width:min(1100px,90%);margin:auto}
    header{height:78px;display:flex;align-items:center;justify-content:space-between}
    .brand{font-family:'Playfair Display',serif;font-size:25px;letter-spacing:.3px}
    nav{display:flex;gap:28px;font-size:13px;color:#5e5a50}
    nav a:hover,.button:hover{color:var(--accent)}
    .hero{display:grid;grid-template-columns:1fr 1fr;gap:54px;align-items:center;padding:54px 0 86px}
    .eyebrow{text-transform:uppercase;letter-spacing:3px;font-size:11px;color:var(--accent);font-weight:700}
    h1,h2{font-family:'Playfair Display',serif;font-weight:500}
    h1{font-size:clamp(44px,6vw,72px);line-height:1.07;margin:18px 0}
    .hero p{max-width:440px;line-height:1.9;color:var(--muted);font-size:15px}
    .button{display:inline-block;background:var(--ink);color:white;padding:15px 23px;border-radius:2px;margin-top:18px;font-size:12px;letter-spacing:1px;text-transform:uppercase}
    .hero-img{height:530px;width:100%;object-fit:cover;border-radius:48% 48% 3px 3px}
    section{padding:72px 0}
    .section-head{text-align:center;margin-bottom:38px}
    h2{font-size:clamp(34px,4vw,48px);margin:10px 0}
    .section-head p{color:var(--muted);font-size:14px}
    .about{display:grid;grid-template-columns:.8fr 1.2fr;gap:65px;align-items:center;background:#eee8dc;padding:54px}
    .about img{width:100%;height:360px;object-fit:cover}
    .about p{color:var(--muted);line-height:1.95;font-size:15px}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .gallery img{width:100%;height:300px;object-fit:cover;display:block;transition:transform .3s}
    .gallery img:hover{transform:translateY(-5px)}
    .contact{text-align:center;background:var(--sand);padding:70px 20px}
    .contact p{color:var(--muted);line-height:1.8}
    footer{text-align:center;padding:28px;color:var(--muted);font-size:12px}
    @media(max-width:720px){
      header{height:auto;padding:22px 0;align-items:flex-start;gap:18px;flex-direction:column}
      nav{gap:17px;flex-wrap:wrap}
      .hero{grid-template-columns:1fr;gap:28px;padding:28px 0 55px}
      .hero-img{height:390px}
      .about{grid-template-columns:1fr;padding:25px;gap:25px}
      .about img{height:280px}
      .gallery{grid-template-columns:1fr 1fr;gap:10px}
      .gallery img{height:190px}
      section{padding:52px 0}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <a class="brand" href="#">Benim Dünyam.</a>
      <nav>
        <a href="#hakkimda">Hakkımda</a>
        <a href="#galeri">Galerim</a>
        <a href="#iletisim">İletişim</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div>
          <div class="eyebrow">Merhaba, hoş geldin</div>
          <h1>Farklı sitelerde<br>güzel hikâyeler yazacağız</h1>
          <p>Ben [Lavin]. Burası oynadığım siteleri size sunduğum dünyam.Takip ettiğiniz için teşşekür ederim</p>
          <a class="button" href="#Siteler">Siteler</a>
        </div>
        <img class="hero-img" src="https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?auto=format&fit=crop&w=1100&q=85" alt="Gün doğumunda sakin doğa manzarası">
      </section>

      <section id="Siteler">
        <div class="about">
          <img src="<a href="https://ibb.co/Lz02zC57"><img src="https://i.ibb.co/GvdbvVTS/278b30d7-c3b2-4db3-a6a7-43b55688a581.jpg" alt="278b30d7-c3b2-4db3-a6a7-43b55688a581" border="0" /></a>" alt="Portre fotoğrafı örneği">
          <div>
            <div class="eyebrow">Bu Siteler Benim Onayımdan Geçmiştir</div>
            <h2>Siteler</h2>
            <p>Site linkleri gelecek</p>
            <p>Site linkleri gelecek</p>
          </div>
        </div>
      </section>
      <section id="iletisim" class="contact">
        <div class="eyebrow">BOL SANS DİLE KENDİNE</div>
        <h2>İletişimde kalalım.</h2>
        <p>Aşağıdakı E posta adresine mail atabılırsın.</p>
        <a class="button" href="mailto:pelnk823@gmail.com">Bana ulaş</a>
      </section>
    </main>
  </div>
  <footer>© 2026 Benim Dünyam · Sevgiyle hazırlandı</footer>
</body>
</html>
