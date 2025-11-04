<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grin des Akhy et Houkty - Cours Islamiques et Activités</title>
    <style>
        /* Variables CSS pour les couleurs et polices */
        :root {
            --primary-color: #1a5e1a;
            --secondary-color: #2d882d;
            --accent-color: #f1c40f;
            --light-color: #f8f9fa;
            --dark-color: #343a40;
            --text-color: #333;
            --font-main: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            --font-arabic: 'Traditional Arabic', 'Scheherazade', serif;
        }

        /* Reset et styles de base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-main);
            color: var(--text-color);
            line-height: 1.6;
            background-color: #f5f5f5;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header */
        header {
            background-color: var(--primary-color);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
        }

        .logo img {
            height: 60px;
            margin-right: 15px;
            border-radius: 5px;
        }

        .logo-text h1 {
            font-size: 1.5rem;
            margin-bottom: 5px;
        }

        .logo-text p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 20px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: var(--accent-color);
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('IMG-20250211-WA0019.jpg') no-repeat center center/cover;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }

        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
        }

        .free-badge {
            display: inline-block;
            background-color: var(--accent-color);
            color: var(--dark-color);
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-bottom: 1rem;
            font-size: 1.1rem;
        }

        .online-badge {
            display: inline-block;
            background-color: #3498db;
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-top: 1rem;
            font-size: 1rem;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: var(--dark-color);
            padding: 12px 30px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: #e6b800;
            transform: translateY(-3px);
        }

        .btn-whatsapp {
            background-color: #25D366;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-whatsapp:hover {
            background-color: #128C7E;
        }

        /* Sections générales */
        section {
            padding: 4rem 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-size: 2rem;
            color: var(--primary-color);
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--accent-color);
        }

        /* Cours */
        .courses-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .course-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
            position: relative;
        }

        .course-card:hover {
            transform: translateY(-10px);
        }

        .free-tag {
            position: absolute;
            top: 10px;
            right: 10px;
            background-color: var(--accent-color);
            color: var(--dark-color);
            padding: 5px 10px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 0.8rem;
            z-index: 1;
        }

        .online-tag {
            position: absolute;
            top: 10px;
            left: 10px;
            background-color: #3498db;
            color: white;
            padding: 5px 10px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 0.8rem;
            z-index: 1;
        }

        .course-img {
            height: 200px;
            overflow: hidden;
        }

        .course-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .course-card:hover .course-img img {
            transform: scale(1.1);
        }

        .course-content {
            padding: 1.5rem;
        }

        .course-content h3 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        /* Cérémonies Section */
        .ceremonies {
            background-color: var(--light-color);
        }

        .ceremonies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .ceremony-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .ceremony-card:hover {
            transform: translateY(-5px);
        }

        .ceremony-img {
            height: 200px;
            overflow: hidden;
        }

        .ceremony-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .ceremony-content {
            padding: 1.5rem;
        }

        .ceremony-date {
            color: var(--secondary-color);
            font-weight: bold;
            margin-bottom: 10px;
        }

        .ceremony-content h3 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        /* Responsables Section */
        .responsables {
            background-color: white;
        }

        .responsables-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .responsable-card {
            background-color: var(--light-color);
            border-radius: 8px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .responsable-card:hover {
            transform: translateY(-5px);
        }

        .responsable-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .whatsapp-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background-color: #25D366;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            margin-top: 1rem;
            transition: background-color 0.3s;
        }

        .whatsapp-btn:hover {
            background-color: #128C7E;
        }

        /* Galerie */
        .gallery {
            background-color: var(--light-color);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
        }

        .gallery-item {
            position: relative;
            border-radius: 8px;
            overflow: hidden;
            height: 250px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.7));
            color: white;
            padding: 1rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        /* Activités */
        .activities {
            background-color: white;
        }

        .activities-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .activity-item {
            text-align: center;
            padding: 2rem 1rem;
            background-color: var(--light-color);
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .activity-item:hover {
            transform: translateY(-5px);
        }

        .activity-icon {
            font-size: 3rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        /* Formulaire d'inscription */
        .inscription {
            background-color: var(--light-color);
        }

        .form-container {
            max-width: 700px;
            margin: 0 auto;
            background-color: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
        }

        .form-row {
            display: flex;
            gap: 1rem;
        }

        .form-row .form-group {
            flex: 1;
        }

        select.form-control {
            appearance: none;
            background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
            background-repeat: no-repeat;
            background-position: right 15px center;
            background-size: 16px;
        }

        .checkbox-group {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .checkbox-item {
            display: flex;
            align-items: center;
        }

        .checkbox-item input {
            margin-right: 5px;
        }

        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 3rem 0 1rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            color: var(--accent-color);
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }

        .footer-section p, .footer-section a {
            color: #ccc;
            margin-bottom: 10px;
            display: block;
            text-decoration: none;
        }

        .footer-section a:hover {
            color: white;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background-color: var(--accent-color);
            color: var(--dark-color);
        }

        .copyright {
            text-align: center;
            padding-top: 1rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.9rem;
            color: #aaa;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }

            .logo {
                margin-bottom: 1rem;
            }

            nav ul {
                flex-direction: column;
                width: 100%;
                display: none;
            }

            nav ul.show {
                display: flex;
            }

            nav ul li {
                margin: 10px 0;
            }

            .mobile-menu {
                display: block;
                position: absolute;
                top: 20px;
                right: 20px;
            }

            .hero h2 {
                font-size: 2rem;
            }

            .form-row {
                flex-direction: column;
                gap: 0;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <!-- Logo du Grin -->
                    <img src="IMG-20250211-WA0019.jpg" alt="Logo Grin des Akhy et Houkty">
                    <div class="logo-text">
                        <h1>Grin des Akhy et Houkty</h1>
                        <h2>(section Abobo)</h2>
                        <p>Éducation islamique et activités communautaires</p>
                    </div>
                </div>
                <nav>
                    <ul>
                        <li><a href="#accueil">Accueil</a></li>
                        <li><a href="#cours">Cours</a></li>
                        <li><a href="#ceremonies">Cérémonies</a></li>
                        <li><a href="#responsables">Responsables</a></li>
                        <li><a href="#galerie">Galerie</a></li>
                        <li><a href="#activites">Activités</a></li>
                        <li><a href="#inscription">Inscription</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </nav>
                <div class="mobile-menu">☰</div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="accueil">
        <div class="container">
            <div class="free-badge">TOUS NOS COURS SONT GRATUITS</div>
            <h2>Bienvenue au Grin des Akhy et Houkty</h2>
            <p>Un espace dédié à l'apprentissage islamique, au développement spirituel et aux activités communautaires enrichissantes.</p>
            <div class="online-badge">COURS EN LIGNE DISPONIBLES POUR LA DIASPORA</div>
            <a href="#inscription" class="btn">S'inscrire maintenant</a>
        </div>
    </section>

    <!-- Cours Section -->
    <section id="cours">
        <div class="container">
            <div class="section-title">
                <h2>Nos Cours</h2>
                <p>Tous nos cours sont entièrement gratuits et ouverts à tous</p>
                <p><strong>Cours en ligne disponibles pour les membres de la diaspora</strong></p>
            </div>
            <div class="courses-grid">
                <div class="course-card">
                    <div class="free-tag">GRATUIT</div>
                    <div class="online-tag">EN LIGNE</div>
                    <div class="course-img">
                        <img src="le-tajwid-simplifie-cahier-d-exercices-niveau-1-amp-2-edition-sana-premiere-edition-2015.jpg" alt="Cours de Tajwid">
                    </div>
                    <div class="course-content">
                        <h3>Tajwid</h3>
                        <p>Apprenez les règles de récitation du Coran avec une prononciation correcte et une mélodie appropriée.</p>
                    </div>
                </div>
                <div class="course-card">
                    <div class="free-tag">GRATUIT</div>
                    <div class="online-tag">EN LIGNE</div>
                    <div class="course-img">
                        <img src="voyelles_en_arabe.jpg" alt="Cours d'Alphabet Arabe">
                    </div>
                    <div class="course-content">
                        <h3>Alphabet Arabe</h3>
                        <p>Maîtrisez l'alphabet arabe, base essentielle pour la lecture du Coran et la compréhension des textes islamiques.</p>
                    </div>
                </div>
                <div class="course-card">
                    <div class="free-tag">GRATUIT</div>
                    <div class="online-tag">EN LIGNE</div>
                    <div class="course-img">
                        <img src="quran-89066_1280-1-1024x736.webp" alt="Étude du Coran">
                    </div>
                    <div class="course-content">
                        <h3>Coran</h3>
                        <p>Étude approfondie du Saint Coran avec mémorisation, compréhension et application dans la vie quotidienne.</p>
                    </div>
                </div>
                <div class="course-card">
                    <div class="free-tag">GRATUIT</div>
                    <div class="online-tag">EN LIGNE</div>
                    <div class="course-img">
                        <img src="téléchargement.jpeg" alt="Étude du Zabour">
                    </div>
                    <div class="course-content">
                        <h3>Zabour</h3>
                        <p>Découverte et étude des psaumes (Zabour) révélés au Prophète Dawoud (David).</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <!-- Responsables Section -->
    <section class="responsables" id="responsables">
        <div class="container">
            <div class="section-title">
                <h2>Nos Responsables</h2>
                <p>Contactez directement nos responsables pour vos inscriptions et questions</p>
            </div>
            <div class="responsables-grid">
                <div class="responsable-card">
                    <div class="responsable-icon">👨‍💼</div>
                    <h3>Mr. Abou</h3>
                    <p>Responsable des inscriptions</p>
                    <a href="https://wa.me/2250787867730" class="whatsapp-btn" target="_blank">
                        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                        +225 07 87 86 77 30
                    </a>
                </div>
                <div class="responsable-card">
                    <div class="responsable-icon">👩‍💼</div>
                    <h3>Mlle. Keita</h3>
                    <p>Responsable pédagogique</p>
                    <a href="https://wa.me/2250554882003" class="whatsapp-btn" target="_blank">
                        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                        +225 05 54 88 20 03
                    </a>
                </div>
                <div class="responsable-card">
                    <div class="responsable-icon">👩‍🏫</div>
                    <h3>Mlle.Kamagaté</h3>
                    <p>Responsable des inscriptions</p>
                    <a href="https://wa.me/22501553348" class="whatsapp-btn" target="_blank">
                        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                        +225 01 55 33 48
                    </a>
                </div>
                <div class="responsable-card">
                    <div class="responsable-icon">👨‍💼</div>
                    <h3>Mr. Dramé</h3>
                    <p>Responsable des inscriptions</p>
                    <a href="https://wa.me/2250160303669" class="whatsapp-btn" target="_blank">
                        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                        +225 01 60 30 36 69
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Galerie Section -->
    <section class="gallery" id="galerie">
        <div class="container">
            <div class="section-title">
                <h2>Galerie</h2>
            </div>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="IMG-20250803-WA0013.jpg" alt="Cours de formation">
                    <div class="gallery-overlay">
                        <h3>Cours de formation</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="IMG-20250225-WA0144.jpg" alt="Conférences">
                    <div class="gallery-overlay">
                        <h3>Conférences</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="IMG-20250803-WA0020.jpg" alt="Cérémonies religieuses">
                    <div class="gallery-overlay">
                        <h3>Cérémonies religieuses</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="IMG-20250105-WA0123.jpg" alt="Activités sportives">
                    <div class="gallery-overlay">
                        <h3>Activités sportives</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="IMG-20250225-WA0306.jpg" alt="Séminaires">
                    <div class="gallery-overlay">
                        <h3>Séminaires</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="IMG-20250225-WA0100.jpg" alt="Cérémonies communautaires">
                    <div class="gallery-overlay">
                        <h3>Cérémonies communautaires</h3>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Activités Section -->
    <section class="activities" id="activites">
        <div class="container">
            <div class="section-title">
                <h2>Nos Activités</h2>
            </div>
            <div class="activities-grid">
                <div class="activity-item">
                    <div class="activity-icon">🎉</div>
                    <h3>Cérémonies</h3>
                    <p>Organisation de cérémonies religieuses et communautaires pour renforcer les liens fraternels.</p>
                </div>
                <div class="activity-item">
                    <div class="activity-icon">⚽</div>
                    <h3>Activités Sportives</h3>
                    <p>Promotion du sport sain comme moyen de renforcer le corps et l'esprit selon les principes islamiques.</p>
                </div>
                <div class="activity-item">
                    <div class="activity-icon">📚</div>
                    <h3>Séminaires</h3>
                    <p>Conférences et séminaires sur divers sujets islamiques avec des érudits et spécialistes.</p>
                </div>
                <div class="activity-item">
                    <div class="activity-icon">👨‍👩‍👧‍👦</div>
                    <h3>Activités Communautaires</h3>
                    <p>Événements rassembleurs pour toute la famille, favorisant l'entraide et la solidarité.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Inscription Section -->
    <section class="inscription" id="inscription">
        <div class="container">
            <div class="section-title">
                <h2>Inscription</h2>
                <p>Inscrivez-vous gratuitement à nos cours et activités</p>
            </div>
            <div class="form-container">
                <form id="inscription-form">
                    <div class="form-group">
                        <label for="responsable">Choisissez un responsable *</label>
                        <select id="responsable" class="form-control" required>
                            <option value="">Sélectionnez un responsable</option>
                            <option value="2250787867730">Mr. Abou (+225 07 87 86 77 30)</option>
                            <option value="2250554882003">Mme. Assetou (+225 05 54 88 20 03)</option>
                            <option value="22501553348">Mme. Myyy (+225 01 55 33 48)</option>
                            <option value="2250160303669">Mr. Dramé (+225 01 60 30 36 69)</option>
                        </select>
                    </div>
                    <div class="form-row">
                        <div class="form-group">
                            <label for="prenom">Prénom *</label>
                            <input type="text" id="prenom" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label for="nom">Nom *</label>
                            <input type="text" id="nom" class="form-control" required>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="email">Email *</label>
                        <input type="email" id="email" class="form-control" required>
                    </div>
                    <div class="form-group">
                        <label for="telephone">Téléphone *</label>
                        <input type="tel" id="telephone" class="form-control" required>
                    </div>
                    <div class="form-group">
                        <label for="age">Âge</label>
                        <input type="number" id="age" class="form-control" min="5" max="100">
                    </div>
                    <div class="form-group">
                        <label for="localisation">Localisation</label>
                        <select id="localisation" class="form-control">
                            <option value="">Sélectionnez votre localisation</option>
                            <option value="abidjan">Abidjan, Côte d'Ivoire</option>
                            <option value="diaspora">Diaspora (cours en ligne)</option>
                            <option value="autre">Autre</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="niveau">Niveau de connaissance</label>
                        <select id="niveau" class="form-control">
                            <option value="">Sélectionnez votre niveau</option>
                            <option value="debutant">Débutant</option>
                            <option value="intermediaire">Intermédiaire</option>
                            <option value="avance">Avancé</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Cours d'intérêt *</label>
                        <div class="checkbox-group">
                            <div class="checkbox-item">
                                <input type="checkbox" id="tajwid" name="cours" value="tajwid">
                                <label for="tajwid">Tajwid</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="alphabet" name="cours" value="alphabet">
                                <label for="alphabet">Alphabet Arabe</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="coran" name="cours" value="coran">
                                <label for="coran">Coran</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="zabour" name="cours" value="zabour">
                                <label for="zabour">Zabour</label>
                            </div>
                            <div class="checkbox-item">
                                <input type="checkbox" id="fiqh" name="cours" value="fiqh">
                                <label for="fiqh">Fiqh</label>
                            </div>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="message">Message additionnel</label>
                        <textarea id="message" class="form-control" rows="4"></textarea>
                    </div>
                    <button type="submit" class="btn btn-whatsapp" style="width: 100%;">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                        Envoyer l'inscription par WhatsApp
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Grin des Akhy et Houkty</h3>
                    <p>Un espace dédié à l'éducation islamique et aux activités communautaires pour le développement spirituel et social.</p>
                    <p><strong>Tous nos cours sont entièrement gratuits</strong></p>
                    <div class="social-links">
                        <a href="https://www.tiktok.com/@abdoul_hafiz.10" target="_blank" aria-label="TikTok Jardin Spirituel">
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                                <path d="M19.589 6.686a4.793 4.793 0 0 1-3.77-4.245V2h-3.445v13.672a2.896 2.896 0 0 1-5.201 1.743l-.002-.001.002.001a2.895 2.895 0 0 1 3.183-4.51v-3.5a6.329 6.329 0 0 0-5.394 10.692 6.33 6.33 0 0 0 10.857-4.424V8.687a8.182 8.182 0 0 0 4.773 1.526V6.79a4.831 4.831 0 0 1-1.003-.104z"/>
                            </svg>
                        </a>
                    </div>
                </div>
                <div class="footer-section">
                    <h3>Liens Rapides</h3>
                    <a href="#accueil">Accueil</a>
                    <a href="#cours">Cours</a>
                    <a href="#ceremonies">Cérémonies</a>
                    <a href="#responsables">Responsables</a>
                    <a href="#galerie">Galerie</a>
                    <a href="#activites">Activités</a>
                    <a href="#inscription">Inscription</a>
                </div>
                <div class="footer-section">
                    <h3>Contact</h3>
                    <p><strong>Mr. Abou</strong></p>
                    <p>📞 +225 07 87 86 77 30</p>
                    <p><strong>Mme. Assetou</strong></p>
                    <p>📞 +225 05 54 88 20 03</p>
                    <p><strong>Mme. Myyy</strong></p>
                    <p>📞 +225 01 55 33 48</p>
                    <p><strong>Mr. Dramé</strong></p>
                    <p>📞 +225 01 60 30 36 69</p>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2026 Grin des Akhy et Houkty. Tous droits réservés.</p>
            </div>
        </div>
    </footer>

    <script>
        // Gestion du menu mobile
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            document.querySelector('nav ul').classList.toggle('show');
        });

        // Gestion du formulaire d'inscription
        document.getElementById('inscription-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Récupération des données du formulaire
            const formData = {
                responsable: document.getElementById('responsable').value,
                responsableText: document.getElementById('responsable').options[document.getElementById('responsable').selectedIndex].text,
                prenom: document.getElementById('prenom').value,
                nom: document.getElementById('nom').value,
                email: document.getElementById('email').value,
                telephone: document.getElementById('telephone').value,
                age: document.getElementById('age').value,
                localisation: document.getElementById('localisation').value,
                niveau: document.getElementById('niveau').value,
                cours: Array.from(document.querySelectorAll('input[name="cours"]:checked')).map(cb => cb.value),
                message: document.getElementById('message').value
            };
            
            // Vérifier qu'un responsable est sélectionné
            if (!formData.responsable) {
                alert('Veuillez sélectionner un responsable pour votre inscription.');
                return;
            }
            
            // Préparation du message WhatsApp
            const message = `Nouvelle inscription - Grin des Akhy et Houkty

Responsable: ${formData.responsableText}
Prénom: ${formData.prenom}
Nom: ${formData.nom}
Email: ${formData.email}
Téléphone: ${formData.telephone}
Âge: ${formData.age || 'Non spécifié'}
Localisation: ${formData.localisation || 'Non spécifié'}
Niveau: ${formData.niveau || 'Non spécifié'}
Cours d'intérêt: ${formData.cours.join(', ') || 'Aucun'}
Message: ${formData.message || 'Aucun'}`;

            // Encodage du message pour URL
            const encodedMessage = encodeURIComponent(message);
            
            // Ouvrir WhatsApp avec le numéro du responsable sélectionné
            window.open(`https://wa.me/${formData.responsable}?text=${encodedMessage}`, '_blank');
            
            // Message de confirmation
            alert(`Merci pour votre inscription! Vous allez être redirigé vers WhatsApp pour envoyer votre inscription à ${formData.responsableText.split(' (')[0]}.`);
            this.reset();
        });

        // Gestion du formulaire de cérémonies
        document.getElementById('ceremonie-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Récupération des données du formulaire
            const formData = {
                prenom: document.getElementById('ceremonie-prenom').value,
                nom: document.getElementById('ceremonie-nom').value,
                email: document.getElementById('ceremonie-email').value,
                telephone: document.getElementById('ceremonie-telephone').value,
                ceremonie: document.getElementById('ceremonie-selection').value,
                ceremonieText: document.getElementById('ceremonie-selection').options[document.getElementById('ceremonie-selection').selectedIndex].text,
                participants: document.getElementById('ceremonie-participants').value,
                message: document.getElementById('ceremonie-message').value
            };
            
            // Préparation du message WhatsApp
            const message = `Inscription aux cérémonies - Grin des Akhy et Houkty

Prénom: ${formData.prenom}
Nom: ${formData.nom}
Email: ${formData.email}
Téléphone: ${formData.telephone}
Cérémonie: ${formData.ceremonieText}
Nombre de participants: ${formData.participants || '1'}
Message: ${formData.message || 'Aucun'}`;

            // Encodage du message pour URL
            const encodedMessage = encodeURIComponent(message);
            
            // Ouvrir WhatsApp avec le numéro du premier responsable
            window.open(`https://wa.me/2250787867730?text=${encodedMessage}`, '_blank');
            
            // Message de confirmation
            alert(`Merci pour votre inscription! Vous allez être redirigé vers WhatsApp pour confirmer votre participation.`);
            this.reset();
        });

        // Animation au défilement
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section');
            const navLinks = document.querySelectorAll('nav a');
            
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (pageYOffset >= sectionTop - 60) {
                    current = section.getAttribute('id');
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href').substring(1) === current) {
            
