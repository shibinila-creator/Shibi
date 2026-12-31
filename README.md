# Shibi
Portfolio 
<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ramesh Shibarjan — Portfolio | Animation & Video Editing</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Anek+Tamil:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F7F5F0;
      --ink: #1A1A1A;
      --muted: #55524C;
      --accent: #1F6F78;
      --surface: #FFFFFF;
      --border: #DFDBD2;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "Anek Tamil", sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.6;
      overflow-x: hidden;
    }

    .wrap {
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Micro-interactions + White Space in Header */
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      padding: 28px 24px;
      max-width: 1120px;
      margin: 0 auto;
      border-bottom: 1px solid var(--border);
    }

    .brand { font-weight: 700; font-size: 1.25rem; }

    nav { display: flex; gap: 20px; flex-wrap: wrap; }

    nav a {
      color: var(--ink);
      text-decoration: none;
      font-weight: 500;
      min-height: 44px;
      display: inline-flex;
      align-items: center;
      transition: color 0.2s ease, transform 0.2s ease;
    }

    nav a:hover { color: var(--accent); transform: translateY(-1px); }

    /* Fluid Typography + Asymmetric Layout in Hero */
    #hero {
      padding: clamp(48px, 8vw, 96px) 0;
      display: grid;
      grid-template-columns: 1.25fr 0.75fr;
      gap: clamp(28px, 5vw, 64px);
      align-items: center;
    }

    h1 {
      font-size: clamp(2rem, 4.5vw, 3.6rem);
      line-height: 1.15;
      margin: 0 0 20px;
      letter-spacing: -0.02em;
    }

    h2 {
      font-size: clamp(1.5rem, 3vw, 2.35rem);
      line-height: 1.25;
      margin: 0 0 18px;
    }

    .hero-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 28px;
      border-radius: 12px;
    }

    .btn {
      display: inline-block;
      margin-top: 16px;
      padding: 12px 22px;
      background: var(--accent);
      color: #fff;
      text-decoration: none;
      border-radius: 8px;
      font-weight: 600;
