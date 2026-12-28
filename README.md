[index.html](https://github.com/user-attachments/files/36910858/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#120912" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <link rel="manifest" href="./manifest.json" />
  <link rel="apple-touch-icon" href="./icon-192.png" />
 <meta http-equiv="Content-Security-Policy" content="object-src 'none'; base-uri 'none'; connect-src 'self' https://sixchat-46a6a-default-rtdb.firebaseio.com https://identitytoolkit.googleapis.com https://securetoken.googleapis.com https://fcmregistrations.googleapis.com https://fcm.googleapis.com https://firebaseinstallations.googleapis.com https://ethanchat-push.steammnice42.workers.dev;" />
  <title>EthanChat</title>
  <style>
    :root {
      --bg-app:#120912; --bg-sidebar:#1a0d1b; --bg-panel:#251226; --bg-hover:#321834;
      --bg-active:#411e42; --bg-bubble-in:#29142b; --bg-bubble-out:#8f1d59; --bg-input:#150a16;
      --border:#452146; --text-main:#fbf1f8; --text-muted:#be98b3; --text-dim:#835e7a;
      --accent:#b8296f; --accent-hover:#961e59; --green:#22c55e; --amber:#f59e0b; --red:#ef4444;
      --shadow:0 12px 32px rgba(0,0,0,0.55);
    }
    * { box-sizing:border-box; margin:0; padding:0; }
    html, body { height:100%; font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,Helvetica,Arial,sans-serif; background:var(--bg-app); color:var(--text-main); overflow:hidden; overscroll-behavior:none; -webkit-tap-highlight-color:transparent; }
    body { display:flex; flex-direction:column; height:100vh; height:100dvh; width:100vw; padding-top:env(safe-area-inset-top); padding-left:env(safe-area-inset-left); padding-right:env(safe-area-inset-right); }
    button { font-family:inherit; cursor:pointer; border:none; background:none; color:inherit; touch-action:manipulation; }
    input, textarea, select { font-family:inherit; color:var(--text-main); }
    ::-webkit-scrollbar { width:6px; height:6px; }
    ::-webkit-scrollbar-track { background:transparent; }
    ::-webkit-scrollbar-thumb { background:#4b244d; border-radius:3px; }
    ::-webkit-scrollbar-thumb:hover { background:#643166; }

    /* Fullscreen JS-Disabled Overlay (renders above login, forced update, and all other popups) */
    .js-blocked-overlay {
      position:fixed; inset:0; z-index:999999; display:flex; align-items:center; justify-content:center;
      padding:20px; background:rgba(12,5,13,0.97); backdrop-filter:blur(8px);
    }
    .js-blocked-card {
      width:100%; max-width:480px; background:var(--bg-sidebar); border:2px solid #f87171;
      border-radius:18px; padding:26px 24px; box-shadow:0 20px 50px rgba(0,0,0,0.75);
      text-align:center; display:flex; flex-direction:column; gap:14px; color:var(--text-main);
    }
    .js-blocked-icon {
      width:58px; height:58px; margin:0 auto; border-radius:16px;
      background:rgba(239,68,68,0.18); border:1px solid rgba(248,113,113,0.5);
      color:#fca5a5; display:grid; place-items:center; font-size:26px;
    }
    .js-blocked-url {
      background:var(--bg-input); border:1px solid var(--border); border-radius:10px;
      padding:10px 12px; font-family:ui-monospace,SFMono-Regular,Menlo,monospace;
      font-size:13px; color:#f9a8d4; word-break:break-all; user-select:all; -webkit-user-select:all;
    }
    .js-blocked-btn {
      display:inline-flex; align-items:center; justify-content:center; gap:8px;
      padding:11px 16px; border-radius:10px; background:var(--accent); color:#fff;
      font-size:14px; font-weight:700; text-decoration:none;
    }
    .js-blocked-btn:hover { background:var(--accent-hover); }

    /* Non-CodeBeautify HTML Viewer Banner (hidden when running normally in Chrome) */
    .viewer-banner {
      display:none; align-items:center; justify-content:space-between; gap:12px;
      padding:9px 16px; background:linear-gradient(90deg, rgba(245,158,11,0.2), rgba(217,119,6,0.14));
      border-bottom:1px solid rgba(245,158,11,0.45); color:#fef3c7; font-size:13px; flex-shrink:0; z-index:40;
    }
    .viewer-banner.show { display:flex; }
    .viewer-banner-left { display:flex; align-items:center; gap:9px; min-width:0; line-height:1.35; }
    .viewer-banner-actions { display:flex; align-items:center; gap:8px; flex-shrink:0; }
    .btn-amber {
      display:inline-flex; align-items:center; justify-content:center; gap:6px;
      padding:6px 11px; border-radius:8px; font-size:12px; font-weight:700;
      background:#f59e0b; color:#111827; transition:background 0.15s;
    }
    .btn-amber:hover { background:#fbbf24; }

    /* The Ethan Show Advertisement Popup Banner */
    .promo-popup {
      position:fixed; bottom:20px; left:20px; z-index:75; width:calc(100% - 40px); max-width:390px;
      background:linear-gradient(135deg,#2a1029 0%,#1c0a1d 100%);
      border:1px solid rgba(219,39,119,0.6); border-radius:16px; padding:14px 16px;
      box-shadow:0 16px 40px rgba(0,0,0,0.65); display:none; flex-direction:column; gap:10px;
      animation:promoPop 0.28s ease-out;
    }
    .promo-popup.show { display:flex; }
    @keyframes promoPop { from{transform:translateY(16px) scale(0.97); opacity:0;} to{transform:translateY(0) scale(1); opacity:1;} }
    .promo-top { display:flex; align-items:flex-start; justify-content:space-between; gap:10px; }
    .promo-badge {
      display:inline-block; font-size:10px; font-weight:800; text-transform:uppercase; letter-spacing:0.08em;
      padding:2px 7px; border-radius:999px; background:rgba(244,114,182,0.18); color:#f9a8d4;
      border:1px solid rgba(244,114,182,0.4); margin-bottom:4px;
    }
    .promo-title { font-size:15px; font-weight:800; color:#fff; }
    .promo-desc { font-size:12.5px; color:var(--text-muted); line-height:1.45; }
    .promo-actions { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }

    .app { display:flex; flex:1; min-height:0; width:100%; }
    .sidebar { width:340px; min-width:300px; background:var(--bg-sidebar); border-right:1px solid var(--border); display:flex; flex-direction:column; height:100%; z-index:2; }
    .my-card { padding:14px 16px; border-bottom:1px solid var(--border); background:linear-gradient(180deg,#241125 0%,#1a0d1b 100%); }
    .brand-row { display:flex; align-items:center; justify-content:space-between; gap:8px; margin-bottom:12px; }
    .brand { display:flex; align-items:center; gap:8px; font-weight:700; font-size:16px; letter-spacing:-0.02em; flex-shrink:0; user-select:none; -webkit-user-select:none; }
    .brand-icon { width:28px; height:28px; border-radius:8px; background:linear-gradient(135deg,#c8286f,#7c229e); display:grid; place-items:center; font-weight:800; font-size:14px; color:#fff; }
    .net-controls { display:flex; align-items:center; gap:5px; flex-wrap:nowrap; }
    .net-pill { display:inline-flex; align-items:center; gap:5px; font-size:11px; font-weight:600; padding:4px 8px; border-radius:999px; background:var(--bg-panel); border:1px solid var(--border); color:var(--text-muted); white-space:nowrap; }
    .net-pill:hover { background:var(--bg-hover); color:var(--text-main); }
    .dot { width:8px; height:8px; border-radius:50%; background:var(--text-dim); flex-shrink:0; }
    .dot.online { background:var(--green); box-shadow:0 0 8px rgba(34,197,94,0.6); }
    .dot.connecting { background:var(--amber); animation:pulse 1.2s infinite; }
    .dot.offline { background:var(--red); }
    @keyframes pulse { 0%,100%{opacity:1;} 50%{opacity:0.35;} }
    .device-id-box { display:flex; align-items:center; justify-content:space-between; gap:10px; background:var(--bg-input); border:1px solid var(--border); border-radius:10px; padding:10px 12px; }
    .my-avatar-btn { width:42px; height:42px; border-radius:12px; flex-shrink:0; position:relative; display:grid; place-items:center; font-weight:700; font-size:15px; color:#fff; border:1px solid var(--border); transition:transform 0.12s; }
    .my-avatar-btn:hover { transform:scale(1.04); }
    .my-avatar-edit { position:absolute; bottom:-3px; right:-3px; width:17px; height:17px; border-radius:50%; background:var(--bg-panel); border:1px solid var(--border); font-size:10px; display:grid; place-items:center; color:var(--text-main); }
    .device-id-label { font-size:11px; color:var(--text-muted); text-transform:uppercase; letter-spacing:0.06em; margin-bottom:2px; }
    .device-id-num { font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,monospace; font-size:20px; font-weight:700; letter-spacing:0.12em; color:#fff; }
    .copy-btn { padding:6px 10px; border-radius:7px; background:var(--bg-panel); border:1px solid var(--border); font-size:12px; font-weight:600; color:var(--text-main); flex-shrink:0; }
    .copy-btn:hover { background:var(--bg-hover); }
    .action-bar { display:grid; grid-template-columns:1fr 1fr; gap:8px; padding:12px 16px; border-bottom:1px solid var(--border); }
    .btn-primary, .btn-secondary { display:inline-flex; align-items:center; justify-content:center; gap:6px; padding:9px 12px; border-radius:9px; font-size:13px; font-weight:600; transition:all 0.15s; text-decoration:none; }
    .btn-primary { background:var(--accent); color:#fff; }
    .btn-primary:hover { background:var(--accent-hover); }
    .btn-primary:disabled { opacity:0.5; cursor:not-allowed; }
    .btn-secondary { background:var(--bg-panel); border:1px solid var(--border); color:var(--text-main); }
    .btn-secondary:hover { background:var(--bg-hover); }
    .btn-secondary:disabled { opacity:0.45; cursor:not-allowed; }
    .btn-sm { padding:5px 10px; font-size:12px; border-radius:7px; }
    .btn-accept { background:rgba(34,197,94,0.16); color:#4ade80; border:1px solid rgba(34,197,94,0.35); border-radius:7px; font-weight:600; }
    .btn-accept:hover { background:rgba(34,197,94,0.28); }
    .btn-decline { background:rgba(239,68,68,0.14); color:#f87171; border:1px solid rgba(239,68,68,0.3); border-radius:7px; font-weight:600; }
    .btn-decline:hover { background:rgba(239,68,68,0.25); }
    .btn-decline:disabled { opacity:0.45; cursor:not-allowed; }
    .sidebar-scroll { flex:1; overflow-y:auto; padding:8px 0 calc(16px + env(safe-area-inset-bottom)); }
    .section-header { display:flex; align-items:center; justify-content:space-between; padding:12px 16px 6px; font-size:11px; font-weight:700; text-transform:uppercase; letter-spacing:0.07em; color:var(--text-muted); }
    .badge-count { background:var(--accent); color:#fff; font-size:10px; font-weight:700; padding:1px 6px; border-radius:999px; }
    .request-item { margin:4px 10px; padding:10px 12px; background:var(--bg-panel); border:1px solid var(--border); border-radius:10px; display:flex; flex-direction:column; gap:8px; }
    .request-top { display:flex; align-items:center; justify-content:space-between; gap:8px; }
    .request-actions { display:flex; gap:6px; flex-wrap:wrap; }
    .chat-item { display:flex; align-items:center; gap:11px; padding:10px 16px; cursor:pointer; transition:background 0.12s; border-left:3px solid transparent; }
    .chat-item:hover { background:var(--bg-hover); }
    .chat-item.active { background:var(--bg-active); border-left-color:var(--accent); }
    .avatar { width:42px; height:42px; border-radius:12px; display:grid; place-items:center; font-weight:700; font-size:15px; color:#fff; flex-shrink:0; position:relative; }
    .avatar-img { width:100%; height:100%; border-radius:inherit; object-fit:cover; display:block; }
    .avatar-status { position:absolute; bottom:-2px; right:-2px; width:12px; height:12px; border-radius:50%; border:2px solid var(--bg-sidebar); background:var(--text-dim); z-index:2; }
    .avatar-status.online { background:var(--green); }
    .chat-meta { flex:1; min-width:0; }
    .chat-title-row { display:flex; align-items:center; justify-content:space-between; gap:6px; margin-bottom:3px; }
    .chat-name { font-size:14px; font-weight:600; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .chat-time { font-size:11px; color:var(--text-dim); flex-shrink:0; }
    .chat-preview-row { display:flex; align-items:center; justify-content:space-between; gap:6px; }
    .chat-preview { font-size:12.5px; color:var(--text-muted); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .unread-pill { background:var(--accent); color:#fff; font-size:11px; font-weight:700; min-width:20px; height:20px; padding:0 6px; border-radius:999px; display:grid; place-items:center; flex-shrink:0; }
    .empty-sidebar { padding:20px 18px; text-align:center; color:var(--text-muted); font-size:13px; line-height:1.5; }
    .main { flex:1; display:flex; flex-direction:column; background:var(--bg-app); min-width:0; height:100%; position:relative; }
    .soft-update-banner { display:none; align-items:center; justify-content:space-between; gap:10px; padding:8px 14px; background:rgba(184,41,111,0.2); border-bottom:1px solid rgba(184,41,111,0.45); font-size:12.5px; color:#fce7f3; flex-shrink:0; }
    .soft-update-banner.show { display:flex; }
    .welcome-screen { flex:1; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; padding:32px; color:var(--text-muted); }
    .welcome-badge { width:68px; height:68px; border-radius:20px; background:linear-gradient(135deg,rgba(184,41,111,0.26),rgba(124,34,158,0.16)); border:1px solid rgba(184,41,111,0.42); display:grid; place-items:center; margin-bottom:18px; color:#f4a8cf; }
    .welcome-screen h2 { color:var(--text-main); font-size:20px; margin-bottom:8px; }
    .welcome-screen p { max-width:420px; font-size:14px; line-height:1.55; margin-bottom:18px; }
    .tip-box { background:var(--bg-sidebar); border:1px solid var(--border); border-radius:10px; padding:12px 16px; font-size:12.5px; max-width:440px; color:var(--text-muted); line-height:1.5; }
    .chat-header { height:66px; padding:0 18px; background:var(--bg-sidebar); border-bottom:1px solid var(--border); display:flex; align-items:center; justify-content:space-between; gap:12px; flex-shrink:0; }
    .chat-header-left { display:flex; align-items:center; gap:12px; min-width:0; flex:1; }
    .back-btn { display:none; padding:6px 8px; border-radius:8px; background:var(--bg-panel); border:1px solid var(--border); flex-shrink:0; }
    .header-title { font-size:15.5px; font-weight:700; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; display:flex; align-items:center; gap:6px; }
    .header-sub { font-size:12px; color:var(--text-muted); display:flex; align-items:center; gap:6px; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .header-actions { display:flex; align-items:center; gap:6px; flex-shrink:0; flex-wrap:nowrap; }
    .e2ee-pill { font-size:10px; font-weight:700; padding:2px 6px; border-radius:999px; background:rgba(34,197,94,0.15); color:#4ade80; border:1px solid rgba(34,197,94,0.35); }

    .pinned-bar {
      display:none; align-items:center; justify-content:space-between; gap:10px;
      padding:7px 16px; background:rgba(245,158,11,0.10); border-bottom:1px solid rgba(245,158,11,0.3);
      font-size:12.5px; flex-shrink:0;
    }
    .pinned-bar.show { display:flex; }
    .pinned-bar-main { display:flex; align-items:center; gap:8px; min-width:0; flex:1; cursor:pointer; }
    .pinned-bar-main:hover .pinned-bar-text { color:#fff; }
    .pinned-bar-label { font-weight:700; color:#fbbf24; flex-shrink:0; }
    .pinned-bar-text { color:var(--text-main); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .pinned-item-card { background:var(--bg-panel); border:1px solid var(--border); border-radius:10px; padding:10px 12px; display:flex; flex-direction:column; gap:6px; }
    .pinned-item-top { display:flex; align-items:center; justify-content:space-between; gap:8px; font-size:12px; color:var(--text-muted); }
    .pinned-item-body { font-size:13.5px; color:var(--text-main); word-break:break-word; }

    .messages { flex:1; overflow-y:auto; padding:18px 20px; display:flex; flex-direction:column; gap:8px; position:relative; }
    .drag-overlay { position:absolute; inset:0; background:rgba(150,30,89,0.24); border:2px dashed var(--accent); display:none; align-items:center; justify-content:center; font-size:16px; font-weight:700; color:#fff; z-index:15; pointer-events:none; }
    .drag-overlay.show { display:flex; }
    .sys-msg { align-self:center; background:var(--bg-panel); border:1px solid var(--border); color:var(--text-muted); font-size:12px; padding:5px 12px; border-radius:999px; margin:6px 0; text-align:center; max-width:90%; }
    .msg-row { display:flex; flex-direction:column; max-width:72%; transition:background 0.3s; border-radius:12px; }
    .msg-row.out { align-self:flex-end; align-items:flex-end; }
    .msg-row.in { align-self:flex-start; align-items:flex-start; }
    .msg-row.highlight .bubble { box-shadow:0 0 0 2px var(--amber), 0 0 18px rgba(245,158,11,0.35); }
    .msg-sender-row { display:flex; align-items:center; gap:6px; margin:0 4px 4px; }
    .msg-sender-av { width:20px; height:20px; border-radius:6px; display:grid; place-items:center; font-size:9px; font-weight:700; color:#fff; flex-shrink:0; overflow:hidden; }
    .msg-sender { font-size:11.5px; font-weight:600; color:#f4a8cf; }
    .bubble { padding:10px 14px; border-radius:14px; font-size:14px; line-height:1.45; white-space:pre-wrap; word-break:break-word; }
    .bubble.has-image, .bubble.has-video { padding:6px; }
    .bubble.has-image .msg-text, .bubble.has-video .msg-text { padding:6px 8px 4px; }
    .msg-image { display:block; max-width:min(260px,65vw); max-height:260px; border-radius:10px; object-fit:cover; cursor:zoom-in; background:rgba(0,0,0,0.25); }
    .msg-video { display:block; max-width:min(300px,68vw); max-height:260px; border-radius:10px; background:#000; outline:none; }
    .msg-row.in .bubble { background:var(--bg-bubble-in); border:1px solid var(--border); border-bottom-left-radius:4px; }
    .msg-row.out .bubble { background:var(--bg-bubble-out); color:#fff; border-bottom-right-radius:4px; }
    .msg-link { text-decoration:underline; word-break:break-all; }
    .msg-row.in .msg-link { color:#f472b6; }
    .msg-row.in .msg-link:hover { color:#f9a8d4; }
    .msg-row.out .msg-link { color:#fce7f3; font-weight:500; }
    .msg-row.out .msg-link:hover { color:#ffffff; }
    .reply-quote { background:rgba(0,0,0,0.26); border-left:3px solid rgba(255,255,255,0.45); border-radius:6px; padding:5px 8px; margin-bottom:6px; cursor:pointer; font-size:12px; line-height:1.35; }
    .msg-row.in .reply-quote { border-left-color:var(--accent); background:rgba(21,10,22,0.62); }
    .reply-quote:hover { background:rgba(0,0,0,0.38); }
    .reply-quote-sender { font-weight:700; font-size:11px; color:#f5d0fe; margin-bottom:1px; }
    .reply-quote-text { color:rgba(251,241,248,0.78); overflow:hidden; text-overflow:ellipsis; white-space:nowrap; max-width:260px; }
    .media-omitted-note { font-size:12px; font-style:italic; color:rgba(251,241,248,0.72); }
    .rejoin-card-actions { display:flex; gap:8px; margin-top:10px; flex-wrap:wrap; }
    .rejoin-status-badge { display:inline-block; margin-top:8px; font-size:11.5px; font-weight:700; padding:3px 9px; border-radius:999px; }
    .rejoin-status-badge.accepted { background:rgba(34,197,94,0.18); color:#4ade80; border:1px solid rgba(34,197,94,0.35); }
    .rejoin-status-badge.declined { background:rgba(239,68,68,0.16); color:#f87171; border:1px solid rgba(239,68,68,0.3); }
    .msg-meta { display:flex; align-items:center; gap:6px; font-size:10.5px; color:var(--text-dim); margin:3px 4px 0; flex-wrap:wrap; }
    .msg-action-btn { font-size:10.5px; color:var(--text-muted); padding:1px 5px; border-radius:4px; opacity:0.65; }
    .msg-row:hover .msg-action-btn, .msg-action-btn:hover { opacity:1; background:var(--bg-hover); color:var(--text-main); }
    .msg-pinned-tag { font-size:10px; font-weight:700; color:#fbbf24; background:rgba(245,158,11,0.14); border:1px solid rgba(245,158,11,0.3); padding:1px 6px; border-radius:999px; }

    .status-strip { padding:0 20px 6px; display:flex; align-items:center; justify-content:space-between; gap:10px; min-height:22px; font-size:12px; }
    .typing-bar { color:var(--text-muted); font-style:italic; }
    .char-count { color:var(--text-dim); font-size:11px; font-variant-numeric:tabular-nums; margin-left:auto; }
    .char-count.warn { color:var(--amber); }
    .char-count.limit { color:var(--red); font-weight:700; }
    .composer-banner { display:none; align-items:center; justify-content:space-between; gap:10px; padding:8px 16px; background:var(--bg-panel); border-top:1px solid var(--border); }
    .composer-banner.show { display:flex; }
    .composer-reply-left { display:flex; flex-direction:column; gap:2px; min-width:0; border-left:3px solid var(--accent); padding-left:10px; }
    .composer-reply-title { font-size:11.5px; font-weight:700; color:#f4a8cf; }
    .composer-reply-text { font-size:12.5px; color:var(--text-muted); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .composer-preview-left { display:flex; align-items:center; gap:10px; min-width:0; }
    .composer-preview-left img, .composer-preview-left video { width:56px; height:48px; border-radius:8px; object-fit:cover; border:1px solid var(--border); background:#000; }
    .composer-preview-info { font-size:12.5px; color:var(--text-muted); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .mute-notice-bar { display:none; align-items:center; justify-content:center; gap:8px; padding:10px 16px; background:rgba(239,68,68,0.14); border-top:1px solid rgba(239,68,68,0.35); color:#fca5a5; font-size:13px; font-weight:600; }
    .mute-notice-bar.show { display:flex; }
    .anon-notice-bar { display:none; align-items:center; justify-content:center; padding:14px 16px calc(14px + env(safe-area-inset-bottom)); background:var(--bg-sidebar); border-top:1px solid var(--border); color:var(--text-muted); font-size:13px; text-align:center; }
    .anon-notice-bar.show { display:flex; }
    .composer { padding:12px 16px calc(12px + env(safe-area-inset-bottom)); background:var(--bg-sidebar); border-top:1px solid var(--border); display:flex; align-items:flex-end; gap:8px; position:relative; }
    .composer textarea { flex:1; background:var(--bg-input); border:1px solid var(--border); border-radius:11px; padding:10px 14px; font-size:14px; resize:none; max-height:120px; min-height:42px; line-height:1.4; outline:none; }
    .composer textarea:focus { border-color:var(--accent); }
    .composer textarea:disabled { opacity:0.5; cursor:not-allowed; }
    .icon-btn { width:42px; height:42px; border-radius:10px; background:var(--bg-panel); border:1px solid var(--border); font-size:18px; display:grid; place-items:center; flex-shrink:0; }
    .icon-btn:hover { background:var(--bg-hover); }
    .icon-btn:disabled { opacity:0.45; cursor:not-allowed; }
    .emoji-popover { position:absolute; bottom:68px; left:16px; background:var(--bg-panel); border:1px solid var(--border); border-radius:12px; padding:10px; display:none; grid-template-columns:repeat(6,1fr); gap:4px; box-shadow:var(--shadow); z-index:20; max-width:calc(100vw - 32px); }
    .emoji-popover.open { display:grid; }
    .emoji-popover button { font-size:20px; padding:6px; border-radius:8px; }
    .emoji-popover button:hover { background:var(--bg-hover); }
    .send-btn { height:42px; padding:0 18px; border-radius:10px; background:var(--accent); color:#fff; font-weight:600; font-size:14px; flex-shrink:0; }
    .send-btn:hover { background:var(--accent-hover); }
    .send-btn:disabled { opacity:0.5; cursor:not-allowed; }

    .call-overlay { position:fixed; inset:0; background:rgba(12,5,12,0.88); backdrop-filter:blur(8px); display:none; align-items:center; justify-content:center; padding:16px; z-index:85; }
    .call-overlay.open { display:flex; }
    .call-card { width:100%; max-width:540px; background:var(--bg-sidebar); border:1px solid var(--border); border-radius:18px; box-shadow:var(--shadow); overflow:hidden; display:flex; flex-direction:column; }
    .call-header { padding:14px 18px; border-bottom:1px solid var(--border); display:flex; align-items:center; justify-content:space-between; gap:10px; }
    .call-stage { position:relative; background:#0b050b; min-height:280px; max-height:60vh; display:flex; flex-direction:column; align-items:center; justify-content:center; overflow:hidden; }
    .call-remote-video { width:100%; height:100%; max-height:60vh; object-fit:contain; background:#000; display:none; }
    .call-remote-video.active { display:block; }
    .call-local-video { position:absolute; bottom:12px; right:12px; width:128px; height:96px; border-radius:10px; border:2px solid var(--border); object-fit:cover; background:#111; box-shadow:var(--shadow); display:none; transform:scaleX(-1); }
    .call-local-video.active { display:block; }
    .call-audio-stage { display:flex; flex-direction:column; align-items:center; gap:12px; padding:32px 20px; text-align:center; }
    .call-avatar-lg { width:84px; height:84px; border-radius:24px; display:grid; place-items:center; font-size:28px; font-weight:800; color:#fff; overflow:hidden; border:2px solid var(--border); }
    .call-controls { padding:16px 20px calc(16px + env(safe-area-inset-bottom)); border-top:1px solid var(--border); display:flex; align-items:center; justify-content:center; gap:12px; flex-wrap:wrap; }
    .call-ctrl-btn { padding:10px 16px; border-radius:999px; font-size:13.5px; font-weight:600; display:inline-flex; align-items:center; gap:6px; background:var(--bg-panel); border:1px solid var(--border); }
    .call-ctrl-btn:hover { background:var(--bg-hover); }
    .call-ctrl-btn.off { background:rgba(245,158,11,0.2); border-color:rgba(245,158,11,0.45); color:#fde68a; }
    .call-ctrl-btn.end { background:var(--red); border-color:var(--red); color:#fff; }
    .call-ctrl-btn.end:hover { background:#dc2626; }
    .call-ctrl-btn.accept { background:var(--green); border-color:var(--green); color:#052e16; }
    .call-ctrl-btn.accept:hover { background:#4ade80; }
    .call-mini-bar { position:fixed; bottom:18px; right:18px; z-index:84; background:var(--bg-panel); border:1px solid rgba(34,197,94,0.45); border-radius:999px; padding:8px 14px; display:none; align-items:center; gap:10px; box-shadow:var(--shadow); font-size:13px; }
    .call-mini-bar.show { display:flex; }

    .modal-backdrop { position:fixed; inset:0; background:rgba(10,4,11,0.78); backdrop-filter:blur(4px); display:none; align-items:center; justify-content:center; padding:16px; z-index:50; }
    .modal-backdrop.open { display:flex; }
    .modal-backdrop.viewer-modal-layer { z-index:65; }
    .modal { width:100%; max-width:440px; max-height:92dvh; background:var(--bg-sidebar); border:1px solid var(--border); border-radius:16px; box-shadow:var(--shadow); overflow:hidden; display:flex; flex-direction:column; }
    .modal.modal-wide { max-width:780px; }
    .modal.modal-tutorial { max-width:560px; }
    .modal-header { padding:16px 20px; border-bottom:1px solid var(--border); display:flex; align-items:center; justify-content:space-between; gap:10px; flex-shrink:0; }
    .modal-header h3 { font-size:16px; font-weight:700; }
    .modal-close { width:34px; height:34px; border-radius:8px; display:grid; place-items:center; color:var(--text-muted); font-size:18px; }
    .modal-close:hover { background:var(--bg-hover); color:#fff; }
    .modal-body { padding:18px 20px; display:flex; flex-direction:column; gap:14px; max-height:72dvh; overflow-y:auto; }
    .field label { display:block; font-size:12px; font-weight:600; color:var(--text-muted); margin-bottom:6px; }
    .field input[type="text"], .field input[type="tel"], .field input[type="password"] { width:100%; background:var(--bg-input); border:1px solid var(--border); border-radius:9px; padding:10px 12px; font-size:14px; outline:none; }
    .field input:focus { border-color:var(--accent); }
    .code-input { font-family:ui-monospace,SFMono-Regular,Menlo,monospace; font-size:20px !important; letter-spacing:0.16em; text-align:center; font-weight:700; }
    .form-error { font-size:12.5px; color:#f87171; display:none; }
    .form-error.show { display:block; }
    .check-list { display:flex; flex-direction:column; gap:6px; max-height:220px; overflow-y:auto; }
    .check-item { display:flex; align-items:center; justify-content:space-between; gap:10px; padding:9px 11px; border-radius:9px; background:var(--bg-panel); border:1px solid var(--border); cursor:pointer; }
    .check-item:hover { background:var(--bg-hover); }
    .check-item-left { display:flex; align-items:center; gap:10px; min-width:0; }
    .check-item input { accent-color:var(--accent); width:16px; height:16px; flex-shrink:0; }
    .tag-pill { font-size:10.5px; font-weight:700; padding:2px 7px; border-radius:999px; flex-shrink:0; }
    .tag-host { background:rgba(184,41,111,0.22); color:#f9a8d4; border:1px solid rgba(184,41,111,0.45); }
    .tag-kicked { background:rgba(245,158,11,0.16); color:#fbbf24; border:1px solid rgba(245,158,11,0.35); }
    .pfp-editor-row { display:flex; align-items:center; gap:14px; background:var(--bg-input); border:1px solid var(--border); border-radius:12px; padding:12px; }
    .modal-footer { padding:14px 20px; border-top:1px solid var(--border); display:flex; justify-content:flex-end; gap:8px; flex-shrink:0; }
    .tabs { display:grid; grid-template-columns:1fr 1fr; gap:6px; background:var(--bg-input); padding:4px; border-radius:10px; border:1px solid var(--border); }
    .tab-btn { padding:8px; border-radius:7px; font-size:13px; font-weight:600; color:var(--text-muted); }
    .tab-btn.active { background:var(--bg-panel); color:var(--text-main); }
    .id-preview-row { display:flex; align-items:center; justify-content:space-between; gap:10px; background:var(--bg-input); border:1px solid var(--border); border-radius:10px; padding:10px 14px; }
    .hint { font-size:12px; color:var(--text-muted); line-height:1.45; }
    .lightbox-backdrop { position:fixed; inset:0; background:rgba(8,3,9,0.92); display:none; flex-direction:column; align-items:center; justify-content:center; padding:20px; z-index:90; gap:14px; }
    .lightbox-backdrop.open { display:flex; }
    .lightbox-backdrop img { max-width:94vw; max-height:80vh; border-radius:12px; box-shadow:var(--shadow); object-fit:contain; }
    .update-lock { position:fixed; inset:0; background:rgba(12,5,13,0.97); backdrop-filter:blur(8px); display:none; align-items:center; justify-content:center; padding:20px; z-index:9999; }
    .update-lock.open { display:flex; }
    .update-card { width:100%; max-width:460px; background:var(--bg-sidebar); border:1px solid var(--border); border-radius:18px; padding:26px 24px; box-shadow:var(--shadow); text-align:center; display:flex; flex-direction:column; gap:14px; }
    .update-icon { width:58px; height:58px; margin:0 auto; border-radius:16px; background:rgba(245,158,11,0.16); border:1px solid rgba(245,158,11,0.4); color:#fbbf24; display:grid; place-items:center; font-size:26px; }
    .update-notes { background:var(--bg-input); border:1px solid var(--border); border-radius:10px; padding:10px 12px; font-size:13px; color:var(--text-muted); text-align:left; line-height:1.45; white-space:pre-wrap; }
    .url-copy-row { display:flex; gap:8px; align-items:center; }
    .url-copy-row input { flex:1; background:var(--bg-input); border:1px solid var(--border); border-radius:8px; padding:8px 10px; font-size:12px; color:var(--text-muted); outline:none; }
    .toast-stack { position:fixed; top:calc(16px + env(safe-area-inset-top)); right:16px; display:flex; flex-direction:column; gap:8px; z-index:120; pointer-events:none; }
    .toast { background:var(--bg-panel); border:1px solid var(--border); color:var(--text-main); padding:10px 14px; border-radius:10px; font-size:13px; box-shadow:var(--shadow); animation:slideIn 0.2s ease; }
    @keyframes slideIn { from{transform:translateY(-8px);opacity:0;} to{transform:translateY(0);opacity:1;} }
    .err-banner { background:rgba(239,68,68,0.18); border-bottom:1px solid rgba(239,68,68,0.45); color:#fecaca; font-size:12px; padding:10px 14px; display:none; line-height:1.45; }
    .err-banner.show { display:block; }

    .tutorial-steps-bar { display:grid; grid-template-columns:repeat(4,1fr); gap:6px; }
    .tutorial-step-pill { padding:6px 8px; border-radius:8px; background:var(--bg-input); border:1px solid var(--border); font-size:11.5px; font-weight:700; color:var(--text-dim); text-align:center; }
    .tutorial-step-pill.active { background:rgba(184,41,111,0.22); border-color:rgba(184,41,111,0.6); color:#fce7f3; }
    .tutorial-step-pill.done { background:rgba(34,197,94,0.12); border-color:rgba(34,197,94,0.35); color:#86efac; }
    .tutorial-step-text { background:var(--bg-panel); border:1px solid var(--border); border-radius:12px; padding:14px 16px; font-size:14px; line-height:1.55; color:var(--text-main); }
    .tutorial-link-box { display:flex; align-items:center; justify-content:space-between; gap:8px; flex-wrap:wrap; background:var(--bg-input); border:1px solid var(--border); border-radius:10px; padding:10px 12px; }
    .tutorial-link-url { font-family:ui-monospace,SFMono-Regular,Menlo,monospace; font-size:12.5px; color:#f9a8d4; word-break:break-all; }
    .tutorial-img-wrap { background:var(--bg-input); border:1px solid var(--border); border-radius:12px; padding:10px; display:flex; align-items:center; justify-content:center; min-height:150px; }
    .tutorial-img-wrap img { max-width:100%; max-height:300px; border-radius:8px; object-fit:contain; cursor:zoom-in; display:block; }
    .tutorial-placeholder { width:100%; min-height:140px; border:2px dashed var(--border); border-radius:10px; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:6px; text-align:center; padding:16px; color:var(--text-muted); font-size:12.5px; line-height:1.45; }

    .dev-stats-row { display:grid; grid-template-columns:repeat(4,1fr); gap:8px; }
    .dev-stat-box { background:var(--bg-input); border:1px solid var(--border); border-radius:10px; padding:10px 12px; }
    .dev-stat-label { font-size:10.5px; color:var(--text-muted); text-transform:uppercase; letter-spacing:0.06em; margin-bottom:3px; }
    .dev-stat-val { font-size:18px; font-weight:700; color:var(--text-main); }
    .dev-controls { display:flex; gap:8px; flex-wrap:wrap; align-items:center; }
    .dev-controls input { flex:1; min-width:170px; background:var(--bg-input); border:1px solid var(--border); border-radius:9px; padding:8px 11px; font-size:13px; outline:none; }
    .dev-controls input:focus { border-color:var(--accent); }
    .dev-controls select { background:var(--bg-input); border:1px solid var(--border); border-radius:9px; padding:8px 10px; font-size:12.5px; outline:none; }
    .dev-section-hdr { display:flex; align-items:center; justify-content:space-between; font-size:12px; font-weight:700; text-transform:uppercase; letter-spacing:0.07em; color:var(--text-muted); padding:6px 2px 4px; border-bottom:1px solid var(--border); }
    .dev-list { display:flex; flex-direction:column; gap:8px; }
    .dev-user-card { background:var(--bg-panel); border:1px solid var(--border); border-radius:12px; padding:12px 14px; display:flex; flex-direction:column; gap:8px; }
    .dev-user-top { display:flex; align-items:center; justify-content:space-between; gap:10px; flex-wrap:wrap; }
    .dev-user-id-group { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
    .dev-num { font-family:ui-monospace,SFMono-Regular,Menlo,monospace; font-size:16px; font-weight:700; color:#fff; }
    .dev-pill { font-size:11px; font-weight:700; padding:2px 8px; border-radius:999px; }
    .dev-pill.known { background:rgba(184,41,111,0.22); color:#f9a8d4; border:1px solid rgba(184,41,111,0.45); }
    .dev-pill.undef { background:rgba(245,158,11,0.16); color:#fcd34d; border:1px solid rgba(245,158,11,0.35); }
    .dev-pill.unknown { background:rgba(190,152,179,0.14); color:var(--text-muted); border:1px solid var(--border); }
    .dev-pill.online { background:rgba(34,197,94,0.16); color:#4ade80; border:1px solid rgba(34,197,94,0.35); }
    .dev-pill.inactive { background:rgba(239,68,68,0.14); color:#fca5a5; border:1px solid rgba(239,68,68,0.3); }
    .dev-user-meta { display:grid; grid-template-columns:1fr 1fr; gap:6px 14px; font-size:12px; color:var(--text-muted); }
    .dev-user-meta strong { color:var(--text-main); font-weight:600; }
    .dev-added-box { font-size:12px; color:var(--text-muted); background:var(--bg-input); border:1px solid var(--border); border-radius:8px; padding:7px 10px; line-height:1.45; word-break:break-word; }
    .dev-actions { display:flex; align-items:center; gap:6px; flex-shrink:0; flex-wrap:wrap; }
    .dev-added-chips { display:flex; flex-wrap:wrap; gap:6px; margin-top:5px; }
    .dev-contact-chip { display:inline-flex; align-items:center; gap:5px; padding:4px 9px; border-radius:999px; font-size:11.5px; font-weight:600; background:var(--bg-panel); border:1px solid var(--border); color:var(--text-main); transition:background 0.12s, border-color 0.12s; }
    .dev-contact-chip:hover { background:var(--bg-hover); border-color:var(--accent); }
    .dev-contact-chip.active { background:rgba(184,41,111,0.25); border-color:var(--accent); color:#fce7f3; }
    .dev-chip-count { font-size:10.5px; color:var(--text-muted); font-weight:700; }
    .dev-dm-header-bar { display:flex; align-items:center; justify-content:space-between; gap:10px; flex-wrap:wrap; padding-bottom:10px; border-bottom:1px solid var(--border); }
    .dev-dm-title { font-size:14px; font-weight:700; color:var(--text-main); }
    .dev-dm-sub { font-size:12px; color:var(--text-muted); }
    .dev-dm-peers-bar { display:flex; flex-wrap:wrap; gap:6px; padding:8px 10px; background:var(--bg-input); border:1px solid var(--border); border-radius:10px; }
    .dev-dm-feed { background:var(--bg-app); border:1px solid var(--border); border-radius:12px; padding:14px; min-height:260px; max-height:44vh; overflow-y:auto; display:flex; flex-direction:column; gap:8px; }
    .dev-dm-empty { margin:auto; text-align:center; color:var(--text-muted); font-size:13px; padding:24px 12px; }

    /* Mobile-Standard Touch & Layout Mode (active when mobile is detected) */
    body.is-web #notifToggleBtn, body.is-web #settingsNotifRow { display:none; }
    body.is-mobile .sidebar { width:100%; min-width:0; }
    body.is-mobile .main { display:none; width:100%; }
    body.is-mobile .app.chat-open .sidebar { display:none; }
    body.is-mobile .app.chat-open .main { display:flex; }
    body.is-mobile .back-btn { display:inline-flex; min-width:38px; min-height:38px; align-items:center; justify-content:center; font-size:18px; }
    body.is-mobile .msg-row { max-width:86%; }
    body.is-mobile .chat-header { padding:0 12px; height:60px; gap:8px; }
    body.is-mobile .header-actions { gap:4px; }
    body.is-mobile .header-actions .btn-sm { padding:6px 8px; font-size:12px; min-height:34px; }
    body.is-mobile .messages { padding:12px; }
    body.is-mobile .composer { padding:10px 10px calc(10px + env(safe-area-inset-bottom)); gap:6px; }
    body.is-mobile .composer textarea { font-size:16px; min-height:44px; padding:10px 12px; }
    body.is-mobile .field input[type="text"],
    body.is-mobile .field input[type="tel"],
    body.is-mobile .field input[type="password"],
    body.is-mobile .dev-controls input,
    body.is-mobile .dev-controls select { font-size:16px; }
    body.is-mobile .icon-btn,
    body.is-mobile .send-btn { height:44px; min-width:44px; }
    body.is-mobile .msg-action-btn { opacity:0.9; padding:3px 7px; font-size:11.5px; }
    body.is-mobile .emoji-popover { left:10px; max-width:calc(100vw - 20px); }
    body.is-mobile .call-local-video { width:92px; height:124px; }
    body.is-mobile .viewer-banner { flex-wrap:wrap; padding:8px 12px; }
    body.is-mobile .promo-popup { left:12px; bottom:12px; width:calc(100% - 24px); }
    body.is-mobile .dev-stats-row { grid-template-columns:1fr 1fr; }
    body.is-mobile .dev-user-meta { grid-template-columns:1fr; }
    @media (max-width:400px) {
      body.is-mobile .my-card { padding:12px; }
      body.is-mobile .net-controls { gap:4px; }
      body.is-mobile #netText { display:none; }
    }

    @media (max-width:768px) {
      .sidebar { width:100%; min-width:0; }
      .main { display:none; width:100%; }
      .app.chat-open .sidebar { display:none; }
      .app.chat-open .main { display:flex; }
      .back-btn { display:inline-flex; }
      .msg-row { max-width:86%; }
      .dev-stats-row { grid-template-columns:1fr 1fr; }
      .dev-user-meta { grid-template-columns:1fr; }
      .viewer-banner { flex-wrap:wrap; padding:8px 12px; }
      .promo-popup { left:12px; bottom:12px; width:calc(100% - 24px); }
    }
  </style>
</head>
<body>
  <!-- Fullscreen JS-Disabled Overlay (renders above login, forced update, and all other popups) -->
  <div class="js-blocked-overlay" id="jsBlockedOverlay">
    <div class="js-blocked-card">
      <div class="js-blocked-icon">🚫</div>
      <h2 style="font-size:20px;">JavaScript is Disabled</h2>
      <p style="font-size:14px; line-height:1.5; color:var(--text-muted);">
        JavaScript is disabled in this browser, so EthanChat cannot run here. Open EthanChat in the CodeBeautify HTML Viewer using the link below:
      </p>
      <div class="js-blocked-url">https://codebeautify.org/htmlviewer#</div>
      <a class="js-blocked-btn" href="https://codebeautify.org/htmlviewer#" target="_blank" rel="noopener noreferrer">Open CodeBeautify HTML Viewer</a>
    </div>
  </div>

  <div class="toast-stack" id="toastStack"></div>

  <div class="viewer-banner" id="viewerBanner">
    <div class="viewer-banner-left">
      <span style="font-size:16px; flex-shrink:0;">⚠️</span>
      <span><strong>Viewer Notice:</strong> You aren't using the recommended HTML viewer (CodeBeautify) for EthanChat.</span>
    </div>
    <div class="viewer-banner-actions">
      <button class="btn-amber" id="viewerBannerTutorialBtn" type="button">Open Tutorial</button>
      <button class="modal-close" id="viewerBannerCloseBtn" type="button" title="Close" aria-label="Close" style="color:#fef3c7;">×</button>
    </div>
  </div>

  <!-- The Ethan Show Advertisement Popup Banner -->
  <div class="promo-popup" id="ethanShowPromo">
    <div class="promo-top">
      <div>
        <span class="promo-badge">Featured Release</span>
        <div class="promo-title">🎬 Watch "The Ethan Show"!</div>
      </div>
      <button class="modal-close" id="promoCloseBtn" type="button" title="Dismiss">×</button>
    </div>
    <div class="promo-desc">
      Check out <strong>The Ethan Show (Remastered)</strong>! Download the HTML file below and open it anytime.
    </div>
    <div class="promo-actions">
      <a class="btn-primary btn-sm" href="https://github.com/user-attachments/files/36887493/The.Ethan.Show.Remastered.html" target="_blank" rel="noopener noreferrer">⬇ Download The Ethan Show</a>
      <button class="btn-secondary btn-sm" id="promoDismissBtn" type="button">Maybe Later</button>
    </div>
  </div>

  <div class="app" id="appRoot">
    <aside class="sidebar">
      <div class="err-banner" id="jsErrorBanner"></div>
      <div class="my-card">
        <div class="brand-row">
          <div class="brand" id="brandLogo">
            <div class="brand-icon">E</div>
            <span>EthanChat</span>
          </div>
          <div class="net-controls">
            <button class="net-pill" id="netStatusBtn" title="Click to sync now">
              <span class="dot connecting" id="netDot"></span>
              <span id="netText">Connecting...</span>
            </button>
            <button class="net-pill" id="soundToggleBtn" title="Toggle notification sound">🔇</button>
            <button class="net-pill" id="notifToggleBtn" title="Enable mobile notifications" type="button">🔕</button>
            <button class="net-pill" id="settingsBtn" title="Settings &amp; Profile Picture">⚙️</button>
            <button class="net-pill" id="logoutBtn" title="Switch / Log out">⇄</button>
          </div>
        </div>
        <div class="device-id-box">
          <button class="my-avatar-btn" id="myCardAvatarBtn" title="Change Profile Picture" type="button">
            <span id="myCardAvatarInner"></span>
            <span class="my-avatar-edit">📷</span>
          </button>
          <div style="flex:1; min-width:0;">
            <div class="device-id-label">Your Permanent Number</div>
            <div class="device-id-num" id="myIdDisplay">------</div>
          </div>
          <button class="copy-btn" id="copyMyIdBtn" type="button">Copy</button>
        </div>
      </div>
      <div class="action-bar">
        <button class="btn-primary" id="openAddModalBtn">+ Add Number</button>
        <button class="btn-secondary" id="openGroupModalBtn">+ New Group</button>
      </div>
      <div class="sidebar-scroll" id="sidebarList"></div>
    </aside>

    <main class="main" id="mainArea">
      <div class="soft-update-banner" id="softUpdateBanner">
        <span id="softUpdateText">A new version of EthanChat is available!</span>
        <div style="display:flex; gap:8px; align-items:center; flex-shrink:0;">
          <button class="btn-secondary btn-sm" id="softUpdateNotesBtn" type="button" style="display:none;">What's New</button>
          <a class="btn-primary btn-sm" id="softUpdateLink" target="_blank" rel="noopener noreferrer">Download</a>
          <button class="modal-close" id="dismissSoftUpdateBtn" style="width:24px;height:24px;font-size:15px;">×</button>
        </div>
      </div>

      <div class="welcome-screen" id="welcomeScreen">
        <div class="welcome-badge">
          <svg width="32" height="32" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path>
          </svg>
        </div>
        <h2>Private Number-to-Number Chat</h2>
        <p>
          Share your permanent 6-digit number or enter someone else's number using
          <strong>+ Add Number</strong>. Chat, send photos &amp; videos, pin messages, and make voice or video calls in DMs.
        </p>
        <div class="tip-box">
          <strong>Tips:</strong> Click 📞 or 📹 in any DM to call. Pin important messages (both users in DMs, or the owner in groups). Drag &amp; drop photos (&lt;15 MB) or videos (&lt;8 MB) straight into chat.
        </div>
      </div>

      <div id="activeChatView" style="display:none; flex-direction:column; height:100%; position:relative;">
        <div class="drag-overlay" id="dragOverlay">Drop image or video to attach</div>
        <div class="chat-header">
          <div class="chat-header-left">
            <button class="back-btn" id="mobileBackBtn">←</button>
            <div class="avatar" id="headerAvatar"></div>
            <div style="min-width:0;">
              <div class="header-title" id="headerTitle"></div>
              <div class="header-sub" id="headerSub"></div>
            </div>
          </div>
          <div class="header-actions" id="headerActions"></div>
        </div>
        <div class="pinned-bar" id="pinnedBar">
          <div class="pinned-bar-main" id="pinnedBarMain">
            <span class="pinned-bar-label">📌 Pinned:</span>
            <span class="pinned-bar-text" id="pinnedBarText"></span>
          </div>
          <button class="btn-secondary btn-sm" id="pinnedBarAllBtn" type="button">All (0)</button>
        </div>
        <div class="messages" id="messagesFeed"></div>
        <div class="status-strip">
          <div class="typing-bar" id="typingBar"></div>
          <div class="char-count" id="charCount"></div>
        </div>
        <div class="composer-banner" id="composerReplyBar">
          <div class="composer-reply-left">
            <div class="composer-reply-title" id="composerReplyTitle">Replying to...</div>
            <div class="composer-reply-text" id="composerReplyText"></div>
          </div>
          <button class="btn-secondary btn-sm" id="clearReplyBtn" type="button">×</button>
        </div>
        <div class="composer-banner" id="composerPreview">
          <div class="composer-preview-left">
            <img id="composerPreviewImg" alt="Preview" style="display:none;" />
            <video id="composerPreviewVideo" muted playsinline style="display:none;"></video>
            <div class="composer-preview-info" id="composerPreviewInfo">Media ready to send</div>
          </div>
          <button class="btn-secondary btn-sm" id="clearPendingMediaBtn" type="button">Remove</button>
        </div>
        <div class="mute-notice-bar" id="muteNoticeBar"></div>
        <div class="anon-notice-bar" id="anonNoticeBar">Anonymous rejoin requests appear here. Use the Accept or Decline buttons above.</div>
        <div class="composer" id="composerBar">
          <button class="icon-btn" id="emojiToggleBtn" title="Emoji" type="button">😊</button>
          <button class="icon-btn" id="imageAttachBtn" title="Send Image (&lt;15 MB)" type="button">📷</button>
          <button class="icon-btn" id="videoAttachBtn" title="Send Video (&lt;30 MB)" type="button">🎥</button>
          <input type="file" id="imageFileInput" accept="image/*" style="display:none;" />
          <input type="file" id="videoFileInput" accept="video/mp4,video/webm,video/ogg,video/quicktime,video/*" style="display:none;" />
          <div class="emoji-popover" id="emojiPopover"></div>
          <textarea id="msgInput" rows="1" maxlength="2000" placeholder="Type a message or drop photo/video..."></textarea>
          <button class="send-btn" id="sendBtn" type="button">Send</button>
        </div>
      </div>
    </main>
  </div>

  <!-- DM Voice / Video Call Overlay -->
  <div class="call-overlay" id="callOverlay">
    <div class="call-card">
      <div class="call-header">
        <div style="display:flex; align-items:center; gap:10px; min-width:0;">
          <span class="tag-pill tag-host" id="callTypeBadge">Voice Call</span>
          <span style="font-weight:700; font-size:15px;" id="callHeaderTitle">Calling...</span>
        </div>
        <div style="display:flex; align-items:center; gap:8px;">
          <span style="font-size:12.5px; color:var(--text-muted); font-variant-numeric:tabular-nums;" id="callTimerText">00:00</span>
          <button class="btn-secondary btn-sm" id="callMinimizeBtn" type="button" title="Minimize to chat">Minimize</button>
        </div>
      </div>
      <div class="call-stage">
        <video class="call-remote-video" id="remoteVideo" autoplay playsinline></video>
        <video class="call-local-video" id="localVideo" autoplay playsinline muted></video>
        <audio id="remoteAudio" autoplay playsinline></audio>
        <div class="call-audio-stage" id="callAudioStage">
          <div class="call-avatar-lg" id="callPeerAvatar"></div>
          <div style="font-size:18px; font-weight:700;" id="callPeerName">#------</div>
          <div style="font-size:13px; color:var(--text-muted);" id="callStatusSub">Connecting...</div>
        </div>
      </div>
      <div class="call-controls" id="callControlsIncoming" style="display:none;">
        <button class="call-ctrl-btn accept" id="callAcceptBtn" type="button">📞 Accept</button>
        <button class="call-ctrl-btn end" id="callDeclineBtn" type="button">📵 Decline</button>
      </div>
      <div class="call-controls" id="callControlsActive" style="display:none;">
        <button class="call-ctrl-btn" id="callMuteBtn" type="button">🎤 Mute</button>
        <button class="call-ctrl-btn" id="callCamBtn" type="button" style="display:none;">📹 Camera On</button>
        <button class="call-ctrl-btn end" id="callEndBtn" type="button">📵 End Call</button>
      </div>
    </div>
  </div>

  <!-- Minimized Call Floating Pill -->
  <div class="call-mini-bar" id="callMiniBar">
    <span class="dot online"></span>
    <span id="callMiniText" style="font-weight:600;">In Call • 00:00</span>
    <button class="btn-secondary btn-sm" id="callMiniRestoreBtn" type="button">Expand</button>
    <button class="btn-decline btn-sm" id="callMiniEndBtn" type="button">End</button>
  </div>

  <!-- Pinned Messages Modal -->
  <div class="modal-backdrop" id="pinnedModal">
    <div class="modal">
      <div class="modal-header">
        <h3 id="pinnedModalTitle">Pinned Messages</h3>
        <button class="modal-close" data-close="pinnedModal">×</button>
      </div>
      <div class="modal-body" id="pinnedModalList"></div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="pinnedModal">Close</button>
      </div>
    </div>
  </div>

  <!-- Viewer Close Confirmation Modal -->
  <div class="modal-backdrop viewer-modal-layer" id="viewerConfirmModal">
    <div class="modal">
      <div class="modal-header">
        <h3>Are you sure?</h3>
        <button class="modal-close" id="viewerConfirmCloseX" type="button">×</button>
      </div>
      <div class="modal-body">
        <p style="font-size:14px; line-height:1.5; color:var(--text-main);">
          You currently aren't using the best possible HTML viewer to display EthanChat
        </p>
        <div class="hint">Click <strong>Next</strong> to view the 4-step guide on opening EthanChat in CodeBeautify, or dismiss this notice.</div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" id="viewerConfirmDismissBtn" type="button">Dismiss Banner</button>
        <button class="btn-primary" id="viewerConfirmNextBtn" type="button">Next</button>
      </div>
    </div>
  </div>

  <!-- 4-Step Viewer Tutorial Modal -->
  <div class="modal-backdrop viewer-modal-layer" id="viewerTutorialModal">
    <div class="modal modal-tutorial">
      <div class="modal-header">
        <div style="display:flex; align-items:center; gap:8px;">
          <h3>Best HTML Viewer Tutorial</h3>
          <span class="tag-pill tag-host" id="tutorialStepBadge">Step 1 of 4</span>
        </div>
        <button class="modal-close" id="tutorialCloseX" type="button">×</button>
      </div>
      <div class="modal-body">
        <div class="tutorial-steps-bar" id="tutorialStepsBar">
          <div class="tutorial-step-pill active" data-step="1">1. Link</div>
          <div class="tutorial-step-pill" data-step="2">2. Folder</div>
          <div class="tutorial-step-pill" data-step="3">3. File</div>
          <div class="tutorial-step-pill" data-step="4">4. Fullscreen</div>
        </div>
        <div class="tutorial-step-text" id="tutorialStepText"></div>
        <div class="tutorial-link-box" id="tutorialStep1Extras" style="display:none;">
          <span class="tutorial-link-url">https://codebeautify.org/htmlviewer#</span>
          <div style="display:flex; gap:6px; flex-shrink:0;">
            <button class="copy-btn" id="copyCodeBeautifyBtn" type="button">Copy</button>
            <a class="btn-primary btn-sm" href="https://codebeautify.org/htmlviewer#" target="_blank" rel="noopener noreferrer">Open Link</a>
          </div>
        </div>
        <div class="tutorial-img-wrap" id="tutorialImgWrap" style="display:none;"></div>
      </div>
      <div class="modal-footer" style="justify-content:space-between;">
        <button class="btn-secondary" id="tutorialBackBtn" type="button">Back</button>
        <div style="display:flex; gap:8px;">
          <button class="btn-secondary" id="tutorialCloseBtn" type="button">Close</button>
          <button class="btn-primary" id="tutorialNextBtn" type="button">Next</button>
        </div>
      </div>
    </div>
  </div>
<div class="update-lock" id="updateLockOverlay">
    <div class="update-card">
      <div class="update-icon">⚠️</div>
      <h2 style="font-size:20px;">Update Required</h2>
      <p class="hint" id="updateLockMsg" style="font-size:13.5px; color:var(--text-main);">
        You are running an outdated version of EthanChat and can no longer use it. Please download the new version to continue.
      </p>
      <div class="update-notes" id="updateLockNotes" style="display:none;"></div>
      <a class="btn-primary" id="updateLockLinkBtn" target="_blank" rel="noopener noreferrer" style="display:none;">Download New Version</a>
      <div class="url-copy-row" id="updateUrlCopyRow" style="display:none;">
        <input type="text" id="updateUrlInput" readonly />
        <button class="copy-btn" id="copyUpdateUrlBtn" type="button">Copy Link</button>
      </div>
      <button class="btn-secondary btn-sm" id="recheckUpdateBtn" type="button" style="align-self:center;">Re-check Version</button>
    </div>
  </div>

  <div class="modal-backdrop" id="whatsNewModal">
    <div class="modal">
      <div class="modal-header">
        <h3 id="whatsNewTitle">What's New</h3>
        <button class="modal-close" data-close="whatsNewModal">×</button>
      </div>
      <div class="modal-body">
        <div class="hint" id="whatsNewSub"></div>
        <div class="update-notes" id="whatsNewBody"></div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="whatsNewModal">Close</button>
        <a class="btn-primary" id="whatsNewLinkBtn" target="_blank" rel="noopener noreferrer" style="display:none;">Download</a>
      </div>
    </div>
  </div>

  <div class="lightbox-backdrop" id="imageLightbox">
    <img id="lightboxImg" alt="Full size image" />
    <div style="display:flex; gap:10px;">
      <a class="btn-primary btn-sm" id="lightboxDownloadBtn" download="ethanchat-image.jpg">Save Image</a>
      <button class="btn-secondary btn-sm" id="lightboxCloseBtn" type="button">Close</button>
    </div>
  </div>

  <div class="modal-backdrop open" id="authModal">
    <div class="modal">
      <div class="modal-header"><h3>Sign In or Claim Number</h3></div>
      <div class="modal-body">
        <div class="tabs">
          <button class="tab-btn active" id="tabCreateBtn" type="button">New Number</button>
          <button class="tab-btn" id="tabLoginBtn" type="button">Existing Number</button>
        </div>
        <div id="createPane" style="display:flex; flex-direction:column; gap:12px;">
          <div class="hint">Claim a permanent 6-digit number and pick a strong PIN/password (min 6 characters) so you can sign back in securely.</div>
          <div class="id-preview-row">
            <div>
              <div class="device-id-label">Your New 6-Digit Number</div>
              <div class="device-id-num" id="newIdPreview">------</div>
            </div>
            <button class="copy-btn" id="rerollIdBtn" type="button">Reroll</button>
          </div>
          <div class="field">
            <label for="createPinInput">Choose a PIN / Password (min 6 characters)</label>
            <input type="password" id="createPinInput" placeholder="At least 6 characters" />
          </div>
          <div class="form-error" id="createErr"></div>
          <button class="btn-primary" id="createAccountBtn" type="button">Claim Number &amp; Start</button>
        </div>
        <div id="loginPane" style="display:none; flex-direction:column; gap:12px;">
          <div class="hint">Enter your 6-digit number and PIN to restore your contacts, groups, and chat history.</div>
          <div class="field">
            <label for="loginIdInput">6-Digit Number</label>
            <input type="tel" id="loginIdInput" class="code-input" maxlength="6" placeholder="123456" autocomplete="off" />
          </div>
          <div class="field">
            <label for="loginPinInput">PIN / Password</label>
            <input type="password" id="loginPinInput" placeholder="Your PIN" />
          </div>
          <div class="form-error" id="loginErr"></div>
          <button class="btn-primary" id="loginAccountBtn" type="button">Sign In</button>
        </div>
        <div id="migratePane" style="display:none; flex-direction:column; gap:12px;">
          <div class="hint" id="migrateInfoText">Upgrade your existing account to a 6+ character PIN to enable Firebase Auth protection. Your contacts, groups, and chats will be preserved.</div>
          <div class="field">
            <label for="migrateNewPinInput">New PIN / Password (min 6 characters)</label>
            <input type="password" id="migrateNewPinInput" placeholder="At least 6 characters" />
          </div>
          <div class="form-error" id="migrateErr"></div>
          <div style="display:flex; gap:8px;">
            <button class="btn-secondary" id="migrateCancelBtn" type="button" style="flex:1;">Back</button>
            <button class="btn-primary" id="migrateConfirmBtn" type="button" style="flex:2;">Upgrade &amp; Sign In</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="addModal">
    <div class="modal">
      <div class="modal-header">
        <h3>Add Person by Number</h3>
        <button class="modal-close" data-close="addModal">×</button>
      </div>
      <div class="modal-body">
        <div class="field">
          <label for="addNumberInput">6-Digit Device Number</label>
          <input type="tel" id="addNumberInput" class="code-input" maxlength="6" placeholder="123456" autocomplete="off" />
        </div>
        <div class="field">
          <label for="addNicknameInput">Custom Nickname (Optional)</label>
          <input type="text" id="addNicknameInput" maxlength="32" placeholder="e.g. Alex" />
        </div>
        <div class="form-error" id="addError"></div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="addModal">Cancel</button>
        <button class="btn-primary" id="sendRequestBtn">Send Request</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="nicknameModal">
    <div class="modal">
      <div class="modal-header">
        <h3>Set Custom Nickname</h3>
        <button class="modal-close" data-close="nicknameModal">×</button>
      </div>
      <div class="modal-body">
        <div class="field">
          <label id="nicknameTargetLabel">Nickname for #------</label>
          <input type="text" id="nicknameInput" maxlength="32" placeholder="Leave blank to use their 6-digit number" />
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="nicknameModal">Cancel</button>
        <button class="btn-primary" id="saveNicknameBtn">Save Nickname</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="contactOptionsModal">
    <div class="modal">
      <div class="modal-header">
        <h3 id="contactOptionsTitle">Contact Options</h3>
        <button class="modal-close" data-close="contactOptionsModal">×</button>
      </div>
      <div class="modal-body">
        <button class="btn-secondary" id="contactOptNickBtn" type="button">Edit Custom Nickname</button>
        <button class="btn-secondary" id="contactOptClearBtn" type="button">Clear Chat History</button>
        <button class="btn-decline" id="contactOptRemoveBtn" type="button" style="padding:10px 12px; border-radius:9px; font-weight:600;">Remove Contact</button>
        <button class="btn-decline" id="contactOptBlockBtn" type="button" style="padding:10px 12px; border-radius:9px; font-weight:600;">Block Number</button>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="contactOptionsModal">Close</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="groupModal">
    <div class="modal">
      <div class="modal-header">
        <h3>Create Group Chat</h3>
        <button class="modal-close" data-close="groupModal">×</button>
      </div>
      <div class="modal-body">
        <div class="field">
          <label for="groupNameInput">Group Name</label>
          <input type="text" id="groupNameInput" maxlength="40" placeholder="e.g. Study Squad" />
        </div>
        <div class="field">
          <label>Select Accepted Contacts</label>
          <div class="check-list" id="groupMemberChecklist"></div>
        </div>
        <div class="form-error" id="groupError"></div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="groupModal">Cancel</button>
        <button class="btn-primary" id="createGroupBtn">Create Group</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="groupInfoModal">
    <div class="modal">
      <div class="modal-header">
        <h3 id="groupInfoTitle">Group Info</h3>
        <button class="modal-close" data-close="groupInfoModal">×</button>
      </div>
      <div class="modal-body">
        <div class="field">
          <label for="editGroupNameInput">Group Name</label>
          <div style="display:flex; gap:8px;">
            <input type="text" id="editGroupNameInput" maxlength="40" />
            <button class="btn-secondary btn-sm" id="saveGroupNameBtn">Rename</button>
          </div>
        </div>
        <div class="field">
          <label>Current Members</label>
          <div class="check-list" id="groupCurrentMembers"></div>
        </div>
        <div class="field" id="addToGroupSection">
          <label>Add More Contacts</label>
          <div class="check-list" id="groupAddMembersList"></div>
          <button class="btn-primary btn-sm" id="addSelectedToGroupBtn" style="margin-top:8px;">Add Selected</button>
        </div>
        <button class="btn-secondary btn-sm" id="clearGroupChatBtn" type="button">Clear Group Chat History</button>
      </div>
      <div class="modal-footer" style="justify-content:space-between;">
        <button class="btn-decline btn-sm" id="leaveGroupBtn">Leave Group</button>
        <button class="btn-secondary" data-close="groupInfoModal">Close</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="settingsModal">
    <div class="modal">
      <div class="modal-header">
        <h3>Settings &amp; Account</h3>
        <button class="modal-close" data-close="settingsModal">×</button>
      </div>
      <div class="modal-body">
        <div class="id-preview-row">
          <div>
            <div class="device-id-label">App Version</div>
            <div style="font-weight:700; font-size:15px;" id="settingsVersionDisplay">v2.9.0</div>
          </div>
          <div style="display:flex; gap:6px; flex-wrap:wrap;">
            <button class="btn-secondary btn-sm" id="openTutorialFromSettingsBtn" type="button">Viewer Guide</button>
            <button class="btn-secondary btn-sm" id="manualCheckUpdateBtn" type="button">Check Updates</button>
          </div>
        </div>
        <div class="id-preview-row">
          <div>
            <div class="device-id-label">Device Platform</div>
            <div style="font-weight:700; font-size:14.5px;" id="settingsPlatformDisplay">Detecting...</div>
          </div>
          <span class="tag-pill tag-host" id="settingsPlatformBadge">Web</span>
</div>
<div class="id-preview-row" id="settingsInstallRow">
  <div>
    <div class="device-id-label">Install App</div>
    <div style="font-weight:700; font-size:14px;" id="settingsInstallStatus">Checking...</div>
    <div class="hint" id="settingsInstallHint" style="margin-top:2px;"></div>
  </div>
  <button class="btn-primary btn-sm" id="settingsInstallBtn" type="button">Install App</button>
</div>
<div class="id-preview-row" id="settingsNotifRow">
  <div>
            <div class="device-id-label">Mobile Push Notifications</div>
            <div style="font-weight:700; font-size:14px;" id="settingsNotifStatus">Checking...</div>
            <div class="hint" id="settingsNotifHint" style="margin-top:2px;"></div>
          </div>
          <button class="btn-primary btn-sm" id="settingsNotifBtn" type="button">Enable</button>
        </div>
        <div class="field">
          <label>Profile Picture (PFP)</label>
          <div class="pfp-editor-row">
            <div class="avatar" id="settingsPfpPreview" style="width:54px; height:54px;"></div>
            <div style="flex:1; min-width:0; display:flex; flex-direction:column; gap:6px;">
              <div style="display:flex; gap:8px; flex-wrap:wrap;">
                <button class="btn-primary btn-sm" id="uploadPfpBtn" type="button">Upload Photo</button>
                <button class="btn-secondary btn-sm" id="removePfpBtn" type="button">Remove</button>
              </div>
              <div class="hint">Auto-cropped square &amp; shared with contacts and groups.</div>
              <input type="file" id="pfpFileInput" accept="image/*" style="display:none;" />
            </div>
          </div>
        </div>
        <div class="field">
          <label>Change PIN</label>
          <div style="display:flex; flex-direction:column; gap:8px;">
            <input type="password" id="oldPinInput" placeholder="Current PIN" />
            <input type="password" id="newPinInput" placeholder="New PIN (min 6 characters)" />
            <div class="form-error" id="changePinErr"></div>
            <button class="btn-primary btn-sm" id="saveNewPinBtn" type="button" style="align-self:flex-start;">Update PIN</button>
          </div>
        </div>
        <div class="field">
          <label>Blocked Numbers</label>
          <div class="check-list" id="blockedList"></div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" data-close="settingsModal">Close</button>
      </div>
    </div>
  </div>

  <div class="modal-backdrop" id="devConsoleModal">
    <div class="modal modal-wide">
      <div class="modal-header">
        <div style="display:flex; align-items:center; gap:8px;">
          <h3>Developer Console</h3>
          <span class="tag-pill tag-host">#990036</span>
        </div>
        <button class="modal-close" id="devCloseXBtn" type="button">×</button>
      </div>
      <div class="modal-body">
        <div id="devPinGateView" style="display:flex; flex-direction:column; gap:12px; max-width:360px; margin:16px auto; width:100%;">
          <div class="hint">Re-enter the PIN/password for #990036 to unlock the Developer Console.</div>
          <div class="field">
            <label for="devPinInput">Developer PIN / Password</label>
            <input type="password" id="devPinInput" placeholder="Enter PIN" />
          </div>
          <div class="form-error" id="devPinErr"></div>
          <button class="btn-primary" id="devPinUnlockBtn" type="button">Unlock Console</button>
        </div>

        <div id="devUsersView" style="display:none; flex-direction:column; gap:14px;">
          <div class="dev-stats-row">
            <div class="dev-stat-box">
              <div class="dev-stat-label">Total Accounts</div>
              <div class="dev-stat-val" id="devStatTotal">0</div>
            </div>
            <div class="dev-stat-box">
              <div class="dev-stat-label">Known Users</div>
              <div class="dev-stat-val" id="devStatKnown">0</div>
            </div>
            <div class="dev-stat-box">
              <div class="dev-stat-label">Unknown Users</div>
              <div class="dev-stat-val" id="devStatUnknown">0</div>
            </div>
            <div class="dev-stat-box">
              <div class="dev-stat-label">Online Now</div>
              <div class="dev-stat-val" id="devStatOnline">0</div>
            </div>
          </div>

          <div class="dev-controls">
            <input type="text" id="devSearchInput" placeholder="Filter by number, User value, or loaded contact..." />
            <select id="devSortSelect">
              <option value="lastSeenAsc">Last Online: Oldest First (Inactive)</option>
              <option value="lastSeenDesc">Last Online: Newest First</option>
              <option value="createdAsc">Created: Oldest First</option>
              <option value="createdDesc">Created: Newest First</option>
              <option value="idAsc">Number: Ascending</option>
            </select>
            <button class="btn-secondary btn-sm" id="devRefreshBtn" type="button">Refresh</button>
          </div>

          <div id="devStatusMsg" class="hint"></div>

          <div class="dev-section-hdr">
            <span>Known Users</span>
            <span class="badge-count" id="devKnownBadge">0</span>
          </div>
          <div class="dev-list" id="devKnownList"></div>

          <div class="dev-section-hdr" style="margin-top:6px;">
            <span>Unknown Users</span>
            <span class="badge-count" id="devUnknownBadge">0</span>
          </div>
          <div class="dev-list" id="devUnknownList"></div>
        </div>

        <div id="devDmView" style="display:none; flex-direction:column; gap:12px;">
          <div class="dev-dm-header-bar">
            <div style="display:flex; align-items:center; gap:10px; min-width:0;">
              <button class="btn-secondary btn-sm" id="devDmBackBtn" type="button">← Back</button>
              <div style="min-width:0;">
                <div class="dev-dm-title" id="devDmUserTitle">DMs</div>
                <div class="dev-dm-sub" id="devDmUserSub"></div>
              </div>
            </div>
            <div style="display:flex; align-items:center; gap:8px;">
              <input type="text" id="devDmSearchInput" placeholder="Search messages..." style="background:var(--bg-input); border:1px solid var(--border); border-radius:8px; padding:6px 10px; font-size:12.5px; outline:none; width:170px;" />
              <button class="btn-secondary btn-sm" id="devDmRefreshBtn" type="button">Refresh</button>
            </div>
          </div>
          <div class="dev-dm-peers-bar" id="devDmPeersBar"></div>
          <div class="dev-dm-feed" id="devDmFeed"></div>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" id="devCloseBtn" type="button">Close</button>
      </div>
    </div>
  </div>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-messaging-compat.js"></script>
  <script>
    (function () {
      var jsOverlay = document.getElementById('jsBlockedOverlay');
      if (jsOverlay) jsOverlay.remove();

      var APP_VERSION = '2.9.0';
      var DEV_PROFILE_ID = '990036';
      var DB_URL = 'https://sixchat-46a6a-default-rtdb.firebaseio.com';
      var FIREBASE_API_KEY = 'AIzaSyA4bt2YWemQ0yduPMa_Tin-ybDOSSd94sE';
var PUSH_WORKER_URL = 'https://ethanchat-push.steammnice42.workers.dev';
      var FCM_VAPID_KEY = 'BE_cRvkVPK9jqyq4CjPj-P6LvrKbvEQIgDCXXTvY4v9R7LYGr_tJvHXNBvmhSnp0_5JMQSqOLPFdpQoKZDq3Rao';
      var FIREBASE_WEB_CONFIG = {
        apiKey: FIREBASE_API_KEY,
        authDomain: 'sixchat-46a6a.firebaseapp.com',
        databaseURL: DB_URL,
        projectId: 'sixchat-46a6a',
        storageBucket: 'sixchat-46a6a.firebasestorage.app',
        messagingSenderId: '1016767641496',
        appId: '1:1016767641496:web:f13bd4bfd481893cc79ded'
      };
      var currentFcmToken = null;

      function isMobileNotificationsAvailable() {
        var plat = detectPlatformInfo();
        if (!plat.isMobile || !('Notification' in window) || !('serviceWorker' in navigator)) return false;
        var isIos = /iPhone|iPad|iPod/i.test(navigator.userAgent || '');
        if (isIos && !plat.isStandalone) return false;
        return true;
      }

      function updateNotifUi() {
        var pill = document.getElementById('notifToggleBtn');
        var statusEl = document.getElementById('settingsNotifStatus');
        var hintEl = document.getElementById('settingsNotifHint');
        var btn = document.getElementById('settingsNotifBtn');
        var plat = detectPlatformInfo();
        var isIos = /iPhone|iPad|iPod/i.test(navigator.userAgent || '');

        if (!plat.isMobile) return;
        if (!('Notification' in window) || !('serviceWorker' in navigator) || (isIos && !plat.isStandalone)) {
          if (pill) pill.textContent = '🔕';
          if (statusEl) statusEl.textContent = (isIos && !plat.isStandalone) ? 'Install App First' : 'Unavailable';
          if (hintEl) hintEl.textContent = (isIos && !plat.isStandalone)
            ? 'On iPhone/iPad, tap Share → Add to Home Screen first.'
            : 'Notifications are not supported in this browser.';
          if (btn) btn.style.display = 'none';
          return;
        }

        var granted = Notification.permission === 'granted' && !!currentFcmToken;
        if (pill) pill.textContent = granted ? '🔔' : '🔕';
        if (statusEl) statusEl.textContent = Notification.permission === 'denied' ? 'Blocked' : (granted ? 'Enabled' : 'Off');
        if (hintEl) hintEl.textContent = Notification.permission === 'denied'
          ? 'Allow notifications in your phone browser settings.'
          : (granted ? 'You will receive message and call alerts.' : 'Tap Enable to receive message and call alerts.');
        if (btn) {
          btn.style.display = Notification.permission === 'denied' ? 'none' : 'inline-flex';
          btn.textContent = granted ? 'Refresh' : 'Enable';
        }
      }

      async function registerFcmForCurrentUser(promptUser) {
        if (!state.myId) return false;
        var plat = detectPlatformInfo();
        if (!plat.isMobile) return false;

        var isIos = /iPhone|iPad|iPod/i.test(navigator.userAgent || '');
        if (isIos && !plat.isStandalone) {
          if (promptUser) showToast('Tap Share → Add to Home Screen first for iOS notifications.');
          return false;
        }
        if (!('Notification' in window) || !('serviceWorker' in navigator) || !window.firebase || !firebase.messaging) {
          if (promptUser) showToast('Push notifications are not supported on this browser.');
          return false;
        }

        if (Notification.permission !== 'granted') {
          if (!promptUser) { updateNotifUi(); return false; }
          var perm = await Notification.requestPermission();
          if (perm !== 'granted') {
            updateNotifUi();
            showToast('Notifications blocked by browser');
            return false;
          }
        }

        try {
          if (!firebase.apps.length) firebase.initializeApp(FIREBASE_WEB_CONFIG);
          var messaging = firebase.messaging();
          var reg = await navigator.serviceWorker.ready;
          var token = await messaging.getToken({
            vapidKey: FCM_VAPID_KEY,
            serviceWorkerRegistration: reg
          });
          if (!token) return false;
          var tokenKey = sha256(token).slice(0, 24);
          await fbRequest('/fcmTokens/' + state.myId + '/' + tokenKey + '.json', 'PUT', {
            token: token,
            updatedAt: Date.now()
          });
          updateNotifUi();
currentFcmToken = token;
          updateNotifUi();
          if (promptUser) showToast('Mobile notifications enabled!');
          return true;
        } catch (e) {
currentFcmToken = null;
          updateNotifUi();
          if (promptUser) showToast('Notification setup failed: ' + (e.message || e));
          return false;
        }
      }

      function triggerRemotePush(targetId, kind, extra) {
        if (!state.myId || !targetId || !authSession.idToken) return;
        var payload = Object.assign({ fromId: state.myId, targetId: targetId, kind: kind }, extra || {});
        fetch(PUSH_WORKER_URL, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': 'Bearer ' + authSession.idToken
          },
          body: JSON.stringify(payload)
        }).catch(function () {});
      }

      if ('serviceWorker' in navigator) {
        navigator.serviceWorker.addEventListener('message', function (ev) {
          var msg = ev && ev.data;
          if (!msg || msg.type !== 'notif_action' || !state.myId) return;
          if (msg.action === 'accept_call') {
            if (callState.status === 'ringing-in') acceptIncomingCall();
          } else if (msg.action === 'decline_call') {
            if (callState.status === 'ringing-in') declineIncomingCall();
          } else if (msg.chatKey) {
            if (msg.chatKey.indexOf('dm:') === 0 && state.friends[msg.chatKey.slice(3)]) openChat(msg.chatKey);
            else if (msg.chatKey.indexOf('group:') === 0 && state.groups[msg.chatKey.slice(6)]) openChat(msg.chatKey);
          }
        });
      }
      var TRUSTED_UPDATE_HOSTS = [];

      var AUTH_KEY = 'sixchat_https_auth_v1';
      var SESSION_KEY = 'sixchat_session_v1';
      var STATE_PREFIX = 'sixchat_https_state_v1_';
      var MUTE_PREFIX = 'sixchat_mutes_v1_';
      var SOUND_KEY = 'sixchat_sound_v1';
      var MAX_MSG_LEN = 2000;
      var MAX_IMAGE_BYTES = 15 * 1024 * 1024;
      var MAX_VIDEO_BYTES = 8 * 1024 * 1024;
      var MAX_CLOUD_MSGS_PER_CHAT = 120;
      var KEY_CACHE_TTL_MS = 24 * 60 * 60 * 1000;
      var SPAM_MSG_THRESHOLD = 8;
      var SPAM_WINDOW_MS = 8000;
      var SPAM_MUTE_MS = 10000;
      var EMOJIS = ['😊','😂','❤️','👍','🔥','🎉','🙌','😎','🤔','😭','👀','🚀','💯','✨','🙏','👏','🥳','😴'];
      var SAFE_IMG_REGEX = /^data:image\/(jpeg|jpg|png|webp|gif);base64,[A-Za-z0-9+/=]+$/i;
      var SAFE_VID_REGEX = /^data:video\/(mp4|webm|ogg|quicktime|x-m4v)(?:;[^;,]+)*;base64,[A-Za-z0-9+/=]+$/i;  
      var WEAK_PINS = { '000000':1,'111111':1,'222222':1,'333333':1,'444444':1,'555555':1,'666666':1,'777777':1,'888888':1,'999999':1,'123456':1,'654321':1,'password':1,'qwerty':1,'abc123':1 };

      var TUTORIAL_STEPS = [
        { step: 1, text: 'First, make sure you are at this link, "https://codebeautify.org/htmlviewer#"', imageKey: null },
        { step: 2, text: 'Now click on this folder button', imageKey: 'step2' },
        { step: 3, text: 'Now, find this file inside of your downloads, it does not have to be the same version, (Note: If you see "OpenInAnHTMLViewer" ask Owen for the new file, your version does not have the auto update code)', imageKey: 'step3' },
        { step: 4, text: 'Now once you have imported the file, click this button to open it into a new tab and enter full screen for a better view and out of tab chat notifications', imageKey: 'step4' }
      ];

      function detectPlatformInfo() {
        var ua = navigator.userAgent || '';
        var uaDataMobile = !!(navigator.userAgentData && navigator.userAgentData.mobile);
        var mobileUa = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(ua);
        var ipadDesktopUa = (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
        var coarseTouchSmall = !!(window.matchMedia && window.matchMedia('(pointer: coarse)').matches && Math.min(window.innerWidth, window.innerHeight) <= 900);
        var isMobile = uaDataMobile || mobileUa || ipadDesktopUa || coarseTouchSmall;
        var isStandalone = !!((window.matchMedia && window.matchMedia('(display-mode: standalone)').matches) || window.navigator.standalone === true);
        return { isMobile: isMobile, isStandalone: isStandalone };
      }
      function applyPlatformMode() {
        var info = detectPlatformInfo();
        document.body.classList.toggle('is-mobile', info.isMobile);
        document.body.classList.toggle('is-web', !info.isMobile);
        var disp = document.getElementById('settingsPlatformDisplay');
        var badge = document.getElementById('settingsPlatformBadge');
        if (badge) badge.textContent = info.isMobile ? 'Mobile' : 'Web';
        if (disp) {
          if (info.isMobile) disp.textContent = info.isStandalone ? 'Mobile (Installed App)' : 'Mobile (Browser)';
          else disp.textContent = info.isStandalone ? 'Web (Installed Desktop App)' : 'Web (Desktop Browser)';
        }
        syncMobileViewportHeight();
        return info;
      }
      function syncMobileViewportHeight() {
        var h = (window.visualViewport && window.visualViewport.height) ? window.visualViewport.height : window.innerHeight;
        if (h && document.body.classList.contains('is-mobile')) document.body.style.height = h + 'px';
        else document.body.style.height = '';
      }

      function showFatalError(msg) {
        var el = document.getElementById('jsErrorBanner');
        if (el) { el.textContent = 'Error: ' + msg; el.classList.add('show'); }
      }
      window.addEventListener('error', function (ev) {
        showFatalError(ev && ev.message ? ev.message : 'Unknown error');
      });

      function safeGet(k) { try { return window.localStorage.getItem(k); } catch (e) { return null; } }
      function safeSet(k, v) { try { window.localStorage.setItem(k, v); return true; } catch (e) { return false; } }
      function safeDel(k) { try { window.localStorage.removeItem(k); } catch (e) {} }
      function sessGet(k) { try { return window.sessionStorage.getItem(k); } catch (e) { return null; } }
      function sessSet(k, v) { try { window.sessionStorage.setItem(k, v); return true; } catch (e) { return false; } }
      function sessDel(k) { try { window.sessionStorage.removeItem(k); } catch (e) {} }

      /* ---------------- IndexedDB Local Media Cache ---------------- */
      var mediaDbPromise = null, mediaMemCache = {};
      function openMediaDb() {
        if (mediaDbPromise) return mediaDbPromise;
        mediaDbPromise = new Promise(function (resolve) {
          if (!window.indexedDB) return resolve(null);
          try {
            var req = indexedDB.open('ethanchat_media_v1', 1);
            req.onupgradeneeded = function (e) {
              var db = e.target.result;
              if (!db.objectStoreNames.contains('media')) db.createObjectStore('media', { keyPath: 'id' });
            };
            req.onsuccess = function (e) { resolve(e.target.result); };
            req.onerror = function () { resolve(null); };
          } catch (e) { resolve(null); }
        });
        return mediaDbPromise;
      }
      function idbPutMedia(accountId, msgId, image, video) {
        if (!accountId || !msgId || (!image && !video)) return;
        var key = accountId + ':' + msgId;
        mediaMemCache[key] = { image: image || undefined, video: video || undefined };
        openMediaDb().then(function (db) {
          if (!db) return;
          try {
            var tx = db.transaction('media', 'readwrite');
            tx.objectStore('media').put({ id: key, accountId: accountId, image: image || null, video: video || null, ts: Date.now() });
          } catch (e) {}
        });
      }
      function idbLoadAccountMedia(accountId) {
        return new Promise(function (resolve) {
          openMediaDb().then(function (db) {
            if (!db) return resolve({});
            try {
              var tx = db.transaction('media', 'readonly'), req = tx.objectStore('media').openCursor(), map = {}, prefix = accountId + ':';
              req.onsuccess = function (e) {
                var cur = e.target.result;
                if (!cur) return resolve(map);
                if (typeof cur.key === 'string' && cur.key.indexOf(prefix) === 0) {
                  var mid = cur.key.slice(prefix.length);
                  map[mid] = cur.value; mediaMemCache[cur.key] = cur.value;
                }
                cur.continue();
              };
              req.onerror = function () { resolve(map); };
            } catch (e) { resolve({}); }
          });
        });
      }
      function hydrateMediaFromCache(accountId, chatsObj) {
        if (!chatsObj) return;
        Object.keys(chatsObj).forEach(function (ck) {
          var arr = chatsObj[ck];
          if (!Array.isArray(arr)) return;
          arr.forEach(function (m) {
            if (!m || m.sys || !m.id) return;
            var cached = mediaMemCache[accountId + ':' + m.id];
            if (cached) { if (!m.image && cached.image) m.image = cached.image; if (!m.video && cached.video) m.video = cached.video; }
          });
        });
      }

      function isSafeHttpsUrl(rawUrl, allowedHosts) {
        if (typeof rawUrl !== 'string') return false;
        try {
          var u = new URL(rawUrl.trim());
          if (u.protocol !== 'https:') return false;
          if (Array.isArray(allowedHosts) && allowedHosts.length > 0) {
            var host = u.hostname.toLowerCase();
            return allowedHosts.some(function (h) { var lc = String(h).toLowerCase(); return host === lc || host.endsWith('.' + lc); });
          }
          return true;
        } catch (e) { return false; }
      }
      function compareVersions(a, b) {
        var pa = String(a || '0').replace(/^v/i, '').split('.'), pb = String(b || '0').replace(/^v/i, '').split('.');
        var len = Math.max(pa.length, pb.length);
        for (var i = 0; i < len; i++) {
          var na = parseInt(pa[i], 10) || 0, nb = parseInt(pb[i], 10) || 0;
          if (na < nb) return -1; if (na > nb) return 1;
        }
        return 0;
      }
      function constTimeEqual(a, b) {
        if (typeof a !== 'string' || typeof b !== 'string' || a.length !== b.length) return false;
        var diff = 0;
        for (var i = 0; i < a.length; i++) diff |= (a.charCodeAt(i) ^ b.charCodeAt(i));
        return diff === 0;
      }
      function sha256(input) {
        var str = unescape(encodeURIComponent(input));
        function rightRotate(v, a) { return (v >>> a) | (v << (32 - a)); }
        var mathPow = Math.pow, maxWord = mathPow(2, 32), i, j, result = '', words = [], asciiBitLength = str.length * 8;
        var hash = sha256.h = sha256.h || [], k = sha256.k = sha256.k || [], primeCounter = k.length, isComposite = {};
        for (var c = 2; primeCounter < 64; c++) {
          if (!isComposite[c]) {
            for (i = 0; i < 313; i += c) isComposite[i] = c;
            hash[primeCounter] = (mathPow(c, 0.5) * maxWord) | 0; k[primeCounter++] = (mathPow(c, 1 / 3) * maxWord) | 0;
          }
        }
        str += '\x80';
        while ((str.length % 64) - 56) str += '\x00';
        for (i = 0; i < str.length; i++) { j = str.charCodeAt(i); words[i >> 2] |= j << ((3 - i) % 4) * 8; }
        words[words.length] = ((asciiBitLength / maxWord) | 0); words[words.length] = asciiBitLength;
        for (j = 0; j < words.length;) {
          var w = words.slice(j, j += 16); hash = hash.slice(0, 8);
          for (i = 0; i < 64; i++) {
            var w15 = w[i - 15], w2 = w[i - 2], a = hash[0], e = hash[4];
            var t1 = hash[7] + (rightRotate(e, 6) ^ rightRotate(e, 11) ^ rightRotate(e, 25)) + ((e & hash[5]) ^ ((~e) & hash[6])) + k[i] +
              (w[i] = (i < 16) ? w[i] : (w[i - 16] + (rightRotate(w15, 7) ^ rightRotate(w15, 18) ^ (w15 >>> 3)) + w[i - 7] + (rightRotate(w2, 17) ^ rightRotate(w2, 19) ^ (w2 >>> 10))) | 0);
            var t2 = (rightRotate(a, 2) ^ rightRotate(a, 13) ^ rightRotate(a, 22)) + ((a & hash[1]) ^ (a & hash[2]) ^ (hash[1] & hash[2]));
            hash = [(t1 + t2) | 0].concat(hash); hash[4] = (hash[4] + t1) | 0;
          }
          for (i = 0; i < 8; i++) hash[i] = (hash[i] + sha256.h[i]) | 0;
        }
        for (i = 0; i < 8; i++) for (j = 3; j + 1; j--) { var b = (hash[i] >> (j * 8)) & 255; result += (b < 16 ? '0' : '') + b.toString(16); }
        return result;
      }
      function generateSixDigits() {
        try {
          if (window.crypto && crypto.getRandomValues) { var arr = new Uint32Array(1); crypto.getRandomValues(arr); return String(100000 + (arr[0] % 900000)); }
        } catch (e) {}
        return String(100000 + Math.floor(Math.random() * 900000));
      }

      var state = {
        myId: null, myPfp: null, friends: {}, incomingRequests: {}, outgoingRequests: {},
        groups: {}, kickedGroupHosts: {}, chats: {}, pinned: {}, unread: {},
        seenMsgIds: {}, blocked: {}, peerPfps: {}, peerPfpTimes: {}, peerKeys: {},
        e2eeBundle: null, updatedAt: 0
      };
      var authSession = { uid: null, idToken: null, refreshToken: null, expiresAt: 0 };
      var myCryptoKeys = null, sharedAesCache = {}, pendingMigration = null;
      var loginFailures = { count: 0, lockedUntil: 0 }, devFailures = { count: 0, lockedUntil: 0 }, devUnlocked = false;
      var activeChatKey = null, presenceMap = {}, typingState = {}, myTypingTimer = null, lastTypingSent = 0;
      var awayMessageCount = 0, nicknameTargetId = null, contactOptTargetId = null, candidateId = generateSixDigits();
      var pollTimer = null, heartbeatTimer = null, versionTimer = null, profileSyncTimer = null, muteUiTimer = null;
      var inboxSource = null, typingSource = null, sseRefreshTimer = null, sseErrorCount = 0, usePollingFallback = false;
      var isPolling = false, isAppLocked = false, pendingImageDataUrl = null, pendingVideoDataUrl = null, replyingTo = null;
      var latestUpdateConfig = null, softUpdateDismissed = false, lastVersionCheckAt = 0;
      var spamTracker = {}, soundEnabled = safeGet(SOUND_KEY) === '1';
      var viewerBannerDismissed = false, promoDismissed = false, tutorialCurrentStep = 1, tutorialImagesCache = {}, tutorialImagesLoaded = false;
      var devLogoClicks = 0, devLogoClickTimer = null, devUsersCache = [], devConfirmDeleteId = null, devSelectedUserId = null, devSelectedPeerId = null;

      var callState = {
        status: 'idle', callId: null, peerId: null, withVideo: false, pc: null,
        localStream: null, remoteStream: null, pendingOffer: null, iceQueue: [], earlyIce: {},
        micMuted: false, camOff: false, connectedAt: 0, timerId: null, ringTimerId: null, minimized: false
      };

      /* ---------------- Web Crypto E2EE & Signing ---------------- */
      var hasSubtle = !!(window.crypto && window.crypto.subtle);
      function bytesToB64(buf) { var bytes = new Uint8Array(buf), bin = ''; for (var i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]); return btoa(bin); }
      function b64ToBytes(b64) { var bin = atob(b64), bytes = new Uint8Array(bin.length); for (var i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i); return bytes; }
      async function derivePinWrapKey(pin, saltBytes) {
        var baseKey = await crypto.subtle.importKey('raw', new TextEncoder().encode(pin), 'PBKDF2', false, ['deriveKey']);
        return crypto.subtle.deriveKey({ name: 'PBKDF2', salt: saltBytes, iterations: 150000, hash: 'SHA-256' }, baseKey, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
      }
      async function createAndWrapCryptoKeys(pin) {
        if (!hasSubtle) return { keys: null, bundle: null };
        var ecdhPair = await crypto.subtle.generateKey({ name: 'ECDH', namedCurve: 'P-256' }, true, ['deriveKey']);
        var ecdsaPair = await crypto.subtle.generateKey({ name: 'ECDSA', namedCurve: 'P-256' }, true, ['sign', 'verify']);
        var raw = {
          ecdhPubJwk: await crypto.subtle.exportKey('jwk', ecdhPair.publicKey), ecdhPrivJwk: await crypto.subtle.exportKey('jwk', ecdhPair.privateKey),
          signPubJwk: await crypto.subtle.exportKey('jwk', ecdsaPair.publicKey), signPrivJwk: await crypto.subtle.exportKey('jwk', ecdsaPair.privateKey)
        };
        return {
          keys: { ecdhPriv: ecdhPair.privateKey, ecdhPub: ecdhPair.publicKey, ecdhPubJwk: raw.ecdhPubJwk, signPriv: ecdsaPair.privateKey, signPub: ecdsaPair.publicKey, signPubJwk: raw.signPubJwk, raw: raw },
          bundle: await wrapCryptoKeys(raw, pin)
        };
      }
      async function wrapCryptoKeys(rawJwks, pin) {
        if (!hasSubtle || !rawJwks) return null;
        var salt = crypto.getRandomValues(new Uint8Array(16)), iv = crypto.getRandomValues(new Uint8Array(12));
        var wrapKey = await derivePinWrapKey(pin, salt);
        var ct = await crypto.subtle.encrypt({ name: 'AES-GCM', iv: iv }, wrapKey, new TextEncoder().encode(JSON.stringify(rawJwks)));
        return { v: 1, salt: bytesToB64(salt), iv: bytesToB64(iv), ct: bytesToB64(ct) };
      }
      async function importRawJwks(raw) {
        if (!hasSubtle || !raw || !raw.ecdhPrivJwk || !raw.signPrivJwk) return null;
        return {
          ecdhPriv: await crypto.subtle.importKey('jwk', raw.ecdhPrivJwk, { name: 'ECDH', namedCurve: 'P-256' }, true, ['deriveKey']),
          ecdhPub: await crypto.subtle.importKey('jwk', raw.ecdhPubJwk, { name: 'ECDH', namedCurve: 'P-256' }, true, []),
          ecdhPubJwk: raw.ecdhPubJwk,
          signPriv: await crypto.subtle.importKey('jwk', raw.signPrivJwk, { name: 'ECDSA', namedCurve: 'P-256' }, true, ['sign']),
          signPub: await crypto.subtle.importKey('jwk', raw.signPubJwk, { name: 'ECDSA', namedCurve: 'P-256' }, true, ['verify']),
          signPubJwk: raw.signPubJwk, raw: raw
        };
      }
      async function unwrapCryptoKeys(bundle, pin) {
        if (!hasSubtle || !bundle || !bundle.ct) return null;
        var wrapKey = await derivePinWrapKey(pin, b64ToBytes(bundle.salt));
        var pt = await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64ToBytes(bundle.iv) }, wrapKey, b64ToBytes(bundle.ct));
        return importRawJwks(JSON.parse(new TextDecoder().decode(pt)));
      }
      function canonicalPacketString(pkt, fromId, targetId) {
        return JSON.stringify([String(pkt.type || ''), String(pkt.id || ''), String(fromId || ''), String(targetId || ''), Number(pkt.ts || 0), pkt.enc && pkt.enc.ct ? String(pkt.enc.ct) : String(pkt.text || ''), String(pkt.groupId || ''), String(pkt.targetId || '')]);
      }
      async function signPacketObj(pkt, targetId) {
        if (!hasSubtle || !myCryptoKeys || !myCryptoKeys.signPriv) return;
        var sigBuf = await crypto.subtle.sign({ name: 'ECDSA', hash: 'SHA-256' }, myCryptoKeys.signPriv, new TextEncoder().encode(canonicalPacketString(pkt, state.myId, targetId)));
        pkt.sig = bytesToB64(sigBuf);
      }
      async function getPeerPublicKeys(peerId, force) {
        if (!force && state.peerKeys[peerId] && state.peerKeys[peerId].fetchedAt && (Date.now() - state.peerKeys[peerId].fetchedAt) < KEY_CACHE_TTL_MS) return state.peerKeys[peerId];
        try {
          var results = await Promise.all([
            fbRequest('/users/' + peerId + '/e2eePub.json', 'GET').catch(function () { return null; }),
            fbRequest('/users/' + peerId + '/signPub.json', 'GET').catch(function () { return null; })
          ]);
          state.peerKeys[peerId] = { e2eePub: (results[0] && results[0].kty === 'EC') ? results[0] : null, signPub: (results[1] && results[1].kty === 'EC') ? results[1] : null, fetchedAt: Date.now() };
          return state.peerKeys[peerId];
        } catch (e) { return state.peerKeys[peerId] || { e2eePub: null, signPub: null, fetchedAt: 0 }; }
      }
      async function verifyIncomingPacket(senderId, pkt) {
        if (!hasSubtle) return true;
        var pk = await getPeerPublicKeys(senderId, false);
        if (!pk.signPub && pkt.sig) pk = await getPeerPublicKeys(senderId, true);
        if (!pk.signPub) return !pkt.sig;
        if (typeof pkt.sig !== 'string' || !pkt.sig) return false;
        try {
          var pubKey = await crypto.subtle.importKey('jwk', pk.signPub, { name: 'ECDSA', namedCurve: 'P-256' }, false, ['verify']);
          var data = new TextEncoder().encode(canonicalPacketString(pkt, senderId, state.myId));
          var valid = await crypto.subtle.verify({ name: 'ECDSA', hash: 'SHA-256' }, pubKey, b64ToBytes(pkt.sig), data);
          if (!valid) {
            pk = await getPeerPublicKeys(senderId, true);
            if (pk.signPub) {
              var pubKey2 = await crypto.subtle.importKey('jwk', pk.signPub, { name: 'ECDSA', namedCurve: 'P-256' }, false, ['verify']);
              valid = await crypto.subtle.verify({ name: 'ECDSA', hash: 'SHA-256' }, pubKey2, b64ToBytes(pkt.sig), data);
            }
          }
          return valid;
        } catch (e) { return false; }
      }
      async function getSharedAesKey(peerId, peerE2eePubJwk) {
        var fp = peerId + ':' + (peerE2eePubJwk.x || '');
        if (sharedAesCache[fp]) return sharedAesCache[fp];
        var peerKey = await crypto.subtle.importKey('jwk', peerE2eePubJwk, { name: 'ECDH', namedCurve: 'P-256' }, false, []);
        var aesKey = await crypto.subtle.deriveKey({ name: 'ECDH', public: peerKey }, myCryptoKeys.ecdhPriv, { name: 'AES-GCM', length: 256 }, false, ['encrypt', 'decrypt']);
        sharedAesCache[fp] = aesKey; return aesKey;
      }
      async function encryptDmPayload(targetId, payloadObj) {
        if (!hasSubtle || !myCryptoKeys || !myCryptoKeys.ecdhPriv) return null;
        var pk = await getPeerPublicKeys(targetId, false);
        if (!pk.e2eePub) return null;
        var aesKey = await getSharedAesKey(targetId, pk.e2eePub), iv = crypto.getRandomValues(new Uint8Array(12));
        var ct = await crypto.subtle.encrypt({ name: 'AES-GCM', iv: iv }, aesKey, new TextEncoder().encode(JSON.stringify(payloadObj)));
        return { v: 1, iv: bytesToB64(iv), ct: bytesToB64(ct) };
      }
      async function decryptDmPayload(senderId, encObj) {
        if (!hasSubtle || !myCryptoKeys || !myCryptoKeys.ecdhPriv || !encObj || !encObj.ct || !encObj.iv) return null;
        var pk = await getPeerPublicKeys(senderId, false);
        if (!pk.e2eePub) pk = await getPeerPublicKeys(senderId, true);
        if (!pk.e2eePub) return null;
        try {
          var aesKey = await getSharedAesKey(senderId, pk.e2eePub);
          return JSON.parse(new TextDecoder().decode(await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64ToBytes(encObj.iv) }, aesKey, b64ToBytes(encObj.ct))));
        } catch (e) {
          pk = await getPeerPublicKeys(senderId, true);
          if (!pk.e2eePub) return null;
          var aesKey2 = await getSharedAesKey(senderId, pk.e2eePub);
          return JSON.parse(new TextDecoder().decode(await crypto.subtle.decrypt({ name: 'AES-GCM', iv: b64ToBytes(encObj.iv) }, aesKey2, b64ToBytes(encObj.ct))));
        }
      }

      /* ---------------- Firebase Auth + RTDB Requests ---------------- */
      function isFirebaseAuthConfigured() { return typeof FIREBASE_API_KEY === 'string' && FIREBASE_API_KEY.trim().length > 10; }
      async function fbAuthCall(endpoint, body) {
        var res = await fetch('https://identitytoolkit.googleapis.com/v1/' + endpoint + '?key=' + encodeURIComponent(FIREBASE_API_KEY.trim()), {
          method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body)
        });
        var data = await res.json();
        if (!res.ok) throw new Error((data && data.error && data.error.message) ? data.error.message : ('HTTP ' + res.status));
        return data;
      }
      async function refreshIdTokenIfNeeded(force) {
        if (!isFirebaseAuthConfigured() || !authSession.refreshToken) return null;
        if (!force && authSession.idToken && Date.now() < (authSession.expiresAt - 60000)) return authSession.idToken;
        var res = await fetch('https://securetoken.googleapis.com/v1/token?key=' + encodeURIComponent(FIREBASE_API_KEY.trim()), {
          method: 'POST', headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
          body: 'grant_type=refresh_token&refresh_token=' + encodeURIComponent(authSession.refreshToken)
        });
        if (!res.ok) throw new Error('Session expired. Please sign in again.');
        var data = await res.json();
        authSession.idToken = data.id_token; authSession.refreshToken = data.refresh_token || authSession.refreshToken;
        authSession.uid = data.user_id || authSession.uid; authSession.expiresAt = Date.now() + ((parseInt(data.expires_in, 10) || 3600) * 1000);
        return authSession.idToken;
      }
      async function fbRequest(path, method, body) {
        var url = DB_URL + path;
        if (isFirebaseAuthConfigured() && authSession.refreshToken) {
          try { var tok = await refreshIdTokenIfNeeded(false); if (tok) url += (url.indexOf('?') === -1 ? '?' : '&') + 'auth=' + encodeURIComponent(tok); } catch (e) {}
        }
        var opts = { method: method || 'GET', cache: 'no-store' };
        if (body !== undefined) { opts.headers = { 'Content-Type': 'application/json' }; opts.body = JSON.stringify(body); }
        var res = await fetch(url, opts);
        if (res.status === 401 && isFirebaseAuthConfigured() && authSession.refreshToken) {
          var freshTok = await refreshIdTokenIfNeeded(true);
          var retryUrl = DB_URL + path + (path.indexOf('?') === -1 ? '?' : '&') + 'auth=' + encodeURIComponent(freshTok);
          res = await fetch(retryUrl, opts);
        }
        if (!res.ok) throw new Error('HTTP ' + res.status + ' (' + res.statusText + ')');
        var txt = await res.text();
        return txt ? JSON.parse(txt) : null;
      }

      /* ---------------- Viewer Detection, Promo & Tutorial ---------------- */
      function isUsingCodeBeautify() {
        var candidates = [];
        try { if (window.location && window.location.href) candidates.push(window.location.href); } catch (e) {}
        try { if (window.location && window.location.origin) candidates.push(window.location.origin); } catch (e) {}
        try { if (document.referrer) candidates.push(document.referrer); } catch (e) {}
        try { if (window.top && window.top.location && window.top.location.href) candidates.push(window.top.location.href); } catch (e) {}
        try { if (window.parent && window.parent.location && window.parent.location.href) candidates.push(window.parent.location.href); } catch (e) {}
        try { if (window.location && window.location.ancestorOrigins) for (var i = 0; i < window.location.ancestorOrigins.length; i++) candidates.push(window.location.ancestorOrigins[i]); } catch (e) {}
        return candidates.some(function (u) { return typeof u === 'string' && u.toLowerCase().indexOf('codebeautify.org') !== -1; });
      }
      function isInNonCodeBeautifyViewer() {
        if (isUsingCodeBeautify()) return false;
        var inIframe = false;
        try { inIframe = window.self !== window.top; } catch (e) { inIframe = true; }
        if (inIframe) return true;
        var proto = '', href = '';
        try { proto = (window.location.protocol || '').toLowerCase(); href = (window.location.href || '').toLowerCase(); } catch (e) {}
        if (proto === 'blob:' || proto === 'data:' || proto === 'about:' || proto === 'filesystem:') return true;
        if (proto === 'file:') return false;
        var viewerHints = ['htmlviewer', 'html-viewer', 'codepen', 'jsfiddle', 'jsbin', 'w3schools', 'playcode', 'onecompiler', 'programiz', 'liveweave', 'htmledit'];
        return viewerHints.some(function (h) { return href.indexOf(h) !== -1; });
      }
      function isValidTutorialImage(u) {
        if (typeof u !== 'string') return false;
        var s = u.trim(); if (!s) return false;
        if (/^data:image\/(png|jpeg|jpg|webp|gif);base64,[A-Za-z0-9+/=]+$/i.test(s) && s.length < 2500000) return true;
        return isSafeHttpsUrl(s);
      }
      async function fetchTutorialImages(forceRefresh) {
        if (tutorialImagesLoaded && !forceRefresh) return;
        try {
          var data = await fbRequest('/tutorialImages.json', 'GET');
          if ((!data || typeof data !== 'object') && latestUpdateConfig && typeof latestUpdateConfig.tutorialImages === 'object') data = latestUpdateConfig.tutorialImages;
          if (data && typeof data === 'object') {
            tutorialImagesCache = { step2: isValidTutorialImage(data.step2) ? data.step2.trim() : null, step3: isValidTutorialImage(data.step3) ? data.step3.trim() : null, step4: isValidTutorialImage(data.step4) ? data.step4.trim() : null };
          } else tutorialImagesCache = {};
          tutorialImagesLoaded = true;
          if (document.getElementById('viewerTutorialModal').classList.contains('open')) renderTutorialStep();
        } catch (e) {}
      }
      function updateViewerBanner() {
        var banner = document.getElementById('viewerBanner'); if (!banner) return;
        if (isInNonCodeBeautifyViewer() && !viewerBannerDismissed && !isAppLocked) banner.classList.add('show');
        else banner.classList.remove('show');
      }
      function updatePromoBanner() {
        var promo = document.getElementById('ethanShowPromo'); if (!promo) return;
        if (!promoDismissed && !isAppLocked) promo.classList.add('show');
        else promo.classList.remove('show');
      }
      function openViewerConfirmModal() { openModal('viewerConfirmModal'); }
      function openViewerTutorial(startStep) { tutorialCurrentStep = startStep || 1; openModal('viewerTutorialModal'); renderTutorialStep(); fetchTutorialImages(false); }
      function renderTutorialStep() {
        var idx = Math.max(0, Math.min(TUTORIAL_STEPS.length - 1, tutorialCurrentStep - 1)), data = TUTORIAL_STEPS[idx];
        document.getElementById('tutorialStepBadge').textContent = 'Step ' + data.step + ' of ' + TUTORIAL_STEPS.length;
        document.getElementById('tutorialStepText').textContent = data.text;
        document.querySelectorAll('#tutorialStepsBar .tutorial-step-pill').forEach(function (p) {
          var s = parseInt(p.getAttribute('data-step'), 10);
          p.className = 'tutorial-step-pill' + (s === data.step ? ' active' : (s < data.step ? ' done' : ''));
        });
        document.getElementById('tutorialStep1Extras').style.display = data.step === 1 ? 'flex' : 'none';
        var imgWrap = document.getElementById('tutorialImgWrap'); imgWrap.innerHTML = '';
        if (!data.imageKey) { imgWrap.style.display = 'none'; }
        else {
          imgWrap.style.display = 'flex';
          var imgSrc = tutorialImagesCache[data.imageKey];
          if (imgSrc && isValidTutorialImage(imgSrc)) {
            var img = document.createElement('img'); img.src = imgSrc; img.alt = 'Tutorial Step ' + data.step; img.title = 'Click to enlarge';
            img.onclick = function () { openLightbox(imgSrc); };
            img.onerror = function () { imgWrap.innerHTML = ''; imgWrap.appendChild(buildTutorialPlaceholder(data.imageKey, 'Could not load image from Firebase (/tutorialImages/' + data.imageKey + ').')); };
            imgWrap.appendChild(img);
          } else imgWrap.appendChild(buildTutorialPlaceholder(data.imageKey));
        }
        document.getElementById('tutorialBackBtn').style.visibility = data.step === 1 ? 'hidden' : 'visible';
        document.getElementById('tutorialNextBtn').textContent = data.step === TUTORIAL_STEPS.length ? 'Done' : 'Next';
      }
      function buildTutorialPlaceholder(key, customMsg) {
        var box = document.createElement('div'); box.className = 'tutorial-placeholder';
        var icon = document.createElement('div'); icon.style.fontSize = '24px'; icon.textContent = '🖼️';
        var title = document.createElement('div'); title.style.cssText = 'font-weight:700; color:var(--text-main);'; title.textContent = 'Screenshot Placeholder (' + key + ')';
        var sub = document.createElement('div'); sub.textContent = customMsg || ('Set "/tutorialImages/' + key + '" in Firebase to display this screenshot.');
        box.append(icon, title, sub); return box;
      }

      /* ---------------- App Update Lock & Check ---------------- */
      function lockAppForUpdate(cfg) {
        isAppLocked = true; latestUpdateConfig = cfg;
        updateViewerBanner(); updatePromoBanner(); closeDevConsole(); stopStreams();
        if (callState.status !== 'idle') endActiveCall(true, 'Call ended (update required)');
        clearInterval(pollTimer); clearInterval(heartbeatTimer); clearInterval(versionTimer); clearTimeout(profileSyncTimer);
        var targetVer = cfg.latestVersion || cfg.minVersion || 'newer';
        document.getElementById('updateLockMsg').textContent = 'You are using EthanChat v' + APP_VERSION + ', which is outdated and disabled. Please download v' + String(targetVer).replace(/^v/i, '') + ' to continue.';
        var notesEl = document.getElementById('updateLockNotes'), notes = cfg.releaseNotes || cfg.message || '';
        notesEl.textContent = String(notes); notesEl.style.display = notes ? 'block' : 'none';
        var linkBtn = document.getElementById('updateLockLinkBtn'), urlRow = document.getElementById('updateUrlCopyRow'), urlInput = document.getElementById('updateUrlInput');
        if (isSafeHttpsUrl(cfg.downloadUrl, TRUSTED_UPDATE_HOSTS)) {
          linkBtn.href = cfg.downloadUrl.trim(); linkBtn.style.display = 'inline-flex'; urlInput.value = cfg.downloadUrl.trim(); urlRow.style.display = 'flex';
        } else { linkBtn.removeAttribute('href'); linkBtn.style.display = 'none'; urlRow.style.display = 'none'; }
        document.getElementById('updateLockOverlay').classList.add('open');
      }
      async function checkAppVersion(showToastIfCurrent) {
        lastVersionCheckAt = Date.now();
        try {
          var cfg = await fbRequest('/appConfig.json', 'GET');
          if (!cfg || typeof cfg !== 'object') { if (showToastIfCurrent) showToast('You are on the latest version (v' + APP_VERSION + ')'); return false; }
          latestUpdateConfig = cfg;
          if (cfg.minVersion && compareVersions(APP_VERSION, cfg.minVersion) < 0) { lockAppForUpdate(cfg); return true; }
          if (isAppLocked) { isAppLocked = false; document.getElementById('updateLockOverlay').classList.remove('open'); updateViewerBanner(); updatePromoBanner(); }
          var softBanner = document.getElementById('softUpdateBanner'), hasTrustedUrl = isSafeHttpsUrl(cfg.downloadUrl, TRUSTED_UPDATE_HOSTS);
          if (!softUpdateDismissed && cfg.latestVersion && compareVersions(APP_VERSION, cfg.latestVersion) < 0 && hasTrustedUrl) {
            document.getElementById('softUpdateText').textContent = 'Update available: v' + String(cfg.latestVersion).replace(/^v/i, '') + ' (you have v' + APP_VERSION + ')';
            var sLink = document.getElementById('softUpdateLink'), sNotesBtn = document.getElementById('softUpdateNotesBtn'), notes = cfg.releaseNotes || cfg.message || '';
            sNotesBtn.style.display = notes ? 'inline-flex' : 'none'; sLink.href = cfg.downloadUrl.trim(); sLink.style.display = 'inline-flex'; softBanner.classList.add('show');
          } else { softBanner.classList.remove('show'); if (showToastIfCurrent) showToast('You are on the latest version (v' + APP_VERSION + ')'); }
          return false;
        } catch (e) { if (showToastIfCurrent) showToast('Could not check for updates'); return false; }
      }

      function setNetStatus(status, text) { document.getElementById('netDot').className = 'dot ' + status; document.getElementById('netText').textContent = text; }
      function uid() { return Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 9); }
      function isValidSixDigit(id) { return typeof id === 'string' && /^\d{6}$/.test(id); }
      function isValidSafeImage(u) { return typeof u === 'string' && SAFE_IMG_REGEX.test(u) && u.length < 21000000; }
      function isValidSafeVideo(u) { return typeof u === 'string' && SAFE_VID_REGEX.test(u) && u.length < 12000000; }
      function isValidPfp(u) { return typeof u === 'string' && SAFE_IMG_REGEX.test(u) && u.length < 95000; }
      function getDisplayName(id) { if (id === 'anonymous') return 'Anonymous'; if (id === state.myId) return 'You'; var f = state.friends[id]; return (f && f.nickname && f.nickname.trim()) ? f.nickname.trim() : '#' + id; }
      function getAvatarColor(seed) { var h = 0; for (var i = 0; i < seed.length; i++) h = (h * 31 + seed.charCodeAt(i)) % 360; return 'hsl(' + h + ', 58%, 42%)'; }
      function getInitials(label) { if (!label) return '?'; if (label === 'Anonymous') return '?'; if (label.indexOf('#') === 0) return label.slice(1, 3); var p = label.trim().split(/\s+/); return p.length >= 2 ? (p[0][0] + p[1][0]).toUpperCase() : label.slice(0, 2).toUpperCase(); }
      function getUserPfp(id) { if (id === state.myId) return isValidPfp(state.myPfp) ? state.myPfp : null; var p = state.peerPfps && state.peerPfps[id]; return isValidPfp(p) ? p : null; }
      function setAvatarContent(el, seed, label, pfpUrl, keepChildSelector) {
        var preserved = keepChildSelector ? el.querySelector(keepChildSelector) : null; el.innerHTML = '';
        if (isValidPfp(pfpUrl)) { el.style.background = 'var(--bg-panel)'; var img = document.createElement('img'); img.className = 'avatar-img'; img.src = pfpUrl; img.alt = label || 'Avatar'; el.appendChild(img); }
        else { el.style.background = getAvatarColor(seed); var sp = document.createElement('span'); sp.textContent = getInitials(label); el.appendChild(sp); }
        if (preserved) el.appendChild(preserved);
      }
      function renderMyCardAvatar() {
        var btn = document.getElementById('myCardAvatarBtn'), inner = document.getElementById('myCardAvatarInner'); if (!btn || !inner) return;
        var label = state.myId ? '#' + state.myId : 'E', pfp = state.myPfp;
        inner.innerHTML = ''; inner.style.cssText = 'width:100%;height:100%;border-radius:inherit;display:grid;place-items:center;overflow:hidden;';
        if (isValidPfp(pfp)) { btn.style.background = 'var(--bg-panel)'; var img = document.createElement('img'); img.className = 'avatar-img'; img.src = pfp; img.alt = 'My PFP'; inner.appendChild(img); }
        else { btn.style.background = state.myId ? getAvatarColor(state.myId) : 'var(--accent)'; inner.textContent = getInitials(label); }
      }
      function formatTime(ts) { return new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }); }
      function formatFullDateTime(ts) { if (typeof ts !== 'number' || !isFinite(ts) || ts <= 0) return 'Unknown'; return new Date(ts).toLocaleString([], { year: 'numeric', month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' }); }
      function formatRelativeAge(ts) {
        if (typeof ts !== 'number' || !isFinite(ts) || ts <= 0) return 'Never';
        var diff = Math.max(0, Date.now() - ts); if (diff < 90000) return 'Online now';
        var sec = Math.floor(diff / 1000); if (sec < 60) return sec + 's ago';
        var min = Math.floor(sec / 60); if (min < 60) return min + 'm ago';
        var hr = Math.floor(min / 60); if (hr < 24) return hr + 'h ago';
        return Math.floor(hr / 24) + 'd ago';
      }
      function formatDuration(ms) { var total = Math.max(0, Math.floor(ms / 1000)), m = Math.floor(total / 60), s = total % 60; return (m < 10 ? '0' : '') + m + ':' + (s < 10 ? '0' : '') + s; }
      function showToast(text) { var stack = document.getElementById('toastStack'), el = document.createElement('div'); el.className = 'toast'; el.textContent = text; stack.appendChild(el); setTimeout(function () { el.remove(); }, 3400); }
      async function copyToClipboard(text, msg) {
        try { if (navigator.clipboard && navigator.clipboard.writeText) { await navigator.clipboard.writeText(text); showToast(msg || 'Copied!'); return; } } catch (e) {}
        try { var ta = document.createElement('textarea'); ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0'; document.body.appendChild(ta); ta.select(); document.execCommand('copy'); ta.remove(); showToast(msg || 'Copied!'); }
        catch (e) { showToast('Copy: ' + text); }
      }
      function playChime() {
        if (!soundEnabled) return;
        try {
          var Ctx = window.AudioContext || window.webkitAudioContext; if (!Ctx) return;
          var ctx = new Ctx(), osc = ctx.createOscillator(), gain = ctx.createGain();
          osc.type = 'sine'; osc.frequency.setValueAtTime(587.33, ctx.currentTime); osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.09);
          gain.gain.setValueAtTime(0.06, ctx.currentTime); gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.22);
          osc.connect(gain); gain.connect(ctx.destination); osc.start(); osc.stop(ctx.currentTime + 0.23);
        } catch (e) {}
      }
      function playRingTone(isIncoming) {
        if (!soundEnabled && !isIncoming) return;
        try {
          var Ctx = window.AudioContext || window.webkitAudioContext; if (!Ctx) return;
          var ctx = new Ctx(), osc = ctx.createOscillator(), gain = ctx.createGain();
          osc.type = 'sine'; osc.frequency.setValueAtTime(isIncoming ? 523.25 : 440, ctx.currentTime); osc.frequency.setValueAtTime(isIncoming ? 659.25 : 480, ctx.currentTime + 0.18);
          gain.gain.setValueAtTime(0.05, ctx.currentTime); gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.42);
          osc.connect(gain); gain.connect(ctx.destination); osc.start(); osc.stop(ctx.currentTime + 0.43);
        } catch (e) {}
      }
      function updateSoundIcon() { var btn = document.getElementById('soundToggleBtn'); btn.textContent = soundEnabled ? '🔊' : '🔇'; btn.title = soundEnabled ? 'Notification sound ON (click to mute)' : 'Notification sound Muted (click to enable)'; }
      function updateDocumentTitle() { document.title = awayMessageCount > 0 ? 'EthanChat - ' + awayMessageCount : 'EthanChat'; }
      function clearAwayTitle() { if (awayMessageCount !== 0) { awayMessageCount = 0; updateDocumentTitle(); } }
      function isPeerOnline(peerId) { return (Date.now() - (presenceMap[peerId] || 0)) < 90000; }

      function pruneSeenIds() {
        var entries = Object.entries(state.seenMsgIds);
        if (entries.length > 500) { entries.sort(function (a, b) { return b[1] - a[1]; }); state.seenMsgIds = Object.fromEntries(entries.slice(0, 350)); }
      }
      function loadPersistedMutes() {
        if (!state.myId) return; spamTracker = {};
        try {
          var raw = safeGet(MUTE_PREFIX + state.myId); if (!raw) return;
          var obj = JSON.parse(raw), now = Date.now();
          Object.keys(obj || {}).forEach(function (ck) {
            spamTracker[ck] = {};
            Object.keys(obj[ck] || {}).forEach(function (sid) { var mu = Number(obj[ck][sid]); if (mu > now && mu <= now + SPAM_MUTE_MS + 1000) spamTracker[ck][sid] = { items: [], mutedUntil: mu }; });
          });
        } catch (e) {}
      }
      function savePersistedMutes() {
        if (!state.myId) return;
        try {
          var out = {}, now = Date.now();
          Object.keys(spamTracker).forEach(function (ck) {
            Object.keys(spamTracker[ck] || {}).forEach(function (sid) {
              var mu = spamTracker[ck][sid].mutedUntil || 0;
              if (mu > now) { if (!out[ck]) out[ck] = {}; out[ck][sid] = Math.min(mu, now + SPAM_MUTE_MS); }
            });
          });
          safeSet(MUTE_PREFIX + state.myId, JSON.stringify(out));
        } catch (e) {}
      }
      function buildLightweightChats(chatsObj, maxPerChat) {
        var out = {};
        Object.keys(chatsObj || {}).forEach(function (ck) {
          var arr = chatsObj[ck]; if (!Array.isArray(arr)) return;
          var slice = maxPerChat ? arr.slice(-maxPerChat) : arr;
          out[ck] = slice.map(function (m) {
            if (!m || typeof m !== 'object') return m;
            var copy = Object.assign({}, m);
            if (copy.image) { copy.mediaOmitted = copy.mediaOmitted || 'image'; delete copy.image; }
            if (copy.video) { copy.mediaOmitted = copy.mediaOmitted || 'video'; delete copy.video; }
            return copy;
          });
        });
        return out;
      }
      function saveLocalState() {
        if (!state.myId) return;
        try {
          safeSet(STATE_PREFIX + state.myId, JSON.stringify({
            myId: state.myId, myPfp: state.myPfp, friends: state.friends, incomingRequests: state.incomingRequests, outgoingRequests: state.outgoingRequests,
            groups: state.groups, kickedGroupHosts: state.kickedGroupHosts, chats: buildLightweightChats(state.chats, 0),
            pinned: state.pinned, unread: state.unread, seenMsgIds: state.seenMsgIds, blocked: state.blocked,
            peerPfps: state.peerPfps, peerPfpTimes: state.peerPfpTimes, peerKeys: state.peerKeys, e2eeBundle: state.e2eeBundle, updatedAt: state.updatedAt || Date.now()
          }));
        } catch (e) {}
      }
      function scheduleCloudBackup() {
        state.updatedAt = Date.now(); saveLocalState();
        if (!state.myId || isAppLocked) return;
        clearTimeout(profileSyncTimer);
        profileSyncTimer = setTimeout(function () {
          if (isAppLocked || !state.myId) return;
          fbRequest('/profiles/' + state.myId + '.json', 'PUT', {
            myPfp: state.myPfp, friends: state.friends, incomingRequests: state.incomingRequests, outgoingRequests: state.outgoingRequests,
            groups: state.groups, kickedGroupHosts: state.kickedGroupHosts, chats: buildLightweightChats(state.chats, MAX_CLOUD_MSGS_PER_CHAT),
            pinned: state.pinned, unread: state.unread, seenMsgIds: state.seenMsgIds, blocked: state.blocked,
            peerPfpTimes: state.peerPfpTimes, e2eeBundle: state.e2eeBundle, updatedAt: state.updatedAt
          }).catch(function () {});
        }, 2500);
      }

      /* ---------------- Image, Video & PFP Media Handling ---------------- */
      function compressImageFile(file) {
        return new Promise(function (resolve, reject) {
          if (!file || !file.type || file.type.indexOf('image/') !== 0) return reject(new Error('Please select a valid image file.'));
          if (file.size > MAX_IMAGE_BYTES) return reject(new Error('Image must be under 15 MB (' + (file.size / (1024 * 1024)).toFixed(1) + ' MB selected).'));
          var reader = new FileReader();
          reader.onerror = function () { reject(new Error('Failed to read image file.')); };
          reader.onload = function () {
            var img = new Image();
            img.onerror = function () { reject(new Error('Invalid or unsupported image.')); };
            img.onload = function () {
              var maxDim = 960, steps = [0.76, 0.60, 0.46], resultUrl = null;
              for (var s = 0; s < steps.length; s++) {
                var scale = Math.min(1, maxDim / Math.max(img.width, img.height));
                var w = Math.max(1, Math.round(img.width * scale)), h = Math.max(1, Math.round(img.height * scale));
                var canvas = document.createElement('canvas'); canvas.width = w; canvas.height = h;
                var ctx = canvas.getContext('2d'); ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, w, h); ctx.drawImage(img, 0, 0, w, h);
                resultUrl = canvas.toDataURL('image/jpeg', steps[s]);
                if (resultUrl.length <= 260000) break;
                maxDim = 680;
              }
              if (!resultUrl || !isValidSafeImage(resultUrl)) return reject(new Error('Image is still too large after compression.'));
              resolve(resultUrl);
            };
            img.src = reader.result;
          };
          reader.readAsDataURL(file);
        });
      }
      function readVideoFile(file) {
        return new Promise(function (resolve, reject) {
          if (!file || !file.type || file.type.indexOf('video/') !== 0) return reject(new Error('Please select a valid video file.'));
          if (file.size > MAX_VIDEO_BYTES) return reject(new Error('Video must be under 30 MB (' + (file.size / (1024 * 1024)).toFixed(1) + ' MB selected).'));
          var reader = new FileReader();
          reader.onerror = function () { reject(new Error('Failed to read video file.')); };
          reader.onload = function () {
            var url = String(reader.result || '');
            if (!isValidSafeVideo(url)) return reject(new Error('Unsupported or too-large video. Use MP4, WebM, OGG, or MOV under 8 MB.'));
            resolve(url);
          };
          reader.readAsDataURL(file);
        });
      }
      function compressPfpFile(file) {
        return new Promise(function (resolve, reject) {
          if (!file || !file.type || file.type.indexOf('image/') !== 0) return reject(new Error('Please select a valid image file.'));
          if (file.size > MAX_IMAGE_BYTES) return reject(new Error('Image must be under 15 MB.'));
          var reader = new FileReader();
          reader.onerror = function () { reject(new Error('Failed to read image file.')); };
          reader.onload = function () {
            var img = new Image();
            img.onerror = function () { reject(new Error('Invalid or unsupported image.')); };
            img.onload = function () {
              var size = 160, side = Math.min(img.width, img.height), sx = Math.floor((img.width - side) / 2), sy = Math.floor((img.height - side) / 2);
              var canvas = document.createElement('canvas'); canvas.width = size; canvas.height = size;
              var ctx = canvas.getContext('2d'); ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, size, size); ctx.drawImage(img, sx, sy, side, side, 0, 0, size, size);
              var url = canvas.toDataURL('image/jpeg', 0.78);
              if (url.length > 85000) url = canvas.toDataURL('image/jpeg', 0.55);
              if (!isValidPfp(url)) return reject(new Error('Profile picture is too large.'));
              resolve(url);
            };
            img.src = reader.result;
          };
          reader.readAsDataURL(file);
        });
      }
      async function updateMyPfp(newPfp) {
        if (!state.myId || isAppLocked) return;
        state.myPfp = newPfp || null; var now = Date.now();
        renderMyCardAvatar(); renderSettingsPfpPreview(); scheduleCloudBackup();
        try {
          await fbRequest('/users/' + state.myId + '.json', 'PATCH', { pfp: state.myPfp, pfpUpdatedAt: now });
          var targets = new Set(Object.keys(state.friends));
          Object.values(state.groups).forEach(function (g) { (g.members || []).forEach(function (m) { if (m !== state.myId) targets.add(m); }); });
          Array.from(targets).forEach(function (tid) { sendPacket(tid, { type: 'pfp_update', id: uid(), pfp: state.myPfp, ts: now }).catch(function () {}); });
          renderAll(); showToast(state.myPfp ? 'Profile picture updated!' : 'Profile picture removed');
        } catch (e) { showToast('Failed to sync profile picture'); }
      }
      function renderSettingsPfpPreview() {
        var el = document.getElementById('settingsPfpPreview');
        if (el) setAvatarContent(el, state.myId || 'E', state.myId ? '#' + state.myId : 'You', state.myPfp);
      }
      async function handleAttachedImage(file) {
        if (!activeChatKey || activeChatKey === 'dm:anonymous') return showToast('Open a chat first to send an image');
        try {
          var dataUrl = await compressImageFile(file);
          pendingVideoDataUrl = null; pendingImageDataUrl = dataUrl;
          var pImg = document.getElementById('composerPreviewImg'), pVid = document.getElementById('composerPreviewVideo');
          pVid.style.display = 'none'; pVid.src = ''; pImg.src = dataUrl; pImg.style.display = 'block';
          document.getElementById('composerPreviewInfo').textContent = 'Image ready (~' + Math.round((dataUrl.length * 0.75) / 1024) + ' KB)';
          document.getElementById('composerPreview').classList.add('show'); document.getElementById('msgInput').focus();
        } catch (err) { showToast(err.message || 'Could not attach image'); }
      }
      async function handleAttachedVideo(file) {
        if (!activeChatKey || activeChatKey === 'dm:anonymous') return showToast('Open a chat first to send a video');
        try {
          var dataUrl = await readVideoFile(file);
          pendingImageDataUrl = null; pendingVideoDataUrl = dataUrl;
          var pImg = document.getElementById('composerPreviewImg'), pVid = document.getElementById('composerPreviewVideo');
          pImg.style.display = 'none'; pImg.src = ''; pVid.src = dataUrl; pVid.style.display = 'block';
          var kb = Math.round((dataUrl.length * 0.75) / 1024);
          document.getElementById('composerPreviewInfo').textContent = 'Video ready (~' + (kb >= 1024 ? (kb / 1024).toFixed(1) + ' MB' : kb + ' KB') + ')';
          document.getElementById('composerPreview').classList.add('show'); document.getElementById('msgInput').focus();
        } catch (err) { showToast(err.message || 'Could not attach video'); }
      }
      function clearPendingMedia() {
        pendingImageDataUrl = null; pendingVideoDataUrl = null;
        var pImg = document.getElementById('composerPreviewImg'), pVid = document.getElementById('composerPreviewVideo');
        pImg.src = ''; pImg.style.display = 'none'; pVid.src = ''; pVid.style.display = 'none';
        document.getElementById('composerPreview').classList.remove('show');
        document.getElementById('imageFileInput').value = ''; document.getElementById('videoFileInput').value = '';
      }
      function setReplyingTo(msg) {
        if (!msg || !msg.id) return;
        replyingTo = { id: msg.id, sender: msg.sender, text: String(msg.text || '').slice(0, 120), hasImage: !!(msg.image || msg.mediaOmitted === 'image'), hasVideo: !!(msg.video || msg.mediaOmitted === 'video') };
        document.getElementById('composerReplyTitle').textContent = 'Replying to ' + getDisplayName(msg.sender);
        var label = replyingTo.hasVideo ? (replyingTo.text ? '🎥 ' + replyingTo.text : '🎥 Video') : (replyingTo.hasImage ? (replyingTo.text ? '📷 ' + replyingTo.text : '📷 Photo') : replyingTo.text);
        document.getElementById('composerReplyText').textContent = label;
        document.getElementById('composerReplyBar').classList.add('show'); document.getElementById('msgInput').focus();
      }
      function clearReplyingTo() { replyingTo = null; document.getElementById('composerReplyBar').classList.remove('show'); }
      function updateCharCount() {
        var input = document.getElementById('msgInput'), el = document.getElementById('charCount'); if (!input || !el) return;
        var len = input.value.length;
        if (len === 0) { el.textContent = ''; el.className = 'char-count'; }
        else { el.textContent = len + ' / ' + MAX_MSG_LEN; el.className = 'char-count' + (len >= MAX_MSG_LEN ? ' limit' : (len >= 1700 ? ' warn' : '')); }
      }

      /* ---------------- Pinning Logic ---------------- */
      function canPinInChat(chatKey) {
        if (!chatKey || chatKey === 'dm:anonymous') return false;
        if (chatKey.indexOf('dm:') === 0) return !!state.friends[chatKey.slice(3)];
        if (chatKey.indexOf('group:') === 0) { var g = state.groups[chatKey.slice(6)]; return !!(g && g.createdBy === state.myId); }
        return false;
      }
      function getPinnedList(chatKey) { return Array.isArray(state.pinned[chatKey]) ? state.pinned[chatKey] : []; }
      function isMessagePinned(chatKey, msgId) { return getPinnedList(chatKey).some(function (p) { return p.id === msgId; }); }
      function formatPinPreviewText(p) {
        if (!p) return '';
        var base = p.hasVideo ? (p.text ? '🎥 ' + p.text : '🎥 Video') : (p.hasImage ? (p.text ? '📷 ' + p.text : '📷 Photo') : String(p.text || ''));
        return getDisplayName(p.sender) + ': ' + base;
      }
      async function togglePinMessage(msg) {
        if (!activeChatKey || !msg || !msg.id) return;
        if (!canPinInChat(activeChatKey)) return showToast('Only the group owner can pin or unpin messages.');
        var list = getPinnedList(activeChatKey).slice(), exists = list.some(function (p) { return p.id === msg.id; }), action = exists ? 'unpin' : 'pin';
        var entry = { id: msg.id, sender: msg.sender, text: String(msg.text || '').slice(0, 140), hasImage: !!(msg.image || msg.mediaOmitted === 'image'), hasVideo: !!(msg.video || msg.mediaOmitted === 'video'), ts: msg.ts || Date.now(), pinnedBy: state.myId, pinnedAt: Date.now() };
        if (exists) list = list.filter(function (p) { return p.id !== msg.id; }); else list.unshift(entry);
        if (list.length === 0) delete state.pinned[activeChatKey]; else state.pinned[activeChatKey] = list;
        addChatMessage(activeChatKey, { id: 'sys_pin_' + uid(), sys: true, text: '📌 You ' + (action === 'pin' ? 'pinned' : 'unpinned') + ' a message.', ts: Date.now() });
        scheduleCloudBackup(); renderAll();
        if (document.getElementById('pinnedModal').classList.contains('open')) openPinnedModal();
        var scope = activeChatKey.indexOf('group:') === 0 ? 'group' : 'dm';
        if (scope === 'dm') {
          var peerId = activeChatKey.slice(3), payload = { chatScope: 'dm', action: action, entry: entry };
          var enc = await encryptDmPayload(peerId, payload).catch(function () { return null; });
          sendPacket(peerId, enc ? { type: 'pin_update', id: uid(), enc: enc, ts: Date.now() } : { type: 'pin_update', id: uid(), text: JSON.stringify(payload), ts: Date.now() }).catch(function () {});
        } else {
          var gid = activeChatKey.slice(6), g = state.groups[gid];
          if (g && g.createdBy === state.myId) {
            var gPayload = JSON.stringify({ chatScope: 'group', groupId: gid, action: action, entry: entry });
            g.members.filter(function (m) { return m !== state.myId; }).forEach(function (mId) {
              sendPacket(mId, { type: 'pin_update', id: uid(), groupId: gid, text: gPayload, ts: Date.now() }).catch(function () {});
            });
          }
        }
      }
      function renderPinnedBar() {
        var bar = document.getElementById('pinnedBar');
        if (!activeChatKey || activeChatKey === 'dm:anonymous') { bar.classList.remove('show'); return; }
        var list = getPinnedList(activeChatKey); if (list.length === 0) { bar.classList.remove('show'); return; }
        var latest = list[0];
        document.getElementById('pinnedBarText').textContent = formatPinPreviewText(latest);
        document.getElementById('pinnedBarMain').onclick = function () { jumpToMessage(latest.id); };
        document.getElementById('pinnedBarAllBtn').textContent = 'All (' + list.length + ')';
        bar.classList.add('show');
      }
      function openPinnedModal() {
        if (!activeChatKey) return;
        var list = getPinnedList(activeChatKey), canUnpin = canPinInChat(activeChatKey);
        document.getElementById('pinnedModalTitle').textContent = 'Pinned Messages (' + list.length + ')';
        var box = document.getElementById('pinnedModalList'); box.innerHTML = '';
        if (list.length === 0) { var empty = document.createElement('div'); empty.className = 'hint'; empty.textContent = 'No pinned messages in this chat yet.'; box.appendChild(empty); }
        else {
          list.forEach(function (p) {
            var card = document.createElement('div'); card.className = 'pinned-item-card';
            var top = document.createElement('div'); top.className = 'pinned-item-top';
            var who = document.createElement('span'); who.textContent = getDisplayName(p.sender) + ' • ' + formatTime(p.ts || p.pinnedAt);
            var acts = document.createElement('div'); acts.style.cssText = 'display:flex;gap:6px;';
            var jmp = document.createElement('button'); jmp.className = 'btn-secondary btn-sm'; jmp.type = 'button'; jmp.textContent = 'Jump';
            jmp.onclick = function () { closeModal('pinnedModal'); jumpToMessage(p.id); }; acts.appendChild(jmp);
            if (canUnpin) {
              var unp = document.createElement('button'); unp.className = 'btn-decline btn-sm'; unp.type = 'button'; unp.textContent = 'Unpin';
              unp.onclick = function () { togglePinMessage({ id: p.id, sender: p.sender, text: p.text, image: p.hasImage, video: p.hasVideo, ts: p.ts }); };
              acts.appendChild(unp);
            }
            top.append(who, acts);
            var body = document.createElement('div'); body.className = 'pinned-item-body';
            body.textContent = p.hasVideo ? (p.text ? '🎥 ' + p.text : '🎥 Video') : (p.hasImage ? (p.text ? '📷 ' + p.text : '📷 Photo') : String(p.text || ''));
            card.append(top, body); box.appendChild(card);
          });
        }
        openModal('pinnedModal');
      }
      /* ---------------- WebRTC DM Voice & Video Calling ---------------- */
      async function sendCallSignal(peerId, pktType, dataObj) {
        if (!isValidSixDigit(peerId) || !state.friends[peerId] || isAppLocked) return;
        var enc = await encryptDmPayload(peerId, dataObj).catch(function () { return null; });
        await sendPacket(peerId, enc ? { type: pktType, id: uid(), enc: enc, ts: Date.now() } : { type: pktType, id: uid(), text: JSON.stringify(dataObj), ts: Date.now() });
      }
      function updateCallUi() {
        var overlay = document.getElementById('callOverlay'), mini = document.getElementById('callMiniBar');
        if (callState.status === 'idle') { overlay.classList.remove('open'); mini.classList.remove('show'); return; }
        if (callState.minimized) {
          overlay.classList.remove('open'); mini.classList.add('show');
          var label = callState.status === 'connected' ? formatDuration(Date.now() - callState.connectedAt) : 'Connecting...';
          document.getElementById('callMiniText').textContent = getDisplayName(callState.peerId) + ' • ' + label;
        } else { mini.classList.remove('show'); overlay.classList.add('open'); }
        document.getElementById('callTypeBadge').textContent = callState.withVideo ? 'DM Video Call' : 'DM Voice Call';
        var peerName = getDisplayName(callState.peerId);
        document.getElementById('callHeaderTitle').textContent = peerName;
        document.getElementById('callPeerName').textContent = peerName + ' (#' + callState.peerId + ')';
        setAvatarContent(document.getElementById('callPeerAvatar'), callState.peerId, peerName, getUserPfp(callState.peerId));
        var statusTxt = 'Connecting...';
        if (callState.status === 'ringing-out') statusTxt = 'Ringing...';
        else if (callState.status === 'ringing-in') statusTxt = callState.withVideo ? 'Incoming video call...' : 'Incoming voice call...';
        else if (callState.status === 'connected') statusTxt = 'Connected';
        document.getElementById('callStatusSub').textContent = statusTxt;
        document.getElementById('callTimerText').textContent = callState.status === 'connected' ? formatDuration(Date.now() - callState.connectedAt) : '00:00';
        document.getElementById('callControlsIncoming').style.display = callState.status === 'ringing-in' ? 'flex' : 'none';
        document.getElementById('callControlsActive').style.display = callState.status !== 'ringing-in' ? 'flex' : 'none';
        var muteBtn = document.getElementById('callMuteBtn');
        muteBtn.textContent = callState.micMuted ? '🔇 Unmute' : '🎤 Mute'; muteBtn.classList.toggle('off', callState.micMuted);
        var camBtn = document.getElementById('callCamBtn');
        camBtn.style.display = callState.withVideo ? 'inline-flex' : 'none';
        camBtn.textContent = callState.camOff ? '📷 Camera Off' : '📹 Camera On'; camBtn.classList.toggle('off', callState.camOff);
        var remVid = document.getElementById('remoteVideo'), locVid = document.getElementById('localVideo'), audStage = document.getElementById('callAudioStage');
        var hasRemoteVideo = callState.remoteStream && callState.remoteStream.getVideoTracks().length > 0 && callState.status === 'connected';
        remVid.classList.toggle('active', !!hasRemoteVideo); audStage.style.display = hasRemoteVideo ? 'none' : 'flex';
        locVid.classList.toggle('active', !!(callState.withVideo && callState.localStream && !callState.camOff));
      }
      function setupPeerConnection(peerId, callId) {
        var pc = new RTCPeerConnection({ iceServers: [{ urls: 'stun:stun.l.google.com:19302' }, { urls: 'stun:stun1.l.google.com:19302' }] });
        callState.pc = pc; callState.remoteStream = new MediaStream();
        document.getElementById('remoteVideo').srcObject = callState.remoteStream;
        document.getElementById('remoteAudio').srcObject = callState.remoteStream;
        if (callState.localStream) callState.localStream.getTracks().forEach(function (track) { pc.addTrack(track, callState.localStream); });
        pc.ontrack = function (ev) {
          if (ev.streams && ev.streams[0]) ev.streams[0].getTracks().forEach(function (t) { callState.remoteStream.addTrack(t); });
          else if (ev.track) callState.remoteStream.addTrack(ev.track);
          updateCallUi();
        };
        pc.onicecandidate = function (ev) {
          if (ev.candidate && callState.status !== 'idle') sendCallSignal(peerId, 'call_ice', { callId: callId, candidate: ev.candidate.toJSON ? ev.candidate.toJSON() : ev.candidate }).catch(function () {});
        };
        pc.onconnectionstatechange = function () {
          if (!callState.pc || callState.pc !== pc) return;
          if (pc.connectionState === 'connected') {
            clearInterval(callState.ringTimerId); callState.ringTimerId = null;
            if (callState.status !== 'connected') {
              callState.status = 'connected'; callState.connectedAt = Date.now();
              clearInterval(callState.timerId); callState.timerId = setInterval(updateCallUi, 1000);
            }
            updateCallUi();
          } else if (pc.connectionState === 'failed' || pc.connectionState === 'closed') endActiveCall(true, 'Call disconnected');
        };
        return pc;
      }
      async function startCall(peerId, withVideo) {
        if (isAppLocked) return;
        if (!isValidSixDigit(peerId) || !state.friends[peerId]) return showToast('Voice and video calls are only available in DMs.');
        if (callState.status !== 'idle') return showToast('You are already in a call.');
        if (!window.RTCPeerConnection || !navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) return showToast('Calling is not supported in this browser/iframe. Open in a new tab (Step 4).');
        var callId = 'call_' + uid();
        try {
          var stream = await navigator.mediaDevices.getUserMedia({ audio: true, video: withVideo ? { width: { ideal: 640 }, height: { ideal: 480 }, facingMode: 'user' } : false });
          callState.status = 'ringing-out'; callState.callId = callId; callState.peerId = peerId;
          callState.withVideo = !!withVideo; callState.localStream = stream; callState.iceQueue = [];
          callState.micMuted = false; callState.camOff = false; callState.minimized = false; callState.connectedAt = 0;
          document.getElementById('localVideo').srcObject = stream;
          var pc = setupPeerConnection(peerId, callId), offer = await pc.createOffer();
          await pc.setLocalDescription(offer);
          await sendCallSignal(peerId, 'call_offer', { callId: callId, withVideo: !!withVideo, sdp: offer.sdp });
triggerRemotePush(peerId, 'call_offer', { withVideo: !!withVideo });
          playRingTone(false);
          callState.ringTimerId = setInterval(function () { if (callState.status === 'ringing-out') playRingTone(false); }, 2600);
          updateCallUi();
        } catch (err) {
          endActiveCall(false);
          showToast('Could not start call: ' + (err && err.message ? err.message : 'Microphone/camera access denied'));
        }
      }
      async function acceptIncomingCall() {
        if (callState.status !== 'ringing-in' || !callState.pendingOffer) return;
        clearInterval(callState.ringTimerId); callState.ringTimerId = null;
        if (!window.RTCPeerConnection || !navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
          endActiveCall(true, 'Calling unsupported in this browser/iframe');
          return showToast('Microphone/camera blocked. Open in full tab (Step 4).');
        }
        try {
          var stream = await navigator.mediaDevices.getUserMedia({ audio: true, video: callState.withVideo ? { width: { ideal: 640 }, height: { ideal: 480 }, facingMode: 'user' } : false });
          callState.localStream = stream; callState.status = 'connecting'; callState.micMuted = false; callState.camOff = false;
          document.getElementById('localVideo').srcObject = stream;
          var pc = setupPeerConnection(callState.peerId, callState.callId);
          await pc.setRemoteDescription(new RTCSessionDescription({ type: 'offer', sdp: callState.pendingOffer }));
          while (callState.iceQueue.length) await pc.addIceCandidate(new RTCIceCandidate(callState.iceQueue.shift())).catch(function () {});
          var answer = await pc.createAnswer();
          await pc.setLocalDescription(answer);
          await sendCallSignal(callState.peerId, 'call_answer', { callId: callState.callId, sdp: answer.sdp });
          updateCallUi();
        } catch (err) {
          endActiveCall(true, 'Could not access mic/camera');
          showToast('Call failed: ' + (err && err.message ? err.message : 'Permission denied'));
        }
      }
      function declineIncomingCall() {
        if (callState.status !== 'ringing-in') return;
        var pid = callState.peerId, cid = callState.callId, wv = callState.withVideo;
        sendCallSignal(pid, 'call_reject', { callId: cid }).catch(function () {});
        addChatMessage('dm:' + pid, { id: 'sys_call_' + uid(), sys: true, text: '📵 Declined ' + (wv ? 'video' : 'voice') + ' call.', ts: Date.now() });
        endActiveCall(false); scheduleCloudBackup(); renderAll();
      }
      function endActiveCall(sendSignal, logText) {
        var pid = callState.peerId, cid = callState.callId, wv = callState.withVideo, wasConnected = callState.status === 'connected';
        var dur = callState.connectedAt ? formatDuration(Date.now() - callState.connectedAt) : null;
        if (sendSignal && pid && cid) sendCallSignal(pid, 'call_end', { callId: cid }).catch(function () {});
        clearInterval(callState.timerId); callState.timerId = null; clearInterval(callState.ringTimerId); callState.ringTimerId = null;
        if (callState.pc) try { callState.pc.ontrack = null; callState.pc.onicecandidate = null; callState.pc.onconnectionstatechange = null; callState.pc.close(); } catch (e) {}
        if (callState.localStream) callState.localStream.getTracks().forEach(function (t) { try { t.stop(); } catch (e) {} });
        if (callState.remoteStream) callState.remoteStream.getTracks().forEach(function (t) { try { t.stop(); } catch (e) {} });
        document.getElementById('localVideo').srcObject = null; document.getElementById('remoteVideo').srcObject = null; document.getElementById('remoteAudio').srcObject = null;
        callState.status = 'idle'; callState.callId = null; callState.peerId = null; callState.pc = null;
        callState.localStream = null; callState.remoteStream = null; callState.pendingOffer = null; callState.iceQueue = [];
        callState.earlyIce = {}; callState.minimized = false; callState.connectedAt = 0;
        updateCallUi();
        if (pid && state.friends[pid] && (logText || wasConnected)) {
          addChatMessage('dm:' + pid, { id: 'sys_call_' + uid(), sys: true, text: logText || ('📞 ' + (wv ? 'Video' : 'Voice') + ' call ended' + (dur ? ' (' + dur + ')' : '') + '.'), ts: Date.now() });
          scheduleCloudBackup(); renderAll();
        }
      }
      function toggleCallMute() {
        if (!callState.localStream) return;
        callState.micMuted = !callState.micMuted;
        callState.localStream.getAudioTracks().forEach(function (t) { t.enabled = !callState.micMuted; });
        updateCallUi();
      }
      function toggleCallCamera() {
        if (!callState.localStream) return;
        callState.camOff = !callState.camOff;
        callState.localStream.getVideoTracks().forEach(function (t) { t.enabled = !callState.camOff; });
        updateCallUi();
      }

      /* ---------------- Anti-Spam & Links ---------------- */
      function getSpamEntry(chatKey, senderId) {
        if (!spamTracker[chatKey]) spamTracker[chatKey] = {};
        if (!spamTracker[chatKey][senderId]) spamTracker[chatKey][senderId] = { items: [], mutedUntil: 0 };
        return spamTracker[chatKey][senderId];
      }
      function isSenderMutedIn(chatKey, senderId) { var entry = spamTracker[chatKey] && spamTracker[chatKey][senderId]; return !!(entry && entry.mutedUntil > Date.now()); }
      function deleteSpammedMessages(chatKey, senderId, idSet) {
        if (!state.chats[chatKey]) return;
        state.chats[chatKey] = state.chats[chatKey].filter(function (m) { return m.sys || !(m.sender === senderId && idSet[m.id]); });
      }
      function recordMessageAndCheckSpam(chatKey, senderId, msgId, msgTs) {
        var entry = getSpamEntry(chatKey, senderId), refTs = typeof msgTs === 'number' ? msgTs : Date.now();
        entry.items.push({ id: msgId, ts: refTs });
        entry.items = entry.items.filter(function (it) { return (refTs - it.ts) <= SPAM_WINDOW_MS && it.ts <= refTs + 2000; });
        if (entry.items.length > SPAM_MSG_THRESHOLD) {
          var idSet = {}, deletedIds = [];
          entry.items.forEach(function (it) { idSet[it.id] = true; deletedIds.push(it.id); });
          entry.items = []; entry.mutedUntil = Date.now() + SPAM_MUTE_MS; savePersistedMutes();
          deleteSpammedMessages(chatKey, senderId, idSet);
          addChatMessage(chatKey, { id: 'sys_spam_' + uid(), sys: true, text: '🔇 ' + getDisplayName(senderId) + ' was muted for 10 seconds for spamming (spammed messages deleted).', ts: Date.now() });
          return { triggered: true, deletedIds: deletedIds, mutedUntil: entry.mutedUntil };
        }
        return { triggered: false };
      }
      function updateMuteComposerState() {
        var composerBar = document.getElementById('composerBar'), muteBar = document.getElementById('muteNoticeBar'), anonBar = document.getElementById('anonNoticeBar');
        if (!activeChatKey) return;
        if (activeChatKey === 'dm:anonymous') { composerBar.style.display = 'none'; muteBar.classList.remove('show'); anonBar.classList.add('show'); return; }
        anonBar.classList.remove('show'); composerBar.style.display = 'flex';
        var entry = spamTracker[activeChatKey] && spamTracker[activeChatKey][state.myId];
        var remaining = entry ? Math.ceil((entry.mutedUntil - Date.now()) / 1000) : 0;
        var input = document.getElementById('msgInput'), sendBtn = document.getElementById('sendBtn');
        var imgBtn = document.getElementById('imageAttachBtn'), vidBtn = document.getElementById('videoAttachBtn'), emoBtn = document.getElementById('emojiToggleBtn');
        if (remaining > 0) {
          muteBar.textContent = '🔇 You are muted for ' + remaining + 's for spamming.'; muteBar.classList.add('show');
          input.disabled = true; sendBtn.disabled = true; imgBtn.disabled = true; vidBtn.disabled = true; emoBtn.disabled = true;
          if (!muteUiTimer) muteUiTimer = setInterval(updateMuteComposerState, 400);
        } else {
          muteBar.classList.remove('show');
          input.disabled = false; sendBtn.disabled = false; imgBtn.disabled = false; vidBtn.disabled = false; emoBtn.disabled = false;
          if (muteUiTimer) { clearInterval(muteUiTimer); muteUiTimer = null; }
        }
      }
      function renderMessageTextWithLinks(container, text) {
        var urlRegex = /((?:https?:\/\/|www\.)[^\s<>"']+)/gi, lastIndex = 0, match;
        while ((match = urlRegex.exec(text)) !== null) {
          if (match.index > lastIndex) container.appendChild(document.createTextNode(text.slice(lastIndex, match.index)));
          var rawUrl = match[0], trailing = '';
          while (rawUrl.length > 0 && /[.,!?;:)\]]$/.test(rawUrl)) {
            if (rawUrl.endsWith(')') && (rawUrl.match(/\(/g) || []).length >= (rawUrl.match(/\)/g) || []).length) break;
            trailing = rawUrl.slice(-1) + trailing; rawUrl = rawUrl.slice(0, -1);
          }
          var href = /^www\./i.test(rawUrl) ? 'https://' + rawUrl : rawUrl, validLink = false;
          try { var parsed = new URL(href); if (parsed.protocol === 'http:' || parsed.protocol === 'https:') validLink = true; } catch (e) {}
          if (validLink) {
            var a = document.createElement('a'); a.className = 'msg-link'; a.href = href; a.target = '_blank'; a.rel = 'noopener noreferrer'; a.textContent = rawUrl;
            container.appendChild(a);
          } else container.appendChild(document.createTextNode(rawUrl));
          if (trailing) container.appendChild(document.createTextNode(trailing));
          lastIndex = urlRegex.lastIndex;
        }
        if (lastIndex < text.length) container.appendChild(document.createTextNode(text.slice(lastIndex)));
      }

      /* ---------------- Developer Console (PIN-Gated + Lazy Profile Loading) ---------------- */
      function closeDevConsole() {
        devLogoClicks = 0; clearTimeout(devLogoClickTimer); devUnlocked = false;
        devConfirmDeleteId = null; devSelectedUserId = null; devSelectedPeerId = null; devUsersCache = [];
        document.getElementById('devConsoleModal').classList.remove('open');
        document.getElementById('devPinGateView').style.display = 'flex';
        document.getElementById('devPinInput').value = ''; document.getElementById('devPinErr').classList.remove('show');
        document.getElementById('devUsersView').style.display = 'none'; document.getElementById('devDmView').style.display = 'none';
        document.getElementById('devKnownList').innerHTML = ''; document.getElementById('devUnknownList').innerHTML = '';
        document.getElementById('devDmPeersBar').innerHTML = ''; document.getElementById('devDmFeed').innerHTML = '';
        document.getElementById('devSearchInput').value = ''; document.getElementById('devDmSearchInput').value = '';
      }
      async function openDevConsole() {
        if (state.myId !== DEV_PROFILE_ID || isAppLocked) return;
        devConfirmDeleteId = null; devSelectedUserId = null; devSelectedPeerId = null;
        document.getElementById('devSearchInput').value = ''; document.getElementById('devDmSearchInput').value = '';
        document.getElementById('devDmView').style.display = 'none';
        openModal('devConsoleModal');
        if (!devUnlocked) {
          document.getElementById('devPinGateView').style.display = 'flex'; document.getElementById('devUsersView').style.display = 'none';
          document.getElementById('devPinInput').value = ''; document.getElementById('devPinErr').classList.remove('show');
          setTimeout(function () { document.getElementById('devPinInput').focus(); }, 60);
        } else {
          document.getElementById('devPinGateView').style.display = 'none'; document.getElementById('devUsersView').style.display = 'flex';
          await loadDevConsoleData();
        }
      }
      async function unlockDevConsole() {
        if (state.myId !== DEV_PROFILE_ID || isAppLocked) { closeDevConsole(); return; }
        var errEl = document.getElementById('devPinErr'); errEl.classList.remove('show');
        if (Date.now() < devFailures.lockedUntil) {
          errEl.textContent = 'Too many failed attempts. Wait ' + Math.ceil((devFailures.lockedUntil - Date.now()) / 1000) + 's.'; errEl.classList.add('show'); return;
        }
        var pin = document.getElementById('devPinInput').value;
        if (!pin) { errEl.textContent = 'Enter the PIN/password for #990036.'; errEl.classList.add('show'); return; }
        var btn = document.getElementById('devPinUnlockBtn'); btn.disabled = true; btn.textContent = 'Verifying...';
        try {
          var ok = false;
          if (isFirebaseAuthConfigured() && authSession.uid) {
            try {
              await fbAuthCall('accounts:signInWithPassword', { email: DEV_PROFILE_ID + '@sixchat.local', password: pin, returnSecureToken: false });
              ok = true;
            } catch (authErr) {
              var lh = await fbRequest('/users/' + DEV_PROFILE_ID + '/pinHash.json', 'GET').catch(function () { return null; });
              if (lh && constTimeEqual(lh, sha256(DEV_PROFILE_ID + ':' + pin))) ok = true;
            }
          } else {
            var sh = await fbRequest('/users/' + DEV_PROFILE_ID + '/pinHash.json', 'GET');
            if (sh && constTimeEqual(sh, sha256(DEV_PROFILE_ID + ':' + pin))) ok = true;
          }
          if (!ok) {
            devFailures.count++;
            if (devFailures.count >= 5) { devFailures.lockedUntil = Date.now() + 30000; devFailures.count = 0; errEl.textContent = 'Too many failed attempts. Locked for 30s.'; }
            else errEl.textContent = 'Incorrect PIN.';
            errEl.classList.add('show'); return;
          }
          devFailures = { count: 0, lockedUntil: 0 }; devUnlocked = true;
          document.getElementById('devPinInput').value = '';
          document.getElementById('devPinGateView').style.display = 'none'; document.getElementById('devUsersView').style.display = 'flex';
          await loadDevConsoleData();
        } catch (e) { errEl.textContent = 'Verification failed: ' + (e.message || e); errEl.classList.add('show'); }
        finally { btn.disabled = false; btn.textContent = 'Unlock Console'; }
      }
      async function fetchDevUserProfile(user) {
        if (!user || user.profileLoaded) return;
        user.profileLoading = true; renderDevConsole();
        try {
          var profile = await fbRequest('/profiles/' + user.id + '.json', 'GET').catch(function () { return null; });
          var friendsMap = (profile && profile.friends && typeof profile.friends === 'object') ? profile.friends : {};
          var profileChats = (profile && profile.chats && typeof profile.chats === 'object') ? profile.chats : {};
          var dmsByPeer = {}, totalDmMsgs = 0;
          var addedList = Object.keys(friendsMap).map(function (fId) {
            var f = friendsMap[fId], nick = (f && f.nickname && String(f.nickname).trim()) ? String(f.nickname).trim() : '';
            var ownArr = Array.isArray(profileChats['dm:' + fId]) ? profileChats['dm:' + fId] : [];
            var msgCount = ownArr.filter(function (m) { return m && !m.sys; }).length;
            dmsByPeer[fId] = ownArr.slice().sort(function (a, b) { return (a.ts || 0) - (b.ts || 0); });
            totalDmMsgs += msgCount;
            return { id: fId, nickname: nick, msgCount: msgCount };
          });
          user.added = addedList; user.dmsByPeer = dmsByPeer; user.totalDmMsgs = totalDmMsgs; user.profileLoaded = true;
        } finally { user.profileLoading = false; renderDevConsole(); }
      }
      async function openDevDmView(userId, peerId) {
        if (state.myId !== DEV_PROFILE_ID || !devUnlocked || isAppLocked) return;
        var user = devUsersCache.find(function (u) { return u.id === userId; });
        if (!user) return;
        if (!user.profileLoaded) await fetchDevUserProfile(user);
        devSelectedUserId = userId; devSelectedPeerId = peerId || (user.added[0] ? user.added[0].id : null);
        document.getElementById('devDmSearchInput').value = '';
        document.getElementById('devUsersView').style.display = 'none';
        document.getElementById('devDmView').style.display = 'flex';
        renderDevDmView(true);
      }
      function closeDevDmView() {
        devSelectedUserId = null; devSelectedPeerId = null;
        document.getElementById('devDmSearchInput').value = '';
        document.getElementById('devDmView').style.display = 'none';
        document.getElementById('devUsersView').style.display = 'flex';
      }
      function renderDevDmView(scrollBottom) {
        if (state.myId !== DEV_PROFILE_ID || !devUnlocked) { closeDevConsole(); return; }
        var user = devUsersCache.find(function (item) { return item.id === devSelectedUserId; });
        if (!user) { closeDevDmView(); return; }
        document.getElementById('devDmUserTitle').textContent = 'DMs for #' + user.id + ' (User: ' + user.userValue + ')';
        document.getElementById('devDmUserSub').textContent = user.added.length + ' added contact(s) • ' + user.totalDmMsgs + ' total DM message(s)';
        var peersBar = document.getElementById('devDmPeersBar'); peersBar.innerHTML = '';
        if (!user.added.length) {
          var nc = document.createElement('div'); nc.className = 'hint'; nc.textContent = 'This user has no added contacts.'; peersBar.appendChild(nc);
          var fe = document.getElementById('devDmFeed'); fe.innerHTML = '';
          var em = document.createElement('div'); em.className = 'dev-dm-empty'; em.textContent = 'No added contacts to view DMs for.'; fe.appendChild(em); return;
        }
        if (!user.added.some(function (a) { return a.id === devSelectedPeerId; })) devSelectedPeerId = user.added[0].id;
        var activePeerInfo = null;
        user.added.forEach(function (a) {
          if (a.id === devSelectedPeerId) activePeerInfo = a;
          var chip = document.createElement('button'); chip.type = 'button'; chip.className = 'dev-contact-chip' + (a.id === devSelectedPeerId ? ' active' : '');
          var ns = document.createElement('span'); ns.textContent = a.nickname ? ('#' + a.id + ' (' + a.nickname + ')') : ('#' + a.id);
          var cs = document.createElement('span'); cs.className = 'dev-chip-count'; cs.textContent = '• ' + a.msgCount;
          chip.append(ns, cs); chip.onclick = function () { devSelectedPeerId = a.id; renderDevDmView(true); };
          peersBar.appendChild(chip);
        });
        var feed = document.getElementById('devDmFeed'); feed.innerHTML = '';
        var msgs = (user.dmsByPeer && user.dmsByPeer[devSelectedPeerId]) ? user.dmsByPeer[devSelectedPeerId] : [];
        var query = document.getElementById('devDmSearchInput').value.trim().toLowerCase();
        var filteredMsgs = msgs.filter(function (m) {
          if (!query) return true;
          var txt = String(m.text || '').toLowerCase(), snd = String(m.sender || '').toLowerCase();
          var rep = (m.replyTo && m.replyTo.text) ? String(m.replyTo.text).toLowerCase() : '';
          return txt.indexOf(query) !== -1 || snd.indexOf(query) !== -1 || rep.indexOf(query) !== -1;
        });
        if (!filteredMsgs.length) {
          var ed = document.createElement('div'); ed.className = 'dev-dm-empty';
          ed.textContent = query ? 'No messages match "' + query + '" in this DM.' : 'No messages recorded between #' + user.id + ' and #' + devSelectedPeerId + '.';
          feed.appendChild(ed); return;
        }
        var peerLabel = activePeerInfo && activePeerInfo.nickname ? ('#' + activePeerInfo.id + ' (' + activePeerInfo.nickname + ')') : ('#' + devSelectedPeerId);
        filteredMsgs.forEach(function (m) {
          if (m.sys) {
            var sysEl = document.createElement('div'); sysEl.className = 'sys-msg';
            sysEl.textContent = String(m.text || '') + (m.ts ? ' • ' + formatFullDateTime(m.ts) : '');
            feed.appendChild(sysEl); return;
          }
          var isFromUser = m.sender === user.id, row = document.createElement('div'); row.className = 'msg-row ' + (isFromUser ? 'out' : 'in');
          var sh = document.createElement('div'); sh.className = 'msg-sender-row';
          var sl = document.createElement('div'); sl.className = 'msg-sender';
          sl.textContent = isFromUser ? ('#' + user.id + ' (User: ' + user.userValue + ')') : (m.sender === devSelectedPeerId ? peerLabel : ('#' + String(m.sender || 'Unknown')));
          sh.appendChild(sl); row.appendChild(sh);
          var hasImg = isValidSafeImage(m.image), hasVid = isValidSafeVideo(m.video);
          var bubble = document.createElement('div'); bubble.className = 'bubble' + (hasImg ? ' has-image' : '') + (hasVid ? ' has-video' : '');
          if (m.replyTo && typeof m.replyTo === 'object') {
            var q = document.createElement('div'); q.className = 'reply-quote'; q.style.cursor = 'default';
            var qs = document.createElement('div'); qs.className = 'reply-quote-sender'; qs.textContent = '#' + String(m.replyTo.sender || 'Unknown');
            var qt = document.createElement('div'); qt.className = 'reply-quote-text';
            var rTxt = String(m.replyTo.text || '');
            qt.textContent = m.replyTo.hasVideo ? (rTxt ? '🎥 ' + rTxt : '🎥 Video') : (m.replyTo.hasImage ? (rTxt ? '📷 ' + rTxt : '📷 Photo') : rTxt);
            q.append(qs, qt); bubble.appendChild(q);
          }
          if (hasImg) { var imgEl = document.createElement('img'); imgEl.className = 'msg-image'; imgEl.src = m.image; imgEl.alt = 'Shared photo'; imgEl.onclick = function () { openLightbox(m.image); }; bubble.appendChild(imgEl); }
          if (hasVid) { var vidEl = document.createElement('video'); vidEl.className = 'msg-video'; vidEl.src = m.video; vidEl.controls = true; vidEl.playsInline = true; vidEl.preload = 'metadata'; bubble.appendChild(vidEl); }
          if (m.mediaOmitted && !hasImg && !hasVid) {
            var om = document.createElement('div'); om.className = 'media-omitted-note'; om.textContent = m.mediaOmitted === 'video' ? '🎥 [Video stored locally on user device]' : '📷 [Photo stored locally on user device]'; bubble.appendChild(om);
          }
          if (m.text) { var txtEl = document.createElement('div'); txtEl.className = 'msg-text'; renderMessageTextWithLinks(txtEl, String(m.text)); bubble.appendChild(txtEl); }
          row.appendChild(bubble);
          var meta = document.createElement('div'); meta.className = 'msg-meta'; meta.textContent = formatFullDateTime(m.ts);
          row.appendChild(meta); feed.appendChild(row);
        });
        if (scrollBottom && !query) requestAnimationFrame(function () { feed.scrollTop = feed.scrollHeight; });
      }
      async function loadDevConsoleData() {
        if (state.myId !== DEV_PROFILE_ID || !devUnlocked) { closeDevConsole(); return; }
        var statusEl = document.getElementById('devStatusMsg'), refreshBtn = document.getElementById('devRefreshBtn'), dmRefreshBtn = document.getElementById('devDmRefreshBtn');
        statusEl.textContent = 'Loading Firebase users (lazy profile mode)...'; refreshBtn.disabled = true; if (dmRefreshBtn) dmRefreshBtn.disabled = true;
        try {
          var usersObj = await fbRequest('/users.json', 'GET') || {}, list = [];
          Object.keys(usersObj).forEach(function (id) {
            var u = usersObj[id]; if (!u || typeof u !== 'object') return;
            var rawUserVal = Object.prototype.hasOwnProperty.call(u, 'User') ? u.User : undefined;
            var trimmed = (rawUserVal === undefined || rawUserVal === null) ? '' : String(rawUserVal).trim();
            var isUnknown = (trimmed === '' || trimmed.toLowerCase() === 'empty');
            list.push({
              id: id, userValue: isUnknown ? (trimmed || 'Empty') : trimmed, isUnknown: isUnknown,
              createdAt: typeof u.createdAt === 'number' ? u.createdAt : 0, lastSeen: typeof u.lastSeen === 'number' ? u.lastSeen : 0,
              appVersion: u.appVersion ? String(u.appVersion) : null, added: [], dmsByPeer: {}, totalDmMsgs: 0,
              profileLoaded: false, profileLoading: false
            });
          });
          devUsersCache = list;
          statusEl.textContent = 'Last synced at ' + new Date().toLocaleTimeString() + ' • ' + list.length + ' account(s). Click "Load Contacts / DMs" on a user to inspect.';
          renderDevConsole();
          if (devSelectedUserId) {
            var cur = devUsersCache.find(function (u) { return u.id === devSelectedUserId; });
            if (cur) { await fetchDevUserProfile(cur); renderDevDmView(false); }
          }
        } catch (e) { statusEl.textContent = 'Failed to load users: ' + (e.message || e); }
        finally { refreshBtn.disabled = false; if (dmRefreshBtn) dmRefreshBtn.disabled = false; }
      }
      async function deleteAccountFromDev(targetId) {
        if (state.myId !== DEV_PROFILE_ID || !devUnlocked || targetId === state.myId) return;
        var statusEl = document.getElementById('devStatusMsg'); statusEl.textContent = 'Deleting account #' + targetId + '...';
        try {
          await Promise.all([
            fbRequest('/users/' + targetId + '.json', 'DELETE'),
            fbRequest('/profiles/' + targetId + '.json', 'DELETE').catch(function () {}),
            fbRequest('/inboxes/' + targetId + '.json', 'DELETE').catch(function () {}),
            fbRequest('/typing/' + targetId + '.json', 'DELETE').catch(function () {}),
            fbRequest('/claims/' + targetId + '.json', 'DELETE').catch(function () {}),
            fbRequest('/fcmTokens/' + targetId + '.json', 'DELETE').catch(function () {})
          ]);
          devUsersCache = devUsersCache.filter(function (u) { return u.id !== targetId; });
          devConfirmDeleteId = null; renderDevConsole();
          statusEl.textContent = 'Deleted account #' + targetId + '.'; showToast('Deleted account #' + targetId);
        } catch (e) { statusEl.textContent = 'Error deleting #' + targetId + ': ' + (e.message || e); showToast('Delete failed'); }
      }
      function renderDevConsole() {
        if (state.myId !== DEV_PROFILE_ID || !devUnlocked) { closeDevConsole(); return; }
        var query = document.getElementById('devSearchInput').value.trim().toLowerCase();
        var sortMode = document.getElementById('devSortSelect').value, now = Date.now();
        var totalOnline = 0, totalKnown = 0, totalUnknown = 0;
        devUsersCache.forEach(function (u) {
          if (u.lastSeen && (now - u.lastSeen) < 90000) totalOnline++;
          if (u.isUnknown) totalUnknown++; else totalKnown++;
        });
        document.getElementById('devStatTotal').textContent = String(devUsersCache.length);
        document.getElementById('devStatKnown').textContent = String(totalKnown);
        document.getElementById('devStatUnknown').textContent = String(totalUnknown);
        document.getElementById('devStatOnline').textContent = String(totalOnline);
        var filtered = devUsersCache.filter(function (u) {
          if (!query) return true;
          if (u.id.toLowerCase().indexOf(query) !== -1 || u.userValue.toLowerCase().indexOf(query) !== -1) return true;
          return u.added.some(function (a) { return a.id.toLowerCase().indexOf(query) !== -1 || a.nickname.toLowerCase().indexOf(query) !== -1; });
        });
        filtered.sort(function (a, b) {
          if (sortMode === 'lastSeenAsc') return (a.lastSeen || 0) - (b.lastSeen || 0);
          if (sortMode === 'lastSeenDesc') return (b.lastSeen || 0) - (a.lastSeen || 0);
          if (sortMode === 'createdAsc') return (a.createdAt || 0) - (b.createdAt || 0);
          if (sortMode === 'createdDesc') return (b.createdAt || 0) - (a.createdAt || 0);
          return a.id.localeCompare(b.id);
        });
        var known = filtered.filter(function (u) { return !u.isUnknown; }), unknown = filtered.filter(function (u) { return u.isUnknown; });
        document.getElementById('devKnownBadge').textContent = String(known.length);
        document.getElementById('devUnknownBadge').textContent = String(unknown.length);
        renderDevUserSection(document.getElementById('devKnownList'), known, 'No known users match.');
        renderDevUserSection(document.getElementById('devUnknownList'), unknown, 'No unknown users match.');
      }
      function renderDevUserSection(container, users, emptyText) {
        container.innerHTML = '';
        if (!users.length) {
          var empty = document.createElement('div'); empty.className = 'hint'; empty.style.padding = '6px 2px'; empty.textContent = emptyText;
          container.appendChild(empty); return;
        }
        var now = Date.now();
        users.forEach(function (u) {
          var card = document.createElement('div'); card.className = 'dev-user-card';
          var top = document.createElement('div'); top.className = 'dev-user-top';
          var idGroup = document.createElement('div'); idGroup.className = 'dev-user-id-group';
          var numSpan = document.createElement('span'); numSpan.className = 'dev-num'; numSpan.textContent = '#' + u.id; idGroup.appendChild(numSpan);
          var userPill = document.createElement('span');
          userPill.className = 'dev-pill ' + (u.isUnknown ? 'unknown' : (u.userValue === 'Undefined' ? 'undef' : 'known'));
          userPill.textContent = 'User: ' + u.userValue; idGroup.appendChild(userPill);
          var isOnline = u.lastSeen && (now - u.lastSeen) < 90000, isInactive7d = !u.lastSeen || (now - u.lastSeen) > 604800000;
          var statusPill = document.createElement('span');
          statusPill.className = 'dev-pill ' + (isOnline ? 'online' : (isInactive7d ? 'inactive' : 'unknown'));
          statusPill.textContent = isOnline ? 'Online' : (isInactive7d ? 'Inactive (' + formatRelativeAge(u.lastSeen) + ')' : formatRelativeAge(u.lastSeen));
          idGroup.appendChild(statusPill);
          if (u.id === state.myId) { var selfTag = document.createElement('span'); selfTag.className = 'tag-pill tag-host'; selfTag.textContent = 'You'; idGroup.appendChild(selfTag); }
          var actions = document.createElement('div'); actions.className = 'dev-actions';
          if (!u.profileLoaded) {
            var loadBtn = document.createElement('button'); loadBtn.className = 'btn-secondary btn-sm'; loadBtn.type = 'button';
            loadBtn.textContent = u.profileLoading ? 'Loading...' : 'Load Contacts / DMs'; loadBtn.disabled = !!u.profileLoading;
            loadBtn.onclick = function () { fetchDevUserProfile(u); };
            actions.appendChild(loadBtn);
          } else {
            var viewDmBtn = document.createElement('button'); viewDmBtn.className = 'btn-secondary btn-sm'; viewDmBtn.type = 'button';
            viewDmBtn.textContent = 'View DMs (' + u.totalDmMsgs + ')'; viewDmBtn.disabled = u.added.length === 0;
            viewDmBtn.onclick = function () { openDevDmView(u.id, u.added[0] ? u.added[0].id : null); };
            actions.appendChild(viewDmBtn);
          }
          if (u.id === state.myId) {
            var pb = document.createElement('button'); pb.className = 'btn-secondary btn-sm'; pb.type = 'button'; pb.disabled = true; pb.textContent = 'Current Dev'; actions.appendChild(pb);
          } else if (devConfirmDeleteId === u.id) {
            var cb = document.createElement('button'); cb.className = 'btn-decline btn-sm'; cb.type = 'button'; cb.textContent = 'Confirm Delete'; cb.onclick = function () { deleteAccountFromDev(u.id); };
            var xcb = document.createElement('button'); xcb.className = 'btn-secondary btn-sm'; xcb.type = 'button'; xcb.textContent = 'Cancel'; xcb.onclick = function () { devConfirmDeleteId = null; renderDevConsole(); };
            actions.append(cb, xcb);
          } else {
            var db = document.createElement('button'); db.className = 'btn-decline btn-sm'; db.type = 'button'; db.textContent = 'Delete'; db.onclick = function () { devConfirmDeleteId = u.id; renderDevConsole(); };
            actions.appendChild(db);
          }
          top.append(idGroup, actions);
          var meta = document.createElement('div'); meta.className = 'dev-user-meta';
          var cd = document.createElement('div'); cd.innerHTML = '<strong>Created: </strong>'; cd.appendChild(document.createTextNode(formatFullDateTime(u.createdAt)));
          var ld = document.createElement('div'); ld.innerHTML = '<strong>Last Online: </strong>'; ld.appendChild(document.createTextNode(formatFullDateTime(u.lastSeen) + (u.lastSeen ? ' (' + formatRelativeAge(u.lastSeen) + ')' : '')));
          meta.append(cd, ld);
          card.append(top, meta);
          if (u.profileLoaded) {
            var addedBox = document.createElement('div'); addedBox.className = 'dev-added-box';
            var addedLbl = document.createElement('strong'); addedLbl.style.color = 'var(--text-main)'; addedLbl.textContent = 'Added Contacts (' + u.added.length + '): ';
            addedBox.appendChild(addedLbl);
            if (!u.added.length) addedBox.appendChild(document.createTextNode('None'));
            else {
              var cw = document.createElement('div'); cw.className = 'dev-added-chips';
              u.added.forEach(function (a) {
                var chip = document.createElement('button'); chip.type = 'button'; chip.className = 'dev-contact-chip';
                chip.title = 'View DMs between #' + u.id + ' and #' + a.id;
                var ls = document.createElement('span'); ls.textContent = a.nickname ? ('#' + a.id + ' (' + a.nickname + ')') : ('#' + a.id);
                var cs = document.createElement('span'); cs.className = 'dev-chip-count'; cs.textContent = '• ' + a.msgCount + ' msg' + (a.msgCount === 1 ? '' : 's');
                chip.append(ls, cs); chip.onclick = function () { openDevDmView(u.id, a.id); }; cw.appendChild(chip);
              });
              addedBox.appendChild(cw);
            }
            card.appendChild(addedBox);
          }
          container.appendChild(card);
        });
      }

      /* ---------------- Auth & Smart Profile Sync ---------------- */
      function saveSessionCache(id) {
        try {
if (myCryptoKeys && myCryptoKeys.raw) safeSet(SESSION_KEY + '_' + id, JSON.stringify(myCryptoKeys.raw));
          sessSet(SESSION_KEY, JSON.stringify({
            id: id, uid: authSession.uid || null, idToken: authSession.idToken || null,
            refreshToken: authSession.refreshToken || null, expiresAt: authSession.expiresAt || 0,
            rawJwks: (myCryptoKeys && myCryptoKeys.raw) ? myCryptoKeys.raw : null
          }));
        } catch (e) {}
      }
      async function fetchSmartProfile(id) {
        var localRaw = safeGet(STATE_PREFIX + id), localProfile = null;
        try { if (localRaw) localProfile = JSON.parse(localRaw); } catch (e) {}
        var localTs = (localProfile && typeof localProfile.updatedAt === 'number') ? localProfile.updatedAt : 0;
        if (localProfile && localTs > 0) {
          var remoteTs = await fbRequest('/profiles/' + id + '/updatedAt.json', 'GET').catch(function () { return null; });
          if (typeof remoteTs === 'number' && remoteTs <= localTs) return localProfile;
        }
        var cloudProfile = await fbRequest('/profiles/' + id + '.json', 'GET').catch(function () { return null; });
        if (cloudProfile && localProfile) cloudProfile.peerPfps = Object.assign({}, localProfile.peerPfps || {}, cloudProfile.peerPfps || {});
        return cloudProfile || localProfile || {};
      }
      async function ensureMyE2eeKeys(id, pin, existingBundle) {
        if (!hasSubtle) return null;
        if (existingBundle && existingBundle.ct && pin) {
          try { var unwrapped = await unwrapCryptoKeys(existingBundle, pin); if (unwrapped) { state.e2eeBundle = existingBundle; return unwrapped; } } catch (e) {}
        }
        if (pin) {
          var created = await createAndWrapCryptoKeys(pin);
          state.e2eeBundle = created.bundle;
          if (created.keys) await fbRequest('/users/' + id + '.json', 'PATCH', { e2eePub: created.keys.ecdhPubJwk, signPub: created.keys.signPubJwk }).catch(function () {});
          return created.keys;
        }
        return null;
      }
      function showAuthPane(which) {
        document.getElementById('tabCreateBtn').classList.toggle('active', which === 'create');
        document.getElementById('tabLoginBtn').classList.toggle('active', which !== 'create');
        document.getElementById('createPane').style.display = which === 'create' ? 'flex' : 'none';
        document.getElementById('loginPane').style.display = which === 'login' ? 'flex' : 'none';
        document.getElementById('migratePane').style.display = which === 'migrate' ? 'flex' : 'none';
      }
      function showAuthModal() { document.getElementById('newIdPreview').textContent = candidateId; document.getElementById('authModal').classList.add('open'); }
      function hideAuthModal() { document.getElementById('authModal').classList.remove('open'); }

      async function enterSession(id, pinHash, loaded, cryptoKeysObj) {
        if (isAppLocked) return;
        closeDevConsole(); sharedAesCache = {}; myCryptoKeys = cryptoKeysObj || myCryptoKeys || null;
        await idbLoadAccountMedia(id);
        state = {
          myId: id, myPfp: (loaded && isValidPfp(loaded.myPfp)) ? loaded.myPfp : null,
          friends: (loaded && loaded.friends) || {}, incomingRequests: (loaded && loaded.incomingRequests) || {},
          outgoingRequests: (loaded && loaded.outgoingRequests) || {}, groups: (loaded && loaded.groups) || {},
          kickedGroupHosts: (loaded && loaded.kickedGroupHosts) || {}, chats: (loaded && loaded.chats) || {},
          pinned: (loaded && loaded.pinned) || {}, unread: (loaded && loaded.unread) || {},
          seenMsgIds: (loaded && loaded.seenMsgIds) || {}, blocked: (loaded && loaded.blocked) || {},
          peerPfps: (loaded && loaded.peerPfps) || {}, peerPfpTimes: (loaded && loaded.peerPfpTimes) || {},
          peerKeys: (loaded && loaded.peerKeys) || {}, e2eeBundle: (loaded && loaded.e2eeBundle) || state.e2eeBundle || null,
          updatedAt: (loaded && loaded.updatedAt) || Date.now()
        };
        hydrateMediaFromCache(id, state.chats);
        awayMessageCount = 0; pruneSeenIds(); loadPersistedMutes();
        if (isFirebaseAuthConfigured() && authSession.refreshToken) safeSet(AUTH_KEY, JSON.stringify({ id: id, uid: authSession.uid, refreshToken: authSession.refreshToken }));
        else if (pinHash) safeSet(AUTH_KEY, JSON.stringify({ id: id, pinHash: pinHash }));
        saveSessionCache(id); saveLocalState();
        document.getElementById('myIdDisplay').textContent = id;
        renderMyCardAvatar(); hideAuthModal(); setNetStatus('online', 'Online');
        renderAll(); startLoops(); await pollOnce(); await refreshPresence(true);
updateNotifUi();
        registerFcmForCurrentUser(false).catch(function () {});
        try {
          var openKey = new URLSearchParams(window.location.search).get('openChat');
          if (openKey) {
            if ((openKey.indexOf('dm:') === 0 && state.friends[openKey.slice(3)]) ||
                (openKey.indexOf('group:') === 0 && state.groups[openKey.slice(6)])) {
              openChat(openKey);
            }
            window.history.replaceState({}, '', window.location.pathname);
          }
        } catch (e) {}
      }
      function validateNewPin(pin) {
        if (!pin || pin.length < 6) return 'Please enter a PIN/password of at least 6 characters.';
        if (WEAK_PINS[pin.toLowerCase()]) return 'That PIN is too easy to guess. Pick a stronger PIN.';
        return null;
      }
      async function createAccount() {
        if (isAppLocked) return;
        var pin = document.getElementById('createPinInput').value, err = document.getElementById('createErr'); err.classList.remove('show');
        var pinErr = validateNewPin(pin);
        if (pinErr) { err.textContent = pinErr; err.classList.add('show'); return; }
        var btn = document.getElementById('createAccountBtn'); btn.disabled = true; btn.textContent = 'Creating...';
        try {
          var tries = 0;
          while (tries < 6) {
            var existing = await fbRequest('/users/' + candidateId + '.json', 'GET').catch(function () { return null; });
            if (!existing) break;
            candidateId = generateSixDigits(); document.getElementById('newIdPreview').textContent = candidateId; tries++;
          }
          var createdCrypto = await createAndWrapCryptoKeys(pin);
          state.e2eeBundle = createdCrypto.bundle;
          if (isFirebaseAuthConfigured()) {
            var authRes = null;
            for (var sTry = 0; sTry < 6; sTry++) {
              try {
                authRes = await fbAuthCall('accounts:signUp', { email: candidateId + '@sixchat.local', password: pin, returnSecureToken: true });
                break;
              } catch (signUpErr) {
                if (String(signUpErr && signUpErr.message || '').indexOf('EMAIL_EXISTS') !== -1 && sTry < 5) {
                  candidateId = generateSixDigits(); document.getElementById('newIdPreview').textContent = candidateId;
                } else throw signUpErr;
              }
            }
            authSession = { uid: authRes.localId, idToken: authRes.idToken, refreshToken: authRes.refreshToken, expiresAt: Date.now() + ((parseInt(authRes.expiresIn, 10) || 3600) * 1000) };
            await fbRequest('/claims/' + candidateId + '.json', 'PUT', { uid: authSession.uid, createdAt: Date.now() });
            await fbRequest('/users/' + candidateId + '.json', 'PUT', {
              uid: authSession.uid, User: 'Undefined', createdAt: Date.now(), lastSeen: Date.now(), appVersion: APP_VERSION,
              e2eePub: createdCrypto.keys ? createdCrypto.keys.ecdhPubJwk : null, signPub: createdCrypto.keys ? createdCrypto.keys.signPubJwk : null
            });
            await enterSession(candidateId, null, { e2eeBundle: createdCrypto.bundle }, createdCrypto.keys);
          } else {
            var pinHash = sha256(candidateId + ':' + pin);
            await fbRequest('/users/' + candidateId + '.json', 'PUT', {
              pinHash: pinHash, User: 'Undefined', createdAt: Date.now(), lastSeen: Date.now(), appVersion: APP_VERSION,
              e2eePub: createdCrypto.keys ? createdCrypto.keys.ecdhPubJwk : null, signPub: createdCrypto.keys ? createdCrypto.keys.signPubJwk : null
            });
            await enterSession(candidateId, pinHash, { e2eeBundle: createdCrypto.bundle }, createdCrypto.keys);
          }
          showToast('Claimed permanent number #' + candidateId);
        } catch (e) { err.textContent = 'Failed: ' + (e.message || e); err.classList.add('show'); }
        finally { btn.disabled = false; btn.textContent = 'Claim Number & Start'; }
      }
      async function completeLegacyMigration(id, newPin, oldUser) {
        var authRes = await fbAuthCall('accounts:signUp', { email: id + '@sixchat.local', password: newPin, returnSecureToken: true });
        authSession = { uid: authRes.localId, idToken: authRes.idToken, refreshToken: authRes.refreshToken, expiresAt: Date.now() + ((parseInt(authRes.expiresIn, 10) || 3600) * 1000) };
        await fbRequest('/claims/' + id + '.json', 'PUT', { uid: authSession.uid, createdAt: (oldUser && oldUser.createdAt) || Date.now() });
        var mergedProfile = await fetchSmartProfile(id);
        if (!mergedProfile.myPfp && oldUser && isValidPfp(oldUser.pfp)) mergedProfile.myPfp = oldUser.pfp;
        var keys = await ensureMyE2eeKeys(id, newPin, mergedProfile.e2eeBundle || null);
        mergedProfile.e2eeBundle = state.e2eeBundle;
        await fbRequest('/users/' + id + '.json', 'PATCH', {
          uid: authSession.uid, pinHash: null, lastSeen: Date.now(), appVersion: APP_VERSION,
          e2eePub: keys ? keys.ecdhPubJwk : (oldUser && oldUser.e2eePub) || null, signPub: keys ? keys.signPubJwk : (oldUser && oldUser.signPub) || null
        });
        await enterSession(id, null, mergedProfile, keys);
        showToast('Account #' + id + ' upgraded & signed in!');
      }
      async function loginAccount() {
        if (isAppLocked) return;
        var err = document.getElementById('loginErr'); err.classList.remove('show');
        if (Date.now() < loginFailures.lockedUntil) { err.textContent = 'Too many failed attempts. Please wait ' + Math.ceil((loginFailures.lockedUntil - Date.now()) / 1000) + 's.'; err.classList.add('show'); return; }
        var id = document.getElementById('loginIdInput').value.trim(), pin = document.getElementById('loginPinInput').value;
        if (!isValidSixDigit(id)) { err.textContent = 'Enter a valid 6-digit number.'; err.classList.add('show'); return; }
        if (!pin) { err.textContent = 'Enter your PIN.'; err.classList.add('show'); return; }
        var btn = document.getElementById('loginAccountBtn'); btn.disabled = true; btn.textContent = 'Signing in...';
        try {
          if (isFirebaseAuthConfigured()) {
            try {
              var authRes = await fbAuthCall('accounts:signInWithPassword', { email: id + '@sixchat.local', password: pin, returnSecureToken: true });
              loginFailures = { count: 0, lockedUntil: 0 };
              authSession = { uid: authRes.localId, idToken: authRes.idToken, refreshToken: authRes.refreshToken, expiresAt: Date.now() + ((parseInt(authRes.expiresIn, 10) || 3600) * 1000) };
              var mergedProfile = await fetchSmartProfile(id), user = await fbRequest('/users/' + id + '.json', 'GET').catch(function () { return null; });
              if (!mergedProfile.myPfp && user && isValidPfp(user.pfp)) mergedProfile.myPfp = user.pfp;
              var keys = await ensureMyE2eeKeys(id, pin, mergedProfile.e2eeBundle || null);
              mergedProfile.e2eeBundle = state.e2eeBundle;
              await fbRequest('/users/' + id + '.json', 'PATCH', {
                lastSeen: Date.now(), appVersion: APP_VERSION,
                e2eePub: keys ? keys.ecdhPubJwk : (user && user.e2eePub) || null, signPub: keys ? keys.signPubJwk : (user && user.signPub) || null
              });
              await enterSession(id, null, mergedProfile, keys);
              showToast('Signed in as #' + id); return;
            } catch (authErr) {
              var msg = String(authErr && authErr.message || '');
              if (msg.indexOf('EMAIL_NOT_FOUND') !== -1 || msg.indexOf('INVALID_LOGIN_CREDENTIALS') !== -1) {
                var legacyUser = await fbRequest('/users/' + id + '.json', 'GET').catch(function () { return null; });
                if (legacyUser && legacyUser.pinHash && !legacyUser.uid) {
                  if (!constTimeEqual(legacyUser.pinHash, sha256(id + ':' + pin))) throw new Error('Incorrect PIN.');
                  loginFailures = { count: 0, lockedUntil: 0 };
                  if (pin.length >= 6) { await completeLegacyMigration(id, pin, legacyUser); return; }
                  pendingMigration = { id: id, user: legacyUser };
                  document.getElementById('migrateInfoText').textContent = 'Account #' + id + ' verified! Choose a new 6+ character PIN to upgrade without losing any data.';
                  document.getElementById('migrateNewPinInput').value = ''; document.getElementById('migrateErr').classList.remove('show');
                  showAuthPane('migrate'); return;
                }
              }
              throw authErr;
            }
          } else {
            var userLegacy = await fbRequest('/users/' + id + '.json', 'GET');
            if (!userLegacy || !userLegacy.pinHash) { err.textContent = 'No account found for #' + id; err.classList.add('show'); return; }
            var pinHash = sha256(id + ':' + pin);
            if (!constTimeEqual(userLegacy.pinHash, pinHash)) {
              loginFailures.count++;
              if (loginFailures.count >= 5) { loginFailures.lockedUntil = Date.now() + 30000; loginFailures.count = 0; err.textContent = 'Too many failed attempts. Locked for 30s.'; }
              else err.textContent = 'Incorrect PIN.';
              err.classList.add('show'); return;
            }
            loginFailures = { count: 0, lockedUntil: 0 };
            var mp = await fetchSmartProfile(id);
            if (!mp.myPfp && isValidPfp(userLegacy.pfp)) mp.myPfp = userLegacy.pfp;
            var uKeys = await ensureMyE2eeKeys(id, pin, mp.e2eeBundle || null);
            mp.e2eeBundle = state.e2eeBundle;
            await fbRequest('/users/' + id + '.json', 'PATCH', {
              lastSeen: Date.now(), appVersion: APP_VERSION,
              e2eePub: uKeys ? uKeys.ecdhPubJwk : userLegacy.e2eePub || null, signPub: uKeys ? uKeys.signPubJwk : userLegacy.signPub || null
            });
            await enterSession(id, pinHash, mp, uKeys);
            showToast('Signed in as #' + id);
          }
        } catch (e) {
          loginFailures.count++;
          if (loginFailures.count >= 5) { loginFailures.lockedUntil = Date.now() + 30000; loginFailures.count = 0; err.textContent = 'Too many failed attempts. Locked for 30s.'; }
          else err.textContent = 'Error: ' + (e.message || e);
          err.classList.add('show');
        } finally { btn.disabled = false; btn.textContent = 'Sign In'; }
      }
      function logoutSession() {
        closeDevConsole(); stopStreams();
if (state.myId && currentFcmToken && authSession.idToken) {
          var tk = sha256(currentFcmToken).slice(0, 24);
          fetch(DB_URL + '/fcmTokens/' + state.myId + '/' + tk + '.json?auth=' + encodeURIComponent(authSession.idToken), { method: 'DELETE' }).catch(function () {});
          currentFcmToken = null;
        }
        if (callState.status !== 'idle') endActiveCall(true, 'Call ended (signed out)');
        clearInterval(pollTimer); clearInterval(heartbeatTimer); clearInterval(versionTimer); clearInterval(muteUiTimer); muteUiTimer = null;
if (state.myId) safeDel(SESSION_KEY + '_' + state.myId);
        safeDel(AUTH_KEY); sessDel(SESSION_KEY);
        authSession = { uid: null, idToken: null, refreshToken: null, expiresAt: 0 };
        myCryptoKeys = null; sharedAesCache = {}; pendingMigration = null;
        activeChatKey = null; clearPendingMedia(); clearReplyingTo();
        state.myId = null; state.myPfp = null; state.unread = {}; state.pinned = {}; state.e2eeBundle = null;
        awayMessageCount = 0; updateDocumentTitle();
        document.getElementById('myIdDisplay').textContent = '------'; renderMyCardAvatar();
        document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex';
        document.getElementById('sidebarList').innerHTML = ''; candidateId = generateSixDigits();
        setNetStatus('connecting', 'Signed out'); showAuthPane('create'); showAuthModal();
      }

      /* ---------------- Real-Time SSE Streams ---------------- */
      function stopStreams() {
        clearTimeout(sseRefreshTimer); sseRefreshTimer = null;
        if (inboxSource) { try { inboxSource.close(); } catch (e) {} inboxSource = null; }
        if (typingSource) { try { typingSource.close(); } catch (e) {} typingSource = null; }
      }
      function closeTypingStream() { if (typingSource) { try { typingSource.close(); } catch (e) {} typingSource = null; } }
      async function startTypingStream() {
        closeTypingStream();
        if (!state.myId || isAppLocked || usePollingFallback || !window.EventSource || !activeChatKey || activeChatKey === 'dm:anonymous' || document.hidden) return;
        try {
          var tok = (isFirebaseAuthConfigured() && authSession.refreshToken) ? await refreshIdTokenIfNeeded(false).catch(function () { return null; }) : null;
          var es = new EventSource(DB_URL + '/typing/' + state.myId + '.json' + (tok ? '?auth=' + encodeURIComponent(tok) : ''));
          typingSource = es;
          var typingCache = {};
          function recomputeTyping() {
            if (!activeChatKey || activeChatKey === 'dm:anonymous') return;
            typingState[activeChatKey] = {};
            var now = Date.now();
            Object.keys(typingCache).forEach(function (senderId) {
              if (!isValidSixDigit(senderId) || state.blocked[senderId]) return;
              var t = typingCache[senderId]; if (!t || (now - t.ts) > 5500) return;
              var key = (t.scope === 'group' && t.groupId) ? 'group:' + t.groupId : 'dm:' + senderId;
              if (key === activeChatKey) typingState[activeChatKey][senderId] = t.ts;
            });
            renderTypingBar();
          }
          es.addEventListener('put', function (ev) {
            try {
              var msg = JSON.parse(ev.data);
              if (msg.path === '/') typingCache = (msg.data && typeof msg.data === 'object') ? msg.data : {};
              else { var p = msg.path.replace(/^\//, '').split('/')[0]; if (p) { if (msg.data === null) delete typingCache[p]; else typingCache[p] = msg.data; } }
              recomputeTyping();
            } catch (e) {}
          });
          es.addEventListener('patch', function (ev) {
            try { var msg = JSON.parse(ev.data); if (msg.path === '/' && msg.data && typeof msg.data === 'object') Object.assign(typingCache, msg.data); recomputeTyping(); } catch (e) {}
          });
          es.onerror = function () { closeTypingStream(); };
        } catch (e) {}
      }
      async function startInboxStream() {
        if (inboxSource) { try { inboxSource.close(); } catch (e) {} inboxSource = null; }
        clearTimeout(sseRefreshTimer);
        if (!state.myId || isAppLocked || usePollingFallback || !window.EventSource) return;
        try {
          var tok = (isFirebaseAuthConfigured() && authSession.refreshToken) ? await refreshIdTokenIfNeeded(false).catch(function () { return null; }) : null;
          var es = new EventSource(DB_URL + '/inboxes/' + state.myId + '.json' + (tok ? '?auth=' + encodeURIComponent(tok) : ''));
          inboxSource = es;
          var handlingQueue = Promise.resolve();
          function handleInboxPayload(rawMap) {
            if (!rawMap || typeof rawMap !== 'object') return;
            handlingQueue = handlingQueue.then(async function () {
              var changed = false, ackList = [], delList = [], keys = Object.keys(rawMap);
              for (var k = 0; k < keys.length; k++) {
                var pushKey = keys[k], pkt = rawMap[pushKey];
                if (pkt && typeof pkt === 'object' && isValidSixDigit(pkt.from) && pkt.from !== state.myId) {
                  var res = await processPacket(pkt.from, pkt);
                  if (res.changed) changed = true;
                  if (res.ackTo) ackList.push({ to: res.ackTo, msgId: pkt.id });
                }
                if (pkt !== null) delList.push(fbRequest('/inboxes/' + state.myId + '/' + pushKey + '.json', 'DELETE').catch(function () {}));
              }
              if (delList.length) await Promise.all(delList);
              for (var j = 0; j < ackList.length; j++) sendPacket(ackList[j].to, { type: 'ack', id: uid(), msgId: ackList[j].msgId }).catch(function () {});
              if (changed) { scheduleCloudBackup(); renderAll(); }
            }).catch(function () {});
          }
          es.onopen = function () { sseErrorCount = 0; setNetStatus('online', 'Live'); };
          es.addEventListener('put', function (ev) {
            try {
              var msg = JSON.parse(ev.data);
              if (msg.path === '/') { if (msg.data && typeof msg.data === 'object') handleInboxPayload(msg.data); }
              else { var key = msg.path.replace(/^\//, '').split('/')[0]; if (key && msg.data && typeof msg.data === 'object') { var obj = {}; obj[key] = msg.data; handleInboxPayload(obj); } }
            } catch (e) {}
          });
          es.addEventListener('patch', function (ev) {
            try { var msg = JSON.parse(ev.data); if (msg.path === '/' && msg.data && typeof msg.data === 'object') handleInboxPayload(msg.data); } catch (e) {}
          });
          es.addEventListener('auth_revoked', function () {
            refreshIdTokenIfNeeded(true).then(function () { startInboxStream(); startTypingStream(); }).catch(function () {});
          });
          es.onerror = function () {
            sseErrorCount++;
            if (sseErrorCount >= 4) {
              usePollingFallback = true; stopStreams(); clearInterval(pollTimer);
              pollTimer = setInterval(function () { if (state.myId && !isAppLocked && (!document.hidden || callState.status !== 'idle')) pollOnce(); }, 5000);
            }
          };
          sseRefreshTimer = setTimeout(function () {
            if (!state.myId || isAppLocked) return;
            refreshIdTokenIfNeeded(true).catch(function () {}).finally(function () { startInboxStream(); startTypingStream(); });
          }, 45 * 60 * 1000);
        } catch (e) { usePollingFallback = true; }
      }
      function startLoops() {
        clearInterval(pollTimer); clearInterval(heartbeatTimer); clearInterval(versionTimer); stopStreams();
        if (window.EventSource && !usePollingFallback) { startInboxStream(); startTypingStream(); }
        else pollTimer = setInterval(function () { if (state.myId && !isAppLocked && (!document.hidden || callState.status !== 'idle')) pollOnce(); }, 5000);
        heartbeatTimer = setInterval(function () {
          if (!state.myId || isAppLocked || document.hidden) return;
          fbRequest('/users/' + state.myId + '.json', 'PATCH', { lastSeen: Date.now(), appVersion: APP_VERSION }).catch(function () {});
          refreshPresence(false);
        }, 60000);
        versionTimer = setInterval(function () { if (!document.hidden && !isAppLocked) checkAppVersion(false); }, 20 * 60 * 1000);
      }
      async function refreshPresence(includePfps) {
        if (!state.myId || isAppLocked) return;
        var ids = new Set(Object.keys(state.friends));
        Object.values(state.groups).forEach(function (g) { (g.members || []).forEach(function (m) { if (m !== state.myId) ids.add(m); }); });
        var pfpUpdated = false;
        await Promise.all(Array.from(ids).map(async function (id) {
          try {
            var ls = await fbRequest('/users/' + id + '/lastSeen.json', 'GET');
            if (typeof ls === 'number') presenceMap[id] = ls;
            if (includePfps || !Object.prototype.hasOwnProperty.call(state.peerPfpTimes, id)) {
              var pfpTime = await fbRequest('/users/' + id + '/pfpUpdatedAt.json', 'GET');
              if (typeof pfpTime === 'number' && pfpTime > (state.peerPfpTimes[id] || 0)) {
                var remotePfp = await fbRequest('/users/' + id + '/pfp.json', 'GET');
                state.peerPfpTimes[id] = pfpTime;
                state.peerPfps[id] = isValidPfp(remotePfp) ? remotePfp : null;
                pfpUpdated = true;
              }
            }
            await getPeerPublicKeys(id, false);
          } catch (e) {}
        }));
        if (pfpUpdated) scheduleCloudBackup();
        renderSidebar(); renderActiveHeader();
        if (pfpUpdated && activeChatKey && activeChatKey.indexOf('group:') === 0) renderMessages();
      }

      /* ---------------- Packet Sending & Polling ---------------- */
      async function sendPacket(targetId, packet) { if (isAppLocked) throw new Error('Update required'); packet.from = state.myId; await signPacketObj(packet, targetId); await fbRequest('/inboxes/' + targetId + '.json', 'POST', packet); }
      function markMessageDelivered(msgId) {
        var keys = Object.keys(state.chats);
        for (var i = 0; i < keys.length; i++) { var msg = state.chats[keys[i]].find(function (m) { return m.id === msgId; }); if (msg) { msg.status = 'delivered'; return true; } }
        return false;
      }
      function addChatMessage(key, msg) {
        if (!state.chats[key]) state.chats[key] = [];
        if (!state.chats[key].some(function (m) { return m.id === msg.id; })) {
          if (state.myId && msg.id && (msg.image || msg.video)) idbPutMedia(state.myId, msg.id, msg.image, msg.video);
          state.chats[key].push(msg);
        }
      }
      async function pollOnce() {
        if (isPolling || !state.myId || isAppLocked) return;
        isPolling = true;
        try {
          var inbox = await fbRequest('/inboxes/' + state.myId + '.json', 'GET');
          setNetStatus('online', (inboxSource && !usePollingFallback) ? 'Live' : 'Online');
          var changed = false, ackList = [], delList = [];
          if (inbox && typeof inbox === 'object') {
            var pushKeys = Object.keys(inbox);
            for (var k = 0; k < pushKeys.length; k++) {
              var pushKey = pushKeys[k], pkt = inbox[pushKey];
              if (pkt && typeof pkt === 'object' && isValidSixDigit(pkt.from) && pkt.from !== state.myId) {
                var res = await processPacket(pkt.from, pkt);
                if (res.changed) changed = true;
                if (res.ackTo) ackList.push({ to: res.ackTo, msgId: pkt.id });
              }
              delList.push(fbRequest('/inboxes/' + state.myId + '/' + pushKey + '.json', 'DELETE').catch(function () {}));
            }
          }
          if (delList.length) await Promise.all(delList);
          for (var j = 0; j < ackList.length; j++) sendPacket(ackList[j].to, { type: 'ack', id: uid(), msgId: ackList[j].msgId }).catch(function () {});
          if (usePollingFallback && activeChatKey && activeChatKey !== 'dm:anonymous' && !document.hidden) {
            var typingRaw = await fbRequest('/typing/' + state.myId + '.json', 'GET').catch(function () { return null; });
            typingState[activeChatKey] = {};
            if (typingRaw && typeof typingRaw === 'object') {
              var now = Date.now();
              Object.keys(typingRaw).forEach(function (senderId) {
                if (!isValidSixDigit(senderId) || state.blocked[senderId]) return;
                var t = typingRaw[senderId]; if (!t || (now - t.ts) > 5500) return;
                var key = (t.scope === 'group' && t.groupId) ? 'group:' + t.groupId : 'dm:' + senderId;
                if (key === activeChatKey) typingState[activeChatKey][senderId] = t.ts;
              });
            }
            renderTypingBar();
          }
          if (changed) { scheduleCloudBackup(); renderAll(); }
        } catch (e) { setNetStatus('offline', 'Network error'); }
        finally { isPolling = false; }
      }
      function sanitizeReplyTo(r) {
        if (!r || typeof r !== 'object' || typeof r.id !== 'string' || !isValidSixDigit(r.sender)) return undefined;
        return { id: r.id.slice(0, 64), sender: r.sender, text: String(r.text || '').slice(0, 120), hasImage: !!r.hasImage, hasVideo: !!r.hasVideo };
      }

      async function processPacket(senderId, pkt) {
        if (state.blocked && state.blocked[senderId]) return { changed: false, ackTo: null };
        var sigValid = await verifyIncomingPacket(senderId, pkt);
        if (!sigValid) return { changed: false, ackTo: null };
        var changed = false, ackTo = null;
        if (pkt.type === 'ack') { if (markMessageDelivered(pkt.msgId)) changed = true; return { changed: changed, ackTo: null }; }
        if (typeof pkt.id !== 'string' || !pkt.id || pkt.id.length > 80) return { changed: false, ackTo: null };
        if (state.seenMsgIds[pkt.id]) return { changed: false, ackTo: (pkt.type === 'dm' || pkt.type === 'group_msg') ? senderId : null };
        state.seenMsgIds[pkt.id] = Date.now(); pruneSeenIds(); changed = true;

        if (pkt.type === 'call_offer' || pkt.type === 'call_answer' || pkt.type === 'call_ice' || pkt.type === 'call_reject' || pkt.type === 'call_end' || pkt.type === 'call_busy') {
          if (!state.friends[senderId]) return { changed: true, ackTo: null };
          var cData = null;
          if (pkt.enc) cData = await decryptDmPayload(senderId, pkt.enc).catch(function () { return null; });
          else if (typeof pkt.text === 'string') { try { cData = JSON.parse(pkt.text); } catch (e) {} }
          if (!cData || typeof cData !== 'object' || typeof cData.callId !== 'string') return { changed: true, ackTo: null };
          if (pkt.type === 'call_offer') {
            if (Date.now() - (pkt.ts || 0) > 45000) { addChatMessage('dm:' + senderId, { id: 'sys_missed_' + uid(), sys: true, text: '📞 Missed ' + (cData.withVideo ? 'video' : 'voice') + ' call from ' + getDisplayName(senderId) + '.', ts: pkt.ts || Date.now() }); return { changed: true, ackTo: null }; }
            if (callState.status !== 'idle') {
              sendCallSignal(senderId, 'call_busy', { callId: cData.callId }).catch(function () {});
              showToast('Missed call from ' + getDisplayName(senderId) + ' (busy)');
              addChatMessage('dm:' + senderId, { id: 'sys_busy_' + uid(), sys: true, text: '📞 Missed ' + (cData.withVideo ? 'video' : 'voice') + ' call (busy).', ts: Date.now() });
              return { changed: true, ackTo: null };
            }
            callState.status = 'ringing-in'; callState.callId = cData.callId; callState.peerId = senderId;
            var iceKey = senderId + ':' + cData.callId; callState.withVideo = !!cData.withVideo; callState.pendingOffer = cData.sdp; callState.iceQueue = callState.earlyIce[iceKey] || []; delete callState.earlyIce[iceKey]; callState.minimized = false;
            playRingTone(true); callState.ringTimerId = setInterval(function () { if (callState.status === 'ringing-in') playRingTone(true); }, 2500);
            updateCallUi(); showToast('Incoming ' + (callState.withVideo ? 'video' : 'voice') + ' call from ' + getDisplayName(senderId));
          } else if (pkt.type === 'call_answer') {
            if (callState.status === 'ringing-out' && callState.callId === cData.callId && callState.peerId === senderId && callState.pc && cData.sdp) {
              clearInterval(callState.ringTimerId); callState.ringTimerId = null; callState.status = 'connecting';
              await callState.pc.setRemoteDescription(new RTCSessionDescription({ type: 'answer', sdp: cData.sdp })).catch(function () {});
              while (callState.iceQueue.length) await callState.pc.addIceCandidate(new RTCIceCandidate(callState.iceQueue.shift())).catch(function () {});
              updateCallUi();
            }
          } else if (pkt.type === 'call_ice') {
            if (callState.status === 'idle' && cData.candidate) {
              var eKey = senderId + ':' + cData.callId;
              if (!callState.earlyIce[eKey]) callState.earlyIce[eKey] = [];
              callState.earlyIce[eKey].push(cData.candidate);
            } else if (callState.peerId === senderId && callState.callId === cData.callId && cData.candidate) {
              if (callState.pc && callState.pc.remoteDescription) await callState.pc.addIceCandidate(new RTCIceCandidate(cData.candidate)).catch(function () {});
              else callState.iceQueue.push(cData.candidate);
            }
          } else if (pkt.type === 'call_reject') {
            if (callState.peerId === senderId && callState.callId === cData.callId) { showToast(getDisplayName(senderId) + ' declined the call'); endActiveCall(false, '📵 ' + getDisplayName(senderId) + ' declined the call.'); }
          } else if (pkt.type === 'call_busy') {
            if (callState.peerId === senderId && callState.callId === cData.callId) { showToast(getDisplayName(senderId) + ' is on another call'); endActiveCall(false, '📞 ' + getDisplayName(senderId) + ' was busy.'); }
          } else if (pkt.type === 'call_end') {
            if (callState.peerId === senderId && callState.callId === cData.callId) {
              var wasRinging = callState.status === 'ringing-in';
              showToast(wasRinging ? 'Missed call from ' + getDisplayName(senderId) : 'Call ended');
              endActiveCall(false, wasRinging ? ('📞 Missed call from ' + getDisplayName(senderId) + '.') : null);
            }
          }
          return { changed: true, ackTo: null };
        }

        if (pkt.type === 'pin_update') {
          var pData = null;
          if (pkt.enc) pData = await decryptDmPayload(senderId, pkt.enc).catch(function () { return null; });
          else if (typeof pkt.text === 'string') { try { pData = JSON.parse(pkt.text); } catch (e) {} }
          if (!pData || typeof pData !== 'object' || !pData.entry || typeof pData.entry.id !== 'string') return { changed: true, ackTo: null };
          var targetPinKey = null;
          if (pData.chatScope === 'dm' && state.friends[senderId]) targetPinKey = 'dm:' + senderId;
          else if (pData.chatScope === 'group' && typeof pData.groupId === 'string') { var pg = state.groups[pData.groupId]; if (pg && pg.createdBy === senderId) targetPinKey = 'group:' + pData.groupId; }
          if (!targetPinKey) return { changed: true, ackTo: null };
          var pList = getPinnedList(targetPinKey).slice(), ent = pData.entry;
          var cleanEnt = { id: String(ent.id).slice(0, 80), sender: isValidSixDigit(ent.sender) ? ent.sender : senderId, text: String(ent.text || '').slice(0, 140), hasImage: !!ent.hasImage, hasVideo: !!ent.hasVideo, ts: Number(ent.ts) || Date.now(), pinnedBy: senderId, pinnedAt: Number(ent.pinnedAt) || Date.now() };
          if (pData.action === 'unpin') pList = pList.filter(function (x) { return x.id !== cleanEnt.id; });
          else { pList = pList.filter(function (x) { return x.id !== cleanEnt.id; }); pList.unshift(cleanEnt); }
          if (pList.length === 0) delete state.pinned[targetPinKey]; else state.pinned[targetPinKey] = pList;
          addChatMessage(targetPinKey, { id: 'sys_pin_' + uid(), sys: true, text: '📌 ' + getDisplayName(senderId) + ' ' + (pData.action === 'unpin' ? 'unpinned' : 'pinned') + ' a message.', ts: Date.now() });
          showToast(getDisplayName(senderId) + ' ' + (pData.action === 'unpin' ? 'unpinned' : 'pinned') + ' a message');
          return { changed: true, ackTo: null };
        }

        if (pkt.type === 'pfp_update') {
          state.peerPfps[senderId] = isValidPfp(pkt.pfp) ? pkt.pfp : null; state.peerPfpTimes[senderId] = pkt.ts || Date.now();
        } else if (pkt.type === 'friend_request') {
          if (state.friends[senderId]) sendPacket(senderId, { type: 'friend_accept', id: uid(), ts: Date.now() }).catch(function () {});
          else { state.incomingRequests[senderId] = { id: senderId, ts: pkt.ts || Date.now() }; showToast('New friend request from #' + senderId); playChime(); }
        } else if (pkt.type === 'friend_accept') {
          if (!state.outgoingRequests[senderId] && !state.incomingRequests[senderId] && !state.friends[senderId]) return { changed: true, ackTo: null };
          var pending = state.outgoingRequests[senderId], nick = pending ? pending.nickname : '';
          delete state.outgoingRequests[senderId]; delete state.incomingRequests[senderId];
          if (!state.friends[senderId]) {
            state.friends[senderId] = { id: senderId, nickname: nick, addedAt: Date.now() };
            addChatMessage('dm:' + senderId, { id: 'sys_' + uid(), sys: true, text: getDisplayName(senderId) + ' accepted your request. You can now chat!', ts: Date.now() });
            showToast(getDisplayName(senderId) + ' accepted your request!'); playChime(); refreshPresence(true);
          }
        } else if (pkt.type === 'friend_decline') {
          if (state.outgoingRequests[senderId]) { delete state.outgoingRequests[senderId]; showToast('#' + senderId + ' declined your request.'); }
        } else if (pkt.type === 'dm') {
          if (state.friends[senderId]) {
            var dmKey = 'dm:' + senderId;
            if (isSenderMutedIn(dmKey, senderId)) return { changed: true, ackTo: senderId };
            var rawText = pkt.text, rawImage = pkt.image, rawVideo = pkt.video, rawReply = pkt.replyTo;
            if (pkt.enc) {
              var dec = await decryptDmPayload(senderId, pkt.enc).catch(function () { return null; });
              if (!dec) { addChatMessage(dmKey, { id: pkt.id, sender: senderId, text: '🔒 [Unable to decrypt message]', ts: pkt.ts || Date.now() }); return { changed: true, ackTo: senderId }; }
              rawText = dec.text; rawImage = dec.image; rawVideo = dec.video; rawReply = dec.replyTo;
            }
            var safeImg = isValidSafeImage(rawImage) ? rawImage : null, safeVid = isValidSafeVideo(rawVideo) ? rawVideo : null;
            var msgText = String(rawText || '').slice(0, MAX_MSG_LEN);
            if (!msgText && !safeImg && !safeVid) return { changed: true, ackTo: senderId };
            addChatMessage(dmKey, { id: pkt.id, sender: senderId, text: msgText, image: safeImg || undefined, video: safeVid || undefined, replyTo: sanitizeReplyTo(rawReply), ts: pkt.ts || Date.now() });
            var spamRes = recordMessageAndCheckSpam(dmKey, senderId, pkt.id, pkt.ts || Date.now());
            if (spamRes.triggered) { showToast(getDisplayName(senderId) + ' was muted for 10s for spamming'); return { changed: true, ackTo: senderId }; }
            if (document.hidden) awayMessageCount++;
            if (activeChatKey !== dmKey) state.unread[dmKey] = (state.unread[dmKey] || 0) + 1;
            if (activeChatKey !== dmKey || document.hidden) { showToast(getDisplayName(senderId) + ': ' + (safeVid ? '🎥 Video' : (safeImg ? '📷 Photo' : msgText.slice(0, 42)))); playChime(); }
            ackTo = senderId;
          }
        } else if (pkt.type === 'spam_mute') {
          var targetKey = (pkt.chatScope === 'group' && pkt.groupId && state.groups[pkt.groupId]) ? 'group:' + pkt.groupId : (state.friends[senderId] ? 'dm:' + senderId : null);
          if (targetKey && Array.isArray(pkt.deletedIds)) {
            var delSet = {}; pkt.deletedIds.slice(0, 30).forEach(function (id) { if (typeof id === 'string') delSet[id] = true; });
            deleteSpammedMessages(targetKey, senderId, delSet);
            var entry = getSpamEntry(targetKey, senderId);
            if (entry.mutedUntil <= Date.now()) {
              entry.mutedUntil = Math.min(Date.now() + SPAM_MUTE_MS, Math.max(Date.now(), Number(pkt.mutedUntil) || (Date.now() + SPAM_MUTE_MS)));
              savePersistedMutes();
              addChatMessage(targetKey, { id: 'sys_spam_' + uid(), sys: true, text: '🔇 ' + getDisplayName(senderId) + ' was muted for 10 seconds for spamming (spammed messages deleted).', ts: Date.now() });
            }
            entry.items = [];
          }
        } else if (pkt.type === 'group_sync') {
          var members = Array.isArray(pkt.members) ? pkt.members.filter(isValidSixDigit).slice(0, 100) : [];
          var canAccept = state.friends[senderId] || state.groups[pkt.groupId] || (state.kickedGroupHosts[pkt.groupId] === senderId);
          if (typeof pkt.groupId === 'string' && members.indexOf(state.myId) !== -1 && canAccept) {
            var existingG = state.groups[pkt.groupId], isNew = !existingG;
            var hostId = existingG ? existingG.createdBy : (isValidSixDigit(pkt.createdBy) ? pkt.createdBy : senderId);
            var incomingKicked = (pkt.kicked && typeof pkt.kicked === 'object') ? pkt.kicked : {};
            var finalKicked = existingG ? (existingG.kicked || {}) : {};
            if (senderId === hostId) { finalKicked = {}; Object.keys(incomingKicked).forEach(function (kId) { if (isValidSixDigit(kId)) finalKicked[kId] = incomingKicked[kId]; }); }
            var filteredMembers = Array.from(new Set(members)).filter(function (m) { return senderId === hostId || !finalKicked[m]; });
            if (filteredMembers.indexOf(state.myId) === -1) return { changed: true, ackTo: null };
            delete state.kickedGroupHosts[pkt.groupId];
            state.groups[pkt.groupId] = { id: pkt.groupId, name: String(pkt.name || 'Group Chat').slice(0, 40), members: filteredMembers, createdBy: hostId, kicked: finalKicked, ts: pkt.ts || Date.now() };
            if (senderId === hostId && Array.isArray(pkt.pinned)) state.pinned['group:' + pkt.groupId] = pkt.pinned.slice(0, 50);
            addChatMessage('group:' + pkt.groupId, { id: 'sys_' + uid(), sys: true, text: isNew ? getDisplayName(senderId) + ' added you to "' + state.groups[pkt.groupId].name + '"' : getDisplayName(senderId) + ' updated group details', ts: Date.now() });
            if (isNew) { showToast('Added to group: ' + state.groups[pkt.groupId].name); playChime(); }
            refreshPresence(true);
          }
        } else if (pkt.type === 'group_kick') {
          var kickedG = state.groups[pkt.groupId], expectedHost = kickedG ? kickedG.createdBy : pkt.hostId;
          if (expectedHost === senderId) {
            var gTitle = (kickedG && kickedG.name) || pkt.groupName || 'Group';
            state.kickedGroupHosts[pkt.groupId] = senderId; delete state.groups[pkt.groupId]; delete state.unread['group:' + pkt.groupId];
            if (activeChatKey === 'group:' + pkt.groupId) { activeChatKey = null; document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex'; closeChatMobile(); }
            showToast('You were kicked from "' + gTitle + '" by the host.'); playChime();
          }
        } else if (pkt.type === 'group_rejoin_request') {
          var hostG = state.groups[pkt.groupId];
          if (hostG && hostG.createdBy === state.myId && hostG.members.indexOf(senderId) !== -1 && isValidSixDigit(pkt.targetId)) {
            var isFriended = !!state.friends[senderId], reqDmKey = isFriended ? 'dm:' + senderId : 'dm:anonymous';
            var reqLabel = isFriended ? getDisplayName(senderId) : 'Anonymous', tgtLabel = state.friends[pkt.targetId] ? getDisplayName(pkt.targetId) : '#' + pkt.targetId;
            addChatMessage(reqDmKey, {
              id: pkt.id, sender: isFriended ? senderId : 'anonymous',
              text: reqLabel + ' wants to add ' + tgtLabel + ' back to "' + hostG.name + '".',
              rejoinReq: { reqId: pkt.id, groupId: hostG.id, groupName: hostG.name, requesterId: senderId, anonymous: !isFriended, targetId: pkt.targetId, status: 'pending' },
              ts: pkt.ts || Date.now()
            });
            if (document.hidden) awayMessageCount++;
            if (activeChatKey !== reqDmKey) state.unread[reqDmKey] = (state.unread[reqDmKey] || 0) + 1;
            if (activeChatKey !== reqDmKey || document.hidden) { showToast(reqLabel + ' requested to re-add someone to "' + hostG.name + '"'); playChime(); }
          }
        } else if (pkt.type === 'group_rejoin_result') {
          var targetLbl = getDisplayName(pkt.targetId);
          showToast(pkt.approved ? ('Host accepted your request to re-add ' + targetLbl + ' to "' + (pkt.groupName || 'group') + '"!') : ('Host declined your request to re-add ' + targetLbl + ' to "' + (pkt.groupName || 'group') + '".'));
          playChime();
        } else if (pkt.type === 'group_msg') {
          var g = state.groups[pkt.groupId];
          if (g && g.members.indexOf(senderId) !== -1) {
            var gKey = 'group:' + pkt.groupId;
            if (isSenderMutedIn(gKey, senderId)) return { changed: true, ackTo: senderId };
            var safeGImg = isValidSafeImage(pkt.image) ? pkt.image : null, safeGVid = isValidSafeVideo(pkt.video) ? pkt.video : null;
            var gText = String(pkt.text || '').slice(0, MAX_MSG_LEN);
            if (!gText && !safeGImg && !safeGVid) return { changed: true, ackTo: senderId };
            addChatMessage(gKey, { id: pkt.id, sender: senderId, text: gText, image: safeGImg || undefined, video: safeGVid || undefined, replyTo: sanitizeReplyTo(pkt.replyTo), ts: pkt.ts || Date.now() });
            var gSpamRes = recordMessageAndCheckSpam(gKey, senderId, pkt.id, pkt.ts || Date.now());
            if (gSpamRes.triggered) { showToast('[' + g.name + '] ' + getDisplayName(senderId) + ' was muted for 10s for spamming'); return { changed: true, ackTo: senderId }; }
            if (document.hidden) awayMessageCount++;
            if (activeChatKey !== gKey) state.unread[gKey] = (state.unread[gKey] || 0) + 1;
            if (activeChatKey !== gKey || document.hidden) { showToast('[' + g.name + '] ' + getDisplayName(senderId) + ': ' + (safeGVid ? '🎥 Video' : (safeGImg ? '📷 Photo' : gText.slice(0, 35)))); playChime(); }
            ackTo = senderId;
          }
        } else if (pkt.type === 'group_leave') {
          var grp = state.groups[pkt.groupId];
          if (grp && grp.members.indexOf(senderId) !== -1) {
            grp.members = grp.members.filter(function (m) { return m !== senderId; });
            addChatMessage('group:' + pkt.groupId, { id: 'sys_' + uid(), sys: true, text: getDisplayName(senderId) + ' left the group', ts: Date.now() });
          }
        }
        return { changed: changed, ackTo: ackTo };
      }
/* ---------------- Friends, Blocking & Sending ---------------- */
      async function sendFriendRequest() {
        var num = document.getElementById('addNumberInput').value.trim(), nick = document.getElementById('addNicknameInput').value.trim(), errEl = document.getElementById('addError');
        function showErr(m) { errEl.textContent = m; errEl.classList.add('show'); }
        errEl.classList.remove('show');
        if (!isValidSixDigit(num)) return showErr('Please enter a valid 6-digit number.');
        if (num === state.myId) return showErr("You can't add your own number.");
        if (state.blocked[num]) return showErr('You have blocked #' + num + '. Unblock them in Settings first.');
        if (state.friends[num]) return showErr('This person is already in your contacts.');
        if (state.outgoingRequests[num]) return showErr('You already sent a pending request to this number.');
        if (state.incomingRequests[num]) { acceptRequest(num, nick); closeModal('addModal'); return; }
        var btn = document.getElementById('sendRequestBtn'); btn.disabled = true; btn.textContent = 'Sending...';
        try {
          var user = await fbRequest('/users/' + num + '.json', 'GET');
          if (!user) return showErr('No account exists with #' + num + ' yet.');
          state.outgoingRequests[num] = { id: num, nickname: nick, ts: Date.now() };
          await sendPacket(num, { type: 'friend_request', id: uid(), ts: Date.now() });
          scheduleCloudBackup(); closeModal('addModal'); showToast('Request sent to #' + num); renderAll();
        } catch (e) { showErr('Failed to send: ' + (e.message || e)); }
        finally { btn.disabled = false; btn.textContent = 'Send Request'; }
      }
      function acceptRequest(peerId, optionalNick) {
        delete state.incomingRequests[peerId]; delete state.outgoingRequests[peerId];
        state.friends[peerId] = { id: peerId, nickname: optionalNick || '', addedAt: Date.now() };
        addChatMessage('dm:' + peerId, { id: 'sys_' + uid(), sys: true, text: 'You accepted #' + peerId + '. Say hello!', ts: Date.now() });
        sendPacket(peerId, { type: 'friend_accept', id: uid(), ts: Date.now() }).catch(function () {});
        scheduleCloudBackup(); openChat('dm:' + peerId); refreshPresence(true);
      }
      function declineRequest(peerId) { delete state.incomingRequests[peerId]; sendPacket(peerId, { type: 'friend_decline', id: uid(), ts: Date.now() }).catch(function () {}); scheduleCloudBackup(); renderAll(); }
      function blockUser(peerId) {
        if (callState.status !== 'idle' && callState.peerId === peerId) endActiveCall(true, 'Call ended (blocked)');
        state.blocked[peerId] = Date.now(); delete state.incomingRequests[peerId]; delete state.outgoingRequests[peerId]; delete state.friends[peerId]; delete state.unread['dm:' + peerId];
        if (activeChatKey === 'dm:' + peerId) { activeChatKey = null; closeTypingStream(); document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex'; closeChatMobile(); }
        scheduleCloudBackup(); showToast('Blocked #' + peerId); renderAll();
      }
      function removeContact(peerId) {
        if (callState.status !== 'idle' && callState.peerId === peerId) endActiveCall(true, 'Call ended');
        delete state.friends[peerId]; delete state.unread['dm:' + peerId];
        if (activeChatKey === 'dm:' + peerId) { activeChatKey = null; closeTypingStream(); document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex'; closeChatMobile(); }
        scheduleCloudBackup(); showToast('Removed #' + peerId); renderAll();
      }
      function cancelOutgoingRequest(peerId) { delete state.outgoingRequests[peerId]; scheduleCloudBackup(); renderAll(); }

      async function sendMessage() {
        if (!activeChatKey || activeChatKey === 'dm:anonymous' || isAppLocked) return;
        if (isSenderMutedIn(activeChatKey, state.myId)) { updateMuteComposerState(); return showToast('You are currently muted for spamming.'); }
        var input = document.getElementById('msgInput'), text = input.value.trim().slice(0, MAX_MSG_LEN);
        var imgData = pendingImageDataUrl, vidData = pendingVideoDataUrl;
        if (!text && !imgData && !vidData) return;
        var replyPayload = replyingTo ? { id: replyingTo.id, sender: replyingTo.sender, text: replyingTo.text, hasImage: replyingTo.hasImage, hasVideo: replyingTo.hasVideo } : undefined;
        input.value = ''; input.style.height = 'auto'; updateCharCount();
        clearPendingMedia(); clearReplyingTo(); sendTypingSignal(false);
        var msgId = uid(), ts = Date.now(), msgObj = { id: msgId, sender: state.myId, text: text, ts: ts, status: 'sending' };
        if (imgData) msgObj.image = imgData; if (vidData) msgObj.video = vidData; if (replyPayload) msgObj.replyTo = replyPayload;
        addChatMessage(activeChatKey, msgObj);

        var spamRes = recordMessageAndCheckSpam(activeChatKey, state.myId, msgId, ts);
        if (spamRes.triggered) {
          updateMuteComposerState(); renderAll(); scrollToBottom(true); showToast('Muted for 10 seconds for spamming!');
          var scope = activeChatKey.indexOf('group:') === 0 ? 'group' : 'dm';
          var spamPkt = { type: 'spam_mute', id: uid(), chatScope: scope, groupId: scope === 'group' ? activeChatKey.slice(6) : undefined, deletedIds: spamRes.deletedIds, mutedUntil: spamRes.mutedUntil, ts: Date.now() };
          if (scope === 'dm') sendPacket(activeChatKey.slice(3), spamPkt).catch(function () {});
          else { var sg = state.groups[activeChatKey.slice(6)]; if (sg) sg.members.filter(function (m) { return m !== state.myId; }).forEach(function (mId) { sendPacket(mId, Object.assign({}, spamPkt)).catch(function () {}); }); }
          scheduleCloudBackup(); return;
        }
        renderMessages(); scrollToBottom(true);
        try {
          if (activeChatKey.indexOf('dm:') === 0) {
            var peerId = activeChatKey.slice(3);
            var enc = await encryptDmPayload(peerId, { text: text, image: imgData || undefined, video: vidData || undefined, replyTo: replyPayload });
            var dmPkt;
            if (enc) dmPkt = { type: 'dm', id: msgId, enc: enc, ts: ts };
            else { dmPkt = { type: 'dm', id: msgId, text: text, ts: ts }; if (imgData) dmPkt.image = imgData; if (vidData) dmPkt.video = vidData; if (replyPayload) dmPkt.replyTo = replyPayload; }
await sendPacket(peerId, dmPkt);
            triggerRemotePush(peerId, 'dm');
          } else if (activeChatKey.indexOf('group:') === 0) {
            var gid = activeChatKey.slice(6), g = state.groups[gid];
            if (g) {
              await Promise.all(g.members.filter(function (m) { return m !== state.myId; }).map(function (mId) {
                var gp = { type: 'group_msg', id: msgId, groupId: gid, text: text, ts: ts };
                if (imgData) gp.image = imgData; if (vidData) gp.video = vidData; if (replyPayload) gp.replyTo = replyPayload;
                return sendPacket(mId, gp).then(function () {
                  triggerRemotePush(mId, 'group_msg', { groupId: gid, groupName: g.name });
                });
              }));
            }
          }          msgObj.status = 'sent';
        } catch (e) { msgObj.status = 'failed'; showToast('Message failed to send'); }
        scheduleCloudBackup(); renderAll();
      }
      function sendTypingSignal(isTyping) {
        if (!activeChatKey || activeChatKey === 'dm:anonymous' || !state.myId || isAppLocked) return;
        var targets = [], payload = null;
        if (activeChatKey.indexOf('dm:') === 0) { targets = [activeChatKey.slice(3)]; payload = { ts: Date.now(), scope: 'dm' }; }
        else if (activeChatKey.indexOf('group:') === 0) {
          var gid = activeChatKey.slice(6), g = state.groups[gid]; if (!g) return;
          targets = g.members.filter(function (m) { return m !== state.myId; }); payload = { ts: Date.now(), scope: 'group', groupId: gid };
        }
        targets.forEach(function (tid) { fbRequest('/typing/' + tid + '/' + state.myId + '.json', isTyping ? 'PUT' : 'DELETE', isTyping ? payload : undefined).catch(function () {}); });
      }

      /* ---------------- Modals & Group Management ---------------- */
      function openNicknameModal(peerId) {
        nicknameTargetId = peerId;
        document.getElementById('nicknameTargetLabel').textContent = 'Custom nickname for #' + peerId;
        document.getElementById('nicknameInput').value = (state.friends[peerId] && state.friends[peerId].nickname) || '';
        openModal('nicknameModal'); document.getElementById('nicknameInput').focus();
      }
      function saveNickname() {
        if (!nicknameTargetId || !state.friends[nicknameTargetId]) return;
        state.friends[nicknameTargetId].nickname = document.getElementById('nicknameInput').value.trim();
        scheduleCloudBackup(); closeModal('nicknameModal'); renderAll();
      }
      function openContactOptionsModal(peerId) {
        contactOptTargetId = peerId;
        document.getElementById('contactOptionsTitle').textContent = getDisplayName(peerId) + ' (#' + peerId + ')';
        openModal('contactOptionsModal');
      }
      function openCreateGroupModal() {
        var list = document.getElementById('groupMemberChecklist'), err = document.getElementById('groupError');
        err.classList.remove('show'); document.getElementById('groupNameInput').value = ''; list.innerHTML = '';
        var friendIds = Object.keys(state.friends);
        if (!friendIds.length) {
          var empty = document.createElement('div'); empty.style.cssText = 'color:var(--text-muted);font-size:13px;padding:8px 0;';
          empty.textContent = 'You need at least one accepted contact before creating a group.'; list.appendChild(empty);
        } else {
          friendIds.forEach(function (id) {
            var row = document.createElement('label'); row.className = 'check-item';
            var left = document.createElement('div'); left.className = 'check-item-left';
            var cb = document.createElement('input'); cb.type = 'checkbox'; cb.value = id;
            var sp = document.createElement('span'); sp.textContent = getDisplayName(id) + (state.friends[id].nickname ? ' (#' + id + ')' : '');
            left.append(cb, sp); row.appendChild(left); list.appendChild(row);
          });
        }
        openModal('groupModal');
      }
      function createGroup() {
        var name = document.getElementById('groupNameInput').value.trim();
        var checked = Array.from(document.querySelectorAll('#groupMemberChecklist input:checked')).map(function (i) { return i.value; });
        var err = document.getElementById('groupError'); err.classList.remove('show');
        if (!name) { err.textContent = 'Please enter a group name.'; err.classList.add('show'); return; }
        if (!checked.length) { err.textContent = 'Select at least 1 contact.'; err.classList.add('show'); return; }
        var gid = 'g_' + uid(), members = [state.myId].concat(checked);
        state.groups[gid] = { id: gid, name: name, members: members, createdBy: state.myId, kicked: {}, ts: Date.now() };
        addChatMessage('group:' + gid, { id: 'sys_' + uid(), sys: true, text: 'Group "' + name + '" created with ' + members.length + ' members.', ts: Date.now() });
        checked.forEach(function (mId) { sendPacket(mId, { type: 'group_sync', id: uid(), groupId: gid, name: name, members: members, createdBy: state.myId, kicked: {}, ts: Date.now() }).catch(function () {}); });
        scheduleCloudBackup(); closeModal('groupModal'); openChat('group:' + gid); renderAll();
      }
      function kickMemberFromGroup(gid, targetId) {
        var g = state.groups[gid]; if (!g || g.createdBy !== state.myId || targetId === state.myId) return;
        g.members = g.members.filter(function (m) { return m !== targetId; });
        g.kicked = g.kicked || {}; g.kicked[targetId] = Date.now();
        addChatMessage('group:' + gid, { id: 'sys_' + uid(), sys: true, text: getDisplayName(state.myId) + ' kicked ' + getDisplayName(targetId) + ' from the group.', ts: Date.now() });
        sendPacket(targetId, { type: 'group_kick', id: uid(), groupId: gid, groupName: g.name, hostId: state.myId, targetId: targetId, ts: Date.now() }).catch(function () {});
        syncGroupUpdate(g); scheduleCloudBackup(); openGroupInfoModal(gid); renderAll();
        showToast('Kicked ' + getDisplayName(targetId) + ' from "' + g.name + '"');
      }
      function handleRejoinDecision(msgObj, approved) {
        if (!msgObj || !msgObj.rejoinReq || msgObj.rejoinReq.status !== 'pending') return;
        var req = msgObj.rejoinReq, g = state.groups[req.groupId];
        if (approved) {
          if (!g || g.createdBy !== state.myId) return showToast('You are no longer the host of that group.');
          req.status = 'accepted'; if (g.kicked) delete g.kicked[req.targetId];
          if (g.members.indexOf(req.targetId) === -1) g.members.push(req.targetId);
          addChatMessage('group:' + g.id, { id: 'sys_' + uid(), sys: true, text: 'Host accepted request to let ' + getDisplayName(req.targetId) + ' rejoin the group.', ts: Date.now() });
          syncGroupUpdate(g);
          sendPacket(req.requesterId, { type: 'group_rejoin_result', id: uid(), groupId: g.id, groupName: g.name, targetId: req.targetId, approved: true, ts: Date.now() }).catch(function () {});
          showToast('Accepted ' + getDisplayName(req.targetId) + ' back into "' + g.name + '"');
        } else {
          req.status = 'declined';
          sendPacket(req.requesterId, { type: 'group_rejoin_result', id: uid(), groupId: req.groupId, groupName: req.groupName, targetId: req.targetId, approved: false, ts: Date.now() }).catch(function () {});
          showToast('Declined rejoin request.');
        }
        scheduleCloudBackup(); renderAll();
      }
      function openGroupInfoModal(gid) {
        var g = state.groups[gid]; if (!g) return;
        var isHost = g.createdBy === state.myId;
        document.getElementById('groupInfoTitle').textContent = g.name; document.getElementById('editGroupNameInput').value = g.name;
        var membersBox = document.getElementById('groupCurrentMembers'); membersBox.innerHTML = '';
        g.members.forEach(function (id) {
          var item = document.createElement('div'); item.className = 'check-item'; item.style.cursor = 'default';
          var left = document.createElement('div'); left.className = 'check-item-left';
          var dot = document.createElement('span'); dot.className = 'dot ' + (id === state.myId || isPeerOnline(id) ? 'online' : '');
          var miniAv = document.createElement('div'); miniAv.style.cssText = 'width:24px;height:24px;border-radius:7px;display:grid;place-items:center;font-size:10px;font-weight:700;color:#fff;overflow:hidden;flex-shrink:0;';
          setAvatarContent(miniAv, id, getDisplayName(id), getUserPfp(id));
          var lbl = document.createElement('span'); lbl.textContent = id === state.myId ? 'You (#' + state.myId + ')' : getDisplayName(id) + ' (#' + id + ')';
          left.append(dot, miniAv, lbl);
          if (id === g.createdBy) { var hb = document.createElement('span'); hb.className = 'tag-pill tag-host'; hb.textContent = 'Host'; left.appendChild(hb); }
          item.appendChild(left);
          if (isHost && id !== state.myId) {
            var kb = document.createElement('button'); kb.className = 'btn-decline btn-sm'; kb.textContent = 'Kick'; kb.type = 'button';
            kb.onclick = function () { kickMemberFromGroup(gid, id); }; item.appendChild(kb);
          }
          membersBox.appendChild(item);
        });
        var addList = document.getElementById('groupAddMembersList'), addSec = document.getElementById('addToGroupSection');
        addList.innerHTML = '';
        var candidates = Object.keys(state.friends).filter(function (id) { return g.members.indexOf(id) === -1; });
        if (!candidates.length) addSec.style.display = 'none';
        else {
          addSec.style.display = 'block';
          candidates.forEach(function (id) {
            var isKicked = !!(g.kicked && g.kicked[id]);
            var row = document.createElement('label'); row.className = 'check-item';
            var left = document.createElement('div'); left.className = 'check-item-left';
            var cb = document.createElement('input'); cb.type = 'checkbox'; cb.value = id;
            var sp = document.createElement('span'); sp.textContent = getDisplayName(id) + ' (#' + id + ')';
            left.append(cb, sp); row.appendChild(left);
            if (isKicked && !isHost) { var kTag = document.createElement('span'); kTag.className = 'tag-pill tag-kicked'; kTag.textContent = 'Kicked • Host Request'; row.appendChild(kTag); }
            addList.appendChild(row);
          });
        }
        openModal('groupInfoModal');
      }
      function syncGroupUpdate(g) {
        var pinnedSnap = getPinnedList('group:' + g.id);
        g.members.forEach(function (m) {
          if (m !== state.myId) sendPacket(m, { type: 'group_sync', id: uid(), groupId: g.id, name: g.name, members: g.members, createdBy: g.createdBy, kicked: g.kicked || {}, pinned: pinnedSnap, ts: Date.now() }).catch(function () {});
        });
      }
      function openSettingsModal() {
        applyPlatformMode();
updateNotifUi();
if (window.updateSettingsInstallUi) window.updateSettingsInstallUi();
        document.getElementById('settingsVersionDisplay').textContent = 'v' + APP_VERSION;
        document.getElementById('oldPinInput').value = ''; document.getElementById('newPinInput').value = '';
        document.getElementById('changePinErr').classList.remove('show'); renderSettingsPfpPreview();
        var box = document.getElementById('blockedList'); box.innerHTML = '';
        var ids = Object.keys(state.blocked || {});
        if (!ids.length) { var none = document.createElement('div'); none.className = 'hint'; none.textContent = 'No blocked numbers.'; box.appendChild(none); }
        else {
          ids.forEach(function (id) {
            var row = document.createElement('div'); row.className = 'check-item'; row.style.cursor = 'default';
            var lbl = document.createElement('span'); lbl.textContent = '#' + id;
            var btn = document.createElement('button'); btn.className = 'btn-secondary btn-sm'; btn.textContent = 'Unblock';
            btn.onclick = function () { delete state.blocked[id]; scheduleCloudBackup(); openSettingsModal(); showToast('Unblocked #' + id); };
            row.append(lbl, btn); box.appendChild(row);
          });
        }
        openModal('settingsModal');
      }
      async function changePin() {
        if (!state.myId) return;
        var oldPin = document.getElementById('oldPinInput').value, newPin = document.getElementById('newPinInput').value, err = document.getElementById('changePinErr');
        err.classList.remove('show');
        if (!oldPin) { err.textContent = 'Enter your current PIN.'; err.classList.add('show'); return; }
        var pinErr = validateNewPin(newPin);
        if (pinErr) { err.textContent = pinErr; err.classList.add('show'); return; }
        try {
          if (isFirebaseAuthConfigured() && authSession.refreshToken) {
            var verify = await fbAuthCall('accounts:signInWithPassword', { email: state.myId + '@sixchat.local', password: oldPin, returnSecureToken: true });
            var upd = await fbAuthCall('accounts:update', { idToken: verify.idToken, password: newPin, returnSecureToken: true });
            authSession.idToken = upd.idToken || verify.idToken; authSession.refreshToken = upd.refreshToken || verify.refreshToken;
            authSession.expiresAt = Date.now() + ((parseInt(upd.expiresIn, 10) || 3600) * 1000);
            safeSet(AUTH_KEY, JSON.stringify({ id: state.myId, uid: authSession.uid, refreshToken: authSession.refreshToken }));
          } else {
            var user = await fbRequest('/users/' + state.myId + '.json', 'GET');
            if (!user || !constTimeEqual(user.pinHash, sha256(state.myId + ':' + oldPin))) { err.textContent = 'Current PIN is incorrect.'; err.classList.add('show'); return; }
            var newHash = sha256(state.myId + ':' + newPin);
            await fbRequest('/users/' + state.myId + '.json', 'PATCH', { pinHash: newHash });
            safeSet(AUTH_KEY, JSON.stringify({ id: state.myId, pinHash: newHash }));
          }
          if (myCryptoKeys && myCryptoKeys.raw) { state.e2eeBundle = await wrapCryptoKeys(myCryptoKeys.raw, newPin); scheduleCloudBackup(); }
          saveSessionCache(state.myId);
          document.getElementById('oldPinInput').value = ''; document.getElementById('newPinInput').value = '';
          showToast('PIN updated!');
        } catch (e) { err.textContent = 'Error updating PIN: ' + (e.message || e); err.classList.add('show'); }
      }

      /* ---------------- UI Rendering ---------------- */
      function openChat(chatKey) {
        activeChatKey = chatKey; state.unread[chatKey] = 0; clearPendingMedia(); clearReplyingTo(); scheduleCloudBackup();
        document.getElementById('appRoot').classList.add('chat-open');
        document.getElementById('welcomeScreen').style.display = 'none';
        document.getElementById('activeChatView').style.display = 'flex';
        if (inboxSource && !usePollingFallback) startTypingStream();
        updateMuteComposerState(); renderAll(); scrollToBottom(true);
        if (chatKey !== 'dm:anonymous') document.getElementById('msgInput').focus();
      }
      function closeChatMobile() { document.getElementById('appRoot').classList.remove('chat-open'); }
      function renderAll() { updateDocumentTitle(); renderMyCardAvatar(); renderSidebar(); renderActiveHeader(); renderPinnedBar(); renderMessages(); renderTypingBar(); updateMuteComposerState(); }
      function renderSidebar() {
        var container = document.getElementById('sidebarList'); container.innerHTML = '';
        var incomingIds = Object.keys(state.incomingRequests);
        if (incomingIds.length > 0) {
          var hdr = document.createElement('div'); hdr.className = 'section-header';
          var title = document.createElement('span'); title.textContent = 'Friend Requests';
          var badge = document.createElement('span'); badge.className = 'badge-count'; badge.textContent = String(incomingIds.length);
          hdr.append(title, badge); container.appendChild(hdr);
          incomingIds.forEach(function (id) {
            var card = document.createElement('div'); card.className = 'request-item';
            var top = document.createElement('div'); top.className = 'request-top';
            var left = document.createElement('div');
            var idDiv = document.createElement('div'); idDiv.style.cssText = 'font-weight:700;font-size:14px;'; idDiv.textContent = '#' + id;
            var subDiv = document.createElement('div'); subDiv.style.cssText = 'font-size:11.5px;color:var(--text-muted);'; subDiv.textContent = 'Wants to chat with you';
            left.append(idDiv, subDiv); top.appendChild(left);
            var acts = document.createElement('div'); acts.className = 'request-actions';
            var acc = document.createElement('button'); acc.className = 'btn-accept btn-sm'; acc.textContent = 'Accept'; acc.onclick = function () { acceptRequest(id); };
            var dec = document.createElement('button'); dec.className = 'btn-decline btn-sm'; dec.textContent = 'Decline'; dec.onclick = function () { declineRequest(id); };
            var blk = document.createElement('button'); blk.className = 'btn-secondary btn-sm'; blk.textContent = 'Block'; blk.onclick = function () { blockUser(id); };
            acts.append(acc, dec, blk); card.append(top, acts); container.appendChild(card);
          });
        }
        var outgoingIds = Object.keys(state.outgoingRequests);
        if (outgoingIds.length > 0) {
          var outHdr = document.createElement('div'); outHdr.className = 'section-header'; outHdr.textContent = 'Pending Sent Requests'; container.appendChild(outHdr);
          outgoingIds.forEach(function (id) {
            var req = state.outgoingRequests[id], card = document.createElement('div'); card.className = 'request-item';
            var top = document.createElement('div'); top.className = 'request-top';
            var info = document.createElement('div');
            var lbl = document.createElement('div'); lbl.style.cssText = 'font-weight:600;font-size:13.5px;'; lbl.textContent = req.nickname ? req.nickname + ' (#' + id + ')' : '#' + id;
            var sub = document.createElement('div'); sub.style.cssText = 'font-size:11.5px;color:var(--text-muted);'; sub.textContent = 'Delivered to their inbox • Waiting';
            info.append(lbl, sub);
            var cancel = document.createElement('button'); cancel.className = 'btn-secondary btn-sm'; cancel.textContent = 'Cancel'; cancel.onclick = function () { cancelOutgoingRequest(id); };
            top.append(info, cancel); card.appendChild(top); container.appendChild(card);
          });
        }
        var friendIds = Object.keys(state.friends), hasAnonDm = state.chats['dm:anonymous'] && state.chats['dm:anonymous'].length > 0;
        var dmHdr = document.createElement('div'); dmHdr.className = 'section-header'; dmHdr.textContent = 'Contacts (' + friendIds.length + ')'; container.appendChild(dmHdr);
        if (hasAnonDm) {
          var anonMsgs = state.chats['dm:anonymous'], lastAnon = anonMsgs[anonMsgs.length - 1];
          container.appendChild(buildChatListItem({ key: 'dm:anonymous', title: 'Anonymous', avatarSeed: 'anonymous', avatarText: '?', pfpUrl: null, showStatusDot: false, preview: lastAnon ? lastAnon.text : 'Anonymous group rejoin request', time: lastAnon ? formatTime(lastAnon.ts) : '', unread: state.unread['dm:anonymous'] || 0 }));
        }
        if (!friendIds.length && !hasAnonDm) {
          var emptyDm = document.createElement('div'); emptyDm.className = 'empty-sidebar';
          emptyDm.textContent = 'No contacts yet. Click "+ Add Number" and enter a friend\'s 6-digit number.'; container.appendChild(emptyDm);
        } else {
          friendIds.sort(function (a, b) {
            var arrA = state.chats['dm:' + a] || [], arrB = state.chats['dm:' + b] || [];
            return (arrB.length ? arrB[arrB.length - 1].ts : state.friends[b].addedAt) - (arrA.length ? arrA[arrA.length - 1].ts : state.friends[a].addedAt);
          });
          friendIds.forEach(function (id) {
            var key = 'dm:' + id, name = getDisplayName(id), msgs = state.chats[key] || [], last = msgs[msgs.length - 1];
            var previewText = '#' + id + ' • Tap to chat';
            if (last) {
              if (last.sys) previewText = last.text;
              else {
                var body = (last.video || last.mediaOmitted === 'video') ? (last.text ? '🎥 ' + last.text : '🎥 Video') : ((last.image || last.mediaOmitted === 'image') ? (last.text ? '📷 ' + last.text : '📷 Photo') : last.text);
                previewText = (last.sender === state.myId ? 'You: ' : '') + body;
              }
            }
            container.appendChild(buildChatListItem({ key: key, title: name, avatarSeed: id, avatarText: getInitials(name), pfpUrl: getUserPfp(id), online: isPeerOnline(id), showStatusDot: true, preview: previewText, time: last ? formatTime(last.ts) : '', unread: state.unread[key] || 0 }));
          });
        }
        var groupIds = Object.keys(state.groups);
        var grpHdr = document.createElement('div'); grpHdr.className = 'section-header'; grpHdr.textContent = 'Groups (' + groupIds.length + ')'; container.appendChild(grpHdr);
        if (!groupIds.length) {
          var emptyGrp = document.createElement('div'); emptyGrp.className = 'empty-sidebar';
          emptyGrp.textContent = 'No groups yet. Click "+ New Group" once you have added contacts.'; container.appendChild(emptyGrp);
        } else {
          groupIds.sort(function (a, b) {
            var arrA = state.chats['group:' + a] || [], arrB = state.chats['group:' + b] || [];
            return (arrB.length ? arrB[arrB.length - 1].ts : state.groups[b].ts) - (arrA.length ? arrA[arrA.length - 1].ts : state.groups[a].ts);
          });
          groupIds.forEach(function (gid) {
            var g = state.groups[gid], key = 'group:' + gid, msgs = state.chats[key] || [], last = msgs[msgs.length - 1];
            var preview = g.members.length + ' members';
            if (last) {
              if (last.sys) preview = last.text;
              else {
                var body = (last.video || last.mediaOmitted === 'video') ? (last.text ? '🎥 ' + last.text : '🎥 Video') : ((last.image || last.mediaOmitted === 'image') ? (last.text ? '📷 ' + last.text : '📷 Photo') : last.text);
                preview = getDisplayName(last.sender) + ': ' + body;
              }
            }
            container.appendChild(buildChatListItem({ key: key, title: g.name, avatarSeed: gid, avatarText: getInitials(g.name), pfpUrl: null, showStatusDot: false, preview: preview, time: last ? formatTime(last.ts) : '', unread: state.unread[key] || 0 }));
          });
        }
      }
      function buildChatListItem(opts) {
        var el = document.createElement('div'); el.className = 'chat-item' + (activeChatKey === opts.key ? ' active' : '');
        el.onclick = function () { openChat(opts.key); };
        var av = document.createElement('div'); av.className = 'avatar'; setAvatarContent(av, opts.avatarSeed, opts.title, opts.pfpUrl);
        if (opts.showStatusDot) { var st = document.createElement('span'); st.className = 'avatar-status' + (opts.online ? ' online' : ''); av.appendChild(st); }
        var meta = document.createElement('div'); meta.className = 'chat-meta';
        var r1 = document.createElement('div'); r1.className = 'chat-title-row';
        var nm = document.createElement('div'); nm.className = 'chat-name'; nm.textContent = opts.title;
        var tm = document.createElement('div'); tm.className = 'chat-time'; tm.textContent = opts.time; r1.append(nm, tm);
        var r2 = document.createElement('div'); r2.className = 'chat-preview-row';
        var pv = document.createElement('div'); pv.className = 'chat-preview'; pv.textContent = opts.preview; r2.appendChild(pv);
        if (opts.unread > 0) { var bd = document.createElement('span'); bd.className = 'unread-pill'; bd.textContent = String(opts.unread); r2.appendChild(bd); }
        meta.append(r1, r2); el.append(av, meta); return el;
      }
      function renderActiveHeader() {
        if (!activeChatKey) return;
        var av = document.getElementById('headerAvatar'), title = document.getElementById('headerTitle'), sub = document.getElementById('headerSub'), acts = document.getElementById('headerActions');
        acts.innerHTML = '';
        if (activeChatKey === 'dm:anonymous') {
          setAvatarContent(av, 'anonymous', '?', null); title.textContent = 'Anonymous'; sub.textContent = 'Unfriended group member • Rejoin requests';
          var clrBtn = document.createElement('button'); clrBtn.className = 'btn-secondary btn-sm'; clrBtn.textContent = 'Clear';
          clrBtn.onclick = function () {
            delete state.chats['dm:anonymous']; delete state.unread['dm:anonymous']; activeChatKey = null; closeTypingStream();
            document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex';
            closeChatMobile(); scheduleCloudBackup(); renderAll();
          };
          acts.appendChild(clrBtn);
        } else if (activeChatKey.indexOf('dm:') === 0) {
          var id = activeChatKey.slice(3), name = getDisplayName(id), online = isPeerOnline(id);
          setAvatarContent(av, id, name, getUserPfp(id));
          title.innerHTML = ''; var titleTxt = document.createElement('span'); titleTxt.textContent = name; title.appendChild(titleTxt);
          if (myCryptoKeys && state.peerKeys[id] && state.peerKeys[id].e2eePub) {
            var lockPill = document.createElement('span'); lockPill.className = 'e2ee-pill'; lockPill.textContent = '🔒 E2EE'; lockPill.title = 'Messages encrypted end-to-end'; title.appendChild(lockPill);
          }
          sub.innerHTML = ''; var dot = document.createElement('span'); dot.className = 'dot ' + (online ? 'online' : '');
          var txt = document.createElement('span'); txt.textContent = '#' + id + ' • ' + (online ? 'Online' : 'Offline (delivers to inbox)'); sub.append(dot, txt);
          var voiceBtn = document.createElement('button'); voiceBtn.className = 'btn-secondary btn-sm'; voiceBtn.id = 'voiceCallBtn'; voiceBtn.textContent = '📞'; voiceBtn.title = 'Voice Call (DM Only)'; voiceBtn.onclick = function () { startCall(id, false); };
          var vidCallBtn = document.createElement('button'); vidCallBtn.className = 'btn-secondary btn-sm'; vidCallBtn.id = 'videoCallBtn'; vidCallBtn.textContent = '📹'; vidCallBtn.title = 'Video Call (DM Only)'; vidCallBtn.onclick = function () { startCall(id, true); };
          var nickBtn = document.createElement('button'); nickBtn.className = 'btn-secondary btn-sm'; nickBtn.textContent = 'Nickname'; nickBtn.onclick = function () { openNicknameModal(id); };
          var optBtn = document.createElement('button'); optBtn.className = 'btn-secondary btn-sm'; optBtn.textContent = '⋯'; optBtn.title = 'Contact options'; optBtn.onclick = function () { openContactOptionsModal(id); };
          acts.append(voiceBtn, vidCallBtn, nickBtn, optBtn);
        } else if (activeChatKey.indexOf('group:') === 0) {
          var gid = activeChatKey.slice(6), g = state.groups[gid]; if (!g) return;
          setAvatarContent(av, gid, g.name, null); title.textContent = g.name;
          sub.textContent = g.members.length + ' members: ' + g.members.map(function (m) { return getDisplayName(m); }).join(', ');
          var infoBtn = document.createElement('button'); infoBtn.className = 'btn-secondary btn-sm'; infoBtn.textContent = 'Group Info'; infoBtn.onclick = function () { openGroupInfoModal(gid); };
          acts.appendChild(infoBtn);
        }
      }
      function openLightbox(src) {
        if (!isValidSafeImage(src) && !isSafeHttpsUrl(src)) return;
        document.getElementById('lightboxImg').src = src; document.getElementById('lightboxDownloadBtn').href = src;
        document.getElementById('imageLightbox').classList.add('open');
      }
      function jumpToMessage(msgId) {
        var feed = document.getElementById('messagesFeed'), rows = feed.querySelectorAll('.msg-row'), found = null;
        for (var i = 0; i < rows.length; i++) { if (rows[i].getAttribute('data-msg-id') === msgId) { found = rows[i]; break; } }
        if (!found) return showToast('Original message not found or was deleted.');
        found.scrollIntoView({ behavior: 'smooth', block: 'center' });
        found.classList.add('highlight'); setTimeout(function () { found.classList.remove('highlight'); }, 1500);
      }
      function renderMessages() {
        if (!activeChatKey) return;
        var feed = document.getElementById('messagesFeed'), nearBottom = feed.scrollHeight - feed.scrollTop - feed.clientHeight < 90;
        feed.innerHTML = '';
        var list = state.chats[activeChatKey] || [], isGroup = activeChatKey.indexOf('group:') === 0, allowPin = canPinInChat(activeChatKey);
        list.forEach(function (m) {
          if (m.sys) { var sys = document.createElement('div'); sys.className = 'sys-msg'; sys.textContent = m.text; feed.appendChild(sys); return; }
          var isOut = m.sender === state.myId, row = document.createElement('div');
          row.className = 'msg-row ' + (isOut ? 'out' : 'in'); row.setAttribute('data-msg-id', m.id);
          if (isGroup && !isOut) {
            var senderRow = document.createElement('div'); senderRow.className = 'msg-sender-row';
            var senderAv = document.createElement('div'); senderAv.className = 'msg-sender-av';
            setAvatarContent(senderAv, m.sender, getDisplayName(m.sender), getUserPfp(m.sender));
            var senderLbl = document.createElement('div'); senderLbl.className = 'msg-sender'; senderLbl.textContent = getDisplayName(m.sender);
            senderRow.append(senderAv, senderLbl); row.appendChild(senderRow);
          }
          var bubble = document.createElement('div'), hasImg = isValidSafeImage(m.image), hasVid = isValidSafeVideo(m.video);
          bubble.className = 'bubble' + (hasImg ? ' has-image' : '') + (hasVid ? ' has-video' : '');
          if (m.replyTo) {
            var q = document.createElement('div'); q.className = 'reply-quote';
            var qs = document.createElement('div'); qs.className = 'reply-quote-sender'; qs.textContent = getDisplayName(m.replyTo.sender);
            var qt = document.createElement('div'); qt.className = 'reply-quote-text';
            qt.textContent = m.replyTo.hasVideo ? (m.replyTo.text ? '🎥 ' + m.replyTo.text : '🎥 Video') : (m.replyTo.hasImage ? (m.replyTo.text ? '📷 ' + m.replyTo.text : '📷 Photo') : m.replyTo.text);
            q.append(qs, qt); q.onclick = function () { jumpToMessage(m.replyTo.id); }; bubble.appendChild(q);
          }
          if (hasImg) { var imgEl = document.createElement('img'); imgEl.className = 'msg-image'; imgEl.src = m.image; imgEl.alt = 'Shared photo'; imgEl.onclick = function () { openLightbox(m.image); }; bubble.appendChild(imgEl); }
          if (hasVid) { var vidEl = document.createElement('video'); vidEl.className = 'msg-video'; vidEl.src = m.video; vidEl.controls = true; vidEl.playsInline = true; vidEl.preload = 'metadata'; bubble.appendChild(vidEl); }
          if (m.mediaOmitted && !hasImg && !hasVid) {
            var om = document.createElement('div'); om.className = 'media-omitted-note';
            om.textContent = m.mediaOmitted === 'video' ? '🎥 [Video cached only on original device]' : '📷 [Photo cached only on original device]';
            bubble.appendChild(om);
          }
          if (m.text) { var txtEl = document.createElement('div'); txtEl.className = 'msg-text'; renderMessageTextWithLinks(txtEl, m.text); bubble.appendChild(txtEl); }
          if (m.rejoinReq) {
            if (m.rejoinReq.status === 'pending') {
              var actRow = document.createElement('div'); actRow.className = 'rejoin-card-actions';
              var accBtn = document.createElement('button'); accBtn.className = 'btn-accept btn-sm'; accBtn.textContent = 'Accept to Rejoin'; accBtn.onclick = function () { handleRejoinDecision(m, true); };
              var decBtn = document.createElement('button'); decBtn.className = 'btn-decline btn-sm'; decBtn.textContent = 'Decline'; decBtn.onclick = function () { handleRejoinDecision(m, false); };
              actRow.append(accBtn, decBtn); bubble.appendChild(actRow);
            } else {
              var badge = document.createElement('div'); badge.className = 'rejoin-status-badge ' + m.rejoinReq.status;
              badge.textContent = m.rejoinReq.status === 'accepted' ? '✓ Accepted — Rejoined group' : '✕ Declined';
              bubble.appendChild(badge);
            }
          }
          row.appendChild(bubble);
          var meta = document.createElement('div'); meta.className = 'msg-meta';
          var st = '';
          if (isOut) {
            if (m.status === 'delivered') st = ' • ✓✓';
            else if (m.status === 'sent') st = ' • ✓';
            else if (m.status === 'sending') st = ' • Sending...';
            else if (m.status === 'failed') st = ' • Failed';
          }
          var metaTxt = document.createElement('span'); metaTxt.textContent = formatTime(m.ts) + st; meta.appendChild(metaTxt);
          var pinnedHere = isMessagePinned(activeChatKey, m.id);
          if (pinnedHere) { var pTag = document.createElement('span'); pTag.className = 'msg-pinned-tag'; pTag.textContent = '📌 Pinned'; meta.appendChild(pTag); }
          if (activeChatKey !== 'dm:anonymous' && !m.rejoinReq) {
            var rBtn = document.createElement('button'); rBtn.className = 'msg-action-btn'; rBtn.type = 'button'; rBtn.textContent = '↩ Reply';
            rBtn.onclick = function () { setReplyingTo(m); }; meta.appendChild(rBtn);
            if (allowPin) {
              var pinBtn = document.createElement('button'); pinBtn.className = 'msg-action-btn'; pinBtn.type = 'button';
              pinBtn.textContent = pinnedHere ? '📌 Unpin' : '📌 Pin'; pinBtn.onclick = function () { togglePinMessage(m); }; meta.appendChild(pinBtn);
            }
          }
          row.appendChild(meta); feed.appendChild(row);
        });
        if (nearBottom) scrollToBottom(false);
      }
      function renderTypingBar() {
        var bar = document.getElementById('typingBar');
        if (!activeChatKey || !typingState[activeChatKey]) { bar.textContent = ''; return; }
        var typers = Object.keys(typingState[activeChatKey]).map(function (id) { return getDisplayName(id); });
        bar.textContent = typers.length === 0 ? '' : (typers.length === 1 ? typers[0] + ' is typing...' : typers.join(', ') + ' are typing...');
      }
      function scrollToBottom(force) { var feed = document.getElementById('messagesFeed'); if (force) feed.scrollTop = feed.scrollHeight; else requestAnimationFrame(function () { feed.scrollTop = feed.scrollHeight; }); }
      function openModal(id) { document.getElementById(id).classList.add('open'); }
      function closeModal(id) { document.getElementById(id).classList.remove('open'); }

      /* ---------------- Event Listeners ---------------- */
      function attachListeners() {
        window.addEventListener('resize', applyPlatformMode);
        window.addEventListener('orientationchange', applyPlatformMode);
        if (window.visualViewport) window.visualViewport.addEventListener('resize', syncMobileViewportHeight);

        document.querySelectorAll('[data-close]').forEach(function (btn) { btn.onclick = function () { closeModal(btn.getAttribute('data-close')); }; });
        document.querySelectorAll('.modal-backdrop').forEach(function (bd) {
          if (bd.id === 'authModal') return;
          bd.addEventListener('click', function (e) { if (e.target === bd) { if (bd.id === 'devConsoleModal') closeDevConsole(); else bd.classList.remove('open'); } });
        });

        document.getElementById('promoCloseBtn').onclick = function () { promoDismissed = true; updatePromoBanner(); };
        document.getElementById('promoDismissBtn').onclick = function () { promoDismissed = true; updatePromoBanner(); };

        document.getElementById('callAcceptBtn').onclick = acceptIncomingCall;
        document.getElementById('callDeclineBtn').onclick = declineIncomingCall;
        document.getElementById('callMuteBtn').onclick = toggleCallMute;
        document.getElementById('callCamBtn').onclick = toggleCallCamera;
        document.getElementById('callEndBtn').onclick = function () { endActiveCall(true); };
        document.getElementById('callMinimizeBtn').onclick = function () { callState.minimized = true; updateCallUi(); };
        document.getElementById('callMiniRestoreBtn').onclick = function () { callState.minimized = false; updateCallUi(); };
        document.getElementById('callMiniEndBtn').onclick = function () { endActiveCall(true); };
        document.getElementById('pinnedBarAllBtn').onclick = openPinnedModal;

        document.getElementById('viewerBannerCloseBtn').onclick = openViewerConfirmModal;
        document.getElementById('viewerBannerTutorialBtn').onclick = function () { openViewerTutorial(1); };
        document.getElementById('viewerConfirmCloseX').onclick = function () { closeModal('viewerConfirmModal'); };
        document.getElementById('viewerConfirmDismissBtn').onclick = function () { viewerBannerDismissed = true; closeModal('viewerConfirmModal'); updateViewerBanner(); };
        document.getElementById('viewerConfirmNextBtn').onclick = function () { closeModal('viewerConfirmModal'); openViewerTutorial(1); };
        document.getElementById('tutorialCloseX').onclick = function () { closeModal('viewerTutorialModal'); };
        document.getElementById('tutorialCloseBtn').onclick = function () { closeModal('viewerTutorialModal'); };
        document.getElementById('tutorialBackBtn').onclick = function () { if (tutorialCurrentStep > 1) { tutorialCurrentStep--; renderTutorialStep(); } };
        document.getElementById('tutorialNextBtn').onclick = function () { if (tutorialCurrentStep < TUTORIAL_STEPS.length) { tutorialCurrentStep++; renderTutorialStep(); } else closeModal('viewerTutorialModal'); };
        document.getElementById('copyCodeBeautifyBtn').onclick = function () { copyToClipboard('https://codebeautify.org/htmlviewer#', 'CodeBeautify link copied!'); };
        document.getElementById('openTutorialFromSettingsBtn').onclick = function () { closeModal('settingsModal'); openViewerTutorial(1); };

        document.getElementById('brandLogo').addEventListener('click', function () {
          if (state.myId !== DEV_PROFILE_ID || isAppLocked) { devLogoClicks = 0; return; }
          devLogoClicks++; clearTimeout(devLogoClickTimer);
          devLogoClickTimer = setTimeout(function () { devLogoClicks = 0; }, 2500);
          if (devLogoClicks >= 6) { devLogoClicks = 0; clearTimeout(devLogoClickTimer); openDevConsole(); }
        });
        document.getElementById('devPinUnlockBtn').onclick = unlockDevConsole;
        document.getElementById('devPinInput').addEventListener('keydown', function (e) { if (e.key === 'Enter') unlockDevConsole(); });
        document.getElementById('devCloseXBtn').onclick = closeDevConsole;
        document.getElementById('devCloseBtn').onclick = closeDevConsole;
        document.getElementById('devRefreshBtn').onclick = loadDevConsoleData;
        document.getElementById('devSearchInput').addEventListener('input', renderDevConsole);
        document.getElementById('devSortSelect').addEventListener('change', renderDevConsole);
        document.getElementById('devDmBackBtn').onclick = closeDevDmView;
        document.getElementById('devDmRefreshBtn').onclick = loadDevConsoleData;
        document.getElementById('devDmSearchInput').addEventListener('input', function () { renderDevDmView(false); });

        document.getElementById('recheckUpdateBtn').onclick = function () { checkAppVersion(true); };
        document.getElementById('copyUpdateUrlBtn').onclick = function () { var v = document.getElementById('updateUrlInput').value; if (v) copyToClipboard(v, 'Download link copied!'); };
        document.getElementById('softUpdateNotesBtn').onclick = function () {
          if (!latestUpdateConfig) return;
          var latestClean = String(latestUpdateConfig.latestVersion || latestUpdateConfig.minVersion || '').replace(/^v/i, '');
          var notes = latestUpdateConfig.releaseNotes || latestUpdateConfig.message || 'No release notes provided.';
          document.getElementById('whatsNewTitle').textContent = latestClean ? "What's New in v" + latestClean : "What's New";
          document.getElementById('whatsNewSub').textContent = 'You are currently on v' + APP_VERSION + '.';
          document.getElementById('whatsNewBody').textContent = String(notes);
          var wLink = document.getElementById('whatsNewLinkBtn');
          if (isSafeHttpsUrl(latestUpdateConfig.downloadUrl, TRUSTED_UPDATE_HOSTS)) { wLink.href = latestUpdateConfig.downloadUrl.trim(); wLink.style.display = 'inline-flex'; }
          else { wLink.removeAttribute('href'); wLink.style.display = 'none'; }
          openModal('whatsNewModal');
        };
        document.getElementById('dismissSoftUpdateBtn').onclick = function () { softUpdateDismissed = true; document.getElementById('softUpdateBanner').classList.remove('show'); };
        document.getElementById('lightboxCloseBtn').onclick = function () { document.getElementById('imageLightbox').classList.remove('open'); };
        document.getElementById('imageLightbox').addEventListener('click', function (e) { if (e.target.id === 'imageLightbox') e.target.classList.remove('open'); });

        document.getElementById('tabCreateBtn').onclick = function () { showAuthPane('create'); };
        document.getElementById('tabLoginBtn').onclick = function () { showAuthPane('login'); };
        document.getElementById('rerollIdBtn').onclick = function () { candidateId = generateSixDigits(); document.getElementById('newIdPreview').textContent = candidateId; };
        document.getElementById('createAccountBtn').onclick = createAccount;
        document.getElementById('loginAccountBtn').onclick = loginAccount;
        document.getElementById('migrateCancelBtn').onclick = function () { pendingMigration = null; showAuthPane('login'); };
        document.getElementById('migrateConfirmBtn').onclick = async function () {
          if (!pendingMigration) return;
          var np = document.getElementById('migrateNewPinInput').value, err = document.getElementById('migrateErr'); err.classList.remove('show');
          var pinErr = validateNewPin(np); if (pinErr) { err.textContent = pinErr; err.classList.add('show'); return; }
          var btn = document.getElementById('migrateConfirmBtn'); btn.disabled = true; btn.textContent = 'Upgrading...';
          try { await completeLegacyMigration(pendingMigration.id, np, pendingMigration.user); pendingMigration = null; }
          catch (e) { err.textContent = 'Upgrade failed: ' + (e.message || e); err.classList.add('show'); }
          finally { btn.disabled = false; btn.textContent = 'Upgrade & Sign In'; }
        };
        document.getElementById('loginIdInput').addEventListener('input', function (e) { e.target.value = e.target.value.replace(/\D/g, '').slice(0, 6); });
        document.getElementById('loginPinInput').addEventListener('keydown', function (e) { if (e.key === 'Enter') loginAccount(); });
        document.getElementById('createPinInput').addEventListener('keydown', function (e) { if (e.key === 'Enter') createAccount(); });
        document.getElementById('logoutBtn').onclick = logoutSession;

        updateSoundIcon();
document.getElementById('notifToggleBtn').onclick = function () { registerFcmForCurrentUser(true); };
        document.getElementById('settingsNotifBtn').onclick = function () { registerFcmForCurrentUser(true); };
        updateNotifUi();
        document.getElementById('soundToggleBtn').onclick = function () {
          soundEnabled = !soundEnabled; safeSet(SOUND_KEY, soundEnabled ? '1' : '0'); updateSoundIcon();
          if (soundEnabled) playChime(); showToast(soundEnabled ? 'Sounds enabled' : 'Sounds muted');
        };
        document.getElementById('settingsBtn').onclick = openSettingsModal;
        document.getElementById('myCardAvatarBtn').onclick = function () { if (state.myId) openSettingsModal(); };
        document.getElementById('uploadPfpBtn').onclick = function () { document.getElementById('pfpFileInput').click(); };
        document.getElementById('pfpFileInput').addEventListener('change', async function (e) {
          var file = e.target.files && e.target.files[0]; e.target.value = ''; if (!file) return;
          try { await updateMyPfp(await compressPfpFile(file)); } catch (err) { showToast(err.message || 'Could not upload profile picture'); }
        });
        document.getElementById('removePfpBtn').onclick = function () { if (state.myPfp) updateMyPfp(null); };
        document.getElementById('manualCheckUpdateBtn').onclick = function () { softUpdateDismissed = false; checkAppVersion(true); };
        document.getElementById('saveNewPinBtn').onclick = changePin;
        document.getElementById('netStatusBtn').onclick = function () { if (state.myId && !isAppLocked) { pollOnce(); refreshPresence(true); showToast('Synced'); } };
        document.getElementById('copyMyIdBtn').onclick = function () { if (state.myId) copyToClipboard(state.myId, 'Copied: ' + state.myId); };

        document.getElementById('openAddModalBtn').onclick = function () {
          document.getElementById('addNumberInput').value = ''; document.getElementById('addNicknameInput').value = '';
          document.getElementById('addError').classList.remove('show'); openModal('addModal'); document.getElementById('addNumberInput').focus();
        };
        document.getElementById('addNumberInput').addEventListener('input', function (e) { e.target.value = e.target.value.replace(/\D/g, '').slice(0, 6); });
        document.getElementById('sendRequestBtn').onclick = sendFriendRequest;
        document.getElementById('addNumberInput').addEventListener('keydown', function (e) { if (e.key === 'Enter') sendFriendRequest(); });

        document.getElementById('saveNicknameBtn').onclick = saveNickname;
        document.getElementById('nicknameInput').addEventListener('keydown', function (e) { if (e.key === 'Enter') saveNickname(); });
        document.getElementById('contactOptNickBtn').onclick = function () { closeModal('contactOptionsModal'); if (contactOptTargetId) openNicknameModal(contactOptTargetId); };
        document.getElementById('contactOptClearBtn').onclick = function () {
          if (!contactOptTargetId) return;
          state.chats['dm:' + contactOptTargetId] = []; delete state.pinned['dm:' + contactOptTargetId];
          scheduleCloudBackup(); closeModal('contactOptionsModal'); renderAll(); showToast('Chat cleared');
        };
        document.getElementById('contactOptRemoveBtn').onclick = function () { if (contactOptTargetId) { closeModal('contactOptionsModal'); removeContact(contactOptTargetId); } };
        document.getElementById('contactOptBlockBtn').onclick = function () { if (contactOptTargetId) { closeModal('contactOptionsModal'); blockUser(contactOptTargetId); } };

        document.getElementById('openGroupModalBtn').onclick = openCreateGroupModal;
        document.getElementById('createGroupBtn').onclick = createGroup;
        document.getElementById('saveGroupNameBtn').onclick = function () {
          if (!activeChatKey || activeChatKey.indexOf('group:') !== 0) return;
          var gid = activeChatKey.slice(6), g = state.groups[gid], newName = document.getElementById('editGroupNameInput').value.trim();
          if (!g || !newName) return;
          g.name = newName; syncGroupUpdate(g); scheduleCloudBackup(); document.getElementById('groupInfoTitle').textContent = newName; renderAll(); showToast('Group renamed');
        };
        document.getElementById('addSelectedToGroupBtn').onclick = function () {
          if (!activeChatKey || activeChatKey.indexOf('group:') !== 0) return;
          var gid = activeChatKey.slice(6), g = state.groups[gid]; if (!g) return;
          var picked = Array.from(document.querySelectorAll('#groupAddMembersList input:checked')).map(function (i) { return i.value; });
          if (!picked.length) return;
          var isHost = g.createdBy === state.myId, normalAdd = [], needsApproval = [];
          picked.forEach(function (id) { if (!isHost && g.kicked && g.kicked[id]) needsApproval.push(id); else normalAdd.push(id); });
          if (normalAdd.length > 0) {
            if (isHost && g.kicked) normalAdd.forEach(function (id) { delete g.kicked[id]; });
            g.members = Array.from(new Set(g.members.concat(normalAdd)));
            addChatMessage('group:' + gid, { id: 'sys_' + uid(), sys: true, text: 'Added ' + normalAdd.map(function (id) { return getDisplayName(id); }).join(', ') + ' to the group.', ts: Date.now() });
            syncGroupUpdate(g);
          }
          if (needsApproval.length > 0) {
            needsApproval.forEach(function (id) { sendPacket(g.createdBy, { type: 'group_rejoin_request', id: uid(), groupId: gid, groupName: g.name, targetId: id, ts: Date.now() }).catch(function () {}); });
            showToast('Sent rejoin request to the group host in DMs for ' + needsApproval.map(function (id) { return getDisplayName(id); }).join(', '));
          }
          scheduleCloudBackup(); openGroupInfoModal(gid); renderAll();
        };
        document.getElementById('clearGroupChatBtn').onclick = function () {
          if (!activeChatKey || activeChatKey.indexOf('group:') !== 0) return;
          state.chats[activeChatKey] = []; delete state.pinned[activeChatKey];
          scheduleCloudBackup(); closeModal('groupInfoModal'); renderAll(); showToast('Group chat cleared');
        };
        document.getElementById('leaveGroupBtn').onclick = function () {
          if (!activeChatKey || activeChatKey.indexOf('group:') !== 0) return;
          var gid = activeChatKey.slice(6), g = state.groups[gid]; if (!g) return;
          g.members.forEach(function (m) { if (m !== state.myId) sendPacket(m, { type: 'group_leave', id: uid(), groupId: gid, ts: Date.now() }).catch(function () {}); });
          delete state.groups[gid]; delete state.chats['group:' + gid]; delete state.pinned['group:' + gid]; delete state.unread['group:' + gid];
          activeChatKey = null; closeTypingStream(); scheduleCloudBackup(); closeModal('groupInfoModal');
          document.getElementById('activeChatView').style.display = 'none'; document.getElementById('welcomeScreen').style.display = 'flex';
          closeChatMobile(); renderAll();
        };

        document.getElementById('mobileBackBtn').onclick = closeChatMobile;
        document.getElementById('sendBtn').onclick = sendMessage;
        document.getElementById('clearPendingMediaBtn').onclick = clearPendingMedia;
        document.getElementById('clearReplyBtn').onclick = clearReplyingTo;
        document.getElementById('imageAttachBtn').onclick = function () { document.getElementById('imageFileInput').click(); };
        document.getElementById('videoAttachBtn').onclick = function () { document.getElementById('videoFileInput').click(); };
        document.getElementById('imageFileInput').addEventListener('change', function (e) { var file = e.target.files && e.target.files[0]; if (file) handleAttachedImage(file); });
        document.getElementById('videoFileInput').addEventListener('change', function (e) { var file = e.target.files && e.target.files[0]; if (file) handleAttachedVideo(file); });

        var msgInput = document.getElementById('msgInput');
        msgInput.addEventListener('keydown', function (e) { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendMessage(); } });
        msgInput.addEventListener('paste', function (e) {
          var items = e.clipboardData && e.clipboardData.items; if (!items) return;
          for (var i = 0; i < items.length; i++) {
            if (items[i].type && items[i].type.indexOf('image/') === 0) { var file = items[i].getAsFile(); if (file) { e.preventDefault(); handleAttachedImage(file); break; } }
            else if (items[i].type && items[i].type.indexOf('video/') === 0) { var vFile = items[i].getAsFile(); if (vFile) { e.preventDefault(); handleAttachedVideo(vFile); break; } }
          }
        });
        msgInput.addEventListener('input', function () {
          if (msgInput.value.length > MAX_MSG_LEN) msgInput.value = msgInput.value.slice(0, MAX_MSG_LEN);
          updateCharCount(); msgInput.style.height = 'auto'; msgInput.style.height = Math.min(msgInput.scrollHeight, 120) + 'px';
          var now = Date.now();
          if (now - lastTypingSent > 1800) { lastTypingSent = now; sendTypingSignal(true); }
          clearTimeout(myTypingTimer); myTypingTimer = setTimeout(function () { sendTypingSignal(false); }, 2400);
        });

        var activeView = document.getElementById('activeChatView'), dragOverlay = document.getElementById('dragOverlay');
        activeView.addEventListener('dragover', function (e) { if (activeChatKey === 'dm:anonymous') return; e.preventDefault(); dragOverlay.classList.add('show'); });
        activeView.addEventListener('dragleave', function (e) { if (!activeView.contains(e.relatedTarget)) dragOverlay.classList.remove('show'); });
        activeView.addEventListener('drop', function (e) {
          e.preventDefault(); dragOverlay.classList.remove('show');
          if (activeChatKey === 'dm:anonymous') return;
          var file = e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0]; if (!file || !file.type) return;
          if (file.type.indexOf('image/') === 0) handleAttachedImage(file);
          else if (file.type.indexOf('video/') === 0) handleAttachedVideo(file);
        });

        var emojiPopover = document.getElementById('emojiPopover');
        EMOJIS.forEach(function (em) {
          var b = document.createElement('button'); b.type = 'button'; b.textContent = em;
          b.onclick = function () { if (msgInput.value.length + em.length <= MAX_MSG_LEN) { msgInput.value += em; updateCharCount(); } emojiPopover.classList.remove('open'); msgInput.focus(); };
          emojiPopover.appendChild(b);
        });
        document.getElementById('emojiToggleBtn').onclick = function (e) { e.stopPropagation(); emojiPopover.classList.toggle('open'); };
        document.addEventListener('click', function (e) { if (!emojiPopover.contains(e.target)) emojiPopover.classList.remove('open'); });
        document.addEventListener('visibilitychange', function () {
          if (document.hidden) {
            closeTypingStream();
          } else {
            clearAwayTitle();
            if (!isAppLocked) {
              if ((Date.now() - lastVersionCheckAt) > 300000) checkAppVersion(false);
              if (state.myId) {
                if (inboxSource && !usePollingFallback) startTypingStream();
                else pollOnce();
                refreshPresence(false);
              }
            }
          }
        });
        window.addEventListener('focus', function () { if (!document.hidden) clearAwayTitle(); });
        window.addEventListener('beforeunload', function () {
          stopStreams();
          if (callState.status !== 'idle' && callState.peerId && callState.callId) sendCallSignal(callState.peerId, 'call_end', { callId: callState.callId }).catch(function () {});
        });
      }

      /* ---------------- Boot ---------------- */
      async function boot() {
        try {
          applyPlatformMode();
          attachListeners();
          updateViewerBanner();
          updatePromoBanner();
          renderMyCardAvatar();
          if (await checkAppVersion(false)) return;

          var sessRaw = sessGet(SESSION_KEY), sessObj = null;
          try { if (sessRaw) sessObj = JSON.parse(sessRaw); } catch (e) {}
          var authRaw = safeGet(AUTH_KEY);
          if (authRaw) {
            try {
              var auth = JSON.parse(authRaw);
              if (isFirebaseAuthConfigured() && auth && isValidSixDigit(auth.id) && auth.refreshToken) {
                setNetStatus('connecting', 'Signing in...');
                authSession = { uid: auth.uid || null, idToken: (sessObj && sessObj.id === auth.id) ? sessObj.idToken : null, refreshToken: auth.refreshToken, expiresAt: (sessObj && sessObj.id === auth.id) ? (sessObj.expiresAt || 0) : 0 };
                await refreshIdTokenIfNeeded(false);
var savedJwks = null;
                try { var savedJwksRaw = safeGet(SESSION_KEY + '_' + auth.id); if (savedJwksRaw) savedJwks = JSON.parse(savedJwksRaw); } catch (e) {}
                var keySource = (sessObj && sessObj.id === auth.id && sessObj.rawJwks) ? sessObj.rawJwks : savedJwks;
                var restoredKeys = keySource ? await importRawJwks(keySource) : null;
                var merged = await fetchSmartProfile(auth.id);
                var userObj = await fbRequest('/users/' + auth.id + '.json', 'GET').catch(function () { return null; });
                if (!merged.myPfp && userObj && isValidPfp(userObj.pfp)) merged.myPfp = userObj.pfp;
                if (merged.e2eeBundle && !restoredKeys) {
                  document.getElementById('loginIdInput').value = auth.id; showAuthPane('login'); setNetStatus('connecting', 'Unlock keys'); showAuthModal(); return;
                }
                await fbRequest('/users/' + auth.id + '.json', 'PATCH', { lastSeen: Date.now(), appVersion: APP_VERSION }).catch(function () {});
                await enterSession(auth.id, null, merged, restoredKeys);
                return;
              } else if (!isFirebaseAuthConfigured() && auth && isValidSixDigit(auth.id) && auth.pinHash) {
                setNetStatus('connecting', 'Signing in...');
                var user = await fbRequest('/users/' + auth.id + '.json', 'GET');
                if (user && constTimeEqual(user.pinHash, auth.pinHash)) {
                  var mg = await fetchSmartProfile(auth.id);
                  if (!mg.myPfp && isValidPfp(user.pfp)) mg.myPfp = user.pfp;
                  var rKeys = (sessObj && sessObj.id === auth.id && sessObj.rawJwks) ? await importRawJwks(sessObj.rawJwks) : null;
                  if (mg.e2eeBundle && !rKeys) {
                    document.getElementById('loginIdInput').value = auth.id; showAuthPane('login'); setNetStatus('connecting', 'Unlock keys'); showAuthModal(); return;
                  }
                  await fbRequest('/users/' + auth.id + '.json', 'PATCH', { lastSeen: Date.now(), appVersion: APP_VERSION }).catch(function () {});
                  await enterSession(auth.id, auth.pinHash, mg, rKeys);
                  return;
                }
              }
            } catch (e) {}
          }
          setNetStatus('connecting', 'Sign in');
          showAuthModal();
        } catch (err) {
          showFatalError(err && err.message ? err.message : String(err));
        }
      }
      boot();
    })();
  </script>

  <!-- One-Tap PWA Install Banner -->
  <div id="pwaInstallBanner" style="display:none; position:fixed; bottom:calc(16px + env(safe-area-inset-bottom)); left:50%; transform:translateX(-50%); z-index:80; width:calc(100% - 28px); max-width:420px; background:#251226; border:1px solid #b8296f; border-radius:14px; padding:12px 14px; box-shadow:0 12px 32px rgba(0,0,0,0.65); color:#fbf1f8; font-family:inherit; align-items:center; justify-content:space-between; gap:10px;">
    <div style="min-width:0; flex:1;">
      <div style="font-weight:700; font-size:14px; margin-bottom:2px;">📲 Get the EthanChat App</div>
      <div id="pwaInstallSub" style="font-size:12px; color:#be98b3; line-height:1.35;">Install on your home screen for full-screen chat.</div>
    </div>
    <div style="display:flex; align-items:center; gap:6px; flex-shrink:0;">
      <button id="pwaInstallBtn" type="button" style="display:none; background:#b8296f; color:#fff; border:none; border-radius:8px; padding:8px 12px; font-size:13px; font-weight:700; cursor:pointer;">Install</button>
      <button id="pwaInstallClose" type="button" style="background:none; border:none; color:#be98b3; font-size:18px; padding:4px 6px; cursor:pointer;">×</button>
    </div>
  </div>
  <script>
    (function () {
var banner = document.getElementById('pwaInstallBanner');
   var sub = document.getElementById('pwaInstallSub');
   var btn = document.getElementById('pwaInstallBtn');
   var closeBtn = document.getElementById('pwaInstallClose');

   var sStatus = document.getElementById('settingsInstallStatus');
   var sHint = document.getElementById('settingsInstallHint');
   var sBtn = document.getElementById('settingsInstallBtn');

   var deferredPrompt = null;
   var ua = navigator.userAgent || '';
   var isIos = /iPhone|iPad|iPod/i.test(ua);
   var isInAppIos = /CriOS|FxiOS|EdgiOS|Snapchat|Instagram|FBAN|FBAV|Discord|TikTok/i.test(ua);
   var isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(ua) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);

   function checkStandalone() {
     return (window.matchMedia && window.matchMedia('(display-mode: standalone)').matches) || window.navigator.standalone === true;
   }

   window.updateSettingsInstallUi = function () {
     if (!sStatus || !sHint || !sBtn) return;

     if (checkStandalone()) {
       sStatus.textContent = 'Installed';
       sHint.textContent = 'EthanChat is already running as an installed app.';
       sBtn.style.display = 'none';
       return;
     }

     sBtn.style.display = 'inline-flex';

     if (deferredPrompt) {
       sStatus.textContent = 'Ready to Install';
       sHint.textContent = isMobile
         ? 'Tap Install App to add EthanChat to your home screen.'
         : 'Click Install App to add EthanChat to your desktop/apps.';
       sBtn.textContent = 'Install App';
       sBtn.disabled = false;
     } else if (isIos) {
       sStatus.textContent = 'Add to Home Screen';
       sHint.textContent = isInAppIos
         ? 'Open this page in Safari first, then tap Share → Add to Home Screen.'
         : 'Tap the Share button at the bottom of Safari, then "Add to Home Screen".';
       sBtn.textContent = 'How to Install';
       sBtn.disabled = false;
     } else {
       sStatus.textContent = 'Browser Menu Install';
       sHint.textContent = isMobile
         ? 'Open your browser menu (⋮) and tap "Install app" or "Add to Home screen".'
         : 'Click the install icon in your address bar or open browser menu → Install / Add to Dock.';
       sBtn.textContent = 'Install App';
       sBtn.disabled = false;
     }
   };

   async function runInstallPrompt() {
     if (deferredPrompt) {
       deferredPrompt.prompt();
       await deferredPrompt.userChoice;
       deferredPrompt = null;
       if (banner) banner.style.display = 'none';
       window.updateSettingsInstallUi();
       return;
     }

     if (isIos) {
       alert(isInAppIos
         ? 'To install on iPhone/iPad:\n1. Open this link in Safari.\n2. Tap the Share button.\n3. Tap "Add to Home Screen".'
         : 'To install on iPhone/iPad:\n1. Tap the Share button at the bottom of Safari.\n2. Scroll down and tap "Add to Home Screen".');
     } else if (window.location.protocol === 'file:') {
       alert('One-tap install requires EthanChat to be opened from its HTTPS web link (not a local file://).');
     } else {
       alert(isMobile
         ? 'To add to Home Screen:\nOpen your browser menu (⋮) and tap "Install app" or "Add to Home screen".'
         : 'To install on Desktop:\nClick the Install icon on the right side of your address bar, or open your browser menu (⋮ / Share) and choose "Install EthanChat" / "Add to Dock".');
     }
   }

   if (sBtn) sBtn.onclick = runInstallPrompt;
   if (btn) btn.onclick = runInstallPrompt;
   if (closeBtn) closeBtn.onclick = function () { banner.style.display = 'none'; };

   window.addEventListener('beforeinstallprompt', function (e) {
     e.preventDefault();
     deferredPrompt = e;
     if (!checkStandalone() && banner && sub && btn) {
       sub.textContent = 'Tap Install to add EthanChat to your device.';
       btn.style.display = 'inline-block';
       banner.style.display = 'flex';
     }
     window.updateSettingsInstallUi();
   });

   window.addEventListener('appinstalled', function () {
     deferredPrompt = null;
     if (banner) banner.style.display = 'none';
     window.updateSettingsInstallUi();
   });

   if (!checkStandalone() && isIos && banner && sub) {
     sub.textContent = isInAppIos
       ? 'Open this link in Safari first, then tap Share → Add to Home Screen.'
       : 'Tap the Share button at the bottom, then "Add to Home Screen".';
     banner.style.display = 'flex';
   }

   window.updateSettingsInstallUi();
 })();
  </script>
  <script>
    if ('serviceWorker' in navigator) {
      window.addEventListener('load', function () {
        navigator.serviceWorker.register('./sw.js').catch(function () {});
      });
    }
  </script>
</body>
</html>
