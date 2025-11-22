Halaman ini berisi seluruh endpoint resmi Mutawwif API:<br data-start="339" data-end="342">
Basic Mode, Pro Mode, Voice Mode, B2 Storage, dan Shopify Webhooks.</p>
<p data-start="411" data-end="453">Semua format mengikuti standar REST penuh.</p>
<hr data-start="455" data-end="458">
<h1 data-start="460" data-end="484">🟢 <strong data-start="465" data-end="484">1. Health Check</strong></h1>
<h3 data-start="486" data-end="502"><strong data-start="490" data-end="502">Endpoint</strong></h3>
<pre class="overflow-visible!" data-start="503" data-end="516"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">GET</span></span><span> </span><span><span class="hljs-operator">/</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="518" data-end="534"><strong data-start="522" data-end="534">Response</strong></h3>
<pre class="overflow-visible!" data-start="535" data-end="687"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"status"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"ok"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"service"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"ElysianGo Mutawwif API"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"languages"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"id"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"en"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"ar"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"..."</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"timestamp"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-01-01T00:00:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="689" data-end="692">
<h1 data-start="694" data-end="723">🔷 <strong data-start="699" data-end="723">2. Basic Mode (Free)</strong></h1>
<h3 data-start="725" data-end="737">Endpoint</h3>
<pre class="overflow-visible!" data-start="738" data-end="770"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/mutawwif/basic
</span></span></code></div></div></pre>
<h3 data-start="772" data-end="783">Headers</h3>
<pre class="overflow-visible!" data-start="784" data-end="822"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Content-</span><span><span class="hljs-keyword">Type</span></span><span>: application/</span><span><span class="hljs-type">json</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="824" data-end="840">Request Body</h3>
<pre class="overflow-visible!" data-start="841" data-end="955"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Apa doa masuk Masjidil Haram?"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"language"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"id"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"deviceID"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"hashed-device-id"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="957" data-end="977">Example Response</h3>
<pre class="overflow-visible!" data-start="978" data-end="1041"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"reply"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Doa masuk Masjidil Haram adalah..."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1043" data-end="1068">Rate Limits (Default)</h3>
<ul data-start="1069" data-end="1149">
<li data-start="1069" data-end="1092">
<p data-start="1071" data-end="1092">7 pertanyaan / hari</p>
</li>
<li data-start="1093" data-end="1120">
<p data-start="1095" data-end="1120">Token limit: 400 tokens</p>
</li>
<li data-start="1121" data-end="1149">
<p data-start="1123" data-end="1149">Device-based daily limit</p>
</li>
</ul>
<hr data-start="1151" data-end="1154">
<h1 data-start="1156" data-end="1191">🟨 <strong data-start="1161" data-end="1191">3. Pro Mode (JWT Required)</strong></h1>
<h3 data-start="1193" data-end="1205">Endpoint</h3>
<pre class="overflow-visible!" data-start="1206" data-end="1236"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/mutawwif/pro
</span></span></code></div></div></pre>
<h3 data-start="1238" data-end="1249">Headers</h3>
<pre class="overflow-visible!" data-start="1250" data-end="1322"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">Authorization</span></span><span>: Bearer &lt;jwt_token&gt;
Content-</span><span><span class="hljs-keyword">Type</span></span><span>: application/</span><span><span class="hljs-type">json</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1324" data-end="1340">Request Body</h3>
<pre class="overflow-visible!" data-start="1341" data-end="1435"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Tolong jelaskan fiqh tentang Thawaf Ifadah."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"language"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"id"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1437" data-end="1457">Example Response</h3>
<pre class="overflow-visible!" data-start="1458" data-end="1555"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"reply"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Thawaf Ifadah menurut mazhab Syafi'i adalah..."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"tokens_used"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">582</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1557" data-end="1577">Premium Features</h3>
<ul data-start="1578" data-end="1707">
<li data-start="1578" data-end="1601">
<p data-start="1580" data-end="1601">Penjelasan mendalam</p>
</li>
<li data-start="1602" data-end="1618">
<p data-start="1604" data-end="1618">Multi-mazhab</p>
</li>
<li data-start="1619" data-end="1663">
<p data-start="1621" data-end="1663">Unlimited tokens (diatur PRO_MAX_TOKENS)</p>
</li>
<li data-start="1664" data-end="1686">
<p data-start="1666" data-end="1686">Multi-device login</p>
</li>
<li data-start="1687" data-end="1707">
<p data-start="1689" data-end="1707">Prioritas server</p>
</li>
</ul>
<hr data-start="1709" data-end="1712">
<h1 data-start="1714" data-end="1760">🎤 <strong data-start="1719" data-end="1760">4. Pro Voice Mode (Voice → TTS Reply)</strong></h1>
<h3 data-start="1762" data-end="1774">Endpoint</h3>
<pre class="overflow-visible!" data-start="1775" data-end="1807"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/mutawwif/voice
</span></span></code></div></div></pre>
<h3 data-start="1809" data-end="1820">Headers</h3>
<pre class="overflow-visible!" data-start="1821" data-end="1896"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">Authorization: Bearer &lt;jwt_token&gt;</span></span><span>
</span><span><span class="hljs-section">Content-Type: multipart/form-data</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1898" data-end="1911">Form Data</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Key | Tipe | Contoh
-- | -- | --
audio | File (wav/webm/mp3) | "voice.webm"
lang | String | "id"

