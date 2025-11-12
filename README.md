# Affimart-
Affiliate marketing products and offers page marketing products and offers page
Affiliate marketing products and offers page<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Affimart — Where Smart Shopping Begins</title>
  <meta name="description" content="Affimart demo - Black & Gold Amazon-style affiliate homepage"/>
  <style>
    :root{
      --bg:#0b0b0b; /* deep black */
      --card:#0f0f10;
      --muted:#cfcfcf;
      --gold:#d4af37; /* gold */
      --accent:#ffd97a;
      --gap:14px;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    html,body{height:100%;margin:0;background:var(--bg);color:#fff}
    .app{display:flex;min-height:100vh;gap:var(--gap)}
    /* sidebar */
    .sidebar{width:240px;padding:20px;background:linear-gradient(180deg,#070707, #0f0f0f);box-shadow:0 4px 18px rgba(0,0,0,.6)}
    .logo{font-weight:700;font-size:22px;color:var(--gold);letter-spacing:1px}
    .tag{color:var(--muted);font-size:12px;margin-top:6px}
    .cats{margin-top:20px}
    .cats button{display:block;width:100%;text-align:left;padding:10px;border-radius:8px;border:0;background:transparent;color:var(--muted);margin-bottom:8px;cursor:pointer}
    .cats button.active{background:rgba(212,175,55,0.08);color:var(--gold)}
    /* main */
    .main{flex:1;padding:18px}
    .topbar{display:flex;align-items:center;gap:12px}
    .search{flex:1;display:flex;align-items:center;background:#111;padding:10px;border-radius:8px}
    .search input{flex:1;border:0;background:transparent;color:#fff;font-size:16px;outline:none}
    .hero{margin-top:18px;padding:28px;border-radius:10px;background:linear-gradient(90deg,rgba(212,175,55,0.06),transparent);display:flex;align-items:center;justify-content:space-between}
    .hero h1{margin:0;font-size:28px;color:var(--gold)}
    .hero p{margin:6px 0 0;color:var(--muted)}
    .featured{margin-top:18px}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px;margin-top:12px}
    .card{background:linear-gradient(180deg,var(--card),#121212);padding:12px;border-radius:10px;box-shadow:0 6px 20px rgba(0,0,0,.6)}
    .thumb{height:160px;background:#0b0b0b;border-radius:8px;display:flex;align-items:center;justify-content:center;margin-bottom:8px}
    .thumb img{max-width:100%;max-height:100%;object-fit:contain}
    .title{font-size:14px;color:#fff;margin-bottom:6px;min-height:40px}
    .meta{display:flex;justify-content:space-between;align-items:center;font-size:13px;color:var(--muted);margin-bottom:8px}
    .price{font-weight:700;color:var(--gold)}
    .btn{display:inline-block;padding:8px 12px;border-radius:8px;background:linear-gradient(180deg,var(--gold),#c89f30);color:#000;font-weight:700;text-decoration:none}
    .small{font-size:12px;color:var(--muted)}
    .controls{display:flex;gap:10px;align-items:center}
    .add-form{margin-top:18px;background:#0e0e0f;padding:12px;border-radius:8px}
    .add-form input, .add-form textarea{width:100%;padding:8px;margin-top:8px;border-radius:6px;border:1px solid #222;background:#060606;color:#fff}
    .badge{background:rgba(212,175,55,0.12);padding:4px 8px;border-radius:6px;color:var(--gold);font-weight:600}
    footer{margin-top:30px;color:var(--muted);font-size:13px}
    /* responsive */
    @media(max-width:900px){.sidebar{display:none}.app{flex-direction:column}.main{padding:12px}}
  </style>
</head>
<body>
  <div class="app">
    <aside class="sidebar">
      <div class="logo">AFFIMART</div>
      <div class="tag">Where Smart Shopping Begins</div>
      <div class="cats" id="categoryList">
        <!-- categories injected -->
      </div>
      <div style="margin-top:20px">
        <div class="small">Quick add (paste Amazon URL)</div>
        <div style="margin-top:8px"><input id="quickUrl" placeholder="https://www.amazon.com/dp/ASIN?tag=yourtag-20" style="width:100%;padding:8px;background:#060606;border:1px solid #222;border-radius:6px;color:#fff"/></div>
        <div style="margin-top:8px"><button id="quickAdd" class="btn" style="width:100%">Add Product</button></div>
        <div class="small" style="margin-top:8px;color:var(--muted)">Note: To auto-fetch title/image you need Amazon API or manual edit — this quick add will create a product card using the URL and ASIN.</div>
      </div>
    </aside><main class="main">
  <div class="topbar">
    <div class="logo" style="font-size:18px">AFFIMART</div>
    <div class="search">
      <input id="searchBox" placeholder="Search products, categories..." />
      <div style="width:8px"></div>
    </div>
    <div class="controls">
      <div class="badge">Black & Gold</div>
    </div>
  </div>

  <div class="hero">
    <div>
      <h1>Smart Shopping Starts Here</h1>
      <p class="small">Discover curated products across Portable Houses, Beauty, Fashion & Home — all with Amazon-backed deals.</p>
    </div>
    <div style="text-align:right">
      <div class="small">English • USA</div>
      <div style="height:40px"></div>
    </div>
  </div>

  <section class="featured">
    <h3 style="margin:0;color:var(--muted)">Featured Deals</h3>
    <div class="grid" id="productGrid">
      <!-- product cards injected here -->
    </div>
  </section>

  <div class="add-form" id="manualForm">
    <strong>Add / Edit Product (one-click import helper)</strong>
    <input id="p_url" placeholder="Amazon product URL (required)" />
    <input id="p_title" placeholder="Product title (optional)" />
    <input id="p_img" placeholder="Image URL (optional)" />
    <input id="p_price" placeholder="Price (optional)" />
    <input id="p_rating" placeholder="Rating (eg 4.5)" />
    <input id="p_reviews" placeholder="Reviews count" />
    <div style="display:flex;gap:8px;margin-top:8px"><button id="addManual" class="btn">Add to Store</button><button id="clearForm" class="btn" style="background:#333;color:#fff">Clear</button></div>
  </div>

  <footer>
    &copy; <strong>AFFIMART</strong> • Where Smart Shopping Begins • Affiliate disclosures apply.
  </footer>
</main>

  </div>  <script>
    // --- Basic demo data and utilities ---
    const AFFILIATE_TAG = 'khairwar7179-20'; // user's tag

    const categories = ['All','Portable Houses','Beauty','Fashion','Home & Kitchen','Electronics'];
    const sampleProducts = [
      // include the product URL user provided as first sample
      {
        url: 'https://www.amazon.com/HUGHEARTS-Portable-Prefabricated-Expandable-Warehouse/dp/B0CV5Y328Y?tag='+AFFILIATE_TAG,
        title: 'HUGHEARTS Portable Prefabricated Expandable Warehouse',
        img: '', // left blank: user can edit
        price: 'See on Amazon',
        rating: '4.2',
        reviews: '128'
      }
    ];

    // load more demo placeholders so each category can show items
    for(let i=0;i<48;i++){
      const cat = ['Portable Houses','Beauty','Fashion','Home & Kitchen','Electronics'][i%5];
      sampleProducts.push({
        url: 'https://www.amazon.com/?tag='+AFFILIATE_TAG,
        title: cat + ' Sample Product #' + (i+1),
        img: '',
        price: '$' + (9 + (i%90)),
        rating: (3.5 + (i%15)/10).toFixed(1),
        reviews: (50 + i*3).toString(),
        category: cat
      })
    }

    // render categories
    const catList = document.getElementById('categoryList');
    let activeCat = 'All';
    categories.forEach(c=>{
      const btn = document.createElement('button'); btn.textContent = c; btn.dataset.cat = c;
      if(c==='All') btn.classList.add('active');
      btn.addEventListener('click',()=>{document.querySelectorAll('.cats button').forEach(b=>b.classList.remove('active'));btn.classList.add('active');activeCat=c; renderProducts(true);})
      catList.appendChild(btn);
    });

    // simple product store
    let store = sampleProducts.map(p=>({...p,category:p.category||'Portable Houses'}));

    const grid = document.getElementById('productGrid');

    // helper to extract ASIN and ensure affiliate tag preserved
    function normalizeAmazonUrl(url){
      try{
        const u = new URL(url);
        // if tag missing, append
        if(!u.searchParams.get('tag')) u.searchParams.set('tag', AFFILIATE_TAG);
        return u.toString();
      }catch(e){return url}
    }

    function createCard(p){
      const aurl = normalizeAmazonUrl(p.url || 'https://www.amazon.com/?tag='+AFFILIATE_TAG);
      const card = document.createElement('div'); card.className='card';
      const thumb = document.createElement('div'); thumb.className='thumb';
      const img = document.createElement('img'); img.alt='product image';
      img.src = p.img || 'data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="300" height="200"><rect width="100%" height="100%" fill="%230a0a0a"/><text x="50%" y="50%" fill="%23cfcfcf" font-size="14" font-family="Arial" dominant-baseline="middle" text-anchor="middle">No Image</text></svg>';
      thumb.appendChild(img);
      const title = document.createElement('div'); title.className='title'; title.textContent = p.title || 'Untitled product';
      const meta = document.createElement('div'); meta.className='meta';
      const price = document.createElement('div'); price.className='price'; price.textContent = p.price || 'See on Amazon';
      const rating = document.createElement('div'); rating.className='small'; rating.textContent = (p.rating?('⭐ '+p.rating):'');
      meta.appendChild(price); meta.appendChild(rating);
      const rev = document.createElement('div'); rev.className='small'; rev.textContent = (p.reviews? p.reviews + ' reviews':'');
      const btn = document.createElement('a'); btn.className='btn'; btn.href=aurl; btn.target='_blank'; btn.rel='noopener noreferrer'; btn.textContent='Shop on Amazon';
      card.appendChild(thumb); card.appendChild(title); card.appendChild(meta); card.appendChild(rev); card.appendChild(document.createElement('div')).appendChild(btn);
      return card;
    }

    // render with chunking (simulate infinite scroll)
    let chunk = 0; const CHUNK_SIZE = 12;
    function renderProducts(reset){
      if(reset){grid.innerHTML=''; chunk=0}
      const filtered = store.filter(p=> activeCat==='All' ? true : (p.category===activeCat));
      const slice = filtered.slice(chunk*CHUNK_SIZE, (chunk+1)*CHUNK_SIZE);
      slice.forEach(p=>grid.appendChild(createCard(p)));
      chunk++;
    }

    // initial render
    renderProducts(true);

    // infinite scroll
    window.addEventListener('scroll', ()=>{
      if((window.innerHeight + window.pageYOffset) >= document.body.offsetHeight - 120){
        renderProducts(false);
      }
    });

    // quick add handling (creates a basic card from URL)
    document.getElementById('quickAdd').addEventListener('click', ()=>{
      const val = document.getElementById('quickUrl').value.trim();
      if(!val){alert('Paste Amazon product URL first');return}
      const normalized = normalizeAmazonUrl(val);
      const asinMatch = normalized.match(/\/dp\/([A-Z0-9]{10})/i) || normalized.match(/\/gp\/product\/([A-Z0-9]{10})/i);
      const title = asinMatch ? ('Amazon Product ' + asinMatch[1]) : 'Amazon Product';
      const p = {url:normalized,title:title,img:'',price:'See on Amazon',rating:'',reviews:'',category:activeCat==='All'?'Portable Houses':activeCat};
      store.unshift(p); grid.insertBefore(createCard(p), grid.firstChild);
      document.getElementById('quickUrl').value='';
    });

    // manual add form
    document.getElementById('addManual').addEventListener('click', ()=>{
      const url = document.getElementById('p_url').value.trim(); if(!url){alert('URL required');return}
      const p = {
        url: normalizeAmazonUrl(url),
        title: document.getElementById('p_title').value.trim() || 'Amazon Product',
        img: document.getElementById('p_img').value.trim() || '',
        price: document.getElementById('p_price').value.trim() || 'See on Amazon',
        rating: document.getElementById('p_rating').value.trim() || '',
        reviews: document.getElementById('p_reviews').value.trim() || '',
        category: activeCat==='All'?'Portable Houses':activeCat
      };
      store.unshift(p); grid.insertBefore(createCard(p), grid.firstChild);
      // clear inputs
      ['p_url','p_title','p_img','p_price','p_rating','p_reviews'].forEach(id=>document.getElementById(id).value='');
    });

    document.getElementById('clearForm').addEventListener('click', ()=>{['p_url','p_title','p_img','p_price','p_rating','p_reviews'].forEach(id=>document.getElementById(id).value='')});

    // search
    document.getElementById('searchBox').addEventListener('input', (e)=>{
      const q = e.target.value.toLowerCase(); grid.innerHTML='';
      const filtered = store.filter(p=> (p.title||'').toLowerCase().includes(q) || (p.category||'').toLowerCase().includes(q));
      filtered.slice(0,36).forEach(p=>grid.appendChild(createCard(p)));
    });

  </script></body>
</html>
