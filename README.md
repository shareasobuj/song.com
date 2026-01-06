# song.com
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>song.com | স্মার্ট মিউজিক প্লেয়ার</title>
<style>
:root{--bg:#0f172a;--card:#020617;--text:#fff;--accent:#22c55e}
body{margin:0;font-family:Arial;background:var(--bg);color:var(--text)}
.light{--bg:#f8fafc;--card:#e5e7eb;--text:#020617}
header{background:var(--card);padding:15px;text-align:center;font-size:24px;font-weight:bold}
.container{max-width:900px;margin:auto;padding:20px}
.player{background:var(--card);border-radius:12px;padding:20px;text-align:center}
.player img{width:200px;border-radius:12px}
.player h2{margin:10px 0}
audio{width:100%;margin-top:10px}
.controls{display:flex;gap:10px;justify-content:center;margin-top:10px;flex-wrap:wrap}
button{background:var(--accent);border:none;padding:8px 14px;border-radius:6px;cursor:pointer}
button:hover{opacity:.8}
input[type=range]{width:100%}
.upload,.song-list,.playlist{background:var(--card);margin-top:20px;padding:20px;border-radius:12px}
.song{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;gap:5px}
.song span{flex:1}
.small{font-size:12px;opacity:.8}
@media(max-width:600px){.player img{width:150px}}
</style>
</head>
<body>
<header>🎵 song.com <button onclick="toggleTheme()">🌓</button></header>
<div class="container">

<div class="player">
  <img src="https://i.imgur.com/8Km9tLL.jpg">
  <h2 id="nowPlaying">কোনো গান চলছে না</h2>
  <audio id="audio" controls></audio>
  <div class="controls">
    <button onclick="prevSong()">⏮</button>
    <button onclick="nextSong()">⏭</button>
  </div>
  <label>🔊 Volume</label>
  <input type="range" min="0" max="1" step="0.01" value="1" onchange="audio.volume=this.value">
</div>

<div class="upload">
  <h3>📂 গান যোগ করুন</h3>
  <input type="file" id="fileInput" accept="audio/*" multiple>
  <input type="text" id="onlineUrl" placeholder="অনলাইন MP3 লিংক">
  <button onclick="addOnlineSong()">➕ অনলাইন গান যোগ</button>
</div>

<div class="playlist">
  <h3>❤️ Favourite Playlist</h3>
  <div id="favList" class="small">কোনো ফেভারিট নেই</div>
</div>

<div class="song-list">
  <h3>🎶 সব গান</h3>
  <div id="songList"></div>
</div>

</div>

<script>
let songs = JSON.parse(localStorage.getItem('songs')||'[]');
let favs = JSON.parse(localStorage.getItem('favs')||'[]');
let current = 0;

fileInput.onchange = () => {
  for(let f of fileInput.files){
    songs.push({name:f.name,url:URL.createObjectURL(f)});
  }
  save();render();
};

function addOnlineSong(){
  if(!onlineUrl.value) return;
  songs.push({name:'Online Song',url:onlineUrl.value});
  onlineUrl.value='';save();render();
}

function playSong(i){
  current=i;audio.src=songs[i].url;audio.play();nowPlaying.innerText=songs[i].name;
}

function nextSong(){ if(songs.length){ current=(current+1)%songs.length; playSong(current);} }
function prevSong(){ if(songs.length){ current=(current-1+songs.length)%songs.length; playSong(current);} }

audio.onended = nextSong;

function toggleFav(i){
  if(favs.includes(i)) favs=favs.filter(x=>x!==i); else favs.push(i);
  save();render();
}

function render(){
  songList.innerHTML='';
  songs.forEach((s,i)=>{
    songList.innerHTML+=`<div class='song'><span>${s.name}</span>
    <button onclick='playSong(${i})'>▶</button>
    <button onclick='toggleFav(${i})'>❤️</button></div>`;
  });
  favList.innerHTML = favs.length?favs.map(i=>songs[i]?.name).join('<br>'):'কোনো ফেভারিট নেই';
}

function save(){
  localStorage.setItem('songs',JSON.stringify(songs));
  localStorage.setItem('favs',JSON.stringify(favs));
}

function toggleTheme(){document.body.classList.toggle('light')}

render();
</script>





