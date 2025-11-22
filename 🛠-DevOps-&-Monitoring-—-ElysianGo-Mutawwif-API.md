<p data-start="366" data-end="557">Halaman ini menjelaskan seluruh proses DevOps, deployment, scaling, logging, monitoring, dan SOP operasional untuk menjaga API Mutawwif tetap cepat, aman, dan stabil 24/7 untuk jamaah global.</p>
<hr data-start="559" data-end="562">
<h1 data-start="564" data-end="599">🟩 <strong data-start="569" data-end="599">1. Deployment Architecture</strong></h1>
<p data-start="601" data-end="637">Mutawwif API menggunakan arsitektur:</p>
<ul data-start="639" data-end="810">
<li data-start="639" data-end="660">
<p data-start="641" data-end="660">Node.js (Express)</p>
</li>
<li data-start="661" data-end="686">
<p data-start="663" data-end="686">PM2 (Process Manager)</p>
</li>
<li data-start="687" data-end="704">
<p data-start="689" data-end="704">MongoDB Atlas</p>
</li>
<li data-start="705" data-end="729">
<p data-start="707" data-end="729">Backblaze B2 Storage</p>
</li>
<li data-start="730" data-end="753">
<p data-start="732" data-end="753">Nginx Reverse Proxy</p>
</li>
<li data-start="754" data-end="779">
<p data-start="756" data-end="779">HTTPS (Let's Encrypt)</p>
</li>
<li data-start="780" data-end="810">
<p data-start="782" data-end="810">CDN (Cloudflare, optional)</p>
</li>
</ul>
<p data-start="812" data-end="842">Direkomendasikan untuk server:</p>
<ul data-start="844" data-end="946">
<li data-start="844" data-end="878">
<p data-start="846" data-end="878">DigitalOcean / Vultr / Hetzner</p>
</li>
<li data-start="879" data-end="912">
<p data-start="881" data-end="912">Spec minimal: 2GB RAM, 1 vCPU</p>
</li>
<li data-start="913" data-end="946">
<p data-start="915" data-end="946">Spec optimal: 4GB RAM, 2 vCPU</p>
</li>
</ul>
<hr data-start="948" data-end="951">
<h1 data-start="953" data-end="981">🚀 <strong data-start="958" data-end="981">2. Deployment Steps</strong></h1>
<h3 data-start="983" data-end="1001">1️⃣ Clone repo</h3>
<pre class="overflow-visible!" data-start="1002" data-end="1114"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span><span class="hljs-built_in">clone</span></span><span> https://github.com/elysiangobaitullah-oss/elysiango-mutawwif-api
</span><span><span class="hljs-built_in">cd</span></span><span> elysiango-mutawwif-api
</span></span></code></div></div></pre>
<h3 data-start="1116" data-end="1142">2️⃣ Install dependency</h3>
<pre class="overflow-visible!" data-start="1143" data-end="1166"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>npm install
</span></span></code></div></div></pre>
<h3 data-start="1168" data-end="1189">3️⃣ Tambah <code data-start="1183" data-end="1189">.env</code></h3>
<p data-start="1190" data-end="1213">Gunakan <code data-start="1198" data-end="1213">.env.template</code></p>
<h3 data-start="1215" data-end="1235">4️⃣ Jalankan PM2</h3>
<pre class="overflow-visible!" data-start="1236" data-end="1292"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 start pm2.config.js
pm2 save
pm2 startup
</span></span></code></div></div></pre>
<h3 data-start="1294" data-end="1326">5️⃣ Reverse proxy (optional)</h3>
<pre class="overflow-visible!" data-start="1327" data-end="1385"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo nano /etc/nginx/sites-available/elysiango
</span></span></code></div></div></pre>
<hr data-start="1387" data-end="1390">
<h1 data-start="1392" data-end="1428">🔄 <strong data-start="1397" data-end="1428">3. PM2 — Process Management</strong></h1>
<h3 data-start="1430" data-end="1443"><strong data-start="1434" data-end="1443">Start</strong></h3>
<pre class="overflow-visible!" data-start="1444" data-end="1479"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 start pm2.config.js
</span></span></code></div></div></pre>
<h3 data-start="1481" data-end="1496"><strong data-start="1485" data-end="1496">Restart</strong></h3>
<pre class="overflow-visible!" data-start="1497" data-end="1524"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 restart all
</span></span></code></div></div></pre>
<h3 data-start="1526" data-end="1538"><strong data-start="1530" data-end="1538">Stop</strong></h3>
<pre class="overflow-visible!" data-start="1539" data-end="1563"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 stop all
</span></span></code></div></div></pre>
<h3 data-start="1565" data-end="1577"><strong data-start="1569" data-end="1577">Logs</strong></h3>
<pre class="overflow-visible!" data-start="1578" data-end="1598"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 logs
</span></span></code></div></div></pre>
<h3 data-start="1600" data-end="1625"><strong data-start="1604" data-end="1625">Monitor real-time</strong></h3>
<pre class="overflow-visible!" data-start="1626" data-end="1647"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 monit
</span></span></code></div></div></pre>
<hr data-start="1649" data-end="1652">
<h1 data-start="1654" data-end="1680">🧩 <strong data-start="1659" data-end="1680">4. Log Management</strong></h1>
<p data-start="1682" data-end="1720">Mutawwif API menghasilkan 3 jenis log:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Log | Perintah | Fungsi
-- | -- | --
Access Log | pm2 logs | Request masuk
Error Log | pm2 logs --error | Debug error
Storage Log | B2 log | Upload/delete audio

</div></div>
<h3 data-start="1931" data-end="1950">Best practices:</h3>
<ul data-start="1951" data-end="2050">
<li data-start="1951" data-end="1972">
<p data-start="1953" data-end="1972">Rotasi log harian</p>
</li>
<li data-start="1973" data-end="2017">
<p data-start="1975" data-end="2017">Simpan error besar ke Telegram bot admin</p>
</li>
<li data-start="2018" data-end="2050">
<p data-start="2020" data-end="2050">Simpan crash log untuk audit</p>
</li>
</ul>
<hr data-start="2052" data-end="2055">
<h1 data-start="2057" data-end="2086">🛡 <strong data-start="2062" data-end="2086">5. Health Monitoring</strong></h1>
<p data-start="2088" data-end="2096">Gunakan:</p>
<h3 data-start="2098" data-end="2120"><strong data-start="2102" data-end="2120">A. UptimeRobot</strong></h3>
<p data-start="2121" data-end="2138">Monitor endpoint:</p>
<pre class="overflow-visible!" data-start="2139" data-end="2173"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//api.elysiango.com/</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2175" data-end="2207"><strong data-start="2179" data-end="2207">B. BetterStack / Logtail</strong></h3>
<ul data-start="2208" data-end="2262">
<li data-start="2208" data-end="2227">
<p data-start="2210" data-end="2227">Analisa traffic</p>
</li>
<li data-start="2228" data-end="2245">
<p data-start="2230" data-end="2245">Response time</p>
</li>
<li data-start="2246" data-end="2262">
<p data-start="2248" data-end="2262">Error spikes</p>
</li>
</ul>
<h3 data-start="2264" data-end="2292"><strong data-start="2268" data-end="2292">C. Datadog / Grafana</strong></h3>
<p data-start="2293" data-end="2327">Untuk monitoring enterprise-level.</p>
<hr data-start="2329" data-end="2332">
<h1 data-start="2334" data-end="2362">☁️ <strong data-start="2339" data-end="2362">6. Scaling Strategy</strong></h1>
<p data-start="2364" data-end="2406">Mutawwif API mendukung scaling horizontal:</p>
<h3 data-start="2408" data-end="2436"><strong data-start="2412" data-end="2436">1️⃣ PM2 Cluster Mode</strong></h3>
<pre class="overflow-visible!" data-start="2437" data-end="2475"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pm2 start server.js -i max
</span></span></code></div></div></pre>
<h3 data-start="2477" data-end="2521"><strong data-start="2481" data-end="2521">2️⃣ Multiple Servers + Load Balancer</strong></h3>
<ul data-start="2522" data-end="2592">
<li data-start="2522" data-end="2531">
<p data-start="2524" data-end="2531">Nginx</p>
</li>
<li data-start="2532" data-end="2560">
<p data-start="2534" data-end="2560">Cloudflare Load Balancer</p>
</li>
<li data-start="2561" data-end="2592">
<p data-start="2563" data-end="2592">AWS ELB / GCP Load Balancer</p>
</li>
</ul>
<h3 data-start="2594" data-end="2632"><strong data-start="2598" data-end="2632">3️⃣ MongoDB Atlas Auto-Scaling</strong></h3>
<p data-start="2633" data-end="2651">MongoDB menangani:</p>
<ul data-start="2652" data-end="2710">
<li data-start="2652" data-end="2674">
<p data-start="2654" data-end="2674">connection pooling</p>
</li>
<li data-start="2675" data-end="2688">
<p data-start="2677" data-end="2688">CPU burst</p>
</li>
<li data-start="2689" data-end="2710">
<p data-start="2691" data-end="2710">storage autoscale</p>
</li>
</ul>
<hr data-start="2712" data-end="2715">
<h1 data-start="2717" data-end="2744">🗃 <strong data-start="2722" data-end="2744">7. Backup Strategy</strong></h1>
<h3 data-start="2746" data-end="2768"><strong data-start="2750" data-end="2768">MongoDB Backup</strong></h3>
<p data-start="2769" data-end="2817">Gunakan fitur automatic backup di MongoDB Atlas.</p>
<h3 data-start="2819" data-end="2839"><strong data-start="2823" data-end="2839">Backblaze B2</strong></h3>
<ul data-start="2840" data-end="2909">
<li data-start="2840" data-end="2859">
<p data-start="2842" data-end="2859">Simpan file audio</p>
</li>
<li data-start="2860" data-end="2909">
<p data-start="2862" data-end="2909">Gunakan lifecycle rules (hapus otomatis 7 hari)</p>
</li>
</ul>
<hr data-start="2911" data-end="2914">
<h1 data-start="2916" data-end="2947">🔐 <strong data-start="2921" data-end="2947">8. Security Monitoring</strong></h1>
<h3 data-start="2949" data-end="2957">Cek:</h3>
<ul data-start="2958" data-end="3080">
<li data-start="2958" data-end="2982">
<p data-start="2960" data-end="2982">Token Pro expiration</p>
</li>
<li data-start="2983" data-end="3015">
<p data-start="2985" data-end="3015">Webhook Shopify invalid hits</p>
</li>
<li data-start="3016" data-end="3042">
<p data-start="3018" data-end="3042">Audio upload anomalies</p>
</li>
<li data-start="3043" data-end="3080">
<p data-start="3045" data-end="3080">Rate limit spikes (attempted abuse)</p>
</li>
</ul>
<h3 data-start="3082" data-end="3092">Tools:</h3>
<ul data-start="3093" data-end="3159">
<li data-start="3093" data-end="3116">
<p data-start="3095" data-end="3116">Fail2Ban (optional)</p>
</li>
<li data-start="3117" data-end="3140">
<p data-start="3119" data-end="3140">Nginx rate limiting</p>
</li>
<li data-start="3141" data-end="3159">
<p data-start="3143" data-end="3159">Cloudflare WAF</p>
</li>
</ul>
<hr data-start="3161" data-end="3164">
<h1 data-start="3166" data-end="3200">🎙 <strong data-start="3171" data-end="3200">9. Voice Mode Maintenance</strong></h1>
<p data-start="3202" data-end="3225">Voice Mode membutuhkan:</p>
<ul data-start="3227" data-end="3324">
<li data-start="3227" data-end="3251">
<p data-start="3229" data-end="3251">Cek storage usage B2</p>
</li>
<li data-start="3252" data-end="3281">
<p data-start="3254" data-end="3281">Hapus audio lama otomatis</p>
</li>
<li data-start="3282" data-end="3324">
<p data-start="3284" data-end="3324">Pastikan whisper dan TTS respons cepat</p>
</li>
</ul>
<p data-start="3326" data-end="3340">Buat CRON job:</p>
<pre class="overflow-visible!" data-start="3341" data-end="3374"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>0 3 * * * node cleanup.js
</span></span></code></div></div></pre>
<hr data-start="3376" data-end="3379">
<h1 data-start="3381" data-end="3416">🛠 <strong data-start="3386" data-end="3416">10. Updating Server Safely</strong></h1>
<p data-start="3418" data-end="3441">Cara update versi baru:</p>
<h3 data-start="3443" data-end="3463">1️⃣ Pull update:</h3>
<pre class="overflow-visible!" data-start="3464" data-end="3480"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">git</span></span><span> pull
</span></span></code></div></div></pre>
<h3 data-start="3482" data-end="3511">2️⃣ Install package baru:</h3>
<pre class="overflow-visible!" data-start="3512" data-end="3531"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">npm</span></span><span> install
</span></span></code></div></div></pre>
<h3 data-start="3533" data-end="3553">3️⃣ Restart PM2:</h3>
<pre class="overflow-visible!" data-start="3554" data-end="3577"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pm2 </span><span><span class="hljs-keyword">restart</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3579" data-end="3595">4️⃣ Cek log:</h3>
<pre class="overflow-visible!" data-start="3596" data-end="3612"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">pm2</span></span><span> logs
</span></span></code></div></div></pre>
<hr data-start="3614" data-end="3617">
<h1 data-start="3619" data-end="3644">🌐 <strong data-start="3624" data-end="3644">11. Domain &amp; SSL</strong></h1>
<h3 data-start="3646" data-end="3659">Check SSL</h3>
<pre class="overflow-visible!" data-start="3660" data-end="3700"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo certbot renew --dry-run
</span></span></code></div></div></pre>
<h3 data-start="3702" data-end="3726">Nginx redirect HTTPS</h3>
<pre class="overflow-visible!" data-start="3727" data-end="3837"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">server</span></span><span> {
    </span><span><span class="hljs-attribute">listen</span></span><span> </span><span><span class="hljs-number">80</span></span><span>;
    </span><span><span class="hljs-attribute">server_name</span></span><span> api.elysiango.com;
    </span><span><span class="hljs-attribute">return</span></span><span> </span><span><span class="hljs-number">301</span></span><span> https://</span><span><span class="hljs-variable">$host</span></span><span><span class="hljs-variable">$request_uri</span></span><span>;
}
</span></span></code></div></div></pre>
<hr data-start="3839" data-end="3842">
<h1 data-start="3844" data-end="3874">🔄 <strong data-start="3849" data-end="3874">12. Disaster Recovery</strong></h1>
<p data-start="3876" data-end="3894">Jika server crash:</p>
<h3 data-start="3896" data-end="3916">Step 1 — Cek PM2</h3>
<pre class="overflow-visible!" data-start="3917" data-end="3935"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pm2 </span><span><span class="hljs-built_in">status</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3937" data-end="3958">Step 2 — Cek logs</h3>
<pre class="overflow-visible!" data-start="3959" data-end="3986"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pm2 logs </span><span><span class="hljs-attr">--lines</span></span><span> </span><span><span class="hljs-number">50</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3988" data-end="4025">Step 3 — Cek MongoDB Atlas status</h3>
<h3 data-start="4027" data-end="4054">Step 4 — Cek storage B2</h3>
<h3 data-start="4056" data-end="4083">Step 5 — Restart server</h3>
<pre class="overflow-visible!" data-start="4084" data-end="4107"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pm2 </span><span><span class="hljs-keyword">restart</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4109" data-end="4120">Jika parah:</p>
<pre class="overflow-visible!" data-start="4121" data-end="4185"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>git </span><span><span class="hljs-keyword">reset</span></span><span> </span><span><span class="hljs-comment">--hard origin/main</span></span><span>
npm install
pm2 </span><span><span class="hljs-keyword">restart</span></span><span> </span><span><span class="hljs-keyword">all</span></span></span></code></div></div></pre>