</div></div>
<h3 data-start="2037" data-end="2069">Example Request (JavaScript)</h3>
<pre class="overflow-visible!" data-start="2070" data-end="2293"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-keyword">const</span></span><span> fd = </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">FormData</span></span><span>();
fd.</span><span><span class="hljs-title function_">append</span></span><span>(</span><span><span class="hljs-string">"audio"</span></span><span>, blob, </span><span><span class="hljs-string">"voice.webm"</span></span><span>);
fd.</span><span><span class="hljs-title function_">append</span></span><span>(</span><span><span class="hljs-string">"lang"</span></span><span>, </span><span><span class="hljs-string">"id"</span></span><span>);

</span><span><span class="hljs-title function_">fetch</span></span><span>(</span><span><span class="hljs-string">"/api/mutawwif/voice"</span></span><span>, {
  </span><span><span class="hljs-attr">method</span></span><span>: </span><span><span class="hljs-string">"POST"</span></span><span>,
  </span><span><span class="hljs-attr">headers</span></span><span>: {
    </span><span><span class="hljs-string">"Authorization"</span></span><span>: </span><span><span class="hljs-string">"Bearer "</span></span><span> + token
  },
  </span><span><span class="hljs-attr">body</span></span><span>: fd
});
</span></span></code></div></div></pre>
<h3 data-start="2295" data-end="2315">Example Response</h3>
<pre class="overflow-visible!" data-start="2316" data-end="2431"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"reply"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Baik, berikut doa ketika melihat Ka'bah..."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"audio"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"data:audio/mpeg;base64,AAA..."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2433" data-end="2436">
<h1 data-start="2438" data-end="2487">🛒 <strong data-start="2443" data-end="2487">5. Shopify Webhook — Activate Pro Access</strong></h1>
<p data-start="2489" data-end="2567">Digunakan untuk mengaktifkan Mutawwif Pro otomatis setelah user membeli paket.</p>
<h3 data-start="2569" data-end="2581">Endpoint</h3>
<pre class="overflow-visible!" data-start="2582" data-end="2619"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-type">POST</span></span><span> </span><span><span class="hljs-regexp">/api/</span></span><span>shopify</span><span><span class="hljs-regexp">/webhook/</span></span><span>pro
</span></span></code></div></div></pre>
<h3 data-start="2621" data-end="2632">Headers</h3>
<pre class="overflow-visible!" data-start="2633" data-end="2704"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">X-Shopify-Topic: orders/paid</span></span><span>
</span><span><span class="hljs-section">X-Shopify-Hmac-Sha256: &lt;signature&gt;</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2706" data-end="2735">Shopify Payload (Example)</h3>
<pre class="overflow-visible!" data-start="2736" data-end="2855"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"customer"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"user@example.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"first_name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Ali"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"last_name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Hassan"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2857" data-end="2874">Server Action</h3>
<ul data-start="2875" data-end="3004">
<li data-start="2875" data-end="2894">
<p data-start="2877" data-end="2894">Verifikasi HMAC</p>
</li>
<li data-start="2895" data-end="2928">
<p data-start="2897" data-end="2928">Menandai user sebagai <strong data-start="2919" data-end="2926">Pro</strong></p>
</li>
<li data-start="2929" data-end="2960">
<p data-start="2931" data-end="2960">Menyimpan durasi ke MongoDB</p>
</li>
<li data-start="2961" data-end="3004">
<p data-start="2963" data-end="3004">Otomatis aktif 30 hari / sesuai pembelian</p>
</li>
</ul>
<hr data-start="3006" data-end="3009">
<h1 data-start="3011" data-end="3039">🔍 <strong data-start="3016" data-end="3039">6. Check Pro Status</strong></h1>
<h3 data-start="3041" data-end="3053">Endpoint</h3>
<pre class="overflow-visible!" data-start="3054" data-end="3090"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/mutawwif/check-pro
</span></span></code></div></div></pre>
<h3 data-start="3092" data-end="3100">Body</h3>
<pre class="overflow-visible!" data-start="3101" data-end="3146"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"user@example.com"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3148" data-end="3160">Response</h3>
<pre class="overflow-visible!" data-start="3161" data-end="3230"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"pro"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"expires_at"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-07-01T00:00:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3232" data-end="3235">
<h1 data-start="3237" data-end="3269">📦 <strong data-start="3242" data-end="3269">7. B2 Storage Endpoints</strong></h1>
<h2 data-start="3271" data-end="3309">📤 Upload File (used by Voice Mode)</h2>
<pre class="overflow-visible!" data-start="3310" data-end="3334"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/upload
</span></span></code></div></div></pre>
<h3 data-start="3336" data-end="3348">Response</h3>
<pre class="overflow-visible!" data-start="3349" data-end="3459"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"status"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"success"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"url"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"https://f003.backblazeb2.com/file/elysiango-storage/xyz.webm"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3461" data-end="3464">
<h2 data-start="3466" data-end="3484">🗑️ Delete File</h2>
<pre class="overflow-visible!" data-start="3485" data-end="3511"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">DELETE</span></span><span> </span><span><span class="hljs-operator">/</span></span><span>api</span><span><span class="hljs-operator">/</span></span><span><span class="hljs-keyword">delete</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3513" data-end="3521">Body</h3>
<pre class="overflow-visible!" data-start="3522" data-end="3562"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"fileName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"xyz.webm"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3564" data-end="3567">
<h1 data-start="3569" data-end="3602">🔐 <strong data-start="3574" data-end="3602">8. Error Response Format</strong></h1>
<p data-start="3604" data-end="3641">Semua error mengikuti RFC-7807 style:</p>
<pre class="overflow-visible!" data-start="3643" data-end="3788"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"error"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"code"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"RATE_LIMIT"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Daily limit reached for Basic Mode"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"timestamp"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-01-01T00:00:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
