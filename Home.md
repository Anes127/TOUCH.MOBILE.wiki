Welcome to the TOUCH.MOBILE wiki!<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Touch Mobile - الصفحة الرئيسية</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, sans-serif;
      margin: 0;
      background-color: #f2f6fc;
      color: #333;
    }

    header {
      background-color: #0066cc;
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 2.8em;
    }

    header p {
      margin-top: 10px;
      font-size: 1.2em;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }

    section h2 {
      color: #0066cc;
      margin-bottom: 15px;
      font-size: 1.8em;
    }

    section p {
      font-size: 1.1em;
      line-height: 1.7;
    }

    .buttons {
      text-align: center;
      margin-top: 30px;
    }

    .buttons a {
      text-decoration: none;
      background-color: #0066cc;
      color: white;
      padding: 12px 25px;
      margin: 10px;
      border-radius: 8px;
      font-size: 1em;
      transition: background-color 0.3s ease;
      display: inline-block;
    }

    .buttons a:hover {
      background-color: #004f99;
    }

    .reviews {
      background-color: #ffffff;
      border-radius: 10px;
      padding: 20px;
      margin-top: 20px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }

    .review {
      margin-bottom: 20px;
      border-bottom: 1px solid #ccc;
      padding-bottom: 10px;
    }

    .review:last-child {
      border-bottom: none;
    }

    .review span {
      display: block;
      font-weight: bold;
      color: #0066cc;
    }

    .search-bar {
      text-align: center;
      margin-bottom: 40px;
    }

    .search-bar input {
      padding: 12px;
      width: 70%;
      max-width: 400px;
      font-size: 1em;
      border: 2px solid #0066cc;
      border-radius: 10px;
    }

    .product-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: center;
    }

    .product {
      background-color: white;
      padding: 15px;
      border-radius: 12px;
      width: 200px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      text-align: center;
      transition: transform 0.3s;
    }

    .product:hover {
      transform: scale(1.05);
    }

    .product img {
      max-width: 100%;
      border-radius: 10px;
      margin-bottom: 10px;
    }

    .product-name {
      font-weight: bold;
      margin-bottom: 5px;
      color: #0066cc;
    }

    footer {
      background-color: #e0e0e0;
      color: #444;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
  <script>
    function filterProducts() {
      var input = document.getElementById("searchInput");
      var filter = input.value.toLowerCase();
      var products = document.getElementsByClassName("product");

      for (var i = 0; i < products.length; i++) {
        var name = products[i].getElementsByClassName("product-name")[0];
        if (name.innerHTML.toLowerCase().includes(filter)) {
          products[i].style.display = "";
        } else {
          products[i].style.display = "none";
        }
      }
    }
  </script>
</head>
<body>

  <header>
    <h1>Touch Mobile</h1>
    <p>كل ما تحتاجه لهاتفك بأسلوب عصري وراقي</p>
  </header>

  <section>
    <h2>مرحبًا بكم!</h2>
    <p>
      نحن في <strong>Touch Mobile</strong> نوفّر تشكيلة واسعة من إكسسوارات الهواتف لجميع الفئات. منتجاتنا تتميز بالجودة، الأناقة، والأسعار المناسبة. مع خدمة الدفع عند التوصيل.
    </p>
  </section>

  <section>
    <h2>حولنا</h2>
    <p>
      تأسس متجر <strong>Touch Mobile</strong> لتقديم تجربة تسوق سهلة ومريحة عبر الإنترنت، مع التركيز على تقديم منتجات عصرية وعملية بأسعار تنافسية. نحن نؤمن بأن كل هاتف يستحق لمسة خاصة، ولهذا نوفر أفضل الإكسسوارات التي تعكس شخصيتك وتلبي احتياجاتك.
    </p>
  </section>

  <section>
    <h2>تقييمات العملاء</h2>
    <div class="reviews">
      <div class="review">
        <span>⭐️⭐️⭐️⭐️⭐️ - أمينة من الجزائر</span>
        الجودة ممتازة والتوصيل سريع جدًا! أنصح به للجميع ❤️
      </div>
      <div class="review">
        <span>⭐️⭐️⭐️⭐️ - يوسف من وهران</span>
        الأسعار مناسبة والخدمة محترمة، راح نعاود نطلب إن شاء الله.
      </div>
      <div class="review">
        <span>⭐️⭐️⭐️⭐️⭐️ - نسرين من قسنطينة</span>
        المنتجات أصلية والتغليف كان رائع! خدمة ممتازة.
      </div>
    </div>
  </section>

  <section>
    <h2>منتجاتنا</h2>
    <div class="search-bar">
      <input type="text" id="searchInput" onkeyup="filterProducts()" placeholder="ابحث عن منتج...">
    </div>

    <div class="product-grid">
      <div class="product">
        <img src="https://via.placeholder.com/200x200.png?text=كابل+USB" alt="كابل USB">
        <div class="product-name">كابل USB</div>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/200x200.png?text=شاحن+سريع" alt="شاحن سريع">
        <div class="product-name">شاحن سريع</div>
      </div>
      <div class="product">
        <img src="https://via.placeholder.com/200x200.png?text=غطاء+هاتف" alt="غطاء هاتف">
        <div class="product-name">غطاء هاتف</div>
      </div>
    </div>
  </section>

  <div class="buttons">
    <a href="https://wa.me/213778929045" target="_blank">تواصل عبر واتساب</a>
    <a href="https://www.instagram.com/touche_mobile?igsh=eXExMjdhbThkcmdv&utm_source=qr" target="_blank">تابعنا على إنستغرام</a>
    <a href="https://www.facebook.com/share/14DgubNNpyk/?mibextid=wwXIfr" target="_blank">تابعنا على فيسبوك</a>
  </div>

  <footer>
    &copy; 2025 Touch Mobile - جميع الحقوق محفوظة.
  </footer>

</body>
</html>
