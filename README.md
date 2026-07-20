<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Generator - E-books & Scripts</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0b0f19;
            color: #f3f4f6;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 800px;
            background: #111827;
            border: 1px solid #1f2937;
            border-radius: 16px;
            padding: 40px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        header h1 {
            font-size: 2.5rem;
            background: linear-gradient(135deg, #60a5fa, #a855f7);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        header p {
            color: #9ca3af;
            font-size: 1.1rem;
        }

        .tabs {
            display: flex;
            gap: 15px;
            margin-bottom: 25px;
        }

        .tab-btn {
            flex: 1;
            padding: 12px;
            background: #1f2937;
            border: 1px solid #374151;
            color: #9ca3af;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .tab-btn.active {
            background: #2563eb;
            color: #ffffff;
            border-color: #3b82f6;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #d1d5db;
            font-weight: 500;
        }

        input[type="text"], textarea, select {
            width: 100%;
            padding: 14px;
            background: #1f2937;
            border: 1px solid #374151;
            border-radius: 8px;
            color: #ffffff;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus, textarea:focus, select:focus {
            border-color: #3b82f6;
        }

        textarea {
            resize: vertical;
            min-height: 100px;
        }

        .btn-submit {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            border: none;
            color: white;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: opacity 0.3s, transform 0.2s;
        }

        .btn-submit:hover {
            opacity: 0.9;
        }

        .btn-submit:active {
            transform: scale(0.98);
        }

        .result-box {
            margin-top: 30px;
            background: #030712;
            border: 1px solid #1f2937;
            border-radius: 8px;
            padding: 20px;
            display: none;
        }

        .result-box h3 {
            margin-bottom: 15px;
            color: #10b981;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .result-content {
            white-space: pre-line;
            color: #e5e7eb;
            line-height: 1.6;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>Script & E-book AI</h1>
            <p>Gere conteúdos completos e profissionais em segundos</p>
        </header>

        <!-- Seleção de Formato -->
        <div class="tabs">
            <button class="tab-btn active" onclick="switchTab('ebook')">📘 Criar E-book</button>
            <button class="tab-btn" onclick="switchTab('script')">🎬 Criar Script</button>
        </div>

        <!-- Formulário de Criação -->
        <form id="generatorForm" onsubmit="generateContent(event)">
            <div class="form-group">
                <label id="inputLabel" for="topic">Tema do E-book:</label>
                <input type="text" id="topic" placeholder="Ex: Marketing Digital para Iniciantes ou Como Adestrar Cães" required>
            </div>

            <div class="form-group">
                <label for="audience">Público-alvo / Objetivo:</label>
                <input type="text" id="audience" placeholder="Ex: Jovens de 18 a 25 anos ou Vender um infoproduto" required>
            </div>

            <div class="form-group">
                <label for="tone">Tom da escrita:</label>
                <select id="tone">
                    <option value="profissional">Profissional e Técnico</option>
                    <option value="persuasivo">Persuasivo (Foco em Vendas)</option>
                    <option value="descontraido">Descontraído e Divertido</option>
                    <option value="educacional">Educacional e Didático</option>
                </select>
            </div>

            <button type="submit" class="btn-submit" id="submitBtn">Gerar Conteúdo com IA</button>
        </form>

        <!-- Caixa de Resultado Simulado -->
        <div class="result-box" id="resultBox">
            <h3>✨ Seu conteúdo gerado com sucesso!</h3>
            <div class="result-content" id="resultContent"></div>
        </div>
    </div>

    <script>
        let currentMode = 'ebook';

        function switchTab(mode) {
            currentMode = mode;
            
            // Atualiza o estado visual dos botões
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            if(mode === 'ebook') {
                document.querySelectorAll('.tab-btn')[0].classList.add('active');
                document.getElementById('inputLabel').innerText = 'Tema do E-book:';
                document.getElementById('topic').placeholder = 'Ex: Marketing Digital para Iniciantes ou Como Adestrar Cães';
            } else {
                document.querySelectorAll('.tab-btn')[1].classList.add('active');
                document.getElementById('inputLabel').innerText = 'Tema ou Ideia do Vídeo:';
                document.getElementById('topic').placeholder = 'Ex: 3 Segredos para economizar dinheiro ou Review do novo iPhone';
            }
        }

        function generateContent(event) {
            event.preventDefault();
            const submitBtn = document.getElementById('submitBtn');
            const resultBox = document.getElementById('resultBox');
            const resultContent = document.getElementById('resultContent');

            const topic = document.getElementById('topic').value;
            const tone = document.getElementById('tone').value;

            submitBtn.innerText = "Pensando e Escrevendo...";
            submitBtn.disabled = true;

            // Simulação de resposta da IA local (para ver o funcionamento visual)
            setTimeout(() => {
                submitBtn.innerText = "Gerar Conteúdo com IA";
                submitBtn.disabled = false;
                resultBox.style.display = "block";

                if(currentMode === 'ebook') {
                    resultContent.innerText = `[Amostra de E-book Gerado]\nTÍTULO: O Guia Definitivo sobre ${topic}\n\nCapítulo 1: Introdução à Jornada\nEste é o ponto de partida do seu e-book escrito no tom ${tone}. Aqui a IA desenvolveria o texto completo do capítulo focado no seu público alvo...`;
                } else {
                    resultContent.innerText = `[Amostra de Script Gerado]\nTEMA: ${topic}\nTOM: ${tone}\n\n[00:00 - GANCHO INDICADO] (Aparecer olhando fixo para a câmera de forma expressiva)\n"Você sabia que a maioria das pessoas erra completamente ao tentar lidar com isso? Fique comigo nos próximos 60 segundos..."`;
                }
                
                // Rola a tela até o resultado
                resultBox.scrollIntoView({ behavior: 'smooth' });
            }, 1500);
        }
    </script>
</body>
</html>
