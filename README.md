<!doctype html>
</aside>
</section>


<section id="features" style="margin-top:28px">
<h2 style="margin:0 0 12px">Features</h2>
<div class="features">
<div class="feature card"><h4 style="margin:0 0 8px">Responsive</h4><p style="color:var(--muted);margin:0">Looks great on phones, tablets and desktop.</p></div>
<div class="feature card"><h4 style="margin:0 0 8px">Accessible</h4><p style="color:var(--muted);margin:0">High contrast and keyboard-friendly controls.</p></div>
<div class="feature card"><h4 style="margin:0 0 8px">Easy to customize</h4><p style="color:var(--muted);margin:0">Single file — change text, colors, and images quickly.</p></div>
</div>
</section>


<section id="contact" style="margin-top:22px">
<h2 style="margin:0 0 12px">Contact</h2>
<div class="card">
<form onsubmit="event.preventDefault();alert('Thanks! This demo form does not send messages.');">
<label>Name<input placeholder="Your name"></label>
<label>Email<input type="email" placeholder="you@example.com"></label>
<label>Message<textarea rows="4" placeholder="Say hello..."></textarea></label>
<div style="display:flex;gap:10px;align-items:center">
<button class="btn" type="submit">Send message</button>
<button type="button" style="background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px;border-radius:8px;color:var(--muted)" onclick="copyPage()">Copy HTML</button>
</div>
</form>
</div>
</section>
</main>


<div class="footer">© <span id="year"></span> YourSite • Built with ❤️</div>
</div>


<script>
document.getElementById('year').textContent = new Date().getFullYear();
// theme controls
const invertCheckbox = document.getElementById('invertTheme');
const accentInput = document.getElementById('accent');
const applyBtn = document.getElementById('apply');
applyBtn.addEventListener('click', ()=>{
const accent = accentInput.value.trim() || '#7c3aed';
document.documentElement.style.setProperty('--accent', accent);
alert('Accent applied — you can save the file to keep changes.');
});
invertCheckbox.addEventListener('change', ()=>{
if(invertCheckbox.checked){
document.body.style.background = 'linear-gradient(180deg,#f6f9fc 0%, #eaf2ff 60%)';
document.body.style.color = '#04202b';
} else {
document.body.style.background = 'linear-gradient(180deg,#061025 0%, #091229 60%)';
document.body.style.color = '#e6eef8';
}
});


function copyPage(){
navigator.clipboard.writeText(document.documentElement.outerHTML).then(()=>{
alert('Full HTML copied to clipboard — paste into a file called index.html.');
}, ()=>alert('Copy failed — your browser may block clipboard access.'));
}
</script>
</body>
</html>
