<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Planejamento Executivo - Viagens & Eventos 2026</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-database.js"></script>
  <style>
    :root {
      --color-cream-50: rgba(252, 252, 249, 1);
      --color-gray-200: rgba(245, 245, 245, 1);
      --color-gray-300: rgba(167, 169, 169, 1);
      --color-slate-900: rgba(19, 52, 59, 1);
      --color-teal-500: rgba(33, 128, 141, 1);
      --color-teal-600: rgba(29, 116, 128, 1);
      --color-red-500: rgba(192, 21, 47, 1);
      --color-orange-500: rgba(168, 75, 47, 1);
      --color-green-500: rgba(34, 197, 94, 1);
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: var(--color-cream-50);
      color: var(--color-slate-900);
      line-height: 1.6;
    }
    .container { max-width: 1400px; margin: 0 auto; padding: 20px; }
    header {
      background: var(--color-slate-900);
      color: white;
      padding: 30px;
      border-radius: 12px;
      margin-bottom: 30px;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }
    header h1 { font-size: 28px; margin-bottom: 5px; }
    header p { font-size: 16px; opacity: 0.9; }
    .status-badge {
      display: inline-block;
      padding: 8px 16px;
      background: var(--color-green-500);
      color: white;
      border-radius: 20px;
      font-size: 14px;
      margin-top: 10px;
    }
    .status-badge.loading {
      background: #FFA500;
    }
    .status-badge.error {
      background: var(--color-red-500);
    }
    nav {
      display: flex;
      gap: 10px;
      margin-bottom: 30px;
      flex-wrap: wrap;
      border-bottom: 2px solid var(--color-gray-200);
      padding-bottom: 15px;
    }
    nav button {
      padding: 12px 24px;
      border: none;
      background: transparent;
      cursor: pointer;
      font-size: 16px;
      color: var(--color-slate-900);
      border-bottom: 3px solid transparent;
      transition: all 0.3s;
      font-weight: 500;
    }
    nav button:hover { color: var(--color-teal-500); }
    nav button.active {
      color: var(--color-teal-500);
      border-bottom-color: var(--color-teal-500);
    }
    .view { display: none; }
    .view.active { display: block; animation: fadeIn 0.3s; }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    .firebase-form {
      background: white;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 20px;
      border: 1px solid var(--color-gray-200);
    }
    .form-group { margin-bottom: 15px; }
    .form-group label {
      display: block;
      margin-bottom: 5px;
      font-weight: 500;
    }
    .form-group input, .form-group textarea {
      width: 100%;
      padding: 10px;
      border: 1px solid var(--color-gray-300);
      border-radius: 4px;
      font-family: inherit;
      font-size: 14px;
    }
    button.btn {
      background: var(--color-teal-500);
      color: white;
      border: none;
      padding: 12px 24px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 600;
      transition: background 0.3s;
    }
    button.btn:hover { background: var(--color-teal-600); }
    button.btn-danger {
      background: var(--color-red-500);
    }
    button.btn-danger:hover { background: #c41540; }
    .selector {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
      align-items: center;
      flex-wrap: wrap;
    }
    .selector select {
      padding: 10px;
      border: 1px solid var(--color-gray-300);
      border-radius: 4px;
      font-size: 14px;
      min-width: 200px;
    }
    .months-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 20px;
      flex-wrap: wrap;
    }
    .month-tab {
      padding: 10px 16px;
      background: var(--color-gray-200);
      border: none;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 500;
      transition: all 0.3s;
    }
    .month-tab.active {
      background: var(--color-teal-500);
      color: white;
    }
    .month-content {
      display: none;
      background: white;
      padding: 20px;
      border-radius: 8px;
      border: 1px solid var(--color-gray-200);
    }
    .month-content.active { display: block; }
    .section-title {
      font-size: 18px;
      font-weight: 600;
      color: var(--color-teal-500);
      margin: 20px 0 15px 0;
      border-bottom: 2px solid var(--color-teal-500);
      padding-bottom: 10px;
    }
    .table-responsive {
      overflow-x: auto;
      margin-bottom: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 15px;
      font-size: 13px;
    }
    table th {
      background: var(--color-gray-200);
      padding: 12px;
      text-align: left;
      font-weight: 600;
      font-size: 12px;
      border: 1px solid var(--color-gray-300);
    }
    table td {
      padding: 12px;
      border: 1px solid var(--color-gray-300);
      font-size: 13px;
    }
    table tr:hover { background: var(--color-cream-50); }
    .btn-sm {
      padding: 6px 12px;
      font-size: 12px;
      margin: 2px;
    }
    .summary {
      background: var(--color-gray-200);
      padding: 15px;
      border-radius: 6px;
      margin-top: 15px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 15px;
    }
    .summary-item {
      background: white;
      padding: 12px;
      border-radius: 4px;
      border-left: 4px solid var(--color-teal-500);
      text-align: center;
    }
    .summary-item strong {
      display: block;
      color: var(--color-gray-400);
      font-size: 11px;
      margin-bottom: 5px;
      text-transform: uppercase;
    }
    .summary-item span {
      font-size: 18px;
      font-weight: 700;
      color: var(--color-slate-900);
    }
    .chart-container {
      background: white;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 20px;
      border: 1px solid var(--color-gray-200);
      position: relative;
      height: 400px;
    }
    .loading { text-align: center; padding: 40px; color: var(--color-gray-300); }
    .info-box {
      background: var(--color-green-500);
      color: white;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 20px;
    }
    .info-box h3 { margin-bottom: 10px; }
    h2 { color: var(--color-teal-500); margin-bottom: 20px; }
    h3 { color: var(--color-teal-500); margin-top: 20px; margin-bottom: 10px; }
    ul { margin-left: 20px; margin-top: 10px; }
    li { margin-bottom: 8px; }
    @media (max-width: 768px) {
      header h1 { font-size: 20px; }
      nav { flex-direction: column; }
      .selector { flex-direction: column; align-items: flex-start; }
      .selector select { width: 100%; }
      table { font-size: 11px; }
      table td, table th { padding: 8px; }
      .summary { grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>📊 Planejamento Executivo - Viagens & Eventos</h1>
      <p>1º Semestre de 2026 | Sincronização em Tempo Real com Firebase</p>
      <span class="status-badge" id="statusBadge">🔄 Conectando Firebase...</span>
    </header>

    <nav>
      <button class="nav-btn active" data-view="instrucoes">📋 Instruções</button>
      <button class="nav-btn" data-view="planejamento">✈️ Meu Planejamento</button>
      <button class="nav-btn" data-view="gestor">💰 Painel do Gestor</button>
      <button class="nav-btn" data-view="dashboards">📈 Dashboards</button>
    </nav>

    <!-- VIEW: Instruções -->
    <div id="view-instrucoes" class="view active">
      <div style="background: white; padding: 30px; border-radius: 8px;">
        <h2>📋 Como Usar Este Planejamento</h2>
        
        <div class="info-box">
          <h3>✅ Firebase Sincronizado!</h3>
          <p>Este app agora usa Firebase Realtime Database. Todos os dados são sincronizados em tempo real entre todos os usuários!</p>
        </div>

        <h3>1️⃣ Para Preenchimento Individual</h3>
        <ul>
          <li>Clique em <strong>"Meu Planejamento"</strong></li>
          <li>Selecione seu nome no dropdown</li>
          <li>Navegue pelos meses (Janeiro a Junho)</li>
          <li>Adicione suas <strong>Viagens Comerciais</strong> e <strong>Eventos/Feiras</strong></li>
          <li>Preencha os campos e clique em <strong>"Adicionar"</strong></li>
          <li><strong>Dados salvam automaticamente no Firebase</strong></li>
          <li><strong>Todos veem em tempo real!</strong></li>
          <li>Use 🗑️ para deletar registros</li>
        </ul>

        <h3>2️⃣ Para o Gestor</h3>
        <ul>
          <li>Clique em <strong>"Painel do Gestor"</strong></li>
          <li>Configure orçamentos mensais</li>
          <li>Visualize consolidação de TODOS os executivos</li>
          <li>Acompanhe consumo vs. orçamento</li>
          <li>Indicadores: 🟢 OK | 🟡 Atenção | 🔴 Acima</li>
        </ul>

        <h3>3️⃣ Dashboards em Tempo Real</h3>
        <ul>
          <li>Clique em <strong>"Dashboards"</strong></li>
          <li>Visualize 4 gráficos dinâmicos</li>
          <li>Gráficos atualizam automaticamente conforme dados são preenchidos</li>
        </ul>

        <h3>⏰ Prazo de Entrega</h3>
        <p style="font-size: 18px; font-weight: 600; color: var(--color-red-500); margin-top: 10px;">30 de Dezembro de 2025</p>

        <h3>🔄 Sincronização em Tempo Real</h3>
        <ul>
          <li>✅ Um link único para todo o time</li>
          <li>✅ Quando um executivo preenche, todos veem em milissegundos</li>
          <li>✅ Painel do gestor atualiza automaticamente</li>
          <li>✅ Dados persistem permanentemente no Firebase</li>
          <li>✅ Sem necessidade de sincronização manual</li>
        </ul>
      </div>
    </div>

    <!-- VIEW: Meu Planejamento -->
    <div id="view-planejamento" class="view">
      <div class="selector">
        <label for="executivo-select"><strong>Selecione seu nome:</strong></label>
        <select id="executivo-select">
          <option value="">-- Escolha --</option>
          <option value="Ana Julia">Ana Julia</option>
          <option value="Gabriella Lopes">Gabriella Lopes</option>
          <option value="Hiago Flauzino">Hiago Flauzino</option>
          <option value="Marcos Madalena">Marcos Madalena</option>
          <option value="Valdecir Jr">Valdecir Jr</option>
        </select>
      </div>
      <div id="meses-container"></div>
    </div>

    <!-- VIEW: Painel do Gestor -->
    <div id="view-gestor" class="view">
      <div class="firebase-form">
        <h3>💰 Configurar Orçamento</h3>
        <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-top: 15px;">
          <div class="form-group">
            <label>Orçamento Mensal Viagens (R$)</label>
            <input type="number" id="orcamento-viagens" placeholder="5000" step="100" value="5000">
          </div>
          <div class="form-group">
            <label>Orçamento Mensal Eventos (R$)</label>
            <input type="number" id="orcamento-eventos" placeholder="3000" step="100" value="3000">
          </div>
        </div>
        <button class="btn" onclick="salvarOrcamento()">💾 Salvar Orçamento</button>
      </div>

      <h3 style="margin-top: 30px;">📊 Consolidação por Mês</h3>
      <div class="table-responsive">
        <table id="tabela-consolidacao-mes"></table>
      </div>

      <h3 style="margin-top: 30px;">👥 Consolidação por Executivo</h3>
      <div class="table-responsive">
        <table id="tabela-consolidacao-exec"></table>
      </div>
    </div>

    <!-- VIEW: Dashboards -->
    <div id="view-dashboards" class="view">
      <h2>📈 Dashboards & Gráficos em Tempo Real</h2>
      <div class="chart-container">
        <canvas id="chart-viagens-mes"></canvas>
      </div>
      <div class="chart-container">
        <canvas id="chart-participacao"></canvas>
      </div>
      <div class="chart-container">
        <canvas id="chart-dias-fora"></canvas>
      </div>
      <div class="chart-container">
        <canvas id="chart-orcamento"></canvas>
      </div>
    </div>
  </div>

  <script>
    // ========== FIREBASE CONFIGURATION ==========
    const firebaseConfig = {
      apiKey: "AIzaSyDBND9lUn_14C5NpcogaoyGGSXDIy15D7k",
      authDomain: "a2w-planejamento-viagens-2026.firebaseapp.com",
      databaseURL: "https://a2w-planejamento-viagens-2026-default-rtdb.firebaseio.com",
      projectId: "a2w-planejamento-viagens-2026",
      storageBucket: "a2w-planejamento-viagens-2026.firebasestorage.app",
      messagingSenderId: "843811169956",
      appId: "1:843811169956:web:8abb6813a4f0d06209e831",
      measurementId: "G-GP9C9N8G63"
    };

    // Initialize Firebase
    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();

    let appData = {
      executivos: {
        "Ana Julia": { viagens: {}, eventos: {} },
        "Gabriella Lopes": { viagens: {}, eventos: {} },
        "Hiago Flauzino": { viagens: {}, eventos: {} },
        "Marcos Madalena": { viagens: {}, eventos: {} },
        "Valdecir Jr": { viagens: {}, eventos: {} }
      },
      orcamento: { viagens: 5000, eventos: 3000 }
    };

    const meses = ["Janeiro", "Fevereiro", "Março", "Abril", "Maio", "Junho"];

    // Atualizar status
    function atualizarStatus(texto, tipo = 'success') {
      const badge = document.getElementById('statusBadge');
      if (tipo === 'success') {
        badge.textContent = '✅ ' + texto;
        badge.className = 'status-badge';
      } else if (tipo === 'error') {
        badge.textContent = '❌ ' + texto;
        badge.className = 'status-badge error';
      } else {
        badge.textContent = '🔄 ' + texto;
        badge.className = 'status-badge loading';
      }
    }

    // Sincronizar com Firebase
    function sincronizarComFirebase() {
      atualizarStatus('Sincronizando...');
      db.ref('planejamento').set(appData).then(() => {
        atualizarStatus('Firebase Sincronizado');
      }).catch((error) => {
        console.error('Erro ao sincronizar:', error);
        atualizarStatus('Erro na sincronização', 'error');
      });
    }

    // Carregar dados do Firebase
    function carregarDadosDoFirebase() {
      db.ref('planejamento').on('value', (snapshot) => {
        if (snapshot.exists()) {
          appData = snapshot.val();
          atualizarStatus('Firebase Sincronizado');
          atualizarUI();
        }
      }, (error) => {
        console.error('Erro ao carregar dados:', error);
        atualizarStatus('Erro ao conectar Firebase', 'error');
      });
    }

    function salvarOrcamento() {
      appData.orcamento.viagens = parseFloat(document.getElementById("orcamento-viagens").value) || 0;
      appData.orcamento.eventos = parseFloat(document.getElementById("orcamento-eventos").value) || 0;
      sincronizarComFirebase();
      alert("✅ Orçamento salvo com sucesso!");
      atualizarUI();
    }

    function atualizarUI() {
      gerarMesesUI();
      gerarConsolidacoes();
      gerarDashboards();
    }

    function gerarMesesUI() {
      const container = document.getElementById("meses-container");
      const executivo = document.getElementById("executivo-select").value;

      if (!executivo) {
        container.innerHTML = '<p class="loading">Selecione seu nome para começar</p>';
        return;
      }

      let html = '<div class="months-tabs">';
      meses.forEach((mes, idx) => {
        html += `<button class="month-tab ${idx === 0 ? 'active' : ''}" onclick="mostrarMes(${idx})">${mes.substring(0, 3)}</button>`;
      });
      html += '</div>';

      meses.forEach((mes, idx) => {
        html += `<div class="month-content ${idx === 0 ? 'active' : ''}" id="mes-${idx}">
          <div class="section-title">✈️ Viagens Comerciais</div>
          <div id="viagens-${idx}"></div>
          <button class="btn btn-sm" onclick="adicionarViagem(${idx})">+ Adicionar Viagem</button>

          <div class="section-title">🎯 Eventos/Feiras</div>
          <div id="eventos-${idx}"></div>
          <button class="btn btn-sm" onclick="adicionarEvento(${idx})">+ Adicionar Evento</button>

          <div class="summary" id="resumo-${idx}"></div>
        </div>`;
      });

      container.innerHTML = html;
      gerarTabelasMeses();
    }

    function mostrarMes(idx) {
      document.querySelectorAll(".month-content").forEach(el => el.classList.remove("active"));
      document.querySelectorAll(".month-tab").forEach(el => el.classList.remove("active"));
      document.getElementById(`mes-${idx}`).classList.add("active");
      document.querySelectorAll(".month-tab")[idx].classList.add("active");
    }

    function gerarTabelasMeses() {
      const executivo = document.getElementById("executivo-select").value;
      if (!executivo) return;

      meses.forEach((mes, idx) => {
        let viagensHtml = '<div class="table-responsive"><table><tr><th>Estado</th><th>Região</th><th>Cidades</th><th>Datas</th><th>Dias</th><th>Objetivo</th><th>Custo</th><th>Ação</th></tr>';
        const viagens = appData.executivos[executivo].viagens[mes] || [];
        viagens.forEach((v, i) => {
          const dias = v.dataFim && v.dataInicio ? Math.ceil((new Date(v.dataFim) - new Date(v.dataInicio)) / (1000 * 60 * 60 * 24)) + 1 : '-';
          viagensHtml += `<tr>
            <td>${v.estado}</td><td>${v.regiao}</td><td>${v.cidades}</td>
            <td>${v.dataInicio} a ${v.dataFim}</td><td>${dias}</td>
            <td>${v.objetivo}</td><td>R$ ${parseFloat(v.custo || 0).toFixed(2)}</td>
            <td><button class="btn btn-danger btn-sm" onclick="deletarViagem('${executivo}', '${mes}', ${i})">🗑️</button></td>
          </tr>`;
        });
        viagensHtml += '</table></div>';
        document.getElementById(`viagens-${idx}`).innerHTML = viagensHtml;

        let eventosHtml = '<div class="table-responsive"><table><tr><th>Evento</th><th>Local</th><th>Datas</th><th>Dias</th><th>Investimento</th><th>Justificativa</th><th>Custo</th><th>Ação</th></tr>';
        const eventos = appData.executivos[executivo].eventos[mes] || [];
        eventos.forEach((e, i) => {
          const dias = e.dataFim && e.dataInicio ? Math.ceil((new Date(e.dataFim) - new Date(e.dataInicio)) / (1000 * 60 * 60 * 24)) + 1 : '-';
          eventosHtml += `<tr>
            <td>${e.nome}</td><td>${e.local}</td>
            <td>${e.dataInicio} a ${e.dataFim}</td><td>${dias}</td>
            <td>${e.investimento}</td><td>${e.justificativa}</td>
            <td>R$ ${parseFloat(e.custo || 0).toFixed(2)}</td>
            <td><button class="btn btn-danger btn-sm" onclick="deletarEvento('${executivo}', '${mes}', ${i})">🗑️</button></td>
          </tr>`;
        });
        eventosHtml += '</table></div>';
        document.getElementById(`eventos-${idx}`).innerHTML = eventosHtml;

        const totalViagensValor = viagens.reduce((sum, v) => sum + parseFloat(v.custo || 0), 0);
        const totalDiasViagens = viagens.reduce((sum, v) => {
          const dias = v.dataFim && v.dataInicio ? Math.ceil((new Date(v.dataFim) - new Date(v.dataInicio)) / (1000 * 60 * 60 * 24)) + 1 : 0;
          return sum + dias;
        }, 0);

        const totalEventosValor = eventos.reduce((sum, e) => sum + parseFloat(e.custo || 0), 0);
        const totalDiasEventos = eventos.reduce((sum, e) => {
          const dias = e.dataFim && e.dataInicio ? Math.ceil((new Date(e.dataFim) - new Date(e.dataInicio)) / (1000 * 60 * 60 * 24)) + 1 : 0;
          return sum + dias;
        }, 0);

        document.getElementById(`resumo-${idx}`).innerHTML = `
          <div class="summary-item"><strong>Viagens</strong><span>${viagens.length}</span></div>
          <div class="summary-item"><strong>Dias (V)</strong><span>${totalDiasViagens}</span></div>
          <div class="summary-item"><strong>Custo V</strong><span>R$ ${totalViagensValor.toFixed(2)}</span></div>
          <div class="summary-item"><strong>Eventos</strong><span>${eventos.length}</span></div>
          <div class="summary-item"><strong>Dias (E)</strong><span>${totalDiasEventos}</span></div>
          <div class="summary-item"><strong>Custo E</strong><span>R$ ${totalEventosValor.toFixed(2)}</span></div>
        `;
      });
    }

    function adicionarViagem(mesIdx) {
      const executivo = document.getElementById("executivo-select").value;
      if (!executivo) {
        alert("Selecione seu nome primeiro!");
        return;
      }

      const mes = meses[mesIdx];
      if (!appData.executivos[executivo].viagens[mes]) {
        appData.executivos[executivo].viagens[mes] = [];
      }

      const novaViagem = {
        estado: prompt("Estado:") || "",
        regiao: prompt("Região (Sudeste, Nordeste, Sul, Centro-Oeste, Norte):") || "",
        cidades: prompt("Cidades (separadas por vírgula):") || "",
        dataInicio: prompt("Data de Início (YYYY-MM-DD):") || "",
        dataFim: prompt("Data de Fim (YYYY-MM-DD):") || "",
        objetivo: prompt("Objetivo da viagem:") || "",
        custo: parseFloat(prompt("Custo previsto (R$):") || 0)
      };

      if (novaViagem.dataInicio && novaViagem.estado) {
        appData.executivos[executivo].viagens[mes].push(novaViagem);
        sincronizarComFirebase();
        gerarTabelasMeses();
        atualizarUI();
      }
    }

    function deletarViagem(executivo, mes, idx) {
      if (confirm("Deletar esta viagem?")) {
        appData.executivos[executivo].viagens[mes].splice(idx, 1);
        sincronizarComFirebase();
        gerarTabelasMeses();
        atualizarUI();
      }
    }

    function adicionarEvento(mesIdx) {
      const executivo = document.getElementById("executivo-select").value;
      if (!executivo) {
        alert("Selecione seu nome primeiro!");
        return;
      }

      const mes = meses[mesIdx];
      if (!appData.executivos[executivo].eventos[mes]) {
        appData.executivos[executivo].eventos[mes] = [];
      }

      const novoEvento = {
        nome: prompt("Nome do evento:") || "",
        local: prompt("Local (Cidade/Estado):") || "",
        dataInicio: prompt("Data de Início (YYYY-MM-DD):") || "",
        dataFim: prompt("Data de Fim (YYYY-MM-DD):") || "",
        investimento: prompt("Tipo de investimento (entrada, stand, etc):") || "",
        justificativa: prompt("Justificativa/Motivo:") || "",
        custo: parseFloat(prompt("Custo estimado (R$):") || 0)
      };

      if (novoEvento.nome && novoEvento.dataInicio) {
        appData.executivos[executivo].eventos[mes].push(novoEvento);
        sincronizarComFirebase();
        gerarTabelasMeses();
        atualizarUI();
      }
    }

    function deletarEvento(executivo, mes, idx) {
      if (confirm("Deletar este evento?")) {
        appData.executivos[executivo].eventos[mes].splice(idx, 1);
        sincronizarComFirebase();
        gerarTabelasMeses();
        atualizarUI();
      }
    }

    function gerarConsolidacoes() {
      let htmlMes = '<tr><th>Mês</th><th>V</th><th>E</th><th>Dias</th><th>Custo V</th><th>Custo E</th><th>Total</th><th>Orçamento</th><th>Status</th></tr>';

      meses.forEach(mes => {
        let totalViagens = 0, totalEventos = 0, totalDias = 0, custosV = 0, custosE = 0;

        Object.keys(appData.executivos).forEach(exec => {
          const viagens = appData.executivos[exec].viagens[mes] || [];
          const eventos = appData.executivos[exec].eventos[mes] || [];

          totalViagens += viagens.length;
          totalEventos += eventos.length;
          custosV += viagens.reduce((s, v) => s + parseFloat(v.custo || 0), 0);
          custosE += eventos.reduce((s, e) => s + parseFloat(e.custo || 0), 0);

          totalDias += viagens.reduce((s, v) => {
            if (v.dataFim && v.dataInicio) return s + Math.ceil((new Date(v.dataFim) - new Date(v.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
          totalDias += eventos.reduce((s, e) => {
            if (e.dataFim && e.dataInicio) return s + Math.ceil((new Date(e.dataFim) - new Date(e.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
        });

        const custoTotal = custosV + custosE;
        const orcamento = appData.orcamento.viagens + appData.orcamento.eventos;
        const status = custoTotal <= orcamento ? "🟢 OK" : custoTotal <= orcamento * 1.1 ? "🟡 Atenção" : "🔴 Acima";

        htmlMes += `<tr><td>${mes}</td><td>${totalViagens}</td><td>${totalEventos}</td><td>${totalDias}</td><td>R$ ${custosV.toFixed(2)}</td><td>R$ ${custosE.toFixed(2)}</td><td><strong>R$ ${custoTotal.toFixed(2)}</strong></td><td>R$ ${orcamento.toFixed(2)}</td><td>${status}</td></tr>`;
      });

      document.getElementById("tabela-consolidacao-mes").innerHTML = htmlMes;

      let htmlExec = '<tr><th>Executivo</th><th>Viagens</th><th>Eventos</th><th>Dias</th><th>Custo Total</th><th>Status</th></tr>';

      Object.keys(appData.executivos).forEach(exec => {
        let totalViagens = 0, totalEventos = 0, totalDias = 0, custoTotal = 0;

        meses.forEach(mes => {
          const viagens = appData.executivos[exec].viagens[mes] || [];
          const eventos = appData.executivos[exec].eventos[mes] || [];

          totalViagens += viagens.length;
          totalEventos += eventos.length;
          custoTotal += viagens.reduce((s, v) => s + parseFloat(v.custo || 0), 0);
          custoTotal += eventos.reduce((s, e) => s + parseFloat(e.custo || 0), 0);

          totalDias += viagens.reduce((s, v) => {
            if (v.dataFim && v.dataInicio) return s + Math.ceil((new Date(v.dataFim) - new Date(v.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
          totalDias += eventos.reduce((s, e) => {
            if (e.dataFim && e.dataInicio) return s + Math.ceil((new Date(e.dataFim) - new Date(e.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
        });

        const orcamentoExec = (appData.orcamento.viagens + appData.orcamento.eventos) * 6;
        const status = custoTotal <= orcamentoExec ? "🟢 OK" : custoTotal <= orcamentoExec * 1.1 ? "🟡 Atenção" : "🔴 Acima";

        htmlExec += `<tr><td>${exec}</td><td>${totalViagens}</td><td>${totalEventos}</td><td>${totalDias}</td><td><strong>R$ ${custoTotal.toFixed(2)}</strong></td><td>${status}</td></tr>`;
      });

      document.getElementById("tabela-consolidacao-exec").innerHTML = htmlExec;
      document.getElementById("orcamento-viagens").value = appData.orcamento.viagens;
      document.getElementById("orcamento-eventos").value = appData.orcamento.eventos;
    }

    let charts = {};

    function gerarDashboards() {
      const viagensPoMes = meses.map(mes => {
        let count = 0;
        Object.keys(appData.executivos).forEach(exec => {
          count += (appData.executivos[exec].viagens[mes] || []).length;
        });
        return count;
      });

      const diasForaMes = meses.map(mes => {
        let count = 0;
        Object.keys(appData.executivos).forEach(exec => {
          const viagens = appData.executivos[exec].viagens[mes] || [];
          const eventos = appData.executivos[exec].eventos[mes] || [];
          count += viagens.reduce((s, v) => {
            if (v.dataFim && v.dataInicio) return s + Math.ceil((new Date(v.dataFim) - new Date(v.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
          count += eventos.reduce((s, e) => {
            if (e.dataFim && e.dataInicio) return s + Math.ceil((new Date(e.dataFim) - new Date(e.dataInicio)) / (1000 * 60 * 60 * 24)) + 1;
            return s;
          }, 0);
        });
        return count;
      });

      const custosPoMes = meses.map(mes => {
        let custos = 0;
        Object.keys(appData.executivos).forEach(exec => {
          const viagens = appData.executivos[exec].viagens[mes] || [];
          const eventos = appData.executivos[exec].eventos[mes] || [];
          custos += viagens.reduce((s, v) => s + parseFloat(v.custo || 0), 0);
          custos += eventos.reduce((s, e) => s + parseFloat(e.custo || 0), 0);
        });
        return custos;
      });

      const participacao = Object.keys(appData.executivos).map(exec => {
        let count = 0;
        meses.forEach(mes => {
          count += (appData.executivos[exec].viagens[mes] || []).length;
        });
        return { name: exec, count };
      });

      if (charts['viagens-mes']) charts['viagens-mes'].destroy();
      const ctx1 = document.getElementById("chart-viagens-mes").getContext("2d");
      charts['viagens-mes'] = new Chart(ctx1, {
        type: "bar",
        data: {
          labels: meses,
          datasets: [{
            label: "Viagens por Mês",
            data: viagensPoMes,
            backgroundColor: "rgba(33, 128, 141, 0.8)",
            borderColor: "rgba(33, 128, 141, 1)",
            borderWidth: 1
          }]
        },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: true } } }
      });

      if (charts['participacao']) charts['participacao'].destroy();
      const ctx2 = document.getElementById("chart-participacao").getContext("2d");
      charts['participacao'] = new Chart(ctx2, {
        type: "doughnut",
        data: {
          labels: participacao.map(p => p.name),
          datasets: [{
            data: participacao.map(p => p.count),
            backgroundColor: ["#FF6384", "#36A2EB", "#FFCE56", "#4BC0C0", "#9966FF"]
          }]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });

      if (charts['dias-fora']) charts['dias-fora'].destroy();
      const ctx3 = document.getElementById("chart-dias-fora").getContext("2d");
      charts['dias-fora'] = new Chart(ctx3, {
        type: "line",
        data: {
          labels: meses,
          datasets: [{
            label: "Dias Fora",
            data: diasForaMes,
            borderColor: "rgba(33, 128, 141, 1)",
            backgroundColor: "rgba(33, 128, 141, 0.1)",
            fill: true,
            tension: 0.4
          }]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });

      if (charts['orcamento']) charts['orcamento'].destroy();
      const ctx4 = document.getElementById("chart-orcamento").getContext("2d");
      const orcamentoPoMes = meses.map(() => appData.orcamento.viagens + appData.orcamento.eventos);
      charts['orcamento'] = new Chart(ctx4, {
        type: "bar",
        data: {
          labels: meses,
          datasets: [
            {
              label: "Custos",
              data: custosPoMes,
              backgroundColor: "rgba(33, 128, 141, 0.8)"
            },
            {
              label: "Orçamento",
              data: orcamentoPoMes,
              backgroundColor: "rgba(34, 197, 94, 0.8)"
            }
          ]
        },
        options: { responsive: true, maintainAspectRatio: false }
      });
    }

    document.querySelectorAll(".nav-btn").forEach(btn => {
      btn.addEventListener("click", (e) => {
        const view = e.target.dataset.view;
        document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
        document.querySelectorAll(".view").forEach(v => v.classList.remove("active"));
        e.target.classList.add("active");
        document.getElementById(`view-${view}`).classList.add("active");
      });
    });

    document.getElementById("executivo-select").addEventListener("change", () => {
      gerarTabelasMeses();
      gerarConsolidacoes();
    });

    // Iniciar sincronização com Firebase
    carregarDadosDoFirebase();
  </script>
</body>
</html>
