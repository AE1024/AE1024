<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anıl Elmaz - GitHub Profili</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #2d4cc8;
            --secondary-color: #6c63ff;
            --text-color: #333;
            --light-bg: #f5f8ff;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-bg);
            color: var(--text-color);
            line-height: 1.6;
            padding: 20px;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .container {
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            margin-bottom: 30px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .profile-img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 4px solid rgba(255, 255, 255, 0.3);
            margin: 0 auto 15px;
            background-color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 50px;
        }
        
        h1 {
            font-size: 2rem;
            margin-bottom: 5px;
        }
        
        .tagline {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        section {
            padding: 25px;
        }
        
        h2 {
            color: var(--primary-color);
            margin-bottom: 15px;
            padding-bottom: 8px;
            border-bottom: 2px solid var(--light-bg);
            display: flex;
            align-items: center;
        }
        
        h2 i {
            margin-right: 10px;
        }
        
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
            gap: 12px;
            margin: 15px 0;
        }
        
        .tech-item {
            background-color: var(--light-bg);
            padding: 12px;
            border-radius: 8px;
            text-align: center;
            transition: all 0.3s ease;
        }
        
        .tech-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            background-color: var(--primary-color);
            color: white;
        }
        
        .social-links {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-links a {
            color: var(--primary-color);
            background-color: var(--light-bg);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            transition: all 0.3s ease;
        }
        
        .social-links a:hover {
            background-color: var(--primary-color);
            color: white;
            transform: translateY(-3px);
        }
        
        footer {
            text-align: center;
            padding: 15px;
            color: #666;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Anıl Elmaz</h1>
        </header>
        
        <section>
            <h2><i class="fas fa-code"></i> Programlama Dilleri</h2>
            <div class="tech-grid">
                <div class="tech-item">Java</div>
                <div class="tech-item">Python</div>
                <div class="tech-item">SQL</div>
            </div>
        </section>
        
        <section>
            <h2><i class="fas fa-tools"></i> Teknolojiler & Framework'ler</h2>
            <div class="tech-grid">
                <div class="tech-item">FastAPI</div>
                <div class="tech-item">Streamlit</div>
                <div class="tech-item">NumPy</div>
                <div class="tech-item">Pandas</div>
                <div class="tech-item">Matplotlib</div>
                <div class="tech-item">Seaborn</div>
            </div>
        </section>
        
        <section>
            <h2><i class="fas fa-graduation-cap"></i> Eğitim</h2>
            <p>Bilgisayar Mühendisliği Öğrencisi</p>
        </section>
        
        <section>
            <h2><i class="fas fa-envelope"></i> İletişim</h2>
            <p>Benimle iletişime geçmek için aşağıdaki linkleri kullanabilirsiniz:</p>
            <div class="social-links">
                <a href="https://github.com/AE1024" title="GitHub"><i class="fab fa-github"></i></a>
                <a href="https://www.linkedin.com/in/anıl-elmaz-5628a3286/" title="LinkedIn"><i class="fab fa-linkedin"></i></a>
            </div>
        </section>
        
    </div>
</body>
</html>
