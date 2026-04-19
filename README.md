<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>FF Sense AI Pro</title>

<style>
body{
  font-family: system-ui;
  background:#0a0a0f;
  color:white;
  display:flex;
  justify-content:center;
  padding:20px;
}

.container{
  width:100%;
  max-width:520px;
  background:#151520;
  padding:20px;
  border-radius:25px;
  box-shadow:0 0 25px #000;
}

h1{
  text-align:center;
  color:#ff6b00;
}

select,button{
  width:100%;
  padding:12px;
  margin-top:10px;
  border-radius:12px;
  border:none;
  font-size:14px;
}

button{
  background:#ff3d00;
  color:white;
  font-weight:bold;
}

.card{
  margin-top:15px;
  background:#0c0c12;
  padding:15px;
  border-radius:15px;
  white-space:pre-line;
  font-family:monospace;
}
</style>
</head>

<body>

<div class="container">

<h1>🎯 FF Sense AI Pro</h1>

<select id="device">
  <option value="">📱 Escolhe o teu celular</option>

  <optgroup label="Samsung">
    <option value="samsung_a24">Samsung A24</option>
    <option value="samsung_a54">Samsung A54</option>
    <option value="samsung_s23">Samsung S23</option>
    <option value="samsung_s24">Samsung S24</option>
    <option value="samsung_m14">Samsung M14</option>
  </optgroup>

  <optgroup label="Xiaomi / Poco">
    <option value="redmi_note12">Redmi Note 12</option>
    <option value="redmi_note13">Redmi Note 13</option>
    <option value="poco_x5">Poco X5</option>
    <option value="poco_x6">Poco X6</option>
  </optgroup>

  <optgroup label="Huawei">
    <option value="huawei_p30">Huawei P30</option>
    <option value="huawei_p40">Huawei P40</option>
    <option value="huawei_p50">Huawei P50</option>
    <option value="huawei_nova9">Huawei Nova 9</option>
  </optgroup>

  <optgroup label="iPhone">
    <option value="iphone_11">iPhone 11</option>
    <option value="iphone_12">iPhone 12</option>
    <option value="iphone_13">iPhone 13</option>
    <option value="iphone_14">iPhone 14</option>
    <option value="iphone_15">iPhone 15</option>
    <option value="iphone_17">iPhone 17</option>
  </optgroup>

  <optgroup label="Itel / Tecno / Infinix">
    <option value="itel_a">Itel A Series</option>
    <option value="itel_p">Itel P Series</option>
    <option value="tecno">Tecno Genérico</option>
    <option value="infinix">Infinix Genérico</option>
  </optgroup>
</select>

<select id="style">
  <option value="">🎮 Estilo de jogo</option>
  <option value="precisao">🎯 Precisão (HS)</option>
  <option value="rush">🔫 Rush (rápido)</option>
  <option value="equilibrado">⚖️ Equilibrado</option>
</select>

<button onclick="gerar()">Gerar Sensibilidade</button>

<div class="card" id="out">Resultado aqui...</div>

<button onclick="copiar()">Copiar</button>

</div>

<script>

const devices = {

samsung_a24:{g:88,r:83,x2:78,x4:68,dpi:520},
samsung_a54:{g:92,r:88,x2:83,x4:73,dpi:560},
samsung_s23:{g:97,r:92,x2:87,x4:77,dpi:600},
samsung_s24:{g:98,r:93,x2:88,x4:78,dpi:610},
samsung_m14:{g:85,r:80,x2:75,x4:65,dpi:480},

redmi_note12:{g:95,r:90,x2:85,x4:75,dpi:700},
redmi_note13:{g:96,r:91,x2:86,x4:76,dpi:720},
poco_x5:{g:97,r:92,x2:87,x4:77,dpi:730},
poco_x6:{g:98,r:93,x2:88,x4:78,dpi:740},

huawei_p30:{g:90,r:85,x2:80,x4:70,dpi:500},
huawei_p40:{g:92,r:87,x2:82,x4:72,dpi:520},
huawei_p50:{g:94,r:89,x2:84,x4:74,dpi:540},
huawei_nova9:{g:89,r:84,x2:79,x4:69,dpi:490},

iphone_11:{g:85,r:80,x2:75,x4:65,dpi:450},
iphone_12:{g:86,r:81,x2:76,x4:66,dpi:460},
iphone_13:{g:88,r:83,x2:78,x4:68,dpi:470},
iphone_14:{g:89,r:84,x2:79,x4:69,dpi:480},
iphone_15:{g:90,r:85,x2:80,x4:70,dpi:490},
iphone_17:{g:92,r:87,x2:82,x4:72,dpi:500},

itel_a:{g:82,r:77,x2:72,x4:62,dpi:360},
itel_p:{g:86,r:81,x2:76,x4:66,dpi:400},

tecno:{g:85,r:80,x2:75,x4:65,dpi:400},
infinix:{g:86,r:81,x2:76,x4:66,dpi:410}

};

let final="";

function gerar(){

let d=document.getElementById("device").value;
let s=document.getElementById("style").value;
let out=document.getElementById("out");

if(!d || !s){
out.innerText="Escolhe tudo primeiro!";
return;
}

let b=devices[d];

// IA simples de ajuste
if(s==="precisao"){b.g-=5;b.r+=5;b.dpi-=50;}
if(s==="rush"){b.g+=10;b.r+=8;b.dpi+=80;}

final=
`🎯 FF SENSE AI PRO

Geral: ${b.g}
Red Dot: ${b.r}
2x: ${b.x2}
4x: ${b.x4}

📱 DPI: ${b.dpi}

🎮 Estilo: ${s}`;

out.innerText=final;

}

function copiar(){
navigator.clipboard.writeText(final);
alert("Copiado!");
}

</script>

</body>
</html>
