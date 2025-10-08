<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Flipkart-style Login</title>
<style>
  :root{
    --primary:#0f7bdc;       /* tweak to match brand color */
    --accent:#ffd700;        /* accent */
    --bg:#f4f6fb;
    --card:#ffffff;
    --muted:#6b7280;
    --radius:12px;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  }

  *{box-sizing:border-box}
  body{
    margin:0;
    min-height:100vh;
    background:
      radial-gradient(circle at 10% 10%, rgba(15,123,220,0.06), transparent 10%),
      linear-gradient(180deg, var(--bg), #eef2fb 60%);
    display:grid;
    place-items:center;
    padding:28px;
    color:#111827;
  }

  .container{
    width:100%;
    max-width:920px;
    display:grid;
    grid-template-columns: 1fr 420px;
    gap:28px;
    align-items:center;
  }

  /* left promotional / brand area */
  .promo{
    background: linear-gradient(135deg, rgba(15,123,220,0.06), rgba(255,215,0,0.03));
    border-radius:var(--radius);
    padding:32px;
    display:flex;
    flex-direction:column;
    gap:20px;
    min-height:360px;
    justify-content:center;
  }

  .brand{
    display:flex;
    gap:12px;
    align-items:center;
  }
  .logo{
    width:56px;
    height:56px;
    border-radius:14px;
    background:linear-gradient(180deg,var(--primary), #075ea8);
    display:grid;
    place-items:center;
    color:white;
    font-weight:700;
    font-size:22px;
    box-shadow: 0 6px 18px rgba(15,123,220,0.12);
  }
  .brand h1{
    margin:0;
    font-size:20px;
    letter-spacing:-0.2px;
  }
  .brand p{margin:0;color:var(--muted);font-size:14px}

  .promo-hero{
    display:flex;
    gap:18px;
    align-items:center;
  }
  .phone-illustration{
    width:120px;height:200px;border-radius:16px;
    background:linear-gradient(180deg,#fff,#f7fbff);
    box-shadow: 0 20px 50px rgba(15,123,220,0.06);
    display:grid;place-items:center;
    border:1px solid rgba(15,123,220,0.06);
  }
  .promo-text h2{margin:0 0 6px 0;font-size:20px}
  .promo-text p{margin:0;color:var(--muted);font-size:14px}

  /* login card */
  .card{
    background:var(--card);
    border-radius:var(--radius);
    padding:28px;
    box-shadow: 0 10px 30px rgba(11,14,23,0.06);
    border:1px solid rgba(14,20,30,0.03);
  }
  .card h3{margin:0 0 8px 0;font-size:18px}
  .card p{margin:0 0 18px 0;color:var(--muted);font-size:13px}

  form{display:flex;flex-direction:column;gap:12px}
  .field{
    display:flex;
    flex-direction:column;
    gap:6px;
  }
  label{
    font-size:13px;color:var(--muted);
    display:flex;align-items:center;gap:8px;
  }

  .input{
    display:flex;
    align-items:center;
    gap:10px;
    background:#fbfdff;
    border:1px solid #e6eefc;
    padding:10px 12px;
    border-radius:10px;
  }
  input[type="text"],
  input[type="password"],
  input[type="email"]{
    border:0;background:transparent;outline:none;
    width:100%;font-size:15px;padding:6px 0;
    color:#0b1220;
  }
  input[type="checkbox"]{width:16px;height:16px}

  .actions{
    display:flex;align-items:center;justify-content:space-between;margin-top:4px;
  }
  .btn{
    display:inline-flex;align-items:center;justify-content:center;
    gap:8px;padding:11px 14px;border-radius:10px;border:0;
    font-weight:600;font-size:15px;cursor:pointer;
  }
  .btn-primary{
    background:linear-gradient(90deg,var(--primary), #0666b2);
    color:white;box-shadow:0 8px 26px rgba(15,123,220,0.18);
    flex:1;margin-left:8px;
  }
  .btn-ghost{
    background:#f8fafc;border:1px solid #e7eefc;color:var(--primary);
    padding:10px 12px;border-radius:10px;font-weight:600;
  }

  .or{
    display:flex;align-items:center;gap:10px;color:var(--muted);font-size:13px;margin:4px 0 8px;
  }
  .or:before,.or:after{content:"";height:1px;background:#e9eefc;flex:1;display:block;border-radius:2px}

  .socials{display:flex;gap:10px}
  .social{
    padding:10px;border-radius:8px;border:1px solid #eef4ff;
    background:#fff;display:inline-flex;align-items:center;gap:8px;
    min-width:48px;justify-content:center;font-weight:600;font-size:14px;cursor:pointer;
  }

  .small{font-size:13px;color:var(--muted)}

  /* responsive */
  @media (max-width:920px){
    .container{grid-template-columns:1fr;max-width:720px}
    .promo{order:2}
  }

  /* focus styles */
  .input:focus-within{box-shadow:0 8px 22px rgba(15,123,220,0.08);border-color:rgba(15,123,220,0.18)}
  .forgot{color:var(--primary);text-decoration:none;font-weight:600;font-size:13px}

  /* subtle helper */
  .hint{font-size:12px;color:#8a93a8}
</style>
</head>
<body>
  <main class="container" role="main">

    <section class="promo" aria-hidden="false">
      <div class="brand">
        <div class="logo">F</div>
        <div>
          <h1>Flipkart</h1>
          <p class="small">Fast deals • Secure checkout</p>
        </div>
      </div>

      <div class="promo-hero">
        <div class="phone-illustration" aria-hidden="true">
          <!-- simple device illustration -->
          <svg width="70" height="120" viewBox="0 0 70 120" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <rect x="2" y="2" width="66" height="116" rx="12" fill="url(#g)" stroke="#e6f0ff"/>
            <rect x="10" y="18" width="50" height="74" rx="6" fill="white"/>
            <rect x="22" y="102" width="26" height="4" rx="2" fill="#edf6ff"/>
            <defs><linearGradient id="g" x1="0" x2="1"><stop offset="0" stop-color="#eaf6ff"/><stop offset="1" stop-color="#f7fbff"/></linearGradient></defs>
          </svg>
        </div>

        <div class="promo-text">
          <h2>Welcome back 👋</h2>
          <p>Sign in to continue shopping, view orders and track deliveries.</p>
          <p class="hint" style="margin-top:10px">New here? Create an account to get quick access to exclusive deals.</p>
        </div>
      </div>
    </section>

    <section class="card" aria-labelledby="loginTitle">
      <h3 id="loginTitle">Login to your account</h3>
      <p>Enter your phone number or email and password to continue.</p>

      <form onsubmit="event.preventDefault(); alert('Form submitted (demo). Replace with real backend)!');" novalidate>
        <div class="field">
          <label for="user">Phone number or email</label>
          <div class="input">
            <!-- user icon -->
            <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true" fill="none"><path d="M12 12a4 4 0 100-8 4 4 0 000 8zM3 20a9 9 0 1118 0H3z" stroke="#9aa6c7" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <input id="user" name="user" type="text" inputmode="email" placeholder="Phone number or email" required pattern=".{3,}">
          </div>
        </div>

        <div class="field">
          <label for="pass">Password</label>
          <div class="input">
            <!-- lock icon -->
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true"><rect x="3" y="11" width="18" height="10" rx="2" stroke="#9aa6c7" stroke-width="1.2"/><path d="M7 11V8a5 5 0 0110 0v3" stroke="#9aa6c7" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <input id="pass" name="password" type="password" placeholder="Enter password" minlength="6" required>
          </div>
        </div>

        <div class="actions">
          <label style="display:flex;align-items:center;gap:8px;">
            <input type="checkbox" name="remember" />
            <span class="small">Remember me</span>
          </label>
          <a class="forgot" href="#" onclick="alert('Use Forgot password flow'); return false;">Forgot?</a>
        </div>

        <div style="display:flex;gap:10px;margin-top:6px;">
          <button class="btn btn-ghost" type="button" onclick="alert('Use OTP / Google / Facebook flow');">Request OTP</button>
          <button class="btn btn-primary" type="submit">Login</button>
        </div>

        <div class="or" aria-hidden="true">or</div>

        <div class="socials" role="group" aria-label="Social sign-in">
          <button class="social" type="button" onclick="alert('Sign in with Google (demo)')">
            <!-- Google icon -->
            <svg width="16" height="16" viewBox="0 0 48 48" aria-hidden="true"><path fill="#fbbc05" d="M43.6 20.2H42V20H24v8h11.3C34.5 32.1 29.7 35 24 35c-6.6 0-12-5.4-12-12s5.4-12 12-12c3.1 0 5.9 1.2 8 3.1l6-6C34.8 4.8 29.7 3 24 3 12.9 3 4 11.9 4 23s8.9 20 20 20 20-8.9 20-20c0-1.3-.1-2.6-.4-3.8z"/></svg>
            Google
          </button>

          <button class="social" type="button" onclick="alert('Sign in with Facebook (demo)')">
            <svg width="12" height="12" viewBox="0 0 24 24" aria-hidden="true"><path d="M22 12a10 10 0 10-11.5 9.9v-7h-2.2V12h2.2V9.4c0-2.2 1.3-3.5 3.3-3.5.95 0 1.9.17 1.9.17v2.1h-1.07c-1.05 0-1.38.66-1.38 1.34V12h2.35l-.38 2.9H13.1v7A10 10 0 0022 12" fill="#4267B2"/></svg>
            Facebook
          </button>
        </div>

        <p class="small" style="margin-top:12px">By continuing, you agree to our <a href="#" style="color:var(--primary);font-weight:600;text-decoration:none">Terms</a> & <a href="#" style="color:var(--primary);font-weight:600;text-decoration:none">Privacy Policy</a>.</p>
      </form>
    </section>
  </main>
</body>
</html>
