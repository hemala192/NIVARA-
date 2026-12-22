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
  <script>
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