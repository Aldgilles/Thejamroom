<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Thejamroom — Open Klank-Box</title>
  <style>
    :root {
      --bg: #0f1115;
      --card: #181c24;
      --text: #eef2f7;
      --muted: #9aa6b8;
      --accent: #e07a67;
      --ok: #38b27c;
      --border: #2a3140;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
    }
    .wrap { max-width: 720px; margin: 0 auto; display: grid; gap: 12px; }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
    }
    h1 { margin: 0 0 4px; font-size: 1.25rem; }
    p { margin: 0; color: var(--muted); font-size: 0.92rem; line-height: 1.45; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
    button, input {
      border-radius: 10px;
      border: 1px solid var(--border);
      padding: 10px 14px;
      font-size: 0.95rem;
      color: var(--text);
      background: #232936;
    }
    button.primary { background: var(--accent); color: #111; border: none; font-weight: 600; }
    .status {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 10px;
      background: #12161d;
      font-size: 0.88rem;
      color: var(--muted);
    }
    .ok { color: var(--ok); }
    .seats { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 10px; margin-top: 10px; }
    .seat { padding: 12px; border-radius: 10px; border: 1px solid var(--border); background: #13171f; }
    .chords { display: flex; gap: 8px; margin-top: 10px; }
    .chords span { padding: 6px 12px; border-radius: 999px; background: #232936; font-weight: 600; }
    .chords span.active { background: var(--accent); color: #111; }
  </style>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>Box 1 · Open Klank-Box</h1>
      <p>Tegelijk jammen op één anker · 2 stoelen + wachtbank · Eigen mic-monitor uit (0 ms direct geluid)</p>
      <div class="row">
        <button id="startBtn" class="primary">Start Klank-Box</button>
        <button id="micBtn">Mic aan/uit</button>
        <button id="checkBtn">Check koppeling</button>
      </div>
      <div class="chords" id="chords">
        <span data-c="A7" class="active">A7</span>
        <span data-c="D7">D7</span>
        <span data-c="E7">E7</span>
      </div>
      <div class="status" id="status">Wacht op start. Gebruik een bedrade koptelefoon of oortje.</div>
    </div>

    <div class="card">
      <strong>Stoelen &amp; Wachtbank</strong>
      <div class="seats">
        <div class="seat"><strong>Stoel 1 (Jij)</strong><div id="s1">Lokaal · 0 ms</div></div>
        <div class="seat"><strong>Stoel 2 (Echo)</strong><div id="s2">Niet gekoppeld</div></div>
        <div class="seat"><strong>Wachtbank</strong><div id="bench">Open voor luisteraars</div></div>
      </div>
      <div class="row">
        <button id="hostBtn">Host kamer</button>
        <input id="peerInput" placeholder="Kamer-ID van Stoel 2" />
        <button id="joinBtn">Verbind met Stoel 2</button>
      </div>
      <audio id="remoteAudio" autoplay playsinline></audio>
    </div>
  </div>

  <script>
    const statusEl = document.getElementById("status");
    const s2El = document.getElementById("s2");
    const remoteAudio = document.getElementById("remoteAudio");

    let ctx, timer, step = 0, localStream, micEnabled = true, peer, activeCall;
    const order = ["A7", "A7", "D7", "A7", "E7", "D7", "A7", "E7"];
    const freqs = { A7: [110, 138.59, 196], D7: [146.83, 185, 261.63], E7: [164.81, 207.65, 293.66] };

    function setStatus(msg, ok = false) {
      statusEl.textContent = msg;
      statusEl.className = ok ? "status ok" : "status";
    }

    function playAnchor() {
      if (!ctx) return;
      const chord = order[step % order.length];
      document.querySelectorAll("#chords span").forEach(el => {
        el.classList.toggle("active", el.dataset.c === chord);
      });
      const now = ctx.currentTime;
      freqs[chord].forEach((f, i) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = i === 0 ? "triangle" : "sine";
        osc.frequency.setValueAtTime(f, now);
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.exponentialRampToValueAtTime(i === 0 ? 0.08 : 0.03, now + 0.02);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.65);
        osc.connect(gain).connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.7);
      });
      step++;
    }

    async function enableMic() {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        setStatus("Microfoon-API niet beschikbaar (gebruik HTTPS).");
        return null;
      }
      if (localStream) return localStream;
      try {
        localStream = await navigator.mediaDevices.getUserMedia({
          audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: false }
        });
        setStatus("Microfoon actief (lokale monitoring staat uit voor 0 ms).", true);
        return localStream;
      } catch (err) {
        setStatus("Mic-fallback: geen microfoon-toestemming (" + err.name + "). Anker werkt nog wel.");
        return null;
      }
    }

    document.getElementById("startBtn").onclick = async () => {
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      ctx = ctx || new AudioCtx();
      if (ctx.state === "suspended") await ctx.resume();
      clearInterval(timer);
      step = 0;
      playAnchor();
      timer = setInterval(playAnchor, 750);
      await enableMic();
    };

    document.getElementById("micBtn").onclick = async () => {
      const stream = await enableMic();
      if (!stream) return;
      micEnabled = !micEnabled;
      stream.getAudioTracks().forEach(t => (t.enabled = micEnabled));
      setStatus(micEnabled ? "Microfoon aan (naar Stoel 2)." : "Microfoon gedempt.");
    };

    document.getElementById("checkBtn").onclick = () => {
      const secure = window.isSecureContext;
      setStatus(
        secure
          ? "Veilige HTTPS-context OK · PeerJS: " + (peer && peer.open ? "verbonden" : "nog niet gestart")
          : "Waarschuwing: geen veilige HTTPS-context.",
        secure
      );
    };

    function bindPeerEvents(p) {
      p.on("open", id => {
        s2El.textContent = "Kamer: " + id;
        setStatus("Kamer-ID klaar: " + id, true);
      });
      p.on("call", async call => {
        const stream = await enableMic();
        activeCall = call;
        call.answer(stream || undefined);
        call.on("stream", remoteStream => {
          remoteAudio.srcObject = remoteStream;
          s2El.textContent = "Verbonden (echo-laag)";
        });
      });
      p.on("error", err => setStatus("PeerJS-melding: " + err.type));
    }

    document.getElementById("hostBtn").onclick = async () => {
      await enableMic();
      if (peer) peer.destroy();
      peer = new Peer();
      bindPeerEvents(peer);
    };

    document.getElementById("joinBtn").onclick = async () => {
      const targetId = document.getElementById("peerInput").value.trim();
      if (!targetId) return setStatus("Vul eerst een Kamer-ID in.");
      const stream = await enableMic();
      if (peer) peer.destroy();
      peer = new Peer();
      bindPeerEvents(peer);
      peer.on("open", () => {
        const call = peer.call(targetId, stream || undefined);
        activeCall = call;
        call.on("stream", remoteStream => {
          remoteAudio.srcObject = remoteStream;
          s2El.textContent = "Verbonden (echo-laag)";
          setStatus("Gekoppeld met Stoel 2.", true);
        });
      });
    };
  </script>
</body>
</html>
