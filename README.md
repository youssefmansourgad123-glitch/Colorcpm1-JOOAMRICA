<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JOO AMERICAN | COLOR PRO</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080b12;color:#fff;
 font-family:Arial,sans-serif;
}
header{
 text-align:center;padding:30px 12px;
 background:linear-gradient(135deg,#111b36,#090b12,#651421);
 border-bottom:2px solid #e52b43;
}
.logo{font-size:34px;font-weight:900;letter-spacing:2px}
.logo span{color:#e52b43}
header p{color:#aab5c8;font-size:13px}
.container{max-width:750px;margin:25px auto;padding:15px}
.card{
 background:#111925;border:1px solid #29374b;
 padding:20px;border-radius:17px;margin-bottom:18px;
 box-shadow:0 8px 30px #0005;
}
h2{font-size:20px;color:#fff}
h2 span{color:#e52b43}
.upload{
 display:block;text-align:center;padding:18px;
 background:#1c2b43;border:1px dashed #e52b43;
 border-radius:12px;cursor:pointer;margin:15px 0;
}
input{display:none}
.canvas-wrap{
 position:relative;width:100%;display:none;
 overflow:hidden;border-radius:12px;
 border:1px solid #38465a;
 background:#05070b;
}
canvas{display:block;width:100%;height:auto;cursor:crosshair}
.marker{
 position:absolute;width:30px;height:30px;
 border:3px solid #fff;border-radius:50%;
 box-shadow:0 0 0 2px #e52b43,0 0 14px #fff;
 transform:translate(-50%,-50%);
 pointer-events:none;display:none;
}
.marker:before,.marker:after{
 content:"";position:absolute;background:#fff;
}
.marker:before{width:2px;height:44px;left:50%;top:-10px;transform:translateX(-50%)}
.marker:after{height:2px;width:44px;top:50%;left:-10px;transform:translateY(-50%)}
.hint{color:#9ca9bc;font-size:12px;text-align:center}
.result{
 display:grid;grid-template-columns:85px 1fr;
 gap:14px;align-items:center;margin-top:20px;
}
.swatch{
 height:80px;border-radius:12px;
 border:2px solid white;background:#fff;
}
.code{
 direction:ltr;text-align:center;
 background:#080d16;padding:13px;
 border-radius:9px;font-size:18px;
 border:1px solid #29374b;
}
button{
 background:#d92743;color:white;border:0;
 padding:11px 17px;border-radius:8px;
 cursor:pointer;font-weight:bold;margin-top:8px;
}
button:hover{background:#a71e33}
.secondary{background:#26364e}
.dev{
 text-align:center;
 background:linear-gradient(140deg,#15243c,#10121b);
 border:1px solid #38465b;
 padding:24px;border-radius:16px;
}
.dev h2{color:#e52b43;font-size:23px}
.dev-name{font-size:25px;font-weight:bold}
.tiktok{
 display:inline-block;color:#fff;
 text-decoration:none;background:#e52b43;
 padding:12px 20px;border-radius:9px;
 margin-top:12px;font-weight:bold;
}
footer{text-align:center;color:#778399;padding:22px;font-size:12px}
</style>
</head>
<body>

<header>
 <div class="logo">🇺🇸 JOO <span>AMERICAN</span></div>
 <p>COLOR PICKER PRO • CAR PARKING MULTIPLAYER</p>
</header>

<main class="container">

 <section class="card">
  <h2>🎨 <span>COLOR PICKER</span></h2>
  <p>ارفع صورة عربيتك وحدد أي نقطة لمعرفة كود اللون.</p>

  <label class="upload" for="upload">
   📸 اضغط هنا لاختيار صورة
  </label>
  <input type="file" id="upload" accept="image/*">

  <div class="canvas-wrap" id="wrap">
   <canvas id="canvas"></canvas>
   <div class="marker" id="marker"></div>
  </div>

  <p class="hint">اضغط على أي مكان في الصورة، وهتظهر دائرة على النقطة المختارة.</p>

  <div class="result">
   <div class="swatch" id="swatch"></div>
   <div>
    <b>اللون المختار</b>
    <div class="code" id="hex">#FFFFFF</div>
    <button onclick="copyCode('hex')">نسخ HEX</button>
   </div>
  </div>

  <h3>RGB COLOR</h3>
  <div class="code" id="rgb">255, 255, 255</div>
  <button onclick="copyCode('rgb')">نسخ RGB</button>
  <button class="secondary" onclick="resetImage()">مسح الصورة</button>
 </section>

 <section class="card">
  <h2>📌 طريقة الاستخدام</h2>
  <p>1. ارفع صورة العربية.</p>
  <p>2. اضغط على اللون المطلوب.</p>
  <p>3. تابع الدائرة لمعرفة النقطة المحددة.</p>
  <p>4. انسخ كود اللون واستخدمه في رسم عربيتك.</p>
 </section>

 <section class="dev">
  <h2>DEVELOPER INFO</h2>
  <div class="dev-name">JOOAMRICA 🇺🇸</div>
  <p>Website Developer & Designer</p>
  <p>صنع خصيصاً لمساعدة رسامين Car Parking Multiplayer.</p>
  <a class="tiktok"
   href="https://www.tiktok.com/@3MKYOUSSEF11"
   target="_blank">
   ♬ TikTok: @3MKYOUSSEF11
  </a>
 </section>

</main>

<footer>
 JOO AMERICAN © 2026 | ALL RIGHTS RESERVED 🇺🇸
</footer>

<script>
const upload=document.getElementById('upload');
const canvas=document.getElementById('canvas');
const ctx=canvas.getContext('2d');
const wrap=document.getElementById('wrap');
const marker=document.getElementById('marker');

upload.addEventListener('change',e=>{
 const file=e.target.files[0];
 if(!file)return;

 const img=new Image();
 img.onload=()=>{
  const scale=Math.min(1,1500/img.width);
  canvas.width=Math.round(img.width*scale);
  canvas.height=Math.round(img.height*scale);
  ctx.drawImage(img,0,0,canvas.width,canvas.height);
  wrap.style.display='block';
  marker.style.display='none';
  URL.revokeObjectURL(img.src);
 };
 img.src=URL.createObjectURL(file);
});

canvas.addEventListener('click',e=>{
 const rect=canvas.getBoundingClientRect();
 const x=Math.max(0,Math.min(canvas.width-1,
  Math.floor((e.clientX-rect.left)*canvas.width/rect.width)));
 const y=Math.max(0,Math.min(canvas.height-1,
  Math.floor((e.clientY-rect.top)*canvas.height/rect.height)));

 const pixel=ctx.getImageData(x,y,1,1).data;
 const r=pixel[0],g=pixel[1],b=pixel[2];

 const hex='#'+[r,g,b].map(v=>
  v.toString(16).padStart(2,'0')
 ).join('').toUpperCase();

 document.getElementById('hex').textContent=hex;
 document.getElementById('rgb').textContent=`${r}, ${g}, ${b}`;
 document.getElementById('swatch').style.background=hex;

 marker.style.left=((e.clientX-rect.left)/rect.width*100)+'%';
 marker.style.top=((e.clientY-rect.top)/rect.height*100)+'%';
 marker.style.display='block';
});

function copyCode(id){
 const value=document.getElementById(id).textContent;
 if(navigator.clipboard && window.isSecureContext){
  navigator.clipboard.writeText(value)
  .then(()=>alert('تم نسخ الكود 🇺🇸'));
 }else{
  const t=document.createElement('textarea');
  t.value=value;document.body.appendChild(t);
  t.select();document.execCommand('copy');t.remove();
  alert('تم نسخ الكود 🇺🇸');
 }
}

function resetImage(){
 ctx.clearRect(0,0,canvas.width,canvas.height);
 wrap.style.display='none';
 marker.style.display='none';
 upload.value='';
 document.getElementById('hex').textContent='#FFFFFF';
 document.getElementById('rgb').textContent='255, 255, 255';
 document.getElementById('swatch').style.background='#FFFFFF';
}
</script>
</body>
</html>
