# html-11
html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Animatsiyali Landing Sahifa</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- 1. LOADER ANIMATSIYASI -->
  <div class="loader-wrapper">
    <div class="spinner"></div>
  </div>

  <!-- MAIN KONTENT -->
  <div class="main-content">
    
    <!-- 2. HERO BO'LIMI -->
    <header class="hero">
      <h1 class="hero-title">Zamonaviy Veb-Dasturlash</h1>
      <p class="hero-subtitle">
        CSS3 @keyframes va Transition yordamida interaktiv va jozibador interfeyslar yarating.
      </p>
      <button class="cta-btn">Boshlash</button>
    </header>

    <!-- 3. CARDS BO'LIMI -->
    <section class="cards-section">
      <div class="card card-1">
        <h3>Tezkor Ishlash</h3>
        <p>Faqat compositor-friendly (transform, opacity) xossalaridan foydalanilgan.</p>
      </div>

      <div class="card card-2">
        <h3>Moslashuvchan Dizayn</h3>
        <p>Har qanday qurilmada ravon ishlaydigan va ko'zga yoqimli animatsiyalar.</p>
      </div>

      <div class="card card-3">
        <h3>Zamonaviy Effektlar</h3>
        <p>Animation-delay yordamida elementlar ketma-ket chiqib keladi.</p>
      </div>
    </section>

  </div>

</body>
</html>

css
/* Reset va umumiy sozlamalar */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Arial, sans-serif;
  background-color: #0f172a;
  color: #f8fafc;
  line-height: 1.6;
  overflow-x: hidden;
}

/* ==========================================
   1. @KEYFRAMES TA'RIFLARI (Kamida 3 ta)
   ========================================== */

/* 1-keyframes: Loader aylanishi */
@keyframes rotateSpinner {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/* 2-keyframes: Hero matni uchun Fade-In + Slide-Up */
@keyframes fadeInSlideUp {
  0% {
    opacity: 0;
    transform: translateY(40px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 3-keyframes: Loader yo'qolishi va asosiysi ochilishi */
@keyframes fadeOutLoader {
  0% {
    opacity: 1;
    visibility: visible;
  }
  100% {
    opacity: 0;
    visibility: hidden;
  }
}


/* ==========================================
   2. LOADER STILI
   ========================================== */
.loader-wrapper {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background-color: #0f172a;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  /* Compositor friendly opacity va visibility animatsiyasi */
  animation: fadeOutLoader 0.5s ease forwards;
  animation-delay: 1.5s; /* Loader 1.5 sek ko'rinadi */
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid rgba(255, 255, 255, 0.1);
  border-top-color: #38bdf8;
  border-radius: 50%;
  /* 1-animatsiyadan foydalanish */
  animation: rotateSpinner 1s linear infinite;
}


/* ==========================================
   3. HERO BO'LIMI (Fade-in + Slide-up)
   ========================================== */
.hero {
  text-align: center;
  padding: 80px 20px 40px;
  max-width: 800px;
  margin: 0 auto;
}

.hero-title {
  font-size: 42px;
  margin-bottom: 15px;
  color: #ffffff;
  opacity: 0;
  /* 2-keyframes qo'llanadi */
  animation: fadeInSlideUp 0.8s ease forwards;
  animation-delay: 1.8s; /* Loader ketgach chiqadi */
}

.hero-subtitle {
  font-size: 18px;
  color: #94a3b8;
  margin-bottom: 30px;
  opacity: 0;
  /* animation-delay bilan ketma-ket chiqish */
  animation: fadeInSlideUp 0.8s ease forwards;
  animation-delay: 2.1s;
}

/* TUGMA (Hover: scale + background color transition) */
.cta-btn {
  background-color: #2563eb;
  color: #ffffff;
  border: none;
  padding: 14px 32px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 8px;
  cursor: pointer;
  opacity: 0;
  animation: fadeInSlideUp 0.8s ease forwards;
  animation-delay: 2.4s;
  
  /* 1-TRANSITION: background-color va transform (scale) */
  transition: background-color 0.3s ease, transform 0.3s ease;
}

.cta-btn:hover {
  background-color: #1d4ed8;
  transform: scale(1.08); /* Compositor friendly scale */
}


/* ==========================================
   4. CARDS BO'LIMI (Hover & Transitions)
   ========================================== */
.cards-section {
  display: flex;
  justify-content: center;
  gap: 25px;
  flex-wrap: wrap;
  max-width: 1100px;
  margin: 40px auto 80px;
  padding: 0 20px;
}

.card {
  background-color: #1e293b;
  border: 1px solid #334155;
  padding: 30px;
  border-radius: 12px;
  flex: 1;
  min-width: 280px;
  opacity: 0;
  animation: fadeInSlideUp 0.8s ease forwards;

  /* 2, 3 va 4-TRANSITIONLAR: translateY, box-shadow va border-color */
  transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
}

/* Card hover: transform: translateY + box-shadow transition */
.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 12px 24px rgba(56, 189, 248, 0.15);
  border-color: #38bdf8;
}

.card h3 {
  color: #38bdf8;
  margin-bottom: 12px;
  /* 5-TRANSITION: sarlavha rangi ravon o'zgarishi */
  transition: color 0.3s ease;
}

.card:hover h3 {
  color: #ffffff;
}

.card p {
  color: #94a3b8;
  font-size: 14px;
}

/* Animation-delay bilan kartochkalarning ketma-ket chiqishi */
.card-1 { animation-delay: 2.7s; }
.card-2 { animation-delay: 2.9s; }
.card-3 { animation-delay: 3.1s; }
