Welcome to the Agenti-ai-travel-and-chatbot wiki!

Welcome to the official documentation of the E2P Agentic Travel Planner + Support Bot.
This platform brings Agentic AI, LLM-powered travel planning, and a smart support assistant together in one modular, enterprise-ready architecture.


<html>
<body>
<!--StartFragment--><h1 data-start="539" data-end="556"><strong data-start="544" data-end="556">Overview</strong></h1>
<p data-start="558" data-end="630">The <strong data-start="562" data-end="593">E2P Agentic Travel Platform</strong> is a multi-agent system designed to:</p>
<h3 data-start="632" data-end="668">✈️ <strong data-start="639" data-end="668">1. Plan Travel End-to-End</strong></h3>
<ul data-start="669" data-end="827">
<li data-start="669" data-end="694">
<p data-start="671" data-end="694">Destination discovery</p>
</li>
<li data-start="695" data-end="727">
<p data-start="697" data-end="727">Multi-day itinerary creation</p>
</li>
<li data-start="728" data-end="749">
<p data-start="730" data-end="749">Hotel suggestions</p>
</li>
<li data-start="750" data-end="775">
<p data-start="752" data-end="775">Budget-aware planning</p>
</li>
<li data-start="776" data-end="827">
<p data-start="778" data-end="827">Personalized recommendations based on interests</p>
</li>
</ul>
<h3 data-start="829" data-end="867">💬 <strong data-start="836" data-end="867">2. Provide Customer Support</strong></h3>
<ul data-start="868" data-end="983">
<li data-start="868" data-end="887">
<p data-start="870" data-end="887">Refund policies</p>
</li>
<li data-start="888" data-end="907">
<p data-start="890" data-end="907">Booking changes</p>
</li>
<li data-start="908" data-end="923">
<p data-start="910" data-end="923">Travel FAQs</p>
</li>
<li data-start="924" data-end="951">
<p data-start="926" data-end="951">LLM-generated responses</p>
</li>
<li data-start="952" data-end="983">
<p data-start="954" data-end="983">Escalation to human support</p>
</li>
</ul>
<h3 data-start="985" data-end="1029">🔧 <strong data-start="992" data-end="1029">3. Run Locally or Deploy in Cloud</strong></h3>
<ul data-start="1030" data-end="1102">
<li data-start="1030" data-end="1049">
<p data-start="1032" data-end="1049">Works on laptop</p>
</li>
<li data-start="1050" data-end="1081">
<p data-start="1052" data-end="1081">Deployable to GCP/AWS/Azure</p>
</li>
<li data-start="1082" data-end="1102">
<p data-start="1084" data-end="1102">Built on FastAPI</p>
</li>
</ul>
<hr data-start="1104" data-end="1107">
<h1 data-start="1109" data-end="1131">🏗️ <strong data-start="1115" data-end="1131">Architecture</strong></h1>
<h3 data-start="1133" data-end="1155"><strong data-start="1137" data-end="1155">Key Components</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Description
-- | --
Travel Planner Agent | Generates itineraries, suggests destinations, uses tools
Support Agent | FAQ-based responses, LLM-powered
Tools Layer | Travel search, hotels, itinerary builder, FAQ search
LLM Client | Wrappers over OpenAI (or Vertex/Claude/local LLM)
Router | Routes request → correct agent
FastAPI Backend | REST endpoints for chat APIs
Data Layer | JSON knowledge & travel samples

