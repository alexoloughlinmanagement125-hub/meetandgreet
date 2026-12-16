```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Meet &amp; Greet Application</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#faf7f5;--card:#fff;--text:#1f1a1d;--muted:#6b6168;--accent:#d6336c;--accent2:#7c3aed;--border:#e6dde2;--field:#fff;--ok:#2f9e63;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#15101a;--card:#201827;--text:#f4eef6;--muted:#a99dae;--border:#382c42;--field:#171120;--ok:#5ad19a}}
:root[data-theme="dark"]{--bg:#15101a;--card:#201827;--text:#f4eef6;--muted:#a99dae;--border:#382c42;--field:#171120;--ok:#5ad19a}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.5 system-ui,-apple-system,"Segoe UI",sans-serif}
.hero{background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;padding:48px 20px 72px;text-align:center}
.hero h1{margin:0 0 8px;font-size:clamp(28px,7vw,44px)}
.hero p{margin:0 auto;max-width:480px;opacity:.92}
main{max-width:560px;margin:-44px auto 40px;padding:0 16px}
.card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:22px;box-shadow:0 6px 24px rgba(0,0,0,.08)}
label{display:block;font-weight:600;font-size:14px;margin:16px 0 6px}
input,select,textarea{width:100%;padding:12px;border:1px solid var(--border);border-radius:10px;background:var(--field);color:var(--text);font:inherit}
input:focus,select:focus,textarea:focus{outline:2px solid var(--accent);border-color:transparent}
textarea{min-height:110px;resize:vertical}
.row{display:grid;gap:12px}
@media(min-width:520px){.row{grid-template-columns:1fr 1fr}}
.check{display:flex;gap:10px;align-items:flex-start;margin-top:16px;font-size:14px;color:var(--muted)}
.check input{width:auto;margin-top:4px}
button{width:100%;margin-top:20px;padding:14px;border:0;border-radius:12px;background:linear-gradient(135deg,var(--accent),var(--accent2));color:#fff;font:600 16px inherit;cursor:pointer}
button:disabled{opacity:.6;cursor:default}
.msg{margin-top:14px;font-size:14px;text-align:center}
.err{color:#e03131}
.done{text-align:center;padding:12px 0}
.done h2{color:var(--ok);margin:0 0 6px}
.note{color:var(--muted);font-size:13px;text-align:center;margin-top:14px}
</style>
</head>
<body>
<header class="hero">
  <h1>Meet &amp; Greet</h1>
  <p>Want a chance to say hello in person? Fill in the form below and we’ll be in touch if you’re selected.</p>
</header>
<main>
  <div class="card" id="card">
    <form id="f" novalidate onsubmit="return false">
      <div class="row">
        <div><label for="name">Full name</label><input id="name" autocomplete="name" required></div>
        <div><label for="email">Email</label><input id="email" type="email" autocomplete="email" required></div>
      </div>
      <div class="row">
        <div><label for="phone">Phone (optional)</label><input id="phone" type="tel" autocomplete="tel"></div>
        <div><label for="age">Age</label><input id="age" type="number" min="1" max="120" inputmode="numeric" required></div>
      </div>
      <label for="session">Preferred session</label>
      <select id="session">
        <option>Morning session</option>
        <option>Afternoon session</option>
        <option>Evening session</option>
        <option>Any session</option>
      </select>
      <label for="guests">Number of guests (including you)</label>
      <select id="guests"><option>1</option><option>2</option><option>3</option><option>4</option></select>
      <label for="when">When would you like the meeting to happen?</label>
      <select id="when">
        <option>Within the next month</option>
        <option>In 1 to 3 months</option>
        <option>In 3 to 6 months</option>
        <option>I&rsquo;m flexible</option>
      </select>
      <div class="row">
        <div><label for="date">Preferred date</label><input id="date" type="date"></div>
        <div><label for="time">Preferred time</label><input id="time" type="time"></div>
      </div>
      <div class="row">
        <div><label for="country">Country</label><input id="country" autocomplete="country-name" required></div>
        <div><label for="city">City</label><input id="city" autocomplete="address-level2" required></div>
      </div>
      <label for="address">Home address</label>
      <input id="address" autocomplete="street-address" required>
      <div class="row">
        <div><label for="diet">Diet preferences</label>
          <select id="diet"><option>No preference</option><option>Vegetarian</option><option>Vegan</option><option>Halal</option><option>Kosher</option><option>Gluten-free</option><option>Other / allergies</option></select></div>
        <div><label for="rel">Relationship status</label>
          <select id="rel"><option>Single</option><option>In a relationship</option><option>Married</option><option>It&rsquo;s complicated</option><option>Prefer not to say</option></select></div>
      </div>
      <label for="why">Why do you want the meeting to happen?</label>
      <textarea id="why" maxlength="800" required></textarea>
      <label class="check"><input type="checkbox" id="agree"><span>I agree to be contacted about this event, and I understand that submitting does not guarantee a spot.</span></label>
      <button id="btn" type="button">Submit application</button>
      <div class="msg err" id="err" role="alert"></div>
    </form>
  </div>
  <p class="note">Your details are only used for this event.</p>
</main>
<script>
// ====== SETUP: fill in ONE of these ======
var FORM_ENDPOINT = "";  // e.g. "https://formspree.io/f/abcdwxyz" (free at formspree.io) - applications arrive in your inbox
var ORGANIZER_EMAIL = "alexoloughlinmanagement125@gmail.com";  // fallback: opens the applicant's email app with the application pre-filled
// =========================================
(function(){
  var $=function(id){return document.getElementById(id)};
  function showErr(t){$("err").textContent=t}
  function done(name){
    var c=$("card");c.textContent="";
    var d=document.createElement("div");d.className="done";
    var h=document.createElement("h2");h.textContent="Application received";
    var p=document.createElement("p");p.textContent="Thanks, "+name+"! We\u2019ll email you if you\u2019re selected.";
    d.appendChild(h);d.appendChild(p);c.appendChild(d);
  }
  $("btn").addEventListener("click",async function(){
    showErr("");
    var v={name:$("name").value.trim(),email:$("email").value.trim(),phone:$("phone").value.trim(),age:$("age").value,
      session:$("session").value,guests:$("guests").value,when:$("when").value,date:$("date").value,time:$("time").value,country:$("country").value.trim(),city:$("city").value.trim(),address:$("address").value.trim(),diet:$("diet").value,relationship:$("rel").value,why:$("why").value.trim()};
    if(!v.name||!/^\S+@\S+\.\S+$/.test(v.email)||!v.age||!v.why||!v.country||!v.city||!v.address){showErr("Please fill in your name, a valid email, your age, location, home address and a short note.");return}
    if(!$("agree").checked){showErr("Please tick the box to agree.");return}
    if(FORM_ENDPOINT){
      $("btn").disabled=true;$("btn").textContent="Submitting\u2026";
      try{
        var r=await fetch(FORM_ENDPOINT,{method:"POST",headers:{"Content-Type":"application/json","Accept":"application/json"},body:JSON.stringify(v)});
        if(!r.ok) throw new Error("bad status");
        done(v.name);
      }catch(e){
        showErr("Something went wrong sending your application. Please try again.");
        $("btn").disabled=false;$("btn").textContent="Submit application";
      }
    }else if(ORGANIZER_EMAIL){
      var body="Name: "+v.name+"\nEmail: "+v.email+"\nPhone: "+v.phone+"\nAge: "+v.age+"\nSession: "+v.session+"\nGuests: "+v.guests+"\nWhen: "+v.when+"\nPreferred date/time: "+v.date+" "+v.time+"\nCountry: "+v.country+"\nCity: "+v.city+"\nAddress: "+v.address+"\nDiet: "+v.diet+"\nRelationship status: "+v.relationship+"\n\nWhy I want the meeting to happen:\n"+v.why;
      location.href="mailto:"+ORGANIZER_EMAIL+"?subject="+encodeURIComponent("Meet & Greet application: "+v.name)+"&body="+encodeURIComponent(body);
      done(v.name);
    }else{
      showErr("This form isn\u2019t connected yet. The organizer needs to set FORM_ENDPOINT or ORGANIZER_EMAIL in the page.");
    }
  });
})();
</script>
</body>
</html>

```
