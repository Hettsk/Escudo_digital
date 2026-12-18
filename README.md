<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Escáner de huella visible · Escudo Digital</title>
  <style>
    :root {
      --navy: #1c324b;
      --burnt: #b7561b;
      --cream: #efe6d6;
      --sand: #d4a373;
      --white: #ffffff;
      --ink: #1c324b;
      --muted: #536478;
      --ok: #1f6f54;
      --shadow: 0 10px 24px rgba(28, 50, 75, 0.12);
      --radius: 14px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background:
        radial-gradient(rgba(212, 163, 115, 0.35) 1.25px, transparent 1.25px),
        var(--cream);
      background-size: 22px 22px;
      color: var(--ink);
      min-height: 100vh;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      background: var(--navy);
      color: var(--cream);
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.16);
    }

    .brand { display: flex; align-items: center; gap: 10px; font-weight: 700; }
    .brand-badge { background: var(--burnt); color: var(--white); padding: 6px 10px; border-radius: 8px; font-size: 0.85rem; }

    .meter-box {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(212, 163, 115, 0.45);
      border-radius: 10px;
      padding: 8px 12px;
      min-width: 250px;
    }

    .meter-label { display: flex; justify-content: space-between; gap: 10px; font-size: 0.82rem; margin-bottom: 5px; }
    .risk-meter { display: none; color: #ffd4b8; }
    .risk-meter.show { display: inline; }

    .bar { height: 9px; border-radius: 999px; background: rgba(239, 230, 214, 0.25); overflow: hidden; }
    .bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--sand), var(--burnt)); transition: width 0.3s ease; }
    .bar-fill.ok-bar { background: linear-gradient(90deg, #2e9e77, var(--ok)); }

    .container { max-width: 1220px; margin: 0 auto; padding: 24px 18px 56px; }

    .hero {
      background: var(--white);
      border: 2px solid var(--sand);
      border-radius: var(--radius);
      padding: 20px 22px;
      box-shadow: var(--shadow);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 20px;
    }

    .hero h1 { margin: 4px 0 6px; font-size: clamp(1.35rem, 2.4vw, 1.9rem); }
    .hero p { margin: 0; color: var(--muted); max-width: 74ch; font-size: 0.96rem; }

    .tag {
      display: inline-block;
      background: var(--cream);
      color: var(--burnt);
      border: 1px solid var(--sand);
      font-weight: 700;
      font-size: 0.75rem;
      padding: 4px 10px;
      border-radius: 999px;
      text-transform: uppercase;
    }

    .actions { display: flex; gap: 10px; flex-wrap: wrap; }

    button { cursor: pointer; border: none; border-radius: 10px; font-family: inherit; font-weight: 700; }
    .btn-primary { background: var(--burnt); color: var(--white); padding: 11px 18px; }
    .btn-secondary { background: var(--cream); color: var(--navy); border: 1.5px solid var(--sand); padding: 11px 14px; }

    .layout-rows { display: flex; flex-direction: column; gap: 18px; }

    .zone {
      background: rgba(255, 255, 255, 0.76);
      border: 2px dashed var(--sand);
      border-radius: var(--radius);
      padding: 14px;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .zone.drag-over { border-color: var(--burnt); background: #fff7f0; }

    .zone-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid rgba(28, 50, 75, 0.14);
    }

    .zone-title { font-weight: 800; font-size: 0.98rem; }
    .zone-meta { font-size: 0.76rem; color: var(--muted); font-weight: 700; }

    .pool-cards {
      display: flex;
      flex-direction: row;
      gap: 12px;
      overflow-x: auto;
      padding-bottom: 6px;
      min-height: 148px;
      align-items: stretch;
    }

    .targets-row {
      display: flex;
      flex-direction: row;
      gap: 12px;
      align-items: stretch;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .targets-row .zone {
      flex: 1 1 0;
      min-width: 240px;
      min-height: 142px;
      padding: 11px;
      display: flex;
      flex-direction: column;
    }

    .zone-cards-row {
      display: flex;
      flex-direction: row;
      flex-wrap: wrap;
      gap: 8px;
      align-items: flex-start;
      flex: 1;
    }

    .card {
      background: var(--white);
      border: 1.5px solid var(--sand);
      border-radius: 12px;
      padding: 11px 12px;
      box-shadow: 0 4px 10px rgba(28, 50, 75, 0.08);
      cursor: grab;
      touch-action: none;
      flex: 0 0 215px;
      min-width: 195px;
      transform: scale(1);
      transform-origin: top left;
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease, padding 0.2s ease;
    }

    .card:active { cursor: grabbing; }
    .card.dragging { opacity: 0.55; }

    .card.in-target {
      flex: 0 0 auto;
      min-width: 0;
      max-width: 100%;
      padding: 7px 10px;
      border-radius: 10px;
      transform: scale(0.86);
      transform-origin: center left;
      margin-right: -18px;
      margin-bottom: -4px;
    }

    .card.in-target.dropped-anim {
      animation: dropScale 0.26s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes dropScale {
      0% { transform: scale(1.04); }
      60% { transform: scale(0.82); }
      100% { transform: scale(0.86); }
    }

    .card-top { display: flex; justify-content: space-between; gap: 8px; align-items: center; }
    .card-title-group { display: flex; align-items: center; gap: 8px; }

    .card-icon {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--cream);
      border: 1px solid var(--sand);
      color: var(--navy);
      display: grid;
      place-items: center;
      flex-shrink: 0;
      transition: width 0.2s ease, height 0.2s ease;
    }

    .card.in-target .card-icon { width: 24px; height: 24px; border-radius: 7px; }
    .card-icon svg { width: 19px; height: 19px; stroke: currentColor; fill: none; stroke-width: 2.1; stroke-linecap: round; stroke-linejoin: round; }
    .card.in-target .card-icon svg { width: 14px; height: 14px; }

    .card-name { font-weight: 800; font-size: 0.92rem; white-space: nowrap; }
    .card.in-target .card-name { font-size: 0.82rem; }

    .card-reason { font-size: 0.8rem; color: var(--muted); margin: 7px 0 0; line-height: 1.35; }
    .card.in-target .card-reason { display: none; }

    .feedback { margin-top: 6px; font-size: 0.74rem; font-weight: 700; padding: 4px 7px; border-radius: 7px; display: none; white-space: nowrap; }
    .feedback.ok { display: block; background: #e8f5ef; color: var(--ok); }
    .feedback.warn { display: block; background: #fff1e8; color: var(--burnt); }

    .summary {
      display: none;
      margin-top: 22px;
      background: var(--white);
      border: 2px solid var(--navy);
      border-radius: var(--radius);
      padding: 20px 22px;
      box-shadow: var(--shadow);
    }

    .summary.show { display: block; }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin: 14px 0;
    }

    .stat { background: var(--cream); border-radius: 12px; padding: 14px; }
    .stat strong { display: block; font-size: 1.45rem; color: var(--navy); }
    .stat.risk-stat { display: none; border: 1.5px solid var(--burnt); background: #fff5ee; }
    .stat.risk-stat.show { display: block; }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span class="brand-badge">ESCUDO DIGITAL</span>
      <span>Escáner de huella visible</span>
    </div>
    <div class="meter-box">
      <div class="meter-label">
        <span>Progreso / Aciertos: <strong id="hitPctText">0 %</strong></span>
        <span class="risk-meter" id="topRiskWrap">Riesgo: <strong id="scoreText">0 %</strong></span>
      </div>
      <div class="bar"><div class="bar-fill" id="barFill"></div></div>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div>
        <span class="tag">Actividad interactiva · Desliza y clasifica</span>
        <h1>Arrastra cada elemento hacia donde creas que va</h1>
        <p>Solo desliza cada tarjeta a su apartado. La barra empieza en <strong>0 %</strong> y al comprobar muestra tu porcentaje de aciertos. <em>Bio-rutina</em> = horarios, colegio o lugares frecuentes escritos en tu perfil.</p>
      </div>
      <div class="actions">
        <button class="btn-secondary" id="resetBtn" type="button">Reiniciar</button>
        <button class="btn-primary" id="checkBtn" type="button">Comprobar</button>
      </div>
    </section>

    <section class="layout-rows" aria-label="Tablero de clasificación">
      <div class="zone" data-zone="origen">
        <div class="zone-header">
          <span class="zone-title">Perfil inicial</span>
          <span class="zone-meta">Fila horizontal · Desliza desde aquí</span>
        </div>
        <div class="pool-cards" id="zone-origen"></div>
      </div>

      <div class="targets-row">
        <div class="zone" data-zone="publico">
          <div class="zone-header">
            <span class="zone-title">Público seguro</span>
            <span class="zone-meta">Visible para todos</span>
          </div>
          <div class="zone-cards-row" id="zone-publico"></div>
        </div>

        <div class="zone" data-zone="privacidad">
          <div class="zone-header">
            <span class="zone-title">Ajustar privacidad</span>
            <span class="zone-meta">Solo cercanos</span>
          </div>
          <div class="zone-cards-row" id="zone-privacidad"></div>
        </div>

        <div class="zone" data-zone="eliminar">
          <div class="zone-header">
            <span class="zone-title">Eliminar / no publicar</span>
            <span class="zone-meta">Sin exponer</span>
          </div>
          <div class="zone-cards-row" id="zone-eliminar"></div>
        </div>
      </div>
    </section>

    <section class="summary" id="summaryPanel" aria-live="polite">
      <span class="tag" id="badgeText">Resultado</span>
      <h2>Resultado de tu clasificación</h2>
      <div class="summary-grid">
        <div class="stat"><span>Porcentaje de aciertos</span><strong id="accuracyScore">0 %</strong></div>
        <div class="stat"><span>Elementos correctos</span><strong id="correctCount">0 / 6</strong></div>
        <div class="stat risk-stat" id="finalRiskStat"><span>Riesgo por errores</span><strong id="finalScore">0 %</strong></div>
      </div>
    </section>
  </main>

  <script>
    const ICONS = {
      pin: '<svg viewBox="0 0 24 24"><path d="M12 21s7-6.2 7-11.5A7 7 0 0 0 5 9.5C5 14.8 12 21 12 21z"/><circle cx="12" cy="9.5" r="2.5"/></svg>',
      uniforme: '<svg viewBox="0 0 24 24"><path d="M8 4l4 2 4-2 4 4-3 3v9H7v-9L4 8l4-4z"/></svg>',
      foto: '<svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="1.5"/><path d="M21 15l-5-5-6 6-2-2-5 5"/></svg>',
      story: '<svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9" stroke-dasharray="4 3"/><polygon points="10 8 16 12 10 16 10 8"/></svg>',
      bio: '<svg viewBox="0 0 24 24"><rect x="5" y="3" width="14" height="18" rx="2"/><path d="M8 8h8M8 12h8M8 16h5"/></svg>',
      perfil: '<svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 20a8 8 0 0 1 16 0"/></svg>'
    };

    const ITEMS = [
      {
        id: "ubicacion",
        name: "Ubicación",
        accepted: ["privacidad", "publico"],
        idealLabel: "Privacidad o Público seguro",
        icon: ICONS.pin,
        reason: "Si la usas, mejor en Privacidad o Público seguro (evita el pin en vivo)."
      },
      {
        id: "uniforme",
        name: "Uniforme escolar",
        accepted: ["privacidad"],
        idealLabel: "Ajustar privacidad",
        icon: ICONS.uniforme,
        reason: "Muestra el colegio o entorno cercano."
      },
      {
        id: "evento",
        name: "Foto en evento",
        accepted: ["privacidad"],
        idealLabel: "Ajustar privacidad",
        icon: ICONS.foto,
        reason: "Expone rostros y grupos de amigos."
      },
      {
        id: "viaje",
        name: "Story de viaje",
        accepted: ["privacidad"],
        idealLabel: "Ajustar privacidad",
        icon: ICONS.story,
        reason: "Indica salidas o ausencia de casa."
      },
      {
        id: "bio",
        name: "Bio-rutina",
        accepted: ["privacidad"],
        idealLabel: "Ajustar privacidad",
        icon: ICONS.bio,
        reason: "Textos con horarios, colegio o rutinas diarias."
      },
      {
        id: "perfil",
        name: "Foto de perfil",
        accepted: ["publico"],
        idealLabel: "Público seguro",
        icon: ICONS.perfil,
        reason: "Retrato neutro sin datos ni fondo sensible."
      }
    ];

    const ZONES = ["origen", "publico", "privacidad", "eliminar"];
    const state = Object.fromEntries(ITEMS.map((i) => [i.id, "origen"]));
    let checked = false;
    let pointerDragId = null;
    let lastDroppedId = null;

    const summaryPanel = document.getElementById("summaryPanel");
    const barFill = document.getElementById("barFill");
    const topRiskWrap = document.getElementById("topRiskWrap");
    const finalRiskStat = document.getElementById("finalRiskStat");

    function calcAccuracy() {
      const hits = ITEMS.filter((i) => i.accepted.includes(state[i.id])).length;
      const hitPct = Math.round((hits / ITEMS.length) * 100);
      const errorPct = 100 - hitPct;
      return { hits, hitPct, errorPct };
    }

    function updateMeter() {
      const { hitPct, errorPct } = calcAccuracy();
      const showRisk = checked && errorPct >= 65;

      document.getElementById("hitPctText").textContent = `${checked ? hitPct : 0} %`;
      document.getElementById("scoreText").textContent = `${errorPct} %`;
      topRiskWrap.classList.toggle("show", showRisk);
      finalRiskStat.classList.toggle("show", showRisk);
      document.getElementById("finalScore").textContent = `${errorPct} %`;

      barFill.style.width = checked ? `${hitPct}%` : "0%";
      barFill.classList.toggle("ok-bar", checked && hitPct >= 70);
    }

    function moveCard(id, targetZone) {
      if (!id || !ZONES.includes(targetZone)) return;
      state[id] = targetZone;
      lastDroppedId = targetZone === "origen" ? null : id;
      render();
      if (checked) showSummary();
    }

    function render() {
      for (const z of ZONES) {
        document.getElementById(`zone-${z}`).innerHTML = "";
      }

      for (const item of ITEMS) {
        const currentZone = state[item.id];
        const inTarget = currentZone !== "origen";
        const card = document.createElement("article");
        card.className = `card${inTarget ? " in-target" : ""}${lastDroppedId === item.id && inTarget ? " dropped-anim" : ""}`;
        card.draggable = true;
        card.dataset.id = item.id;

        card.addEventListener("dragstart", (e) => {
          e.dataTransfer.setData("text/plain", item.id);
          card.classList.add("dragging");
        });
        card.addEventListener("dragend", () => card.classList.remove("dragging"));

        card.addEventListener("pointerdown", (e) => {
          if (e.pointerType === "mouse") return;
          pointerDragId = item.id;
          card.classList.add("dragging");
        });

        const isCorrect = item.accepted.includes(currentZone);
        const feedbackText =
          item.id === "ubicacion" && isCorrect
            ? "Bien: sin pin en vivo."
            : isCorrect
              ? `Bien (${item.idealLabel})`
              : `Ver: ${item.idealLabel}`;

        card.innerHTML = `
          <div class="card-top">
            <div class="card-title-group">
              <div class="card-icon" aria-hidden="true">${item.icon}</div>
              <span class="card-name">${item.name}</span>
            </div>
          </div>
          <p class="card-reason">${item.reason}</p>
          <div class="feedback ${checked ? (isCorrect ? "ok" : "warn") : ""}">${feedbackText}</div>
        `;

        document.getElementById(`zone-${currentZone}`).appendChild(card);
      }

      lastDroppedId = null;
      updateMeter();
    }

    function showSummary() {
      const { hits, hitPct, errorPct } = calcAccuracy();
      document.getElementById("accuracyScore").textContent = `${hitPct} %`;
      document.getElementById("correctCount").textContent = `${hits} / ${ITEMS.length}`;
      document.getElementById("badgeText").textContent =
        hitPct >= 80 ? `Escudo Activo · ${hitPct} % aciertos` :
        hitPct >= 50 ? `En Ajuste · ${hitPct} % aciertos` :
        `Revisar · ${hitPct} % aciertos`;

      const showRisk = errorPct >= 65;
      topRiskWrap.classList.toggle("show", showRisk);
      finalRiskStat.classList.toggle("show", showRisk);
      document.getElementById("finalScore").textContent = `${errorPct} %`;

      summaryPanel.classList.add("show");
      updateMeter();
    }

    document.querySelectorAll(".zone").forEach((zone) => {
      zone.addEventListener("dragover", (e) => { e.preventDefault(); zone.classList.add("drag-over"); });
      zone.addEventListener("dragleave", () => zone.classList.remove("drag-over"));
      zone.addEventListener("drop", (e) => {
        e.preventDefault();
        zone.classList.remove("drag-over");
        moveCard(e.dataTransfer.getData("text/plain"), zone.dataset.zone);
      });
    });

    document.addEventListener("pointerup", (e) => {
      if (!pointerDragId) return;
      const target = document.elementFromPoint(e.clientX, e.clientY)?.closest(".zone");
      if (target) moveCard(pointerDragId, target.dataset.zone);
      pointerDragId = null;
      document.querySelectorAll(".card.dragging").forEach((c) => c.classList.remove("dragging"));
    });

    document.getElementById("checkBtn").addEventListener("click", () => {
      checked = true;
      render();
      showSummary();
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      for (const item of ITEMS) state[item.id] = "origen";
      checked = false;
      lastDroppedId = null;
      topRiskWrap.classList.remove("show");
      finalRiskStat.classList.remove("show");
      summaryPanel.classList.remove("show");
      render();
    });

    render();
  </script>
</body>
</html>