</div></div>
<h3 data-start="1659" data-end="1679"><strong data-start="1663" data-end="1679">Technologies</strong></h3>
<ul data-start="1680" data-end="1811">
<li data-start="1680" data-end="1694">
<p data-start="1682" data-end="1694">Python 3.10+</p>
</li>
<li data-start="1695" data-end="1704">
<p data-start="1697" data-end="1704">FastAPI</p>
</li>
<li data-start="1705" data-end="1731">
<p data-start="1707" data-end="1731">OpenAI (plug-n-play LLM)</p>
</li>
<li data-start="1732" data-end="1742">
<p data-start="1734" data-end="1742">Pydantic</p>
</li>
<li data-start="1743" data-end="1764">
<p data-start="1745" data-end="1764">JSON knowledge base</p>
</li>
<li data-start="1765" data-end="1811">
<p data-start="1767" data-end="1811">Local or Cloud deployment (Docker supported)</p>
</li>
</ul>
<hr data-start="1813" data-end="1816">
<h1 data-start="1818" data-end="1846">📁 <strong data-start="1823" data-end="1846">Directory Structure</strong></h1>
<pre class="overflow-visible!" data-start="1848" data-end="2027"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>travel-agentic-ai/
├── README</span><span><span class="hljs-selector-class">.md</span></span><span>
├── requirements</span><span><span class="hljs-selector-class">.txt</span></span><span>
├── </span><span><span class="hljs-selector-class">.env</span></span><span><span class="hljs-selector-class">.example</span></span><span>
├── app/
│   ├── </span><span><span class="hljs-selector-tag">main</span></span><span><span class="hljs-selector-class">.py</span></span><span>
│   ├── core/
│   ├── schemas/
│   ├── tools/
│   ├── agents/
│   └── data/
</span></span></code></div></div></pre>
<p data-start="2029" data-end="2084">Each folder has a dedicated Wiki page (see side panel).</p>
<hr data-start="2086" data-end="2089">
<h1 data-start="2091" data-end="2108">🔥 <strong data-start="2096" data-end="2108">Features</strong></h1>
<h3 data-start="2110" data-end="2133"><strong data-start="2114" data-end="2133">Travel Planning</strong></h3>
<ul data-start="2134" data-end="2311">
<li data-start="2134" data-end="2195">
<p data-start="2136" data-end="2195">Extracts preferences (destination, date, budget, interests)</p>
</li>
<li data-start="2196" data-end="2228">
<p data-start="2198" data-end="2228">Searches destinations &amp; hotels</p>
</li>
<li data-start="2229" data-end="2270">
<p data-start="2231" data-end="2270">Creates day-wise structured itineraries</p>
</li>
<li data-start="2271" data-end="2311">
<p data-start="2273" data-end="2311">Supports family, couples, group travel</p>
</li>
</ul>
<h3 data-start="2313" data-end="2338"><strong data-start="2317" data-end="2338">Support Assistant</strong></h3>
<ul data-start="2339" data-end="2481">
<li data-start="2339" data-end="2364">
<p data-start="2341" data-end="2364">FAQ search (expandable)</p>
</li>
<li data-start="2365" data-end="2397">
<p data-start="2367" data-end="2397">Uses LLM for natural responses</p>
</li>
<li data-start="2398" data-end="2420">
<p data-start="2400" data-end="2420">Policy-aware replies</p>
</li>
<li data-start="2421" data-end="2451">
<p data-start="2423" data-end="2451">Fallback when answer unknown</p>
</li>
<li data-start="2452" data-end="2481">
<p data-start="2454" data-end="2481">Can escalate to human agent</p>
</li>
</ul>
<h3 data-start="2483" data-end="2503"><strong data-start="2487" data-end="2503">Agentic Core</strong></h3>
<ul data-start="2504" data-end="2572">
<li data-start="2504" data-end="2518">
<p data-start="2506" data-end="2518">Tool calling</p>
</li>
<li data-start="2519" data-end="2528">
<p data-start="2521" data-end="2528">Routing</p>
</li>
<li data-start="2529" data-end="2544">
<p data-start="2531" data-end="2544">LLM reasoning</p>
</li>
<li data-start="2545" data-end="2572">
<p data-start="2547" data-end="2572">Modularity for new agents</p>
</li>
</ul>
<hr data-start="2574" data-end="2577">
<h1 data-start="2579" data-end="2599">🚀 <strong data-start="2584" data-end="2599">Quick Start</strong></h1>
<h3 data-start="2601" data-end="2629"><strong data-start="2605" data-end="2629">Install dependencies</strong></h3>
<pre class="overflow-visible!" data-start="2630" data-end="2669"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">pip</span></span><span> install -r requirements.txt
</span></span></code></div></div></pre>
<h3 data-start="2671" data-end="2700"><strong data-start="2675" data-end="2700">Configure environment</strong></h3>
<p data-start="2701" data-end="2729">Copy <code data-start="2706" data-end="2720">.env.example</code> → <code data-start="2723" data-end="2729">.env</code></p>
<pre class="overflow-visible!" data-start="2731" data-end="2786"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">OPENAI_API_KEY</span></span><span>=your_key
</span><span><span class="hljs-attr">MODEL_NAME</span></span><span>=gpt-</span><span><span class="hljs-number">4.1</span></span><span>-mini
</span></span></code></div></div></pre>
<h3 data-start="2788" data-end="2810"><strong data-start="2792" data-end="2810">Run the server</strong></h3>
<pre class="overflow-visible!" data-start="2811" data-end="2848"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>uvicorn app.main:app </span><span><span class="hljs-comment">--reload</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2850" data-end="2853">
<h1 data-start="2855" data-end="2877">🧠 <strong data-start="2860" data-end="2877">API Endpoints</strong></h1>
<h3 data-start="2879" data-end="2899"><strong data-start="2883" data-end="2899">Health Check</strong></h3>
<pre class="overflow-visible!" data-start="2900" data-end="2919"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>GET /health
</span></span></code></div></div></pre>
<h3 data-start="2921" data-end="2949"><strong data-start="2925" data-end="2949">Travel Planner Agent</strong></h3>
<pre class="overflow-visible!" data-start="2950" data-end="2990"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/v1/chat/travel-planner
</span></span></code></div></div></pre>
<h4 data-start="2992" data-end="3010">Example Input</h4>
<pre class="overflow-visible!" data-start="3011" data-end="3380"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"session_id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"u123"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"user_message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Plan a 5-day trip to Singapore"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"context"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"preferences"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"origin"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Bengaluru"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"destination"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Singapore"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"start_date"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-12-20"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"end_date"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-12-25"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"max_budget"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">180000</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"travelers"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"interests"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"family"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"food"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"theme parks"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3382" data-end="3403"><strong data-start="3386" data-end="3403">Support Agent</strong></h3>
<pre class="overflow-visible!" data-start="3404" data-end="3437"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>POST /api/v1/chat/support
</span></span></code></div></div></pre>
<hr data-start="3439" data-end="3442">
<h1 data-start="3444" data-end="3474">🧩 <strong data-start="3449" data-end="3474">How to Add New Agents</strong></h1>
<p data-start="3476" data-end="3516">The system is designed to be extensible:</p>
<ol data-start="3518" data-end="3683">
<li data-start="3518" data-end="3566">
<p data-start="3521" data-end="3566">Create a file under <code data-start="3541" data-end="3566">app/agents/new_agent.py</code></p>
</li>
<li data-start="3567" data-end="3598">
<p data-start="3570" data-end="3598">Add tools under <code data-start="3586" data-end="3598">app/tools/</code></p>
</li>
<li data-start="3599" data-end="3632">
<p data-start="3602" data-end="3632">Register in <code data-start="3614" data-end="3632">agents/router.py</code></p>
</li>
<li data-start="3633" data-end="3656">
<p data-start="3636" data-end="3656">Add schema if needed</p>
</li>
<li data-start="3657" data-end="3683">
<p data-start="3660" data-end="3683">Expose new API endpoint</p>
</li>
</ol>
<p data-start="3685" data-end="3695">Example:</p>
<ul data-start="3696" data-end="3785">
<li data-start="3696" data-end="3713">
<p data-start="3698" data-end="3713">Payment Agent</p>
</li>
<li data-start="3714" data-end="3731">
<p data-start="3716" data-end="3731">Booking Agent</p>
</li>
<li data-start="3732" data-end="3758">
<p data-start="3734" data-end="3758">Price Comparison Agent</p>
</li>
<li data-start="3759" data-end="3785">
<p data-start="3761" data-end="3785">Flight Rebooking Agent</p>
</li>
</ul>
<hr data-start="3787" data-end="3790">
<h1 data-start="3792" data-end="3829">📚 <strong data-start="3797" data-end="3829">Extending the Knowledge Base</strong></h1>
<p data-start="3831" data-end="3849">Add new FAQ items:</p>
<pre class="overflow-visible!" data-start="3851" data-end="3879"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>app/data/faq_kb.json
</span></span></code></div></div></pre>
<p data-start="3881" data-end="3902">Add new destinations:</p>
<pre class="overflow-visible!" data-start="3904" data-end="3945"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>app/data/sample_destinations.json
</span></span></code></div></div></pre>
<p data-start="3947" data-end="3987">Replace mock data with real travel APIs:</p>
<ul data-start="3988" data-end="4039">
<li data-start="3988" data-end="4002">
<p data-start="3990" data-end="4002">Skyscanner</p>
</li>
<li data-start="4003" data-end="4014">
<p data-start="4005" data-end="4014">Amadeus</p>
</li>
<li data-start="4015" data-end="4023">
<p data-start="4017" data-end="4023">Kiwi</p>
</li>
<li data-start="4024" data-end="4039">
<p data-start="4026" data-end="4039">Booking.com</p>
</li>
</ul>
<hr data-start="4041" data-end="4044">
<h1 data-start="4046" data-end="4079">☁️ <strong data-start="4051" data-end="4079">Cloud Deployment Options</strong></h1>
<h3 data-start="4081" data-end="4116"><strong data-start="4085" data-end="4116">1. Docker + Cloud Run (GCP)</strong></h3>
<ul data-start="4117" data-end="4148">
<li data-start="4117" data-end="4126">
<p data-start="4119" data-end="4126">Fastest</p>
</li>
<li data-start="4127" data-end="4137">
<p data-start="4129" data-end="4137">Secure</p>
</li>
<li data-start="4138" data-end="4148">
<p data-start="4140" data-end="4148">Scalable</p>
</li>
</ul>
<h3 data-start="4150" data-end="4178"><strong data-start="4154" data-end="4178">2. Azure App Service</strong></h3>
<ul data-start="4179" data-end="4206">
<li data-start="4179" data-end="4206">
<p data-start="4181" data-end="4206">Direct FastAPI deployment</p>
</li>
</ul>
<h3 data-start="4208" data-end="4238"><strong data-start="4212" data-end="4238">3. AWS ECS / Lightsail</strong></h3>
<ul data-start="4239" data-end="4264">
<li data-start="4239" data-end="4264">
<p data-start="4241" data-end="4264">Container-based hosting</p>
</li>
</ul>
<h3 data-start="4266" data-end="4287"><strong data-start="4270" data-end="4287">4. Kubernetes</strong></h3>
<ul data-start="4288" data-end="4326">
<li data-start="4288" data-end="4326">
<p data-start="4290" data-end="4326">For enterprise multi-agent workloads</p>
</li>
</ul>
<p data-start="4328" data-end="4421">I can generate full <strong data-start="4348" data-end="4362">Dockerfile</strong>, <strong data-start="4364" data-end="4382">Cloud Run YAML</strong>, <strong data-start="4384" data-end="4408">GitHub Actions CI/CD</strong> if you want.</p>
<hr data-start="4423" data-end="4426">
<h1 data-start="4428" data-end="4444">🎯 <strong data-start="4433" data-end="4444">Roadmap</strong></h1>
<h3 data-start="4446" data-end="4479"><strong data-start="4450" data-end="4479">Phase 1 (Current Release)</strong></h3>
<p data-start="4480" data-end="4596">✔ Local agentic system<br data-start="4502" data-end="4505">
✔ Travel &amp; support agents<br data-start="4530" data-end="4533">
✔ JSON knowledge base<br data-start="4554" data-end="4557">
✔ LLM integration<br data-start="4574" data-end="4577">
✔ FastAPI backend</p>
<h3 data-start="4598" data-end="4613"><strong data-start="4602" data-end="4613">Phase 2</strong></h3>
<p data-start="4614" data-end="4767">⏳ Intent classification<br data-start="4637" data-end="4640">
⏳ Vector DB (Chroma/Pinecone)<br data-start="4669" data-end="4672">
⏳ Live API integrations<br data-start="4695" data-end="4698">
⏳ Booking recommendations<br data-start="4723" data-end="4726">
⏳ Multi-agent orchestration (LangGraph)</p>
<h3 data-start="4769" data-end="4784"><strong data-start="4773" data-end="4784">Phase 3</strong></h3>
<p data-start="4785" data-end="4893">⏳ Mobile app<br data-start="4797" data-end="4800">
⏳ E2P commercial SaaS release<br data-start="4829" data-end="4832">
⏳ Partner integrations<br data-start="4854" data-end="4857">
⏳ User analytics &amp; personalization</p>
<hr data-start="4895" data-end="4898">
<h1 data-start="4900" data-end="4916">🏆 <strong data-start="4905" data-end="4916">Credits</strong></h1>
<p data-start="4918" data-end="4971">Built by <strong data-start="4927" data-end="4937">Kranti</strong>,<br data-start="4938" data-end="4941">
21+ years expert architect in:</p>
<ul data-start="4973" data-end="5068">
<li data-start="4973" data-end="4986">
<p data-start="4975" data-end="4986">Data &amp; AI</p>
</li>
<li data-start="4987" data-end="4994">
<p data-start="4989" data-end="4994">GCP</p>
</li>
<li data-start="4995" data-end="5014">
<p data-start="4997" data-end="5014">Agentic systems</p>
</li>
<li data-start="5015" data-end="5042">
<p data-start="5017" data-end="5042">Enterprise cloud design</p>
</li>
<li data-start="5043" data-end="5068">
<p data-start="5045" data-end="5068">Modern data platforms</p></li></ul><!--EndFragment-->
</body>
</html>