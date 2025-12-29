<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>الشرطة العسكرية</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- PWA -->
<link rel="manifest" href="manifest.json">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">

<style>
body{margin:0;font-family:Tahoma,sans-serif;background:#fff;}
header{background:#b00000;color:#fff;text-align:center;padding:20px;}
nav{background:#fff;border-bottom:3px solid #b00000;text-align:center;padding:10px;}
nav a{margin:10px;color:#b00000;text-decoration:none;font-weight:bold;}
section{padding:40px;}
h2{color:#b00000;}
.box{border:2px solid #b00000;padding:25px;margin-top:20px;}
label{display:block;margin-top:15px;font-weight:bold;}
input, textarea{width:100%;padding:10px;margin-top:5px;border:1px solid #b00000;}
button{margin-top:20px;background:#b00000;color:#fff;border:none;padding:12px;font-size:16px;width:100%;cursor:pointer;}
footer{background:#b00000;color:#fff;text-align:center;padding:15px;}
</style>
</head>

<body oncontextmenu="return false">
<header>
<h1>الشرطة العسكرية</h1>
<p>الانضباط • الأمن • العدالة</p>
</header>

<nav>
<a href="#about">من نحن</a>
<a href="#services">الخدمات</a>
<a href="#reports">البلاغات / الملاحظات العسكرية</a>
<a href="#contact">التواصل</a>
</nav>

<section id="about">
<h2>من نحن</h2>
<div class="box">
الشرطة العسكرية جهة مختصة بالحفاظ على النظام والانضباط داخل الوحدات العسكرية وتنفيذ الأنظمة والتعليمات وفق القوانين العسكرية.
</div>
</section>

<section id="services">
<h2>الخدمات</h2>
<div class="box">
<ul>
<li>ضبط النظام والانضباط العسكري</li>
<li>متابعة البلاغات والملاحظات</li>
<li>تأمين المنشآت العسكرية</li>
<li>تنفيذ الأوامر العسكرية</li>
</ul>
</div>
</section>

<section id="reports">
<h2>البلاغات / الملاحظات العسكرية</h2>
<div class="box">
<form id="reportForm">
<label>اسم العسكري</label><input type="text" id="name" required>
<label>الرتبة</label><input type="text" id="rank" required>
<label>الملاحظة العسكرية</label><textarea id="note" rows="5" required></textarea>
<label>اسم العسكري الملاحظ</label><input type="text" id="observer" required>
<label>صورة دليل</label><input type="file" id="image" accept="image/*">
<button type="submit">إرسال البلاغ</button>
</form>
</div>
</section>

<section id="contact">
<h2>التواصل</h2>
<div class="box">📧 mmm702702702@gmail.com</div>
</section>

<footer>جميع الحقوق محفوظة © الشرطة العسكرية</footer>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-storage-compat.js"></script>

<script>
// تعريف متغيرات الفورم
const reportForm = document.getElementById("reportForm");
const nameInput = document.getElementById("name");
const rankInput = document.getElementById("rank");
const noteInput = document.getElementById("note");
const observerInput = document.getElementById("observer");
const imageInput = document.getElementById("image");

// إعداد Firebase
const firebaseConfig = {
  apiKey: "ضع_هنا",
  authDomain: "ضع_هنا",
  projectId: "ضع_هنا",
  storageBucket: "ضع_هنا"
};

firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();
const storage = firebase.storage();

// حفظ البلاغات تلقائيًا
reportForm.addEventListener("submit", async (e) => {
e.preventDefault();
const name = nameInput.value;
const rank = rankInput.value;
const note = noteInput.value;
const observer = observerInput.value;
const imageFile = imageInput.files[0];
let imageURL = "";
if(imageFile){
const ref = storage.ref("reports/" + Date.now());
await ref.put(imageFile);
imageURL = await ref.getDownloadURL();
}
await db.collection("reports").add({
name, rank, note, observer, imageURL, date: new Date()
});
alert("تم حفظ البلاغ بنجاح");
reportForm.reset();
});
</script>
</body>
</html>
