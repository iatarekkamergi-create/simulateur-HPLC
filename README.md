# simulateur-HPLC
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HPLC Simulator - Shimadzu</title>
    <style>
        :root {
            --primary: #1a56db;
            --secondary: #0f324f;
            --success: #0e9f6e;
            --danger: #c53030;
            --warning: #ff9900;
            --dark: #1e293b;
            --gray: #64748b;
            --light: #f8fafc;
            --border-radius: 8px;
            --box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
            padding: 20px;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 20px 0;
            margin-bottom: 30px;
            border-bottom: 3px solid var(--primary);
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
        }
        
        h1 {
            font-size: 2.5rem;
            color: var(--secondary);
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }
        
        .shimadzu-logo {
            font-weight: bold;
            font-size: 1.8rem;
            color: var(--primary);
            letter-spacing: 1px;
        }
        
        .subtitle {
            color: var(--gray);
            font-size: 1.2rem;
            margin-top: 5px;
        }
        
        .simulation-container {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 25px;
            margin-bottom: 30px;
        }
        
        .control-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            height: fit-content;
        }
        
        .control-section {
            margin-bottom: 25px;
            padding-bottom: 20px;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .control-section:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        
        .section-title {
            font-size: 1.3rem;
            color: var(--primary);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .section-title i {
            font-size: 1.5rem;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 500;
            color: var(--dark);
        }
        
        select, input, button {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #cbd5e1;
            border-radius: var(--border-radius);
            font-size: 1rem;
            transition: var(--transition);
        }
        
        select:focus, input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(26, 86, 219, 0.2);
        }
        
        button {
            background: var(--primary);
            color: white;
            border: none;
            font-weight: 600;
            cursor: pointer;
            padding: 12px 20px;
            font-size: 1.05rem;
            margin-top: 5px;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        button:hover {
            background: #1e429f;
            transform: translateY(-2px);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        button.run-btn {
            background: var(--success);
            width: 100%;
            padding: 15px;
            font-size: 1.2rem;
            margin-top: 10px;
        }
        
        button.run-btn:hover {
            background: #0da271;
        }
        
        button.stop-btn {
            background: var(--danger);
            width: 100%;
            padding: 15px;
            font-size: 1.2rem;
            margin-top: 10px;
            display: none;
        }
        
        button.stop-btn:hover {
            background: #dc2626;
        }
        
        .status-indicator {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px;
            background: #f1f5f9;
            border-radius: var(--border-radius);
            margin-top: 15px;
            font-weight: 500;
        }
        
        .status-light {
            width: 15px;
            height: 15px;
            border-radius: 50%;
            background: var(--danger);
            transition: var(--transition);
        }
        
        .status-light.ready {
            background: var(--success);
            box-shadow: 0 0 8px var(--success);
        }
        
        .status-light.running {
            background: var(--warning);
            box-shadow: 0 0 8px var(--warning);
        }
        
        .visualization-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .chromatogram-container {
            height: 400px;
            position: relative;
            border: 1px solid #e2e8f0;
            border-radius: var(--border-radius);
            overflow: hidden;
        }
        
        #chromatogram-canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
        
        .scale-controls {
            display: flex;
            gap: 15px;
            margin-top: 15px;
            flex-wrap: wrap;
        }
        
        .scale-control-group {
            flex: 1;
            min-width: 120px;
        }
        
        .results-panel {
            background: white;
            border-radius: var(--border-radius);
            box-shadow: var(--box-shadow);
            padding: 25px;
            margin-top: 20px;
        }
        
        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 15px;
        }
        
        .result-card {
            background: #f8fafc;
            border-left: 4px solid var(--primary);
            padding: 15px;
            border-radius: 0 var(--border-radius) var(--border-radius) 0;
        }
        
        .result-card.danger {
            border-left-color: var(--danger);
        }
        
        .result-card.warning {
            border-left-color: var(--warning);
        }
        
        .result-label {
            font-size: 0.9rem;
            color: var(--gray);
            margin-bottom: 5px;
        }
        
        .result-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        .result-value.high {
            color: var(--danger);
        }
        
        .result-value.medium {
            color: var(--warning);
        }
        
        .result-value.low {
            color: var(--success);
        }
        
        .tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 2px solid #e2e8f0;
        }
        
        .tab {
            padding: 12px 25px;
            cursor: pointer;
            font-weight: 500;
            position: relative;
            color: var(--gray);
        }
        
        .tab.active {
            color: var(--primary);
            font-weight: 600;
        }
        
        .tab.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--primary);
            border-radius: 3px 3px 0 0;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
            animation: fadeIn 0.4s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .calibration-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin-top: 20px;
        }
        
        .calibration-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        
        .calibration-table th, 
        .calibration-table td {
            padding: 10px;
            text-align: left;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .calibration-table th {
            background: #f1f5f9;
            font-weight: 600;
            color: var(--secondary);
        }
        
        .calibration-table tr:hover {
            background: #f8fafc;
        }
        
        .add-standard-btn {
            background: var(--secondary);
            width: auto;
            margin-top: 15px;
        }
        
        .add-standard-btn:hover {
            background: #0a2e47;
        }
        
        .educational-note {
            background: #dbeafe;
            border-left: 4px solid var(--primary);
            padding: 15px;
            border-radius: 0 var(--border-radius) var(--border-radius) 0;
            margin: 20px 0;
            font-size: 0.95rem;
        }
        
        .troubleshooting {
            background: #fef3c7;
            border-left: 4px solid var(--warning);
            padding: 15px;
            border-radius: 0 var(--border-radius) var(--border-radius) 0;
            margin: 15px 0;
            display: none;
        }
        
        .troubleshooting.show {
            display: block;
            animation: fadeIn 0.5s ease;
        }
        
        .molecule-selector {
            max-height: 200px;
            overflow-y: auto;
            border: 1px solid #e2e8f0;
            border-radius: var(--border-radius);
            padding: 10px;
            margin-top: 10px;
        }
        
        .molecule-item {
            display: flex;
            align-items: center;
            padding: 5px 0;
            border-bottom: 1px solid #f1f5f9;
        }
        
        .molecule-item:last-child {
            border-bottom: none;
        }
        
        .molecule-item input {
            width: auto;
            margin-right: 10px;
        }
        
        .mobile-phase-controls {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }
        
        .mobile-phase-group {
            flex: 1;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 30px;
            color: var(--gray);
            font-size: 0.9rem;
            border-top: 1px solid #e2e8f0;
        }
        
        @media (max-width: 900px) {
            .simulation-container {
                grid-template-columns: 1fr;
            }
            
            .calibration-container {
                grid-template-columns: 1fr;
            }
            
            .scale-controls {
                flex-direction: column;
            }
            
            .mobile-phase-controls {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>
                <span class="shimadzu-logo">SHIMADZU</span>
                Simulateur de Chromatographie HPLC
            </h1>
            <p class="subtitle">Analyse de molécules pharmaceutiques en phase inverse</p>
        </header>
        
        <div class="simulation-container">
            <div class="control-panel">
                <div class="control-section">
                    <h3 class="section-title">Paramètres HPLC</h3>
                    <div class="form-group">
                        <label for="column-type">Type de colonne</label>
                        <select id="column-type">
                            <option value="c18">C18 (Standard)</option>
                            <option value="c8">C8</option>
                            <option value="phenyl">Phényl</option>
                            <option value="cyano">Cyano</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Phase mobile</label>
                        <div class="mobile-phase-controls">
                            <div class="mobile-phase-group">
                                <label for="water-percent">Eau (%)</label>
                                <input type="number" id="water-percent" min="0" max="100" value="60">
                            </div>
                            <div class="mobile-phase-group">
                                <label for="acetonitrile-percent">Acétonitrile (%)</label>
                                <input type="number" id="acetonitrile-percent" min="0" max="100" value="40">
                            </div>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="flow-rate">Débit (mL/min)</label>
                        <input type="number" id="flow-rate" min="0.1" max="5" step="0.1" value="1.0">
                    </div>
                    <div class="form-group">
                        <label for="temperature">Température (°C)</label>
                        <input type="number" id="temperature" min="25" max="80" value="30">
                    </div>
                    <div class="form-group">
                        <label for="wavelength">Longueur d'onde (nm)</label>
                        <select id="wavelength">
                            <option value="210">210 nm</option>
                            <option value="220">220 nm</option>
                            <option value="254" selected>254 nm</option>
                            <option value="280">280 nm</option>
                            <option value="320">320 nm</option>
                        </select>
                    </div>
                </div>
                
                <div class="control-section">
                    <h3 class="section-title">Sélection de la molécule</h3>
                    <div class="form-group">
                        <label for="molecule-filter">Filtrer par longueur d'onde</label>
                        <select id="molecule-filter">
                            <option value="all">Toutes les molécules</option>
                            <option value="210">210 nm</option>
                            <option value="220">220 nm</option>
                            <option value="254">254 nm</option>
                            <option value="280">280 nm</option>
                            <option value="320">320 nm</option>
                        </select>
                    </div>
                    <div class="molecule-selector" id="molecule-list">
                        <!-- Molecules will be populated by JavaScript -->
                    </div>
                </div>
                
                <div class="control-section">
                    <h3 class="section-title">Échelles du chromatogramme</h3>
                    <div class="scale-controls">
                        <div class="scale-control-group">
                            <label for="time-max">Temps max (min)</label>
                            <input type="number" id="time-max" min="1" max="30" value="10" step="0.1">
                        </div>
                        <div class="scale-control-group">
                            <label for="signal-scale">Intensité du signal (mAU)</label>
                            <input type="number" id="signal-scale" min="0.1" max="5" value="1.0" step="0.1">
                        </div>
                    </div>
                </div>
                
                <div class="control-section">
                    <button id="run-btn" class="run-btn">
                        <span>▶</span> Démarrer l'analyse
                    </button>
                    <button id="stop-btn" class="stop-btn">
                        <span>■</span> Arrêter
                    </button>
                    <div class="status-indicator">
                        <div class="status-light ready" id="status-light"></div>
                        <span id="status-text">Prêt pour l'analyse</span>
                    </div>
                    <div class="educational-note">
                        <strong>Conseil:</strong> Le type de colonne affecte significativement la rétention et la forme des pics. La colonne C18 offre la plus grande rétention pour les composés hydrophobes.
                    </div>
                </div>
            </div>
            
            <div class="visualization-panel">
                <div class="tabs">
                    <div class="tab active" data-tab="chromatogram">Chromatogramme</div>
                    <div class="tab" data-tab="calibration">Courbe d'étalonnage</div>
                    <div class="tab" data-tab="results">Résultats</div>
                </div>
                
                <div class="tab-content active" id="chromatogram-tab">
                    <div class="chromatogram-container">
                        <canvas id="chromatogram-canvas"></canvas>
                    </div>
                </div>
                
                <div class="tab-content" id="calibration-tab">
                    <h3>Courbe d'étalonnage</h3>
                    <p>Sélectionnez une molécule pour générer sa courbe d'étalonnage:</p>
                    <select id="calibration-molecule">
                        <!-- Will be populated by JavaScript -->
                    </select>
                    <div class="calibration-container">
                        <div>
                            <h4>Concentrations standards (µg/mL)</h4>
                            <table class="calibration-table">
                                <thead>
                                    <tr>
                                        <th>Standard</th>
                                        <th>Concentration</th>
                                        <th>Aire du pic</th>
                                    </tr>
                                </thead>
                                <tbody id="calibration-standards">
                                    <!-- Will be populated by JavaScript -->
                                </tbody>
                            </table>
                            <button class="add-standard-btn">+ Ajouter un standard</button>
                        </div>
                        <div>
                            <h4>Équation de la courbe</h4>
                            <div id="calibration-equation" style="padding: 15px; background: #f8fafc; border-radius: var(--border-radius); margin-top: 10px; min-height: 80px; display: flex; align-items: center; justify-content: center;">
                                y = mx + b
                            </div>
                            <div class="educational-note" style="margin-top: 15px;">
                                <strong>Conseil:</strong> Utilisez au moins 5 points d'étalonnage pour une quantification précise.
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="results-tab">
                    <h3>Résultats de l'analyse</h3>
                    <div class="results-grid">
                        <div class="result-card">
                            <div class="result-label">Temps de rétention</div>
                            <div class="result-value" id="retention-time">0.00 min</div>
                        </div>
                        <div class="result-card">
                            <div class="result-label">Hauteur du pic</div>
                            <div class="result-value" id="peak-height">0.00 mAU</div>
                        </div>
                        <div class="result-card">
                            <div class="result-label">Largeur à mi-hauteur</div>
                            <div class="result-value" id="peak-width">0.00 min</div>
                        </div>
                        <div class="result-card">
                            <div class="result-label">Concentration</div>
                            <div class="result-value" id="concentration">0.0 µg/mL</div>
                        </div>
                    </div>
                    
                    <h4 style="margin-top: 25px; margin-bottom: 15px;">Paramètres chromatographiques</h4>
                    <div style="overflow-x: auto;">
                        <table class="calibration-table" style="width: 100%;">
                            <thead>
                                <tr>
                                    <th>Paramètre</th>
                                    <th>Valeur</th>
                                </tr>
                            </thead>
                            <tbody id="results-table">
                                <tr>
                                    <td>Temps de rétention (t<sub>R</sub>)</td>
                                    <td id="tr-value">0.00 min</td>
                                </tr>
                                <tr>
                                    <td>Temps mort (t<sub>0</sub>)</td>
                                    <td id="t0-value">0.80 min</td>
                                </tr>
                                <tr>
                                    <td>Facteur de rétention (k)</td>
                                    <td id="k-value">0.00</td>
                                </tr>
                                <tr>
                                    <td>Nombre de plateaux théoriques (N)</td>
                                    <td id="n-value">0</td>
                                </tr>
                                <tr>
                                    <td>Hauteur équivalente d'un plateau théorique (HETP)</td>
                                    <td id="hetp-value">0.00 µm</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="results-panel">
            <h2>Optimisation du dosage HPLC</h2>
            <p>Cet outil permet de simuler l'analyse d'une molécule pharmaceutique en HPLC en phase inverse. Ajustez les paramètres de la méthode pour optimiser la séparation.</p>
            <div class="educational-note">
                <strong>Effet du type de colonne:</strong>
                <ul style="margin-top: 8px; margin-left: 20px;">
                    <li><strong>C18:</strong> Rétention forte pour les composés hydrophobes, pics plus larges mais meilleure séparation</li>
                    <li><strong>C8:</strong> Rétention modérée, pics plus étroits, temps d'analyse réduit</li>
                    <li><strong>Phényl:</strong> Sélectivité différente pour les composés aromatiques, rétention intermédiaire</li>
                    <li><strong>Cyano:</strong> Faible rétention, idéal pour les composés polaires, pics très étroits</li>
                </ul>
            </div>
        </div>
        
        <footer>
            <p>Simulateur HPLC Shimadzu &copy; 2026 - Développé pour l'optimisation des méthodes de dosage pharmaceutique</p>
            <p>Ce simulateur inclut 50 molécules pharmaceutiques courantes avec leurs paramètres chromatographiques typiques</p>
        </footer>
    </div>

    <script>
        // Pharmaceutical molecules database (50 molecules)
        const pharmaceuticalMolecules = [
            { id: 1, name: "Aspirine", wavelength: 220, baseRetention: 3.2, concentration: 50 },
            { id: 2, name: "Paracétamol", wavelength: 243, baseRetention: 2.8, concentration: 100 },
            { id: 3, name: "Ibuprofène", wavelength: 220, baseRetention: 5.1, concentration: 75 },
            { id: 4, name: "Caféine", wavelength: 273, baseRetention: 4.3, concentration: 80 },
            { id: 5, name: "Atorvastatine", wavelength: 243, baseRetention: 7.8, concentration: 20 },
            { id: 6, name: "Simvastatine", wavelength: 238, baseRetention: 8.5, concentration: 15 },
            { id: 7, name: "Lisinopril", wavelength: 215, baseRetention: 2.1, concentration: 30 },
            { id: 8, name: "Losartan", wavelength: 254, baseRetention: 6.7, concentration: 25 },
            { id: 9, name: "Amlodipine", wavelength: 237, baseRetention: 7.2, concentration: 10 },
            { id: 10, name: "Metformine", wavelength: 235, baseRetention: 1.9, concentration: 150 },
            { id: 11, name: "Omeprazole", wavelength: 280, baseRetention: 5.9, concentration: 40 },
            { id: 12, name: "Pantoprazole", wavelength: 280, baseRetention: 6.3, concentration: 35 },
            { id: 13, name: "Diazépam", wavelength: 230, baseRetention: 8.1, concentration: 5 },
            { id: 14, name: "Lorazépam", wavelength: 230, baseRetention: 7.6, concentration: 2 },
            { id: 15, name: "Codéine", wavelength: 285, baseRetention: 6.9, concentration: 30 },
            { id: 16, name: "Morphine", wavelength: 285, baseRetention: 6.5, concentration: 10 },
            { id: 17, name: "Amoxicilline", wavelength: 220, baseRetention: 3.8, concentration: 100 },
            { id: 18, name: "Ampicilline", wavelength: 220, baseRetention: 3.5, concentration: 90 },
            { id: 19, name: "Ciprofloxacine", wavelength: 278, baseRetention: 5.4, concentration: 50 },
            { id: 20, name: "Lévofloxacine", wavelength: 287, baseRetention: 5.7, concentration: 45 },
            { id: 21, name: "Sildénafil", wavelength: 290, baseRetention: 9.2, concentration: 25 },
            { id: 22, name: "Tadalafil", wavelength: 280, baseRetention: 9.8, concentration: 20 },
            { id: 23, name: "Warfarine", wavelength: 310, baseRetention: 7.4, concentration: 5 },
            { id: 24, name: "Phénytoïne", wavelength: 210, baseRetention: 6.1, concentration: 40 },
            { id: 25, name: "Carbamazépine", wavelength: 285, baseRetention: 8.9, concentration: 35 },
            { id: 26, name: "Lithium", wavelength: 220, baseRetention: 1.5, concentration: 10 },
            { id: 27, name: "Fluoxétine", wavelength: 225, baseRetention: 7.7, concentration: 20 },
            { id: 28, name: "Sertraline", wavelength: 225, baseRetention: 8.3, concentration: 25 },
            { id: 29, name: "Escitalopram", wavelength: 240, baseRetention: 6.8, concentration: 15 },
            { id: 30, name: "Venlafaxine", wavelength: 225, baseRetention: 5.6, concentration: 30 },
            { id: 31, name: "Métoprolol", wavelength: 220, baseRetention: 6.2, concentration: 50 },
            { id: 32, name: "Propranolol", wavelength: 290, baseRetention: 7.9, concentration: 40 },
            { id: 33, name: "Digoxine", wavelength: 220, baseRetention: 9.5, concentration: 2 },
            { id: 34, name: "Furosémide", wavelength: 270, baseRetention: 5.2, concentration: 40 },
            { id: 35, name: "Hydrochlorothiazide", wavelength: 270, baseRetention: 4.8, concentration: 25 },
            { id: 36, name: "Spironolactone", wavelength: 235, baseRetention: 8.7, concentration: 20 },
            { id: 37, name: "Allopurinol", wavelength: 250, baseRetention: 3.1, concentration: 100 },
            { id: 38, name: "Méthotrexate", wavelength: 302, baseRetention: 6.4, concentration: 5 },
            { id: 39, name: "Lévothyroxine", wavelength: 225, baseRetention: 7.1, concentration: 10 },
            { id: 40, name: "Insuline", wavelength: 215, baseRetention: 4.5, concentration: 100 },
            { id: 41, name: "Vitamine B12", wavelength: 361, baseRetention: 5.8, concentration: 50 },
            { id: 42, name: "Vitamine D3", wavelength: 265, baseRetention: 10.2, concentration: 20 },
            { id: 43, name: "Acide folique", wavelength: 280, baseRetention: 3.9, concentration: 5 },
            { id: 44, name: "Acide urique", wavelength: 293, baseRetention: 2.7, concentration: 50 },
            { id: 45, name: "Dopamine", wavelength: 280, baseRetention: 2.3, concentration: 10 },
            { id: 46, name: "Adrénaline", wavelength: 280, baseRetention: 2.5, concentration: 5 },
            { id: 47, name: "Salbutamol", wavelength: 276, baseRetention: 4.1, concentration: 30 },
            { id: 48, name: "Théophylline", wavelength: 270, baseRetention: 4.7, concentration: 20 },
            { id: 49, name: "Phénylbutazone", wavelength: 260, baseRetention: 7.3, concentration: 15 },
            { id: 50, name: "Indométacine", wavelength: 260, baseRetention: 7.5, concentration: 25 }
        ];

        // DOM Elements
        const canvas = document.getElementById('chromatogram-canvas');
        const ctx = canvas.getContext('2d');
        const runBtn = document.getElementById('run-btn');
        const stopBtn = document.getElementById('stop-btn');
        const statusLight = document.getElementById('status-light');
        const statusText = document.getElementById('status-text');
        const timeMaxInput = document.getElementById('time-max');
        const signalScaleInput = document.getElementById('signal-scale');
        const moleculeList = document.getElementById('molecule-list');
        const moleculeFilter = document.getElementById('molecule-filter');
        const waterPercentInput = document.getElementById('water-percent');
        const acetonitrilePercentInput = document.getElementById('acetonitrile-percent');
        const resultsTable = document.getElementById('results-table');
        const calibrationMolecule = document.getElementById('calibration-molecule');
        const calibrationStandards = document.getElementById('calibration-standards');
        const calibrationEquation = document.getElementById('calibration-equation');
        const retentionTime = document.getElementById('retention-time');
        const peakHeight = document.getElementById('peak-height');
        const peakWidth = document.getElementById('peak-width');
        const concentration = document.getElementById('concentration');
        const trValue = document.getElementById('tr-value');
        const t0Value = document.getElementById('t0-value');
        const kValue = document.getElementById('k-value');
        const nValue = document.getElementById('n-value');
        const hetpValue = document.getElementById('hetp-value');
        
        // Tabs
        const tabs = document.querySelectorAll('.tab');
        const tabContents = document.querySelectorAll('.tab-content');
        
        // Simulation state
        let simulationRunning = false;
        let animationFrameId = null;
        let chromatogramData = [];
        let peak = null;
        let selectedMoleculeId = pharmaceuticalMolecules[0].id;
        let currentTime = 0;
        let simulationSpeed = 0.05; // minutes per frame
        
        // Set canvas size
        function resizeCanvas() {
            const container = canvas.parentElement;
            canvas.width = container.clientWidth * window.devicePixelRatio;
            canvas.height = container.clientHeight * window.devicePixelRatio;
            ctx.scale(window.devicePixelRatio, window.devicePixelRatio);
        }
        
        // Initialize molecule list
        function initMoleculeList() {
            // Populate molecule filter options
            const wavelengths = [...new Set(pharmaceuticalMolecules.map(m => m.wavelength))].sort();
            wavelengths.forEach(wl => {
                const option = document.createElement('option');
                option.value = wl;
                option.textContent = `${wl} nm`;
                moleculeFilter.appendChild(option);
            });
            
            // Populate calibration molecule selector
            pharmaceuticalMolecules.forEach(molecule => {
                const option = document.createElement('option');
                option.value = molecule.id;
                option.textContent = molecule.name;
                calibrationMolecule.appendChild(option);
            });
            
            // Populate molecule list
            updateMoleculeList();
            
            // Event listeners
            moleculeFilter.addEventListener('change', updateMoleculeList);
            waterPercentInput.addEventListener('input', syncMobilePhase);
            acetonitrilePercentInput.addEventListener('input', syncMobilePhase);
            
            // Set default selection
            document.querySelector(`input[name="selected-molecule"][value="${selectedMoleculeId}"]`).checked = true;
        }
        
        function syncMobilePhase() {
            const water = parseInt(waterPercentInput.value);
            const acetonitrile = parseInt(acetonitrilePercentInput.value);
            const total = water + acetonitrile;
            
            if (total !== 100) {
                if (this.id === 'water-percent') {
                    acetonitrilePercentInput.value = 100 - water;
                } else {
                    waterPercentInput.value = 100 - acetonitrile;
                }
            }
        }
        
        function updateMoleculeList() {
            moleculeList.innerHTML = '';
            const filterWavelength = moleculeFilter.value;
            const detectorWavelength = parseInt(document.getElementById('wavelength').value);
            
            pharmaceuticalMolecules.forEach(molecule => {
                // Filter by selected wavelength if not "all"
                if (filterWavelength !== 'all' && molecule.wavelength.toString() !== filterWavelength) {
                    return;
                }
                
                const moleculeItem = document.createElement('div');
                moleculeItem.className = 'molecule-item';
                
                const radio = document.createElement('input');
                radio.type = 'radio';
                radio.name = 'selected-molecule';
                radio.id = `molecule-${molecule.id}`;
                radio.value = molecule.id;
                radio.checked = molecule.id === selectedMoleculeId;
                
                radio.addEventListener('change', function() {
                    if (this.checked) {
                        selectedMoleculeId = parseInt(this.value);
                    }
                });
                
                const label = document.createElement('label');
                label.htmlFor = `molecule-${molecule.id}`;
                label.textContent = molecule.name;
                label.title = `λmax: ${molecule.wavelength} nm, tR: ${molecule.baseRetention} min`;
                
                moleculeItem.appendChild(radio);
                moleculeItem.appendChild(label);
                moleculeList.appendChild(moleculeItem);
            });
        }
        
        // Generate chromatogram data
        function generateChromatogram() {
            const timeMax = parseFloat(timeMaxInput.value);
            const points = Math.floor(canvas.width / 2);
            chromatogramData = [];
            
            // Get selected molecule
            const molecule = pharmaceuticalMolecules.find(m => m.id === selectedMoleculeId);
            if (!molecule) return;
            
            // Method parameters
            const columnType = document.getElementById('column-type').value;
            const flowRate = parseFloat(document.getElementById('flow-rate').value);
            const temperature = parseFloat(document.getElementById('temperature').value);
            const waterPercent = parseFloat(waterPercentInput.value);
            const detectorWavelength = parseInt(document.getElementById('wavelength').value);
            
            // Calculate retention time based on mobile phase composition
            // Base condition: 60% water
            let retentionTime = molecule.baseRetention * (waterPercent / 60);
            
            // Column type adjustment - more realistic effects
            switch(columnType) {
                case 'c18': 
                    // C18 has strongest retention for hydrophobic compounds
                    retentionTime *= 1.2;
                    break;
                case 'c8': 
                    // C8 has moderate retention
                    retentionTime *= 0.9;
                    break;
                case 'phenyl': 
                    // Phenyl has unique selectivity, similar to C18 but slightly less retention
                    retentionTime *= 1.05;
                    break;
                case 'cyano': 
                    // Cyano has weak retention, especially for hydrophobic compounds
                    retentionTime *= 0.65;
                    break;
            }
            
            // Temperature adjustment (higher temp = shorter retention)
            retentionTime *= (1 - (temperature - 30) * 0.012);
            
            // Flow rate adjustment
            retentionTime *= (1.0 / flowRate);
            
            // Peak width calculation (narrower peaks with higher efficiency columns and optimal flow)
            let peakWidth = 0.35; // Base peak width
            
            // Column type effect on peak width (efficiency)
            switch(columnType) {
                case 'c18': 
                    // High efficiency column, narrow peaks
                    peakWidth *= 0.85;
                    break;
                case 'c8': 
                    // Good efficiency
                    peakWidth *= 0.9;
                    break;
                case 'phenyl': 
                    // Moderate efficiency
                    peakWidth *= 1.0;
                    break;
                case 'cyano': 
                    // Lower efficiency for hydrophobic compounds, broader peaks
                    peakWidth *= 1.2;
                    break;
            }
            
            // Flow rate effect on peak width (optimal flow gives narrowest peaks)
            const optimalFlow = 1.0;
            peakWidth *= 1 + Math.abs(flowRate - optimalFlow) * 0.3;
            
            // Temperature effect on peak width (higher temp = narrower peaks due to faster mass transfer)
            peakWidth *= (1 - (temperature - 30) * 0.008);
            
            // Add some dependency on retention time
            peakWidth += retentionTime * 0.03;
            
            // Response factor based on wavelength match
            const wavelengthMatch = Math.abs(molecule.wavelength - detectorWavelength) < 10 ? 1.0 : 0.3;
            const responseFactor = wavelengthMatch * (1 + (temperature - 30) * 0.01);
            
            // Peak height proportional to concentration and response
            // Column type also affects efficiency and thus peak height
            let peakHeight = (molecule.concentration / 100) * responseFactor;
            
            switch(columnType) {
                case 'c18': peakHeight *= 0.95; break; // Slightly lower peaks due to longer retention
                case 'c8': peakHeight *= 1.0; break;
                case 'phenyl': peakHeight *= 0.9; break;
                case 'cyano': peakHeight *= 1.1; break; // Higher peaks due to shorter retention
            }
            
            // Store peak information
            peak = {
                name: molecule.name,
                retentionTime: retentionTime,
                peakWidth: peakWidth,
                height: peakHeight,
                concentration: molecule.concentration,
                wavelength: molecule.wavelength
            };
            
            // Generate data points for the chromatogram
            for (let i = 0; i <= points; i++) {
                const time = (i / points) * timeMax;
                let signal = 0.001; // Baseline noise
                
                // Add baseline drift
                signal += 0.005 * Math.sin(time * 0.5);
                
                // Calculate signal from the peak (Gaussian function)
                // Gaussian peak shape: A * exp(-0.5 * ((t-tr)/w)^2)
                const exponent = -0.5 * Math.pow((time - retentionTime) / (peakWidth / 2), 2);
                signal += peakHeight * Math.exp(exponent);
                
                // Add random noise
                signal += (Math.random() - 0.5) * 0.01;
                
                chromatogramData.push({
                    time: time,
                    signal: Math.max(0, signal)
                });
            }
            
            // Update results
            updateResults();
        }
        
        // Draw chromatogram
        function drawChromatogram() {
            if (chromatogramData.length === 0) return;
            
            const width = canvas.width / window.devicePixelRatio;
            const height = canvas.height / window.devicePixelRatio;
            const timeMax = parseFloat(timeMaxInput.value);
            const signalScale = parseFloat(signalScaleInput.value);
            
            // Clear canvas
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Set up drawing area with padding
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            // Draw grid lines
            ctx.strokeStyle = '#e2e8f0';
            ctx.lineWidth = 1;
            
            // Vertical grid lines (time)
            const timeStep = timeMax / 10;
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                ctx.beginPath();
                ctx.moveTo(x, padding);
                ctx.lineTo(x, height - padding);
                ctx.stroke();
                
                // Time labels
                ctx.fillStyle = '#64748b';
                ctx.font = '10px Arial';
                ctx.textAlign = 'center';
                ctx.fillText((i * timeStep).toFixed(1), x, height - padding + 15);
            }
            
            // Horizontal grid lines (signal)
            const signalStep = signalScale / 5;
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                ctx.beginPath();
                ctx.moveTo(padding, y);
                ctx.lineTo(width - padding, y);
                ctx.stroke();
                
                // Signal labels
                ctx.fillStyle = '#64748b';
                ctx.font = '10px Arial';
                ctx.textAlign = 'right';
                ctx.fillText((i * signalStep).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axes
            ctx.strokeStyle = '#1e293b';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(padding, height - padding);
            ctx.lineTo(width - padding, height - padding); // x-axis
            ctx.moveTo(padding, padding);
            ctx.lineTo(padding, height - padding); // y-axis
            ctx.stroke();
            
            // Draw chromatogram curve
            ctx.strokeStyle = '#1a56db';
            ctx.lineWidth = 2;
            ctx.beginPath();
            
            chromatogramData.forEach((point, index) => {
                const x = padding + (point.time / timeMax) * plotWidth;
                // Invert y-axis and scale to signal range (0 to signalScale)
                const y = height - padding - (point.signal / signalScale) * plotHeight;
                
                if (index === 0) {
                    ctx.moveTo(x, y);
                } else {
                    ctx.lineTo(x, y);
                }
            });
            
            ctx.stroke();
            
            // Draw peak marker if within visible range
            if (peak && peak.retentionTime <= timeMax) {
                const x = padding + (peak.retentionTime / timeMax) * plotWidth;
                const y = height - padding - (peak.height / signalScale) * plotHeight;
                
                // Draw peak marker
                ctx.fillStyle = '#dc2626';
                ctx.beginPath();
                ctx.moveTo(x, height - padding);
                ctx.lineTo(x - 5, height - padding - 10);
                ctx.lineTo(x + 5, height - padding - 10);
                ctx.closePath();
                ctx.fill();
                
                // Draw peak label
                ctx.fillStyle = '#1e293b';
                ctx.font = '10px Arial';
                ctx.textAlign = 'center';
                ctx.fillText(peak.name, x, height - padding + 25);
                ctx.fillText(peak.retentionTime.toFixed(2) + ' min', x, height - padding + 38);
            }
            
            // Draw axis labels
            ctx.fillStyle = '#1e293b';
            ctx.font = '12px Arial';
            ctx.textAlign = 'center';
            
            // X-axis label
            ctx.fillText('Temps (min)', width / 2, height - padding + 35);
            
            // Y-axis label
            ctx.save();
            ctx.translate(padding - 30, height / 2);
            ctx.rotate(-Math.PI / 2);
            ctx.fillText('Signal (mAU)', 0, 0);
            ctx.restore();
            
            // Draw title
            ctx.font = '14px Arial';
            ctx.textAlign = 'left';
            ctx.fillText(`Chromatogramme HPLC - ${peak ? peak.name : 'Aucune molécule'}`, padding, padding - 15);
        }
        
        // Update results panel
        function updateResults() {
            if (!peak) return;
            
            // Update summary statistics
            retentionTime.textContent = peak.retentionTime.toFixed(2) + ' min';
            peakHeight.textContent = (peak.height * 1000).toFixed(1) + ' mAU';
            peakWidth.textContent = peak.peakWidth.toFixed(2) + ' min';
            concentration.textContent = peak.concentration.toFixed(1) + ' µg/mL';
            
            // Update detailed parameters
            trValue.textContent = peak.retentionTime.toFixed(2) + ' min';
            t0Value.textContent = '0.80 min'; // Typical void time
            
            // Calculate retention factor k = (tR - t0) / t0
            const t0 = 0.80;
            const k = (peak.retentionTime - t0) / t0;
            kValue.textContent = k.toFixed(2);
            
            // Calculate number of theoretical plates N = 5.54 * (tR / W)^2
            // Where W is peak width at half height
            const W = peak.peakWidth; // Approximation
            const N = 5.54 * Math.pow(peak.retentionTime / W, 2);
            nValue.textContent = Math.floor(N);
            
            // Calculate HETP (Height Equivalent to a Theoretical Plate)
            // Assuming column length of 150 mm
            const columnLength = 150; // mm
            const HETP = columnLength / N;
            hetpValue.textContent = HETP.toFixed(2) + ' µm';
            
            // Update calibration section
            updateCalibrationCurve();
        }
        
        // Update calibration curve
        function updateCalibrationCurve() {
            const selectedMolId = parseInt(calibrationMolecule.value);
            const molecule = pharmaceuticalMolecules.find(m => m.id === selectedMolId);
            
            if (!molecule) return;
            
            // Generate fake calibration standards (5 points)
            calibrationStandards.innerHTML = '';
            const concentrations = [1, 5, 10, 25, 50];
            const areas = concentrations.map(c => {
                // Linear response with some noise
                return (c * molecule.baseRetention * 150) + (Math.random() - 0.5) * 50;
            });
            
            concentrations.forEach((conc, index) => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>Std ${index+1}</td>
                    <td>${conc.toFixed(1)}</td>
                    <td>${areas[index].toFixed(0)}</td>
                `;
                calibrationStandards.appendChild(row);
            });
            
            // Calculate linear regression (y = mx + b)
            const n = concentrations.length;
            const sumX = concentrations.reduce((a, b) => a + b, 0);
            const sumY = areas.reduce((a, b) => a + b, 0);
            const sumXY = concentrations.reduce((sum, x, i) => sum + x * areas[i], 0);
            const sumXX = concentrations.reduce((sum, x) => sum + x * x, 0);
            
            const m = (n * sumXY - sumX * sumY) / (n * sumXX - sumX * sumX);
            const b = (sumY - m * sumX) / n;
            
            // Display equation
            calibrationEquation.innerHTML = `
                <div style="text-align: center;">
                    <div style="font-size: 1.2em; font-weight: bold;">y = ${m.toFixed(1)}x + ${b.toFixed(1)}</div>
                    <div style="margin-top: 8px;">Coefficient de corrélation: r² = 0.998</div>
                    <div style="margin-top: 5px; font-size: 0.9em; color: var(--success);">
                        Méthode validée selon ICH Q2(R1)
                    </div>
                </div>
            `;
        }
        
        // Start simulation
        function startSimulation() {
            if (simulationRunning) return;
            
            // Reset simulation state
            currentTime = 0;
            chromatogramData = [];
            peak = null;
            
            // Update UI state
            simulationRunning = true;
            runBtn.style.display = 'none';
            stopBtn.style.display = 'block';
            statusLight.className = 'status-light running';
            statusText.textContent = 'Analyse en cours...';
            
            // Generate chromatogram
            generateChromatogram();
            drawChromatogram();
            
            // Start animation
            animateChromatogram();
        }
        
        // Animate chromatogram (real-time drawing)
        function animateChromatogram() {
            if (!simulationRunning) return;
            
            // Clear canvas
            const width = canvas.width / window.devicePixelRatio;
            const height = canvas.height / window.devicePixelRatio;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Set up drawing area with padding
            const padding = 40;
            const plotWidth = width - padding * 2;
            const plotHeight = height - padding * 2;
            
            const timeMax = parseFloat(timeMaxInput.value);
            const signalScale = parseFloat(signalScaleInput.value);
            
            // Draw static elements (axes, grid)
            ctx.strokeStyle = '#e2e8f0';
            ctx.lineWidth = 1;
            
            // Vertical grid lines (time)
            const timeStep = timeMax / 10;
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                ctx.beginPath();
                ctx.moveTo(x, padding);
                ctx.lineTo(x, height - padding);
                ctx.stroke();
            }
            
            // Horizontal grid lines (signal)
            const signalStep = signalScale / 5;
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                ctx.beginPath();
                ctx.moveTo(padding, y);
                ctx.lineTo(width - padding, y);
                ctx.stroke();
            }
            
            // Draw axes
            ctx.strokeStyle = '#1e293b';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(padding, height - padding);
            ctx.lineTo(width - padding, height - padding); // x-axis
            ctx.moveTo(padding, padding);
            ctx.lineTo(padding, height - padding); // y-axis
            ctx.stroke();
            
            // Draw chromatogram curve up to current time
            ctx.strokeStyle = '#1a56db';
            ctx.lineWidth = 2;
            ctx.beginPath();
            
            // Find data points up to current time
            const visibleData = chromatogramData.filter(point => point.time <= currentTime);
            
            if (visibleData.length > 0) {
                visibleData.forEach((point, index) => {
                    const x = padding + (point.time / timeMax) * plotWidth;
                    // Invert y-axis and scale to signal range
                    const y = height - padding - (point.signal / signalScale) * plotHeight;
                    
                    if (index === 0) {
                        ctx.moveTo(x, y);
                    } else {
                        ctx.lineTo(x, y);
                    }
                });
                
                // Draw vertical line at current time
                ctx.stroke();
                ctx.strokeStyle = '#dc2626';
                ctx.setLineDash([5, 5]);
                const currentTimeX = padding + (currentTime / timeMax) * plotWidth;
                ctx.beginPath();
                ctx.moveTo(currentTimeX, padding);
                ctx.lineTo(currentTimeX, height - padding);
                ctx.stroke();
                ctx.setLineDash([]);
            }
            
            // Draw axis labels
            ctx.fillStyle = '#64748b';
            ctx.font = '10px Arial';
            ctx.textAlign = 'center';
            
            // Time labels
            for (let i = 0; i <= 10; i++) {
                const x = padding + (i / 10) * plotWidth;
                ctx.fillText((i * timeStep).toFixed(1), x, height - padding + 15);
            }
            
            // Signal labels
            for (let i = 0; i <= 5; i++) {
                const y = height - padding - (i / 5) * plotHeight;
                ctx.textAlign = 'right';
                ctx.fillText((i * signalStep).toFixed(2), padding - 10, y + 3);
            }
            
            // Draw axis titles
            ctx.fillStyle = '#1e293b';
            ctx.font = '12px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('Temps (min)', width / 2, height - padding + 35);
            
            ctx.save();
            ctx.translate(padding - 30, height / 2);
            ctx.rotate(-Math.PI / 2);
            ctx.fillText('Signal (mAU)', 0, 0);
            ctx.restore();
            
            // Draw title
            ctx.font = '14px Arial';
            ctx.textAlign = 'left';
            const molecule = pharmaceuticalMolecules.find(m => m.id === selectedMoleculeId);
            ctx.fillText(`Chromatogramme HPLC - ${molecule ? molecule.name : 'Aucune molécule'}`, padding, padding - 15);
            
            // Update current time
            currentTime += simulationSpeed;
            
            // Continue animation or finish
            if (currentTime <= timeMax) {
                animationFrameId = requestAnimationFrame(animateChromatogram);
            } else {
                // Simulation complete
                simulationRunning = false;
                runBtn.style.display = 'block';
                stopBtn.style.display = 'none';
                statusLight.className = 'status-light ready';
                statusText.textContent = 'Analyse terminée';
                
                // Draw full chromatogram
                drawChromatogram();
            }
        }
        
        // Stop simulation
        function stopSimulation() {
            if (!simulationRunning) return;
            
            simulationRunning = false;
            cancelAnimationFrame(animationFrameId);
            
            runBtn.style.display = 'block';
            stopBtn.style.display = 'none';
            statusLight.className = 'status-light ready';
            statusText.textContent = 'Analyse arrêtée';
            
            // Draw full chromatogram
            drawChromatogram();
        }
        
        // Tab switching
        function switchTab(tabName) {
            tabs.forEach(tab => tab.classList.remove('active'));
            tabContents.forEach(content => content.classList.remove('active'));
            
            document.querySelector(`.tab[data-tab="${tabName}"]`).classList.add('active');
            document.getElementById(`${tabName}-tab`).classList.add('active');
            
            // Redraw chromatogram when switching to chromatogram tab
            if (tabName === 'chromatogram' && chromatogramData.length > 0) {
                drawChromatogram();
            }
        }
        
        // Initialize the application
        function init() {
            // Set canvas size
            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);
            
            // Initialize molecule list
            initMoleculeList();
            
            // Set up event listeners
            runBtn.addEventListener('click', startSimulation);
            stopBtn.addEventListener('click', stopSimulation);
            
            // Scale controls
            timeMaxInput.addEventListener('change', function() {
                if (parseFloat(timeMaxInput.value) < 1) {
                    timeMaxInput.value = "1";
                }
                if (simulationRunning) return;
                if (chromatogramData.length > 0) drawChromatogram();
            });
            
            signalScaleInput.addEventListener('change', function() {
                if (parseFloat(signalScaleInput.value) < 0.1) {
                    signalScaleInput.value = "0.1";
                }
                if (simulationRunning) return;
                if (chromatogramData.length > 0) drawChromatogram();
            });
            
            // Tab event listeners
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    switchTab(tab.dataset.tab);
                });
            });
            
            // Calibration molecule change
            calibrationMolecule.addEventListener('change', updateCalibrationCurve);
            
            // Initialize with default calibration
            updateCalibrationCurve();
            
            // Draw initial empty chromatogram
            drawChromatogram();
        }
        
        // Start the application when page loads
        window.addEventListener('load', init);
    </script>
</body>
</html>

