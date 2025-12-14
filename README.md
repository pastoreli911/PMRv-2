# PMRv-2
Analise diaria
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Gestor de Inteligência Operacional (Equipes)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Configuração do Tailwind para fontes e cores -->
    <style>
        body {
            background-color: #1a202c; /* Dark Slate */
            color: #e2e8f0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            padding-bottom: 80px; /* Space for bottom nav */
        }
        .input-group {
            margin-bottom: 1rem;
        }
        .input-label {
            display: block;
            font-size: 0.875rem;
            color: #a0aec0;
            margin-bottom: 0.25rem;
        }
        .input-field {
            width: 100%;
            background-color: #2d3748;
            border: 1px solid #4a5568;
            color: white;
            padding: 0.75rem;
            border-radius: 0.5rem;
            font-size: 1rem;
            transition: border-color 0.2s;
        }
        .input-field:focus {
            outline: none;
            border-color: #63b3ed;
            background-color: #2d3748;
        }
        .section-title {
            color: #63b3ed;
            font-weight: bold;
            font-size: 1.1rem;
            margin-top: 1.5rem;
            margin-bottom: 0.5rem;
            border-bottom: 1px solid #4a5568;
            padding-bottom: 0.25rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .stat-card {
            background-color: #2d3748;
            border-radius: 0.5rem;
            padding: 1rem;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }
        .stat-value {
            font-size: 1.5rem;
            font-weight: bold;
            color: #fff;
        }
        .stat-label {
            font-size: 0.75rem;
            color: #a0aec0;
        }
        /* Mobile Bottom Nav */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: #2d3748;
            border-top: 1px solid #4a5568;
            display: flex;
            justify-content: space-around;
            padding: 0.75rem 0;
            z-index: 50;
        }
        .nav-item {
            color: #a0aec0;
            text-align: center;
            font-size: 0.75rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            background: none;
            border: none;
            cursor: pointer;
        }
        .nav-item.active {
            color: #63b3ed;
        }
        .nav-item i {
            font-size: 1.25rem;
        }
        .hidden { display: none; }
        
        /* Auto-calculated field style */
        .input-readonly {
            background-color: #1a202c;
            border-color: #2d3748;
            color: #fbbf24; /* Amber */
            font-weight: bold;
        }

        /* Modal Styles */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 60;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .modal-content {
            background: #2d3748;
            border-radius: 10px;
            width: 100%;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
            border: 1px solid #4a5568;
        }
        .gemini-btn {
            background: linear-gradient(90deg, #4f46e5, #9333ea);
        }
        .loading-spinner {
            border: 4px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            border-top: 4px solid #fff;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
            margin: 0 auto;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .markdown-prose p { margin-bottom: 0.8em; }
        .markdown-prose ul { list-style-type: disc; padding-left: 1.2em; margin-bottom: 0.8em; }
        .markdown-prose strong { color: #63b3ed; }

        .filter-btn {
            transition: all 0.2s;
            flex-shrink: 0; /* Prevents shrinking in flex container */
        }
        .active-filter {
            background-color: #3b82f6 !important;
            color: white !important;
        }

        /* Chart container to ensure responsiveness */
        .chart-container {
            position: relative;
            height: 40vh; /* Adjust height for visual appeal */
            width: 100%;
            margin-bottom: 2rem;
            background-color: #2d3748;
            padding: 1rem;
            border-radius: 0.5rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header class="bg-gray-800 p-4 sticky top-0 z-40 shadow-lg border-b border-gray-700 flex justify-between items-center">
        <h1 class="text-xl font-bold text-center text-blue-400 flex-1 whitespace-nowrap">
            <i class="fas fa-chart-line mr-2"></i>Gestor IA de Equipes
        </h1>
    </header>

    <!-- VIEW: LANCAMENTO (FORM) -->
    <div id="view-form" class="p-4 max-w-lg mx-auto">
        <form id="dataForm" onsubmit="handleFormSubmit(event)">
            
            <!-- Seleção de Equipe, Data e Turno -->
            <div class="section-title"><i class="fas fa-layer-group"></i> Equipe, Data e Turno</div>
            <div class="grid grid-cols-3 gap-4">
                <div class="mb-4">
                    <label class="input-label" for="equipe_id">Selecione a Equipe</label>
                    <select id="equipe_id" class="input-field" required>
                        <option value="">-- Selecione --</option>
                        <option value="A">Equipe A</option>
                        <option value="B">Equipe B</option>
                        <option value="C">Equipe C</option>
                        <option value="D">Equipe D</option>
                    </select>
                </div>
                <div class="mb-4">
                    <label class="input-label" for="data_plantao">Data do Plantão</label>
                    <input type="date" id="data_plantao" class="input-field" required>
                </div>
                <div class="mb-4">
                    <label class="input-label" for="turno">Turno</label>
                    <select id="turno" class="input-field" required>
                        <option value="">-- Selecione --</option>
                        <option value="Diurno">Diurno</option>
                        <option value="Noturno">Noturno</option>
                    </select>
                </div>
            </div>

            <!-- Grupo 1: Abordagens e Testes -->
            <div class="section-title"><i class="fas fa-users"></i> Abordagens e Testes</div>
            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="input-label">1.1 Condutores Fisc.</label>
                    <input type="number" id="condutores" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.19 Pessoas Abord.</label>
                    <input type="number" id="pessoas" class="input-field" placeholder="0">
                </div>
            </div>
            <div class="grid grid-cols-2 gap-4 mt-2">
                <div>
                    <label class="input-label">1.2 Etilômetro Ativo</label>
                    <input type="number" id="etilo_ativo" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.3 Etilômetro Passivo</label>
                    <input type="number" id="etilo_passivo" class="input-field" placeholder="0">
                </div>
            </div>

            <!-- Grupo 2: Autos de Infração (Totais) -->
            <div class="section-title"><i class="fas fa-file-invoice"></i> Totais de Multas (AI)</div>
            
            <div class="bg-gray-800 p-3 rounded-lg border border-gray-700 mb-4">
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="input-label">1.4.1 AI com Abordagem</label>
                        <input type="number" id="ai_abordagem" class="input-field" placeholder="0" oninput="calcTotals()">
                    </div>
                    <div>
                        <label class="input-label">1.4.2 AI à Revelia</label>
                        <input type="number" id="ai_revelia" class="input-field" placeholder="0" oninput="calcTotals()">
                    </div>
                </div>
                
                <!-- Total e % Abordagem -->
                <div class="grid grid-cols-2 gap-3 mt-3">
                    <div>
                        <label class="input-label text-yellow-500">1.4 Total AI (Calc)</label>
                        <input type="number" id="total_ai" class="input-field input-readonly" readonly>
                    </div>
                    <div>
                        <label class="input-label text-yellow-500">1.4.3 % Abordagem</label>
                        <input type="text" id="percentual_ai" class="input-field input-readonly" readonly>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="input-label">1.4.4 Videomonitoramento</label>
                    <input type="number" id="ai_video" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.4.5 Radar</label>
                    <input type="number" id="radar" class="input-field" placeholder="0">
                </div>
            </div>

            <!-- Grupo 3: Tipos Específicos (OBSERVATÓRIO) -->
            <div class="section-title"><i class="fas fa-list-ul"></i> Tipos Específicos (Observatório)</div>
            <div class="grid grid-cols-3 gap-3">
                <div>
                    <label class="input-label">1.5 AI 165</label>
                    <input type="number" id="ai_165" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">1.6 AI 165-A</label>
                    <input type="number" id="ai_165a" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">1.7 Moto</label>
                    <input type="number" id="ai_moto" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">1.8 Ultrapas.</label>
                    <input type="number" id="ai_ultrapassagem" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">1.9 Cinto</label>
                    <input type="number" id="ai_cinto" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">1.10 Celular</label>
                    <input type="number" id="ai_celular" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
            </div>
            
            <!-- Total Observatório e Percentual ao lado -->
            <div class="grid grid-cols-2 gap-3 mt-4">
                <div>
                    <label class="input-label text-purple-400">Total AI Observatório (Calc)</label>
                    <input type="number" id="total_ai_observatorio" class="input-field input-readonly" readonly>
                </div>
                <div>
                    <label class="input-label text-pink-400">% Obs/Total</label>
                    <input type="text" id="percentual_ai_obs" class="input-field input-readonly" readonly>
                </div>
            </div>

            <!-- Grupo 4: Sinistros/Acidentes -->
            <div class="section-title"><i class="fas fa-car-crash"></i> Sinistros e Vítimas</div>
            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="input-label">1.11 S/ Vítima</label>
                    <input type="number" id="bo_svitima" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.12 C/ Vítima</label>
                    <input type="number" id="bo_cvitima" class="input-field" placeholder="0">
                </div>
            </div>
            <div class="grid grid-cols-3 gap-3 mt-2">
                <div>
                    <label class="input-label">1.13 Leve</label>
                    <input type="number" id="vitima_leve" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.14 Grave</label>
                    <input type="number" id="vitima_grave" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.15 Fatal</label>
                    <input type="number" id="vitima_fatal" class="input-field" placeholder="0">
                </div>
            </div>

            <!-- Grupo 5: Tempos e Ocorrências -->
            <div class="section-title"><i class="fas fa-clock"></i> Tempos (Minutos)</div>
            <div class="grid grid-cols-3 gap-4">
                <!-- LINHA 1 -->
                <div>
                    <label class="input-label">1.16 Patrulha I</label>
                    <input type="number" id="tempo_patrulha_i" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">Patrulha II</label>
                    <input type="number" id="tempo_patrulha_ii" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">Op. Rádio</label>
                    <input type="number" id="tempo_radio" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <!-- LINHA 2 -->
                <div>
                    <label class="input-label">CGP</label>
                    <input type="number" id="tempo_cgp" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">Equipe Comando</label>
                    <input type="number" id="tempo_comando" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
                <div>
                    <label class="input-label">DEJEM</label>
                    <input type="number" id="tempo_dejem" class="input-field" placeholder="0" oninput="calcTotals()">
                </div>
            </div>
            
            <!-- Campo de Total Operacional (Soma de todos os campos de tempo) -->
            <div class="mt-4">
                <label class="input-label text-blue-400">1.17 Total Operacional (Calc)</label>
                <input type="number" id="tempo_total_operacional" class="input-field input-readonly" readonly>
            </div>

            <!-- Grupo 6: Outros -->
            <div class="section-title"><i class="fas fa-clipboard-list"></i> Outros Dados</div>
            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="input-label">1.20 Capturado</label>
                    <input type="number" id="procurado" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.21 Flagrante</label>
                    <input type="number" id="flagrante" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.23 ARV</label>
                    <input type="number" id="arv" class="input-field" placeholder="0">
                </div>
                <div>
                    <label class="input-label">1.24 ARD</label>
                    <input type="number" id="ard" class="input-field" placeholder="0">
                </div>
            </div>

            <!-- AI Action Button -->
            <button type="button" onclick="generateNarrative()" class="w-full gemini-btn text-white font-bold py-3 px-6 rounded-lg mt-6 shadow-lg text-lg flex justify-center items-center gap-2">
                <i class="fas fa-magic"></i> Gerar Relatório Narrativo (IA)
            </button>

            <button type="submit" class="w-full bg-blue-600 hover:bg-blue-500 text-white font-bold py-4 px-6 rounded-lg mt-4 mb-8 shadow-lg text-lg">
                <i class="fas fa-save mr-2"></i> SALVAR DADOS
            </button>
        </form>
    </div>

    <!-- VIEW: RELATORIOS (DASHBOARD) - Focado em Análise e Gráficos -->
    <div id="view-dashboard" class="hidden p-4 max-w-lg mx-auto">
        
        <h2 class="text-lg font-bold mb-4 text-blue-300"><i class="fas fa-chart-pie mr-2"></i> Relatórios de Produtividade</h2>

        <!-- Filtros de Equipe para o Dashboard -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar por Equipe:</h3>
        <div class="flex gap-2 mb-4 overflow-x-auto pb-2">
            <button onclick="filterByTeam('all', true)" class="filter-btn team-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-team="all">Todas</button>
            <button onclick="filterByTeam('A', true)" class="filter-btn team-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="A">Equipe A</button>
            <button onclick="filterByTeam('B', true)" class="filter-btn team-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="B">Equipe B</button>
            <button onclick="filterByTeam('C', true)" class="filter-btn team-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="C">Equipe C</button>
            <button onclick="filterByTeam('D', true)" class="filter-btn team-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="D">Equipe D</button>
        </div>
        
        <!-- Filtros de Turno para o Dashboard -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar por Turno:</h3>
        <div class="flex gap-2 mb-4 overflow-x-auto pb-2">
            <button onclick="filterByTurno('all', true)" class="filter-btn turno-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-turno="all">Todos</button>
            <button onclick="filterByTurno('Diurno', true)" class="filter-btn turno-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-turno="Diurno">Diurno</button>
            <button onclick="filterByTurno('Noturno', true)" class="filter-btn turno-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-turno="Noturno">Noturno</button>
        </div>


        <!-- Filtros de Período para o Dashboard -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar Período para Análise:</h3>
        <div class="flex gap-2 mb-6 overflow-x-auto pb-2">
            <button onclick="filterByPeriod('today', true)" class="filter-btn period-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-period="today">Hoje</button>
            <button onclick="filterByPeriod('week', true)" class="filter-btn period-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="week">Esta Semana</button>
            <button onclick="filterByPeriod('month', true)" class="filter-btn period-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="month">Este Mês</button>
            <button onclick="filterByPeriod('all', true)" class="filter-btn period-filter-btn-dash bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="all">Tudo</button>
        </div>

        <!-- AI Analysis Button -->
        <button onclick="analyzeStats()" class="w-full gemini-btn text-white font-bold py-3 px-6 rounded-lg mb-6 shadow-lg flex justify-center items-center gap-2">
            <i class="fas fa-brain"></i> Análise de Inteligência (IA)
        </button>

        <!-- Cards de Resumo (Totais do Filtro Atual) -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Totais no Período:</h3>
        <div class="grid grid-cols-2 gap-4 mb-6">
            <div class="stat-card border-l-4 border-blue-500">
                <span class="stat-value text-blue-400" id="dash_total_ai">0</span>
                <span class="stat-label">Total AI Geral</span>
            </div>
            <div class="stat-card border-l-4 border-purple-500">
                <span class="stat-value text-purple-400" id="dash_total_observatorio">0</span>
                <span class="stat-label">Total AI Observatório</span>
            </div>
            <div class="stat-card border-l-4 border-red-500">
                <span class="stat-value text-red-400" id="dash_total_alcoolemia">0</span>
                <span class="stat-label">Total AI Alcoolemia (165/165-A)</span>
            </div>
            <div class="stat-card border-l-4 border-green-500">
                <span class="stat-value text-green-400" id="dash_total_tempo_operacional">0</span>
                <span class="stat-label">Total Tempo Operacional (min)</span>
            </div>
        </div>

        <!-- Gráficos Dinâmicos -->
        <h3 class="text-md font-semibold mb-2 text-gray-400"><i class="fas fa-chart-bar mr-1"></i> Comparativo de Produtividade</h3>
        <div class="chart-container">
            <canvas id="aiComparisonChart"></canvas>
        </div>
        
        <!-- GRÁFICO ATUALIZADO: ANÁLISE DE ALCOOLEMIA POR EQUIPE -->
        <h3 class="text-md font-semibold mb-2 text-gray-400"><i class="fas fa-beer mr-1"></i> AI Alcoolemia (165 + 165-A) por Equipe</h3>
        <div class="chart-container">
            <canvas id="alcoolemiaChart"></canvas>
        </div>
    </div>

    <!-- VIEW: GESTÃO DE DADOS (NOVO) -->
    <div id="view-data-management" class="hidden p-4 max-w-lg mx-auto">
        <h2 class="text-lg font-bold mb-4 text-blue-300"><i class="fas fa-database mr-2"></i> Gestão de Dados e Histórico</h2>

        <!-- Filtros de Equipe -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar por Equipe:</h3>
        <div class="flex gap-2 mb-4 overflow-x-auto pb-2">
            <button onclick="filterByTeam('all', true)" class="filter-btn team-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-team="all">Todas</button>
            <button onclick="filterByTeam('A', true)" class="filter-btn team-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="A">Equipe A</button>
            <button onclick="filterByTeam('B', true)" class="filter-btn team-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="B">Equipe B</button>
            <button onclick="filterByTeam('C', true)" class="filter-btn team-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="C">Equipe C</button>
            <button onclick="filterByTeam('D', true)" class="filter-btn team-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-team="D">Equipe D</button>
        </div>

        <!-- Filtros de Turno -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar por Turno:</h3>
        <div class="flex gap-2 mb-4 overflow-x-auto pb-2">
            <button onclick="filterByTurno('all', true)" class="filter-btn turno-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-turno="all">Todos</button>
            <button onclick="filterByTurno('Diurno', true)" class="filter-btn turno-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-turno="Diurno">Diurno</button>
            <button onclick="filterByTurno('Noturno', true)" class="filter-btn turno-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-turno="Noturno">Noturno</button>
        </div>

        <!-- Filtros de Período (Repetidos para a Gestão de Dados) -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Filtrar por Período:</h3>
        <div class="flex gap-2 mb-6 overflow-x-auto pb-2">
            <button onclick="filterByPeriod('today', true)" class="filter-btn period-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap active-filter ring-2 ring-blue-500" data-period="today">Hoje</button>
            <button onclick="filterByPeriod('week', true)" class="filter-btn period-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="week">Esta Semana</button>
            <button onclick="filterByPeriod('month', true)" class="filter-btn period-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="month">Este Mês</button>
            <button onclick="filterByPeriod('all', true)" class="filter-btn period-filter-btn-data bg-gray-700 text-gray-300 px-4 py-2 rounded-full text-sm whitespace-nowrap" data-period="all">Tudo</button>
        </div>

        <!-- Tabela Simplificada -->
        <h3 class="text-md font-semibold mb-2 text-gray-400">Registros Encontrados:</h3>
        <div class="overflow-x-auto bg-gray-800 rounded-lg shadow">
            <table class="w-full text-sm text-left text-gray-400">
                <thead class="text-xs uppercase bg-gray-700 text-gray-300">
                    <tr>
                        <th class="px-4 py-3">Data</th>
                        <th class="px-4 py-3">Equipe</th>
                        <th class="px-4 py-3">Turno</th>
                        <th class="px-4 py-3">AI Obs.</th>
                        <th class="px-4 py-3">165/165-A</th>
                        <th class="px-4 py-3 text-center">Ações</th>
                    </tr>
                </thead>
                <tbody id="history-table-body">
                    <!-- Linhas geradas via JS -->
                </tbody>
            </table>
        </div>

        <button onclick="exportCSV()" class="mt-6 w-full bg-green-700 hover:bg-green-600 text-white font-bold py-3 px-4 rounded-lg">
            <i class="fas fa-file-csv mr-2"></i> Exportar CSV
        </button>
        
        <button onclick="clearAllDataWithAuth()" class="mt-4 w-full bg-red-900 hover:bg-red-800 text-red-200 text-xs py-2 px-4 rounded border border-red-800">
            <i class="fas fa-user-lock mr-2"></i> Limpar Todos os Dados (Senha Obrigatória)
        </button>
    </div>


    <!-- AI Modal -->
    <div id="ai-modal" class="modal-overlay hidden">
        <div class="modal-content p-6">
            <div class="flex justify-between items-center mb-4 border-b border-gray-600 pb-2">
                <h3 class="text-lg font-bold text-white"><i class="fas fa-robot mr-2 text-purple-400"></i>Assistente Gemini</h3>
                <button onclick="closeModal()" class="text-gray-400 hover:text-white"><i class="fas fa-times"></i></button>
            </div>
            
            <div id="modal-loading" class="text-center py-8 hidden">
                <div class="loading-spinner mb-4"></div>
                <p class="text-gray-300 animate-pulse">Consultando Inteligência...</p>
            </div>

            <div id="modal-result" class="text-gray-200 text-sm markdown-prose">
                <!-- Result goes here -->
            </div>

            <div class="mt-6 flex gap-2">
                <button onclick="copyModalText()" class="flex-1 bg-blue-600 hover:bg-blue-500 text-white py-2 rounded">
                    <i class="fas fa-copy mr-1"></i> Copiar
                </button>
                <button onclick="closeModal()" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white py-2 rounded">
                    Fechar
                </button>
            </div>
        </div>
    </div>

    <!-- Bottom Navigation -->
    <nav class="bottom-nav">
        <button class="nav-item active" onclick="switchView('form')">
            <i class="fas fa-pen-square"></i>
            <span>Lançar</span>
        </button>
        <button class="nav-item" onclick="switchView('dashboard')">
            <i class="fas fa-chart-pie"></i>
            <span>Relatórios</span>
        </button>
        <button class="nav-item" onclick="switchView('data_management')">
            <i class="fas fa-database"></i>
            <span>Gestão de Dados</span>
        </button>
    </nav>

    <script>
        // NOTE: The API key is left empty and will be provided by the runtime environment for the fetch call.
        const apiKey = ""; 
        const REQUIRED_PASSWORD = '3360';
        let passwordCallback = null;

        // Variáveis globais de estado
        let dbData = [];
        let currentFilteredData = [];
        let activeTeamFilter = 'all';
        let activePeriodFilter = 'today';
        let activeTurnoFilter = 'all'; 
        let aiChartInstance = null;
        let alcoolemiaChartInstance = null; 
        const TEAM_COLORS = {
            'A': 'rgba(99, 102, 241, 0.8)', // Indigo
            'B': 'rgba(16, 185, 129, 0.8)', // Emerald
            'C': 'rgba(239, 68, 68, 0.8)',  // Red
            'D': 'rgba(251, 191, 36, 0.8)', // Amber
        };
        const ALCOOLEMIA_COLOR = 'rgba(239, 68, 68, 0.8)'; 

        // --- INICIALIZAÇÃO E CONTROLE DE ESTADO ---
        document.addEventListener('DOMContentLoaded', () => {
            document.getElementById('data_plantao').valueAsDate = new Date();
            loadData();
            calcTotals(); // Calcula totais iniciais no formulário
            
            // Inicializa os filtros no DOM para que a classe active-filter seja definida
            filterByTeam(activeTeamFilter, false);
            filterByPeriod(activePeriodFilter, false);
            filterByTurno(activeTurnoFilter, false);
            applyFilters();
        });

        // Armazenamento de dados (usando localStorage para este exemplo)
        function saveToStorage() {
            localStorage.setItem('policeData', JSON.stringify(dbData));
        }

        function loadData() {
            const stored = localStorage.getItem('policeData');
            if(stored) dbData = JSON.parse(stored);
        }

        // Navegação entre abas
        function switchView(viewName) {
            document.querySelectorAll('.bottom-nav .nav-item').forEach(el => el.classList.remove('active'));
            
            document.getElementById('view-form').classList.add('hidden');
            document.getElementById('view-dashboard').classList.add('hidden');
            document.getElementById('view-data-management').classList.add('hidden');

            if(viewName === 'form') {
                document.getElementById('view-form').classList.remove('hidden');
                document.querySelector('.bottom-nav button:nth-child(1)').classList.add('active');
            } else if (viewName === 'dashboard') {
                document.getElementById('view-dashboard').classList.remove('hidden');
                document.querySelector('.bottom-nav button:nth-child(2)').classList.add('active');
                applyFilters(); // Aplica filtros para atualizar o dashboard
            } else if (viewName === 'data_management') {
                document.getElementById('view-data-management').classList.remove('hidden');
                document.querySelector('.bottom-nav button:nth-child(3)').classList.add('active');
                applyFilters(); // Aplica filtros para atualizar a tabela
            }
            window.scrollTo(0,0);
        }

        // Cálculos Automáticos no Formulário
        function calcTotals() {
            // --- CÁLCULOS DE AI ---
            const abordagem = parseInt(document.getElementById('ai_abordagem').value) || 0;
            const revelia = parseInt(document.getElementById('ai_revelia').value) || 0;
            const total = abordagem + revelia;
            document.getElementById('total_ai').value = total;

            let percent = 0;
            if (total > 0) {
                // Cálculo de percentual de AI por abordagem em relação ao total (ITEM 1.4.3)
                percent = (abordagem / total) * 100;
            }
            document.getElementById('percentual_ai').value = percent.toFixed(1) + '%';
            
            // CÁLCULO: Total AI Observatório
            const ai_165 = parseInt(document.getElementById('ai_165').value) || 0;
            const ai_165a = parseInt(document.getElementById('ai_165a').value) || 0;
            const ai_moto = parseInt(document.getElementById('ai_moto').value) || 0;
            const ai_ultrapassagem = parseInt(document.getElementById('ai_ultrapassagem').value) || 0;
            const ai_cinto = parseInt(document.getElementById('ai_cinto').value) || 0;
            const ai_celular = parseInt(document.getElementById('ai_celular').value) || 0;

            const totalObservatorio = ai_165 + ai_165a + ai_moto + ai_ultrapassagem + ai_cinto + ai_celular;
            document.getElementById('total_ai_observatorio').value = totalObservatorio;
            
            // NOVO CÁLCULO: Percentual de AI Observatório em relação ao Total AI
            let percentObs = 0;
            if (total > 0) {
                percentObs = (totalObservatorio / total) * 100;
            }
            document.getElementById('percentual_ai_obs').value = percentObs.toFixed(1) + '%';

            // --- CÁLCULOS DE TEMPO ---
            const tempo_pi = parseInt(document.getElementById('tempo_patrulha_i').value) || 0;
            const tempo_pii = parseInt(document.getElementById('tempo_patrulha_ii').value) || 0;
            const tempo_radio = parseInt(document.getElementById('tempo_radio').value) || 0;
            const tempo_cgp = parseInt(document.getElementById('tempo_cgp').value) || 0;
            const tempo_comando = parseInt(document.getElementById('tempo_comando').value) || 0;
            const tempo_dejem = parseInt(document.getElementById('tempo_dejem').value) || 0;

            const totalOperacional = tempo_pi + tempo_pii + tempo_radio + tempo_cgp + tempo_comando + tempo_dejem;
            document.getElementById('tempo_total_operacional').value = totalOperacional;
        }

        // Processamento do Formulário
        function handleFormSubmit(event) {
            event.preventDefault();

            // Coleta e validação dos dados (simplificada)
            const team = document.getElementById('equipe_id').value;
            const dateStr = document.getElementById('data_plantao').value;
            const turno = document.getElementById('turno').value;

            if (!team || !dateStr || !turno) { 
                 showModal("Erro de Validação", "<p class='text-red-400'>Por favor, preencha a Equipe, a Data e o Turno do Plantão.</p>");
                 return;
            }

            const newEntry = {
                id: Date.now(),
                equipe_id: team,
                data_plantao: dateStr,
                turno: turno,
                condutores: parseInt(document.getElementById('condutores').value) || 0,
                pessoas: parseInt(document.getElementById('pessoas').value) || 0,
                etilo_ativo: parseInt(document.getElementById('etilo_ativo').value) || 0,
                etilo_passivo: parseInt(document.getElementById('etilo_passivo').value) || 0,
                ai_abordagem: parseInt(document.getElementById('ai_abordagem').value) || 0,
                ai_revelia: parseInt(document.getElementById('ai_revelia').value) || 0,
                total_ai: parseInt(document.getElementById('total_ai').value) || 0,
                ai_video: parseInt(document.getElementById('ai_video').value) || 0,
                radar: parseInt(document.getElementById('radar').value) || 0,
                ai_165: parseInt(document.getElementById('ai_165').value) || 0,
                ai_165a: parseInt(document.getElementById('ai_165a').value) || 0,
                ai_moto: parseInt(document.getElementById('ai_moto').value) || 0,
                ai_ultrapassagem: parseInt(document.getElementById('ai_ultrapassagem').value) || 0,
                ai_cinto: parseInt(document.getElementById('ai_cinto').value) || 0,
                ai_celular: parseInt(document.getElementById('ai_celular').value) || 0,
                total_ai_observatorio: parseInt(document.getElementById('total_ai_observatorio').value) || 0,
                percentual_ai_obs: parseFloat(document.getElementById('percentual_ai_obs').value.replace('%', '')) || 0, 
                bo_svitima: parseInt(document.getElementById('bo_svitima').value) || 0,
                bo_cvitima: parseInt(document.getElementById('bo_cvitima').value) || 0,
                vitima_leve: parseInt(document.getElementById('vitima_leve').value) || 0,
                vitima_grave: parseInt(document.getElementById('vitima_grave').value) || 0,
                vitima_fatal: parseInt(document.getElementById('vitima_fatal').value) || 0,
                tempo_patrulha_i: parseInt(document.getElementById('tempo_patrulha_i').value) || 0,
                tempo_patrulha_ii: parseInt(document.getElementById('tempo_patrulha_ii').value) || 0,
                tempo_radio: parseInt(document.getElementById('tempo_radio').value) || 0,
                tempo_cgp: parseInt(document.getElementById('tempo_cgp').value) || 0,
                tempo_comando: parseInt(document.getElementById('tempo_comando').value) || 0,
                tempo_dejem: parseInt(document.getElementById('tempo_dejem').value) || 0,
                tempo_total_operacional: parseInt(document.getElementById('tempo_total_operacional').value) || 0, 
                procurado: parseInt(document.getElementById('procurado').value) || 0,
                flagrante: parseInt(document.getElementById('flagrante').value) || 0,
                arv: parseInt(document.getElementById('arv').value) || 0,
                ard: parseInt(document.getElementById('ard').value) || 0,
            };

            // Adiciona ou substitui entrada
            const existingIndex = dbData.findIndex(d => d.equipe_id === team && d.data_plantao === dateStr && d.turno === turno); 
            if (existingIndex > -1) {
                newEntry.id = dbData[existingIndex].id; // Mantém o ID original
                dbData[existingIndex] = newEntry;
                showModal("Sucesso", "<p class='text-green-400'>Dados da Equipe " + team + " (" + turno + ") para " + dateStr + " atualizados com sucesso!</p>");
            } else {
                dbData.push(newEntry);
                showModal("Sucesso", "<p class='text-green-400'>Novos dados salvos com sucesso!</p>");
            }

            saveToStorage();
            document.getElementById('dataForm').reset();
            document.getElementById('data_plantao').valueAsDate = new Date(); // Reset data
            calcTotals(); // Limpa totais
            applyFilters(); // Atualiza as tabelas/dashboards
        }

        function deleteEntry(id) {
            dbData = dbData.filter(d => d.id !== id);
            saveToStorage();
            applyFilters();
            showModal("Excluído", "<p class='text-yellow-400'>Registro excluído com sucesso.</p>");
        }

        // Requere senha para limpar todos os dados
        function clearAllDataWithAuth() {
            const confirmAction = () => {
                const clearAll = () => {
                    localStorage.removeItem('policeData');
                    dbData = [];
                    applyFilters();
                    showModal("Limpeza Concluída", "<p class='text-yellow-400'>Todos os dados foram apagados.</p>");
                }
                showCustomConfirmation("Tem certeza?", "ATENÇÃO: Você deseja APAGAR TODOS OS DADOS SALVOS? Esta ação é irreversível.", clearAll);
            };
            showPasswordModal("Acesso Restrito", "Para apagar TODOS os dados, digite a senha de gestão.", confirmAction);
        }

        // Função para deletar com autenticação
        function deleteEntryWithAuth(id) {
            const callback = () => deleteEntry(id);
            showPasswordModal("Acesso Restrito", "Para excluir este registro, digite a senha de gestão.", callback);
        }

        // Função para editar com autenticação
        function editEntryWithAuth(id) {
            const entry = dbData.find(d => d.id === id);
            if (!entry) {
                showModal("Erro", "Registro não encontrado.");
                return;
            }
            
            const callback = () => {
                // Preenche o formulário
                document.getElementById('equipe_id').value = entry.equipe_id;
                document.getElementById('data_plantao').value = entry.data_plantao;
                document.getElementById('turno').value = entry.turno;

                // Preenche todos os campos (simplificado)
                // Os campos de cálculo (total_ai, total_ai_observatorio, etc) serão preenchidos via calcTotals()
                Object.keys(entry).forEach(key => {
                    const el = document.getElementById(key);
                    if (el && key !== 'id' && !el.classList.contains('input-readonly')) {
                        el.value = entry[key];
                    }
                });

                calcTotals(); // Recalcula totais

                // Muda para a aba de lançamento
                switchView('form');
                showModal("Modo Edição", `<p class='text-blue-400'>Dados da Equipe ${entry.equipe_id} para ${entry.data_plantao} carregados. Salve o formulário para atualizar.</p>`);
            };

            showPasswordModal("Acesso Restrito", "Para editar este registro, digite a senha de gestão.", callback);
        }

        function showCustomConfirmation(title, message, onConfirm) {
            const modal = document.getElementById('ai-modal');
            const resultDiv = document.getElementById('modal-result');
            const buttonContainer = document.querySelector('#ai-modal .mt-6');

            document.querySelector('#ai-modal .modal-content h3').textContent = title;
            document.getElementById('modal-loading').classList.add('hidden');
            
            resultDiv.innerHTML = `<p class="text-yellow-400">${message}</p>`;

            document.querySelector('#ai-modal button:nth-child(1)').classList.add('hidden');
            document.querySelector('#ai-modal button:nth-child(2)').classList.add('hidden');

            buttonContainer.innerHTML = `
                <button id="btn-cancel" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white py-2 rounded">Cancelar</button>
                <button id="btn-confirm" class="flex-1 bg-red-700 hover:bg-red-600 text-white py-2 rounded">Confirmar Exclusão</button>
            `;

            document.getElementById('btn-cancel').onclick = () => closeModal(true);
            document.getElementById('btn-confirm').onclick = () => {
                onConfirm();
                closeModal(true);
            };

            modal.classList.remove('hidden');
        }

        // Função para mostrar o modal de senha
        function showPasswordModal(title, message, callback) {
            passwordCallback = callback;

            const modal = document.getElementById('ai-modal');
            const resultDiv = document.getElementById('modal-result');
            const buttonContainer = document.querySelector('#ai-modal .mt-6');
            
            openModal(true); // Abre o modal, mas força a reconfiguração dos botões

            document.querySelector('#ai-modal .modal-content h3').textContent = title;
            document.getElementById('modal-loading').classList.add('hidden');
            
            // Conteúdo: Mensagem + Campo de Senha
            resultDiv.innerHTML = `
                <p class="text-yellow-400 mb-4">${message}</p>
                <input type="password" id="password-input" class="input-field w-full text-center" placeholder="Senha de gestão" />
                <p id="password-error" class="text-red-400 mt-2 hidden">Senha incorreta!</p>
            `;

            // Oculta botões padrão de IA
            document.querySelector('#ai-modal button:nth-child(1)').classList.add('hidden');
            document.querySelector('#ai-modal button:nth-child(2)').classList.add('hidden');

            // Cria e insere botões de Confirmação/Cancelamento para a senha
            buttonContainer.innerHTML = `
                <button id="btn-cancel-pass" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white py-2 rounded">Cancelar</button>
                <button id="btn-confirm-pass" class="flex-1 bg-red-700 hover:bg-red-600 text-white py-2 rounded">Confirmar</button>
            `;

            document.getElementById('btn-cancel-pass').onclick = () => closeModal(true);
            document.getElementById('btn-confirm-pass').onclick = attemptPasswordCheck;
            document.getElementById('password-input').addEventListener('keypress', (e) => {
                if (e.key === 'Enter') attemptPasswordCheck();
            });

            modal.classList.remove('hidden');
            document.getElementById('password-input').focus();
        }

        function attemptPasswordCheck() {
            const input = document.getElementById('password-input').value;
            const errorMsg = document.getElementById('password-error');

            if (input === REQUIRED_PASSWORD) {
                errorMsg.classList.add('hidden');
                closeModal(true); // Fecha o modal e reseta os botões
                if (passwordCallback) {
                    passwordCallback(); // Executa a ação
                    passwordCallback = null;
                }
            } else {
                errorMsg.classList.remove('hidden');
                document.getElementById('password-input').value = '';
                document.getElementById('password-input').focus();
            }
        }

        function openModal(isPasswordModal = false) {
            const modal = document.getElementById('ai-modal');
            if (!isPasswordModal) {
                // Configuração padrão para modal de IA/Texto
                document.querySelector('#ai-modal .modal-content h3').textContent = 'Assistente Gemini';
                document.querySelector('#ai-modal button:nth-child(1)').classList.remove('hidden');
                document.querySelector('#ai-modal button:nth-child(2)').classList.remove('hidden');
                 const buttonContainer = document.querySelector('#ai-modal .mt-6');
                buttonContainer.innerHTML = `
                    <button onclick="copyModalText()" class="flex-1 bg-blue-600 hover:bg-blue-500 text-white py-2 rounded">
                        <i class="fas fa-copy mr-1"></i> Copiar
                    </button>
                    <button onclick="closeModal()" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white py-2 rounded">
                        Fechar
                    </button>
                `;
            }

            document.getElementById('modal-loading').classList.remove('hidden');
            document.getElementById('modal-result').innerHTML = '';
            modal.classList.remove('hidden');
        }

        // Fecha o modal e, se for o modo de confirmação (forceReset=true), reverte os botões.
        function closeModal(forceReset = false) {
            document.getElementById('ai-modal').classList.add('hidden');
            if (forceReset) {
                 const buttonContainer = document.querySelector('#ai-modal .mt-6');
                buttonContainer.innerHTML = `
                    <button onclick="copyModalText()" class="flex-1 bg-blue-600 hover:bg-blue-500 text-white py-2 rounded">
                        <i class="fas fa-copy mr-1"></i> Copiar
                    </button>
                    <button onclick="closeModal()" class="flex-1 bg-gray-600 hover:bg-gray-500 text-white py-2 rounded">
                        Fechar
                    </button>
                `;
                 document.querySelector('#ai-modal button:nth-child(1)').classList.remove('hidden');
                 document.querySelector('#ai-modal button:nth-child(2)').classList.remove('hidden');
            }
        }


        // Função para mostrar o modal em modo de texto (para mensagens de status e erro)
        function showModal(title, content) {
            openModal(); // Abre em modo normal
            document.getElementById('modal-loading').classList.add('hidden');
            document.querySelector('#ai-modal .modal-content h3').textContent = title;
            document.getElementById('modal-result').innerHTML = content;
        }


        // --- FILTROS E PROCESSAMENTO DE DADOS ---

        function getDates(period) {
            const today = new Date();
            today.setHours(0, 0, 0, 0);
            let startDate = null;
            let endDate = new Date(today.getTime());
            endDate.setDate(endDate.getDate() + 1); // Fim de hoje

            if (period === 'today') {
                startDate = today;
            } else if (period === 'week') {
                const day = today.getDay(); // 0 (Domingo) a 6 (Sábado)
                startDate = new Date(today);
                startDate.setDate(today.getDate() - day); // Início do domingo
            } else if (period === 'month') {
                startDate = new Date(today.getFullYear(), today.getMonth(), 1); // Início do mês
            }
            
            return { startDate, endDate };
        }

        function applyFilters() {
            let filtered = dbData;
            
            // 1. Filtrar por Equipe
            if (activeTeamFilter !== 'all') {
                filtered = filtered.filter(d => d.equipe_id === activeTeamFilter);
            }

            // 2. Filtrar por Turno
            if (activeTurnoFilter !== 'all') {
                filtered = filtered.filter(d => d.turno === activeTurnoFilter);
            }

            // 3. Filtrar por Período
            if (activePeriodFilter !== 'all') {
                const { startDate, endDate } = getDates(activePeriodFilter);
                
                filtered = filtered.filter(d => {
                    // Adiciona 'T00:00:00' para garantir que a data seja interpretada como UTC para comparação correta
                    const dataPlantao = new Date(d.data_plantao + 'T00:00:00'); 
                    return dataPlantao >= startDate && dataPlantao < endDate;
                });
            }

            currentFilteredData = filtered;
            updateDashboard();
            updateDataManagementTable();
        }

        function filterByTeam(team, shouldApply = true) {
            activeTeamFilter = team;
            // Atualiza botões nos dois painéis
            document.querySelectorAll('.team-filter-btn-dash').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.team === team) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
             document.querySelectorAll('.team-filter-btn-data').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.team === team) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
            if (shouldApply) applyFilters();
        }

        function filterByPeriod(period, shouldApply = true) {
            activePeriodFilter = period;
            // Atualiza botões nos dois painéis
            document.querySelectorAll('.period-filter-btn-dash').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.period === period) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
             document.querySelectorAll('.period-filter-btn-data').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.period === period) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
            if (shouldApply) applyFilters();
        }
        
        function filterByTurno(turno, shouldApply = true) {
            activeTurnoFilter = turno;
            // Atualiza botões nos dois painéis
            document.querySelectorAll('.turno-filter-btn-dash').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.turno === turno) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
            document.querySelectorAll('.turno-filter-btn-data').forEach(btn => {
                btn.classList.remove('active-filter', 'ring-2', 'ring-blue-500');
                if (btn.dataset.turno === turno) {
                    btn.classList.add('active-filter', 'ring-2', 'ring-blue-500');
                }
            });
            if (shouldApply) applyFilters();
        }


        // --- ATUALIZAÇÃO DO DASHBOARD ---

        function updateDashboard() {
            const data = currentFilteredData;

            // 1. Calcular Totais
            const summary = data.reduce((acc, curr) => {
                acc.total_ai += curr.total_ai;
                acc.total_observatorio += curr.total_ai_observatorio; 
                acc.total_alcoolemia += curr.ai_165 + curr.ai_165a; 
                acc.total_tempo_operacional += curr.tempo_total_operacional; 
                return acc;
            }, { total_ai: 0, total_observatorio: 0, total_alcoolemia: 0, total_tempo_operacional: 0 });

            document.getElementById('dash_total_ai').textContent = summary.total_ai.toLocaleString('pt-BR');
            document.getElementById('dash_total_observatorio').textContent = summary.total_observatorio.toLocaleString('pt-BR');
            document.getElementById('dash_total_alcoolemia').textContent = summary.total_alcoolemia.toLocaleString('pt-BR'); 
            document.getElementById('dash_total_tempo_operacional').textContent = summary.total_tempo_operacional.toLocaleString('pt-BR'); 

            // 2. Atualizar Gráficos (Apenas se estivermos no painel de relatórios)
            if (document.getElementById('view-dashboard').classList.contains('hidden') === false) {
                 updateCharts(data);
            }
        }

        // --- ATUALIZAÇÃO DA TABELA DE GESTÃO DE DADOS ---
        function updateDataManagementTable() {
            const data = currentFilteredData;
            const tableBody = document.getElementById('history-table-body');
            tableBody.innerHTML = '';

            data.sort((a, b) => new Date(b.data_plantao) - new Date(a.data_plantao)).forEach(d => {
                const row = tableBody.insertRow();
                row.className = 'border-b border-gray-700 hover:bg-gray-700';
                
                // Formatação da Data (DD/MM/AAAA)
                const dateParts = d.data_plantao.split('-');
                const formattedDate = dateParts.length === 3 ? `${dateParts[2]}/${dateParts[1]}/${dateParts[0]}` : d.data_plantao;

                row.insertCell().textContent = formattedDate;
                row.insertCell().textContent = d.equipe_id;
                row.insertCell().textContent = d.turno; 
                row.insertCell().textContent = d.total_ai_observatorio;
                row.insertCell().textContent = d.ai_165 + d.ai_165a; 
                
                const actionCell = row.insertCell();
                actionCell.className = 'text-center whitespace-nowrap';
                actionCell.innerHTML = `
                    <button onclick="editEntryWithAuth(${d.id})" class="text-blue-500 hover:text-blue-400 p-1 mr-2" title="Editar com Senha">
                        <i class="fas fa-edit"></i>
                    </button>
                    <button onclick="deleteEntryWithAuth(${d.id})" class="text-red-500 hover:text-red-400 p-1" title="Excluir com Senha">
                        <i class="fas fa-trash-alt"></i>
                    </button>
                `;
            });
        }


        function updateCharts(data) {
            // Agrupar dados por Equipe
            const teamStats = data.reduce((acc, curr) => {
                const team = curr.equipe_id;
                if (!acc[team]) {
                    acc[team] = { total_ai: 0, total_observatorio: 0, ai_165: 0, ai_165a: 0, total_alcoolemia: 0 };
                }
                acc[team].total_ai += curr.total_ai;
                acc[team].total_observatorio += curr.total_ai_observatorio;
                acc[team].ai_165 += curr.ai_165;
                acc[team].ai_165a += curr.ai_165a;
                acc[team].total_alcoolemia += curr.ai_165 + curr.ai_165a;
                return acc;
            }, {});

            // Filtra as equipes que tiveram algum dado
            const teams = Object.keys(teamStats).sort();
            const totalAIs = teams.map(t => teamStats[t].total_ai);
            const totalObservatorio = teams.map(t => teamStats[t].total_observatorio);
            const alcoolemiaTotals = teams.map(t => teamStats[t].total_alcoolemia);
            // const colors = teams.map(t => TEAM_COLORS[t]); // Não usado diretamente, mas mantido

            // GRÁFICO 1: Comparativo de AI (Geral vs Observatório)
            const aiCtx = document.getElementById('aiComparisonChart').getContext('2d');
            if (aiChartInstance) aiChartInstance.destroy();
            aiChartInstance = new Chart(aiCtx, {
                type: 'bar',
                data: {
                    labels: teams.map(t => `Equipe ${t}`),
                    datasets: [
                        {
                            label: 'Total AI Geral',
                            data: totalAIs,
                            backgroundColor: teams.map(t => TEAM_COLORS[t].replace('0.8', '0.5')),
                            borderColor: teams.map(t => TEAM_COLORS[t]),
                            borderWidth: 1,
                        },
                        {
                            label: 'AI Observatório (Alto Risco)',
                            data: totalObservatorio,
                            backgroundColor: teams.map(t => '#9333ea'), // Roxo constante
                            borderColor: '#a78bfa',
                            borderWidth: 1,
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { labels: { color: '#a0aec0' } },
                        title: { display: true, text: 'AI Geral vs AI Observatório (por Equipe)', color: '#63b3ed' }
                    },
                    scales: {
                        y: { beginAtZero: true, ticks: { color: '#a0aec0' }, grid: { color: '#4a5568' } },
                        x: { ticks: { color: '#a0aec0' }, grid: { color: '#4a5568' } }
                    }
                }
            });

            // GRÁFICO 2: Comparativo de AI Alcoolemia (165 + 165-A) por Equipe
            const alcoolemiaCtx = document.getElementById('alcoolemiaChart').getContext('2d');
            if (alcoolemiaChartInstance) alcoolemiaChartInstance.destroy();

            let datasets = [];
            let alcoolemiaLabels = [];
            let chartTitle = '';

            if(activeTeamFilter !== 'all' && teams.length === 1) {
                // Se estiver filtrado por uma única equipe, mostrar a distribuição interna (165 vs 165-A)
                const team = teams[0];
                const ai_165 = teamStats[team].ai_165;
                const ai_165a = teamStats[team].ai_165a;
                
                alcoolemiaLabels = ['Art. 165 (Embriaguez)', 'Art. 165-A (Recusa)'];
                chartTitle = `Distribuição AI 165 vs 165-A (Equipe ${team} - ${activePeriodFilter})`;

                datasets.push({
                    label: 'Autuações',
                    data: [ai_165, ai_165a],
                    backgroundColor: ['rgba(255, 99, 132, 0.8)', 'rgba(255, 205, 86, 0.8)'],
                    borderColor: ['rgba(255, 99, 132, 1)', 'rgba(255, 205, 86, 1)'],
                    borderWidth: 1,
                });
            } else {
                // Comparação entre todas as equipes no filtro
                alcoolemiaLabels = teams.map(t => `Equipe ${t}`);
                chartTitle = 'Comparativo AI Alcoolemia (165 + 165-A) por Equipe';

                const alcoolemiaDataset = {
                    label: 'AI Alcoolemia (165 + 165-A)',
                    data: alcoolemiaTotals,
                    backgroundColor: teams.map(() => ALCOOLEMIA_COLOR), 
                    borderColor: 'rgba(239, 68, 68, 1)',
                    borderWidth: 1,
                };
                datasets.push(alcoolemiaDataset);
            }

            alcoolemiaChartInstance = new Chart(alcoolemiaCtx, {
                type: 'bar',
                data: {
                    labels: alcoolemiaLabels,
                    datasets: datasets
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { 
                            position: 'top',
                            labels: { color: '#a0aec0' } 
                        },
                        title: { 
                            display: true, 
                            text: chartTitle, 
                            color: '#e2e8f0' 
                        }
                    },
                    scales: {
                        y: { beginAtZero: true, ticks: { color: '#a0aec0' }, grid: { color: '#4a5568' } },
                        x: { ticks: { color: '#a0aec0' }, grid: { color: '#4a5568' } }
                    }
                }
            });
        }

        // --- FUNÇÕES GEMINI AI (Inalteradas, mas essenciais) ---

        async function copyModalText() {
            const textToCopy = document.getElementById('modal-result').innerText;
            try {
                // Usa document.execCommand('copy') como fallback para ambientes restritos
                const tempTextArea = document.createElement('textarea');
                tempTextArea.value = textToCopy;
                document.body.appendChild(tempTextArea);
                tempTextArea.select();
                document.execCommand('copy');
                document.body.removeChild(tempTextArea);
                showModal("Copiado!", "<p class='text-green-400'>Texto do relatório copiado para a área de transferência.</p>");
            } catch (err) {
                showModal("Erro ao Copiar", "<p class='text-red-400'>Não foi possível copiar o texto. Tente selecionar manualmente.</p>");
            }
        }

        async function callGemini(prompt) {
            // Implementação do Exponential Backoff para robustez
            for (let i = 0; i < 3; i++) { // Tenta até 3 vezes
                try {
                    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
                    const payload = {
                        contents: [{ parts: [{ text: prompt }] }],
                        systemInstruction: { parts: [{ text: "Atue como um analista de inteligência operacional, fornecendo resumos e análises diretas e profissionais sobre os dados de produtividade de patrulha." }] }
                    };

                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) throw new Error('Erro HTTP na API Gemini: ' + response.statusText);

                    const data = await response.json();
                    return data.candidates?.[0]?.content?.parts?.[0]?.text || "Não foi possível gerar resposta da IA.";

                } catch (error) {
                    if (i < 2) { // Não espera no último erro
                        const delay = Math.pow(2, i) * 1000; // 1s, 2s, 4s
                        await new Promise(resolve => setTimeout(resolve, delay));
                        console.log(`Tentando novamente em ${delay / 1000}s...`);
                    } else {
                        console.error("Erro final no Gemini:", error);
                        return `Erro ao conectar com a IA após múltiplas tentativas. (Detalhes: ${error.message})`;
                    }
                }
            }
        }

        async function generateNarrative() {
            // Coletar dados do form
            const d = {
                team: document.getElementById('equipe_id').value,
                data: document.getElementById('data_plantao').value,
                turno: document.getElementById('turno').value, 
                condutores: document.getElementById('condutores').value || 0,
                pessoas: document.getElementById('pessoas').value || 0,
                total_ai: document.getElementById('total_ai').value || 0,
                total_observatorio: document.getElementById('total_ai_observatorio').value || 0,
                ai_video: document.getElementById('ai_video').value || 0,
                ai_165: document.getElementById('ai_165').value || 0,
                ai_165a: document.getElementById('ai_165a').value || 0,
                ai_celular: document.getElementById('ai_celular').value || 0,
                ai_cinto: document.getElementById('ai_cinto').value || 0,
                acidentes: (parseInt(document.getElementById('bo_svitima').value || 0) + parseInt(document.getElementById('bo_cvitima').value || 0)) || 0,
                vitima_grave: (parseInt(document.getElementById('vitima_grave').value || 0) + parseInt(document.getElementById('vitima_fatal').value || 0)) || 0,
                tempo_total_operacional: document.getElementById('tempo_total_operacional').value || 0 
            };

            if (!d.team || !d.turno) {
                showModal("Erro de Validação", "<p class='text-red-400'>Por favor, selecione uma Equipe e um Turno antes de gerar o relatório.</p>");
                return;
            }

            openModal();
            
            const prompt = `
                Atue como um policial militar experiente redigindo o "Histórico" do Boletim Operacional (Relatório de Serviço).
                Use linguagem técnica policial, formal, impessoal e direta.
                
                Dados estatísticos do turno (${d.turno}) em (${d.data}) da Equipe ${d.team}:
                - Condutores fiscalizados: ${d.condutores}
                - Total de Autuações: ${d.total_ai}
                - Total de Autuações do Observatório (Alto Risco): ${d.total_observatorio}
                - Destaques de Alto Risco: ${d.ai_165} Art. 165 (embriaguez), ${d.ai_165a} Art. 165-A (recusa), ${d.ai_celular} uso de celular, ${d.ai_cinto} falta de cinto.
                - Sinistros de trânsito atendidos: ${d.acidentes} (incluindo ${d.vitima_grave} vítimas graves/fatais)
                - Tempo total operacional: ${d.tempo_total_operacional} minutos.
                
                Gere um texto narrativo de 1 parágrafo resumindo a produtividade do serviço, destacando a fiscalização de alto risco (principalmente Alcoolemia 165/165-A) e a resposta a acidentes.
            `;

            const result = await callGemini(prompt);
            document.getElementById('modal-loading').classList.add('hidden');
            document.getElementById('modal-result').innerHTML = result;
        }

        async function analyzeStats() {
            if (currentFilteredData.length === 0) {
                showModal("Análise de IA", "<p class='text-yellow-400'>Não há dados disponíveis no filtro atual para análise. Por favor, lance dados ou ajuste os filtros.</p>");
                return;
            }
            
            openModal();

            // Preparar dados para a IA (limitando a 10 entradas para evitar estouro de limite de prompt)
            const dataForAI = currentFilteredData.slice(0, 10).map(d => ({
                Data: d.data_plantao,
                Equipe: d.equipe_id,
                Turno: d.turno,
                AI_Total: d.total_ai,
                AI_Obs: d.total_ai_observatorio,
                AI_165: d.ai_165,
                AI_165A: d.ai_165a,
                Condutores: d.condutores,
                Tempo_Operacional: d.tempo_total_operacional
            }));

            const dataSummary = currentFilteredData.reduce((acc, curr) => {
                acc.total_ai += curr.total_ai;
                acc.total_obs += curr.total_ai_observatorio;
                acc.total_165 += curr.ai_165;
                acc.total_165a += curr.ai_165a;
                acc.total_condutores += curr.condutores;
                acc.total_tempo += curr.tempo_total_operacional;
                acc.dias += 1;
                return acc;
            }, { total_ai: 0, total_obs: 0, total_165: 0, total_165a: 0, total_condutores: 0, dias: 0, total_tempo: 0 });

            const filterText = activeTeamFilter === 'all' ? 'Todas as Equipes' : `Equipe ${activeTeamFilter}`;
            const periodText = document.querySelector(`.period-filter-btn-dash[data-period='${activePeriodFilter}']`).textContent;
            const turnoText = activeTurnoFilter === 'all' ? 'todos os turnos' : `o turno ${activeTurnoFilter}`;

            const prompt = `
                Com base nos dados abaixo (máximo de 10 entradas para o período de ${periodText} para ${filterText} em ${turnoText}), gere uma análise de inteligência concisa:

                Dados do Período (Amostra):
                ${JSON.stringify(dataForAI, null, 2)}

                Resumo Total do Filtro:
                - Total AI Geral: ${dataSummary.total_ai}
                - Total AI Observatório (Alto Risco): ${dataSummary.total_obs}
                - Total AI Art. 165: ${dataSummary.total_165}
                - Total AI Art. 165-A: ${dataSummary.total_165a}
                - Total Condutores Fiscalizados: ${dataSummary.total_condutores}
                - Total Tempo Operacional (min): ${dataSummary.total_tempo}

                Forneça 3 pontos de inteligência focados em Alcoolemia, Produtividade e Tempo:
                1. Destaque de Alcoolemia: Qual Equipe/Dia teve o maior volume de autuações de alcoolemia ou a melhor taxa (AI 165/165-A em relação ao Total AI)?
                2. Eficiência Operacional: Qual a média de AI por hora de patrulha (Total AI / (Total Tempo Operacional / 60))? Comente sobre o resultado.
                3. Ponto de Foco e Recomendação: Analise a proporção entre o Art. 165 (Embriaguez) e o Art. 165-A (Recusa). Sugira uma estratégia de fiscalização (abordagem ou revelia) para otimizar a detecção de motoristas embriagados no próximo período, considerando o turno predominante no filtro.
            `;

            const result = await callGemini(prompt);
            document.getElementById('modal-loading').classList.add('hidden');
            document.getElementById('modal-result').innerHTML = result;
        }

        // --- EXPORTAÇÃO CSV ---

        function convertToCSV(data) {
            const header = [
                "ID", "Equipe", "Data", "Turno",
                "Condutores Fiscalizados", "Pessoas Abordadas", 
                "Etilômetro Ativo", "Etilômetro Passivo", 
                "AI Abordagem", "AI Revelia", "Total AI", 
                "AI Video", "AI Radar", 
                "AI 165", "AI 165A", "AI Moto", "AI Ultrapassagem", "AI Cinto", "AI Celular", "Total AI Observatório", "Percentual Obs/Total",
                "Acidente S/Vítima", "Acidente C/Vítima", 
                "Vítima Leve", "Vítima Grave", "Vítima Fatal", 
                "Tempo Patrulha I (min)", "Tempo Patrulha II (min)", "Tempo Op. Rádio (min)", "Tempo CGP (min)", "Tempo Equipe Comando (min)", "Tempo DEJEM (min)", "Total Tempo Operacional (min)", 
                "Procurado Capturado", "Flagrante", "ARV", "ARD"
            ];

            const rows = data.map(d => [
                d.id, d.equipe_id, d.data_plantao, d.turno, 
                d.condutores, d.pessoas,
                d.etilo_ativo, d.etilo_passivo,
                d.ai_abordagem, d.ai_revelia, d.total_ai,
                d.ai_video, d.radar,
                d.ai_165, d.ai_165a, d.ai_moto, d.ai_ultrapassagem, d.ai_cinto, d.ai_celular, d.total_ai_observatorio, d.percentual_ai_obs, 
                d.bo_svitima, d.bo_cvitima,
                d.vitima_leve, d.vitima_grave, d.vitima_fatal,
                d.tempo_patrulha_i, d.tempo_patrulha_ii, d.tempo_radio, d.tempo_cgp, d.tempo_comando, d.tempo_dejem, d.tempo_total_operacional, 
                d.procurado, d.flagrante, d.arv, d.ard
            ].join(','));

            return [header.join(','), ...rows].join('\n');
        }

        function exportCSV() {
            if (dbData.length === 0) {
                showModal("Exportação", "<p class='text-yellow-400'>Não há dados para exportar.</p>");
                return;
            }

            const csvData = convertToCSV(dbData);
            const blob = new Blob([csvData], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const link = document.createElement('a');
            link.setAttribute('href', url);
            link.setAttribute('download', 'relatorio_operacional.csv');
            link.style.visibility = 'hidden';
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);

            showModal("Exportação Concluída", "<p class='text-green-400'>Os dados foram exportados para <code>relatorio_operacional.csv</code>.</p>");
        }
    </script>
</body>
</html>
