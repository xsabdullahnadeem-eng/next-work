[index.html](https://github.com/user-attachments/files/24371754/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tic Tac Toe Pro | Play vs Computer or Friend</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #6a11cb;
            --secondary: #2575fc;
            --accent-x: #ff6b6b;
            --accent-o: #4ecdc4;
            --dark: #2c3e50;
            --light: #f8f9fa;
            --success: #1dd1a1;
            --warning: #feca57;
            --danger: #ff6b6b;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            --border-radius: 16px;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            padding: 20px;
            color: var(--dark);
            overflow-x: hidden;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            background-color: rgba(255, 255, 255, 0.97);
            border-radius: 24px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
            animation: fadeIn 0.8s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        header {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            padding: 25px 30px;
            position: relative;
            overflow: hidden;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
            z-index: 2;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-icon {
            font-size: 3rem;
            background: rgba(255, 255, 255, 0.15);
            padding: 15px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
        }

        .logo-text h1 {
            font-size: 2.5rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .logo-text p {
            opacity: 0.9;
            font-size: 1rem;
        }

        .header-buttons {
            display: flex;
            gap: 15px;
        }

        .header-btn {
            background: rgba(255, 255, 255, 0.15);
            border: none;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
            cursor: pointer;
            transition: var(--transition);
            backdrop-filter: blur(10px);
        }

        .header-btn:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-3px);
        }

        .header-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.1;
            z-index: 1;
        }

        .header-bg div {
            position: absolute;
            font-size: 5rem;
            opacity: 0.5;
        }

        .game-container {
            display: flex;
            flex-wrap: wrap;
            min-height: 650px;
        }

        .left-panel {
            flex: 1.2;
            padding: 30px;
            min-width: 400px;
            display: flex;
            flex-direction: column;
            background: rgba(248, 249, 250, 0.8);
            border-right: 1px solid rgba(0, 0, 0, 0.05);
        }

        .right-panel {
            flex: 1;
            padding: 30px;
            min-width: 350px;
            display: flex;
            flex-direction: column;
            gap: 25px;
            background: white;
        }

        .game-mode-selector {
            background: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--shadow);
            margin-bottom: 25px;
        }

        .mode-title {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: var(--primary);
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .mode-title i {
            font-size: 1.8rem;
        }

        .mode-buttons {
            display: flex;
            gap: 15px;
        }

        .mode-btn {
            flex: 1;
            padding: 20px 15px;
            border: none;
            border-radius: 12px;
            background: var(--light);
            color: var(--dark);
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            border: 2px solid transparent;
            position: relative;
            overflow: hidden;
        }

        .mode-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }

        .mode-btn.active {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border-color: var(--primary);
        }

        .mode-btn.active::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transform: translateX(-100%);
            animation: shimmer 2s infinite;
        }

        @keyframes shimmer {
            100% { transform: translateX(100%); }
        }

        .mode-icon {
            font-size: 2.2rem;
            margin-bottom: 5px;
        }

        .mode-name {
            font-size: 1.2rem;
        }

        .mode-desc {
            font-size: 0.85rem;
            opacity: 0.9;
            text-align: center;
            margin-top: 5px;
        }

        .difficulty-selector {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid rgba(0, 0, 0, 0.1);
        }

        .difficulty-title {
            font-size: 1.1rem;
            margin-bottom: 15px;
            color: var(--dark);
            font-weight: 600;
        }

        .difficulty-buttons {
            display: flex;
            gap: 12px;
        }

        .difficulty-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            background: var(--light);
            color: var(--dark);
            cursor: pointer;
            transition: var(--transition);
            font-weight: 600;
        }

        .difficulty-btn:hover {
            background: rgba(106, 17, 203, 0.1);
        }

        .difficulty-btn.active {
            background: var(--primary);
            color: white;
            box-shadow: 0 5px 15px rgba(106, 17, 203, 0.3);
        }

        .game-status {
            background: white;
            border-radius: var(--border-radius);
            padding: 25px;
            text-align: center;
            box-shadow: var(--shadow);
            margin-bottom: 25px;
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            border-left: 6px solid var(--primary);
        }

        .status-text {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 8px;
            color: var(--primary);
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .status-subtext {
            color: #666;
            font-size: 1.1rem;
        }

        .game-board-container {
            position: relative;
            margin-bottom: 30px;
        }

        .game-board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-gap: 18px;
            width: 100%;
            max-width: 450px;
            margin: 0 auto;
            aspect-ratio: 1/1;
            background: white;
            padding: 20px;
            border-radius: var(--border-radius);
            box-shadow: var(--shadow);
            position: relative;
        }

        .cell {
            background: var(--light);
            border-radius: 16px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 5.5rem;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            border: 3px solid transparent;
            position: relative;
            overflow: hidden;
        }

        .cell:hover {
            transform: scale(1.05);
            border-color: var(--secondary);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            background: white;
        }

        .cell.x {
            color: var(--accent-x);
        }

        .cell.o {
            color: var(--accent-o);
        }

        .cell.winning {
            animation: pulse 1.5s infinite;
            background: linear-gradient(45deg, rgba(106, 17, 203, 0.1), rgba(37, 117, 252, 0.1));
            box-shadow: 0 0 25px rgba(106, 17, 203, 0.3);
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .cell::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.8), transparent);
            transform: translateX(-100%);
        }

        .cell:hover::before {
            animation: shimmer 0.8s;
        }

        .ai-thinking {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.9);
            display: none;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            border-radius: var(--border-radius);
            z-index: 10;
            backdrop-filter: blur(5px);
        }

        .ai-text {
            font-size: 1.5rem;
            margin-top: 20px;
            font-weight: 700;
            color: var(--primary);
        }

        .spinner {
            width: 70px;
            height: 70px;
            border: 6px solid rgba(106, 17, 203, 0.1);
            border-radius: 50%;
            border-top-color: var(--primary);
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            100% { transform: rotate(360deg); }
        }

        .game-controls {
            display: flex;
            gap: 15px;
            width: 100%;
            max-width: 450px;
            margin: 0 auto;
        }

        .control-btn {
            flex: 1;
            padding: 20px 15px;
            border: none;
            border-radius: 12px;
            font-weight: 700;
            font-size: 1.1rem;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .reset-btn {
            background: var(--light);
            color: var(--dark);
            border: 2px solid #e9ecef;
        }

        .reset-btn:hover {
            background: #f1f3f5;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .newgame-btn {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            box-shadow: 0 5px 20px rgba(106, 17, 203, 0.3);
        }

        .newgame-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(106, 17, 203, 0.4);
        }

        .sound-toggle {
            width: 70px;
            background: var(--light);
            color: var(--dark);
            border: 2px solid #e9ecef;
        }

        .sound-toggle.active {
            background: var(--success);
            color: white;
            border-color: var(--success);
        }

        .player-info {
            display: flex;
            justify-content: space-between;
            gap: 20px;
            margin-bottom: 10px;
        }

        .player-card {
            flex: 1;
            background: white;
            border-radius: var(--border-radius);
            padding: 25px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: var(--shadow);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .player-card.active {
            border: 3px solid var(--primary);
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
        }

        .player-card.x {
            border-top: 6px solid var(--accent-x);
        }

        .player-card.o {
            border-top: 6px solid var(--accent-o);
        }

        .player-card.ai {
            border-top: 6px solid var(--secondary);
        }

        .player-icon {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            margin-bottom: 15px;
            color: white;
            font-weight: 800;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
        }

        .player-card.x .player-icon {
            background: linear-gradient(135deg, var(--accent-x), #ff8e8e);
        }

        .player-card.o .player-icon {
            background: linear-gradient(135deg, var(--accent-o), #7ae6de);
        }

        .player-card.ai .player-icon {
            background: linear-gradient(135deg, var(--secondary), #6a8dfc);
        }

        .player-name {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--dark);
        }

        .player-type {
            font-size: 0.9rem;
            padding: 4px 12px;
            border-radius: 20px;
            background: rgba(0, 0, 0, 0.05);
            margin-bottom: 15px;
            font-weight: 600;
        }

        .player-card.x .player-type {
            color: var(--accent-x);
        }

        .player-card.o .player-type {
            color: var(--accent-o);
        }

        .player-score {
            font-size: 3rem;
            font-weight: 900;
            color: var(--primary);
            text-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .stats-section {
            background: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--shadow);
        }

        .stats-title {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: var(--primary);
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .stat-box {
            background: var(--light);
            border-radius: 12px;
            padding: 20px 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            transition: var(--transition);
        }

        .stat-box:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
        }

        .stat-value {
            font-size: 2.5rem;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 0.95rem;
            color: #666;
            font-weight: 600;
        }

        .history-section {
            background: white;
            border-radius: var(--border-radius);
            padding: 25px;
            box-shadow: var(--shadow);
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .history-title {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: var(--primary);
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .history-list {
            flex-grow: 1;
            overflow-y: auto;
            max-height: 250px;
            padding-right: 5px;
        }

        .history-item {
            padding: 15px;
            margin-bottom: 12px;
            border-radius: 12px;
            background: var(--light);
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: var(--transition);
            border-left: 5px solid transparent;
        }

        .history-item:hover {
            transform: translateX(5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
        }

        .history-item.win {
            border-left-color: var(--success);
        }

        .history-item.draw {
            border-left-color: var(--warning);
        }

        .history-item.lose {
            border-left-color: var(--danger);
        }

        .history-move {
            font-weight: 600;
            font-size: 1.05rem;
        }

        .history-result {
            font-size: 0.9rem;
            padding: 6px 12px;
            border-radius: 20px;
            font-weight: 700;
        }

        .win .history-result {
            background: rgba(29, 209, 161, 0.15);
            color: var(--success);
        }

        .draw .history-result {
            background: rgba(254, 202, 87, 0.15);
            color: #d4a000;
        }

        .lose .history-result {
            background: rgba(255, 107, 107, 0.15);
            color: var(--danger);
        }

        .confetti {
            position: fixed;
            width: 15px;
            height: 15px;
            background-color: var(--accent-x);
            top: 0;
            opacity: 0;
            z-index: 1000;
        }

        @keyframes confettiRain {
            0% { opacity: 1; top: -100px; transform: rotate(0deg); }
            100% { opacity: 0; top: 100vh; transform: rotate(360deg); }
        }

        footer {
            text-align: center;
            padding: 25px;
            color: #666;
            font-size: 0.95rem;
            border-top: 1px solid #eee;
            background: white;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 25px;
            margin-top: 15px;
        }

        .footer-link {
            color: var(--primary);
            text-decoration: none;
            font-weight: 700;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .footer-link:hover {
            color: var(--secondary);
            text-decoration: underline;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s ease;
        }

        .modal-content {
            background: white;
            border-radius: var(--border-radius);
            padding: 35px;
            max-width: 500px;
            width: 90%;
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
            animation: slideUp 0.5s ease;
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(60px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .modal-title {
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--primary);
            font-weight: 800;
        }

        .modal-text {
            margin-bottom: 30px;
            line-height: 1.7;
            font-size: 1.1rem;
        }

        .modal-buttons {
            display: flex;
            justify-content: flex-end;
            gap: 15px;
        }

        .modal-btn {
            padding: 14px 28px;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
            font-size: 1.05rem;
        }

        .modal-close {
            background: var(--light);
            color: var(--dark);
        }

        .modal-primary {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
        }

        @media (max-width: 992px) {
            .game-container {
                flex-direction: column;
            }
            
            .left-panel, .right-panel {
                min-width: 100%;
            }
            
            .left-panel {
                border-right: none;
                border-bottom: 1px solid rgba(0, 0, 0, 0.05);
            }
            
            .cell {
                font-size: 4.5rem;
            }
            
            .player-info {
                flex-direction: column;
            }
            
            .mode-buttons {
                flex-direction: column;
            }
        }

        @media (max-width: 576px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
                text-align: center;
            }
            
            .header-buttons {
                width: 100%;
                justify-content: center;
            }
            
            .cell {
                font-size: 3.5rem;
            }
            
            .player-icon {
                width: 70px;
                height: 70px;
                font-size: 2.8rem;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .game-controls {
                flex-wrap: wrap;
            }
            
            .sound-toggle {
                order: -1;
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">
                        <i class="fas fa-times-circle"></i>
                    </div>
                    <div class="logo-text">
                        <h1>Tic Tac Toe Pro</h1>
                        <p>Play against Computer or with a Friend</p>
                    </div>
                </div>
                <div class="header-buttons">
                    <button class="header-btn" id="soundToggle" title="Toggle sound">
                        <i class="fas fa-volume-up"></i>
                    </button>
                    <button class="header-btn" id="helpBtn" title="How to play">
                        <i class="fas fa-question-circle"></i>
                    </button>
                    <button class="header-btn" id="themeBtn" title="Change theme">
                        <i class="fas fa-palette"></i>
                    </button>
                </div>
            </div>
            <div class="header-bg">
                <div style="top: 10%; left: 5%;">X</div>
                <div style="top: 20%; right: 10%;">O</div>
                <div style="bottom: 15%; left: 15%;">X</div>
                <div style="bottom: 25%; right: 20%;">O</div>
            </div>
        </header>
        
        <div class="game-container">
            <!-- Left Panel: Game Board & Controls -->
            <div class="left-panel">
                <div class="game-mode-selector">
                    <div class="mode-title">
                        <i class="fas fa-gamepad"></i> Select Game Mode
                    </div>
                    <div class="mode-buttons">
                        <button class="mode-btn active" data-mode="friend">
                            <div class="mode-icon">
                                <i class="fas fa-user-friends"></i>
                            </div>
                            <div class="mode-name">Play with Friend</div>
                            <div class="mode-desc">Two players on the same device</div>
                        </button>
                        <button class="mode-btn" data-mode="computer">
                            <div class="mode-icon">
                                <i class="fas fa-robot"></i>
                            </div>
                            <div class="mode-name">Play vs Computer</div>
                            <div class="mode-desc">Challenge the AI opponent</div>
                        </button>
                    </div>
                    
                    <div class="difficulty-selector" id="difficultySelector">
                        <div class="difficulty-title">AI Difficulty Level:</div>
                        <div class="difficulty-buttons">
                            <button class="difficulty-btn active" data-difficulty="easy">Easy</button>
                            <button class="difficulty-btn" data-difficulty="medium">Medium</button>
                            <button class="difficulty-btn" data-difficulty="hard">Hard</button>
                        </div>
                    </div>
                </div>
                
                <div class="game-status">
                    <div class="status-text" id="statusText">Player X's Turn</div>
                    <div class="status-subtext" id="statusSubtext">Click on any empty cell to make a move</div>
                </div>
                
                <div class="game-board-container">
                    <div class="game-board" id="gameBoard">
                        <!-- Cells will be generated by JavaScript -->
                    </div>
                    
                    <div class="ai-thinking" id="aiThinking">
                        <div class="spinner"></div>
                        <div class="ai-text">AI is thinking...</div>
                    </div>
                </div>
                
                <div class="game-controls">
                    <button class="control-btn reset-btn" id="resetBtn">
                        <i class="fas fa-redo-alt"></i> Reset Game
                    </button>
                    <button class="control-btn sound-toggle" id="soundBtn">
                        <i class="fas fa-volume-up"></i> Sound On
                    </button>
                    <button class="control-btn newgame-btn" id="newGameBtn">
                        <i class="fas fa-plus-circle"></i> New Game
                    </button>
                </div>
            </div>
            
            <!-- Right Panel: Player Info & Stats -->
            <div class="right-panel">
                <div class="player-info">
                    <div class="player-card x active" id="playerXCard">
                        <div class="player-icon">X</div>
                        <div class="player-name" id="playerXName">Player X</div>
                        <div class="player-type" id="playerXType">Human</div>
                        <div class="player-score" id="playerXScore">0</div>
                    </div>
                    <div class="player-card o" id="playerOCard">
                        <div class="player-icon">O</div>
                        <div class="player-name" id="playerOName">Player O</div>
                        <div class="player-type" id="playerOType">Human</div>
                        <div class="player-score" id="playerOScore">0</div>
                    </div>
                </div>
                
                <div class="stats-section">
                    <div class="stats-title">
                        <i class="fas fa-chart-bar"></i> Game Statistics
                    </div>
                    <div class="stats-grid">
                        <div class="stat-box">
                            <div class="stat-value" id="totalGames">0</div>
                            <div class="stat-label">Total Games</div>
                        </div>
                        <div class="stat-box">
                            <div class="stat-value" id="xWins">0</div>
                            <div class="stat-label">X Wins</div>
                        </div>
                        <div class="stat-box">
                            <div class="stat-value" id="oWins">0</div>
                            <div class="stat-label">O Wins</div>
                        </div>
                        <div class="stat-box">
                            <div class="stat-value" id="draws">0</div>
                            <div class="stat-label">Draws</div>
                        </div>
                    </div>
                </div>
                
                <div class="history-section">
                    <div class="history-title">
                        <i class="fas fa-history"></i> Game History
                    </div>
                    <div class="history-list" id="historyList">
                        <!-- History items will be added here -->
                    </div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>Tic Tac Toe Pro | Created with HTML, CSS & JavaScript | Play vs Computer or with a Friend</p>
            <div class="footer-links">
                <a href="#" class="footer-link" id="howToPlayLink">
                    <i class="fas fa-info-circle"></i> How to Play
                </a>
                <a href="#" class="footer-link" id="strategiesLink">
                    <i class="fas fa-chess"></i> Strategies
                </a>
                <a href="#" class="footer-link" id="aboutLink">
                    <i class="fas fa-code"></i> About
                </a>
            </div>
        </footer>
    </div>
    
    <!-- How to Play Modal -->
    <div class="modal" id="howToPlayModal">
        <div class="modal-content">
            <h2 class="modal-title">How to Play Tic Tac Toe</h2>
            <div class="modal-text">
                <p><strong>Objective:</strong> Be the first player to get 3 of your marks in a row (horizontally, vertically, or diagonally).</p>
                <p><strong>Game Modes:</strong></p>
                <ul style="margin-left: 20px; margin-bottom: 15px;">
                    <li><strong>Play with Friend:</strong> Two players take turns on the same device.</li>
                    <li><strong>Play vs Computer:</strong> Play against an AI opponent with three difficulty levels:
                        <ul style="margin-left: 20px; margin-top: 8px;">
                            <li><strong>Easy:</strong> AI makes random moves</li>
                            <li><strong>Medium:</strong> AI uses basic strategy</li>
                            <li><strong>Hard:</strong> AI uses Minimax algorithm (unbeatable)</li>
                        </ul>
                    </li>
                </ul>
                <p><strong>Gameplay:</strong> Players take turns placing X or O on the 3x3 grid. The first player to get 3 in a row wins. If all 9 squares are filled without a winner, the game is a draw.</p>
            </div>
            <div class="modal-buttons">
                <button class="modal-btn modal-close" id="closeHowToPlay">Got it!</button>
            </div>
        </div>
    </div>
    
    <!-- Win Celebration Confetti -->
    <div id="confettiContainer"></div>
    
    <script>
        // Game state variables
        let currentPlayer = 'X';
        let gameBoard = ['', '', '', '', '', '', '', '', ''];
        let gameActive = true;
        let gameMode = 'friend'; // 'friend' or 'computer'
        let aiDifficulty = 'easy'; // 'easy', 'medium', 'hard'
        let soundEnabled = true;
        let scores = { X: 0, O: 0 };
        let gameStats = { total: 0, xWins: 0, oWins: 0, draws: 0 };
        let gameHistory = [];
        let currentTheme = 0;
        const themes = [
            { primary: '#6a11cb', secondary: '#2575fc', accentX: '#ff6b6b', accentO: '#4ecdc4' },
            { primary: '#1dd1a1', secondary: '#10ac84', accentX: '#ff9ff3', accentO: '#54a0ff' },
            { primary: '#f368e0', secondary: '#ff9f43', accentX: '#48dbfb', accentO: '#1dd1a1' },
            { primary: '#341f97', secondary: '#5f27cd', accentX: '#ff9ff3', accentO: '#feca57' }
        ];

        // Winning combinations
        const winningConditions = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8], // rows
            [0, 3, 6], [1, 4, 7], [2, 5, 8], // columns
            [0, 4, 8], [2, 4, 6]             // diagonals
        ];

        // DOM elements
        const statusText = document.getElementById('statusText');
        const statusSubtext = document.getElementById('statusSubtext');
        const gameBoardElement = document.getElementById('gameBoard');
        const resetButton = document.getElementById('resetBtn');
        const newGameButton = document.getElementById('newGameBtn');
        const soundButton = document.getElementById('soundBtn');
        const soundToggle = document.getElementById('soundToggle');
        const playerXCard = document.getElementById('playerXCard');
        const playerOCard = document.getElementById('playerOCard');
        const playerXName = document.getElementById('playerXName');
        const playerOName = document.getElementById('playerOName');
        const playerXType = document.getElementById('playerXType');
        const playerOType = document.getElementById('playerOType');
        const playerXScore = document.getElementById('playerXScore');
        const playerOScore = document.getElementById('playerOScore');
        const historyList = document.getElementById('historyList');
        const modeButtons = document.querySelectorAll('.mode-btn');
        const difficultyButtons = document.querySelectorAll('.difficulty-btn');
        const difficultySelector = document.getElementById('difficultySelector');
        const aiThinking = document.getElementById('aiThinking');
        const totalGames = document.getElementById('totalGames');
        const xWins = document.getElementById('xWins');
        const oWins = document.getElementById('oWins');
        const draws = document.getElementById('draws');
        const howToPlayModal = document.getElementById('howToPlayModal');
        const helpBtn = document.getElementById('helpBtn');
        const closeHowToPlay = document.getElementById('closeHowToPlay');
        const howToPlayLink = document.getElementById('howToPlayLink');
        const themeBtn = document.getElementById('themeBtn');
        const confettiContainer = document.getElementById('confettiContainer');
        const strategiesLink = document.getElementById('strategiesLink');
        const aboutLink = document.getElementById('aboutLink');

        // Audio context for sound effects
        let audioContext;
        let sounds = {};

        // Initialize the game board
        function initializeBoard() {
            gameBoardElement.innerHTML = '';
            
            for (let i = 0; i < 9; i++) {
                const cell = document.createElement('div');
                cell.classList.add('cell');
                cell.setAttribute('data-index', i);
                cell.addEventListener('click', () => handleCellClick(i));
                gameBoardElement.appendChild(cell);
            }
            
            updateBoard();
            loadFromLocalStorage();
            updatePlayerTypes();
        }

        // Create audio context for sound effects
        function initAudio() {
            if (!audioContext) {
                audioContext = new (window.AudioContext || window.webkitAudioContext)();
            }
        }

        // Play sound effect
        function playSound(frequency, duration, type = 'sine', volume = 0.3) {
            if (!soundEnabled || !audioContext) return;
            
            try {
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = frequency;
                oscillator.type = type;
                
                gainNode.gain.setValueAtTime(volume, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + duration);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + duration);
            } catch (e) {
                console.log("Audio error:", e);
            }
        }

        // Play move sound
        function playMoveSound() {
            playSound(523.25, 0.1); // C5
        }

        // Play win sound
        function playWinSound() {
            playSound(659.25, 0.2); // E5
            setTimeout(() => playSound(783.99, 0.25), 150); // G5
            setTimeout(() => playSound(1046.50, 0.3), 300); // C6
        }

        // Play draw sound
        function playDrawSound() {
            playSound(392.00, 0.2, 'sawtooth'); // G4
            setTimeout(() => playSound(349.23, 0.3, 'sawtooth'), 200); // F4
        }

        // Handle cell click
        function handleCellClick(index) {
            // Check if cell is empty and game is active
            if (gameBoard[index] !== '' || !gameActive) return;
            
            // In computer mode, only allow human player to click
            if (gameMode === 'computer' && currentPlayer === 'O') return;
            
            // Make move
            gameBoard[index] = currentPlayer;
            playMoveSound();
            
            // Check for win or draw
            const win = checkWin();
            const draw = checkDraw();
            
            // Update UI
            updateBoard();
            
            if (win) {
                handleWin();
            } else if (draw) {
                handleDraw();
            } else {
                // Switch player
                currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
                updateStatus();
                updatePlayerIndicators();
                
                // Add to history
                addToHistory(`Move ${gameStats.total + 1}: ${currentPlayer === 'X' ? 'O' : 'X'} placed at (${Math.floor(index/3)+1},${(index%3)+1})`);
                
                // If AI's turn and in computer mode
                if (gameMode === 'computer' && currentPlayer === 'O' && gameActive) {
                    setTimeout(makeAIMove, 600);
                }
            }
        }

        // Make AI move based on difficulty
        function makeAIMove() {
            if (!gameActive) return;
            
            // Show AI thinking indicator
            aiThinking.style.display = 'flex';
            
            // Simulate thinking time based on difficulty
            let thinkTime = 600;
            if (aiDifficulty === 'medium') thinkTime = 900;
            if (aiDifficulty === 'hard') thinkTime = 1200;
            
            setTimeout(() => {
                let moveIndex;
                
                // Different AI strategies based on difficulty
                if (aiDifficulty === 'easy') {
                    // Easy: Random moves with some basic logic
                    moveIndex = getEasyAIMove();
                } else if (aiDifficulty === 'medium') {
                    // Medium: Mix of random and strategic moves
                    moveIndex = getMediumAIMove();
                } else {
                    // Hard: Minimax algorithm (unbeatable)
                    moveIndex = getHardAIMove();
                }
                
                // Make the move
                if (moveIndex !== -1) {
                    gameBoard[moveIndex] = 'O';
                    playMoveSound();
                    
                    // Check for win or draw
                    const win = checkWin();
                    const draw = checkDraw();
                    
                    // Update UI
                    updateBoard();
                    
                    if (win) {
                        handleWin();
                    } else if (draw) {
                        handleDraw();
                    } else {
                        currentPlayer = 'X';
                        updateStatus();
                        updatePlayerIndicators();
                        
                        // Add to history
                        addToHistory(`Move ${gameStats.total + 1}: AI placed at (${Math.floor(moveIndex/3)+1},${(moveIndex%3)+1})`);
                    }
                }
                
                // Hide AI thinking indicator
                aiThinking.style.display = 'none';
            }, thinkTime);
        }

        // Get easy AI move (mostly random with some logic)
        function getEasyAIMove() {
            // Check if AI can win
            for (let i = 0; i < 9; i++) {
                if (gameBoard[i] === '') {
                    gameBoard[i] = 'O';
                    if (checkWin()) {
                        gameBoard[i] = '';
                        return i;
                    }
                    gameBoard[i] = '';
                }
            }
            
            // 70% chance to take center if available
            if (gameBoard[4] === '' && Math.random() < 0.7) return 4;
            
            // Otherwise random
            return getRandomMove();
        }

        // Get medium AI move (more strategic)
        function getMediumAIMove() {
            // Check if AI can win
            for (let i = 0; i < 9; i++) {
                if (gameBoard[i] === '') {
                    gameBoard[i] = 'O';
                    if (checkWin()) {
                        gameBoard[i] = '';
                        return i;
                    }
                    gameBoard[i] = '';
                }
            }
            
            // Check if player can win and block
            for (let i = 0; i < 9; i++) {
                if (gameBoard[i] === '') {
                    gameBoard[i] = 'X';
                    if (checkWin()) {
                        gameBoard[i] = '';
                        return i;
                    }
                    gameBoard[i] = '';
                }
            }
            
            // Take center if available
            if (gameBoard[4] === '') return 4;
            
            // Take corners if available
            const corners = [0, 2, 6, 8];
            const availableCorners = corners.filter(i => gameBoard[i] === '');
            if (availableCorners.length > 0) {
                return availableCorners[Math.floor(Math.random() * availableCorners.length)];
            }
            
            // Otherwise random
            return getRandomMove();
        }

        // Get hard AI move using minimax algorithm
        function getHardAIMove() {
            return getBestMove();
        }

        // Get random available move
        function getRandomMove() {
            const availableMoves = gameBoard
                .map((cell, index) => cell === '' ? index : null)
                .filter(val => val !== null);
            
            if (availableMoves.length === 0) return -1;
            
            return availableMoves[Math.floor(Math.random() * availableMoves.length)];
        }

        // Minimax algorithm for hard difficulty
        function getBestMove() {
            let bestScore = -Infinity;
            let bestMove;
            
            for (let i = 0; i < 9; i++) {
                if (gameBoard[i] === '') {
                    gameBoard[i] = 'O';
                    let score = minimax(gameBoard, 0, false);
                    gameBoard[i] = '';
                    
                    if (score > bestScore) {
                        bestScore = score;
                        bestMove = i;
                    }
                }
            }
            
            return bestMove;
        }

        // Minimax algorithm
        function minimax(board, depth, isMaximizing) {
            // Check terminal states
            const winner = checkWinner(board);
            if (winner === 'O') return 10 - depth;
            if (winner === 'X') return depth - 10;
            if (isBoardFull(board)) return 0;
            
            if (isMaximizing) {
                let bestScore = -Infinity;
                for (let i = 0; i < 9; i++) {
                    if (board[i] === '') {
                        board[i] = 'O';
                        let score = minimax(board, depth + 1, false);
                        board[i] = '';
                        bestScore = Math.max(score, bestScore);
                    }
                }
                return bestScore;
            } else {
                let bestScore = Infinity;
                for (let i = 0; i < 9; i++) {
                    if (board[i] === '') {
                        board[i] = 'X';
                        let score = minimax(board, depth + 1, true);
                        board[i] = '';
                        bestScore = Math.min(score, bestScore);
                    }
                }
                return bestScore;
            }
        }

        // Check for winner on a given board
        function checkWinner(board) {
            for (let condition of winningConditions) {
                const [a, b, c] = condition;
                if (board[a] && board[a] === board[b] && board[a] === board[c]) {
                    return board[a];
                }
            }
            return null;
        }

        // Check if board is full
        function isBoardFull(board) {
            return board.every(cell => cell !== '');
        }

        // Check for win
        function checkWin() {
            for (let condition of winningConditions) {
                const [a, b, c] = condition;
                if (gameBoard[a] && 
                    gameBoard[a] === gameBoard[b] && 
                    gameBoard[a] === gameBoard[c]) {
                    return true;
                }
            }
            return false;
        }

        // Check for draw
        function checkDraw() {
            return !gameBoard.includes('') && !checkWin();
        }

        // Handle win
        function handleWin() {
            gameActive = false;
            scores[currentPlayer]++;
            gameStats.total++;
            gameStats[currentPlayer === 'X' ? 'xWins' : 'oWins']++;
            
            // Update UI
            updateScores();
            updateStats();
            
            // Highlight winning cells
            for (let condition of winningConditions) {
                const [a, b, c] = condition;
                if (gameBoard[a] && 
                    gameBoard[a] === gameBoard[b] && 
                    gameBoard[a] === gameBoard[c]) {
                    document.querySelector(`.cell[data-index="${a}"]`).classList.add('winning');
                    document.querySelector(`.cell[data-index="${b}"]`).classList.add('winning');
                    document.querySelector(`.cell[data-index="${c}"]`).classList.add('winning');
                }
            }
            
            // Update status
            const winnerName = currentPlayer === 'X' ? 'Player X' : (gameMode === 'computer' ? 'Computer (O)' : 'Player O');
            statusText.textContent = `${winnerName} Wins!`;
            statusText.style.color = currentPlayer === 'X' ? 'var(--accent-x)' : 'var(--accent-o)';
            statusSubtext.textContent = 'Congratulations!';
            
            // Play win sound
            playWinSound();
            
            // Add confetti
            createConfetti();
            
            // Add to history
            const resultText = gameMode === 'computer' && currentPlayer === 'O' ? 'Computer wins!' : `${currentPlayer} wins!`;
            addToHistory(`Game ${gameStats.total}: ${resultText}`, 'win');
            
            // Save to local storage
            saveToLocalStorage();
        }

        // Handle draw
        function handleDraw() {
            gameActive = false;
            gameStats.total++;
            gameStats.draws++;
            
            // Update UI
            updateStats();
            
            // Update status
            statusText.textContent = "It's a Draw!";
            statusText.style.color = 'var(--warning)';
            statusSubtext.textContent = 'No winner this time. Try again!';
            
            // Play draw sound
            playDrawSound();
            
            // Add to history
            addToHistory(`Game ${gameStats.total}: Draw game`, 'draw');
            
            // Save to local storage
            saveToLocalStorage();
        }

        // Update the game board UI
        function updateBoard() {
            const cells = document.querySelectorAll('.cell');
            
            cells.forEach((cell, index) => {
                // Clear previous content and classes
                cell.textContent = '';
                cell.classList.remove('x', 'o', 'winning');
                
                // Add content based on game state
                if (gameBoard[index] === 'X') {
                    cell.classList.add('x');
                    cell.textContent = 'X';
                } else if (gameBoard[index] === 'O') {
                    cell.classList.add('o');
                    cell.textContent = 'O';
                }
            });
        }

        // Update game status
        function updateStatus() {
            if (gameActive) {
                if (gameMode === 'computer' && currentPlayer === 'O') {
                    statusText.textContent = "Computer's Turn";
                    statusSubtext.textContent = 'The AI is thinking...';
                } else {
                    const playerName = currentPlayer === 'X' ? 'Player X' : (gameMode === 'computer' ? 'Your' : 'Player O');
                    statusText.textContent = `${playerName}'s Turn`;
                    statusSubtext.textContent = 'Click on any empty cell to make a move';
                }
                
                statusText.style.color = 'var(--primary)';
            }
        }

        // Update player indicators
        function updatePlayerIndicators() {
            if (currentPlayer === 'X') {
                playerXCard.classList.add('active');
                playerOCard.classList.remove('active');
            } else {
                playerOCard.classList.add('active');
                playerXCard.classList.remove('active');
            }
        }

        // Update player types based on game mode
        function updatePlayerTypes() {
            if (gameMode === 'computer') {
                playerOName.textContent = 'Computer';
                playerOType.textContent = 'AI';
                playerOCard.classList.add('ai');
            } else {
                playerOName.textContent = 'Player O';
                playerOType.textContent = 'Human';
                playerOCard.classList.remove('ai');
            }
        }

        // Update scores
        function updateScores() {
            playerXScore.textContent = scores.X;
            playerOScore.textContent = scores.O;
        }

        // Update statistics
        function updateStats() {
            totalGames.textContent = gameStats.total;
            xWins.textContent = gameStats.xWins;
            oWins.textContent = gameStats.oWins;
            draws.textContent = gameStats.draws;
        }

        // Add entry to game history
        function addToHistory(entry, result = '') {
            const historyItem = document.createElement('div');
            
            if (result) {
                historyItem.classList.add('history-item', result);
            } else {
                historyItem.classList.add('history-item');
            }
            
            const timestamp = new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
            
            let resultBadge = '';
            if (result === 'win') resultBadge = '<span class="history-result">Win</span>';
            if (result === 'draw') resultBadge = '<span class="history-result">Draw</span>';
            if (result === 'lose') resultBadge = '<span class="history-result">Lose</span>';
            
            historyItem.innerHTML = `
                <div class="history-move">${entry}</div>
                ${resultBadge ? resultBadge : `<div class="history-time">${timestamp}</div>`}
            `;
            
            historyList.prepend(historyItem);
            gameHistory.unshift({entry, timestamp, result});
            
            // Keep only last 10 history items
            if (historyList.children.length > 10) {
                historyList.removeChild(historyList.lastChild);
                gameHistory.pop();
            }
            
            // Scroll to top
            historyList.scrollTop = 0;
        }

        // Reset the game (keep scores)
        function resetGame() {
            gameBoard = ['', '', '', '', '', '', '', '', ''];
            gameActive = true;
            currentPlayer = 'X';
            
            updateBoard();
            updateStatus();
            updatePlayerIndicators();
            
            // Hide AI thinking if visible
            aiThinking.style.display = 'none';
            
            // Add to history
            addToHistory('Game reset. New game started.');
        }

        // Start a new game (reset everything)
        function newGame() {
            scores = { X: 0, O: 0 };
            gameStats = { total: 0, xWins: 0, oWins: 0, draws: 0 };
            updateScores();
            updateStats();
            resetGame();
            
            // Clear history
            historyList.innerHTML = '';
            gameHistory = [];
            
            // Add initial history entry
            addToHistory('New game started. All scores reset.');
            
            // Save to local storage
            saveToLocalStorage();
        }

        // Toggle sound
        function toggleSound() {
            soundEnabled = !soundEnabled;
            soundButton.classList.toggle('active', soundEnabled);
            soundToggle.querySelector('i').className = soundEnabled ? 'fas fa-volume-up' : 'fas fa-volume-mute';
            soundButton.innerHTML = soundEnabled ? '<i class="fas fa-volume-up"></i> Sound On' : '<i class="fas fa-volume-mute"></i> Sound Off';
            
            // Initialize audio context if needed
            if (soundEnabled) {
                initAudio();
            }
            
            // Save preference to local storage
            localStorage.setItem('ticTacToeSoundEnabled', soundEnabled);
        }

        // Change game mode
        function changeGameMode(mode) {
            gameMode = mode;
            
            // Update UI
            modeButtons.forEach(btn => {
                if (btn.getAttribute('data-mode') === mode) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });
            
            // Show/hide difficulty selector
            difficultySelector.style.display = mode === 'computer' ? 'block' : 'none';
            
            // Update player types
            updatePlayerTypes();
            
            // Reset game if changing mode mid-game
            if (gameActive) {
                resetGame();
            }
            
            // Update status
            updateStatus();
            
            // Add to history
            addToHistory(`Switched to ${mode === 'friend' ? 'Player vs Friend' : 'Player vs Computer'} mode`);
        }

        // Change AI difficulty
        function changeDifficulty(difficulty) {
            aiDifficulty = difficulty;
            
            // Update UI
            difficultyButtons.forEach(btn => {
                if (btn.getAttribute('data-difficulty') === difficulty) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });
            
            // Add to history
            addToHistory(`AI difficulty set to ${difficulty}`);
        }

        // Create confetti animation
        function createConfetti() {
            confettiContainer.innerHTML = '';
            const colors = ['var(--accent-x)', 'var(--accent-o)', 'var(--primary)', 'var(--secondary)', 'var(--success)', 'var(--warning)'];
            
            for (let i = 0; i < 200; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.width = Math.random() * 15 + 5 + 'px';
                confetti.style.height = Math.random() * 15 + 5 + 'px';
                confetti.style.borderRadius = Math.random() > 0.5 ? '50%' : '0';
                confetti.style.animation = `confettiRain ${Math.random() * 3 + 2}s linear forwards`;
                confetti.style.animationDelay = Math.random() * 5 + 's';
                confettiContainer.appendChild(confetti);
            }
            
            // Remove confetti after animation
            setTimeout(() => {
                confettiContainer.innerHTML = '';
            }, 7000);
        }

        // Change theme
        function changeTheme() {
            currentTheme = (currentTheme + 1) % themes.length;
            const theme = themes[currentTheme];
            
            document.documentElement.style.setProperty('--primary', theme.primary);
            document.documentElement.style.setProperty('--secondary', theme.secondary);
            document.documentElement.style.setProperty('--accent-x', theme.accentX);
            document.documentElement.style.setProperty('--accent-o', theme.accentO);
            
            // Add to history
            addToHistory('Theme changed');
            
            // Save theme to local storage
            localStorage.setItem('ticTacToeTheme', currentTheme);
        }

        // Save game state to local storage
        function saveToLocalStorage() {
            const gameState = {
                scores,
                gameStats,
                gameHistory: gameHistory.slice(0, 10),
                currentTheme,
                gameMode,
                aiDifficulty,
                soundEnabled
            };
            
            localStorage.setItem('ticTacToeProState', JSON.stringify(gameState));
        }

        // Load game state from local storage
        function loadFromLocalStorage() {
            const savedState = localStorage.getItem('ticTacToeProState');
            
            if (savedState) {
                try {
                    const gameState = JSON.parse(savedState);
                    scores = gameState.scores || { X: 0, O: 0 };
                    gameStats = gameState.gameStats || { total: 0, xWins: 0, oWins: 0, draws: 0 };
                    gameHistory = gameState.gameHistory || [];
                    currentTheme = gameState.currentTheme || 0;
                    gameMode = gameState.gameMode || 'friend';
                    aiDifficulty = gameState.aiDifficulty || 'easy';
                    soundEnabled = gameState.soundEnabled !== undefined ? gameState.soundEnabled : true;
                    
                    // Update UI
                    updateScores();
                    updateStats();
                    
                    // Set game mode
                    changeGameMode(gameMode);
                    
                    // Set difficulty
                    difficultyButtons.forEach(btn => {
                        if (btn.getAttribute('data-difficulty') === aiDifficulty) {
                            btn.classList.add('active');
                        } else {
                            btn.classList.remove('active');
                        }
                    });
                    
                    // Load history
                    gameHistory.forEach(item => {
                        const historyItem = document.createElement('div');
                        historyItem.classList.add('history-item');
                        if (item.result) historyItem.classList.add(item.result);
                        
                        let resultBadge = '';
                        if (item.result === 'win') resultBadge = '<span class="history-result">Win</span>';
                        if (item.result === 'draw') resultBadge = '<span class="history-result">Draw</span>';
                        if (item.result === 'lose') resultBadge = '<span class="history-result">Lose</span>';
                        
                        historyItem.innerHTML = `
                            <div class="history-move">${item.entry}</div>
                            ${resultBadge ? resultBadge : `<div class="history-time">${item.timestamp}</div>`}
                        `;
                        
                        historyList.appendChild(historyItem);
                    });
                    
                    // Apply theme
                    if (currentTheme > 0) {
                        const theme = themes[currentTheme];
                        document.documentElement.style.setProperty('--primary', theme.primary);
                        document.documentElement.style.setProperty('--secondary', theme.secondary);
                        document.documentElement.style.setProperty('--accent-x', theme.accentX);
                        document.documentElement.style.setProperty('--accent-o', theme.accentO);
                    }
                    
                    // Apply sound settings
                    soundButton.classList.toggle('active', soundEnabled);
                    soundToggle.querySelector('i').className = soundEnabled ? 'fas fa-volume-up' : 'fas fa-volume-mute';
                    soundButton.innerHTML = soundEnabled ? '<i class="fas fa-volume-up"></i> Sound On' : '<i class="fas fa-volume-mute"></i> Sound Off';
                    
                    // Initialize audio if sound is enabled
                    if (soundEnabled) {
                        initAudio();
                    }
                } catch (e) {
                    console.log("Error loading saved state:", e);
                }
            }
        }

        // Show how to play modal
        function showHowToPlay() {
            howToPlayModal.style.display = 'flex';
        }

        // Hide how to play modal
        function hideHowToPlay() {
            howToPlayModal.style.display = 'none';
        }

        // Show strategies modal
        function showStrategies() {
            alert("Tic Tac Toe Strategies:\n\n1. Always try to take the center square first.\n2. Corners are the next best positions.\n3. Create 'forks' - positions where you have two ways to win.\n4. Block your opponent's potential winning moves.\n5. In hard mode, the AI uses the Minimax algorithm and is unbeatable - aim for a draw!");
        }

        // Show about modal
        function showAbout() {
            alert("Tic Tac Toe Pro\n\nVersion 2.0\nCreated with HTML, CSS & JavaScript\n\nFeatures:\n- Play vs Computer with 3 difficulty levels\n- Play with a Friend on the same device\n- Modern UI with animations and sound effects\n- Game statistics and history\n- Multiple themes\n- Responsive design for all devices");
        }

        // Event listeners
        resetButton.addEventListener('click', resetGame);
        newGameButton.addEventListener('click', newGame);
        soundButton.addEventListener('click', toggleSound);
        soundToggle.addEventListener('click', toggleSound);
        
        modeButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                changeGameMode(btn.getAttribute('data-mode'));
            });
        });
        
        difficultyButtons.forEach(btn => {
            btn.addEventListener('click', () => {
                changeDifficulty(btn.getAttribute('data-difficulty'));
            });
        });
        
        helpBtn.addEventListener('click', showHowToPlay);
        howToPlayLink.addEventListener('click', showHowToPlay);
        closeHowToPlay.addEventListener('click', hideHowToPlay);
        themeBtn.addEventListener('click', changeTheme);
        strategiesLink.addEventListener('click', showStrategies);
        aboutLink.addEventListener('click', showAbout);
        
        // Close modal when clicking outside
        window.addEventListener('click', (e) => {
            if (e.target === howToPlayModal) {
                hideHowToPlay();
            }
        });
        
        // Initialize the game
        initializeBoard();
        updateStatus();
        updatePlayerIndicators();
        addToHistory('Welcome to Tic Tac Toe Pro! Choose a game mode to start.');
    </script>
</body>
</html>
