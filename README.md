<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Modelos Probabilistas - Redes Bayesianas, Cadenas de Markov y HMM</title>
    <style>
        :root {
            --primary-color: #3498db;
            --secondary-color: #2ecc71;
            --accent-color: #e67e22;
            --danger-color: #e74c3c;
            --background-color: #f5f7fa;
            --text-color: #2c3e50;
            --light-gray: #ecf0f1;
            --dark-gray: #95a5a6;
            --border-radius: 8px;
            --shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--background-color);
            margin: 0;
            padding: 0;
            color: var(--text-color);
        }

        h1, h2, h3, h4 {
            font-weight: 600;
            color: var(--text-color);
        }

        h1 {
            text-align: center;
            margin-top: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 20px auto 40px auto;
            padding: 20px;
        }

        .card {
            background-color: #ffffff;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            padding: 20px;
            margin-bottom: 20px;
        }

        .tabs {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            border-bottom: 2px solid var(--light-gray);
            flex-wrap: wrap;
        }

        .tab {
            padding: 12px 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            border-radius: 8px 8px 0 0;
            margin-right: 10px;
            background-color: #ffffff;
            border: 1px solid transparent;
            border-bottom: none;
            display: flex;
            align-items: center;
        }

        .tab:hover {
            background-color: var(--light-gray);
        }

        .tab.active {
            background-color: #ffffff;
            border-color: var(--light-gray);
            border-bottom: 2px solid #ffffff;
            font-weight: 600;
            color: var(--primary-color);
        }

        .tab-icon {
            margin-right: 8px;
            font-size: 18px;
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.3s ease-in-out;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .model-section {
            margin-bottom: 20px;
        }

        .model-section p {
            line-height: 1.6;
        }

        .model-area {
            display: grid;
            grid-template-columns: 1.1fr 1fr;
            grid-gap: 20px;
        }

        .input-section, .output-section {
            background-color: #ffffff;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            padding: 20px;
        }

        .input-section h3, .output-section h3 {
            margin-top: 0;
            border-bottom: 2px solid var(--light-gray);
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            font-weight: 600;
            display: block;
            margin-bottom: 5px;
        }

        .form-group small {
            color: var(--dark-gray);
            display: block;
            margin-top: 3px;
        }

        input[type="text"], input[type="number"], textarea, select {
            width: 100%;
            padding: 8px 10px;
            border-radius: 4px;
            border: 1px solid #dcdde1;
            font-size: 14px;
            box-sizing: border-box;
            transition: border-color 0.3s ease, box-shadow 0.3s ease;
        }

        input[type="text"]:focus, input[type="number"]:focus, textarea:focus, select:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.15);
        }

        textarea {
            min-height: 80px;
            resize: vertical;
        }

        .btn-group {
            margin: 10px 0 20px 0;
        }

        .btn {
            padding: 8px 15px;
            border-radius: 4px;
            border: none;
            cursor: pointer;
            background-color: var(--primary-color);
            color: #ffffff;
            font-weight: 500;
            font-size: 14px;
            margin-right: 10px;
            margin-bottom: 8px;
            display: inline-flex;
            align-items: center;
            transition: background-color 0.3s ease, transform 0.1s ease, box-shadow 0.2s ease;
        }

        .btn:hover {
            background-color: #2980b9;
            transform: translateY(-1px);
            box-shadow: 0 3px 8px rgba(52, 152, 219, 0.3);
        }

        .btn:active {
            transform: translateY(0);
            box-shadow: none;
        }

        .btn-secondary {
            background-color: #95a5a6;
        }

        .btn-secondary:hover {
            background-color: #7f8c8d;
        }

        .btn-success {
            background-color: var(--secondary-color);
        }

        .btn-success:hover {
            background-color: #27ae60;
        }

        .btn-warning {
            background-color: var(--accent-color);
        }

        .btn-warning:hover {
            background-color: #d35400;
        }

        .btn-danger {
            background-color: var(--danger-color);
        }

        .btn-danger:hover {
            background-color: #c0392b;
        }

        .btn-icon {
            margin-right: 6px;
        }

        .results {
            margin-top: 10px;
        }

        .result-box {
            background-color: var(--light-gray);
            border-radius: 6px;
            padding: 15px;
            margin-bottom: 15px;
            border-left: 4px solid var(--primary-color);
            font-size: 14px;
        }

        .result-box h3, .result-box h4 {
            margin-top: 0;
        }

        .result-box ul {
            margin-top: 0;
        }

        .graph-container {
            background-color: #ffffff;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            height: 260px;
            position: relative;
            margin-top: 20px;
            overflow: hidden;
        }

        .graph-placeholder {
            width: 100%;
            height: 100%;
            border-radius: var(--border-radius);
            border: 2px dashed #dcdde1;
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--dark-gray);
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
        }

        .graph-placeholder p {
            margin: 5px 0;
        }

        .graph-node {
            position: absolute;
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background-color: var(--primary-color);
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 13px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
            border: 2px solid rgba(255, 255, 255, 0.8);
            cursor: default;
        }

        .results table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
            font-size: 13px;
        }

        .results th, .results td {
            border: 1px solid #dcdde1;
            padding: 6px 8px;
            text-align: center;
        }

        .results th {
            background-color: #f0f3f6;
        }

        .probability-result {
            font-weight: 600;
            color: var(--primary-color);
        }

        .highlight {
            background-color: #fffbea;
        }

        .examples-grid {
            display: grid;
            grid-template-columns: 1.2fr 1.2fr;
            grid-gap: 20px;
        }

        .examples-list {
            background-color: #ffffff;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            padding: 15px;
            max-height: 450px;
            overflow-y: auto;
        }

        .example-item {
            padding: 12px;
            border-radius: 6px;
            border: 1px solid #e0e4e8;
            margin-bottom: 10px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .example-item:hover {
            background-color: #f8fbff;
            border-color: var(--primary-color);
        }

        .example-title {
            font-weight: 600;
            color: var(--primary-color);
            margin-bottom: 5px;
        }

        .example-desc {
            font-size: 13px;
            color: var(--text-color);
        }

        .example-type {
            font-size: 12px;
            color: var(--dark-gray);
            margin-top: 5px;
        }

        .footer-note {
            font-size: 13px;
            color: var(--dark-gray);
            text-align: center;
            margin-top: 20px;
        }

        .tag {
            display: inline-block;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 11px;
            background-color: #eaf5ff;
            color: var(--primary-color);
            margin-right: 5px;
            margin-top: 5px;
        }

        .algorithm-steps {
            margin-top: 10px;
        }

        .algorithm-step {
            margin-bottom: 10px;
            padding-left: 20px;
            position: relative;
        }

        .algorithm-step::before {
            content: "•";
            position: absolute;
            left: 0;
            top: 0;
            color: var(--primary-color);
            font-size: 20px;
            line-height: 1;
        }

        .enfasis {
            font-weight: bold;
            color: var(--accent-color);
        }

        .badge {
            display: inline-block;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 10px;
            font-weight: 600;
            text-transform: uppercase;
            background-color: #e2f0ff;
            color: var(--primary-color);
            margin-left: 5px;
        }

        footer {
            text-align: center;
            margin-top: 30px;
            padding: 20px 0;
            font-size: 13px;
            color: var(--dark-gray);
            border-top: 1px solid #e0e4e8;
        }

        @media (max-width: 960px) {
            .model-area {
                grid-template-columns: 1fr;
            }

            .examples-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Para animar showResult */
        #bn-results,
        #cm-results,
        #hmm-results,
        #hmm-algorithm-results {
            transition: opacity 0.3s ease;
        }
    </style>
</head>
<body>
<div class="container">
    <h1>Modelos Probabilistas</h1>

    <div class="card">
        <p>Esta aplicación web interactiva permite explorar y entender tres tipos de modelos probabilistas fundamentales en Inteligencia Artificial:</p>
        <ul>
            <li><strong>Redes Bayesianas</strong></li>
            <li><strong>Cadenas de Markov</strong></li>
            <li><strong>Modelos Ocultos de Markov (HMM)</strong></li>
        </ul>
    </div>

    <div class="card">
        <div class="tabs">
            <div class="tab active" data-tab="bayesian">
                <span class="tab-icon">🔗</span> Redes Bayesianas
            </div>
            <div class="tab" data-tab="markov">
                <span class="tab-icon">🔁</span> Cadenas de Markov
            </div>
            <div class="tab" data-tab="hmm">
                <span class="tab-icon">🧩</span> Modelos Ocultos de Markov
            </div>
            <div class="tab" data-tab="examples">
                <span class="tab-icon">📚</span> Ejemplos prácticos
            </div>
        </div>

        <!-- BAYESIANAS -->
        <div class="tab-content active" id="bayesian-content">
            <div class="model-section">
                <h2>Redes Bayesianas</h2>
                <div class="btn-group">
                    <button class="btn btn-success" id="load-alarm-example">
                        <span class="btn-icon">📥</span> Cargar ejemplo de alarma
                    </button>
                    <button class="btn btn-secondary" id="clear-bayesian">
                        <span class="btn-icon">🧹</span> Limpiar modelo
                    </button>
                </div>
            </div>

            <div class="model-area">
                <div class="input-section">
                    <h3>Definir Red Bayesiana</h3>

                    <div class="form-group">
                        <label for="bn-variables">Variables:</label>
                        <input type="text" id="bn-variables" placeholder="Ej: Lluvia, Tráfico, Accidentes, Retraso">
                    </div>

                    <div class="form-group">
                        <label for="bn-dependencies">Dependencias (una por línea):</label>
                        <textarea id="bn-dependencies" rows="4" placeholder="Lluvia->Tráfico"></textarea>
                    </div>

                    <div class="form-group">
                        <label for="bn-cpt">Tablas de probabilidad (CPT):</label>
                        <textarea id="bn-cpt" rows="8"></textarea>
                    </div>

                    <button class="btn" id="create-bayesian-network">
                        <span class="btn-icon">⚙️</span> Crear Red Bayesiana
                    </button>
                </div>

                <div class="output-section">
                    <h3>Consulta</h3>

                    <div class="form-group">
                        <label for="bn-query">Consulta:</label>
                        <input type="text" id="bn-query" placeholder="Ej: Retraso=V">
                    </div>

                    <div class="form-group">
                        <label for="bn-evidence">Evidencia:</label>
                        <input type="text" id="bn-evidence" placeholder="Ej: Lluvia=V, Tráfico=Alto">
                    </div>

                    <div class="btn-group">
                        <button class="btn btn-success" id="run-enumeration">
                            <span class="btn-icon">🧮</span> Enumeración
                        </button>
                        <button class="btn btn-warning" id="run-elimination">
                            <span class="btn-icon">🗂️</span> Eliminación
                        </button>
                        <button class="btn btn-secondary" id="run-sampling">
                            <span class="btn-icon">🎲</span> Muestreo
                        </button>
                    </div>

                    <div class="results" id="bn-results">
                        <div class="graph-placeholder">
                            <p><strong>Bienvenido a la sección de Redes Bayesianas</strong></p>
                            <p>Usa el ejemplo de alarma o crea tu propia red.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="graph-container" id="bayesian-graph">
                <div class="graph-placeholder">
                    <p>El grafo de la red se mostrará aquí.</p>
                </div>
            </div>
        </div>

        <!-- MARKOV -->
        <div class="tab-content" id="markov-content">
            <div class="model-section">
                <h2>Cadenas de Markov</h2>
                <div class="btn-group">
                    <button class="btn btn-success" id="load-markov-example">
                        <span class="btn-icon">📥</span> Cargar ejemplo del clima
                    </button>
                    <button class="btn btn-secondary" id="clear-markov">
                        <span class="btn-icon">🧹</span> Limpiar modelo
                    </button>
                </div>
            </div>

            <div class="model-area">
                <div class="input-section">
                    <h3>Definir Cadena de Markov</h3>

                    <div class="form-group">
                        <label for="cm-states">Estados:</label>
                        <input type="text" id="cm-states" placeholder="Soleado, Nublado, Lluvioso">
                    </div>

                    <div class="form-group">
                        <label for="cm-transition">Matriz de transición:</label>
                        <textarea id="cm-transition" rows="5"></textarea>
                        <small>Cada fila debe sumar 1.</small>
                    </div>

                    <div class="form-group">
                        <label for="cm-initial">Distribución inicial:</label>
                        <input type="text" id="cm-initial" placeholder="0.6, 0.3, 0.1">
                    </div>

                    <div class="form-group">
                        <label for="cm-steps">Pasos a simular:</label>
                        <input type="number" id="cm-steps" value="5" min="1" max="50">
                    </div>

                    <button class="btn" id="create-markov-chain">
                        <span class="btn-icon">⚙️</span> Crear Cadena de Markov
                    </button>
                </div>

                <div class="output-section">
                    <h3>Resultados</h3>
                    <div class="btn-group">
                        <button class="btn btn-success" id="run-markov-simulation">
                            <span class="btn-icon">🔄</span> Simular evolución
                        </button>
                        <button class="btn btn-warning" id="compute-stationary">
                            <span class="btn-icon">📈</span> Distribución estacionaria
                        </button>
                    </div>

                    <div class="results" id="cm-results">
                        <div class="graph-placeholder">
                            <p>Aquí aparecerán los resultados de la cadena.</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="graph-container" id="markov-graph">
                <div class="graph-placeholder">
                    <p>La visualización de la cadena se mostrará aquí.</p>
                </div>
            </div>
        </div>

        <!-- HMM: UN SOLO MODELO -->
        <div class="tab-content" id="hmm-content">
            <div class="model-section">
                <h2>Modelos Ocultos de Markov (HMM)</h2>
                <p>En esta sección se trabaja con <strong>un único modelo HMM</strong> (puedes editar sus parámetros o cargar el ejemplo de clima).</p>
                <div class="btn-group">
                    <button class="btn btn-success" id="load-hmm-example">
                        <span class="btn-icon">📥</span> Cargar ejemplo HMM Clima
                    </button>
                    <button class="btn btn-secondary" id="clear-hmm">
                        <span class="btn-icon">🧹</span> Limpiar modelo
                    </button>
                </div>
            </div>

            <div class="model-area">
                <div class="input-section">
                    <h3>Definir HMM único</h3>

                    <div class="form-group">
                        <label for="hmm-states">Estados ocultos:</label>
                        <input type="text" id="hmm-states" value="Lluvioso, Soleado">
                    </div>

                    <div class="form-group">
                        <label for="hmm-observations">Observaciones:</label>
                        <input type="text" id="hmm-observations" value="Caminar, Comprar, Limpiar">
                    </div>

                    <div class="form-group">
                        <label for="hmm-transition">Matriz de transición (A):</label>
                        <textarea id="hmm-transition" rows="3">0.7, 0.3
0.4, 0.6</textarea>
                    </div>

                    <div class="form-group">
                        <label for="hmm-emission">Matriz de emisión (B):</label>
                        <textarea id="hmm-emission" rows="3">0.1, 0.4, 0.5
0.6, 0.3, 0.1</textarea>
                    </div>

                    <div class="form-group">
                        <label for="hmm-initial">Distribución inicial (π):</label>
                        <input type="text" id="hmm-initial" value="0.6, 0.4">
                    </div>

                    <div class="form-group">
                        <label for="hmm-sequence">Secuencia de observaciones:</label>
                        <input type="text" id="hmm-sequence" value="Caminar, Comprar, Limpiar">
                    </div>

                    <button class="btn" id="create-hmm">
                        <span class="btn-icon">⚙️</span> Crear Modelo HMM
                    </button>
                </div>

                <div class="output-section">
                    <h3>Algoritmos HMM</h3>

                    <div class="btn-group">
                        <button class="btn btn-success" id="run-forward">
                            <span class="btn-icon">➡️</span> Forward
                        </button>
                        <button class="btn btn-warning" id="run-viterbi">
                            <span class="btn-icon">🧭</span> Viterbi
                        </button>
                        <button class="btn btn-secondary" id="run-forward-backward">
                            <span class="btn-icon">↔️</span> Forward-Backward
                        </button>
                    </div>

                    <div class="results" id="hmm-results">
                        <div class="graph-placeholder">
                            <p>Los resultados principales se mostrarán aquí.</p>
                        </div>
                    </div>

                    <div class="results" id="hmm-algorithm-results"></div>
                </div>
            </div>
        </div>

        <!-- EJEMPLOS -->
        <div class="tab-content" id="examples-content">
            <h2>Ejemplos Prácticos</h2>
            <p>Selecciona un ejemplo para cargarlo automáticamente.</p>

            <div class="examples-grid">
                <div>
                    <h3>Redes Bayesianas</h3>
                    <div class="examples-list">
                        <div class="example-item" data-example="alarm" data-type="bayesian">
                            <div class="example-title">Sistema de Alarma</div>
                            <div class="example-desc">Robo, Terremoto, Alarma, Juan llama, María llama.</div>
                            <div class="example-type">Red Bayesiana <span class="badge">CLÁSICO</span></div>
                        </div>
                        <div class="example-item" data-example="medical" data-type="bayesian">
                            <div class="example-title">Diagnóstico médico</div>
                            <div class="example-desc">Gripe, resfriado, COVID y síntomas.</div>
                            <div class="example-type">Red Bayesiana</div>
                        </div>
                    </div>
                </div>

                <div>
                    <h3>Cadenas de Markov</h3>
                    <div class="examples-list">
                        <div class="example-item" data-example="weather" data-type="markov">
                            <div class="example-title">Clima diario</div>
                            <div class="example-desc">Soleado, Nublado, Lluvioso.</div>
                            <div class="example-type">Cadena de Markov</div>
                        </div>
                        <div class="example-item" data-example="web" data-type="markov">
                            <div class="example-title">Navegación web</div>
                            <div class="example-desc">Inicio, Productos, Carrito, Checkout.</div>
                            <div class="example-type">Cadena de Markov</div>
                        </div>
                    </div>
                </div>

                <div>
                    <h3>Modelo Oculto de Markov</h3>
                    <div class="examples-list">
                        <div class="example-item" data-example="weather-hmm" data-type="hmm">
                            <div class="example-title">HMM de clima</div>
                            <div class="example-desc">Lluvioso/Soleado y actividades.</div>
                            <div class="example-type">HMM único <span class="badge">CLÁSICO</span></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <p>Proyecto - Modelos Probabilistas</p>
    </footer>
</div>

<script>
    // GLOBALS
    let currentBayesianNetwork = null;
    let currentMarkovChain = null;
    let currentHMM = null;

    // ====================== INICIO ======================
    document.addEventListener('DOMContentLoaded', () => {
        setupTabs();
        setupBayesianNetwork();
        setupMarkovChain();
        setupHMM();
        setupExamples();

        // Mensaje inicial
        showResult('bn-results',
            '<div class="result-box"><h3>Bienvenido a la aplicación de Modelos Probabilistas</h3><p>Para comenzar, carga un ejemplo o crea tu propio modelo.</p></div>'
        );

        // Cargar por defecto el ejemplo de alarma
        document.getElementById('load-alarm-example').click();
    });

    // ====================== TABS ======================
    function setupTabs() {
        const tabs = document.querySelectorAll('.tab');
        const tabContents = document.querySelectorAll('.tab-content');

        tabs.forEach(tab => {
            tab.addEventListener('click', () => {
                tabs.forEach(t => t.classList.remove('active'));
                tabContents.forEach(c => c.classList.remove('active'));

                tab.classList.add('active');
                const tabId = tab.getAttribute('data-tab');
                document.getElementById(tabId + '-content').classList.add('active');
            });
        });
    }

    // ====================== UTILS ======================
    function showResult(elementId, content) {
        const element = document.getElementById(elementId);
        if (!element) return;

        element.style.opacity = '0';
        element.innerHTML = content;

        requestAnimationFrame(() => {
            element.style.opacity = '1';
        });
    }

    // ====================== BAYESIANAS ======================
    function setupBayesianNetwork() {
        document.getElementById('create-bayesian-network').addEventListener('click', createBayesianNetwork);
        document.getElementById('load-alarm-example').addEventListener('click', loadAlarmExample);
        document.getElementById('clear-bayesian').addEventListener('click', clearBayesianNetwork);
        document.getElementById('run-enumeration').addEventListener('click', runEnumeration);
        document.getElementById('run-elimination').addEventListener('click', runVariableElimination);
        document.getElementById('run-sampling').addEventListener('click', runSampling);
    }

    function createBayesianNetwork() {
        const variablesInput = document.getElementById('bn-variables').value;
        const dependenciesInput = document.getElementById('bn-dependencies').value;
        const cptInput = document.getElementById('bn-cpt').value;

        const variables = variablesInput.split(',').map(v => v.trim()).filter(v => v);

        const dependencies = [];
        const edges = [];

        if (dependenciesInput.trim()) {
            const depsLines = dependenciesInput.split('\n');
            depsLines.forEach(line => {
                const trimmedLine = line.trim();
                if (!trimmedLine || !trimmedLine.includes('->')) return;

                const parts = trimmedLine.split('->');
                if (parts.length !== 2) return;

                const parent = parts[0].trim();
                const child = parts[1].trim();

                if (!variables.includes(parent) || !variables.includes(child)) return;

                dependencies.push({ parent, child });
                edges.push({ from: parent, to: child });
            });
        }

        const cpts = parseCPTs(cptInput);

        currentBayesianNetwork = { variables, dependencies, cpts };

        visualizeBayesianNetwork(variables, edges);

        showResult('bn-results',
            '<div class="result-box"><h3>Red Bayesiana creada</h3><p>Ahora puedes ejecutar los algoritmos de inferencia.</p></div>'
        );
    }

    function parseCPTs(cptInput) {
        const cpts = {};
        const lines = cptInput.split('\n').map(l => l.trim()).filter(l => l);
        let currentVariable = null;

        lines.forEach(line => {
            if (!line) return;

            if (line.includes(':') && !line.startsWith(' ')) {
                const parts = line.split(':');
                currentVariable = parts[0].trim();
                cpts[currentVariable] = cpts[currentVariable] || {};
                if (line.includes('P(')) {
                    parseProbabilityLine(line, currentVariable, cpts);
                }
            } else if (line.includes('P(') && currentVariable) {
                parseProbabilityLine(line, currentVariable, cpts);
            } else if (currentVariable && line.includes(',')) {
                parseConditionalProbabilityLine(line, currentVariable, cpts);
            }
        });

        return cpts;
    }

    function parseProbabilityLine(line, variable, cpts) {
        const regex = /P\(([^=]+)=([^)]+)\)\s*=\s*([0-9.]+)/g;
        let match;
        while ((match = regex.exec(line)) !== null) {
            const varName = match[1].trim();
            const value = match[2].trim();
            const prob = parseFloat(match[3]);
            if (varName === variable) {
                cpts[variable] = cpts[variable] || {};
                cpts[variable][value] = prob;
            }
        }
    }

    function parseConditionalProbabilityLine(line, variable, cpts) {
        const parts = line.split(':');
        if (parts.length < 2) return;

        const parentPart = parts[0].trim();
        const probsPart = parts.slice(1).join(':').trim();

        const parentConditions = parentPart.split(',').map(p => p.trim()).filter(p => p);
        const conditionKey = parentConditions.sort().join(', ');

        const regex = /P\(([^=]+)=([^)]+)\)\s*=\s*([0-9.]+)/g;
        let match;
        const probMap = {};

        while ((match = regex.exec(probsPart)) !== null) {
            const varName = match[1].trim();
            const value = match[2].trim();
            const prob = parseFloat(match[3]);
            if (varName === variable) {
                probMap[value] = prob;
            }
        }

        cpts[variable] = cpts[variable] || {};
        cpts[variable][conditionKey] = probMap;
    }

    function visualizeBayesianNetwork(variables, edges) {
        const graphContainer = document.getElementById('bayesian-graph');
        graphContainer.innerHTML = '';

        if (!variables.length) {
            graphContainer.innerHTML = '<div class="graph-placeholder"><p>No hay variables definidas</p></div>';
            return;
        }

        const width = graphContainer.clientWidth || 600;
        const height = graphContainer.clientHeight || 260;
        const colors = ['#3498db', '#2ecc71', '#e74c3c', '#f39c12', '#9b59b6', '#1abc9c', '#d35400'];

        const centerX = width / 2;
        const centerY = height / 2;
        const radius = Math.min(width, height) * 0.35;
        const nodeRadius = 35;

        const svgNS = "http://www.w3.org/2000/svg";
        const svg = document.createElementNS(svgNS, "svg");
        svg.setAttribute("width", width);
        svg.setAttribute("height", height);
        svg.style.position = "absolute";
        svg.style.top = "0";
        svg.style.left = "0";
        svg.style.zIndex = "1";

        const defs = document.createElementNS(svgNS, "defs");
        const marker = document.createElementNS(svgNS, "marker");
        marker.setAttribute("id", "arrowhead");
        marker.setAttribute("markerWidth", "10");
        marker.setAttribute("markerHeight", "7");
        marker.setAttribute("refX", "9");
        marker.setAttribute("refY", "3.5");
        marker.setAttribute("orient", "auto");
        const polygon = document.createElementNS(svgNS, "polygon");
        polygon.setAttribute("points", "0 0, 10 3.5, 0 7");
        polygon.setAttribute("fill", "#2c3e50");
        marker.appendChild(polygon);
        defs.appendChild(marker);
        svg.appendChild(defs);

        graphContainer.style.position = "relative";
        graphContainer.appendChild(svg);

        const nodePositions = {};
        const angleStep = (2 * Math.PI) / variables.length;

        variables.forEach((variable, index) => {
            const angle = index * angleStep;
            const x = centerX + radius * Math.cos(angle);
            const y = centerY + radius * Math.sin(angle);
            nodePositions[variable] = { x, y };

            const node = document.createElement('div');
            node.className = 'graph-node';
            node.textContent = variable;
            node.style.left = (x - nodeRadius) + 'px';
            node.style.top = (y - nodeRadius) + 'px';
            node.style.backgroundColor = colors[index % colors.length];
            node.style.zIndex = "2";
            graphContainer.appendChild(node);
        });

        edges.forEach(edge => {
            const fromPos = nodePositions[edge.from];
            const toPos = nodePositions[edge.to];
            if (!fromPos || !toPos) return;

            const dx = toPos.x - fromPos.x;
            const dy = toPos.y - fromPos.y;
            const angle = Math.atan2(dy, dx);

            const startX = fromPos.x + Math.cos(angle) * nodeRadius;
            const startY = fromPos.y + Math.sin(angle) * nodeRadius;
            const endX = toPos.x - Math.cos(angle) * nodeRadius;
            const endY = toPos.y - Math.sin(angle) * nodeRadius;

            const line = document.createElementNS(svgNS, "line");
            line.setAttribute("x1", startX);
            line.setAttribute("y1", startY);
            line.setAttribute("x2", endX);
            line.setAttribute("y2", endY);
            line.setAttribute("stroke", "#2c3e50");
            line.setAttribute("stroke-width", "3");
            line.setAttribute("marker-end", "url(#arrowhead)");
            svg.appendChild(line);
        });
    }

    function clearBayesianNetwork() {
        document.getElementById('bn-variables').value = '';
        document.getElementById('bn-dependencies').value = '';
        document.getElementById('bn-cpt').value = '';
        document.getElementById('bn-query').value = '';
        document.getElementById('bn-evidence').value = '';
        document.getElementById('bayesian-graph').innerHTML =
            '<div class="graph-placeholder"><p>El grafo de la red se mostrará aquí.</p></div>';
        showResult('bn-results', '');
        currentBayesianNetwork = null;
    }

    function loadAlarmExample() {
        document.getElementById('bn-variables').value =
            'Robo, Terremoto, Alarma, JuanLlama, MariaLlama';
        document.getElementById('bn-dependencies').value =
`Robo->Alarma
Terremoto->Alarma
Alarma->JuanLlama
Alarma->MariaLlama`;
        document.getElementById('bn-cpt').value =
`Robo: P(Robo=V) = 0.001, P(Robo=F) = 0.999
Terremoto: P(Terremoto=V) = 0.002, P(Terremoto=F) = 0.998
Alarma:
  Robo=V, Terremoto=V: P(Alarma=V) = 0.95, P(Alarma=F) = 0.05
  Robo=V, Terremoto=F: P(Alarma=V) = 0.94, P(Alarma=F) = 0.06
  Robo=F, Terremoto=V: P(Alarma=V) = 0.29, P(Alarma=F) = 0.71
  Robo=F, Terremoto=F: P(Alarma=V) = 0.001, P(Alarma=F) = 0.999
JuanLlama:
  Alarma=V: P(JuanLlama=V) = 0.90, P(JuanLlama=F) = 0.10
  Alarma=F: P(JuanLlama=V) = 0.05, P(JuanLlama=F) = 0.95
MariaLlama:
  Alarma=V: P(MariaLlama=V) = 0.70, P(MariaLlama=F) = 0.30
  Alarma=F: P(MariaLlama=V) = 0.01, P(MariaLlama=F) = 0.99`;
        document.getElementById('bn-query').value = 'Robo=V';
        document.getElementById('bn-evidence').value = 'JuanLlama=V, MariaLlama=V';

        setTimeout(() => {
            createBayesianNetwork();
        }, 50);
    }

    function runEnumeration() {
        if (!currentBayesianNetwork) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> crea o carga una red primero.</div>');
            return;
        }
        const q = document.getElementById('bn-query').value.trim();
        const ev = document.getElementById('bn-evidence').value.trim();
        if (!q) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> especifica una consulta.</div>');
            return;
        }
        let html = '<div class="result-box"><h3>Enumeración</h3>';
        html += `<p>Consulta: <span class="enfasis">${q}</span></p>`;
        html += `<p>Evidencia: <span class="enfasis">${ev || 'Ninguna'}</span></p>`;
        html += '<p>Aquí se implementaría el algoritmo de enumeración completa sobre la red.</p></div>';
        showResult('bn-results', html);
    }

    function runVariableElimination() {
        if (!currentBayesianNetwork) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> crea o carga una red primero.</div>');
            return;
        }
        const q = document.getElementById('bn-query').value.trim();
        const ev = document.getElementById('bn-evidence').value.trim();
        if (!q) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> especifica una consulta.</div>');
            return;
        }
        let html = '<div class="result-box"><h3>Eliminación de variables</h3>';
        html += `<p>Consulta: <span class="enfasis">${q}</span></p>`;
        html += `<p>Evidencia: <span class="enfasis">${ev || 'Ninguna'}</span></p>`;
        html += '<div class="algorithm-steps">';
        html += '<div class="algorithm-step">1. Identificar variables ocultas.</div>';
        html += '<div class="algorithm-step">2. Construir factores.</div>';
        html += '<div class="algorithm-step">3. Eliminar variables sumando sobre factores.</div>';
        html += '<div class="algorithm-step">4. Normalizar.</div></div></div>';
        showResult('bn-results', html);
    }

    function runSampling() {
        if (!currentBayesianNetwork) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> crea o carga una red primero.</div>');
            return;
        }
        const q = document.getElementById('bn-query').value.trim();
        const ev = document.getElementById('bn-evidence').value.trim();
        if (!q) {
            showResult('bn-results', '<div class="result-box"><strong>Error:</strong> especifica una consulta.</div>');
            return;
        }
        let html = '<div class="result-box"><h3>Muestreo (Gibbs)</h3>';
        html += `<p>Consulta: <span class="enfasis">${q}</span></p>`;
        html += `<p>Evidencia: <span class="enfasis">${ev || 'Ninguna'}</span></p>`;
        html += '<p>En una implementación completa se generarían muestras y se estimaría la distribución posterior.</p></div>';
        showResult('bn-results', html);
    }

    // ====================== MARKOV ======================
    function setupMarkovChain() {
        document.getElementById('create-markov-chain').addEventListener('click', createMarkovChain);
        document.getElementById('load-markov-example').addEventListener('click', loadMarkovExample);
        document.getElementById('clear-markov').addEventListener('click', clearMarkovChain);
        document.getElementById('run-markov-simulation').addEventListener('click', runMarkovSimulation);
        document.getElementById('compute-stationary').addEventListener('click', computeStationaryDistribution);
    }

    function createMarkovChain() {
        const statesInput = document.getElementById('cm-states').value;
        const transitionInput = document.getElementById('cm-transition').value;
        const initialInput = document.getElementById('cm-initial').value;

        const states = statesInput.split(',').map(s => s.trim()).filter(s => s);

        const transitionMatrix = [];
        const rows = transitionInput.split('\n').filter(r => r.trim());
        for (const row of rows) {
            const values = row.split(',').map(v => Number(v.trim()));
            if (values.some(v => Number.isNaN(v))) {
                showResult('cm-results', '<div class="result-box">Error: La matriz de transición contiene valores no numéricos.</div>');
                return;
            }
            transitionMatrix.push(values);
        }

        const initialDistribution = initialInput.split(',').map(v => Number(v.trim()));
        if (initialDistribution.some(v => Number.isNaN(v))) {
            showResult('cm-results', '<div class="result-box">Error: La distribución inicial contiene valores no numéricos.</div>');
            return;
        }

        if (transitionMatrix.length !== states.length) {
            showResult('cm-results', '<div class="result-box">Error: La matriz de transición debe tener una fila por cada estado.</div>');
            return;
        }
        if (transitionMatrix.some(row => row.length !== states.length)) {
            showResult('cm-results', '<div class="result-box">Error: Cada fila de la matriz de transición debe tener tantas columnas como estados.</div>');
            return;
        }
        if (initialDistribution.length !== states.length) {
            showResult('cm-results', '<div class="result-box">Error: La distribución inicial debe tener un valor por cada estado.</div>');
            return;
        }

        const tol = 1e-6;
        for (let i = 0; i < transitionMatrix.length; i++) {
            const s = transitionMatrix[i].reduce((a, b) => a + b, 0);
            if (Math.abs(s - 1) > tol) {
                showResult('cm-results',
                    `<div class="result-box">Error: La fila ${i + 1} de la matriz de transición no suma 1 (suma = ${s.toFixed(6)}).</div>`);
                return;
            }
        }
        const s0 = initialDistribution.reduce((a, b) => a + b, 0);
        if (Math.abs(s0 - 1) > tol) {
            showResult('cm-results',
                `<div class="result-box">Error: La distribución inicial no suma 1 (suma = ${s0.toFixed(6)}).</div>`);
            return;
        }

        currentMarkovChain = { states, transitionMatrix, initialDistribution };
        visualizeMarkovChain(states, transitionMatrix);
        showResult('cm-results',
            '<div class="result-box"><h3>Cadena de Markov creada</h3><p>Ahora puedes simular su evolución o calcular la distribución estacionaria.</p></div>');
    }

    // versión mejorada con flechas correctas y etiquetas
    function visualizeMarkovChain(states, transitionMatrix) {
        const graphContainer = document.getElementById('markov-graph');
        graphContainer.innerHTML = '';

        if (!states.length) {
            graphContainer.innerHTML = '<div class="graph-placeholder"><p>No hay estados definidos</p></div>';
            return;
        }

        const width = graphContainer.clientWidth || 600;
        const height = graphContainer.clientHeight || 260;
        const colors = ['#3498db', '#2ecc71', '#e74c3c', '#f39c12', '#9b59b6', '#1abc9c', '#d35400'];

        const centerX = width / 2;
        const centerY = height / 2;
        const radius = Math.min(width, height) * 0.35;
        const nodeRadius = 35;

        const svgNS = "http://www.w3.org/2000/svg";
        const svg = document.createElementNS(svgNS, "svg");
        svg.setAttribute("width", width);
        svg.setAttribute("height", height);
        svg.style.position = "absolute";
        svg.style.top = "0";
        svg.style.left = "0";
        svg.style.zIndex = "1";

        const defs = document.createElementNS(svgNS, "defs");
        const marker = document.createElementNS(svgNS, "marker");
        marker.setAttribute("id", "arrowhead-markov");
        marker.setAttribute("markerWidth", "10");
        marker.setAttribute("markerHeight", "7");
        marker.setAttribute("refX", "9");
        marker.setAttribute("refY", "3.5");
        marker.setAttribute("orient", "auto");
        const polygon = document.createElementNS(svgNS, "polygon");
        polygon.setAttribute("points", "0 0, 10 3.5, 0 7");
        polygon.setAttribute("fill", "#2c3e50");
        marker.appendChild(polygon);
        defs.appendChild(marker);
        svg.appendChild(defs);

        graphContainer.style.position = "relative";
        graphContainer.appendChild(svg);

        const nodePositions = {};
        const angleStep = (2 * Math.PI) / states.length;

        states.forEach((state, index) => {
            const angle = index * angleStep;
            const x = centerX + radius * Math.cos(angle);
            const y = centerY + radius * Math.sin(angle);

            nodePositions[state] = { x, y, angle };

            const node = document.createElement('div');
            node.className = 'graph-node';
            node.textContent = state;
            node.style.left = (x - nodeRadius) + 'px';
            node.style.top = (y - nodeRadius) + 'px';
            node.style.backgroundColor = colors[index % colors.length];
            node.style.zIndex = "2";
            graphContainer.appendChild(node);
        });

        const threshold = 0.05;

        for (let i = 0; i < states.length; i++) {
            for (let j = 0; j < states.length; j++) {
                const prob = transitionMatrix[i][j];
                if (prob <= threshold) continue;

                const fromState = states[i];
                const toState = states[j];
                const fromPos = nodePositions[fromState];
                const toPos = nodePositions[toState];
                if (!fromPos || !toPos) continue;

                // bucle i->i
                if (i === j) {
                    const loopRadius = nodeRadius + 12;
                    const baseAngle = fromPos.angle;
                    const startAngle = baseAngle - Math.PI / 3;
                    const endAngle = baseAngle + Math.PI / 3;

                    const sx = fromPos.x + Math.cos(startAngle) * loopRadius;
                    const sy = fromPos.y + Math.sin(startAngle) * loopRadius;
                    const ex = fromPos.x + Math.cos(endAngle) * loopRadius;
                    const ey = fromPos.y + Math.sin(endAngle) * loopRadius;
                    const mx = fromPos.x + Math.cos(baseAngle) * (loopRadius + 10);
                    const my = fromPos.y + Math.sin(baseAngle) * (loopRadius + 10);

                    const path = document.createElementNS(svgNS, "path");
                    const d = `M ${sx} ${sy} Q ${mx} ${my} ${ex} ${ey}`;
                    path.setAttribute("d", d);
                    path.setAttribute("fill", "none");
                    path.setAttribute("stroke", "#2c3e50");
                    path.setAttribute("stroke-width", "3");
                    path.setAttribute("marker-end", "url(#arrowhead-markov)");
                    svg.appendChild(path);

                    const text = document.createElementNS(svgNS, "text");
                    text.setAttribute("x", mx);
                    text.setAttribute("y", my - 5);
                    text.setAttribute("font-size", "11");
                    text.setAttribute("text-anchor", "middle");
                    text.setAttribute("fill", "#2c3e50");
                    text.textContent = prob.toFixed(2);
                    svg.appendChild(text);

                    continue;
                }

                const dx = toPos.x - fromPos.x;
                const dy = toPos.y - fromPos.y;
                const angle = Math.atan2(dy, dx);

                const startX = fromPos.x + Math.cos(angle) * nodeRadius;
                const startY = fromPos.y + Math.sin(angle) * nodeRadius;
                const endX = toPos.x - Math.cos(angle) * nodeRadius;
                const endY = toPos.y - Math.sin(angle) * nodeRadius;

                const line = document.createElementNS(svgNS, "line");
                line.setAttribute("x1", startX);
                line.setAttribute("y1", startY);
                line.setAttribute("x2", endX);
                line.setAttribute("y2", endY);
                line.setAttribute("stroke", "#2c3e50");
                line.setAttribute("stroke-width", "3");
                line.setAttribute("marker-end", "url(#arrowhead-markov)");
                svg.appendChild(line);

                const midX = (startX + endX) / 2;
                const midY = (startY + endY) / 2;
                const text = document.createElementNS(svgNS, "text");
                text.setAttribute("x", midX);
                text.setAttribute("y", midY - 5);
                text.setAttribute("font-size", "11");
                text.setAttribute("text-anchor", "middle");
                text.setAttribute("fill", "#2c3e50");
                text.textContent = prob.toFixed(2);
                svg.appendChild(text);
            }
        }
    }

    function loadMarkovExample() {
        document.getElementById('cm-states').value = 'Soleado, Nublado, Lluvioso';
        document.getElementById('cm-transition').value =
`0.7, 0.2, 0.1
0.3, 0.4, 0.3
0.2, 0.3, 0.5`;
        document.getElementById('cm-initial').value = '0.6, 0.3, 0.1';
        document.getElementById('cm-steps').value = '7';

        setTimeout(() => {
            createMarkovChain();
        }, 50);
    }

    function clearMarkovChain() {
        document.getElementById('cm-states').value = '';
        document.getElementById('cm-transition').value = '';
        document.getElementById('cm-initial').value = '';
        document.getElementById('markov-graph').innerHTML =
            '<div class="graph-placeholder"><p>La visualización de la cadena se mostrará aquí.</p></div>';
        showResult('cm-results', '');
        currentMarkovChain = null;
    }

    function runMarkovSimulation() {
        if (!currentMarkovChain) {
            showResult('cm-results', '<div class="result-box">Error: primero crea una cadena.</div>');
            return;
        }
        const steps = parseInt(document.getElementById('cm-steps').value);
        if (isNaN(steps) || steps < 1 || steps > 50) {
            showResult('cm-results', '<div class="result-box">Error: pasos entre 1 y 50.</div>');
            return;
        }

        let currentDistribution = [...currentMarkovChain.initialDistribution];
        const history = [currentDistribution];

        for (let s = 0; s < steps; s++) {
            const newDistribution = [];
            for (let j = 0; j < currentMarkovChain.states.length; j++) {
                let sum = 0;
                for (let i = 0; i < currentMarkovChain.states.length; i++) {
                    sum += currentDistribution[i] * currentMarkovChain.transitionMatrix[i][j];
                }
                newDistribution[j] = sum;
            }
            history.push(newDistribution);
            currentDistribution = newDistribution;
        }

        let html = '<div class="result-box"><h3>Simulación de evolución</h3><table><tr><th>Paso</th>';
        currentMarkovChain.states.forEach(s => html += `<th>${s}</th>`);
        html += '</tr>';
        history.forEach((dist, idx) => {
            html += `<tr><td>${idx}</td>`;
            dist.forEach(p => html += `<td>${p.toFixed(4)}</td>`);
            html += '</tr>';
        });
        html += '</table><p class="probability-result">La distribución tiende a estabilizarse con el tiempo.</p></div>';
        showResult('cm-results', html);
    }

    function computeStationaryDistribution() {
        if (!currentMarkovChain) {
            showResult('cm-results', '<div class="result-box">Error: primero crea una cadena.</div>');
            return;
        }

        let currentVector = [...currentMarkovChain.initialDistribution];
        let previousVector;
        let iterations = 0;
        const maxIterations = 100;
        const tolerance = 1e-6;

        do {
            previousVector = [...currentVector];
            const newVector = [];
            for (let j = 0; j < currentMarkovChain.states.length; j++) {
                let sum = 0;
                for (let i = 0; i < currentMarkovChain.states.length; i++) {
                    sum += previousVector[i] * currentMarkovChain.transitionMatrix[i][j];
                }
                newVector[j] = sum;
            }
            currentVector = newVector;
            iterations++;

            let maxDiff = 0;
            for (let i = 0; i < currentVector.length; i++) {
                const diff = Math.abs(currentVector[i] - previousVector[i]);
                if (diff > maxDiff) maxDiff = diff;
            }
            if (maxDiff < tolerance) break;
        } while (iterations < maxIterations);

        const stationaryDistribution = currentVector;
        const verificationVector = [];
        for (let j = 0; j < currentMarkovChain.states.length; j++) {
            let sum = 0;
            for (let i = 0; i < currentMarkovChain.states.length; i++) {
                sum += stationaryDistribution[i] * currentMarkovChain.transitionMatrix[i][j];
            }
            verificationVector.push(sum);
        }

        let html = `<div class="result-box"><div class="result-title">Distribución estacionaria (en ${iterations} iteraciones)</div><table>`;
        html += '<tr><th>Estado</th><th>π</th><th>πP</th><th>|π-πP|</th></tr>';
        for (let i = 0; i < currentMarkovChain.states.length; i++) {
            const diff = Math.abs(stationaryDistribution[i] - verificationVector[i]);
            html += `<tr><td>${currentMarkovChain.states[i]}</td><td>${stationaryDistribution[i].toFixed(6)}</td><td>${verificationVector[i].toFixed(6)}</td><td>${diff.toFixed(6)}</td></tr>`;
        }
        html += '</table>';

        const allClose = stationaryDistribution.every((p, i) => Math.abs(p - verificationVector[i]) < 0.001);
        html += `<p class="probability-result">${allClose ? '✓ La distribución es estacionaria (πP ≈ π)' : '⚠ La distribución puede no ser totalmente estacionaria.'}</p>`;
        html += '</div>';
        showResult('cm-results', html);
    }

    // ====================== HMM (UN SOLO MODELO) ======================
    function setupHMM() {
        document.getElementById('create-hmm').addEventListener('click', createHMM);
        document.getElementById('load-hmm-example').addEventListener('click', loadHMMExample);
        document.getElementById('clear-hmm').addEventListener('click', clearHMM);
        document.getElementById('run-forward').addEventListener('click', runForward);
        document.getElementById('run-viterbi').addEventListener('click', runViterbiHMM);
        document.getElementById('run-forward-backward').addEventListener('click', runForwardBackward);
    }

    function parseMatrix(text) {
        return text.split("\n")
            .map(row => row.trim())
            .filter(row => row)
            .map(row => row.split(",").map(v => parseFloat(v.trim())));
    }

    function createHMM() {
        const states = document.getElementById("hmm-states").value.split(",").map(s => s.trim()).filter(s => s);
        const obs = document.getElementById("hmm-observations").value.split(",").map(s => s.trim()).filter(s => s);
        const A = parseMatrix(document.getElementById("hmm-transition").value);
        const B = parseMatrix(document.getElementById("hmm-emission").value);
        const pi = document.getElementById("hmm-initial").value.split(",").map(v => parseFloat(v.trim()));
        const seq = document.getElementById("hmm-sequence").value.split(",").map(s => s.trim()).filter(s => s);

        if (A.length !== states.length || A.some(row => row.length !== states.length)) {
            showResult('hmm-results', '<div class="result-box">Error: A debe ser cuadrada con una fila por estado oculto.</div>');
            return;
        }
        if (B.length !== states.length) {
            showResult('hmm-results', '<div class="result-box">Error: B debe tener una fila por estado oculto.</div>');
            return;
        }
        if (pi.length !== states.length) {
            showResult('hmm-results', '<div class="result-box">Error: π debe tener un valor por estado oculto.</div>');
            return;
        }
        const invalidObs = seq.filter(o => !obs.includes(o));
        if (invalidObs.length) {
            showResult('hmm-results', `<div class="result-box">Error: observaciones inválidas: ${invalidObs.join(', ')}</div>`);
            return;
        }

        currentHMM = { states, obs, A, B, pi, seq };
        displayHMMInfo();
        showResult('hmm-results', '<div class="result-box">Modelo HMM creado correctamente.</div>');
    }

    function displayHMMInfo() {
        if (!currentHMM) return;
        const { states, obs, A, B, pi, seq } = currentHMM;
        let html = '<div class="result-box"><h3>Modelo HMM</h3>';
        html += `<p><strong>Estados:</strong> ${states.join(', ')}</p>`;
        html += `<p><strong>Observaciones:</strong> ${obs.join(', ')}</p>`;
        html += `<p><strong>Secuencia:</strong> ${seq.join(' → ')}</p>`;

        html += '<h4>Matriz de transición (A)</h4><table><tr><th></th>';
        states.forEach(s => html += `<th>${s}</th>`); html += '</tr>';
        A.forEach((row, i) => {
            html += `<tr><th>${states[i]}</th>`;
            row.forEach(v => html += `<td>${v.toFixed(4)}</td>`);
            html += '</tr>';
        });
        html += '</table>';

        html += '<h4>Matriz de emisión (B)</h4><table><tr><th></th>';
        obs.forEach(o => html += `<th>${o}</th>`); html += '</tr>';
        B.forEach((row, i) => {
            html += `<tr><th>${states[i]}</th>`;
            row.forEach(v => html += `<td>${v.toFixed(4)}</td>`);
            html += '</tr>';
        });
        html += '</table>';

        html += '<h4>Distribución inicial (π)</h4><table><tr><th>Estado</th><th>Probabilidad</th></tr>';
        pi.forEach((v, i) => {
            html += `<tr><td>${states[i]}</td><td>${v.toFixed(4)}</td></tr>`;
        });
        html += '</table></div>';
        showResult('hmm-algorithm-results', html);
    }

    function loadHMMExample() {
        document.getElementById('hmm-states').value = 'Lluvioso, Soleado';
        document.getElementById('hmm-observations').value = 'Caminar, Comprar, Limpiar';
        document.getElementById('hmm-transition').value =
`0.7, 0.3
0.4, 0.6`;
        document.getElementById('hmm-emission').value =
`0.1, 0.4, 0.5
0.6, 0.3, 0.1`;
        document.getElementById('hmm-initial').value = '0.6, 0.4';
        document.getElementById('hmm-sequence').value = 'Caminar, Comprar, Limpiar';

        setTimeout(() => createHMM(), 50);
    }

    function clearHMM() {
        document.getElementById('hmm-states').value = '';
        document.getElementById('hmm-observations').value = '';
        document.getElementById('hmm-transition').value = '';
        document.getElementById('hmm-emission').value = '';
        document.getElementById('hmm-initial').value = '';
        document.getElementById('hmm-sequence').value = '';
        showResult('hmm-results', '');
        showResult('hmm-algorithm-results', '');
        currentHMM = null;
    }

    function runForward() {
        if (!currentHMM) {
            showResult('hmm-algorithm-results', '<div class="result-box">Error: crea primero el HMM.</div>');
            return;
        }
        const { states, obs, A, B, pi, seq } = currentHMM;
        const T = seq.length;
        const N = states.length;

        const alpha = Array.from({ length: T }, () => Array(N).fill(0));
        let idx = obs.indexOf(seq[0]);
        for (let i = 0; i < N; i++) alpha[0][i] = pi[i] * B[i][idx];

        for (let t = 1; t < T; t++) {
            idx = obs.indexOf(seq[t]);
            for (let j = 0; j < N; j++) {
                let sum = 0;
                for (let i = 0; i < N; i++) sum += alpha[t - 1][i] * A[i][j];
                alpha[t][j] = sum * B[j][idx];
            }
        }

        let totalProb = alpha[T - 1].reduce((a, b) => a + b, 0);

        let html = '<div class="result-box"><h3>Algoritmo Forward</h3>';
        html += `<p>Probabilidad de la secuencia observada: <span class="probability-result">${totalProb.toFixed(6)}</span></p>`;
        html += '<table><tr><th>t</th>';
        states.forEach(s => html += `<th>α(${s})</th>`); html += '</tr>';
        for (let t = 0; t < T; t++) {
            html += `<tr><td>${t}</td>`;
            for (let i = 0; i < N; i++) html += `<td>${alpha[t][i].toFixed(6)}</td>`;
            html += '</tr>';
        }
        html += '</table></div>';
        showResult('hmm-algorithm-results', html);
    }

    function runViterbiHMM() {
        if (!currentHMM) {
            showResult('hmm-algorithm-results', '<div class="result-box">Error: crea primero el HMM.</div>');
            return;
        }
        const { states, obs, A, B, pi, seq } = currentHMM;
        const T = seq.length;
        const N = states.length;

        const delta = Array.from({ length: T }, () => Array(N).fill(0));
        const psi = Array.from({ length: T }, () => Array(N).fill(0));

        let idx = obs.indexOf(seq[0]);
        for (let i = 0; i < N; i++) {
            delta[0][i] = pi[i] * B[i][idx];
            psi[0][i] = 0;
        }

        for (let t = 1; t < T; t++) {
            idx = obs.indexOf(seq[t]);
            for (let j = 0; j < N; j++) {
                let maxProb = -Infinity;
                let maxState = 0;
                for (let i = 0; i < N; i++) {
                    const prob = delta[t - 1][i] * A[i][j];
                    if (prob > maxProb) { maxProb = prob; maxState = i; }
                }
                delta[t][j] = maxProb * B[j][idx];
                psi[t][j] = maxState;
            }
        }

        let maxFinal = -Infinity;
        let lastState = 0;
        for (let i = 0; i < N; i++) {
            if (delta[T - 1][i] > maxFinal) {
                maxFinal = delta[T - 1][i];
                lastState = i;
            }
        }

        const bestPath = Array(T);
        bestPath[T - 1] = lastState;
        for (let t = T - 2; t >= 0; t--) {
            bestPath[t] = psi[t + 1][bestPath[t + 1]];
        }
        const bestStates = bestPath.map(i => states[i]);

        let html = '<div class="result-box"><h3>Algoritmo Viterbi</h3>';
        html += `<p>Probabilidad de la trayectoria más probable: <span class="probability-result">${maxFinal.toExponential(6)}</span></p>`;
        html += `<p>Secuencia de estados más probable:</p><p>${bestStates.join(' → ')}</p>`;
        html += '<h4>δ (delta)</h4><table><tr><th>t</th>';
        states.forEach(s => html += `<th>δ(${s})</th>`); html += '</tr>';
        for (let t = 0; t < T; t++) {
            html += `<tr><td>${t}</td>`;
            for (let i = 0; i < N; i++) html += `<td>${delta[t][i].toExponential(3)}</td>`;
            html += '</tr>';
        }
        html += '</table></div>';
        showResult('hmm-algorithm-results', html);
    }

    function runForwardBackward() {
        if (!currentHMM) {
            showResult('hmm-algorithm-results', '<div class="result-box">Error: crea primero el HMM.</div>');
            return;
        }
        const { states, obs, A, B, pi, seq } = currentHMM;
        const T = seq.length;
        const N = states.length;

        const alpha = Array.from({ length: T }, () => Array(N).fill(0));
        let idx = obs.indexOf(seq[0]);
        for (let i = 0; i < N; i++) alpha[0][i] = pi[i] * B[i][idx];
        for (let t = 1; t < T; t++) {
            idx = obs.indexOf(seq[t]);
            for (let j = 0; j < N; j++) {
                let sum = 0;
                for (let i = 0; i < N; i++) sum += alpha[t - 1][i] * A[i][j];
                alpha[t][j] = sum * B[j][idx];
            }
        }

        const beta = Array.from({ length: T }, () => Array(N).fill(0));
        for (let i = 0; i < N; i++) beta[T - 1][i] = 1;
        for (let t = T - 2; t >= 0; t--) {
            const idx2 = obs.indexOf(seq[t + 1]);
            for (let i = 0; i < N; i++) {
                let sum = 0;
                for (let j = 0; j < N; j++) {
                    sum += A[i][j] * B[j][idx2] * beta[t + 1][j];
                }
                beta[t][i] = sum;
            }
        }

        let totalProb = 0;
        const idx0 = obs.indexOf(seq[0]);
        for (let i = 0; i < N; i++) {
            totalProb += pi[i] * B[i][idx0] * beta[0][i];
        }

        const gamma = Array.from({ length: T }, () => Array(N).fill(0));
        for (let t = 0; t < T; t++) {
            let sumGamma = 0;
            for (let i = 0; i < N; i++) {
                gamma[t][i] = alpha[t][i] * beta[t][i];
                sumGamma += gamma[t][i];
            }
            for (let i = 0; i < N; i++) gamma[t][i] /= sumGamma;
        }

        let html = '<div class="result-box"><h3>Algoritmo Forward-Backward</h3>';
        html += `<p>Probabilidad de la secuencia observada: <span class="probability-result">${totalProb.toFixed(6)}</span></p>`;
        html += '<h4>Probabilidad posterior de estados (γ)</h4>';
        html += '<table><tr><th>t</th>';
        states.forEach(s => html += `<th>P(${s} | O)</th>`); html += '</tr>';
        for (let t = 0; t < T; t++) {
            html += `<tr><td>${t}</td>`;
            for (let i = 0; i < N; i++) html += `<td>${gamma[t][i].toFixed(4)}</td>`;
            html += '</tr>';
        }
        html += '</table></div>';
        showResult('hmm-algorithm-results', html);
    }

    // ====================== EJEMPLOS ======================
    function setupExamples() {
        const exampleItems = document.querySelectorAll('.example-item');
        exampleItems.forEach(item => {
            item.addEventListener('click', function () {
                const type = this.getAttribute('data-type');
                const name = this.getAttribute('data-example');

                document.querySelectorAll('.tab').forEach(tab => {
                    tab.classList.remove('active');
                    if (tab.getAttribute('data-tab') === type) tab.classList.add('active');
                });
                document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                document.getElementById(type + '-content').classList.add('active');

                loadExample(type, name);
            });
        });
    }

    function loadExample(type, name) {
        switch (type) {
            case 'bayesian':
                if (name === 'alarm') loadAlarmExample();
                else if (name === 'medical') {
                    document.getElementById('bn-variables').value =
                        'Gripe, Resfriado, COVID, Fiebre, Tos, Cansancio';
                    document.getElementById('bn-dependencies').value =
`Gripe->Fiebre
Resfriado->Tos
COVID->Fiebre
COVID->Tos
COVID->Cansancio`;
                    document.getElementById('bn-cpt').value = '... (simplificado para el ejemplo)';
                    document.getElementById('bn-query').value = 'COVID=V';
                    document.getElementById('bn-evidence').value = 'Fiebre=V, Tos=V';
                    setTimeout(() => createBayesianNetwork(), 50);
                }
                break;
            case 'markov':
                if (name === 'weather') loadMarkovExample();
                else if (name === 'web') {
                    document.getElementById('cm-states').value = 'Inicio, Productos, Carrito, Checkout';
                    document.getElementById('cm-transition').value =
`0.2, 0.6, 0.1, 0.1
0.1, 0.5, 0.3, 0.1
0.05, 0.15, 0.5, 0.3
0.4, 0.3, 0.1, 0.2`;
                    document.getElementById('cm-initial').value = '1.0, 0.0, 0.0, 0.0';
                    document.getElementById('cm-steps').value = '8';
                    setTimeout(() => createMarkovChain(), 50);
                }
                break;
            case 'hmm':
                if (name === 'weather-hmm') loadHMMExample();
                break;
        }
    }
</script>
</body>
</html>
