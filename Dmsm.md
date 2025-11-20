<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Dimsum Green Flag — Kelompok 10 - Katalog Produk PDB50 </title>

  <!-- Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --green-900:#0b3b2e;
      --green-700:#11624a;
      --green-500:#2aa66a;
      --gold:#caa63a;
      --muted:#f5f7f6;
      --card-shadow: 0 12px 30px rgba(11,59,46,0.08);
    }

    *{box-sizing:border-box}
    body{
      font-family:Poppins,Arial;
      margin:0;
      background:var(--muted);
      color:#0b2b22;
    }

    /* HEADER */
   header{
  background:
    linear-gradient(135deg, rgba(11,59,46,0.75), rgba(17,98,74,0.75)),
    url('spanduk.jpeg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;

  color:white;
  padding:40px 20px 48px;
  border-bottom-left-radius:34px;
  border-bottom-right-radius:34px;
  box-shadow:0 8px 28px rgba(11,59,46,0.18);
}

    .brand{
      max-width:1100px;
      margin:auto;
      display:flex;
      gap:18px;
      align-items:center;
    }
    .logo{
      width:62px;height:62px;
      border-radius:12px;
      background:linear-gradient(180deg,var(--green-700),var(--green-500));
      display:flex;align-items:center;justify-content:center;
      font-weight:800;font-size:20px;
      box-shadow:0 6px 18px rgba(0,0,0,0.12);
    }

    .container{
      max-width:1100px;
      margin:-30px auto 40px;
      padding:0 20px;
    }

    /* MAIN LAYOUT */
    .product-card{
      display:grid;
      grid-template-columns: 1fr 420px;
      gap:26px;
      align-items:start;
    }
    .card{
      background:white;
      border-radius:18px;
      padding:18px;
      box-shadow:var(--card-shadow);
    }

    /* CAROUSEL */
    .carousel{
      position:relative;
      border-radius:14px;
      overflow:hidden;
    }
    .track{
      display:flex;
      transition:transform .45s cubic-bezier(.2,.9,.3,1);
    }
    .track img{
      width:100%;
      height:460px;
      object-fit:cover;
      border-radius:10px;
    }
    .thumbs{
      display:flex;
      gap:10px;
      margin-top:12px;
    }
    .thumbs img{
      width:86px;height:64px;
      object-fit:cover;
      border-radius:8px;
      cursor:pointer;
      opacity:0.8;
      border:2px solid transparent;
    }
    .thumbs img.active{
      opacity:1;
      border-color:var(--green-700);
    }
    .arrow{
      position:absolute;top:50%;
      transform:translateY(-50%);
      width:44px;height:44px;
      border-radius:999px;
      display:flex;align-items:center;justify-content:center;
      background:rgba(255,255,255,0.85);
      color:var(--green-900);
      border:1px solid rgba(11,59,46,0.06);
      cursor:pointer;
      box-shadow:0 6px 18px rgba(0,0,0,0.08);
    }
    .arrow.left{left:12px}
    .arrow.right{right:12px}

    /* RIGHT INFO */
    .info h2{margin:0 0 8px 0;font-size:22px}
    .meta{display:flex;gap:12px;align-items:center;color:#2f5244;font-weight:600}
    .rating{
      background:linear-gradient(90deg,var(--gold),#ffd966);
      padding:6px 10px;border-radius:8px;font-weight:700;
    }

    .price-box{
      margin-top:18px;
      background:linear-gradient(180deg,#f7fff8,#f0fff6);
      border-radius:14px;padding:18px;text-align:center;
      box-shadow:0 8px 20px rgba(42,166,106,0.06);
    }
    .price{font-size:30px;font-weight:800;color:var(--green-900)}
    .old-price{text-decoration:line-through;color:#8aa79a;margin-top:6px}

    .btn-buy{
      display:block;background:var(--green-700);color:white;
      padding:12px;border-radius:12px;
      text-decoration:none;font-weight:700;margin-top:12px;
      box-shadow:0 8px 22px rgba(17,98,74,0.18);
    }
    .btn-chat{
      display:block;margin-top:10px;padding:10px;border-radius:12px;
      border:1px dashed rgba(11,59,46,0.2);text-align:center;
      text-decoration:none;color:var(--green-900);
    }

    .testimoni{display:flex;flex-direction:column;gap:12px}
    .test-card{
      background:linear-gradient(90deg,#fffdfa,#f7fff4);
      border-left:4px solid var(--gold);
      padding:14px;border-radius:12px;
      box-shadow:0 6px 18px rgba(0,0,0,0.04);
    }

    /* THANK YOU SECTION */
    .thanks{
      text-align:center;padding:40px 20px;
    }

    /* RESPONSIVE */
    @media(max-width:980px){
      .product-card{grid-template-columns:1fr}
      .track img{height:360px}
    }
    @media(max-width:480px){
      .track img{height:260px}
      .thumbs img{width:64px;height:48px}
    }
  </style>
</head>

<body>

<!-- HEADER -->
<header>
  <div class="brand">
    
    <div class="logo">
      <img src="logo cok.png" style="width:100%;height:100%;border-radius:12px;object-fit:cover;">
    </div>

    <!-- Tambahkan wrapper untuk teks -->
    <div class="brand-text">
      <h1>Dimsum Green Flag</h1>
      <p style="margin:4px 0 0">Premium Homemade Dimsum • Fresh • Halal</p>
    </div>

  </div>
</header>



<main class="container">

  <!-- ABOUT KAMI (SINGKAT) -->
  <section class="card" style="margin-bottom:18px;">
    <div style="display:flex;gap:18px;align-items:center;flex-wrap:wrap;">
      <img class="about-img" src="kel kel 10.jpeg" 
        style="flex:1;max-width:520px;border-radius:14px;object-fit:cover;height:220px;">
      <div style="flex:1;">
        <h3 style="margin-top:0;color:var(--green-900)">Tentang Kami</h3>
        <p>Kelompok 10 dari PDB-50 merupakan kelompok kerja yang terdiri dari anggota-anggota yang aktif, kreatif, dan kolaboratif dalam menyelesaikan setiap tugas proyek. Dalam kegiatan ini, Kelompok 10 berfokus pada pengembangan Dimsum Green Flag, sebuah produk camilan sehat berbahan dasar pakcoy yang dirancang sebagai pilihan makanan bergizi bagi pelajar dan mahasiswa..</p>
      </div>
    </div>
  </section>


  <!-- LAYOUT KESELURUHAN -->
  <div class="product-card">

    <!-- LEFT: FOTO PRODUK -->
    <div>
      <div class="card">
        <div class="carousel">
          <button class="arrow left" onclick="prevSlide()">‹</button>

          <div class="track" id="track">
            <img src="DIMSUM 1.jpeg">
            <img src="DIMSUM 2.jpeg">
            <img src="DIMSUM 3.jpeg">
          </div>

          <button class="arrow right" onclick="nextSlide()">›</button>
        </div>

        <div class="thumbs" id="thumbs">
          <img src="DIMSUM 1.jpeg" onclick="goTo(0)" class="active">
          <img src="DIMSUM 2.jpeg" onclick="goTo(1)">
          <img src="DIMSUM 3.jpeg" onclick="goTo(2)">
        </div>
      </div>

      <section class="card" style="margin-top:16px">
        <h3>Deskripsi Produk</h3>
        <p>Dimsum Green Flag adalah camilan sehat inovatif dengan kulit berbahan ekstrak pakcoy segar. Selain memberi warna dan tampilan unik, pakcoy menambah kandungan serat, vitamin, dan mineral. Satu paket berisi empat dimsum dengan isian dada ayam cincang, wortel, bawang putih, daun bawang, dan bumbu rendah minyak sehingga tetap lezat namun lebih sehat.
Dimsum disajikan dengan saus mayones dan sambal secara terpisah agar konsumen dapat menyesuaikan rasa. Kemasan ramah lingkungan dengan logo khas Green Flag membuat produk lebih praktis, higienis, dan memperkuat identitas merek. Kombinasi rasa, gizi, dan tampilan ini menjadikan Dimsum Green Flag pilihan camilan sehat ideal bagi mahasiswa, pelajar, dan anak muda yang ingin makanan enak namun tetap sehat..</p>

        <h3 style="margin-top:16px">Keunggulan</h3>
        <ul>
          <li>Rasa yang bergizi dan enak</li>
          <li>Harga yang ramah di kantong pelajar</li>
          <li>Bahan berkualitas tinggi serta segar</li>
          <li>Rendah kalori serta kaya akan serat</li>
        </ul>
      </section>
    </div>


    <!-- RIGHT: HARGA, PROMO, TESTIMONI -->
    <aside class="card info">
      <h2>Dimsum Green Flag</h2>

      <div class="meta">
        <div class="rating">4.8 ★</div>
        <span>(100+ penilaian)</span>
      </div>

      <div class="price-box">
        <div class="price">Rp 15.000 isi 4/pack</div>
        <div class="old-price">Rp 19.000</div>

        <a class="btn-buy" href="#">Beli Sekarang</a>
        <a class="btn-chat" href="https://wa.me/6282264282883" target="_blank">Chat WA</a>
      </div>

      <div style="margin-top:20px">
        <h4>Penawaran Spesial</h4>
        <div style="background:#fff9e8;border-radius:12px;padding:12px;border:1px solid rgba(202,166,58,0.18)">
          <b style="color:var(--gold)">Bel  i 1 Gratis Foto Ferdy</b>
          <p style="margin:6px 0 0;font-size:13px">Promo terbatas sampai akhir expo.</p>
        </div>
      </div>

      <div style="margin-top:20px">
        <h4>Testimoni</h4>
        <div class="testimoni">
          <div class="test-card">“Saya sangat suka dengan Dimsum Greenflag! Saya baru saja mencoba dimsum hijau dan rasanya cukup lezat.” — <b>Rani</b></div>
          <div class="test-card">“Saya sudah lama tidak menemukan dimsum yang rendah kalori dan lebih menyehatkan selain dimsum greenflag ini.” — <b>Bagas</b></div>
          <div class="test-card">“Makanan yang disajikan dalam dimsum greenflag ini sudah pasti segar sekali dan dipastikan pas untuk cita rasa kalian.” — <b>Ziyad</b></div>
        </div>
      </div><div style="margin-top:20px">
  <h4>Info Pemesanan</h4>
  <div style="background:#f1fff6;border-radius:12px;padding:12px;border:1px solid rgba(17,98,74,0.18)">
    <p style="margin:0"><b>Alamat:</b> Universitas Airlangga - Kampus MERR C</p>
    <p style="margin:6px 0 0"><b>Telepon:</b> +62 822-6428-2883 (Ferdy Gunawan)</p>
    <p style="margin:6px 0 0">
      <b>Instagram:</b>  
      <a href="https://www.instagram.com/dimsum_greenflag?igsh=MWVycnA0bWZ6ZjQ2dQ==" target="_blank" style="color:var(--green-700);font-weight:600">
        @dimsum_greenflag
      </a>
    </p>
    <p style="margin:6px 0 0">
      <b>Website:</b>
      <a href="https://dimsumgreenflag.com" target="_blank" style="color:var(--green-700);font-weight:600">
        dimsumgreenflag.com
      </a>
    </p>
  </div>
</div>

    </aside>

  </div>


  <!-- THANK YOU SECTION -->
  <section class="card thanks">
    <h2 style="color:var(--green-900);font-size:24px;margin:0;">
      Terima kasih telah mengunjungi produk kami!
    </h2>
    <p style="margin-top:10px;font-size:15px;opacity:0.9">
      Kami senang dapat memperkenalkan Dimsum Green Flag kepada Anda.  
      Semoga Anda mendapatkan pengalaman terbaik bersama produk kami.
    </p>
  </section>

</main>


<!-- SCRIPT CAROUSEL -->
<script>
  const track = document.getElementById('track');
  const thumbs = document.querySelectorAll('#thumbs img');
  let idx = 0;

  function update(){
    track.style.transform = `translateX(-${idx*100}%)`;
    thumbs.forEach((t,i)=>t.classList.toggle('active',i===idx));
  }
  function nextSlide(){ idx = (idx+1) % track.children.length; update(); }
  function prevSlide(){ idx = (idx-1+track.children.length)%track.children.length; update(); }
  function goTo(i){ idx=i; update(); }

  setInterval(()=>{ nextSlide(); }, 6000);
</script>

</body>
</html>
