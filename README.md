# CraGTRParfait ! On va ajouter ces nouvelles langues également :

Latin → la

Scottish Gaelic → gd

Finnish → fi

Yiddish → yi

Haitian Creole → ht

Zulu → zu

Voici le code HTML/JS complet et mis à jour avec toutes les langues que tu as demandées jusque-là :

<!DOCTYPE html>  <html lang="fr">    <head>      <meta charset="UTF-8">        <title>Traducteur Vocal Moderne</title>          <style>          
  body {          
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;          
    background: #f5f5f5;          
    display: flex;          
    justify-content: center;          
    padding: 40px;          
  }          
  .container {          
    background: #fff;          
    padding: 30px;          
    border-radius: 15px;          
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);          
    width: 100%;          
    max-width: 500px;          
  }          
  h2 {          
    text-align: center;          
    margin-bottom: 25px;          
    color: #333;          
  }          
  textarea {          
    width: 100%;          
    height: 80px;          
    border-radius: 10px;          
    border: 1px solid #ccc;          
    padding: 10px;          
    resize: none;          
    font-size: 16px;          
    margin-bottom: 15px;          
  }          
  select {          
    width: 48%;          
    padding: 10px;          
    border-radius: 10px;          
    border: 1px solid #ccc;          
    margin-bottom: 15px;          
    font-size: 16px;          
  }          
  .row {          
    display: flex;          
    justify-content: space-between;          
    gap: 4%;          
  }          
  button {          
    width: 100%;          
    padding: 12px;          
    border-radius: 12px;          
    border: none;          
    font-size: 16px;          
    font-weight: bold;          
    cursor: pointer;          
    transition: all 0.3s;          
    margin-bottom: 10px;          
  }          
  #translateBtn {          
    background: #4CAF50;          
    color: white;          
  }          
  #translateBtn:hover {          
    background: #45a049;          
  }          
  #speakBtn {          
    background: #2196F3;          
    color: white;          
  }          
  #speakBtn:hover {          
    background: #1976D2;          
  }          
  #result {          
    width: 100%;          
    height: 80px;          
    border-radius: 10px;          
    border: 1px solid #ccc;          
    padding: 10px;          
    font-size: 16px;          
    resize: none;          
    margin-bottom: 10px;          
    background: #f0f0f0;          
  }          
</style>          </head>          
<body>          
<div class="container">          
  <h2>Traducteur Vocal</h2>          
  <textarea id="text" placeholder="Entrez le texte à traduire"></textarea>    <div class="row">          
    <select id="fromLang">          
      <option value="en">Anglais</option>          
      <option value="fr">Français</option>          
      <option value="es">Espagnol</option>          
      <option value="it">Italien</option>          
      <option value="ru">Russe</option>          
      <option value="zh">Chinois</option>          
      <option value="ar">Arabe</option>          
      <option value="ja">Japonais</option>          
      <option value="pt">Portugais</option>          
      <option value="hi">Hindi</option>          
      <option value="de">Allemand</option>          
      <option value="ko">Coréen</option>          
      <option value="nv">Navajo</option>          
      <option value="tlh">Klingon</option>          
      <option value="qya">High Valyrian</option>          
      <option value="nl">Dutch</option>          
      <option value="sv">Swedish</option>          
      <option value="no">Norwegian</option>          
      <option value="tr">Turkish</option>          
      <option value="pl">Polish</option>          
      <option value="ga">Irish</option>          
      <option value="el">Greek</option>          
      <option value="he">Hebrew</option>          
      <option value="da">Danish</option>          
      <option value="cs">Czech</option>          
      <option value="eo">Esperanto</option>          
      <option value="uk">Ukrainian</option>          
      <option value="cy">Welsh</option>          
      <option value="vi">Vietnamese</option>          
      <option value="hu">Hungarian</option>          
      <option value="sw">Swahili</option>          
      <option value="la">Latin</option>          
      <option value="gd">Scottish Gaelic</option>          
      <option value="fi">Finnish</option>          
      <option value="yi">Yiddish</option>          
      <option value="ht">Haitian Creole</option>          
      <option value="zu">Zulu</option>          
    </select>  <select id="toLang">          
  <option value="fr">Français</option>          
  <option value="en">Anglais</option>          
  <option value="es">Espagnol</option>          
  <option value="it">Italien</option>          
  <option value="ru">Russe</option>          
  <option value="zh">Chinois</option>          
  <option value="ar">Arabe</option>          
  <option value="ja">Japonais</option>          
  <option value="pt">Portugais</option>          
  <option value="hi">Hindi</option>          
  <option value="de">Allemand</option>          
  <option value="ko">Coréen</option>          
  <option value="nv">Navajo</option>          
  <option value="tlh">Klingon</option>          
  <option value="qya">High Valyrian</option>          
  <option value="nl">Dutch</option>          
  <option value="sv">Swedish</option>          
  <option value="no">Norwegian</option>          
  <option value="tr">Turkish</option>          
  <option value="pl">Polish</option>          
  <option value="ga">Irish</option>          
  <option value="el">Greek</option>          
  <option value="he">Hebrew</option>          
  <option value="da">Danish</option>          
  <option value="cs">Czech</option>          
  <option value="eo">Esperanto</option>          
  <option value="uk">Ukrainian</option>          
  <option value="cy">Welsh</option>          
  <option value="vi">Vietnamese</option>          
  <option value="hu">Hungarian</option>          
  <option value="sw">Swahili</option>          
  <option value="la">Latin</option>          
  <option value="gd">Scottish Gaelic</option>          
  <option value="fi">Finnish</option>          
  <option value="yi">Yiddish</option>          
  <option value="ht">Haitian Creole</option>          
  <option value="zu">Zulu</option>          
