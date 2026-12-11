
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Senny Connect</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f0f2f5;font-family:Arial,sans-serif;color:#222}
header{background:#0756a5;color:white;padding:15px;position:sticky;top:0;z-index:5}
nav{max-width:1000px;margin:auto;display:flex;justify-content:space-between;align-items:center;gap:10px}
.logo{font-size:23px;font-weight:bold}
button{cursor:pointer;border:0;border-radius:7px;padding:10px 14px;font-weight:bold}
header button{background:white;color:#0756a5}
.container{max-width:1000px;margin:20px auto;padding:10px;display:grid;grid-template-columns:220px 1fr;gap:18px}
.card{background:white;border-radius:12px;padding:16px;margin-bottom:15px;box-shadow:0 1px 4px #ddd}
.profile{text-align:center}
.avatar{width:75px;height:75px;border-radius:50%;background:#0756a5;color:white;display:grid;place-items:center;font-size:30px;margin:auto}
h3{margin:10px 0 5px}
.muted{color:#777;font-size:13px}
input,textarea{width:100%;padding:12px;border:1px solid #ddd;border-radius:8px;margin:7px 0;font-size:15px}
textarea{resize:vertical;min-height:80px}
.primary{background:#0756a5;color:white}
.actions{display:flex;gap:10px;margin-top:12px;flex-wrap:wrap}
.actions button{background:#e8f1fa;color:#0756a5}
.post{white-space:pre-wrap;line-height:1.5;margin:15px 0}
nav a{color:white;text-decoration:none}
.feed-title{font-size:20px;margin:0 0 15px}
.comment{background:#f0f2f5;padding:10px;border-radius:8px;margin-top:8px}
#posts{margin-top:15px}
@media(max-width:650px){
.container{grid-template-columns:1fr}
.sidebar{display:none}
nav{flex-wrap:wrap}
}
</style>
</head>
<body>

<header>
<nav>
<div class="logo">🌐 Senny Connect</div>
<div>
<button onclick="showHome()">Home</button>
<button onclick="showProfile()">Profile</button>
</div>
</nav>
</header>

<div class="container">
<aside class="sidebar">
<div class="card profile">
<div class="avatar">S</div>
<h3>Senny Connect</h3>
<p class="muted">Welcome to your professional network.</p>
<button class="primary" onclick="showProfile()">My Profile</button>
</div>
<div class="card">
<h3>Discover</h3>
<p>👥 Connect with people</p>
<p>💬 Share your ideas</p>
<p>🌍 Build your network</p>
</div>
</aside>

<main>
<div id="home">
<h2 class="feed-title">Your News Feed</h2>
<div class="card">
<h3>Create a post</h3>
<textarea id="postInput" placeholder="What would you like to share?"></textarea>
<button class="primary" onclick="addPost()">Post</button>
</div>
<div id="posts"></div>
</div>

<div id="profile" style="display:none">
<div class="card profile">
<div class="avatar">S</div>
<h2 id="profileName">Senny Connect User</h2>
<p class="muted">Member of Senny Connect</p>
<input id="nameInput" placeholder="Enter your name">
<input id="jobInput" placeholder="Your profession">
<button class="primary" onclick="saveProfile()">Save Profile</button>
</div>
</div>
</main>
</div>

<script>
let posts=JSON.parse(localStorage.getItem("sennyPosts")||"[]");
let name=localStorage.getItem("sennyName")||"Senny Connect User";

function render(){
document.getElementById("posts").innerHTML=posts.map((p,i)=>`
<div class="card">
<strong>👤 ${escapeHTML(p.name)}</strong>
<p class="muted">Senny Connect member</p>
<div class="post">${escapeHTML(p.text)}</div>
<div class="actions">
<button onclick="likePost(${i})">👍 Like (${p.likes})</button>
<button onclick="commentPost(${i})">💬 Comment</button>
</div>
${p.comments.map(c=>`<div class="comment">${escapeHTML(c)}</div>`).join("")}
</div>`).join("");
}
function escapeHTML(s){
return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function addPost(){
let input=document.getElementById("postInput");
if(!input.value.trim())return alert("Write something first!");
posts.unshift({name:name,text:input.value.trim(),likes:0,comments:[]});
input.value="";
savePosts();
}
function likePost(i){posts[i].likes++;savePosts()}
function commentPost(i){
let c=prompt("Write your comment:");
if(c&&c.trim()){posts[i].comments.push(name+": "+c.trim());savePosts()}
}
function savePosts(){
localStorage.setItem("sennyPosts",JSON.stringify(posts));
render();
}
function showHome(){
document.getElementById("home").style.display="block";
document.getElementById("profile").style.display="none";
}
function showProfile(){
document.getElementById("home").style.display="none";
document.getElementById("profile").style.display="block";
document.getElementById("nameInput").value=name;
}
function saveProfile(){
name=document.getElementById("nameInput").value.trim()||"Senny Connect User";
localStorage.setItem("sennyName",name);
document.getElementById("profileName").textContent=name;
alert("Profile saved!");
}
document.getElementById("profileName").textContent=name;
render();
</script>
</body>
</html>
