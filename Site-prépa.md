<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Espace Prépa — Organisation</title>
  <style>
    :root {
      --bg: #f7f8fa;
      --surface: #ffffff;
      --border: #e2e5ec;
      --text: #1e232c;
      --muted: #68707e;
      --accent: #2563eb;
      --hour-height: 48px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      font-size: 14px;
      line-height: 1.4;
      height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Barre supérieure et onglets */
    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 0 20px;
      height: 54px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-shrink: 0;
    }
    .brand {
      font-weight: 700;
      font-size: 15px;
      letter-spacing: -0.01em;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .tabs {
      display: flex;
      gap: 6px;
      height: 100%;
      align-items: flex-end;
    }
    .tab-btn {
      background: none;
      border: none;
      border-bottom: 2px solid transparent;
      padding: 14px 16px;
      font-size: 14px;
      font-weight: 500;
      color: var(--muted);
      cursor: pointer;
      transition: color 0.15s, border-color 0.15s;
    }
    .tab-btn:hover { color: var(--text); }
    .tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
      font-weight: 600;
    }

    .backup-actions {
      display: flex;
      gap: 8px;
    }
    button.btn {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
    }
    button.btn:hover { background: var(--bg); }
    button.btn-primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }
    button.btn-primary:hover { opacity: 0.92; background: var(--accent); }
    button.btn-danger {
      color: #dc2626;
      border-color: #fecaca;
    }
    button.btn-danger:hover { background: #fef2f2; }

    /* Contenu principal */
    main {
      flex: 1;
      overflow: hidden;
      display: flex;
    }
    .tab-panel {
      display: none;
      width: 100%;
      height: 100%;
    }
    .tab-panel.active {
      display: flex;
    }

    /* Vue Calendrier */
    .sidebar {
      width: 260px;
      background: var(--surface);
      border-right: 1px solid var(--border);
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 20px;
      overflow-y: auto;
      flex-shrink: 0;
    }
    .sidebar h2 {
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
      margin-bottom: 10px;
    }
    .cal-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .cal-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 6px 8px;
      border-radius: 6px;
      background: var(--bg);
    }
    .cal-item label {
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      flex: 1;
      font-weight: 500;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .cal-item input[type="checkbox"] {
      width: 16px;
      height: 16px;
      cursor: pointer;
    }
    .cal-del {
      background: none;
      border: none;
      color: var(--muted);
      cursor: pointer;
      font-size: 14px;
      padding: 0 4px;
    }
    .cal-del:hover { color: #dc2626; }

    .new-cal-form {
      display: flex;
      flex-direction: column;
      gap: 8px;
      padding-top: 10px;
      border-top: 1px solid var(--border);
    }
    .new-cal-row {
      display: flex;
      gap: 6px;
    }
    input[type="text"], select, input[type="time"] {
      width: 100%;
      padding: 6px 9px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 13px;
      background: var(--surface);
      color: var(--text);
    }
    input[type="color"] {
      width: 36px;
      height: 31px;
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 2px;
      background: var(--surface);
      cursor: pointer;
      flex-shrink: 0;
    }

    /* Grille horaire */
    .calendar-wrapper {
      flex: 1;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      background: var(--surface);
    }
    .cal-toolbar {
      padding: 10px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--surface);
    }
    .cal-hint {
      color: var(--muted);
      font-size: 13px;
    }
    .grid-scroll {
      flex: 1;
      overflow-y: auto;
      position: relative;
    }
    .grid-header {
      display: grid;
      grid-template-columns: 56px repeat(6, 1fr);
      border-bottom: 1px solid var(--border);
      background: var(--bg);
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .grid-header div {
      padding: 8px;
      text-align: center;
      font-weight: 600;
      font-size: 13px;
      border-left: 1px solid var(--border);
    }
    .grid-header div:first-child { border-left: none; }

    .grid-body {
      display: grid;
      grid-template-columns: 56px repeat(6, 1fr);
      position: relative;
      height: calc(14 * var(--hour-height)); /* 08h à 22h */
    }
    .time-col {
      display: flex;
      flex-direction: column;
    }
    .time-slot-label {
      height: var(--hour-height);
      text-align: right;
      padding-right: 8px;
      font-size: 11px;
      color: var(--muted);
      transform: translateY(-7px);
    }
    .day-col {
      position: relative;
      border-left: 1px solid var(--border);
      background-image: linear-gradient(to bottom, var(--border) 1px, transparent 1px);
      background-size: 100% var(--hour-height);
      cursor: cell;
    }

    /* Événement sur la grille */
    .event-block {
      position: absolute;
      border-radius: 5px;
      padding: 4px 6px;
      font-size: 12px;
      color: #fff;
      overflow: hidden;
      cursor: pointer;
      box-shadow: 0 1px 2px rgba(0,0,0,0.12);
      border: 1px solid rgba(255,255,255,0.25);
      transition: filter 0.1s;
    }
    .event-block:hover { filter: brightness(0.95); z-index: 5; }
    .event-title { font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .event-meta { font-size: 11px; opacity: 0.9; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    /* Onglets en attente */
    .placeholder-box {
      margin: auto;
      text-align: center;
      max-width: 420px;
      padding: 32px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
    }
    .placeholder-box h3 { margin-bottom: 8px; font-size: 16px; }
    .placeholder-box p { color: var(--muted); font-size: 13px; }

    /* Modale d'ajout / édition */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.35);
      z-index: 50;
      align-items: center;
      justify-content: center;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--surface);
      width: 360px;
      border-radius: 10px;
      padding: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .modal h3 { font-size: 15px; margin-bottom: 4px; }
    .form-group { display: flex; flex-direction: column; gap: 4px; }
    .form-group label { font-size: 12px; font-weight: 600; color: var(--muted); }
    .form-row { display: flex; gap: 10px; }
    .modal-footer {
      display: flex;
      justify-content: space-between;
      margin-top: 8px;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">Espace Prépa</div>
    <nav class="tabs">
      <button class="tab-btn active" data-tab="calendrier">Calendrier</button>
      <button class="tab-btn" data-tab="todo">To-Do List</button>
      <button class="tab-btn" data-tab="tableaux">Tableaux</button>
    </nav>
    <div class="backup-actions">
      <button class="btn" id="exportBtn" title="Télécharger une copie de sauvegarde">Sauvegarder</button>
      <button class="btn" id="importBtn" title="Charger un fichier de sauvegarde">Restaurer</button>
      <input type="file" id="importFile" accept=".json" style="display:none" />
    </div>
  </header>

  <main>
    <!-- ONGLET 1 : CALENDRIER -->
    <section id="tab-calendrier" class="tab-panel active">
      <aside class="sidebar">
        <div>
          <h2>Mes emplois du temps</h2>
          <div class="cal-list" id="calendarList"></div>
          <form class="new-cal-form" id="newCalForm">
            <div class="new-cal-row">
              <input type="text" id="newCalName" placeholder="Ex: Khôlles, Révisions..." required />
              <input type="color" id="newCalColor" value="#10b981" title="Couleur du calendrier" />
            </div>
            <button type="submit" class="btn">+ Créer un calque</button>
          </form>
        </div>
      </aside>

      <div class="calendar-wrapper">
        <div class="cal-toolbar">
          <span class="cal-hint">Cliquez sur une case pour ajouter un créneau, ou sur un bloc pour le modifier.</span>
          <button class="btn btn-primary" id="openNewEventBtn">+ Ajouter un créneau</button>
        </div>
        <div class="grid-scroll">
          <div class="grid-header">
            <div>Heure</div>
            <div>Lundi</div>
            <div>Mardi</div>
            <div>Mercredi</div>
            <div>Jeudi</div>
            <div>Vendredi</div>
            <div>Samedi</div>
          </div>
          <div class="grid-body" id="gridBody"></div>
        </div>
      </div>
    </section>

    <!-- ONGLET 2 : TO-DO LIST -->
    <section id="tab-todo" class="tab-panel">
      <div class="placeholder-box">
        <h3>Onglet To-Do List</h3>
        <p>Prêt à être configuré. Dis-moi comment tu veux trier tes tâches (par matière, par urgence, par semaine) pour que je le génère.</p>
      </div>
    </section>

    <!-- ONGLET 3 : TABLEAUX -->
    <section id="tab-tableaux" class="tab-panel">
      <div class="placeholder-box">
        <h3>Onglet Tableaux</h3>
        <p>Prêt à être configuré. Dis-moi quels tableaux tu veux suivre (notes de DS/khôlles, avancement des chapitres, fiches de révision).</p>
      </div>
    </section>
  </main>

  <!-- MODALE CRÉNEAU -->
  <div class="modal-backdrop" id="eventModal">
    <div class="modal">
      <h3 id="modalTitle">Nouveau créneau</h3>
      <input type="hidden" id="eventId" />
      <div class="form-group">
        <label>Intitulé (Matière / Activité)</label>
        <input type="text" id="eventTitle" placeholder="Ex: Maths — Algèbre linéaire" required />
      </div>
      <div class="form-group">
        <label>Emploi du temps (Calque)</label>
        <select id="eventCalendar"></select>
      </div>
      <div class="form-group">
        <label>Jour</label>
        <select id="eventDay">
          <option value="0">Lundi</option>
          <option value="1">Mardi</option>
          <option value="2">Mercredi</option>
          <option value="3">Jeudi</option>
          <option value="4">Vendredi</option>
          <option value="5">Samedi</option>
        </select>
      </div>
      <div class="form-row">
        <div class="form-group" style="flex:1">
          <label>Début</label>
          <input type="time" id="eventStart" value="08:00" min="08:00" max="21:30" required />
        </div>
        <div class="form-group" style="flex:1">
          <label>Fin</label>
          <input type="time" id="eventEnd" value="10:00" min="08:30" max="22:00" required />
        </div>
      </div>
      <div class="form-group">
        <label>Salle ou note (optionnel)</label>
        <input type="text" id="eventNote" placeholder="Ex: Salle 204 / Avec M. Dupont" />
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-danger" id="deleteEventBtn" style="display:none">Supprimer</button>
        <div style="display:flex; gap:8px; margin-left:auto">
          <button type="button" class="btn" id="closeModalBtn">Annuler</button>
          <button type="button" class="btn btn-primary" id="saveEventBtn">Enregistrer</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'prepa_workspace_v1';
    const START_HOUR = 8;
    const END_HOUR = 22;
    const HOUR_HEIGHT = 48;

    const defaultData = {
      calendars: [
        { id: 'cal_cours', name: 'Cours officiels', color: '#2563eb', visible: true },
        { id: 'cal_kholles', name: 'Khôlles & DS', color: '#dc2626', visible: true },
        { id: 'cal_perso', name: 'Révisions perso', color: '#059669', visible: true }
      ],
      events: [
        { id: 'ev_1', calendarId: 'cal_cours', day: 0, start: '08:00', end: '10:00', title: 'Mathématiques', note: 'Amphi A' },
        { id: 'ev_2', calendarId: 'cal_cours', day: 0, start: '10:00', end: '12:00', title: 'Physique-Chimie', note: 'Salle 12' },
        { id: 'ev_3', calendarId: 'cal_kholles', day: 0, start: '17:00', end: '18:00', title: 'Khôlle de Maths', note: 'Salle 302' },
        { id: 'ev_4', calendarId: 'cal_perso', day: 0, start: '17:00', end: '19:00', title: 'Travail TD Physique', note: 'Superposé pour test' }
      ]
    };

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY)) || defaultData;

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    // Gestion des onglets
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById('tab-' + btn.dataset.tab).classList.add('active');
      });
    });

    // Rendu de la liste des calques (emplois du temps superposables)
    function renderCalendars() {
      const list = document.getElementById('calendarList');
      const select = document.getElementById('eventCalendar');
      list.innerHTML = '';
      select.innerHTML = '';

      state.calendars.forEach(cal => {
        const item = document.createElement('div');
        item.className = 'cal-item';
        item.innerHTML = `
          <label>
            <input type="checkbox" ${cal.visible ? 'checked' : ''} data-id="${cal.id}" style="accent-color:${cal.color}">
            <span style="display:inline-block;width:10px;height:10px;border-radius:50%;background:${cal.color};flex-shrink:0;"></span>
            <span>${cal.name}</span>
          </label>
          ${state.calendars.length > 1 ? `<button class="cal-del" data-id="${cal.id}" title="Supprimer ce calque">×</button>` : ''}
        `;
        list.appendChild(item);

        const opt = document.createElement('option');
        opt.value = cal.id;
        opt.textContent = cal.name;
        select.appendChild(opt);
      });

      list.querySelectorAll('input[type="checkbox"]').forEach(cb => {
        cb.addEventListener('change', (e) => {
          const cal = state.calendars.find(c => c.id === e.target.dataset.id);
          if (cal) { cal.visible = e.target.checked; saveState(); renderGrid(); }
        });
      });

      list.querySelectorAll('.cal-del').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const id = e.target.dataset.id;
          if (confirm('Supprimer ce calque et tous ses créneaux ?')) {
            state.calendars = state.calendars.filter(c => c.id !== id);
            state.events = state.events.filter(ev => ev.calendarId !== id);
            saveState();
            renderCalendars();
            renderGrid();
          }
        });
      });
    }

    document.getElementById('newCalForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const nameInput = document.getElementById('newCalName');
      const colorInput = document.getElementById('newCalColor');
      if (!nameInput.value.trim()) return;
      state.calendars.push({
        id: 'cal_' + Date.now(),
        name: nameInput.value.trim(),
        color: colorInput.value,
        visible: true
      });
      nameInput.value = '';
      saveState();
      renderCalendars();
    });

    // Conversion heure "HH:MM" en minutes depuis 00:00
    function timeToMinutes(t) {
      const [h, m] = t.split(':').map(Number);
      return h * 60 + m;
    }

    // Rendu de la grille horaire et gestion de la superposition
    function renderGrid() {
      const grid = document.getElementById('gridBody');
      grid.innerHTML = '';

      // Colonne des heures
      const timeCol = document.createElement('div');
      timeCol.className = 'time-col';
      for (let h = START_HOUR; h < END_HOUR; h++) {
        const lbl = document.createElement('div');
        lbl.className = 'time-slot-label';
        lbl.textContent = `${String(h).padStart(2, '0')}:00`;
        timeCol.appendChild(lbl);
      }
      grid.appendChild(timeCol);

      const visibleCalIds = new Set(state.calendars.filter(c => c.visible).map(c => c.id));

      for (let d = 0; d < 6; d++) {
        const dayCol = document.createElement('div');
        dayCol.className = 'day-col';

        // Clic sur une case vide pour créer un créneau
        dayCol.addEventListener('click', (e) => {
          if (e.target !== dayCol) return;
          const rect = dayCol.getBoundingClientRect();
          const clickY = e.clientY - rect.top;
          const clickedHour = Math.floor(clickY / HOUR_HEIGHT) + START_HOUR;
          const startStr = `${String(clickedHour).padStart(2, '0')}:00`;
          const endStr = `${String(Math.min(clickedHour + 1, END_HOUR)).padStart(2, '0')}:00`;
          openModal(null, d, startStr, endStr);
        });

        // Filtrer et trier les événements visibles du jour
        const dayEvents = state.events
          .filter(ev => ev.day === d && visibleCalIds.has(ev.calendarId))
          .map(ev => ({
            ...ev,
            startMin: timeToMinutes(ev.start),
            endMin: timeToMinutes(ev.end)
          }))
          .sort((a, b) => a.startMin - b.startMin || b.endMin - a.endMin);

        // Placement côte à côte si superposition
        const columns = [];
        dayEvents.forEach(ev => {
          let placed = false;
          for (let i = 0; i < columns.length; i++) {
            const lastInCol = columns[i][columns[i].length - 1];
            if (lastInCol.endMin <= ev.startMin) {
              columns[i].push(ev);
              ev.colIndex = i;
              placed = true;
              break;
            }
          }
          if (!placed) {
            ev.colIndex = columns.length;
            columns.push([ev]);
          }
        });

        dayEvents.forEach(ev => {
          const cal = state.calendars.find(c => c.id === ev.calendarId);
          // Trouver combien d'événements chevauchent simultanément celui-ci
          const overlapping = dayEvents.filter(other => other.startMin < ev.endMin && other.endMin > ev.startMin);
          const totalCols = Math.max(...overlapping.map(o => o.colIndex)) + 1;

          const topPx = ((ev.startMin - START_HOUR * 60) / 60) * HOUR_HEIGHT;
          const heightPx = Math.max(((ev.endMin - ev.startMin) / 60) * HOUR_HEIGHT, 22);
          const widthPct = 100 / totalCols;
          const leftPct = ev.colIndex * widthPct;

          const block = document.createElement('div');
          block.className = 'event-block';
          block.style.top = `${topPx}px`;
          block.style.height = `${heightPx}px`;
          block.style.width = `calc(${widthPct}% - 4px)`;
          block.style.left = `calc(${leftPct}% + 2px)`;
          block.style.backgroundColor = cal ? cal.color : '#2563eb';
          block.innerHTML = `
            <div class="event-title">${ev.title}</div>
            <div class="event-meta">${ev.start}–${ev.end}${ev.note ? ' · ' + ev.note : ''}</div>
          `;
          block.addEventListener('click', (e) => {
            e.stopPropagation();
            openModal(ev);
          });
          dayCol.appendChild(block);
        });

        grid.appendChild(dayCol);
      }
    }

    // Gestion de la modale
    const modal = document.getElementById('eventModal');
    function openModal(ev = null, day = 0, start = '08:00', end = '10:00') {
      document.getElementById('modalTitle').textContent = ev ? 'Modifier le créneau' : 'Nouveau créneau';
      document.getElementById('eventId').value = ev ? ev.id : '';
      document.getElementById('eventTitle').value = ev ? ev.title : '';
      document.getElementById('eventCalendar').value = ev ? ev.calendarId : state.calendars[0].id;
      document.getElementById('eventDay').value = ev ? ev.day : day;
      document.getElementById('eventStart').value = ev ? ev.start : start;
      document.getElementById('eventEnd').value = ev ? ev.end : end;
      document.getElementById('eventNote').value = ev ? ev.note : '';
      document.getElementById('deleteEventBtn').style.display = ev ? 'inline-block' : 'none';
      modal.classList.add('open');
      document.getElementById('eventTitle').focus();
    }

    document.getElementById('openNewEventBtn').addEventListener('click', () => openModal());
    document.getElementById('closeModalBtn').addEventListener('click', () => modal.classList.remove('open'));

    document.getElementById('saveEventBtn').addEventListener('click', () => {
      const id = document.getElementById('eventId').value;
      const title = document.getElementById('eventTitle').value.trim();
      const calendarId = document.getElementById('eventCalendar').value;
      const day = Number(document.getElementById('eventDay').value);
      const start = document.getElementById('eventStart').value;
      const end = document.getElementById('eventEnd').value;
      const note = document.getElementById('eventNote').value.trim();

      if (!title || timeToMinutes(end) <= timeToMinutes(start)) {
        alert('Vérifie le titre et assure-toi que l’heure de fin est après l’heure de début.');
        return;
      }

      if (id) {
        const idx = state.events.findIndex(e => e.id === id);
        if (idx !== -1) state.events[idx] = { id, calendarId, day, start, end, title, note };
      } else {
        state.events.push({ id: 'ev_' + Date.now(), calendarId, day, start, end, title, note });
      }
      saveState();
      renderGrid();
      modal.classList.remove('open');
    });

    document.getElementById('deleteEventBtn').addEventListener('click', () => {
      const id = document.getElementById('eventId').value;
      state.events = state.events.filter(e => e.id !== id);
      saveState();
      renderGrid();
      modal.classList.remove('open');
    });

    // Sauvegarde et restauration JSON
    document.getElementById('exportBtn').addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `sauvegarde-prepa-${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    });

    document.getElementById('importBtn').addEventListener('click', () => {
      document.getElementById('importFile').click();
    });

    document.getElementById('importFile').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (parsed.calendars && parsed.events) {
            state = parsed;
            saveState();
            renderCalendars();
            renderGrid();
          }
        } catch {
          alert('Fichier de sauvegarde invalide.');
        }
      };
      reader.readAsText(file);
    });

    // Initialisation
    renderCalendars();
    renderGrid();
  </script>
</body>
</html>
