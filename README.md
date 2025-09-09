# Shahid-malik
<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Free Website Guide — Code</title>
  <style>
    :root{--accent:#0b76ef;--bg:#f7f9fc;--card:#ffffff}
    body{font-family:Inter,system-ui,Segoe UI,Arial;line-height:1.6;background:var(--bg);margin:0;padding:24px;color:#0b1726}
    .container{max-width:900px;margin:0 auto}
    header{display:flex;align-items:center;gap:12px;margin-bottom:18px}
    h1{font-size:20px;margin:0}
    .card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 18px rgba(8,30,63,0.06);margin-bottom:12px}
    .section-title{display:flex;justify-content:space-between;align-items:center}
    pre{background:#0f1724;color:#e6eef8;padding:12px;border-radius:8px;overflow:auto}
    code{font-family:monospace}
    ul{margin:8px 0 12px 20px}
    .actions{display:flex;gap:8px}
    .btn{background:var(--accent);color:white;padding:8px 12px;border-radius:8px;text-decoration:none}
    .note{font-size:13px;color:#334155}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Free Website Guide — Code</h1>
      <div class="note">(HTML version of your steps; edit and deploy)</div>
    </header>

    <section class="card">
      <div class="section-title"><h2>1. Host Your Website (Free Hosting)</h2></div>
      <p>Choose a reliable free hosting platform and follow the control panel to set up your domain and site.</p>
      <ul>
        <li><strong>Google Hosting:</strong> Free plan with basic features.</li>
        <li><strong>WebHosted.com:</strong> Free domain + hosting.</li>
        <li><strong>Hosted.net:</strong> Beginner-friendly.</li>
      </ul>
      <p class="note">Example: Login to your hosting control panel and upload files or connect WordPress.</p>

      <pre><code>&lt;!-- Example: upload index.html via control panel or FTP --&gt;
&lt;!-- index.html --&gt;
&lt;!doctype html&gt;
&lt;html&gt;
  &lt;head&gt;&lt;title&gt;My Free Site&lt;/title&gt;&lt;/head&gt;
  &lt;body&gt;Hello from free hosting!&lt;/body&gt;
&lt;/html&gt;</code></pre>
    </section>

    <section class="card">
      <div class="section-title"><h2>2. Use a Free CMS (Content Management System)</h2></div>
      <p>Choose a CMS for easy website management:</p>
      <ul>
        <li><strong>WordPress:</strong> Free, flexible, supports plugins.</li>
        <li><strong>Wix / Squarespace:</strong> Drag-and-drop builders (free tiers available).</li>
        <li><strong>Simple CMS:</strong> Lightweight for small sites.</li>
      </ul>

      <pre><code># WordPress: typical install steps (cPanel or one-click installer)
1. Create database (MySQL)
2. Upload WordPress files
3. Visit yourdomain.com/wp-admin/install.php
4. Follow the installer</code></pre>
    </section>

    <section class="card">
      <div class="section-title"><h2>3. Create a Free Tool / Custom App</h2></div>
      <p>If you need a custom tool, use static pages, GitHub Pages, or a small PHP app.</p>
      <ul>
        <li><strong>GitHub Pages:</strong> Best for static websites (HTML/CSS/JS).</li>
        <li><strong>GitHub + WordPress:</strong> Use GitHub for assets and WordPress for CMS (advanced).</li>
        <li><strong>Custom Web App:</strong> Use PHP/CodeIgniter or a microframework.</li>
      </ul>

      <pre><code># GitHub Pages (basic)
1. Create a repo named &lt;username&gt;.github.io
2. Add index.html to the repo
3. Push &amp; visit https://&lt;username&gt;.github.io

# Simple PHP (deploy to free PHP host)
&lt;?php
echo "Hello from PHP app";
?&gt;</code></pre>
    </section>

    <section class="card">
      <div class="section-title"><h2>4. Use a Free Website Builder</h2></div>
      <p>Use Wix or Squarespace to create a quick site with templates — no manual hosting required.</p>
      <ul>
        <li>Pick a template, add pages, publish on free subdomain.</li>
        <li>Use free themes/components to customize layout.</li>
      </ul>
    </section>

    <section class="card">
      <div class="section-title"><h2>5. Use Free Online Tools</h2></div>
      <p>Useful Google tools for forms, data and scheduling:</p>
      <ul>
        <li>Google Forms — surveys &amp; data collection</li>
        <li>Google Sheets — store &amp; manage data</li>
        <li>Google Calendar — scheduling</li>
        <li>Google Sites — quick free site / blog</li>
      </ul>
    </section>

    <section class="card">
      <div class="section-title"><h2>6. Tools for Advanced Use</h2></div>
      <p>When you need more control:</p>
      <ul>
        <li>Apache / Nginx — server software (for VPS or advanced free tiers)</li>
        <li>SEO plugins — Yoast or Rank Math for WordPress</li>
        <li>Google Analytics — tracking and reports</li>
      </ul>

      <pre><code># Example: basic Nginx block (Ubuntu)
sudo apt update
sudo apt install nginx

# /etc/nginx/sites-available/example
server {
  listen 80;
  server_name example.com www.example.com;
  root /var/www/example;
  index index.html index.php;
}

sudo ln -s /etc/nginx/sites-available/example /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx</code></pre>
    </section>

    <section class="card">
      <div class="section-title"><h2>7. Conclusion</h2></div>
      <p>Summary recommendations:</p>
      <ul>
        <li><strong>Free Hosting:</strong> Google / WebHosted / Hosted.net</li>
        <li><strong>CMS:</strong> WordPress or Wix</li>
        <li><strong>Tools:</strong> Integrate Google Forms / Sheets or use GitHub Pages for static sites</li>
      </ul>

      <p class="note">Save this file as <code>index.html</code>, edit content as needed, and upload to your free host.</p>

      <div class="actions">
        <a class="btn" href="#" onclick="copyToClipboard()">Copy HTML</a>
        <a class="btn" href="#" onclick="downloadFile()">Download</a>
      </div>

      <script>
        function copyToClipboard(){
          const text = document.documentElement.outerHTML;
          navigator.clipboard.writeText(text).then(()=>alert('HTML copied to clipboard'))
        }
        function downloadFile(){
          const blob = new Blob([document.documentElement.outerHTML],{type:'text/html'});
          const url = URL.createObjectURL(blob);
          const a = document.createElement('a');
          a.href = url; a.download = 'free-website-guide.html'; document.body.appendChild(a); a.click(); a.remove();
          URL.revokeObjectURL(url);
        }
      </script>
    </section>
  </div>
</body>
</html>
