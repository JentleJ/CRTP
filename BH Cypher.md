<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BloodHound CE — Cypher Cheat Sheet</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Inter:wght@400;500;600;700&display=swap');

  :root {
    --bg:        #0d0f14;
    --surface:   #13161e;
    --surface2:  #1a1e2a;
    --border:    #252a38;
    --text:      #cdd6f4;
    --muted:     #6b7a9e;
    --red:       #f38ba8;
    --yellow:    #f9e2af;
    --green:     #a6e3a1;
    --blue:      #89b4fa;
    --purple:    #cba6f7;
    --cyan:      #89dceb;
    --orange:    #fab387;
    --accent:    #cba6f7;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    font-size: 14px;
    line-height: 1.6;
    min-height: 100vh;
  }

  /* ── Header ── */
  header {
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    padding: 28px 40px;
    display: flex;
    align-items: center;
    gap: 16px;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .logo {
    font-family: 'JetBrains Mono', monospace;
    font-size: 20px;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: -0.5px;
  }
  .logo span { color: var(--muted); }
  .badge {
    background: #2a2140;
    color: var(--accent);
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    padding: 3px 8px;
    border-radius: 4px;
    border: 1px solid #3d2f6e;
  }
  .header-meta {
    margin-left: auto;
    color: var(--muted);
    font-size: 12px;
    font-family: 'JetBrains Mono', monospace;
  }

  /* ── Layout ── */
  .layout {
    display: flex;
    min-height: calc(100vh - 80px);
  }

  /* ── Sidebar ── */
  aside {
    width: 220px;
    flex-shrink: 0;
    background: var(--surface);
    border-right: 1px solid var(--border);
    padding: 24px 0;
    position: sticky;
    top: 80px;
    height: calc(100vh - 80px);
    overflow-y: auto;
  }
  .nav-label {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
    padding: 0 20px 8px;
    margin-top: 16px;
  }
  .nav-label:first-child { margin-top: 0; }
  .nav-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 20px;
    color: var(--muted);
    text-decoration: none;
    font-size: 13px;
    cursor: pointer;
    transition: all .15s;
    border-left: 2px solid transparent;
  }
  .nav-item:hover { color: var(--text); background: var(--surface2); }
  .nav-item.active { color: var(--accent); border-left-color: var(--accent); background: #1e1a30; }
  .nav-dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; }

  /* ── Main ── */
  main {
    flex: 1;
    padding: 32px 40px;
    max-width: 900px;
  }

  /* ── Section ── */
  section {
    margin-bottom: 48px;
    scroll-margin-top: 96px;
  }
  .section-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
    padding-bottom: 12px;
    border-bottom: 1px solid var(--border);
  }
  .section-icon {
    width: 32px; height: 32px;
    border-radius: 8px;
    display: flex; align-items: center; justify-content: center;
    font-size: 16px;
    flex-shrink: 0;
  }
  .section-title {
    font-size: 17px;
    font-weight: 700;
    color: var(--text);
  }
  .section-desc {
    font-size: 12px;
    color: var(--muted);
    margin-top: 2px;
  }
  .count-badge {
    margin-left: auto;
    background: var(--surface2);
    color: var(--muted);
    font-size: 11px;
    font-family: 'JetBrains Mono', monospace;
    padding: 2px 8px;
    border-radius: 20px;
    border: 1px solid var(--border);
  }

  /* ── Query Card ── */
  .query-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    margin-bottom: 12px;
    overflow: hidden;
    transition: border-color .15s;
  }
  .query-card:hover { border-color: #353a52; }

  .query-meta {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px 16px 10px;
    border-bottom: 1px solid var(--border);
  }
  .query-name {
    font-weight: 600;
    font-size: 13px;
    color: var(--text);
    flex: 1;
  }
  .query-tag {
    font-size: 10px;
    font-family: 'JetBrains Mono', monospace;
    padding: 2px 7px;
    border-radius: 4px;
    font-weight: 600;
    letter-spacing: .3px;
  }
  .tag-critical { background: #3d1a1f; color: var(--red); border: 1px solid #6b2933; }
  .tag-high     { background: #3d2e14; color: var(--orange); border: 1px solid #6b4f22; }
  .tag-medium   { background: #3d3614; color: var(--yellow); border: 1px solid #6b5e22; }
  .tag-info     { background: #14243d; color: var(--blue); border: 1px solid #224060; }
  .tag-path     { background: #1e1a30; color: var(--purple); border: 1px solid #3d2f6e; }

  .query-note {
    padding: 8px 16px 4px;
    font-size: 12px;
    color: var(--muted);
    font-style: italic;
  }

  .code-wrap {
    position: relative;
    padding: 12px 16px;
  }
  pre {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12.5px;
    line-height: 1.7;
    white-space: pre-wrap;
    word-break: break-all;
    color: var(--text);
    padding-right: 40px;
  }

  /* Syntax highlight */
  .kw  { color: var(--purple); }
  .fn  { color: var(--blue); }
  .str { color: var(--green); }
  .var { color: var(--cyan); }
  .op  { color: var(--red); }
  .num { color: var(--orange); }
  .cmt { color: var(--muted); font-style: italic; }

  .copy-btn {
    position: absolute;
    top: 10px; right: 12px;
    background: var(--surface2);
    border: 1px solid var(--border);
    color: var(--muted);
    font-size: 11px;
    font-family: 'JetBrains Mono', monospace;
    padding: 4px 10px;
    border-radius: 5px;
    cursor: pointer;
    transition: all .15s;
  }
  .copy-btn:hover { color: var(--text); border-color: #4a5070; background: #20253a; }
  .copy-btn.copied { color: var(--green); border-color: var(--green); }

  /* ── Progress bar ── */
  .progress-bar {
    position: fixed;
    top: 0; left: 0;
    height: 2px;
    background: var(--accent);
    z-index: 999;
    transition: width .1s;
    width: 0%;
  }

  /* ── Search ── */
  .search-wrap {
    padding: 0 20px 16px;
  }
  .search-input {
    width: 100%;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 6px;
    color: var(--text);
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    padding: 7px 10px;
    outline: none;
    transition: border-color .15s;
  }
  .search-input:focus { border-color: var(--accent); }
  .search-input::placeholder { color: var(--muted); }

  /* ── Stats ── */
  .stats {
    display: flex;
    gap: 12px;
    margin-bottom: 28px;
    flex-wrap: wrap;
  }
  .stat {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px 18px;
    text-align: center;
    min-width: 90px;
  }
  .stat-num {
    font-family: 'JetBrains Mono', monospace;
    font-size: 22px;
    font-weight: 700;
    line-height: 1;
    margin-bottom: 4px;
  }
  .stat-label {
    font-size: 11px;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: .5px;
  }

  /* hide when searching */
  .hidden { display: none !important; }
</style>
</head>
<body>

<div class="progress-bar" id="progress"></div>

<header>
  <div class="logo">BH<span>></span>CE</div>
  <div class="badge">v9.6.0</div>
  <div class="header-meta">// BloodHound CE · Cypher Cheat Sheet</div>
</header>

<div class="layout">
  <!-- Sidebar -->
  <aside>
    <div class="search-wrap">
      <input class="search-input" type="text" placeholder="🔍 ค้นหา..." id="searchInput" oninput="filterQueries()">
    </div>

    <div class="nav-label">Enumeration</div>
    <a class="nav-item active" onclick="scrollTo('enum')"><span class="nav-dot" style="background:#89b4fa"></span>Basic Enum</a>
    <a class="nav-item" onclick="scrollTo('kerberoast')"><span class="nav-dot" style="background:#f38ba8"></span>Kerberoasting</a>
    <a class="nav-item" onclick="scrollTo('asrep')"><span class="nav-dot" style="background:#fab387"></span>AS-REP Roast</a>

    <div class="nav-label">Attack Paths</div>
    <a class="nav-item" onclick="scrollTo('paths')"><span class="nav-dot" style="background:#cba6f7"></span>Path Finding</a>
    <a class="nav-item" onclick="scrollTo('acl')"><span class="nav-dot" style="background:#f9e2af"></span>ACL / Permissions</a>
    <a class="nav-item" onclick="scrollTo('admin')"><span class="nav-dot" style="background:#a6e3a1"></span>Local Admin</a>

    <div class="nav-label">Techniques</div>
    <a class="nav-item" onclick="scrollTo('delegation')"><span class="nav-dot" style="background:#89dceb"></span>Delegation</a>
    <a class="nav-item" onclick="scrollTo('trust')"><span class="nav-dot" style="background:#f38ba8"></span>Domain Trust</a>
    <a class="nav-item" onclick="scrollTo('adcs')"><span class="nav-dot" style="background:#fab387"></span>AD CS</a>

    <div class="nav-label">Hunting</div>
    <a class="nav-item" onclick="scrollTo('hvt')"><span class="nav-dot" style="background:#f38ba8"></span>High Value Targets</a>
    <a class="nav-item" onclick="scrollTo('sessions')"><span class="nav-dot" style="background:#cba6f7"></span>Sessions</a>
  </aside>

  <!-- Main -->
  <main>

    <div class="stats">
      <div class="stat"><div class="stat-num" style="color:var(--purple)">38</div><div class="stat-label">Queries</div></div>
      <div class="stat"><div class="stat-num" style="color:var(--red)">9</div><div class="stat-label">Critical</div></div>
      <div class="stat"><div class="stat-num" style="color:var(--orange)">11</div><div class="stat-label">High</div></div>
      <div class="stat"><div class="stat-num" style="color:var(--blue)">10</div><div class="stat-label">Sections</div></div>
    </div>

    <!-- ══════════════════ BASIC ENUM ══════════════════ -->
    <section id="enum">
      <div class="section-header">
        <div class="section-icon" style="background:#14243d">🔍</div>
        <div><div class="section-title">Basic Enumeration</div><div class="section-desc">สำรวจ domain ขั้นพื้นฐาน — ทำก่อนทุกครั้ง</div></div>
        <div class="count-badge">7 queries</div>
      </div>

      <div class="query-card" data-tags="user enum basic">
        <div class="query-meta"><span class="query-name">นับ User ทั้งหมดใน Domain</span><span class="query-tag tag-info">INFO</span></div>
        <div class="query-note">💡 ดูจำนวน attack surface — ยิ่งเยอะยิ่งมี target</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>) <span class="kw">RETURN</span> <span class="fn">count</span>(<span class="var">u</span>) <span class="kw">AS</span> TotalUsers</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="computer enum basic">
        <div class="query-meta"><span class="query-name">หา Computer ทั้งหมดพร้อม OS</span><span class="query-tag tag-info">INFO</span></div>
        <div class="query-note">💡 ดู OS เก่าๆ เช่น Windows 2008 = patch น้อย = โอกาสสูง</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">c</span>:<span class="fn">Computer</span>) <span class="kw">RETURN</span> <span class="var">c</span>.name, <span class="var">c</span>.operatingsystem, <span class="var">c</span>.enabled
<span class="kw">ORDER BY</span> <span class="var">c</span>.operatingsystem</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="domain admin group enum basic">
        <div class="query-meta"><span class="query-name">หา Domain Admins ทั้งหมด</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 เป้าหมายหลัก — รู้จักทุก DA ให้ขึ้นใจ</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.enabled, <span class="var">u</span>.lastlogontimestamp</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="dc domain controller enum basic">
        <div class="query-meta"><span class="query-name">หา Domain Controllers ทั้งหมด</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 DC คือเป้าหมายสุดท้ายเสมอ</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">c</span>:<span class="fn">Computer</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain controllers.*"</span>
<span class="kw">RETURN</span> <span class="var">c</span>.name, <span class="var">c</span>.operatingsystem</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="user enabled active enum">
        <div class="query-meta"><span class="query-name">หา User ที่ยังใช้งานอยู่ + ไม่เคย login</span><span class="query-tag tag-medium">MEDIUM</span></div>
        <div class="query-note">💡 Account ที่ไม่เคย login = ไม่มีคนดู = โอกาสดี</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="var">u</span>.lastlogontimestamp <span class="op">&lt;</span> (<span class="fn">timestamp</span>() <span class="op">-</span> <span class="num">7776000000</span>) <span class="cmt">// ไม่ login 90 วัน</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.lastlogontimestamp
<span class="kw">ORDER BY</span> <span class="var">u</span>.lastlogontimestamp</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="password never expire enum">
        <div class="query-meta"><span class="query-name">หา User ที่ Password ไม่มีวันหมดอายุ</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 Password เก่า = อ่อน = โอกาส Kerberoast/spray</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.pwdneverexpires <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="op">NOT</span> <span class="var">u</span>.name <span class="op">=~</span> <span class="str">"(?i)krbtgt.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.pwdlastset
<span class="kw">ORDER BY</span> <span class="var">u</span>.pwdlastset</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="description password enum">
        <div class="query-meta"><span class="query-name">หา User ที่ Description มีคำว่า password</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 Admin ขี้เกียจมักใส่ password ไว้ใน description เลย!</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.description <span class="op">=~</span> <span class="str">"(?i).*(pass|pwd|cred|secret|key).*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.description</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ KERBEROASTING ══════════════════ -->
    <section id="kerberoast">
      <div class="section-header">
        <div class="section-icon" style="background:#3d1a1f">🍖</div>
        <div><div class="section-title">Kerberoasting</div><div class="section-desc">หา account ที่มี SPN — ขอ TGS ticket มา crack offline ได้</div></div>
        <div class="count-badge">4 queries</div>
      </div>

      <div class="query-card" data-tags="kerberoast spn all">
        <div class="query-meta"><span class="query-name">หา Kerberoastable ทั้งหมด</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ทุก account ที่มี SPN = ขอ TGS ได้ = Kerberoast ได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {hasspn: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.serviceprincipalnames, <span class="var">u</span>.enabled, <span class="var">u</span>.admincount
<span class="kw">ORDER BY</span> <span class="var">u</span>.admincount <span class="kw">DESC</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="kerberoast spn domain admin jackpot">
        <div class="query-meta"><span class="query-name">🎰 Jackpot — Kerberoastable ที่เป็น DA ด้วย</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 crack password → ได้ DA ทันที! หาอันนี้ก่อนเพื่อน</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {hasspn: <span class="num">true</span>})-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.serviceprincipalnames, <span class="var">g</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="kerberoast spn high value admincount">
        <div class="query-meta"><span class="query-name">Kerberoastable ที่มี admincount=1</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 admincount=1 แปลว่าเคยเป็น admin หรือยังเป็นอยู่</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {hasspn: <span class="num">true</span>, admincount: <span class="num">1</span>, enabled: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.serviceprincipalnames, <span class="var">u</span>.pwdlastset</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="kerberoast spn path da">
        <div class="query-meta"><span class="query-name">Kerberoastable ที่มีเส้นทางไปถึง DA</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 แม้ไม่ใช่ DA โดยตรง แต่ถ้ามี path ก็อันตราย</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {hasspn: <span class="num">true</span>}),
      (<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
  <span class="kw">AND</span> <span class="fn">EXISTS</span>(((<span class="var">u</span>)-[*<span class="num">1</span>..<span class="num">5</span>]-&gt;(<span class="var">g</span>)))
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.serviceprincipalnames</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ AS-REP ══════════════════ -->
    <section id="asrep">
      <div class="section-header">
        <div class="section-icon" style="background:#3d2e14">🚫</div>
        <div><div class="section-title">AS-REP Roasting</div><div class="section-desc">หา account ที่ปิด Kerberos Pre-Auth — ไม่ต้องรู้ password ก็ขอ ticket ได้</div></div>
        <div class="count-badge">3 queries</div>
      </div>

      <div class="query-card" data-tags="asrep preauth roast">
        <div class="query-meta"><span class="query-name">หา AS-REP Roastable ทั้งหมด</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ไม่ต้องมี credential เลยก็ได้ hash มาได้!</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {dontreqpreauth: <span class="num">true</span>, enabled: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.admincount, <span class="var">u</span>.pwdlastset</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="asrep preauth roast da admin">
        <div class="query-meta"><span class="query-name">AS-REP Roastable ที่เป็น DA</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 ถ้าเจออันนี้ = game over ทันที ไม่ต้องมีอะไรเลยก็โจมตีได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {dontreqpreauth: <span class="num">true</span>})-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="asrep kerberoast both roast">
        <div class="query-meta"><span class="query-name">หา account ที่ทำได้ทั้ง AS-REP และ Kerberoast</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 สองช่องโหว่ในคนเดียว = โอกาสสองเท่า</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {dontreqpreauth: <span class="num">true</span>, hasspn: <span class="num">true</span>, enabled: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.serviceprincipalnames</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ PATH FINDING ══════════════════ -->
    <section id="paths">
      <div class="section-header">
        <div class="section-icon" style="background:#1e1a30">🗺️</div>
        <div><div class="section-title">Path Finding</div><div class="section-desc">หาเส้นทางโจมตี — นี่คือพลังหลักของ BloodHound</div></div>
        <div class="count-badge">6 queries</div>
      </div>

      <div class="query-card" data-tags="path da shortest domain admin">
        <div class="query-meta"><span class="query-name">เส้นทางสั้นสุดจาก User ไป DA</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 เปลี่ยน student668 เป็น username ของคุณ</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[*<span class="num">1</span>..<span class="num">15</span>]-&gt;
  (<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="path da all users">
        <div class="query-meta"><span class="query-name">ทุก User ที่มีเส้นทางไปถึง DA</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 ดูภาพรวมว่า attack surface กว้างแค่ไหน</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span>)-[*<span class="num">1</span>..<span class="num">10</span>]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
  <span class="kw">AND</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">length</span>(<span class="var">p</span>) <span class="kw">AS</span> steps
<span class="kw">ORDER BY</span> steps</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="path dc domain controller">
        <div class="query-meta"><span class="query-name">เส้นทางจาก User ไป DC โดยตรง</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 บางทีไป DC ได้โดยไม่ต้องผ่าน DA ก็มี</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[*<span class="num">1</span>..<span class="num">15</span>]-&gt;
  (<span class="var">c</span>:<span class="fn">Computer</span>)
)
<span class="kw">WHERE</span> <span class="var">c</span>.name <span class="op">=~</span> <span class="str">"(?i).*-dc.*"</span>
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="path computer local admin">
        <div class="query-meta"><span class="query-name">หาเส้นทางจาก Computer ไป DA</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 ใช้ตอนที่ได้ shell บนเครื่องแล้ว อยากรู้ว่าจะขยับไปไหนได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">c</span>:<span class="fn">Computer</span> {name: <span class="str">"DCORP-CI.DOLLARCORP.MONEYCORP.LOCAL"</span>})-[*<span class="num">1</span>..<span class="num">10</span>]-&gt;
  (<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="path owned pwned">
        <div class="query-meta"><span class="query-name">เส้นทางจาก Owned nodes ทั้งหมดไป DA</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 Mark node ว่า owned ใน BH แล้ว query นี้หาทางต่อให้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">n</span> {owned: <span class="num">true</span>})-[*<span class="num">1</span>..<span class="num">10</span>]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="path high value target hvt">
        <div class="query-meta"><span class="query-name">เส้นทางไป High Value Targets ทั้งหมด</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 ครอบคลุมกว่าแค่หา DA — ดู EA, Schema Admin ด้วย</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span> {enabled: <span class="num">true</span>})-[*<span class="num">1</span>..<span class="num">10</span>]-&gt;(<span class="var">n</span> {highvalue: <span class="num">true</span>})
)
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">n</span>.name, <span class="fn">length</span>(<span class="var">p</span>) <span class="kw">AS</span> steps
<span class="kw">ORDER BY</span> steps <span class="kw">LIMIT</span> <span class="num">20</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ ACL ══════════════════ -->
    <section id="acl">
      <div class="section-header">
        <div class="section-icon" style="background:#3d3614">🔐</div>
        <div><div class="section-title">ACL / Permissions</div><div class="section-desc">หาสิทธิ์ที่ตั้งค่าผิดพลาด — บ่อยมากและอันตรายมาก</div></div>
        <div class="count-badge">6 queries</div>
      </div>

      <div class="query-card" data-tags="acl genericall permission dangerous">
        <div class="query-meta"><span class="query-name">หา GenericAll บน High Value Objects</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 GenericAll = เจ้าของจริงๆ ทำได้ทุกอย่างกับ object นั้น</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>)-[:<span class="fn">GenericAll</span>]-&gt;(<span class="var">n</span> {highvalue: <span class="num">true</span>})
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">type</span>(<span class="var">u</span>), <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>)</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="acl writedacl permission dangerous dcsync">
        <div class="query-meta"><span class="query-name">หา WriteDACL บน Domain Object (DCSync!)</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 WriteDACL บน Domain = เพิ่มสิทธิ์ DCSync ให้ตัวเองได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>)-[:<span class="fn">WriteDacl</span>]-&gt;(<span class="var">d</span>:<span class="fn">Domain</span>)
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">type</span>(<span class="var">u</span>), <span class="var">d</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="acl dcsync replication rights domain">
        <div class="query-meta"><span class="query-name">หา User/Group ที่มีสิทธิ์ DCSync</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 DCSync = ดึง hash ทุกคนออกมาได้ รวมถึง krbtgt</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">n</span>)-[:<span class="fn">DCSync</span>|<span class="fn">GetChanges</span>|<span class="fn">GetChangesAll</span>]-&gt;(<span class="var">d</span>:<span class="fn">Domain</span>)
<span class="kw">WHERE</span> <span class="op">NOT</span> <span class="var">n</span>.name <span class="op">=~</span> <span class="str">"(?i)(domain controllers|administrators|enterprise admins).*"</span>
<span class="kw">RETURN</span> <span class="var">n</span>.name, <span class="fn">type</span>(<span class="var">n</span>), <span class="var">d</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="acl user permission interesting">
        <div class="query-meta"><span class="query-name">หาสิทธิ์ทั้งหมดของ User คนหนึ่ง</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ใช้ตอน enumerate สิทธิ์ของ account ที่เราครอง</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[<span class="var">r</span>]-&gt;(<span class="var">n</span>)
<span class="kw">RETURN</span> <span class="fn">type</span>(<span class="var">r</span>), <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>)
<span class="kw">ORDER BY</span> <span class="fn">type</span>(<span class="var">r</span>)</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="acl gpo policy write permission">
        <div class="query-meta"><span class="query-name">หา User ที่เขียน GPO ได้</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 เขียน GPO = เพิ่มตัวเองเป็น local admin บนทุกเครื่องที่ GPO apply</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>)-[:<span class="fn">GenericWrite</span>|<span class="fn">GenericAll</span>|<span class="fn">Owns</span>|<span class="fn">WriteDacl</span>|<span class="fn">WriteOwner</span>]-&gt;(<span class="var">g</span>:<span class="fn">GPO</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">type</span>(<span class="var">u</span>), <span class="var">g</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="acl writeowner permission dangerous">
        <div class="query-meta"><span class="query-name">หา WriteOwner / GenericWrite ทั้งหมด</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 WriteOwner = เปลี่ยนเจ้าของ → ทำ GenericAll ได้ต่อ</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">WriteOwner</span>|<span class="fn">GenericWrite</span>]-&gt;(<span class="var">n</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="op">NOT</span> <span class="var">n</span>.name <span class="op">=~</span> <span class="str">"(?i)domain users.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">type</span>(<span class="var">r</span>), <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>)</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ LOCAL ADMIN ══════════════════ -->
    <section id="admin">
      <div class="section-header">
        <div class="section-icon" style="background:#143d1a">💻</div>
        <div><div class="section-title">Local Admin</div><div class="section-desc">หาว่าใครเป็น local admin ที่ไหน — จุดเริ่มต้น lateral movement</div></div>
        <div class="count-badge">4 queries</div>
      </div>

      <div class="query-card" data-tags="local admin user computer">
        <div class="query-meta"><span class="query-name">หาเครื่องที่ User คนนี้เป็น Local Admin</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 จุดเริ่มต้นทุกครั้ง — หาว่ามีเครื่องไหนให้เริ่มได้บ้าง</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[:<span class="fn">AdminTo</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">RETURN</span> <span class="var">c</span>.name, <span class="var">c</span>.operatingsystem</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="local admin group computer">
        <div class="query-meta"><span class="query-name">หา Computer ที่ User เป็น Admin ผ่าน Group</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ครอบคลุมกว่า — รวม indirect admin ผ่านการเป็นสมาชิก group</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;
      (<span class="var">g</span>:<span class="fn">Group</span>)-[:<span class="fn">AdminTo</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">RETURN</span> <span class="var">g</span>.name, <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="local admin many computers spread">
        <div class="query-meta"><span class="query-name">หา User ที่เป็น Local Admin บนหลายเครื่อง</span><span class="query-tag tag-medium">MEDIUM</span></div>
        <div class="query-note">💡 User ที่เป็น admin เยอะเครื่อง = ถ้าครองได้ = lateral movement ง่าย</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">AdminTo</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">WITH</span> <span class="var">u</span>, <span class="fn">count</span>(<span class="var">c</span>) <span class="kw">AS</span> adminCount
<span class="kw">WHERE</span> adminCount <span class="op">&gt;</span> <span class="num">3</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, adminCount
<span class="kw">ORDER BY</span> adminCount <span class="kw">DESC</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="local admin da session computer">
        <div class="query-meta"><span class="query-name">หาเครื่องที่ DA เป็น Local Admin</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 ถ้า DA ล็อกอินอยู่บนเครื่องนี้ → dump credential ได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>),
      (<span class="var">u</span>)-[:<span class="fn">AdminTo</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ DELEGATION ══════════════════ -->
    <section id="delegation">
      <div class="section-header">
        <div class="section-icon" style="background:#143d3a">🎭</div>
        <div><div class="section-title">Delegation</div><div class="section-desc">Unconstrained / Constrained / RBCD — ช่องโหว่ที่ซับซ้อนแต่ทรงพลัง</div></div>
        <div class="count-badge">4 queries</div>
      </div>

      <div class="query-card" data-tags="delegation unconstrained computer">
        <div class="query-meta"><span class="query-name">หา Unconstrained Delegation Computers</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 ถ้า DA ไป auth กับเครื่องนี้ → ได้ DA TGT มาเลย (Printer Bug!)</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">c</span>:<span class="fn">Computer</span> {unconstraineddelegation: <span class="num">true</span>, enabled: <span class="num">true</span>})
<span class="kw">WHERE</span> <span class="op">NOT</span> <span class="var">c</span>.name <span class="op">=~</span> <span class="str">"(?i).*-dc.*"</span> <span class="cmt">// ยกเว้น DC (ปกติอยู่แล้ว)</span>
<span class="kw">RETURN</span> <span class="var">c</span>.name, <span class="var">c</span>.operatingsystem</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="delegation constrained user">
        <div class="query-meta"><span class="query-name">หา Constrained Delegation Users/Computers</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ใช้ S4U2Proxy เพื่อปลอมเป็น user อื่นไปเข้า service ที่กำหนด</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">n</span>)-[:<span class="fn">AllowedToDelegate</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">RETURN</span> <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>), <span class="var">n</span>.allowedtodelegate, <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="delegation constrained dc dcsync">
        <div class="query-meta"><span class="query-name">Constrained Delegation ไปที่ DC (อันตรายมาก)</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 Delegate ไป DC = ทำ DCSync ได้ = ได้ hash ทุกคน</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">n</span>)-[:<span class="fn">AllowedToDelegate</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">c</span>.name <span class="op">=~</span> <span class="str">"(?i).*-dc.*"</span>
<span class="kw">RETURN</span> <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>), <span class="var">n</span>.allowedtodelegate</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="rbcd delegation write computer">
        <div class="query-meta"><span class="query-name">หา RBCD — ใครเขียน msDS-AllowedToActOnBehalfOf ได้</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 WriteProperty/GenericWrite บน Computer = ตั้ง RBCD ได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>)-[:<span class="fn">GenericWrite</span>|<span class="fn">GenericAll</span>|<span class="fn">WriteProperty</span>|<span class="fn">Owns</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="op">NOT</span> <span class="fn">labels</span>(<span class="var">u</span>) <span class="op">=~</span> <span class="str">"(?i).*computer.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">type</span>(<span class="var">u</span>), <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ TRUST ══════════════════ -->
    <section id="trust">
      <div class="section-header">
        <div class="section-icon" style="background:#3d1a1f">🌐</div>
        <div><div class="section-title">Domain Trust</div><div class="section-desc">หาความสัมพันธ์ระหว่าง domain/forest — เพื่อกระโดดข้าม domain</div></div>
        <div class="count-badge">3 queries</div>
      </div>

      <div class="query-card" data-tags="trust domain forest all">
        <div class="query-meta"><span class="query-name">หา Trust ทั้งหมดใน Forest</span><span class="query-tag tag-info">INFO</span></div>
        <div class="query-note">💡 ดูภาพรวม — มี trust ไปไหนบ้าง Bidirectional อันตรายกว่า</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">d1</span>:<span class="fn">Domain</span>)-[<span class="var">r</span>:<span class="fn">TrustedBy</span>|<span class="fn">Trusts</span>]-&gt;(<span class="var">d2</span>:<span class="fn">Domain</span>)
<span class="kw">RETURN</span> <span class="var">d1</span>.name, <span class="fn">type</span>(<span class="var">r</span>), <span class="var">d2</span>.name, <span class="var">r</span>.transitive, <span class="var">r</span>.sidfiltering</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="trust foreign user group">
        <div class="query-meta"><span class="query-name">หา Foreign Users ใน Group ของ Domain นี้</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 User จาก domain อื่นที่อยู่ใน group = cross-domain attack vector</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="op">NOT</span> <span class="var">u</span>.domain <span class="op">=</span> <span class="var">g</span>.domain
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.domain, <span class="var">g</span>.name, <span class="var">g</span>.domain</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="trust path cross domain">
        <div class="query-meta"><span class="query-name">เส้นทางข้าม Domain ไป DA ของ Parent Domain</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 DA ของ child domain มักกระโดดไป EA ของ parent ได้ผ่าน trust</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span>)-[*<span class="num">1</span>..<span class="num">15</span>]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">u</span>.domain <span class="op">=~</span> <span class="str">"(?i).*dollarcorp.*"</span>
  <span class="kw">AND</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)enterprise admins.*"</span>
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ AD CS ══════════════════ -->
    <section id="adcs">
      <div class="section-header">
        <div class="section-icon" style="background:#3d2e14">📜</div>
        <div><div class="section-title">AD CS — Certificate Services</div><div class="section-desc">ESC1-ESC8 — ช่องโหว่ Certificate ที่มักถูกมองข้าม</div></div>
        <div class="count-badge">3 queries</div>
      </div>

      <div class="query-card" data-tags="adcs esc1 certificate template">
        <div class="query-meta"><span class="query-name">หา ESC1 — Template ที่ Enroll ได้และ SAN ได้</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 ESC1 = ขอ cert ในฐานะใครก็ได้รวมถึง DA</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">t</span>:<span class="fn">CertTemplate</span>)
<span class="kw">WHERE</span> <span class="var">t</span>.enrolleesuppliessubject <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="var">t</span>.authenticationenabled <span class="op">=</span> <span class="num">true</span>
  <span class="kw">AND</span> <span class="var">t</span>.requiresmanagerapproval <span class="op">=</span> <span class="num">false</span>
<span class="kw">RETURN</span> <span class="var">t</span>.name, <span class="var">t</span>.enrolleesuppliessubject</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="adcs template enroll low privilege">
        <div class="query-meta"><span class="query-name">หา Template ที่ Domain Users Enroll ได้</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 ถ้า Domain Users enroll ได้ = ทุกคนในองค์กรทำได้</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">g</span>:<span class="fn">Group</span>)-[:<span class="fn">Enroll</span>|<span class="fn">GenericAll</span>|<span class="fn">AllExtendedRights</span>]-&gt;(<span class="var">t</span>:<span class="fn">CertTemplate</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain users.*"</span>
  <span class="kw">AND</span> <span class="var">t</span>.authenticationenabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">RETURN</span> <span class="var">t</span>.name, <span class="var">t</span>.ekus</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="adcs path ca certificate authority da">
        <div class="query-meta"><span class="query-name">เส้นทางผ่าน Certificate ไปถึง DA</span><span class="query-tag tag-path">PATH</span></div>
        <div class="query-note">💡 BloodHound CE รองรับ AD CS paths แล้ว — ดูได้เลย</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> <span class="var">p</span>=<span class="fn">shortestPath</span>(
  (<span class="var">u</span>:<span class="fn">User</span> {enabled: <span class="num">true</span>})-[*<span class="num">1</span>..<span class="num">10</span>]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
  <span class="kw">AND</span> <span class="fn">ANY</span>(<span class="var">x</span> <span class="kw">IN</span> <span class="fn">relationships</span>(<span class="var">p</span>) <span class="kw">WHERE</span> <span class="fn">type</span>(<span class="var">x</span>) <span class="op">=~</span> <span class="str">"(?i).*enroll.*|.*cert.*"</span>)
<span class="kw">RETURN</span> <span class="var">p</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ HVT ══════════════════ -->
    <section id="hvt">
      <div class="section-header">
        <div class="section-icon" style="background:#3d1a1f">🎯</div>
        <div><div class="section-title">High Value Targets</div><div class="section-desc">หาเป้าหมายที่มีคุณค่าสูง — โจมตีให้ตรงจุด</div></div>
        <div class="count-badge">4 queries</div>
      </div>

      <div class="query-card" data-tags="hvt high value all">
        <div class="query-meta"><span class="query-name">High Value Targets ทั้งหมด</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 BloodHound tag อัตโนมัติ — DA, EA, Schema Admin, etc.</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">n</span> {highvalue: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">n</span>.name, <span class="fn">labels</span>(<span class="var">n</span>)
<span class="kw">ORDER BY</span> <span class="fn">labels</span>(<span class="var">n</span>)</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="schema admin enterprise admin ea hvt">
        <div class="query-meta"><span class="query-name">หา Enterprise Admins และ Schema Admins</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 EA มีสิทธิ์เหนือกว่า DA — ครอบทั้ง forest</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)(enterprise admins|schema admins).*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">g</span>.name, <span class="var">u</span>.enabled</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="admin count protected user hvt">
        <div class="query-meta"><span class="query-name">หา Privileged Users ทั้งหมด (admincount=1)</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 admincount=1 = เคยถูก protect โดย AdminSDHolder</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span> {admincount: <span class="num">1</span>, enabled: <span class="num">true</span>})
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">u</span>.pwdlastset, <span class="var">u</span>.lastlogontimestamp
<span class="kw">ORDER BY</span> <span class="var">u</span>.pwdlastset</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="laps password computer exposed">
        <div class="query-meta"><span class="query-name">หาใครอ่าน LAPS Password ได้</span><span class="query-tag tag-high">HIGH</span></div>
        <div class="query-note">💡 อ่าน LAPS = ได้ local admin password ของเครื่องนั้นโดยตรง</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>)-[:<span class="fn">ReadLAPSPassword</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="fn">labels</span>(<span class="var">u</span>), <span class="var">c</span>.name
<span class="kw">ORDER BY</span> <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

    <!-- ══════════════════ SESSIONS ══════════════════ -->
    <section id="sessions">
      <div class="section-header">
        <div class="section-icon" style="background:#1e1a30">👤</div>
        <div><div class="section-title">Sessions</div><div class="section-desc">หา DA session ที่ active — ดึง credential ได้ทันที</div></div>
        <div class="count-badge">3 queries</div>
      </div>

      <div class="query-card" data-tags="session da domain admin computer active">
        <div class="query-meta"><span class="query-name">หาเครื่องที่ DA มี Session อยู่</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 ถ้าเราเป็น local admin บนเครื่องนั้น → dump lsass → ได้ DA hash!</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span>),
      (<span class="var">u</span>)-[:<span class="fn">HasSession</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">g</span>.name <span class="op">=~</span> <span class="str">"(?i)domain admins.*"</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">c</span>.name</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="session computer local admin da overlap">
        <div class="query-meta"><span class="query-name">เครื่องที่ User เป็น Admin + DA มี Session อยู่</span><span class="query-tag tag-critical">CRITICAL</span></div>
        <div class="query-note">💡 Query นี้คือ "ไปที่นี่แล้วได้ DA เลย" — target ตัวแรกที่ควรโจมตี</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">me</span>:<span class="fn">User</span> {name: <span class="str">"STUDENT668@DOLLARCORP.MONEYCORP.LOCAL"</span>})-[:<span class="fn">AdminTo</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">MATCH</span> (<span class="var">da</span>:<span class="fn">User</span>)-[:<span class="fn">MemberOf</span>*<span class="num">1</span>..]-&gt;(<span class="var">g</span>:<span class="fn">Group</span> {name: <span class="str">"DOMAIN ADMINS@DOLLARCORP.MONEYCORP.LOCAL"</span>})
<span class="kw">MATCH</span> (<span class="var">da</span>)-[:<span class="fn">HasSession</span>]-&gt;(<span class="var">c</span>)
<span class="kw">RETURN</span> <span class="var">c</span>.name, <span class="var">da</span>.name <span class="kw">AS</span> DAOnMachine</pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>

      <div class="query-card" data-tags="session user computer all active">
        <div class="query-meta"><span class="query-name">หา Active Sessions ทั้งหมดในระบบ</span><span class="query-tag tag-medium">MEDIUM</span></div>
        <div class="query-note">💡 ดูว่าใครกำลัง active อยู่ที่ไหน ณ ตอนที่ collect ข้อมูล</div>
        <div class="code-wrap">
          <pre><span class="kw">MATCH</span> (<span class="var">u</span>:<span class="fn">User</span>)-[:<span class="fn">HasSession</span>]-&gt;(<span class="var">c</span>:<span class="fn">Computer</span>)
<span class="kw">WHERE</span> <span class="var">u</span>.enabled <span class="op">=</span> <span class="num">true</span>
<span class="kw">RETURN</span> <span class="var">u</span>.name, <span class="var">c</span>.name, <span class="var">u</span>.admincount
<span class="kw">ORDER BY</span> <span class="var">u</span>.admincount <span class="kw">DESC</span></pre>
          <button class="copy-btn" onclick="copyCode(this)">copy</button>
        </div>
      </div>
    </section>

  </main>
</div>

<script>
// Progress bar
window.addEventListener('scroll', () => {
  const scrolled = (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100;
  document.getElementById('progress').style.width = scrolled + '%';
});

// Smooth scroll
function scrollTo(id) {
  document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
  document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
  event.target.classList.add('active');
}

// Copy button
function copyCode(btn) {
  const pre = btn.previousElementSibling;
  const text = pre.innerText;
  navigator.clipboard.writeText(text).then(() => {
    btn.textContent = '✓ copied';
    btn.classList.add('copied');
    setTimeout(() => {
      btn.textContent = 'copy';
      btn.classList.remove('copied');
    }, 2000);
  });
}

// Search / filter
function filterQueries() {
  const q = document.getElementById('searchInput').value.toLowerCase();
  document.querySelectorAll('.query-card').forEach(card => {
    const text = (card.dataset.tags || '') + card.innerText.toLowerCase();
    card.classList.toggle('hidden', q && !text.includes(q));
  });
  document.querySelectorAll('section').forEach(sec => {
    const visible = [...sec.querySelectorAll('.query-card')].some(c => !c.classList.contains('hidden'));
    sec.classList.toggle('hidden', !visible && q);
  });
}

// Nav highlight on scroll
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
      const id = entry.target.id;
      document.querySelector(`.nav-item[onclick*="${id}"]`)?.classList.add('active');
    }
  });
}, { threshold: 0.3 });
document.querySelectorAll('section[id]').forEach(s => observer.observe(s));
</script>
</body>
</html>