# 7so-4<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ليالي العود | متجر العطور الفاخرة</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
  body{background:#0b0b0f;color:#fff}
  header{
    padding:20px 8%;display:flex;justify-content:space-between;align-items:center;
    background:rgba(0,0,0,.9);position:sticky;top:0;z-index:10;
  }
  .logo{font-size:26px;font-weight:bold;color:#c9a227}
  nav a{color:#fff;text-decoration:none;margin:0 12px}
  .hero{
    min-height:88vh;display:flex;flex-direction:column;justify-content:center;
    align-items:center;text-align:center;padding:30px;
    background:linear-gradient(rgba(0,0,0,.7),rgba(0,0,0,.7)),
    url('https://images.unsplash.com/photo-1541643600914-78b084683601?w=1600') center/cover;
  }
  .hero h1{font-size:56px;color:#c9a227;margin-bottom:15px}
  .hero p{font-size:20px;line-height:1.9;max-width:650px}
  .btn{
    margin-top:30px;padding:16px 40px;border:0;border-radius:30px;
    background:#c9a227;color:#000;font-size:18px;font-weight:bold;cursor:pointer;
  }
  .btn:hover{transform:scale(1.05)}
  section{padding:75px 8%;text-align:center}
  h2{font-size:36px;color:#c9a227;margin-bottom:40px}
  .products{display:flex;gap:22px;flex-wrap:wrap;justify-content:center}
  .product{
    width:290px;background:#17171f;border:1px solid #2c2c38;
    border-radius:22px;padding:28px;transition:.3s;
  }
  .product:hover{transform:translateY(-8px);border-color:#c9a227}
  .icon{font-size:58px;margin-bottom:16px}
  .product p{opacity:.75;line-height:1.8;margin:12px 0}
  .price{font-size:22px;font-weight:bold;color:#c9a227}
  .buy{
    margin-top:18px;width:100%;padding:13px;border:0;border-radius:14px;
    background:#c9a227;color:#000;font-weight:bold;cursor:pointer;
  }
  .features{display:flex;gap:20px;flex-wrap:wrap;justify-content:center}
  .feature{width:260px;padding:28px;background:#14141c;border-radius:20px}
  .feature div{font-size:42px;margin-bottom:12px}
  .feature p{opacity:.75;line-height:1.8;margin-top:8px}
  footer{padding:28px;text-align:center;background:#000;opacity:.85}
</style>
</head>
<body>

<header>
  <div class="logo">✨ ليالي العود</div>
  <nav>
    <a href="#">الرئيسية</a>
    <a href="#products">العطور</a>
    <a href="#features">مميزاتنا</a>
  </nav>
</header>

<div class="hero">
  <h1>ليالي العود</h1>
  <p>عطور فاخرة تدوم طويلاً، مصنوعة من أجود أنواع العود والمسك والعنبر لتمنحك حضوراً لا يُنسى.</p>
  <button class="btn" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">
    تسوق الآن
  </button>
</div>

<section id="products">
  <h2>تشكيلتنا المميزة</h2>
  <div class="products">

    <div class="product">
      <div class="icon">🖤</div>
      <h3>عود الليل الملكي</h3>
      <p>عود كمبودي فاخر مع العنبر والجلد، ثبات يدوم أكثر من 12 ساعة.</p>
      <div class="price">349 ريال</div>
      <button class="buy" onclick="alert('تمت إضافة عود الليل الملكي إلى السلة')">أضف إلى السلة</button>
    </div>

    <div class="product">
      <div class="icon">🤍</div>
      <h3>مسك الغيم</h3>
      <p>مسك أبيض ناعم مع الفانيليا والزهور، مناسب للاستخدام اليومي.</p>
      <div class="price">219 ريال</div>
      <button class="buy" onclick="alert('تمت إضافة مسك الغيم إلى السلة')">أضف إلى السلة</button>
    </div>

    <div class="product">
      <div class="icon">🔥</div>
      <h3>عنبر الصحراء</h3>
      <p>مزيج دافئ من العنبر والتوابل والعود، حضور قوي وفخم.</p>
      <div class="price">289 ريال</div>
      <button class="buy" onclick="alert('تمت إضافة عنبر الصحراء إلى السلة')">أضف إلى السلة</button>
    </div>

  </div>
</section>

<section id="features">
  <h2>ليش تختارنا؟</h2>
  <div class="features">
    <div class="feature">
      <div>🚚</div>
      <h3>شحن سريع</h3>
      <p>توصيل لجميع مدن المملكة خلال 2 إلى 4 أيام عمل.</p>
    </div>
    <div class="feature">
      <div>💎</div>
      <h3>جودة فاخرة</h3>
      <p>مكونات أصلية مختارة بعناية وثبات عالٍ.</p>
    </div>
    <div class="feature">
      <div>↩️</div>
      <h3>إرجاع سهل</h3>
      <p>إمكانية الإرجاع والاستبدال خلال 14 يوماً.</p>
    </div>
  </div>
</section>

<footer>
  © 2026 ليالي العود — الرياض، المملكة العربية السعودية
</footer>

</body>
</html>