<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AMANTE DE LIVROS - SITE PARA QUEM AMA LIVROS</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Source+Sans+3:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-primary: #0a0a0f;
            --bg-secondary: #12121a;
            --text-primary: #f8f9fa;
            --text-secondary: #a8b2d1;
            --accent: #00d4ff;
            --accent-dark: #0099cc;
            --border: rgba(255,255,255,0.1);
            --shadow: 0 20px 40px rgba(0,0,0,0.3);
            --gradient: linear-gradient(135deg, var(--accent), #00b8ff);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Source Sans 3', sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3 {
            font-family: 'Outfit', sans-serif;
            font-weight: 600;
        }

        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10,10,15,0.95);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        nav.scrolled {
            background: rgba(10,10,15,0.98);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Outfit', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
            gap: 4px;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background: var(--text-primary);
            transition: 0.3s;
        }

        section {
            padding: 100px 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        /* Hero */
        #hero {
            background: var(--bg-primary);
            text-align: center;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .hero-content h1 {
            font-size: clamp(2.5rem, 5vw, 4rem);
            margin-bottom: 1rem;
            background: var(--gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: clamp(1.2rem, 3vw, 1.5rem);
            color: var(--text-secondary);
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-weight: 500;
            text-decoration: none;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            font-family: 'Outfit', sans-serif;
        }

        .btn-primary {
            background: var(--gradient);
            color: white;
            box-shadow: 0 10px 30px rgba(0,212,255,0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 20px 40px rgba(0,212,255,0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-primary);
            border: 2px solid var(--accent);
        }

        .btn-secondary:hover {
            background: var(--accent);
            color: var(--bg-primary);
        }

        /* Sobre */
        #sobre {
            background: var(--bg-secondary);
        }

        .sobre-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .sobre-text p {
            color: var(--text-secondary);
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 1rem;
        }

        .skill-tag {
            padding: 0.75rem 1.5rem;
            background: rgba(255,255,255,0.05);
            border: 1px solid var(--border);
            border-radius: 25px;
            text-align: center;
            font-weight: 500;
            transition: all 0.3s ease;
            color: var(--text-secondary);
        }

        .skill-tag:hover {
            background: var(--gradient);
            color: white;
            border-color: var(--accent);
            transform: translateY(-2px);
        }

        /* Projetos */
        #projetos {
            background: var(--bg-primary);
        }

        .section-title {
            text-align: center;
            font-size: clamp(2rem, 4vw, 3rem);
            margin-bottom: 4rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: var(--gradient);
        }

        .projetos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .projeto-card {
            background: var(--bg-secondary);
            border-radius: 20px;
            padding: 2rem;
            border: 1px solid var(--border);
            transition: all 0.4s ease;
            height: 100%;
            display: flex;
            flex-direction: column;
        }

        .projeto-card:hover {
            transform: translateY(-10px);
            border-color: var(--accent);
            box-shadow: var(--shadow);
        }

        .projeto-header {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .lang-icon {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: white;
            font-size: 0.9rem;
        }

        .python { background: #3776ab; }
        .sql { background: #f18f01; }
        .airflow { background: #f3be3f; }

        .projeto-card h3 {
            font-size: 1.4rem;
            margin-bottom: 0.5rem;
        }

        .projeto-desc {
            color: var(--text-secondary);
            margin-bottom: 1.5rem;
            flex-grow: 1;
        }

        .projeto-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-bottom: 1.5rem;
        }

        .stack-tag {
            padding: 0.25rem 0.75rem;
            background: rgba(0,212,255,0.2);
            border-radius: 15px;
            font-size: 0.8rem;
            color: var(--accent);
            font-weight: 500;
        }

        /* Experiência */
        #experiencia {
            background: var(--bg-secondary);
        }

        .experiencia-timeline {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
        }

        .experiencia-timeline::before {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 100%;
            background: var(--gradient);
        }

        .experiencia-item {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            margin-bottom: 4rem;
            position: relative;
        }

        .experiencia-item:nth-child(even) {
            flex-direction: row-reverse;
        }

        .experiencia-content {
            background: var(--bg-primary);
            padding: 2rem;
            border-radius: 15px;
            border-left: 3px solid var(--accent);
            position: relative;
        }

        .experiencia-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .experiencia-cargo {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--accent);
        }

        .experiencia-empresa {
            color: var(--text-secondary);
        }

        .experiencia-periodo {
            background: var(--gradient);
            color: white;
            padding: 0.25rem 0.75rem;
            border-radius: 15px;
            font-size: 0.85rem;
            font-weight: 500;
        }

        /* Contato */
        #contato {
            background: var(--bg-primary);
            text-align: center;
        }

        .contato-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            margin-bottom: 2rem;
        }

        .contato-links a {
            color: var(--text-secondary);
            font-size: 1.2rem;
            transition: color 0.3s ease;
        }

        .contato-links a:hover {
            color: var(--accent);
        }

        /* Animações */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsivo */
        @media (max-width: 768px) {
            .hamburger {
                display: flex;
            }

            .nav-links {
                display: none;
            }

            .sobre-content {
                grid-template-columns: 1fr;
                gap: 2rem;
                text-align: center;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .experiencia-item {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .experiencia-timeline::before {
                left: 20px;
            }

            .experiencia-content {
                border-left: none;
                border-top: 3px solid var(--accent);
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="nav-container">
            <div class="logo">JS</div>
            <ul class="nav-links">
                <li><a href="#hero">Início</a></li>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#projetos">Projetos</a></li>
                <li><a href="#experiencia">Experiência</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
            <div class="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <section id="hero">
        <div class="container">
            <div class="hero-content fade-in">
                <h1>João Silva</h1>
                <p class="hero-subtitle">Engenheiro de Dados apaixonado por construir pipelines escaláveis e soluções de dados que impulsionam decisões estratégicas. Especialista em ETL, data warehousing e orquestração com tecnologias modernas.</p>
                <div class="hero-buttons">
                    <a href="#projetos" class="btn btn-primary">Ver Projetos</a>
                    <a href="https://linkedin.com/in/seu-perfil" class="btn btn-secondary" target="_blank">LinkedIn</a>
                </div>
            </div>
        </div>
    </section>

    <section id="sobre">
        <div class="container">
            <h2 class="section-title fade-in">Sobre Mim</h2>
            <div class="sobre-content">
                <div class="sobre-text fade-in">
                    <p>Profissional com foco em Engenharia de Dados, transformando dados brutos em insights acionáveis através de pipelines robustos e arquiteturas escaláveis. Experiência em projetos de grande escala envolvendo ingestão, processamento e análise de dados em tempo real.</p>
                    <p>Domínio em ferramentas cloud-native e open-source, com ênfase em automação, monitoramento e governança de dados para garantir qualidade e performance excepcionais.</p>
                </div>
                <div class="skills-grid fade-in">
                    <div class="skill-tag">Python</div>
                    <div class="skill-tag">SQL</div>
                    <div class="skill-tag">Apache Airflow</div>
                    <div class="skill-tag">dbt</div>
                    <div class="skill-tag">BigQuery</div>
                    <div class="skill-tag">Snowflake</div>
                    <div class="skill-tag">Docker</div>
                    <div class="skill-tag">Kubernetes</div>
                </div>
            </div>
        </div>
    </section>

    <section id="projetos">
        <div class="container">
            <h2 class="section-title fade-in">Projetos Destacados</h2>
            <div class="projetos-grid">
                <article class="projeto-card fade-in">
                    <div class="projeto-header">
                        <div class="lang-icon python">PY</div>
                        <div>
                            <h3>Pipeline ETL Automatizado</h3>
                            <div class="projeto-periodo">Projeto Principal</div>
                        </div>
                    </div>
                    <p class="projeto-desc">Pipeline completo de ponta a ponta que processa dados de múltiplas fontes CSV, aplica transformações complexas com Python e dbt, e carrega em data warehouse BigQuery. Totalmente automatizado com Apache Airflow.</p>
                    <div class="projeto-stack">
                        <span class="stack-tag">Python</span>
                        <span class="stack-tag">dbt</span>
                        <span class="stack-tag">Airflow</span>
                        <span class="stack-tag">BigQuery</span>
                    </div>
                    <a href="https://github.com/seuusuario/pipeline-etl" class="btn btn-primary" style="margin-top: auto;" target="_blank">Ver Repositório</a>
                </article>

                <article class="projeto-card fade-in">
                    <div class="projeto-header">
                        <div class="lang-icon sql">SQL</div>
                        <div>
                            <h3>Analytics de Clima e Qualidade do Ar</h3>
                            <div class="projeto-periodo">Projeto Secundário</div>
                        </div>
                    </div>
                    <p class="projeto-desc">Sistema de ingestão e análise de dados meteorológicos e qualidade do ar de APIs públicas. ETL orquestrado que limpa, enriquece e armazena dados em PostgreSQL para dashboards interativos.</p>
                    <div class="projeto-stack">
                        <span class="stack-tag">PostgreSQL</span>
                        <span class="stack-tag">Python</span>
                        <span class="stack-tag">APIs</span>
                        <span class="stack-tag">Looker Studio</span>
                    </div>
                    <a href="https://github.com/seuusuario/clima-analytics" class="btn btn-primary" style="margin-top: auto;" target="_blank">Ver Repositório</a>
                </article>

                <article class="projeto-card fade-in">
                    <div class="projeto-header">
                        <div class="lang-icon airflow">AF</div>
                        <div>
                            <h3>Orquestrador de Workflows</h3>
                            <div class="projeto-periodo">Projeto Terciário</div>
                        </div>
                    </div>
                    <p class="projeto-desc">Infraestrutura de orquestração com Airflow, Snowflake e Power BI para processamento batch e streaming de dados corporativos. Inclui monitoramento, alertas e failover automático.</p>
                    <div class="projeto-stack">
                        <span class="stack-tag">Airflow</span>
                        <span class="stack-tag">Snowflake</span>
                        <span class="stack-tag">Power BI</span>
                    </div>
                    <a href="https://github.com/seuusuario/airflow-workflows" class="btn btn-primary" style="margin-top: auto;" target="_blank">Ver Repositório</a>
                </article>
            </div>
        </div>
    </section>

    <section id="experiencia">
        <div class="container">
            <h2 class="section-title fade-in">Experiência Profissional</h2>
            <div class="experiencia-timeline">
                <div class="experiencia-item fade-in">
                    <div class="experiencia-content">
                        <div class="experiencia-meta">
                            <div>
                                <div class="experiencia-cargo">Engenheiro de Dados Sênior</div>
                                <div class="experiencia-empresa">TechCorp Inc.</div>
                            </div>
                            <div class="experiencia-periodo">Jan 2024 - Presente</div>
                        </div>
                        <p>Desenvolvimento e manutenção de pipelines de dados escaláveis processando terabytes diários. Implementação de data governance e otimização de custos cloud em 40%.</p>
                    </div>
                </div>
                <div class="experiencia-item fade-in">
                    <div class="experiencia-content">
                        <div class="experiencia-meta">
                            <div>
                                <div class="experiencia-cargo">Engenheiro de Dados Pleno</div>
                                <div class="experiencia-empresa">DataSolutions</div>
                            </div>
                            <div class="experiencia-periodo">Jun 2022 - Dez 2023</div>
                        </div>
                        <p>Liderança técnica em migração de data warehouse legado para cloud-native. Criação de dashboards executivos utilizados por C-level.</p>
                    </div>
                </div>
                <div class="experiencia-item fade-in">
                    <div class="experiencia-content">
                        <div class="experiencia-meta">
                            <div>
                                <div class="experiencia-cargo">Analista de Dados</div>
                                <div class="experiencia-empresa">Startup Analytics</div>
                            </div>
                            <div class="experiencia-periodo">Jan 2021 - Mai 2022</div>
                        </div>
                        <p>Primeiros projetos de ETL e automação de relatórios. Transição para engenharia de dados com foco em qualidade e performance.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contato">
        <div class="container">
            <div class="fade-in">
                <h2 class="section-title">Entre em Contato</h2>
                <div class="contato-links">
                    <a href="https://linkedin.com/in/seu-perfil" target="_blank">LinkedIn</a>
                    <a href="https://github.com/seuusuario" target="_blank">GitHub</a>
                    <a href="mailto:joao@exemplo.com">Email</a>
                </div>
                <p style="color: var(--text-secondary); max-width: 600px; margin: 0 auto;">
                    Obrigado por visitar meu portfólio. Estou aberto a novas oportunidades e colaborações em projetos inovadores de dados.
                </p>
            </div>
        </div>
    </section>

    <script>
        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.classList.add('scrolled');
            } else {
                nav.classList.remove('scrolled');
            }
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            });
        });

        // Fade in on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Mobile menu (simplificado)
        const hamburger = document.querySelector('.hamburger');
        const navLinks = document.querySelector('.nav-links');
        hamburger.addEventListener('click', () => {
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
        });
    </script>
</body>
</html>
