# UpSpeak <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="theme-color" content="#050505">
    <title>UpSpeak Ultra</title>
    <style>
        body {
            background: #000;
            color: #fff;
            font-family: 'Inter', sans-serif;
            margin: 0;
            display: flex;
            justify-content: center;
            overflow: hidden;
        }
        .screen {
            width: 100vw;
            height: 100vh;
            max-width: 500px;
            background: linear-gradient(180deg, #050505 0%, #000 100%);
            display: flex;
            flex-direction: column;
            position: relative;
        }
        /* Cartão de Ranking Estilo Glass */
        .rank-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            margin: 10px 20px;
            padding: 20px;
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            transition: 0.3s;
        }
        .rank-card:first-child {
            border: 1px solid #58cc02;
            box-shadow: 0 0 20px rgba(88, 204, 2, 0.2);
        }
        .neon-text {
            color: #58cc02;
            text-shadow: 0 0 10px rgba(88, 204, 2, 0.5);
            font-weight: bold;
        }
        /* Botão Minimalista */
        .main-btn {
            background: #58cc02;
            color: #000;
            border: none;
            padding: 20px;
            margin: 20px;
            border-radius: 18px;
            font-weight: 800;
            font-size: 1.1rem;
            letter-spacing: 1px;
            box-shadow: 0 10px 30px rgba(88, 204, 2, 0.3);
        }
    </style>
</head>
<body>
    <div class="screen">
        <div style="padding: 40px 20px 20px;">
            <h1 style="font-size: 2rem; margin: 0;">UpSpeak <span class="neon-text">PRO</span></h1>
            <p style="color: #666;">Ranking Global - Live Update</p>
        </div>
        
        <div class="rank-card">
            <span>01. Você</span>
            <span class="neon-text">1.250.400 XP</span>
        </div>
        
        <div class="rank-card">
            <span>02. Hiroshi_JP</span>
            <span style="color: #888;">980.200 XP</span>
        </div>

        <button class="main-btn">PRATICAR AGORA</button>
    </div>
</body>
</html>

