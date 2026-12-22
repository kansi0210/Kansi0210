<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kansi Fashion Of Designer — Own the Spotlight</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Georgia,serif}
body{background:#0a0a0a;color:#fff}
a{text-decoration:none}
header{display:flex;justify-content:space-between;padding:18px 20px;border-bottom:1px solid #333}
.logo{color:#d4af37;font-weight:bold;letter-spacing:2px}
.wa-top{color:#25D366}
section{padding:50px 20px;max-width:700px;margin:auto;text-align:center}
.tag{color:#d4af37;letter-spacing:3px;font-size:12px}
h1{font-size:48px;margin:15px 0}
h1 span,h2 span{color:#d4af37;font-style:italic}
h2{font-size:34px;margin:12px 0}
p{color:#bbb;line-height:1.7;margin-bottom:20px}
.btn{display:block;padding:16px;margin:12px auto;border-radius:50px;font-weight:bold;max-width:450px}
.gold{background:linear-gradient(90deg,#b8860b,#ffd700);color:#000}
.line{border:1px solid #d4af37;color:#d4af37}
.wa{background:#25D366;color:#fff}
.card{border:1px solid #d4af37;border-radius:18px;padding:28px;margin:20px 0;text-align:left}
.card h3{color:#d4af37;font-size:24px;margin-bottom:12px}
ul{color:#ccc;line-height:2;padding-left:20px}
input,select,textarea{width:100%;padding:15px;margin:8px 0 18px;border-radius:12px;border:1px solid #444;background:#161616;color:#fff;font-size:16px}
label{text-align:left;display:block;color:#d4af37}
footer{text-align:center;padding:30px;color:#888;border-top:1px solid #333}
</style>
</head>
<body>

<header>
  <div class="logo">KANSI FASHION</div>
  <a class="wa-top" href="https://wa.me/917266840160">WhatsApp ↗</a>
</header>

<section>
  <div class="tag">FASHION · RUNWAY · EXPERIENCES</div>
  <h1>Own the <span>Spotlight.</span></h1>
  <p>Discover upcoming runway shows by Kansi Fashion Of Designer. Explore show packages, complete your registration and connect directly with our team.</p>
  <a class="btn gold" href="#shows">Explore Shows ↘</a>
  <a class="btn line" href="#register">Register for a Show</a>
</section>

<section id="shows">
  <div class="tag">THE CALENDAR</div>
  <h2>Upcoming <span>Shows</span></h2>
  <div class="card">
    <h3>Designer's Dream Night — Season 9</h3>
    <p>◷ 7th January 2027<br>⌖ Lucknow, Uttar Pradesh<br>₹ Runway fee — confirm on WhatsApp</p>
    <ul>
      <li>Runway participation details</li>
      <li>Package inclusions</li>
      <li>Reporting time and venue</li>
    </ul>
    <a class="btn gold" href="#register">Register Interest ↗</a>
  </div>
</section>

<section>
  <div class="tag">PACKAGE DETAILS</div>
  <h2>What's <span>Included?</span></h2>
  <div class="card">
    <ul>
      <li>Number of runway walks</li>
      <li>Outfit, makeup or grooming details (if included)</li>
      <li>Photos, videos, certificates or titles (if included)</li>
      <li>Any extra charges or conditions</li>
    </ul>
  </div>
  <a class="btn wa" href="https://wa.me/917266840160">Ask on WhatsApp ↗</a>
</section>

<section>
  <div class="tag">HOW IT WORKS</div>
  <h2>How Registration <span>Works</span></h2>
  <div class="card"><h3>01 — Choose Your Show</h3><p>Review the event date, location, runway fee and package inclusions.</p></div>
  <div class="card"><h3>02 — Pay by QR (Optional)</h3><p>Use the official QR, then keep your UPI transaction ID or UTR.</p></div>
  <div class="card"><h3>03 — Send Details on WhatsApp</h3><p>Submit the form to open WhatsApp with your details pre-filled. Review it and tap Send.</p></div>
</section>

<section>
  <div class="tag">MEET THE FOUNDER</div>
  <h2>The People Behind <span>The Vision</span></h2>
  <div class="card" style="text-align:center">
    <h3>Sanjana Nishad</h3>
    <p>Runway Model<br>Founder of Kansi Fashion Of Designer</p>
  </div>
</section>

<section id="register">
  <div class="tag">PARTICIPANT REGISTRATION</div>
  <h2>Reserve Your <span>Runway Spot</span></h2>
  <p>Fill in your details and continue to WhatsApp. Your message will be prepared for you.</p>

  <label>Full name *</label>
  <input id="name" placeholder="Your full name">
  <label>Mobile number *</label>
  <input id="mobile" placeholder="Your WhatsApp number">
  <label>Select show *</label>
  <select id="show">
    <option>Designer's Dream Night Season 9 — 7 Jan 2027, Lucknow</option>
  </select>
  <label>Amount paid (₹)</label>
  <input id="amount" placeholder="0 if not paid">
  <label>UPI transaction ID / UTR</label>
  <input id="utr" placeholder="Enter UTR if paid">
  <label>Additional details</label>
  <textarea id="extra" placeholder="Payment status, questions, or other details"></textarea>

  <p style="font-size:13px">Do not enter your UPI PIN, bank password or OTP.</p>
  <a class="btn gold" href="#" onclick="sendWA();return false;">Continue to WhatsApp ↗</a>
</section>

<section>
  <h2>Let's Make Your Next Show <span>Count.</span></h2>
  <p>Questions about fees, packages or event availability? Message us directly.</p>
  <a class="btn wa" href="https://wa.me/917266840160">Chat on WhatsApp ↗</a>
</section>

<footer>© 2026 Kansi Fashion Of Designer. All rights reserved.<br>Runway · Fashion · Events</footer>

<script>
function sendWA(){
  var msg = "New Registration%0A"
    + "Name: " + encodeURIComponent(document.getElementById('name').value) + "%0A"
    + "Mobile: " + encodeURIComponent(document.getElementById('mobile').value) + "%0A"
    + "Show: " + encodeURIComponent(document.getElementById('show').value) + "%0A"
    + "Amount Paid: " + encodeURIComponent(document.getElementById('amount').value) + "%0A"
    + "UTR: " + encodeURIComponent(document.getElementById('utr').value) + "%0A"
    + "Details: " + encodeURIComponent(document.getElementById('extra').value);
  window.open("https://wa.me/917266840160?text=" + msg, "_blank");
}
</script>
</body>
</html>