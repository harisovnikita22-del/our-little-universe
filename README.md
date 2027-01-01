# our-little-universe
Our own little universe
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Наша маленькая вселенная</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#101016;
 color:#fff;
 font-family:Arial,sans-serif;
 text-align:center;
}
header{
 min-height:100vh;
 display:flex;
 flex-direction:column;
 justify-content:center;
 align-items:center;
 padding:25px;
 background:radial-gradient(circle at center,#29213b,#101016 70%);
}
h1{font-size:38px;line-height:1.2}
p{color:#c6c1d0;line-height:1.7}
button{
 background:#a78bfa;
 color:#171321;
 border:0;
 padding:15px 25px;
 border-radius:25px;
 font-size:16px;
 margin-top:20px;
}
section{padding:65px 20px}
h2{font-size:27px}
.memory{
 background:#211e2a;
 border-radius:20px;
 padding:22px;
 margin:18px auto;
 max-width:400px;
}
.memory span{font-size:35px}
footer{padding:40px;color:#a78bfa}
</style>
</head>
<body>

<header>
<p>✦ однажды мы встретились ✦</p>
<h1>Наша маленькая<br>вселенная 🌌</h1>
<p>История, которую хочется сохранить.</p>
<button onclick="document.getElementById('story').scrollIntoView({behavior:'smooth'})">
Открыть нашу историю
</button>
</header>

<section id="story">
<h2>С чего всё начиналось</h2>
<p>Два человека, куча моментов<br>и целая маленькая вселенная.</p>

<div class="memory">
<span>🪐</span>
<h3>Наши встречи</h3>
<p>Моменты, которые хочется переживать снова.</p>
</div>

<div class="memory">
<span>✨</span>
<h3>Наши воспоминания</h3>
<p>Смешные фотографии, прогулки и бесконечные разговоры.</p>
</div>

<div class="memory">
<span>❤️</span>
<h3>Самое главное</h3>
<p>Ты стала особенной частью моей истории.</p>
</div>
</section>

<section>
<h2>И знаешь...</h2>
<p>Из всех случайностей эта оказалась одной из самых важных.</p>
<h1>Я люблю тебя ❤️</h1>
</section>

<footer>
✦ наша маленькая вселенная ✦
</footer>

</body>
</html>
