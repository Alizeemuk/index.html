<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RiseArt - Start Small, Rise Art</title>
    <!-- Chargement de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chargement des polices personnalisées -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Josefin+Sans:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        /* Import de la police pour les titres */
        @import url('https://fonts.cdnfonts.com/css/sugo-pro-display');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        /* Définition des variables de couleurs */
        :root {
            --purple-dark: #4D027A;
            --cyan: #05CDC2;
            --purple-light: #D6ABEB;
            --purple-medium: #9952DE;
            --gray-light: #F0ECF1;
        }
        
        body {
            font-family: 'Josefin Sans', sans-serif;
            background: var(--gray-light);
            color: var(--purple-dark);
            overflow-x: hidden;
        }
        h1, h2, h3 {
            font-family: 'Sugo Pro Display', 'Josefin Sans', sans-serif;
            font-weight: 700;
        }
        
        /* Gestion des pages via la classe 'active' */
        .page {
            display: none;
        }
        .page.active {
            display: block;
        }
        
        /* HEADER */
        .header {
            background: linear-gradient(135deg, var(--purple-dark) 0%, var(--purple-medium) 100%);
            padding: 1.5rem 5%;
            box-shadow: 0 2px 10px rgba(77, 2, 122, 0.2);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        .header-content {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .header-logo {
            font-size: 1.8rem;
            color: white;
            font-weight: 700;
            cursor: pointer;
        }
        .header-nav button, .header-nav a {
            background: transparent;
            color: white;
            border: 2px solid white;
            padding: 0.6rem 1.5rem;
            border-radius: 25px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Josefin Sans', sans-serif;
            font-size: 1rem;
            white-space: nowrap;
            text-decoration: none;
            display: inline-block;
        }
        .header-nav button:hover, .header-nav a:hover {
            background: white;
            color: var(--purple-dark);
        }
        .header-nav {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            align-items: center;
        }
        .dashboard-header-nav {
            display: none;
        }
        .dashboard-header-nav.active {
            display: flex;
        }
        
        /* LANDING PAGE */
        .landing-page {
            min-height: calc(100vh - 84px); /* Ajusté pour le header */
            background: var(--gray-light);
            padding: 4rem 5%;
        }
        .landing-main {
            max-width: 1400px;
            width: 100%;
            margin: 0 auto;
        }
        .landing-hero {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 4rem;
            margin-bottom: 4rem;
        }
        .landing-hero-left {
            flex: 1;
        }
        .landing-hero-right {
            flex: 1;
        }
        .landing-logo-big {
            font-size: 8rem;
            color: var(--purple-dark);
            margin-bottom: 0.5rem;
            line-height: 1;
        }
        .landing-tagline {
            font-size: 2rem;
            color: var(--purple-medium);
            font-weight: 600;
            margin-bottom: 2rem;
        }
        .cta-buttons {
            display: flex;
            gap: 1rem;
            flex-direction: row;
        }
        
        .landing-story-text {
            background: rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(10px);
            border: 3px solid var(--purple-medium);
            border-radius: 30px;
            padding: 3rem;
            line-height: 1.8;
            color: var(--purple-dark);
        }
        .landing-story-text p {
            margin-bottom: 1.5rem;
        }
        .landing-story-text p:last-child {
            margin-bottom: 0;
            font-weight: 600;
            color: var(--purple-medium);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            max-width: 1000px;
            margin: 0 auto 4rem auto;
        }
        .feature-bubble {
            background: white;
            padding: 2rem 1.5rem;
            border-radius: 25px;
            box-shadow: 0 5px 20px rgba(77, 2, 122, 0.1);
            transition: all 0.3s;
            border: 3px solid transparent;
            text-align: center;
        }
        .feature-bubble:hover {
            transform: translateY(-8px);
            box-shadow: 0 10px 30px rgba(77, 2, 122, 0.2);
            border-color: var(--cyan);
        }
        .feature-title {
            font-weight: 700;
            color: var(--purple-medium);
            font-size: 1.1rem;
            margin-bottom: 0.8rem;
        }
        .feature-description {
            color: var(--purple-dark);
            font-size: 0.95rem;
            line-height: 1.6;
        }
        .btn {
            background: linear-gradient(135deg, var(--purple-medium), var(--cyan));
            color: white;
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
            transition: transform 0.3s, box-shadow 0.3s;
            font-family: 'Josefin Sans', sans-serif;
            white-space: nowrap;
        }
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(153, 82, 222, 0.4);
        }
        .btn-secondary {
            background: white;
            color: var(--purple-dark);
            border: 3px solid var(--purple-medium);
        }
        
        /* PAGES CONTENT */
        .about-page, .signup-page, .payment-page {
            min-height: calc(100vh - 84px);
            padding: 4rem 5%;
            background: var(--gray-light);
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .about-container, .signup-container, .payment-container {
            max-width: 1000px;
            width: 100%;
            margin: 0 auto;
            background: white;
            padding: 4rem;
            border-radius: 30px;
            box-shadow: 0 10px 50px rgba(77, 2, 122, 0.15);
        }
        .signup-container, .payment-container {
            max-width: 700px;
            padding: 3rem;
        }
        .about-container h2 {
            color: var(--purple-medium);
            font-size: 2rem;
            margin-bottom: 2rem;
        }
        .about-container h3 {
            color: var(--purple-dark);
            font-size: 1.5rem;
            margin-top: 2rem;
            margin-bottom: 1rem;
        }
        .about-container p, .about-container ul {
            margin-bottom: 1rem;
            line-height: 1.8;
        }
        .about-container ul {
            margin-left: 2rem;
            list-style-type: disc;
        }
        
        /* FORM STYLES */
        .form-section {
            margin-bottom: 3rem;
        }
        .form-section h2 {
            color: var(--purple-medium);
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--purple-light);
        }
        .form-group {
            margin-bottom: 1.5rem;
        }
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--purple-dark);
            font-weight: 600;
            font-size: 1.1rem;
        }
        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid var(--purple-light);
            border-radius: 15px;
            font-family: 'Josefin Sans', sans-serif;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--purple-medium);
        }
        .radio-group, .checkbox-group {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }
        .radio-option, .checkbox-option {
            display: flex;
            align-items: center;
            padding: 1rem;
            border: 2px solid var(--purple-light);
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s;
        }
        .radio-option:hover, .checkbox-option:hover {
            border-color: var(--purple-medium);
            background: var(--gray-light);
        }
        .radio-option input, .checkbox-option input {
            width: auto;
            margin-right: 1rem;
        }
        .quiz-progress {
            width: 100%;
            height: 10px;
            background: var(--purple-light);
            border-radius: 10px;
            margin-bottom: 2rem;
            overflow: hidden;
        }
        .quiz-progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--purple-medium), var(--cyan));
            width: 0%;
            transition: width 0.5s;
        }
        .step-indicator {
            text-align: center;
            color: var(--purple-medium);
            font-weight: 600;
            margin-bottom: 2rem;
            font-size: 1.1rem;
        }
        
        /* DASHBOARD */
        .dashboard-page {
            min-height: calc(100vh - 84px);
            background: var(--gray-light);
        }
        .dashboard-content {
            max-width: 1400px;
            margin: 0 auto;
            padding: 3rem 5%;
        }
        .welcome-banner {
            background: linear-gradient(135deg, var(--purple-medium), var(--cyan));
            color: white;
            padding: 3rem;
            border-radius: 25px;
            margin-bottom: 3rem;
            text-align: center;
            box-shadow: 0 10px 30px rgba(153, 82, 222, 0.4);
        }
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        .dashboard-card {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 5px 20px rgba(77, 2, 122, 0.1);
            border: 2px solid transparent;
            transition: transform 0.3s, border-color 0.3s;
        }
        .dashboard-card:hover {
            transform: translateY(-5px);
            border-color: var(--cyan);
        }
        .hidden {
            display: none;
        }
        
        /* PARTNERS SCROLL */
        .partners-section {
            background: white;
            padding: 2rem 0;
            overflow: hidden;
            margin-top: 4rem;
            border-radius: 20px;
            box-shadow: 0 5px 20px rgba(77, 2, 122, 0.1);
        }
        .partners-title {
            text-align: center;
            color: var(--purple-dark);
            font-weight: 700;
            font-size: 1.2rem;
            margin-bottom: 1.5rem;
        }
        .partners-scroll {
            display: flex;
            animation: scroll 30s linear infinite;
            white-space: nowrap;
        }
        .partners-scroll:hover {
            animation-play-state: paused;
        }
        .partner-item {
            display: inline-block;
            padding: 0 3rem;
            color: var(--purple-medium);
            font-weight: 600;
            font-size: 1.1rem;
        }
        @keyframes scroll {
            0% {
                transform: translateX(0);
            }
            100% {
                /* Scroll deux fois la largeur des éléments pour l'effet de boucle */
                transform: translateX(-50%); 
            }
        }
        
        /* RESPONSIVE */
        @media (max-width: 768px) {
            .landing-hero {
                flex-direction: column;
                gap: 2rem;
            }
            .landing-hero-left, .landing-hero-right {
                width: 100%;
            }
            .landing-logo-big {
                font-size: 4rem;
            }
            .landing-tagline {
                font-size: 1.5rem;
            }
            .cta-buttons {
                flex-direction: column;
                gap: 1rem;
            }
            .header-logo {
                font-size: 1.5rem;
            }
            .header-nav button, .header-nav a {
                padding: 0.5rem 1rem;
                font-size: 0.9rem;
            }
            .header-nav {
                gap: 0.5rem;
            }
            .about-container, .signup-container, .payment-container {
                padding: 1.5rem;
            }
            .dashboard-grid {
                grid-template-columns: 1fr;
            }
            .landing-story-text {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>
    
    <!-- MESSAGE BOX (Non-intrusif) -->
    <div id="messageBox" class="fixed top-5 right-5 z-50 p-4 bg-[var(--purple-dark)] text-white rounded-xl shadow-2xl hidden transition-all duration-300 transform translate-x-full"></div>

    <!-- LANDING PAGE -->
    <div id="landingPage" class="page active">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('landingPage')">RiseArt</div>
                <div class="header-nav">
                    <button onclick="showPage('aboutPage')">À propos de nous</button>
                    <button onclick="showPage('loginPage')">Se connecter</button>
                    <button class="bg-white text-[var(--purple-dark)] hover:bg-transparent hover:text-white" onclick="showPage('signupPage')">S'inscrire</button>
                </div>
            </div>
        </div>
        <div class="landing-page">
            <div class="landing-main">
                <div class="landing-hero">
                    <div class="landing-hero-left">
                        <h1 class="landing-logo-big">RiseArt</h1>
                        <p class="landing-tagline">start small, rise art</p>
                        <div class="cta-buttons">
                            <!-- Inversé pour mettre le bouton "S'inscrire" en avant -->
                            <button class="btn" onclick="showPage('signupPage')">Démarrer Gratuitement</button>
                            <button class="btn btn-secondary" onclick="showPage('loginPage')">Connexion Espace Membre</button>
                        </div>
                    </div>
                    <div class="landing-hero-right">
                        <div class="landing-story-text">
                            <p>RiseArt est né d'une frustration simple : le talent brut se heurte trop souvent au silence du marché. Il y a quatre ans, nous étions une poignée de créateurs (musiciens, designers, marketeurs) fatigués de voir le manque d'opportunités et de stratégie étouffer le potentiel des jeunes artistes. Nous avions les compétences pour naviguer dans l'industrie, mais les autres ?</p>
                            <p>Nous avons décidé de construire le pont que nous n'avions jamais eu. En combinant l'expertise d'une agence, la puissance d'un réseau et la clarté d'un parcours éducatif, nous avons transformé cette frustration en une mission : faire de chaque jeune talent la star qu'il mérite d'être.</p>
                            <p>Aujourd'hui, RiseArt est la rampe de lancement où la passion trouve enfin son plan de carrière.</p>
                        </div>
                    </div>
                </div>
                
                <!-- Grille des fonctionnalités -->
                <div class="features-grid">
                    <div class="feature-bubble">
                        <div class="feature-title">Parcours Guidé</div>
                        <div class="feature-description">Un accompagnement personnalisé adapté à ton niveau et tes objectifs</div>
                    </div>
                    <div class="feature-bubble">
                        <div class="feature-title">Portfolio Pro</div>
                        <div class="feature-description">Crée ton book professionnel et montre ton talent au monde</div>
                    </div>
                    <div class="feature-bubble">
                        <div class="feature-title">Networking</div>
                        <div class="feature-description">Connecte-toi avec d'autres créatifs et trouve tes collaborateurs</div>
                    </div>
                    <div class="feature-bubble">
                        <div class="feature-title">Opportunités</div>
                        <div class="feature-description">Accède à des concours et partenariats exclusifs</div>
                    </div>
                    <div class="feature-bubble">
                        <div class="feature-title">Formation</div>
                        <div class="feature-description">Maîtrise les codes de l'industrie artistique</div>
                    </div>
                    <div class="feature-bubble">
                        <div class="feature-title">Tremplin</div>
                        <div class="feature-description">Lance ta carrière et deviens la star de demain</div>
                    </div>
                </div>
                
                <!-- Section Partenaires (Scroll infini) -->
                <div class="partners-section">
                    <div class="partners-title">Ils nous font confiance</div>
                    <!-- Duplication du contenu pour l'effet de défilement infini -->
                    <div class="partners-scroll">
                        <span class="partner-item">UPJV</span>
                        <span class="partner-item">Crous</span>
                        <span class="partner-item">BDE</span>
                        <span class="partner-item">Believe</span>
                        <span class="partner-item">Wagram</span>
                        <span class="partner-item">Because Music</span>
                        <span class="partner-item">Microqlima</span>
                        <span class="partner-item">La Place</span>
                        <span class="partner-item">Le Plan</span>
                        <span class="partner-item">Studios Ferber</span>
                        <span class="partner-item">Spotify</span>
                        <span class="partner-item">SoundCloud</span>
                        <span class="partner-item">Deezer</span>
                        <span class="partner-item">SACEM</span>
                        <span class="partner-item">Yamaha</span>
                        <span class="partner-item">Sony Music</span>
                        <span class="partner-item">FNAC</span>
                        <span class="partner-item">JBL</span>
                        <!-- Répétition des items pour un scroll fluide et infini -->
                        <span class="partner-item">UPJV</span>
                        <span class="partner-item">Crous</span>
                        <span class="partner-item">BDE</span>
                        <span class="partner-item">Believe</span>
                        <span class="partner-item">Wagram</span>
                        <span class="partner-item">Because Music</span>
                        <span class="partner-item">Microqlima</span>
                        <span class="partner-item">La Place</span>
                        <span class="partner-item">Le Plan</span>
                        <span class="partner-item">Studios Ferber</span>
                        <span class="partner-item">Spotify</span>
                        <span class="partner-item">SoundCloud</span>
                        <span class="partner-item">Deezer</span>
                        <span class="partner-item">SACEM</span>
                        <span class="partner-item">Yamaha</span>
                        <span class="partner-item">Sony Music</span>
                        <span class="partner-item">FNAC</span>
                        <span class="partner-item">JBL</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- ABOUT PAGE -->
    <div id="aboutPage" class="page">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('landingPage')">RiseArt</div>
                <div class="header-nav">
                    <button onclick="showPage('landingPage')">← Retour</button>
                </div>
            </div>
        </div>
        <div class="about-page">
            <div class="about-container">
                <h2>Notre Manifeste : Révéler les Futures Stars</h2>
                
                <h3>L'Histoire Derrière RiseArt</h3>
                <p>Chez RiseArt, nous croyons qu'un talent exceptionnel ne devrait jamais rester dans l'ombre par manque d'opportunités, de réseau ou de savoir-faire. Notre histoire est née d'un constat simple et frustrant : des milliers d'étudiants et de jeunes artistes émergents se sentent isolés et démunis face à la complexité du monde artistique.</p>
                <p>Nous ne sommes qu'une plateforme, nous sommes la réponse à ce dilemme. <strong>RiseArt est l'agence artistique digitale "tout-en-un"</strong> conçue spécifiquement pour vous, les créateurs de demain.</p>
                
                <h3>Notre Mission : Transformer la Passion en Carrière</h3>
                <p>Notre but ultime est de <strong>démocratiser l'accès au monde artistique</strong> en étant le tremplin professionnel dont vous avez besoin.</p>
                <p>Que vous soyez musicien, vidéaste, danseur ou graphiste, RiseArt est votre boîte à outils complète pour :</p>
                <ul>
                    <li><strong>Apprendre</strong> : Maîtrisez les codes de l'industrie (droit d'auteur, production, promotion) grâce à nos parcours guidés.</li>
                    <li><strong>Créer</strong> : Développez votre identité visuelle unique et construisez un portfolio professionnel.</li>
                    <li><strong>Partager & Réseauter</strong> : Trouvez vos prochains collaborateurs via notre matchmaking créatif.</li>
                    <li><strong>Percer</strong> : Accédez à des opportunités exclusives pour faire décoller votre projet.</li>
                </ul>
                
                <h3>Notre ADN : Communauté, Accessibilité et Vision</h3>
                <p><strong>Accessibilité & Simplicité</strong> : Notre plateforme est ultra-intuitive, 100% gratuite pour les étudiants et simple d'utilisation pour tous.</p>
                <p><strong>Communauté au Cœur</strong> : RiseArt est le lieu où les étudiants et artistes s'épaulent, collaborent et grandissent ensemble.</p>
                <p><strong>Visionnaire</strong> : Nous révélons des talents. Notre ambition est de faire naître ici les futures stars qui redéfiniront le paysage artistique mondial.</p>
                
                <p style="text-align: center; font-size: 1.3rem; margin-top: 2rem; font-weight: 600; color: var(--purple-medium);">Rejoignez le mouvement. Votre art mérite d'être entendu. Votre carrière commence ici.</p>
            </div>
        </div>
    </div>
    
    <!-- LOGIN PAGE -->
    <div id="loginPage" class="page">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('landingPage')">RiseArt</div>
                <div class="header-nav">
                    <button onclick="showPage('landingPage')">← Retour</button>
                    <button onclick="showPage('signupPage')">S'inscrire</button>
                </div>
            </div>
        </div>
        <div class="signup-page">
            <div class="signup-container">
                <h1 style="color: var(--purple-dark); margin-bottom: 0.5rem;">Se connecter</h1>
                <p style="color: var(--purple-medium); margin-bottom: 2rem;">Content de te revoir !</p>
                <div class="form-section">
                    <div class="form-group">
                        <label>Email</label>
                        <input type="email" required>
                    </div>
                    <div class="form-group">
                        <label>Mot de passe</label>
                        <input type="password" required>
                    </div>
                    <button class="btn" style="width: 100%;" onclick="showPage('dashboardPage')">Se connecter</button>
                    <p style="text-align: center; margin-top: 1.5rem;">
                        Pas encore de compte ? <a href="#" onclick="showPage('signupPage'); return false;" style="color: var(--purple-medium); font-weight: 600;">S'inscrire</a>
                    </p>
                </div>
            </div>
        </div>
    </div>
    
    <!-- SIGNUP PAGE (Multi-Step Form) -->
    <div id="signupPage" class="page">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('landingPage')">RiseArt</div>
                <div class="header-nav">
                    <button onclick="showPage('landingPage')">← Retour</button>
                    <button onclick="showPage('loginPage')">Se connecter</button>
                </div>
            </div>
        </div>
        <div class="signup-page">
            <div class="signup-container">
                <h1 style="color: var(--purple-dark); margin-bottom: 0.5rem;">Rejoins RiseArt</h1>
                <p style="color: var(--purple-medium); margin-bottom: 2rem;">Commence ton parcours artistique dès maintenant</p>
                <div class="quiz-progress">
                    <div class="quiz-progress-bar" id="signupProgress"></div>
                </div>
                <div class="step-indicator" id="stepIndicator">Étape 1 sur 5</div>
                
                <!-- STEP 1: Inscription & Statut -->
                <div id="step1" class="form-section">
                    <h2>1. Coordonnées & Statut</h2>
                    <div class="form-group">
                        <label>Nom</label>
                        <input type="text" id="nom" required>
                    </div>
                    <div class="form-group">
                        <label>Prénom</label>
                        <input type="text" id="prenom" required>
                    </div>
                    <div class="form-group">
                        <label>Email</label>
                        <input type="email" id="email" required>
                        <small style="color: var(--purple-medium);">Utilisez votre email étudiant si vous êtes étudiant(e)</small>
                    </div>
                    <div class="form-group">
                        <label>Mot de passe</label>
                        <input type="password" id="password" required>
                    </div>
                    <div class="form-group">
                        <label>Statut</label>
                        <div class="radio-group">
                            <label class="radio-option">
                                <input type="radio" name="statut" value="etudiant" required>
                                <span>Étudiant(e) - Gratuit, accès complet</span>
                            </label>
                            <label class="radio-option">
                                <input type="radio" name="statut" value="non-etudiant">
                                <span>Jeune Artiste/Adulte non-étudiant - Abonnement 7.99€/mois</span>
                            </label>
                            <label class="radio-option">
                                <input type="radio" name="statut" value="professionnel">
                                <span>Professionnel de l'industrie - Accès Partenaire (Gratuit)</span>
                            </label>
                        </div>
                    </div>
                    <button class="btn" style="width: 100%;" onclick="checkStatusAndContinue()">Continuer →</button>
                </div>
                
                <!-- STEP 2: Profil & Pseudo -->
                <div id="step2" class="form-section hidden">
                    <h2>2. Votre Profil Public</h2>
                    <p style="margin-bottom: 2rem; color: var(--purple-medium);">C'est le moment de commencer à bâtir votre identité numérique RiseArt.</p>
                    <div class="form-group">
                        <label>Pseudonyme ou nom de scène</label>
                        <input type="text" placeholder="Ex: DJ Nova, Sarah Art, Les Étoiles...">
                        <small style="color: var(--purple-medium);">Ce nom apparaîtra sur votre portfolio</small>
                    </div>
                    <div class="form-group">
                        <label>Lien vers votre travail actuel (Optionnel)</label>
                        <input type="url" placeholder="Ex: SoundCloud, Instagram, Behance...">
                    </div>
                    <button class="btn btn-secondary" style="margin-right: 1rem;" onclick="prevStep()">← Retour</button>
                    <button class="btn" onclick="nextStep()">Continuer →</button>
                </div>
                
                <!-- STEP 3: Art et Discipline -->
                <div id="step3" class="form-section hidden">
                    <h2>3. Votre Art et Discipline</h2>
                    <div class="form-group">
                        <label>Discipline artistique principale (Sélection multiple possible)</label>
                        <div class="checkbox-group">
                            <label class="checkbox-option">
                                <input type="checkbox" value="musique">
                                <span>🎵 Musique (Production, Composition, Interprétation)</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="arts-visuels">
                                <span>🎨 Arts Visuels & Photo (Design, Peinture, Sculpture, Photographie)</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="video">
                                <span>🎬 Vidéo & Cinéma (Réalisation, Montage, VFX)</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="danse">
                                <span>💃 Danse & Mouvement (Chorégraphie, Performance)</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="ecriture">
                                <span>✍️ Écriture & Littérature (Paroles, Scénario, Poésie)</span>
                            </label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Niveau actuel</label>
                        <div class="radio-group">
                            <label class="radio-option">
                                <input type="radio" name="niveau" value="debutant" required>
                                <span>🌱 Débutant(e) Curieux(se)</span>
                            </label>
                            <label class="radio-option">
                                <input type="radio" name="niveau" value="intermediaire">
                                <span>🌿 Intermédiaire Créatif(ve)</span>
                            </label>
                            <label class="radio-option">
                                <input type="radio" name="niveau" value="avance">
                                <span>🌳 Avancé(e) Autodidacte</span>
                            </label>
                        </div>
                    </div>
                    <button class="btn btn-secondary" style="margin-right: 1rem;" onclick="prevStep()">← Retour</button>
                    <button class="btn" onclick="nextStep()">Continuer →</button>
                </div>
                
                <!-- STEP 4: Univers & Objectifs -->
                <div id="step4" class="form-section hidden">
                    <h2>4. Votre Univers & Objectifs</h2>
                    <div class="form-group">
                        <label>Style artistique/genre principal</label>
                        <input type="text" placeholder="Ex: Pop Urbaine, Photo minimaliste...">
                    </div>
                    <div class="form-group">
                        <label>Vos 3 plus grandes influences</label>
                        <textarea rows="3" placeholder="Ex: David Bowie, le Pop Art, l'architecture romaine..."></textarea>
                    </div>
                    <div class="form-group">
                        <label>Objectif prioritaire pour les 6 prochains mois</label>
                        <select required>
                            <option value="">Sélectionnez...</option>
                            <option value="apprendre">APPRENDRE les bases de l'industrie</option>
                            <option value="creer">CRÉER un premier projet concret (EP, exposition)</option>
                            <option value="publier">PUBLIER et diffuser mon travail</option>
                            <option value="promouvoir">PROMOUVOIR mon art et trouver mon public</option>
                        </select>
                    </div>
                    <button class="btn btn-secondary" style="margin-right: 1rem;" onclick="prevStep()">← Retour</button>
                    <button class="btn" onclick="nextStep()">Continuer →</button>
                </div>
                
                <!-- STEP 5: Communauté & Collaboration -->
                <div id="step5" class="form-section hidden">
                    <h2>5. Communauté & Collaboration</h2>
                    <div class="form-group">
                        <label>Recherche de collaborateurs ?</label>
                        <div class="radio-group">
                            <label class="radio-option">
                                <input type="radio" name="recherche-collab" value="oui" required>
                                <span>Oui, je veux être mis(e) en relation avec d'autres artistes</span>
                            </label>
                            <label class="radio-option">
                                <input type="radio" name="recherche-collab" value="non" checked>
                                <span>Non, je travaille en solo pour le moment</span>
                            </label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Type de profil recherché (si "Oui")</label>
                        <div class="checkbox-group">
                            <label class="checkbox-option">
                                <input type="checkbox" value="musiciens">
                                <span>🎹 Musiciens / Compositeurs</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="videastes">
                                <span>🎬 Vidéastes / Monteurs</span>
                            </label>
                            <label class="checkbox-option">
                                <input type="checkbox" value="designers">
                                <span>🎨 Designers / Graphistes</span>
                            </label>
                        </div>
                    </div>
                    <button class="btn btn-secondary" style="margin-right: 1rem;" onclick="prevStep()">← Retour</button>
                    <button class="btn" onclick="completeSignup()">Terminer !</button>
                </div>
            </div>
        </div>
    </div>
    
    <!-- PAYMENT PAGE -->
    <div id="paymentPage" class="page">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('landingPage')">RiseArt</div>
                <div class="header-nav">
                    <!-- Retour à l'étape 1 du signup -->
                    <button onclick="showPage('signupPage'); currentStep=1; updateProgress(); document.getElementById('step1').classList.remove('hidden');">← Retour Inscription</button>
                </div>
            </div>
        </div>
        <div class="payment-page">
            <div class="payment-container">
                <h2>Finalisation : Abonnement RiseArt Pro</h2>
                <p>Tu n'as pas le statut étudiant ? Pas de problème ! Accède à l'intégralité du parcours pour seulement <strong>7,99 €/mois</strong> (Annulation facile à tout moment).</p>
                
                <div class="mt-8 mb-6 p-4 text-center border-4 border-[var(--cyan)] rounded-xl bg-gray-50">
                     <p style="font-size: 2rem; font-weight: 700; color: var(--purple-dark);">7,99 € <span style="font-size: 1.2rem; font-weight: 400;">/ Mois</span></p>
                </div>
                
                <div class="form-group">
                    <label>Numéro de carte</label>
                    <input type="text" placeholder="xxxx xxxx xxxx xxxx" required>
                </div>
                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem;">
                    <div class="form-group">
                        <label>Expiration (MM/AA)</label>
                        <input type="text" placeholder="01/25" required>
                    </div>
                    <div class="form-group">
                        <label>CVV</label>
                        <input type="text" placeholder="123" required>
                    </div>
                </div>
                <button class="btn" style="width: 100%; margin-top: 2rem;" onclick="showPage('dashboardPage')">Payer 7,99 € et accéder au Dashboard</button>
            </div>
        </div>
    </div>
    
    <!-- DASHBOARD PAGE -->
    <div id="dashboardPage" class="page">
        <div class="header">
            <div class="header-content">
                <div class="header-logo" onclick="showPage('dashboardPage')">RiseArt</div>
                <div class="header-nav dashboard-header-nav active">
                    <a href="#" onclick="showPage('dashboardPage'); return false;">Accueil</a>
                    <!-- Correction des appels JS pour utiliser showMessage -->
                    <a href="#" onclick="showMessage('La page Portfolio est en cours de création, bientôt disponible !'); return false;">Portfolio</a>
                    <a href="#" onclick="showMessage('Les Opportunités arrivent ! Restez connecté !'); return false;">Opportunités</a>
                    <a href="#" onclick="showMessage('Le Chat de communauté est en cours de déploiement !'); return false;">Chat</a>
                    <a href="#" onclick="showMessage('FAQ et Centre d\'aide seront bientôt là pour vous assister.'); return false;">Aide & FAQ</a>
                    <button onclick="showPage('landingPage')">Déconnexion</button>
                </div>
            </div>
        </div>
        <div class="dashboard-content">
            <div class="welcome-banner">
                <h1 style="font-size: 2.5rem; margin-bottom: 1rem;">Bienvenue sur RiseArt !</h1>
                <p style="font-size: 1.2rem;">Ton parcours artistique commence maintenant 🎨</p>
            </div>
            
            <div class="dashboard-grid">
                <div class="dashboard-card">
                    <h3 style="color: var(--purple-medium); margin-bottom: 1rem;">📚 Mon Parcours</h3>
                    <p>Découvre les modules adaptés à ton niveau et ton objectif prioritaire pour les 6 prochains mois.</p>
                </div>
                <div class="dashboard-card">
                    <h3 style="color: var(--purple-medium); margin-bottom: 1rem;">💼 Mon Portfolio</h3>
                    <p>Construis ton book professionnel en ligne en téléchargeant tes meilleures créations.</p>
                </div>
                <div class="dashboard-card">
                    <h3 style="color: var(--purple-medium); margin-bottom: 1rem;">🤝 Networking</h3>
                    <p>Trouve tes collaborateurs idéaux grâce à notre outil de matchmaking basé sur les affinités artistiques.</p>
                </div>
                <div class="dashboard-card">
                    <h3 style="color: var(--purple-medium); margin-bottom: 1rem;">🎯 Opportunités</h3>
                    <p>Accède aux annonces de concours, appels à projets et partenariats exclusifs.</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        let currentStep = 1;
        const totalSteps = 5;
        const messageBox = document.getElementById('messageBox');
        
        // --- UTILS ---
        
        /**
         * Affiche un message non-bloquant en haut à droite de l'écran.
         */
        function showMessage(text) {
            if (!messageBox) return; // Sécurité au cas où l'élément n'est pas chargé
            
            messageBox.textContent = text;
            messageBox.classList.remove('hidden');
            messageBox.classList.remove('translate-x-full');
            
            setTimeout(() => {
                messageBox.classList.add('translate-x-full');
                setTimeout(() => messageBox.classList.add('hidden'), 500);
            }, 3000);
        }

        /**
         * Change la page active et met à jour l'affichage du header.
         */
        function showPage(pageId) {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            const targetPage = document.getElementById(pageId);
            if (!targetPage) {
                console.error(`Page with ID ${pageId} not found.`);
                return;
            }
            targetPage.classList.add('active');
            window.scrollTo(0, 0);

            // Gère l'affichage des boutons du header entre landing et dashboard
            const defaultNav = document.querySelector('.header-nav:not(.dashboard-header-nav)');
            const dashboardNav = document.querySelector('.dashboard-header-nav');

            if (pageId === 'dashboardPage') {
                // Montre la navigation du Dashboard
                if (defaultNav) defaultNav.style.display = 'none';
                if (dashboardNav) dashboardNav.classList.add('active');
            } else {
                // Montre la navigation par défaut (Landing/Login/Signup)
                if (defaultNav) defaultNav.style.display = 'flex';
                if (dashboardNav) dashboardNav.classList.remove('active');
                // Réinitialiser le formulaire d'inscription quand on quitte
                if (pageId === 'landingPage') {
                    resetSignupForm();
                }
            }
        }
        
        /**
         * Met à jour la barre de progression et l'indicateur de l'étape.
         */
        function updateProgress() {
            const progress = (currentStep / totalSteps) * 100;
            const progressBar = document.getElementById('signupProgress');
            const stepIndicator = document.getElementById('stepIndicator');

            if (progressBar) progressBar.style.width = progress + '%';
            if (stepIndicator) stepIndicator.textContent = `Étape ${currentStep} sur ${totalSteps}`;
        }
        
        /**
         * Passe à l'étape suivante du formulaire d'inscription.
         */
        function nextStep() {
            if (currentStep < totalSteps) {
                const currentStepElement = document.getElementById('step' + currentStep);
                if (currentStepElement) currentStepElement.classList.add('hidden');

                currentStep++;
                
                const nextStepElement = document.getElementById('step' + currentStep);
                if (nextStepElement) nextStepElement.classList.remove('hidden');

                updateProgress();
                window.scrollTo(0, 0);
            }
        }
        
        /**
         * Revient à l'étape précédente du formulaire d'inscription.
         */
        function prevStep() {
            if (currentStep > 1) {
                const currentStepElement = document.getElementById('step' + currentStep);
                if (currentStepElement) currentStepElement.classList.add('hidden');

                currentStep--;

                const prevStepElement = document.getElementById('step' + currentStep);
                if (prevStepElement) prevStepElement.classList.remove('hidden');

                updateProgress();
                window.scrollTo(0, 0);
            }
        }
        
        /**
         * Vérifie le statut de l'utilisateur (Étape 1) et dirige vers l'étape suivante ou le paiement.
         */
        function checkStatusAndContinue() {
            // Note: Simplifié, une vérification plus complète de l'email serait requise en production.
            const nom = document.getElementById('nom').value.trim();
            const email = document.getElementById('email').value.trim();
            const password = document.getElementById('password').value.trim();
            const statut = document.querySelector('input[name="statut"]:checked');
            
            // Validation de base pour l'étape 1
            if (!nom || !email || !password || !statut) {
                showMessage('Veuillez remplir tous les champs obligatoires de l\'étape 1.');
                return;
            }

            if (statut.value === 'non-etudiant') {
                showPage('paymentPage');
            } else {
                nextStep();
            }
        }
        
        /**
         * Finalise l'inscription et affiche le dashboard.
         */
        function completeSignup() {
            // Ici, la logique pour enregistrer les données utilisateur (simulé)
            showMessage('Inscription terminée ! Bienvenue sur RiseArt.');
            showPage('dashboardPage');
            resetSignupForm(); // Réinitialiser pour la prochaine fois
        }
        
        /**
         * Réinitialise le formulaire d'inscription à l'étape 1.
         */
        function resetSignupForm() {
            // Masquer toutes les étapes et n'afficher que la première
            for (let i = 1; i <= totalSteps; i++) {
                const step = document.getElementById('step' + i);
                if (step) {
                    if (i === 1) {
                        step.classList.remove('hidden');
                    } else {
                        step.classList.add('hidden');
                    }
                }
            }
            // Réinitialiser la progression et le compteur d'étape
            currentStep = 1;
            updateProgress();
            
            // Réinitialiser les champs de formulaire (optionnel, mais bonne pratique)
            document.getElementById('signupPage').querySelectorAll('input, select, textarea').forEach(el => {
                if (el.type === 'radio' || el.type === 'checkbox') {
                    el.checked = false;
                } else {
                    el.value = '';
                }
            });
        }

        // Initialisation au chargement de la page
        document.addEventListener('DOMContentLoaded', () => {
            updateProgress();
            // Assurer que seule la landing page est active au départ
            showPage('landingPage'); 
        });
        
    </script>
</body>
</html>
