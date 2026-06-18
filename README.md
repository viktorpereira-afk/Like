Aqui está o código completo do seu Blog Tech (usando a primeira versão Dark Mode como base), mas agora com a área de Gostei e Amei totalmente integrada dentro de cada artigo.

Os botões funcionam de forma independente para cada post e já mudam de cor e atualizam o contador ao receberem o clique.

HTML


<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechPulse | Seu Blog de Tecnologia</title>
    <style>
        /* Configurações Globais (Reset) */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0f172a; /* Azul escuro/asfalto */
            color: #f8fafc; /* Texto claro */
            line-height: 1.6;
        }

        a {
            color: #38bdf8; /* Azul claro link */
            text-decoration: none;
            transition: color 0.3s;
        }

        a:hover {
            color: #7dd3fc;
        }

        /* Cabeçalho (Header) */
        header {
            background-color: #1e293b;
            padding: 1.5rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 2px solid #334155;
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #38bdf8;
        }

        .logo span {
            color: #f8fafc;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            font-weight: 500;
            color: #94a3b8;
        }

        nav a:hover {
            color: #38bdf8;
        }

        /* Layout Principal */
        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
            display: grid;
            grid-template-columns: 3fr 1fr;
            gap: 2rem;
        }

        /* Seção de Posts */
        .main-content {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .post-card {
            background-color: #1e293b;
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid #334155;
            transition: transform 0.2s;
        }

        .post-card:hover {
            transform: translateY(-4px);
        }

        .post-image {
            width: 100%;
            height: 250px;
            background-color: #334155;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #94a3b8;
            font-size: 1.2rem;
        }

        .post-body {
            padding: 1.5rem;
        }

        .post-meta {
            font-size: 0.85rem;
            color: #94a3b8;
            margin-bottom: 0.5rem;
        }

        .post-meta span {
            margin-right: 1rem;
        }

        .post-title {
            font-size: 1.6rem;
            margin-bottom: 1rem;
            color: #f8fafc;
        }

        .post-excerpt {
            color: #cbd5e1;
            margin-bottom: 1.5rem;
        }

        /* --- NOVA ÁREA DE REAÇÕES (LIKE E AMEI) --- */
        .post-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid #334155;
            padding-top: 1.2rem;
            margin-top: 1.5rem;
        }

        .reactions-box {
            display: flex;
            gap: 0.75rem;
        }

        .btn-reaction {
            background-color: #0f172a;
            border: 1px solid #334155;
            color: #94a3b8;
            font-size: 0.95rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 0.4rem;
            cursor: pointer;
            padding: 0.4rem 0.8rem;
            border-radius: 20px;
            transition: all 0.2s ease;
        }

        .btn-reaction:hover {
            border-color: #475569;
            color: #f8fafc;
        }

        /* Estado Ativado do Gostei (Like) */
        .btn-reaction.liked {
            color: #38bdf8;
            border-color: #38bdf8;
            background-color: rgba(56, 189, 248, 0.1);
        }

        /* Estado Ativado do Amei (Love) */
        .btn-reaction.loved {
            color: #f43f5e;
            border-color: #f43f5e;
            background-color: rgba(244, 63, 94, 0.1);
        }

        .btn-reaction.loved span:first-child {
            animation: pulse 0.3s ease-in-out;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.3); }
            100% { transform: scale(1); }
        }

        .btn-read-more {
            display: inline-block;
            background-color: #38bdf8;
            color: #0f172a;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            font-weight: bold;
            transition: background-color 0.3s;
        }

        .btn-read-more:hover {
            background-color: #7dd3fc;
        }

        /* Barra Lateral (Sidebar) */
        aside {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .sidebar-box {
            background-color: #1e293b;
            padding: 1.5rem;
            border-radius: 8px;
            border: 1px solid #334155;
        }

        .sidebar-box h3 {
            font-size: 1.2rem;
            margin-bottom: 1rem;
            border-left: 4px solid #38bdf8;
            padding-left: 0.5rem;
        }

        .about-me p {
            color: #cbd5e1;
            font-size: 0.95rem;
        }

        .categories-list {
            list-style: none;
        }

        .categories-list li {
            margin-bottom: 0.5rem;
            border-bottom: 1px solid #334155;
            padding-bottom: 0.5rem;
        }

        .categories-list a {
            color: #cbd5e1;
            display: flex;
            justify-content: space-between;
        }

        .categories-list a:hover {
            color: #38bdf8;
        }

        /* Rodapé (Footer) */
        footer {
            background-color: #0f172a;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
            border-top: 1px solid #334155;
            color: #94a3b8;
            font-size: 0.9rem;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }
            .header-container {
                flex-direction: column;
                gap: 1rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="header-container">
            <div class="logo">Tech<span>Pulse</span></div>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Artigos</a></li>
                    <li><a href="#">Tutoriais</a></li>
                    <li><a href="#">Sobre</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <div class="container">
        
        <main class="main-content">
            
            <article class="post-card">
                <div class="post-image">
                    [ Imagem Destacada do Post ]
                </div>
                <div class="post-body">
                    <div class="post-meta">
                        <span>📅 18 de Junho, 2026</span>
                        <span>🏷️ Inteligência Artificial</span>
                    </div>
                    <h2 class="post-title">O Futuro do Desenvolvimento Web com Agentes de IA</h2>
                    <p class="post-excerpt">Como as novas ferramentas baseadas em IA generativa estão mudando a forma como escrevemos código, automatizamos testes e criamos interfaces interativas...</p>
                    
                    <div class="post-footer">
                        <div class="reactions-box">
                            <button class="btn-reaction btn-like">
                                <span>👍</span> <span class="count">12</span>
                            </button>
                            <button class="btn-reaction btn-love">
                                <span>❤️</span> <span class="count">5</span>
                            </button>
                        </div>
                        <a href="#" class="btn-read-more">Ler Mais</a>
                    </div>
                </div>
            </article>

            <article class="post-card">
                <div class="post-image">
                    [ Imagem Destacada do Post ]
                </div>
                <div class="post-body">
                    <div class="post-meta">
                        <span>📅 15 de Junho, 2026</span>
                        <span>🏷️ CSS & Design</span>
                    </div>
                    <h2 class="post-title">Dominando CSS Grid e Flexbox de uma vez por todas</h2>
                    <p class="post-excerpt">Chega de quebrar a cabeça alinhando elementos. Neste guia definitivo, você vai entender de forma prática quando usar Grid ou Flexbox nos seus layouts modernos.</p>
                    
                    <div class="post-footer">
                        <div class="reactions-box">
                            <button class="btn-reaction btn-like">
                                <span>👍</span> <span class="count">24</span>
                            </button>
                            <button class="btn-reaction btn-love">
                                <span>❤️</span> <span class="count">11</span>
                            </button>
                        </div>
                        <a href="#" class="btn-read-more">Ler Mais</a>
                    </div>
                </div>
            </article>

        </main>

        <aside>
            <div class="sidebar-box about-me">
                <h3>Sobre o Blog</h3>
                <p>Bem-vindo ao TechPulse! Aqui compartilhamos as últimas novidades sobre programação, desenvolvimento web e o futuro da tecnologia.</p>
            </div>

            <div class="sidebar-box">
                <h3>Categorias</h3>
                <ul class="categories-list">
                    <li><a href="#">Frontend <span>(12)</span></a></li>
                    <li><a href="#">Backend <span>(8)</span></a></li>
                    <li><a href="#">Inteligência Artificial <span>(5)</span></a></li>
                </ul>
            </div>
        </aside>

    </div>

    <footer>
        <p>&copy; 2026 TechPulse. Criado para entusiastas de tecnologia.</p>
    </footer>

    <script>
        // Seleciona todos os botões de like e amei da página
        const likeButtons = document.querySelectorAll('.btn-like');
        const loveButtons = document.querySelectorAll('.btn-love');

        // Configura o clique para todos os botões "Gostei" (Like)
        likeButtons.forEach(button => {
            let hasLiked = false;
            button.addEventListener('click', () => {
                const countElement = button.querySelector('.count');
                let currentCount = parseInt(countElement.innerText);

                if (!hasLiked) {
                    countElement.innerText = currentCount + 1;
                    button.classList.add('liked');
                    hasLiked = true;
                } else {
                    countElement.innerText = currentCount - 1;
                    button.classList.remove('liked');
                    hasLiked = false;
                }
            });
        });

        // Configura o clique para todos os botões "Amei" (Love)
        loveButtons.forEach(button => {
            let hasLoved = false;
            button.addEventListener('click', () => {
                const countElement = button.querySelector('.count');
                let currentCount = parseInt(countElement.innerText);

                if (!hasLoved) {
                    countElement.innerText = currentCount + 1;
                    button.classList.add('loved');
                    hasLoved = true;
                } else {
                    countElement.innerText = currentCount - 1;
                    button.classList.remove('loved');
                    hasLoved = false;
                }
            });
        });
    </script>

</body>
</html>
