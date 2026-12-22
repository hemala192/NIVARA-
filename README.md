# NIVARA
# NIVARA
**From a complaint to a solution**

## Problem
People often don't know where to report issues or what happens afterwards.

## Solution
NIVARA lets users submit complaints and track them until they're resolved.

## Features (planned)
- Submit a complaint
- Track its status
- Admin dashboard to manage and resolve

## Tech stack
To be decided
FROM A COMPLIANT TO A SOLUTION 

HOME PAGE as sample  <!DOCTYPE html>

Database 
create table complaints (
  id text primary key,
  name text not null,
  text text not null,
  status text not null default 'Submitted',
  created_at timestamptz default now()
);
alter table complaints enable row level security;
grant insert on complaints to anon;
create policy "anyone can submit" on complaints
  for insert to anon with check (status = 'Submitted');
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>NIVARA</title>
</head>
<body>
  <h1>NIVARA</h1>
  <p>From a complaint to a solution</p>
  <form>
    <p><input placeholder="Your name" required></p>
    <p><textarea placeholder="Describe your complaint" required></textarea></p>
    <button>Submit</button>
  </form>
</body>
</html>

<index>
<p id="msg"></p>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const db = supabase.createClient('YOUR_PROJECT_URL', 'YOUR_PUBLISHABLE_KEY');
  const form = document.querySelector('form');
  const msg = document.getElementById('msg');
  form.addEventListener('submit', async e => {
    e.preventDefault();
    const id = 'NIV-' + crypto.randomUUID();
    const { error } = await db.from('complaints').insert({
      id,
      name: form.querySelector('input').value,
      text: form.querySelector('textarea').value
    });
    if (error) {
      msg.textContent = 'Error: ' + error.message;
      return;
    }
    msg.textContent = 'Saved! Your ID: ' + id;
    form.reset();
  });
</script>
  const form = document.querySelector('form');
  form.addEventListener('submit', e => {
    e.preventDefault();
    const list = JSON.parse(localStorage.getItem('complaints') || '[]');
    const id = 'NIV-' + Date.now();
    list.push({
      id,
      name: form.querySelector('input').value,
      text: form.querySelector('textarea').value,
      status: 'Submitted'
    });
    localStorage.setItem('complaints', JSON.stringify(list));
    document.getElementById('msg').textContent = 'Saved! Your ID: ' + id;
    form.reset();
  });
</script>

complaint.html<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Submit Complaint - NIVARA</title>
</head>
<body>
  <a href="index.html">Home</a>
  <h1>Submit Complaint</h1>
  <form>
    <p><input placeholder="Your name" required></p>
    <p><textarea placeholder="Describe your complaint" required></textarea></p>
    <button>Submit</button>
  </form>
  <p id="msg"></p>
  <script>
    const form = document.querySelector('form');
    form.addEventListener('submit', e => {
      e.preventDefault();
      const list = JSON.parse(localStorage.getItem('complaints') || '[]');
      const id = 'NIV-' + Date.now();
      list.push({
        id,
        name: form.querySelector('input').value,
        text: form.querySelector('textarea').value,
        status: 'Submitted'
      });
      localStorage.setItem('complaints', JSON.stringify(list));
      document.getElementById('msg').textContent = 'Saved! Your ID: ' + id;
      form.reset();
    });
  </script>
</body>
</html>

track.html<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Track Complaint - NIVARA</title>
</head>
<body>
  <a href="index.html">Home</a>
  <h1>Track Complaint</h1>
  <input id="cid" placeholder="Enter complaint ID">
  <button id="btn">Track</button>
  <p id="result"></p>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const db = supabase.createClient('YOUR_PROJECT_URL', 'YOUR_PUBLISHABLE_KEY');
  const result = document.getElementById('result');
  document.getElementById('btn').addEventListener('click', async () => {
    const cid = document.getElementById('cid').value.trim();
    const { data, error } = await db.rpc('track_complaint', { cid });
    if (error) result.textContent = 'Error: ' + error.message;
    else if (!data.length) result.textContent = 'Complaint not found';
    else result.textContent = 'Status: ' + data[0].status + ' | ' + data[0].details;
  });
</script>
    document.getElementById('btn').addEventListener('click', () => {
      const id = document.getElementById('cid').value.trim();
      const list = JSON.parse(localStorage.getItem('complaints') || '[]');
      const c = list.find(x => x.id === id);
      document.getElementById('result').textContent =
        c ? 'Status: ' + c.status + ' | ' + c.text : 'Complaint not found';
    });
  </script>
</body>
</html>

admin.html<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Admin - NIVARA</title>
</head>
<body>
  <a href="index.html">Home</a>
  <h1>Admin Dashboard</h1>
  <form id="login">
  <input id="email" type="email" placeholder="Email" required>
  <input id="pass" type="password" placeholder="Password" required>
  <button>Login</button>
</form>
<div id="list"></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const db = supabase.createClient('YOUR_PROJECT_URL', 'YOUR_PUBLISHABLE_KEY',
    { auth: { persistSession: false } });
  const box = document.getElementById('list');
  document.getElementById('login').onsubmit = async e => {
    e.preventDefault();
    const { error } = await db.auth.signInWithPassword({
      email: document.getElementById('email').value,
      password: document.getElementById('pass').value
    });
    if (error) { box.textContent = error.message; return; }
    const res = await db.from('complaints').select().order('created_at', { ascending: false });
    if (res.error) { box.textContent = res.error.message; return; }
    box.textContent = res.data.length ? '' : 'No complaints';
    res.data.forEach(c => {
      const p = document.createElement('p');
      p.textContent = c.name + ' | ' + c.text + ' ';
      const s = document.createElement('select');
      ['Submitted', 'In Progress', 'Resolved'].forEach(v => s.add(new Option(v)));
      s.value = c.status;
      s.onchange = async () => {
        const r = await db.from('complaints').update({ status: s.value }).eq('id', c.id);
        if (r.error) alert(r.error.message);
      };
      p.appendChild(s);
      box.appendChild(p);
    });
  };
</script>
    const list = JSON.parse(localStorage.getItem('complaints') || '[]');
    const box = document.getElementById('list');
    if (!list.length) box.textContent = 'No complaints yet';
    list.forEach(c => {
      const p = document.createElement('p');
      p.textContent = c.id + ' | ' + c.name + ' | ' + c.text + ' ';
      const s = document.createElement('select');
      ['Submitted', 'In Progress', 'Resolved'].forEach(v => s.add(new Option(v)));
      s.value = c.status;
      s.onchange = () => {
        c.status = s.value;
        localStorage.setItem('complaints', JSON.stringify(list));
      };
      p.appendChild(s);
      box.appendChild(p);
    });
  </script>
</body>
</html>


style.cssbody {
  font-family: system-ui, sans-serif;
  max-width: 480px;
  margin: auto;
  padding: 20px;
  background: #f4f7fb;
  color: #1f2937;
}
h1 { color: #1d4ed8; }
a {
  display: inline-block;
  margin: 6px 12px 6px 0;
  color: #1d4ed8;
}
input, textarea, select, button {
  box-sizing: border-box;
  width: 100%;
  padding: 12px;
  margin: 6px 0;
  font: inherit;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
}
textarea { min-height: 120px; }
button {
  background: #1d4ed8;
  color: white;
  border: none;
  cursor: pointer;
}
#list p {
  background: white;
  padding: 12px;
  border-radius: 8px;
  overflow-wrap: anywhere;
}