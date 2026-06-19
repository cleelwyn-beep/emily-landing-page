<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>profile</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Grenze+Gotisch:wght@400;600&family=EB+Garamond:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:        #fdf4f6;
      --surface:   #fff8fa;
      --rose:      #FFA2B9;
      --deep:      #c45c7a;
      --muted:     #e8c4cf;
      --text:      #3a2530;
      --soft:      #7a5060;
      --border:    #f0d0da;
    }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'EB Garamond', serif;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 2rem 1rem;
    }

    /* subtle petal pattern overlay */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        radial-gradient(ellipse at 20% 20%, #ffd6e255 0%, transparent 50%),
        radial-gradient(ellipse at 80% 80%, #ffc2d455 0%, transparent 50%);
      pointer-events: none;
      z-index: 0;
    }

    .card {
      position: relative;
      z-index: 1;
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: 24px;
      padding: 2.5rem 2rem 2rem;
      max-width: 380px;
      width: 100%;
      box-shadow:
        0 4px 24px #FFA2B920,
        0 1px 4px #c45c7a10;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0;
    }

    /* ── decorative top line ── */
    .card::before {
      content: '';
      position: absolute;
      top: 0; left: 12%; right: 12%;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--rose), transparent);
      border-radius: 0 0 2px 2px;
    }

    /* ── avatar ── */
    .avatar-wrap {
      position: relative;
      margin-bottom: 1.25rem;
    }

    .avatar {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid var(--rose);
      box-shadow: 0 0 0 5px #FFA2B930;
      display: block;
      background: var(--muted);
    }

    /* placeholder if no real image */
    .avatar-placeholder {
      width: 96px;
      height: 96px;
      border-radius: 50%;
      border: 3px solid var(--rose);
      box-shadow: 0 0 0 5px #FFA2B930;
      background: linear-gradient(135deg, #ffd6e2, #ffa2b9);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.2rem;
    }

    .status-dot {
      position: absolute;
      bottom: 4px; right: 4px;
      width: 14px; height: 14px;
      background: #a8e6b0;
      border: 2px solid var(--surface);
      border-radius: 50%;
    }

    /* ── name & bio ── */
    .name {
      font-family: 'Grenze Gotisch', serif;
      font-size: 1.7rem;
      font-weight: 600;
      color: var(--deep);
      letter-spacing: 0.01em;
      text-align: center;
      line-height: 1.1;
    }

    .handle {
      font-size: 0.82rem;
      color: var(--soft);
      letter-spacing: 0.08em;
      margin-top: 0.2rem;
      margin-bottom: 0.8rem;
    }

    .divider {
      width: 48px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--muted), transparent);
      margin: 0.5rem 0 0.9rem;
    }

    .bio {
      font-size: 0.95rem;
      line-height: 1.65;
      color: var(--soft);
      text-align: center;
      font-style: italic;
      max-width: 300px;
      margin-bottom: 1.4rem;
    }

    /* ── little tags ── */
    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      justify-content: center;
      margin-bottom: 1.6rem;
    }

    .tag {
      background: #fde8ef;
      color: var(--deep);
      font-size: 0.72rem;
      letter-spacing: 0.06em;
      padding: 0.25rem 0.7rem;
      border-radius: 999px;
      border: 1px solid var(--border);
      font-style: normal;
      font-family: 'EB Garamond', serif;
    }

    /* ── buttons ── */
    .buttons {
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      width: 100%;
    }

    .btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      width: 100%;
      padding: 0.7rem 1rem;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: 'EB Garamond', serif;
      font-size: 0.95rem;
      cursor: pointer;
      text-decoration: none;
      transition: background 0.18s, border-color 0.18s, transform 0.12s;
    }

    .btn:hover {
      background: #fde8ef;
      border-color: var(--rose);
      transform: translateY(-1px);
    }

    .btn.primary {
      background: linear-gradient(135deg, #FFA2B9, #c45c7a);
      border-color: transparent;
      color: #fff;
      font-weight: 500;
    }

    .btn.primary:hover {
      background: linear-gradient(135deg, #ff8faa, #b3506d);
      transform: translateY(-1px);
    }

    .btn-icon { font-size: 1rem; }

    /* ── footer flourish ── */
    .footer {
      margin-top: 1.8rem;
      font-size: 0.7rem;
      color: var(--muted);
      letter-spacing: 0.1em;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="card">

    <div class="avatar-wrap">
      <!-- swap src với link ảnh của cậu, hoặc xóa img và dùng placeholder bên dưới -->
      <div class="avatar-placeholder">🌸</div>
      <!-- <img class="avatar" src="avatar.jpg" alt="avatar" /> -->
      <span class="status-dot" title="online"></span>
    </div>

    <div class="name">your name</div>
    <div class="handle">@handle</div>

    <div class="divider"></div>

    <p class="bio">
      dreamer of small things &amp; collector of half-finished playlists.
      somewhere between a sunrise and a nap.
    </p>

    <div class="tags">
      <span class="tag">✦ art</span>
      <span class="tag">✦ music</span>
      <span class="tag">✦ cats</span>
      <span class="tag">✦ night owl</span>
      <span class="tag">✦ chaotic good</span>
    </div>

    <div class="buttons">
      <a href="#" class="btn primary">
        <span class="btn-icon">💌</span> message me
      </a>
      <a href="#" class="btn">
        <span class="btn-icon">🎵</span> my playlist
      </a>
      <a href="#" class="btn">
        <span class="btn-icon">🖼️</span> gallery
      </a>
      <a href="#" class="btn">
        <span class="btn-icon">📖</span> about me
      </a>
      <a href="#" class="btn">
        <span class="btn-icon">🐦</span> twitter / x
      </a>
    </div>

    <div class="footer">✦ &nbsp; made with love &nbsp; ✦</div>
  </div>
</body>
</html>
