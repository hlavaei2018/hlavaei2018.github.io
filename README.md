<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>کالامهر | مقایسه قیمت</title>
<style>
body{margin:0;background:#f7f3e9;font-family:tahoma;color:#12483f}
header{background:#075247;color:white;padding:25px;text-align:center}
h1{color:#e4bd61}
main{padding:20px;text-align:center}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px}
.card{background:white;border-radius:15px;padding:20px;box-shadow:0 2px 10px #ddd}
.icon{font-size:48px}
button{background:#d9ad50;border:0;border-radius:8px;padding:12px;margin:5px;cursor:pointer}
a{color:#075247;text-decoration:none}
footer{background:#075247;color:white;padding:20px;text-align:center;margin-top:30px}
</style>
</head>
<body>

<header>
<h1>کالامهر</h1>
<p>هر کالا، یک انتخاب هوشمند</p>
</header>

<main>
<h2>محصولات منتخب و پرفروش</h2>
<p>قیمت‌ها را در سه فروشگاه مقایسه کنید.</p>

<div class="products">

<div class="card">
<div class="icon">📱</div>
<h3>گوشی موبایل</h3>
<p>مقایسه قیمت گوشی‌های پرفروش</p>
<div class="links" data-q="گوشی موبایل"></div>
</div>

<div class="card">
<div class="icon">📺</div>
<h3>تلویزیون</h3>
<p>بررسی قیمت تلویزیون</p>
<div class="links" data-q="تلویزیون"></div>
</div>

<div class="card">
<div class="icon">💻</div>
<h3>لپ‌تاپ</h3>
<p>انتخاب لپ‌تاپ مناسب</p>
<div class="links" data-q="لپ تاپ"></div>
</div>

<div class="card">
<div class="icon">🎧</div>
<h3>هندزفری</h3>
<p>مقایسه قیمت هندزفری</p>
<div class="links" data-q="هندزفری"></div>
</div>

<div class="card">
<div class="icon">🔋</div>
<h3>پاوربانک</h3>
<p>بررسی قیمت پاوربانک</p>
<div class="links" data-q="پاوربانک"></div>
</div>

<div class="card">
<div class="icon">🧹</div>
<h3>جاروبرقی</h3>
<p>مقایسه قیمت جاروبرقی</p>
<div class="links" data-q="جاروبرقی"></div>
</div>

</div>
</main>

<footer>
کالامهر؛ خرید هوشمند، انتخاب مطمئن
</footer>

<script>
document.querySelectorAll('.links').forEach(box=>{
let q=encodeURIComponent(box.dataset.q);
box.innerHTML=
'<a href="https://www.digikala.com/search/?q='+q+'" target="_blank"><button>دیجی‌کالا</button></a>'+
'<a href="https://torob.com/search/?query='+q+'" target="_blank"><button>ترب</button></a>'+
'<a href="https://divar.ir/s/iran?q='+q+'" target="_blank"><button>دیوار</button></a>';
});
</script>

</body>
</html>
