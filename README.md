# Hiny
Lon
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Thiệp 20/10 — Hiền Phạm</title>
  <style>
    :root{
      --bg1: #ffeef4;
      --bg2: #fff5f8;
      --accent:#ff5a8a;
      --muted:#6b6b6b;
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    html,body{height:100%; margin:0;}
    body{
      background: linear-gradient(180deg, var(--bg1) 0%, var(--bg2) 100%);
      display:flex;
      align-items:center;
      justify-content:center;
      padding:28px;
      color:#222;
    }

    .stage{
      width:100%;
      max-width:820px;
      border-radius:20px;
      background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,245,249,0.95));
      box-shadow: 0 18px 40px rgba(15,15,15,0.08);
      overflow:hidden;
      padding:28px;
      position:relative;
    }

    /* floating hearts container */
    .hearts{
      pointer-events:none;
      position:absolute;
      inset:0;
      overflow:hidden;
      z-index:0;
    }
    .heart{
      position:absolute;
      width:28px;
      height:28px;
      transform:translateY(0) scale(1);
      opacity:0.95;
      will-change: transform, opacity;
      animation-name: floatUp, sway;
      animation-timing-function: linear;
      animation-iteration-count: infinite;
    }
    .heart svg{ width:100%; height:100%; display:block; }

    @keyframes floatUp{
      0%{ transform: translateY(20vh) scale(0.9); opacity:0; }
      10%{ opacity:0.9; }
      100%{ transform: translateY(-120vh) scale(1.15); opacity:0; }
    }
    @keyframes sway{
      0%{ transform: translateX(0); }
      50%{ transform: translateX(18px); }
      100%{ transform: translateX(0); }
    }

    /* content */
    .content{
      position:relative;
      z-index:2;
      display:grid;
      grid-template-columns: 1fr 360px;
      gap:20px;
      align-items:center;
    }
    @media (max-width:760px){
      .content{ grid-template-columns: 1fr; padding:10px; }
    }

    .left{
      padding:18px 12px;
    }

    .headline{
      color:var(--accent);
      font-size:32px;
      margin:0 0 8px 0;
      font-weight:800;
      letter-spacing:0.2px;
    }
    .sub{
      margin:0 0 14px 0;
      color:#444;
      font-size:15px;
      line-height:1.5;
    }

    .message{
      background:linear-gradient(180deg, rgba(255,255,255,0.7), rgba(255,250,252,0.8));
      border-radius:12px;
      padding:16px;
      box-shadow: 0 8px 22px rgba(255,90,140,0.06);
      font-size:16px;
      color:#333;
      line-height:1.6;
      margin-bottom:14px;
    }

    .actions{
      display:flex;
      gap:12px;
      align-items:center;
      flex-wrap:wrap;
    }

    .btn{
      display:inline-flex;
      align-items:center;
      gap:10px;
      padding:12px 18px;
      border-radius:12px;
      border:0;
      cursor:pointer;
      text-decoration:none;
      font-weight:700;
      font-size:15px;
      transition: transform .12s ease, box-shadow .12s ease;
    }
    .btn-primary{
      background: linear-gradient(90deg, #ff5a8a, #ff7fb0);
      color:white;
      box-shadow: 0 10px 30px rgba(255,90,140,0.14);
    }
    .btn-primary:active{ transform: translateY(2px) scale(.998); }
    .btn-ghost{
      background:transparent;
      color:var(--accent);
      border:2px solid rgba(255,90,140,0.12);
    }

    .right{
      display:flex;
      justify-content:center;
      align-items:center;
      padding:18px;
    }
    .card-preview{
      width:100%;
      max-width:320px;
      border-radius:14px;
      padding:18px;
      text-align:center;
      background: linear-gradient(180deg,#fff 0%, #fff6f6 100%);
      box-shadow: 0 12px 30px rgba(0,0,0,0.04);
      border:1px solid rgba(0,0,0,0.03);
    }
    .card-preview img{ width:100%; height:auto; border-radius:8px; display:block; }

    .from{
      margin-top:12px;
      font-size:14px;
      color:var(--muted);
    }

    footer.note{
      margin-top:16px;
      text-align:center;
      color:#666;
      font-size:13px;
    }

    /* small hearts variations via inline style for positions/durations */
  </style>
</head>
<body>
  <div class="stage" role="region" aria-label="Thiệp 20/10 từ Hiền Phạm">
    <div class="hearts" aria-hidden="true">
      <!-- Generate a set of hearts with different styles -->
      <div class="heart" style="left:8%; bottom:-10vh; animation-duration:9s; animation-delay:0s; transform-origin:center;">
        <svg viewBox="0 0 24 24" fill="#ff5a8a" xmlns="http://www.w3.org/2000/svg"><path d="M12 21s-7.5-4.7-10-8.2C-0.6 7.5 4 3 7 5.2 9.2 6.9 12 10 12 10s2.8-3.1 5-4.8c3-2.2 7.6.3 5 7.6C19.5 16.3 12 21 12 21z"/></svg>
      </div>
      <div class="heart" style="left:25%; bottom:-8vh; animation-duration:11s; animation-delay:1.2s; width:22px; height:22px;">
        <svg viewBox="0 0 24 24" fill="#ff7fb0" xmlns="http://www.w3.org/2000/svg"><path d="M12