</select>    </div>  <button id="translateBtn" onclick="translateText()">Traduire</button>    <textarea id="result" placeholder="La traduction apparaît ici..." readonly></textarea>  <button id="speakBtn" onclick="parlerResultat()">🔊 Écouter la traduction</button>  </div>  <script>          
async function translateText() {          
  const text = document.getElementById("text").value;          
  const from = document.getElementById("fromLang").value;          
  const to = document.getElementById("toLang").value;    if (!text) {      
alert("Veuillez entrer un texte !");      
return;      
}  try {    
const response = await fetch(https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=${from}|${to});    
const data = await response.json();    
document.getElementById("result").value = data.responseData.translatedText;    
} catch (e) {    
console.error(e);    
document.getElementById("result").value = "Erreur de traduction";    
}    
}  function parlerResultat() {  
const texte = document.getElementById("result").value;  
if (!texte) return alert("Aucune traduction à lire !");  const langueCible = document.getElementById("toLang").value;
const synth = new SpeechSynthesisUtterance(texte);

const mapLangues = {
fr: "fr-FR",
en: "en-US",
es: "es-ES",
it: "it-IT",
ru: "ru-RU",
zh: "zh-CN",
ar: "ar-SA",
ja: "ja-JP",
pt: "pt-PT",
hi: "hi-IN",
de: "de-DE",
ko: "ko-KR",
nv: "en-US",
tlh: "en-US",
qya: "en-US",
nl: "nl-NL",
sv: "sv-SE",
no: "no-NO",
tr: "tr-TR",
pl: "pl-PL",
ga: "en-US",
el: "el-GR",
he: "he-IL",
da: "da-DK",
cs: "cs-CZ",
eo: "eo",
uk: "uk-UA",
cy: "en-US",
vi: "vi-VN",
hu: "hu-HU",
sw: "sw-KE",
la: "la",
gd: "en-US",
fi: "fi-FI",
yi: "yi-001",
ht: "ht-HT",
zu: "zu-ZA"
};

synth.lang = mapLangues[langueCible] || "fr-FR";
speechSynthesis.speak(synth);
}
</script>  </body>

</html>  ✅ Modifications clés :  1. Ajout de Latin, Scottish Gaelic, Finnish, Yiddish, Haitian Creole et Zulu dans les menus <select>.  2. Mise à jour de mapLangues pour la synthèse vocale avec fallback adapté quand nécessaire.    
---  Si tu veux, je peux te créer une version finale “pro” avec toutes les langues triées par ordre alphabétique et prêtes pour être utilisées dans le traducteur. Cela rendra ton menu beaucoup plus lisible.

Veux‑tu que je fasse ça ? 
