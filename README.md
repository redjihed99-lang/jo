<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clove House</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Three.js & QRCode.js -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        terracotta: {
                            DEFAULT: '#9C4221',
                            dark: '#82381C',
                            deeper: '#5E2611',
                            light: '#B95B37',
                        },
                        cream: {
                            DEFAULT: '#F4ECE4',
                            light: '#FAF6F2',
                            dark: '#E6D8C8',
                            gold: '#D4A373'
                        }
                    },
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        :root {
            --bg-terracotta: #9C4221;
            --bg-terracotta-dark: #82381C;
            --cream: #F4ECE4;
            --cream-light: #FAF6F2;
        }

        body {
            background-color: var(--bg-terracotta);
            color: var(--cream);
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Canvas 3D strictement en arrière-plan sans bloquer les clics */
        #bg-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none !important;
            opacity: 0.45;
        }

        /* Garantir l'interactivité tactile et souris sur tous les éléments */
        header, main, section, nav, button, input, textarea, form, a {
            pointer-events: auto;
            touch-action: manipulation;
            -webkit-tap-highlight-color: transparent;
        }

        button {
            cursor: pointer;
        }

        /* Carte de fidélité 3D interactive */
        .card-3d-wrapper {
            perspective: 1200px;
            transform-style: preserve-3d;
        }

        .loyalty-card-3d {
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.15s ease-out, box-shadow 0.3s ease;
            box-shadow: 
                0 25px 50px -12px rgba(45, 16, 5, 0.65),
                0 0 0 1px rgba(244, 236, 228, 0.25) inset;
            background: linear-gradient(135deg, #8A3719 0%, #9C4221 45%, #6E2B12 100%);
            overflow: hidden;
        }

        .loyalty-card-3d::before {
            content: '';
            position: absolute;
            inset: 0;
            background: radial-gradient(
                circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
                rgba(250, 246, 242, 0.22) 0%,
                rgba(250, 246, 242, 0.05) 40%,
                transparent 70%
            );
            pointer-events: none;
            z-index: 10;
            transition: opacity 0.3s;
        }

        .card-layer-pop {
            transform: translateZ(24px);
        }

        .card-layer-mid {
            transform: translateZ(14px);
        }

        @keyframes stampPop {
            0% { transform: scale(1.8) rotate(-15deg); opacity: 0; }
            60% { transform: scale(0.9) rotate(4deg); opacity: 1; }
            100% { transform: scale(1) rotate(0deg); opacity: 1; }
        }

        .stamp-animated {
            animation: stampPop 0.55s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
        }

        .glass-terracotta {
            background: rgba(110, 43, 18, 0.78);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(244, 236, 228, 0.2);
            box-shadow: 0 20px 40px -15px rgba(38, 12, 3, 0.5);
        }

        .glass-cream {
            background: rgba(244, 236, 228, 0.97);
            color: #5E2611;
            box-shadow: 0 20px 45px -15px rgba(45, 16, 5, 0.45);
        }

        .btn-3d {
            transition: all 0.2s cubic-bezier(0.25, 0.8, 0.25, 1);
            box-shadow: 0 6px 0 #5E2611, 0 12px 20px rgba(38, 12, 3, 0.35);
        }
        .btn-3d:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #5E2611, 0 5px 10px rgba(38, 12, 3, 0.35);
        }

        .btn-3d-cream {
            transition: all 0.2s cubic-bezier(0.25, 0.8, 0.25, 1);
            box-shadow: 0 5px 0 #CBB8A3, 0 10px 20px rgba(38, 12, 3, 0.3);
        }
        .btn-3d-cream:active {
            transform: translateY(3px);
            box-shadow: 0 2px 0 #CBB8A3, 0 4px 10px rgba(38, 12, 3, 0.3);
        }

        @media print {
            body * {
                visibility: hidden;
            }
            #printable-poster, #printable-poster * {
                visibility: visible;
            }
            #printable-poster {
                position: fixed;
                left: 0;
                top: 0;
                width: 100%;
                height: 100%;
                margin: 0;
                padding: 2rem;
                background-color: #9C4221 !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
                box-shadow: none !important;
                border-radius: 0 !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-cream selection:text-terracotta-deeper">

    <!-- Arrière-plan 3D immersif -->
    <canvas id="bg-canvas"></canvas>

    <!-- Notification Toast flottante -->
    <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Conteneur Principal -->
    <div class="relative z-10 min-h-screen flex flex-col">

        <!-- Barre de Navigation Supérieure -->
        <header class="w-full border-b border-cream/15 bg-terracotta-dark/80 backdrop-blur-md sticky top-0 z-30">
            <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
                <!-- Logo & Slogan Clove House -->
                <button type="button" onclick="switchTab('client')" class="flex items-center gap-3 text-left group focus:outline-none">
                    <div class="w-11 h-11 rounded-2xl bg-terracotta flex items-center justify-center border border-cream/25 shadow-lg group-hover:scale-105 transition-transform shrink-0">
                        <!-- Logo Botanique 'C' fidèle -->
                        <svg viewBox="0 0 120 120" class="w-8 h-8 text-cream fill-current" aria-label="Logo Clove House">
                            <path d="M53 84 C43 86, 33 84, 28 79 C35 73, 45 73, 52 78 Z" />
                            <path d="M47 64 L32 54 M32 54 C26 52, 23 48, 25 45 C28 43, 33 47, 34 52 M36 57 C29 59, 24 62, 25 65 C27 68, 34 65, 38 59 M39 59 C36 51, 35 45, 38 44 C41 44, 43 50, 41 58" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M48 48 L33 34 M33 34 C27 31, 23 26, 25 23 C28 21, 33 26, 34 32 M38 39 C30 39, 23 39, 22 36 C22 33, 29 33, 37 36 M41 41 C37 33, 34 25, 37 23 C40 22, 43 29, 43 39" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M54 36 L47 21 M47 21 C44 15, 44 10, 47 9 C50 9, 51 15, 49 21 M51 28 C53 20, 56 13, 59 14 C62 15, 59 23, 53 29" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M92 36 C86 28, 77 24, 67 24 C49 24, 38 38, 38 57 C38 76, 49 89, 67 89 C78 89, 87 84, 93 76 L89 72 C84 79, 77 83, 68 83 C54 83, 46 72, 46 57 C46 41, 54 30, 68 30 C77 30, 83 34, 88 41 L92 36 Z" />
                            <path d="M86 35 L93 33 L90 42 Z" />
                            <path d="M53 83 L63 94 L68 94 L57 82 Z" />
                        </svg>
                    </div>
                    <div>
                        <span class="font-serif text-base sm:text-xl font-bold tracking-wide text-cream block leading-tight">Every cup tells our story</span>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-cream/80 font-semibold">Clove House</span>
                    </div>
                </button>

                <!-- Navigation principale -->
                <nav class="flex items-center gap-1.5 sm:gap-2">
                    <button type="button" id="nav-client" onclick="switchTab('client')" class="px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-1.5 bg-cream text-terracotta-deeper shadow-md">
                        <i data-lucide="coffee" class="w-4 h-4"></i>
                        <span>Espace Client</span>
                    </button>
                    <button type="button" id="nav-poster" onclick="switchTab('poster')" class="px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-1.5 text-cream/90 hover:bg-cream/15">
                        <i data-lucide="qr-code" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Affiche QR</span>
                    </button>
                    <button type="button" id="nav-admin" onclick="switchTab('admin')" class="px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-1.5 text-cream/90 hover:bg-cream/15 border border-cream/25">
                        <i data-lucide="shield-check" class="w-4 h-4"></i>
                        <span>Gérant</span>
                    </button>
                </nav>
            </div>
        </header>

        <!-- Bandeau en direct : Message du jour & Notifications -->
        <div class="relative z-20 max-w-5xl mx-auto w-full px-4 pt-5">
            <div class="glass-terracotta rounded-2xl p-3.5 sm:p-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
                <div class="flex items-start sm:items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-cream/15 flex items-center justify-center shrink-0 text-cream">
                        <i data-lucide="sparkles" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="text-[10px] font-bold uppercase tracking-widest px-2 py-0.5 rounded-full bg-cream text-terracotta-deeper">Message du jour</span>
                            <span class="text-[11px] text-cream/75 flex items-center gap-1">
                                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Synchro en direct
                            </span>
                        </div>
                        <p id="banner-daily-message" class="text-sm sm:text-base font-medium text-cream mt-1">
                            Bienvenue au Clove House
                        </p>
                    </div>
                </div>
                <button type="button" onclick="toggleNotificationsDrawer()" class="self-end sm:self-center shrink-0 px-3.5 py-2 rounded-xl bg-cream/15 hover:bg-cream/25 border border-cream/25 text-xs font-semibold flex items-center gap-1.5 transition">
                    <i data-lucide="bell" class="w-3.5 h-3.5"></i>
                    <span>Annonces (<span id="notif-count">1</span>)</span>
                </button>
            </div>

            <!-- Tiroir des notifications -->
            <div id="notifications-drawer" class="hidden mt-2 glass-cream rounded-2xl p-4 shadow-xl transition-all">
                <div class="flex items-center justify-between border-b border-terracotta/15 pb-2 mb-3">
                    <h3 class="font-serif text-lg font-bold text-terracotta-deeper flex items-center gap-2">
                        <i data-lucide="megaphone" class="w-4 h-4 text-terracotta"></i> Actualités & Notifications — Clove House
                    </h3>
                    <button type="button" onclick="toggleNotificationsDrawer()" class="text-terracotta/70 hover:text-terracotta p-1.5">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
                <div id="notifications-list" class="space-y-2 max-h-48 overflow-y-auto pr-1"></div>
            </div>
        </div>

        <!-- =====================================================================
             SECTION 1 : ESPACE CLIENT
             ===================================================================== -->
        <main id="view-client" class="relative z-20 flex-1 max-w-5xl mx-auto w-full px-4 py-6 sm:py-8">
            
            <!-- Vue Authentification Client -->
            <div id="client-auth-view" class="max-w-md mx-auto">
                <div class="text-center mb-6">
                    <div class="w-20 h-20 mx-auto mb-3 rounded-3xl bg-terracotta-dark border-2 border-cream/30 shadow-2xl flex items-center justify-center">
                        <svg viewBox="0 0 120 120" class="w-14 h-14 text-cream fill-current">
                            <path d="M53 84 C43 86, 33 84, 28 79 C35 73, 45 73, 52 78 Z" />
                            <path d="M47 64 L32 54 M32 54 C26 52, 23 48, 25 45 C28 43, 33 47, 34 52 M36 57 C29 59, 24 62, 25 65 C27 68, 34 65, 38 59 M39 59 C36 51, 35 45, 38 44 C41 44, 43 50, 41 58" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M48 48 L33 34 M33 34 C27 31, 23 26, 25 23 C28 21, 33 26, 34 32 M38 39 C30 39, 23 39, 22 36 C22 33, 29 33, 37 36 M41 41 C37 33, 34 25, 37 23 C40 22, 43 29, 43 39" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M54 36 L47 21 M47 21 C44 15, 44 10, 47 9 C50 9, 51 15, 49 21 M51 28 C53 20, 56 13, 59 14 C62 15, 59 23, 53 29" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M92 36 C86 28, 77 24, 67 24 C49 24, 38 38, 38 57 C38 76, 49 89, 67 89 C78 89, 87 84, 93 76 L89 72 C84 79, 77 83, 68 83 C54 83, 46 72, 46 57 C46 41, 54 30, 68 30 C77 30, 83 34, 88 41 L92 36 Z" />
                            <path d="M86 35 L93 33 L90 42 Z" />
                            <path d="M53 83 L63 94 L68 94 L57 82 Z" />
                        </svg>
                    </div>
                    <h1 class="font-serif text-3xl sm:text-4xl font-bold text-cream">Votre Carte Fidélité</h1>
                </div>

                <!-- Onglets Nouveau Client / Déjà inscrit -->
                <div class="glass-cream rounded-3xl p-6 sm:p-7">
                    <div class="grid grid-cols-2 gap-2 p-1 bg-terracotta/10 rounded-2xl mb-6">
                        <button type="button" id="tab-register" onclick="toggleClientAuthMode('register')" class="py-2.5 rounded-xl text-sm font-bold bg-terracotta text-cream shadow transition-all">
                            Nouveau Client
                        </button>
                        <button type="button" id="tab-login" onclick="toggleClientAuthMode('login')" class="py-2.5 rounded-xl text-sm font-bold text-terracotta-deeper/70 hover:text-terracotta-deeper transition-all">
                            Déjà inscrit
                        </button>
                    </div>

                    <!-- Formulaire Inscription Client -->
                    <form id="form-client-register" onsubmit="handleClientRegister(event)" class="space-y-4">
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-terracotta-deeper/80 mb-1">Prénom</label>
                            <input type="text" id="reg-firstname" required placeholder="Ex: Camille" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-medium focus:outline-none focus:ring-2 focus:ring-terracotta">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-terracotta-deeper/80 mb-1">Nom</label>
                            <input type="text" id="reg-lastname" required placeholder="Ex: Laurent" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-medium focus:outline-none focus:ring-2 focus:ring-terracotta">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-terracotta-deeper/80 mb-1">Choisissez un code secret (4 chiffres)</label>
                            <input type="password" id="reg-pin" required maxlength="4" pattern="[0-9]{4}" inputmode="numeric" placeholder="••••" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-bold tracking-[0.5em] text-center text-lg focus:outline-none focus:ring-2 focus:ring-terracotta">
                            <p class="text-[11px] text-terracotta-deeper/65 mt-1">Ce code vous permet de retrouver votre carte à tout moment.</p>
                        </div>
                        <button type="submit" class="w-full py-3.5 rounded-2xl bg-terracotta hover:bg-terracotta-dark text-cream font-bold text-base btn-3d mt-2 flex items-center justify-center gap-2">
                            <span>Créer ma carte 3D</span>
                            <i data-lucide="arrow-right" class="w-4 h-4"></i>
                        </button>
                    </form>

                    <!-- Formulaire Connexion Client -->
                    <form id="form-client-login" onsubmit="handleClientLogin(event)" class="space-y-4 hidden">
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-terracotta-deeper/80 mb-1">Votre Prénom, Nom ou Code Membre</label>
                            <input type="text" id="login-identifier" required placeholder="Ex: Camille ou CAF-101" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-medium focus:outline-none focus:ring-2 focus:ring-terracotta">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase tracking-wider text-terracotta-deeper/80 mb-1">Votre code secret à 4 chiffres</label>
                            <input type="password" id="login-pin" required maxlength="4" pattern="[0-9]{4}" inputmode="numeric" placeholder="••••" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-bold tracking-[0.5em] text-center text-lg focus:outline-none focus:ring-2 focus:ring-terracotta">
                        </div>
                        <button type="submit" class="w-full py-3.5 rounded-2xl bg-terracotta hover:bg-terracotta-dark text-cream font-bold text-base btn-3d mt-2 flex items-center justify-center gap-2">
                            <i data-lucide="unlock" class="w-4 h-4"></i>
                            <span>Ouvrir mon espace</span>
                        </button>
                    </form>
                </div>
            </div>

            <!-- Vue Tableau de Bord Client -->
            <div id="client-dashboard-view" class="hidden space-y-6">
                <div class="flex flex-wrap items-center justify-between gap-4">
                    <div>
                        <p class="text-cream/75 text-xs uppercase tracking-widest font-semibold">Espace Membre Privilège</p>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cream">Bonjour, <span id="client-display-name">Camille</span></h2>
                    </div>
                    <button type="button" onclick="logoutClient()" class="px-4 py-2.5 rounded-xl bg-cream/15 hover:bg-cream/25 text-cream text-xs font-semibold flex items-center gap-2 border border-cream/25 transition">
                        <i data-lucide="log-out" class="w-4 h-4"></i>
                        <span>Changer de compte</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Carte de Fidélité 3D Interactive -->
                    <div class="lg:col-span-7 flex flex-col items-center">
                        <div class="card-3d-wrapper w-full max-w-lg">
                            <div id="interactive-loyalty-card" class="loyalty-card-3d rounded-3xl p-6 sm:p-8 border border-cream/30 select-none cursor-grab active:cursor-grabbing">
                                <svg viewBox="0 0 120 120" class="absolute -right-8 -bottom-10 w-56 h-56 text-cream/5 fill-current pointer-events-none">
                                    <path d="M92 36 C86 28, 77 24, 67 24 C49 24, 38 38, 38 57 C38 76, 49 89, 67 89 C78 89, 87 84, 93 76 L89 72 C84 79, 77 83, 68 83 C54 83, 46 72, 46 57 C46 41, 54 30, 68 30 C77 30, 83 34, 88 41 L92 36 Z" />
                                </svg>

                                <div class="flex items-start justify-between gap-4 card-layer-pop">
                                    <div class="flex items-center gap-3">
                                        <div class="w-12 h-12 rounded-2xl bg-cream/10 border border-cream/25 flex items-center justify-center backdrop-blur-sm">
                                            <svg viewBox="0 0 120 120" class="w-9 h-9 text-cream fill-current">
                                                <path d="M53 84 C43 86, 33 84, 28 79 C35 73, 45 73, 52 78 Z" />
                                                <path d="M47 64 L32 54 M32 54 C26 52, 23 48, 25 45 C28 43, 33 47, 34 52 M36 57 C29 59, 24 62, 25 65 C27 68, 34 65, 38 59 M39 59 C36 51, 35 45, 38 44 C41 44, 43 50, 41 58" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                                                <path d="M48 48 L33 34 M33 34 C27 31, 23 26, 25 23 C28 21, 33 26, 34 32 M38 39 C30 39, 23 39, 22 36 C22 33, 29 33, 37 36 M41 41 C37 33, 34 25, 37 23 C40 22, 43 29, 43 39" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                                                <path d="M54 36 L47 21 M47 21 C44 15, 44 10, 47 9 C50 9, 51 15, 49 21 M51 28 C53 20, 56 13, 59 14 C62 15, 59 23, 53 29" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                                                <path d="M92 36 C86 28, 77 24, 67 24 C49 24, 38 38, 38 57 C38 76, 49 89, 67 89 C78 89, 87 84, 93 76 L89 72 C84 79, 77 83, 68 83 C54 83, 46 72, 46 57 C46 41, 54 30, 68 30 C77 30, 83 34, 88 41 L92 36 Z" />
                                                <path d="M86 35 L93 33 L90 42 Z" />
                                                <path d="M53 83 L63 94 L68 94 L57 82 Z" />
                                            </svg>
                                        </div>
                                        <div>
                                            <span class="font-serif text-lg font-bold text-cream tracking-wide block leading-tight">Clove House</span>
                                            <span class="text-[11px] uppercase tracking-widest text-cream/75">Carte de Fidélité</span>
                                        </div>
                                    </div>
                                    <div class="text-right">
                                        <span class="text-[10px] uppercase tracking-widest text-cream/65 block">N° Membre</span>
                                        <span id="card-member-code" class="font-mono text-sm sm:text-base font-bold px-2.5 py-1 rounded-lg bg-cream/15 border border-cream/25 text-cream">CAF-101</span>
                                    </div>
                                </div>

                                <div class="my-7 card-layer-mid">
                                    <div class="flex items-center justify-between text-xs text-cream/85 mb-2.5 font-medium">
                                        <span>Progression vers votre boisson offerte</span>
                                        <span class="font-bold text-cream"><span id="card-points-count">0</span> / 10 boissons</span>
                                    </div>
                                    <div id="stamps-grid" class="grid grid-cols-5 gap-2.5 sm:gap-3"></div>
                                </div>

                                <div class="flex items-end justify-between gap-4 pt-3 border-t border-cream/15 card-layer-pop">
                                    <div>
                                        <span class="text-[10px] uppercase tracking-widest text-cream/65 block">Titulaire</span>
                                        <span id="card-holder-name" class="font-serif text-xl sm:text-2xl font-bold text-cream tracking-wide">Camille Laurent</span>
                                    </div>
                                    <div id="card-reward-badge" class="text-right">
                                        <span class="inline-flex items-center gap-1 px-3 py-1 rounded-full bg-cream text-terracotta-deeper text-xs font-bold shadow">
                                            <i data-lucide="gift" class="w-3.5 h-3.5"></i>
                                            <span id="card-free-drinks">0</span> offerte(s)
                                        </span>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <p class="text-xs text-cream/75 mt-3 flex items-center gap-1.5">
                            <i data-lucide="move-3d" class="w-4 h-4"></i>
                            <span>Inclinez la carte avec votre doigt ou la souris • Présentez votre nom au comptoir</span>
                        </p>
                    </div>

                    <!-- Statut & Historique -->
                    <div class="lg:col-span-5 space-y-4">
                        <div id="reward-alert-box" class="hidden glass-cream rounded-2xl p-4 border-2 border-cream-gold">
                            <div class="flex items-center gap-3">
                                <div class="w-11 h-11 rounded-2xl bg-terracotta text-cream flex items-center justify-center shrink-0">
                                    <i data-lucide="award" class="w-6 h-6"></i>
                                </div>
                                <div>
                                    <h4 class="font-serif text-lg font-bold text-terracotta-deeper">Félicitations ! Boisson Offerte</h4>
                                    <p class="text-xs text-terracotta-deeper/80">Vous avez cumulé 10 points. Demandez votre boisson gratuite au comptoir !</p>
                                </div>
                            </div>
                        </div>

                        <div class="glass-terracotta rounded-3xl p-5">
                            <h3 class="font-serif text-xl font-bold text-cream flex items-center gap-2 mb-3">
                                <i data-lucide="history" class="w-5 h-5 text-cream/80"></i>
                                <span>Historique de vos passages</span>
                            </h3>
                            <div id="client-history-list" class="space-y-2.5 max-h-64 overflow-y-auto pr-1">
                                <p class="text-xs text-cream/65 italic">Vos prochains cafés validés au comptoir apparaîtront ici automatiquement.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>

        <!-- =====================================================================
             SECTION 2 : AFFICHE QR CODE COMPTOIR
             ===================================================================== -->
        <section id="view-poster" class="hidden relative z-20 flex-1 max-w-4xl mx-auto w-full px-4 py-6 sm:py-8">
            <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
                <div>
                    <h2 class="font-serif text-3xl font-bold text-cream">Affiche & Image QR Code</h2>
                    <p class="text-cream/80 text-sm">Téléchargez l'image du QR code ou imprimez l'affiche complète pour votre comptoir.</p>
                </div>
                <div class="flex flex-wrap items-center gap-2.5">
                    <button type="button" onclick="downloadStandaloneQRCode()" class="px-5 py-3 rounded-2xl bg-terracotta-dark hover:bg-terracotta-deeper border border-cream/30 text-cream font-bold text-sm shadow-lg flex items-center gap-2 transition active:scale-95">
                        <i data-lucide="download" class="w-4 h-4"></i>
                        <span>Télécharger le QR Code (PNG)</span>
                    </button>
                    <button type="button" onclick="window.print()" class="px-5 py-3 rounded-2xl bg-cream text-terracotta-deeper font-bold text-sm btn-3d-cream flex items-center gap-2">
                        <i data-lucide="printer" class="w-4 h-4"></i>
                        <span>Imprimer l'affiche</span>
                    </button>
                </div>
            </div>

            <div id="printable-poster" class="max-w-lg mx-auto rounded-[2.5rem] bg-terracotta border-4 border-cream/30 p-8 sm:p-12 text-center shadow-2xl relative overflow-hidden">
                <div class="border border-cream/35 rounded-[2rem] p-6 sm:p-8 flex flex-col items-center relative z-10">
                    <div class="w-24 h-24 mb-4 flex items-center justify-center">
                        <svg viewBox="0 0 120 120" class="w-24 h-24 text-cream fill-current">
                            <path d="M53 84 C43 86, 33 84, 28 79 C35 73, 45 73, 52 78 Z" />
                            <path d="M47 64 L32 54 M32 54 C26 52, 23 48, 25 45 C28 43, 33 47, 34 52 M36 57 C29 59, 24 62, 25 65 C27 68, 34 65, 38 59 M39 59 C36 51, 35 45, 38 44 C41 44, 43 50, 41 58" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M48 48 L33 34 M33 34 C27 31, 23 26, 25 23 C28 21, 33 26, 34 32 M38 39 C30 39, 23 39, 22 36 C22 33, 29 33, 37 36 M41 41 C37 33, 34 25, 37 23 C40 22, 43 29, 43 39" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M54 36 L47 21 M47 21 C44 15, 44 10, 47 9 C50 9, 51 15, 49 21 M51 28 C53 20, 56 13, 59 14 C62 15, 59 23, 53 29" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" fill="none"/>
                            <path d="M92 36 C86 28, 77 24, 67 24 C49 24, 38 38, 38 57 C38 76, 49 89, 67 89 C78 89, 87 84, 93 76 L89 72 C84 79, 77 83, 68 83 C54 83, 46 72, 46 57 C46 41, 54 30, 68 30 C77 30, 83 34, 88 41 L92 36 Z" />
                            <path d="M86 35 L93 33 L90 42 Z" />
                            <path d="M53 83 L63 94 L68 94 L57 82 Z" />
                        </svg>
                    </div>

                    <span class="text-xs uppercase tracking-[0.22em] text-cream/85 font-semibold mb-1">Clove House</span>
                    <span class="font-serif italic text-base text-cream/80 mb-3">Every cup tells our story</span>
                    <h3 class="font-serif text-4xl sm:text-5xl font-bold text-cream leading-tight mb-3">
                        Scannez & Savourez.
                    </h3>
                    <p class="text-cream/90 text-sm sm:text-base font-medium max-w-xs mb-6 leading-relaxed">
                        Un café, un scan, votre fidélité récompensée.<br>
                        <span class="font-bold text-cream">La 10ᵉ boisson est offerte !</span>
                    </p>

                    <div class="bg-cream p-5 rounded-3xl shadow-2xl border-4 border-terracotta-dark/20 mb-5">
                        <div id="qrcode-container" class="flex items-center justify-center"></div>
                    </div>

                    <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-cream/15 border border-cream/25 text-cream text-xs font-bold uppercase tracking-widest">
                        <i data-lucide="smartphone" class="w-4 h-4"></i>
                        <span>Accès Espace Client Instantané</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================================
             SECTION 3 : ESPACE GÉRANT / ADMINISTRATEUR
             ===================================================================== -->
        <section id="view-admin" class="hidden relative z-20 flex-1 max-w-6xl mx-auto w-full px-4 py-6 sm:py-8">
            
            <!-- Écran Verrouillage PIN Gérant -->
            <div id="admin-lock-screen" class="max-w-md mx-auto">
                <div class="glass-cream rounded-3xl p-7 text-center">
                    <div class="w-16 h-16 rounded-2xl bg-terracotta text-cream mx-auto mb-4 flex items-center justify-center shadow-lg">
                        <i data-lucide="lock" class="w-8 h-8"></i>
                    </div>
                    <h2 class="font-serif text-3xl font-bold text-terracotta-deeper">Espace Gérant</h2>
                    <p class="text-sm text-terracotta-deeper/75 mt-1 mb-5">Entrez le code PIN administrateur pour gérer les cartes clients et les messages.</p>
                    
                    <form onsubmit="handleAdminUnlock(event)" class="space-y-4">
                        <input type="password" id="admin-pin-input" maxlength="6" inputmode="numeric" required placeholder="••••" class="w-full px-4 py-3.5 rounded-2xl bg-white border border-terracotta/25 text-center text-2xl font-bold tracking-[0.5em] text-terracotta-deeper focus:outline-none focus:ring-2 focus:ring-terracotta">
                        <p class="text-xs text-terracotta font-semibold bg-terracotta/10 py-1.5 px-3 rounded-xl inline-block">
                            Code PIN par défaut : <span id="hint-admin-pin" class="font-mono font-bold">1234</span>
                        </p>
                        <button type="submit" class="w-full py-3.5 rounded-2xl bg-terracotta hover:bg-terracotta-dark text-cream font-bold text-base btn-3d">
                            Accéder au tableau de bord
                        </button>
                    </form>
                </div>
            </div>

            <!-- Tableau de Bord Complet du Gérant -->
            <div id="admin-dashboard-view" class="hidden space-y-6">
                <div class="flex flex-wrap items-center justify-between gap-4">
                    <div>
                        <span class="text-xs uppercase tracking-widest text-cream/75 font-bold">Administration Comptoir — Clove House</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-cream">Gestion des Clients & Fidélité</h2>
                    </div>
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="openNewClientModal()" class="px-4 py-2.5 rounded-xl bg-cream text-terracotta-deeper font-bold text-xs sm:text-sm btn-3d-cream flex items-center gap-1.5">
                            <i data-lucide="user-plus" class="w-4 h-4"></i>
                            <span>Nouveau client au comptoir</span>
                        </button>
                        <button type="button" onclick="lockAdmin()" class="px-3.5 py-2.5 rounded-xl bg-cream/15 hover:bg-cream/25 text-cream text-xs font-semibold border border-cream/25 flex items-center gap-1.5">
                            <i data-lucide="lock" class="w-4 h-4"></i>
                            <span>Verrouiller</span>
                        </button>
                    </div>
                </div>

                <!-- Cartes KPIs -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4">
                    <div class="glass-terracotta rounded-2xl p-4">
                        <span class="text-xs text-cream/70 block">Clients inscrits</span>
                        <span id="stat-total-clients" class="font-serif text-3xl font-bold text-cream">0</span>
                    </div>
                    <div class="glass-terracotta rounded-2xl p-4">
                        <span class="text-xs text-cream/70 block">Boissons validées</span>
                        <span id="stat-total-drinks" class="font-serif text-3xl font-bold text-cream">0</span>
                    </div>
                    <div class="glass-terracotta rounded-2xl p-4">
                        <span class="text-xs text-cream/70 block">Boissons offertes</span>
                        <span id="stat-free-drinks" class="font-serif text-3xl font-bold text-cream">0</span>
                    </div>
                    <div class="glass-terracotta rounded-2xl p-4">
                        <span class="text-xs text-cream/70 block">Code PIN Gérant</span>
                        <button type="button" onclick="promptChangeAdminPin()" class="mt-1 text-xs font-bold underline text-cream hover:text-cream-gold flex items-center gap-1">
                            <i data-lucide="key" class="w-3.5 h-3.5"></i> Modifier le PIN
                        </button>
                    </div>
                </div>

                <!-- Liste Clients + Messages & Notifications -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-7 glass-cream rounded-3xl p-5 sm:p-6">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                            <h3 class="font-serif text-2xl font-bold text-terracotta-deeper">Cartes Clients (<span id="admin-clients-count">0</span>)</h3>
                            <div class="relative flex-1 sm:max-w-xs">
                                <i data-lucide="search" class="w-4 h-4 text-terracotta/60 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                                <input type="text" id="admin-search-input" oninput="renderAdminClients()" placeholder="Rechercher nom, prénom, code..." class="w-full pl-9 pr-4 py-2 rounded-xl bg-white border border-terracotta/20 text-sm text-terracotta-deeper focus:outline-none focus:ring-2 focus:ring-terracotta">
                            </div>
                        </div>

                        <div id="admin-clients-list" class="space-y-3 max-h-[520px] overflow-y-auto pr-1"></div>
                    </div>

                    <div class="lg:col-span-5 space-y-5">
                        <!-- Message du jour -->
                        <div class="glass-terracotta rounded-3xl p-5 sm:p-6">
                            <h3 class="font-serif text-2xl font-bold text-cream flex items-center gap-2 mb-3">
                                <i data-lucide="sparkles" class="w-5 h-5"></i>
                                <span>Message du Jour</span>
                            </h3>
                            <p class="text-xs text-cream/75 mb-3">Ce message s'affiche immédiatement en haut de l'écran de tous vos clients.</p>
                            <form onsubmit="handleUpdateDailyMessage(event)" class="space-y-3">
                                <textarea id="admin-daily-msg-input" rows="3" required placeholder="Bienvenue au Clove House" class="w-full p-3.5 rounded-2xl bg-cream text-terracotta-deeper text-sm font-medium focus:outline-none focus:ring-2 focus:ring-cream-gold"></textarea>
                                <button type="submit" class="w-full py-3 rounded-xl bg-cream text-terracotta-deeper font-bold text-sm btn-3d-cream flex items-center justify-center gap-2">
                                    <i data-lucide="send" class="w-4 h-4"></i>
                                    <span>Mettre à jour en direct</span>
                                </button>
                            </form>
                        </div>

                        <!-- Notifications -->
                        <div class="glass-terracotta rounded-3xl p-5 sm:p-6">
                            <h3 class="font-serif text-2xl font-bold text-cream flex items-center gap-2 mb-3">
                                <i data-lucide="bell-plus" class="w-5 h-5"></i>
                                <span>Envoyer une Notification</span>
                            </h3>
                            <form onsubmit="handleAddNotification(event)" class="space-y-3 mb-4">
                                <input type="text" id="admin-notif-title" required placeholder="Titre (ex: Nouvel arrivage café)" class="w-full px-3.5 py-2.5 rounded-xl bg-cream text-terracotta-deeper text-sm font-semibold focus:outline-none">
                                <input type="text" id="admin-notif-body" required placeholder="Détail de l'annonce..." class="w-full px-3.5 py-2.5 rounded-xl bg-cream text-terracotta-deeper text-sm focus:outline-none">
                                <button type="submit" class="w-full py-2.5 rounded-xl bg-terracotta-dark hover:bg-terracotta-deeper border border-cream/30 text-cream font-bold text-sm transition flex items-center justify-center gap-2">
                                    <i data-lucide="plus-circle" class="w-4 h-4"></i>
                                    <span>Publier l'annonce</span>
                                </button>
                            </form>

                            <div class="border-t border-cream/15 pt-3">
                                <span class="text-xs font-bold uppercase tracking-wider text-cream/70 block mb-2">Annonces actives</span>
                                <div id="admin-notifications-list" class="space-y-2 max-h-40 overflow-y-auto"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </div>

    <!-- Modal Création Manuelle Client -->
    <div id="modal-new-client" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-cream rounded-3xl p-6 max-w-md w-full shadow-2xl">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-serif text-2xl font-bold text-terracotta-deeper">Inscrire un client</h3>
                <button type="button" onclick="closeNewClientModal()" class="p-1.5 rounded-lg hover:bg-terracotta/10 text-terracotta-deeper">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form onsubmit="handleAdminCreateClient(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase text-terracotta-deeper/80 mb-1">Prénom</label>
                    <input type="text" id="admin-new-firstname" required placeholder="Ex: Sophie" class="w-full px-4 py-2.5 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase text-terracotta-deeper/80 mb-1">Nom</label>
                    <input type="text" id="admin-new-lastname" required placeholder="Ex: Martin" class="w-full px-4 py-2.5 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase text-terracotta-deeper/80 mb-1">Code secret client (4 chiffres)</label>
                    <input type="text" id="admin-new-pin" required maxlength="4" pattern="[0-9]{4}" value="0000" class="w-full px-4 py-2.5 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-mono font-bold">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase text-terracotta-deeper/80 mb-1">Points initiaux</label>
                    <input type="number" id="admin-new-points" min="0" max="10" value="1" class="w-full px-4 py-2.5 rounded-xl bg-white border border-terracotta/20 text-terracotta-deeper font-bold">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-terracotta text-cream font-bold btn-3d">
                    Créer la carte fidélité
                </button>
            </form>
        </div>
    </div>

    <!-- Modal Modification PIN Gérant -->
    <div id="modal-change-pin" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-cream rounded-3xl p-6 max-w-sm w-full shadow-2xl">
            <h3 class="font-serif text-2xl font-bold text-terracotta-deeper mb-2">Nouveau Code PIN Gérant</h3>
            <p class="text-xs text-terracotta-deeper/75 mb-4">Choisissez un code à 4 chiffres pour sécuriser votre espace.</p>
            <form onsubmit="handleSaveNewAdminPin(event)" class="space-y-4">
                <input type="text" id="new-admin-pin-val" required maxlength="4" pattern="[0-9]{4}" inputmode="numeric" placeholder="Ex: 5678" class="w-full px-4 py-3 rounded-xl bg-white border border-terracotta/25 text-center text-xl font-bold tracking-widest text-terracotta-deeper">
                <div class="flex gap-2">
                    <button type="button" onclick="closeChangePinModal()" class="flex-1 py-2.5 rounded-xl bg-terracotta/10 text-terracotta-deeper font-semibold text-sm">Annuler</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-terracotta text-cream font-bold text-sm">Enregistrer</button>
                </div>
            </form>
        </div>
    </div>

    <!-- =========================================================================
         SCRIPT SYNCHRONE PRINCIPAL : NAVIGATION, ÉTAT, PERSISTANCE & UI
         ========================================================================= -->
    <script>
        const STORAGE_KEY = 'clove_house_loyalty_state_v1';

        const defaultState = {
            clients: [
                {
                    id: 'demo-1',
                    firstName: 'Camille',
                    lastName: 'Laurent',
                    pin: '1234',
                    memberCode: 'CAF-101',
                    points: 4,
                    freeDrinks: 0,
                    totalDrinks: 4,
                    history: [
                        { label: 'Cappuccino Crème', date: 'Aujourd’hui, 10:15', delta: '+1 pt' },
                        { label: 'Latte Vanille', date: 'Hier, 16:40', delta: '+1 pt' }
                    ],
                    updatedAt: Date.now()
                }
            ],
            settings: {
                dailyMessage: "Bienvenue au Clove House",
                adminPin: "1234"
            },
            notifications: [
                {
                    id: 'welcome-notif',
                    title: "Bienvenue chez Clove House",
                    body: "Cumulez 1 point à chaque boisson commandée au comptoir.",
                    date: new Date().toLocaleDateString('fr-FR')
                }
            ],
            activeClientId: null,
            isAdminUnlocked: false
        };

        // Charger l'état sauvegardé localement pour persistance & synchro multi-onglets
        function loadSavedState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    return {
                        ...defaultState,
                        ...parsed,
                        settings: { ...defaultState.settings, ...(parsed.settings || {}) }
                    };
                }
            } catch (e) {}
            return JSON.parse(JSON.stringify(defaultState));
        }

        window.appState = loadSavedState();
        let lastKnownPoints = null;

        function persistLocalState() {
            try {
                const toSave = {
                    clients: window.appState.clients,
                    settings: window.appState.settings,
                    notifications: window.appState.notifications
                };
                localStorage.setItem(STORAGE_KEY, JSON.stringify(toSave));
            } catch (e) {}
        }

        // Écouter les modifications effectuées depuis un autre onglet navigateur en temps réel
        window.addEventListener('storage', (e) => {
            if (e.key === STORAGE_KEY && e.newValue) {
                try {
                    const updated = JSON.parse(e.newValue);
                    window.appState.clients = updated.clients || window.appState.clients;
                    window.appState.settings = { ...window.appState.settings, ...(updated.settings || {}) };
                    window.appState.notifications = updated.notifications || window.appState.notifications;
                    window.onDataUpdated();
                } catch (err) {}
            }
        });

        // Opérations de données unifiées (Firebase si dispo + LocalStorage immédiat)
        window.dbOps = {
            async saveClient(clientData) {
                const idx = window.appState.clients.findIndex(c => c.id === clientData.id);
                if (idx >= 0) window.appState.clients[idx] = clientData;
                else window.appState.clients.unshift(clientData);
                persistLocalState();
                window.onDataUpdated();

                if (window.firebaseSaveClient) {
                    try { await window.firebaseSaveClient(clientData); } catch (e) {}
                }
            },
            async updateSettings(newSettings) {
                window.appState.settings = { ...window.appState.settings, ...newSettings };
                persistLocalState();
                window.onDataUpdated();

                if (window.firebaseUpdateSettings) {
                    try { await window.firebaseUpdateSettings(newSettings); } catch (e) {}
                }
            },
            async addNotification(notif) {
                const item = { id: 'n-' + Date.now(), ...notif };
                window.appState.notifications.unshift(item);
                persistLocalState();
                window.onDataUpdated();

                if (window.firebaseAddNotification) {
                    try { await window.firebaseAddNotification(item); } catch (e) {}
                }
            },
            async deleteNotification(notifId) {
                window.appState.notifications = window.appState.notifications.filter(n => n.id !== notifId);
                persistLocalState();
                window.onDataUpdated();

                if (window.firebaseDeleteNotification) {
                    try { await window.firebaseDeleteNotification(notifId); } catch (e) {}
                }
            }
        };

        // =====================================================================
        // NAVIGATION ENTRE LES ONGLETS (Espace Client / Affiche QR / Gérant)
        // =====================================================================
        function switchTab(tabName) {
            const views = {
                client: document.getElementById('view-client'),
                poster: document.getElementById('view-poster'),
                admin: document.getElementById('view-admin')
            };

            const navBtns = {
                client: document.getElementById('nav-client'),
                poster: document.getElementById('nav-poster'),
                admin: document.getElementById('nav-admin')
            };

            Object.keys(views).forEach(key => {
                if (!views[key]) return;
                if (key === tabName) {
                    views[key].classList.remove('hidden');
                } else {
                    views[key].classList.add('hidden');
                }
            });

            Object.keys(navBtns).forEach(key => {
                const btn = navBtns[key];
                if (!btn) return;
                if (key === tabName) {
                    btn.className = "px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-1.5 bg-cream text-terracotta-deeper shadow-md";
                } else {
                    btn.className = "px-3 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all flex items-center gap-1.5 text-cream/90 hover:bg-cream/15 border border-cream/25";
                }
            });

            if (tabName === 'poster') {
                generateCounterQRCode();
            }

            if (tabName === 'admin') {
                if (window.appState.isAdminUnlocked) {
                    document.getElementById('admin-lock-screen').classList.add('hidden');
                    document.getElementById('admin-dashboard-view').classList.remove('hidden');
                    renderAdminClients();
                    renderAdminNotifications();
                } else {
                    document.getElementById('admin-lock-screen').classList.remove('hidden');
                    document.getElementById('admin-dashboard-view').classList.add('hidden');
                }
            }

            safeRefreshIcons();
        }

        function toggleClientAuthMode(mode) {
            const regForm = document.getElementById('form-client-register');
            const logForm = document.getElementById('form-client-login');
            const tabReg = document.getElementById('tab-register');
            const tabLog = document.getElementById('tab-login');

            if (mode === 'register') {
                regForm.classList.remove('hidden');
                logForm.classList.add('hidden');
                tabReg.className = "py-2.5 rounded-xl text-sm font-bold bg-terracotta text-cream shadow transition-all";
                tabLog.className = "py-2.5 rounded-xl text-sm font-bold text-terracotta-deeper/70 hover:text-terracotta-deeper transition-all";
            } else {
                regForm.classList.add('hidden');
                logForm.classList.remove('hidden');
                tabLog.className = "py-2.5 rounded-xl text-sm font-bold bg-terracotta text-cream shadow transition-all";
                tabReg.className = "py-2.5 rounded-xl text-sm font-bold text-terracotta-deeper/70 hover:text-terracotta-deeper transition-all";
            }
        }

        function toggleNotificationsDrawer() {
            const drawer = document.getElementById('notifications-drawer');
            if (!drawer) return;
            drawer.classList.toggle('hidden');
            renderNotifications();
        }

        function renderNotifications() {
            const list = document.getElementById('notifications-list');
            if (!list) return;
            const notifs = window.appState.notifications || [];
            if (notifs.length === 0) {
                list.innerHTML = `<p class="text-xs text-terracotta-deeper/65 italic">Aucune annonce pour le moment.</p>`;
                return;
            }
            list.innerHTML = notifs.map(n => `
                <div class="p-3 rounded-xl bg-white border border-terracotta/15 flex items-start justify-between gap-2">
                    <div>
                        <p class="text-xs sm:text-sm font-bold text-terracotta-deeper">${escapeHtml(n.title)}</p>
                        <p class="text-xs text-terracotta-deeper/80 mt-0.5">${escapeHtml(n.body)}</p>
                    </div>
                    <span class="text-[10px] font-semibold text-terracotta/70 shrink-0">${escapeHtml(n.date || '')}</span>
                </div>
            `).join('');
        }

        function showToast(title, message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;

            const toast = document.createElement('div');
            const borderClass = type === 'error' ? 'border-red-400' : 'border-cream-gold';
            toast.className = `pointer-events-auto glass-cream rounded-2xl p-4 shadow-2xl border-l-4 ${borderClass} transition-all duration-300 transform translate-y-0 opacity-100`;
            toast.innerHTML = `
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <p class="font-serif text-base font-bold text-terracotta-deeper">${escapeHtml(title)}</p>
                        <p class="text-xs text-terracotta-deeper/80 mt-0.5">${escapeHtml(message)}</p>
                    </div>
                    <button type="button" onclick="this.parentElement.parentElement.remove()" class="text-terracotta-deeper/50 hover:text-terracotta-deeper text-xs font-bold px-1">✕</button>
                </div>
            `;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 300);
            }, 3800);
        }

        function safeRefreshIcons() {
            try {
                if (typeof lucide !== 'undefined' && lucide.createIcons) {
                    lucide.createIcons();
                }
            } catch (e) {}
        }

        // =====================================================================
        // ESPACE CLIENT : INSCRIPTION, CONNEXION & CARTE FIDÉLITÉ 3D
        // =====================================================================
        async function handleClientRegister(e) {
            e.preventDefault();
            const firstName = document.getElementById('reg-firstname').value.trim();
            const lastName = document.getElementById('reg-lastname').value.trim();
            const pin = document.getElementById('reg-pin').value.trim();

            if (!firstName || !lastName || pin.length !== 4) {
                showToast("Information manquante", "Veuillez remplir votre prénom, nom et un code à 4 chiffres.", "error");
                return;
            }

            const randomNum = Math.floor(100 + Math.random() * 900);
            const memberCode = `CAF-${randomNum}`;
            const clientId = 'client-' + Date.now();

            const newClient = {
                id: clientId,
                firstName,
                lastName,
                pin,
                memberCode,
                points: 0,
                freeDrinks: 0,
                totalDrinks: 0,
                history: [
                    {
                        label: "Création de la carte fidélité",
                        date: new Date().toLocaleDateString('fr-FR', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }),
                        delta: "Bienvenue"
                    }
                ],
                updatedAt: Date.now()
            };

            await window.dbOps.saveClient(newClient);
            openClientDashboard(newClient);
            showToast("Bienvenue au Clove House !", `Votre carte ${memberCode} est prête.`, "success");
        }

        function handleClientLogin(e) {
            e.preventDefault();
            const identifier = document.getElementById('login-identifier').value.trim().toLowerCase();
            const pin = document.getElementById('login-pin').value.trim();

            const matched = window.appState.clients.find(c => {
                const fullName = `${c.firstName} ${c.lastName}`.toLowerCase();
                const reverseName = `${c.lastName} ${c.firstName}`.toLowerCase();
                const matchName = c.firstName.toLowerCase() === identifier || 
                                  c.lastName.toLowerCase() === identifier || 
                                  fullName === identifier || 
                                  reverseName === identifier ||
                                  c.memberCode.toLowerCase() === identifier;
                return matchName && c.pin === pin;
            });

            if (!matched) {
                showToast("Compte introuvable", "Vérifiez votre prénom/code membre et votre code PIN à 4 chiffres.", "error");
                return;
            }

            openClientDashboard(matched);
            showToast(`Ravi de vous revoir, ${matched.firstName} !`, "Votre carte de fidélité est synchronisée.", "success");
        }

        function openClientDashboard(client) {
            window.appState.activeClientId = client.id;
            lastKnownPoints = client.points;
            document.getElementById('client-auth-view').classList.add('hidden');
            document.getElementById('client-dashboard-view').classList.remove('hidden');
            renderActiveClientCard(client);
            initCard3DTilt();
        }

        function logoutClient() {
            window.appState.activeClientId = null;
            lastKnownPoints = null;
            document.getElementById('client-dashboard-view').classList.add('hidden');
            document.getElementById('client-auth-view').classList.remove('hidden');
        }

        function renderActiveClientCard(client) {
            document.getElementById('client-display-name').textContent = client.firstName;
            document.getElementById('card-holder-name').textContent = `${client.firstName} ${client.lastName}`;
            document.getElementById('card-member-code').textContent = client.memberCode;
            document.getElementById('card-points-count').textContent = client.points;
            document.getElementById('card-free-drinks').textContent = client.freeDrinks || 0;

            if (lastKnownPoints !== null && client.points > lastKnownPoints) {
                showToast("Nouveau point validé !", "Le barista vient d'ajouter +1 boisson sur votre carte.", "success");
            }
            lastKnownPoints = client.points;

            const rewardBox = document.getElementById('reward-alert-box');
            if ((client.freeDrinks || 0) > 0 || client.points >= 10) {
                rewardBox.classList.remove('hidden');
            } else {
                rewardBox.classList.add('hidden');
            }

            const grid = document.getElementById('stamps-grid');
            let stampsHtml = '';
            for (let i = 1; i <= 10; i++) {
                const isStamped = i <= client.points;
                const isTenth = i === 10;
                if (isStamped) {
                    stampsHtml += `
                        <div class="aspect-square rounded-2xl bg-cream text-terracotta-deeper flex flex-col items-center justify-center shadow-md stamp-animated border border-cream">
                            <i data-lucide="${isTenth ? 'gift' : 'coffee'}" class="w-5 h-5 sm:w-6 sm:h-6 stroke-[2.2]"></i>
                            <span class="text-[9px] font-extrabold mt-0.5">${isTenth ? 'OFFERT' : i}</span>
                        </div>
                    `;
                } else {
                    stampsHtml += `
                        <div class="aspect-square rounded-2xl bg-terracotta-deeper/40 border border-dashed border-cream/35 text-cream/50 flex flex-col items-center justify-center">
                            <span class="text-xs font-serif font-bold">${isTenth ? '🎁' : i}</span>
                        </div>
                    `;
                }
            }
            grid.innerHTML = stampsHtml;

            const historyList = document.getElementById('client-history-list');
            const history = client.history || [];
            if (history.length === 0) {
                historyList.innerHTML = `<p class="text-xs text-cream/65 italic">Aucun passage enregistré pour le moment.</p>`;
            } else {
                historyList.innerHTML = history.map(item => `
                    <div class="flex items-center justify-between p-2.5 rounded-xl bg-cream/10 border border-cream/10">
                        <div>
                            <p class="text-xs sm:text-sm font-semibold text-cream">${escapeHtml(item.label)}</p>
                            <span class="text-[11px] text-cream/65">${escapeHtml(item.date)}</span>
                        </div>
                        <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-cream text-terracotta-deeper">${escapeHtml(item.delta)}</span>
                    </div>
                `).join('');
            }

            safeRefreshIcons();
        }

        function initCard3DTilt() {
            const card = document.getElementById('interactive-loyalty-card');
            if (!card || card.dataset.tiltInitialized) return;
            card.dataset.tiltInitialized = "true";

            const handleMove = (clientX, clientY) => {
                const rect = card.getBoundingClientRect();
                const x = clientX - rect.left;
                const y = clientY - rect.top;
                const centerX = rect.width / 2;
                const centerY = rect.height / 2;

                const rotateX = ((y - centerY) / centerY) * -12;
                const rotateY = ((x - centerX) / centerX) * 12;

                card.style.setProperty('--mouse-x', `${(x / rect.width) * 100}%`);
                card.style.setProperty('--mouse-y', `${(y / rect.height) * 100}%`);
                card.style.transform = `rotateX(${rotateX.toFixed(2)}deg) rotateY(${rotateY.toFixed(2)}deg) scale3d(1.02, 1.02, 1.02)`;
            };

            const resetTilt = () => {
                card.style.transform = `rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)`;
            };

            card.addEventListener('mousemove', (e) => handleMove(e.clientX, e.clientY));
            card.addEventListener('mouseleave', resetTilt);
            card.addEventListener('touchmove', (e) => {
                if (e.touches.length > 0) {
                    handleMove(e.touches[0].clientX, e.touches[0].clientY);
                }
            }, { passive: true });
            card.addEventListener('touchend', resetTilt);
        }

        // =====================================================================
        // GÉNÉRATEUR QR CODE COMPTOIR + FALLBACK CANVAS + EXPORT PNG
        // =====================================================================
        function drawFallbackQRMatrix(canvas, text) {
            const ctx = canvas.getContext('2d');
            const size = 210;
            canvas.width = size;
            canvas.height = size;
            ctx.fillStyle = '#F4ECE4';
            ctx.fillRect(0, 0, size, size);

            const cells = 21;
            const cellSize = size / cells;
            ctx.fillStyle = '#5E2611';

            let seed = 0;
            for (let i = 0; i < text.length; i++) {
                seed = (seed * 31 + text.charCodeAt(i)) % 100000;
            }

            const drawFinder = (ox, oy) => {
                ctx.fillRect(ox * cellSize, oy * cellSize, 7 * cellSize, 7 * cellSize);
                ctx.fillStyle = '#F4ECE4';
                ctx.fillRect((ox + 1) * cellSize, (oy + 1) * cellSize, 5 * cellSize, 5 * cellSize);
                ctx.fillStyle = '#5E2611';
                ctx.fillRect((ox + 2) * cellSize, (oy + 2) * cellSize, 3 * cellSize, 3 * cellSize);
            };

            drawFinder(0, 0);
            drawFinder(cells - 7, 0);
            drawFinder(0, cells - 7);

            for (let r = 0; r < cells; r++) {
                for (let c = 0; c < cells; c++) {
                    const inTopLeft = r < 8 && c < 8;
                    const inTopRight = r < 8 && c >= cells - 8;
                    const inBotLeft = r >= cells - 8 && c < 8;
                    if (inTopLeft || inTopRight || inBotLeft) continue;

                    seed = (seed * 1664525 + 1013904223) % 4294967296;
                    if ((seed % 100) < 48) {
                        ctx.fillRect(c * cellSize, r * cellSize, cellSize - 0.5, cellSize - 0.5);
                    }
                }
            }
        }

        function generateCounterQRCode() {
            const container = document.getElementById('qrcode-container');
            if (!container) return;
            container.innerHTML = '';

            const targetUrl = window.location.href.split('#')[0];

            try {
                if (typeof QRCode !== 'undefined') {
                    new QRCode(container, {
                        text: targetUrl,
                        width: 210,
                        height: 210,
                        colorDark: "#5E2611",
                        colorLight: "#F4ECE4",
                        correctLevel: QRCode.CorrectLevel.H
                    });
                    return;
                }
            } catch (err) {}

            // Fallback autonome si le CDN QRCode est indisponible
            const fallbackCanvas = document.createElement('canvas');
            drawFallbackQRMatrix(fallbackCanvas, targetUrl);
            container.appendChild(fallbackCanvas);
        }

        function downloadStandaloneQRCode() {
            const qrContainer = document.getElementById('qrcode-container');
            if (!qrContainer) return;

            if (!qrContainer.querySelector('canvas') && !qrContainer.querySelector('img')) {
                generateCounterQRCode();
            }

            const sourceCanvas = qrContainer.querySelector('canvas');
            const sourceImg = qrContainer.querySelector('img');

            const exportCanvas = document.createElement('canvas');
            exportCanvas.width = 800;
            exportCanvas.height = 960;
            const ctx = exportCanvas.getContext('2d');

            ctx.fillStyle = '#9C4221';
            ctx.fillRect(0, 0, exportCanvas.width, exportCanvas.height);

            ctx.strokeStyle = 'rgba(244, 236, 228, 0.45)';
            ctx.lineWidth = 4;
            ctx.beginPath();
            if (ctx.roundRect) {
                ctx.roundRect(36, 36, 728, 888, 42);
            } else {
                ctx.rect(36, 36, 728, 888);
            }
            ctx.stroke();

            ctx.fillStyle = '#F4ECE4';
            ctx.font = 'bold 30px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText('CLOVE HOUSE', 400, 95);

            ctx.font = 'italic 600 30px Georgia, serif';
            ctx.fillText('Every cup tells our story', 400, 138);

            ctx.font = 'bold 48px Georgia, serif';
            ctx.fillText('Scannez & Savourez.', 400, 198);

            ctx.fillStyle = '#F4ECE4';
            ctx.beginPath();
            if (ctx.roundRect) {
                ctx.roundRect(150, 240, 500, 500, 36);
            } else {
                ctx.rect(150, 240, 500, 500);
            }
            ctx.fill();

            const drawQRAndDownload = (drawable) => {
                ctx.drawImage(drawable, 195, 285, 410, 410);

                ctx.fillStyle = '#F4ECE4';
                ctx.font = 'bold 24px sans-serif';
                ctx.fillText('CLOVE HOUSE', 400, 815);

                ctx.fillStyle = 'rgba(244, 236, 228, 0.85)';
                ctx.font = 'bold 20px sans-serif';
                ctx.fillText('LA 10ÈME BOISSON EST OFFERTE', 400, 865);

                const link = document.createElement('a');
                link.download = 'QR-Code-Fidelite-CloveHouse.png';
                link.href = exportCanvas.toDataURL('image/png');
                link.click();
                showToast('QR Code téléchargé !', 'L’image haute résolution est enregistrée sur votre appareil.', 'success');
            };

            if (sourceCanvas) {
                drawQRAndDownload(sourceCanvas);
            } else if (sourceImg) {
                if (sourceImg.complete) {
                    drawQRAndDownload(sourceImg);
                } else {
                    sourceImg.onload = () => drawQRAndDownload(sourceImg);
                }
            } else {
                const tempCanvas = document.createElement('canvas');
                drawFallbackQRMatrix(tempCanvas, window.location.href.split('#')[0]);
                drawQRAndDownload(tempCanvas);
            }
        }

        // =====================================================================
        // ESPACE GÉRANT / ADMINISTRATEUR
        // =====================================================================
        function handleAdminUnlock(e) {
            e.preventDefault();
            const enteredPin = document.getElementById('admin-pin-input').value.trim();
            if (enteredPin === window.appState.settings.adminPin) {
                window.appState.isAdminUnlocked = true;
                document.getElementById('admin-lock-screen').classList.add('hidden');
                document.getElementById('admin-dashboard-view').classList.remove('hidden');
                document.getElementById('admin-pin-input').value = '';
                renderAdminClients();
                renderAdminNotifications();
                showToast("Accès Gérant activé", "Vous pouvez valider les points fidélité en direct.", "success");
            } else {
                showToast("Code PIN incorrect", "Veuillez vérifier votre code administrateur.", "error");
            }
        }

        function lockAdmin() {
            window.appState.isAdminUnlocked = false;
            document.getElementById('admin-dashboard-view').classList.add('hidden');
            document.getElementById('admin-lock-screen').classList.remove('hidden');
        }

        function renderAdminClients() {
            const listContainer = document.getElementById('admin-clients-list');
            if (!listContainer) return;

            const query = (document.getElementById('admin-search-input')?.value || '').toLowerCase().trim();
            const clients = window.appState.clients;

            const statClients = document.getElementById('stat-total-clients');
            const statDrinks = document.getElementById('stat-total-drinks');
            const statFree = document.getElementById('stat-free-drinks');

            if (statClients) statClients.textContent = clients.length;
            if (statDrinks) statDrinks.textContent = clients.reduce((sum, c) => sum + (c.totalDrinks || c.points || 0), 0);
            if (statFree) statFree.textContent = clients.reduce((sum, c) => sum + (c.freeDrinks || 0), 0);

            const filtered = clients.filter(c => {
                const str = `${c.firstName} ${c.lastName} ${c.memberCode}`.toLowerCase();
                return str.includes(query);
            });

            const countEl = document.getElementById('admin-clients-count');
            if (countEl) countEl.textContent = filtered.length;

            if (filtered.length === 0) {
                listContainer.innerHTML = `
                    <div class="text-center py-8 text-terracotta-deeper/65 text-sm">
                        Aucun client trouvé. Invitez vos clients à scanner le QR code du comptoir !
                    </div>
                `;
                return;
            }

            listContainer.innerHTML = filtered.map(client => {
                const hasFreeDrink = (client.freeDrinks || 0) > 0;
                return `
                    <div class="p-4 rounded-2xl bg-white border border-terracotta/15 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-serif text-xl font-bold text-terracotta-deeper">${escapeHtml(client.firstName)} ${escapeHtml(client.lastName)}</span>
                                <span class="text-[11px] font-mono font-bold px-2 py-0.5 rounded bg-terracotta/10 text-terracotta">${escapeHtml(client.memberCode)}</span>
                            </div>
                            <div class="flex flex-wrap items-center gap-3 mt-1 text-xs text-terracotta-deeper/75">
                                <span class="font-bold text-terracotta">${client.points} / 10 points</span>
                                <span>•</span>
                                <span>Code secret : <strong class="font-mono">${escapeHtml(client.pin)}</strong></span>
                                ${hasFreeDrink ? `<span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 font-bold">🎁 ${client.freeDrinks} boisson(s) offerte(s)</span>` : ''}
                            </div>
                        </div>

                        <div class="flex items-center gap-2 self-end sm:self-center">
                            <button type="button" onclick="adminAdjustPoints('${client.id}', -1)" title="Retirer 1 point" class="p-2.5 rounded-xl bg-terracotta/10 hover:bg-terracotta/20 text-terracotta-deeper font-bold text-xs transition">
                                -1
                            </button>
                            <button type="button" onclick="adminAdjustPoints('${client.id}', 1)" class="px-3.5 py-2.5 rounded-xl bg-terracotta hover:bg-terracotta-dark text-cream font-bold text-xs shadow flex items-center gap-1.5 transition active:scale-95">
                                <i data-lucide="coffee" class="w-3.5 h-3.5"></i>
                                <span>+1 Boisson</span>
                            </button>
                            ${hasFreeDrink ? `
                                <button type="button" onclick="adminRedeemFreeDrink('${client.id}')" class="px-3 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs shadow flex items-center gap-1 transition" title="Valider la remise de la boisson offerte">
                                    <i data-lucide="gift" class="w-3.5 h-3.5"></i>
                                    <span>Offrir</span>
                                </button>
                            ` : ''}
                        </div>
                    </div>
                `;
            }).join('');

            safeRefreshIcons();
        }

        async function adminAdjustPoints(clientId, delta) {
            const client = window.appState.clients.find(c => c.id === clientId);
            if (!client) return;

            let newPoints = (client.points || 0) + delta;
            let newFreeDrinks = client.freeDrinks || 0;
            let newTotalDrinks = (client.totalDrinks || 0) + (delta > 0 ? 1 : 0);

            if (newPoints < 0) newPoints = 0;

            let historyLabel = delta > 0 ? "Boisson validée au comptoir" : "Correction de point";
            let historyDelta = delta > 0 ? "+1 pt" : "-1 pt";

            if (newPoints >= 10) {
                newPoints = 0;
                newFreeDrinks += 1;
                historyLabel = "Carte complète (10/10) — 1 Boisson Offerte gagnée !";
                historyDelta = "🎁 +1 Offerte";
                showToast("Carte complète !", `${client.firstName} ${client.lastName} a gagné une boisson offerte !`, "success");
            } else if (delta > 0) {
                showToast("Point ajouté", `+1 point pour ${client.firstName} (${newPoints}/10).`, "success");
            }

            const updatedHistory = [
                {
                    label: historyLabel,
                    date: new Date().toLocaleDateString('fr-FR', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }),
                    delta: historyDelta
                },
                ...(client.history || [])
            ].slice(0, 20);

            await window.dbOps.saveClient({
                ...client,
                points: newPoints,
                freeDrinks: newFreeDrinks,
                totalDrinks: newTotalDrinks,
                history: updatedHistory,
                updatedAt: Date.now()
            });
        }

        async function adminRedeemFreeDrink(clientId) {
            const client = window.appState.clients.find(c => c.id === clientId);
            if (!client || (client.freeDrinks || 0) <= 0) return;

            const updatedHistory = [
                {
                    label: "Boisson offerte dégustée au comptoir",
                    date: new Date().toLocaleDateString('fr-FR', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }),
                    delta: "Utilisée"
                },
                ...(client.history || [])
            ].slice(0, 20);

            await window.dbOps.saveClient({
                ...client,
                freeDrinks: client.freeDrinks - 1,
                history: updatedHistory,
                updatedAt: Date.now()
            });

            showToast("Boisson offerte validée", `Récompense déduite pour ${client.firstName}.`, "success");
        }

        function openNewClientModal() {
            document.getElementById('modal-new-client').classList.remove('hidden');
        }
        function closeNewClientModal() {
            document.getElementById('modal-new-client').classList.add('hidden');
        }

        async function handleAdminCreateClient(e) {
            e.preventDefault();
            const firstName = document.getElementById('admin-new-firstname').value.trim();
            const lastName = document.getElementById('admin-new-lastname').value.trim();
            const pin = document.getElementById('admin-new-pin').value.trim();
            const points = parseInt(document.getElementById('admin-new-points').value, 10) || 0;

            const memberCode = `CAF-${Math.floor(100 + Math.random() * 900)}`;
            const clientData = {
                id: 'client-' + Date.now(),
                firstName,
                lastName,
                pin,
                memberCode,
                points: Math.min(points, 9),
                freeDrinks: points >= 10 ? 1 : 0,
                totalDrinks: points,
                history: [
                    {
                        label: "Inscription au comptoir",
                        date: new Date().toLocaleDateString('fr-FR', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }),
                        delta: `+${points} pt(s)`
                    }
                ],
                updatedAt: Date.now()
            };

            await window.dbOps.saveClient(clientData);
            closeNewClientModal();
            e.target.reset();
            showToast("Client inscrit", `${firstName} ${lastName} (${memberCode}) ajouté.`, "success");
        }

        async function handleUpdateDailyMessage(e) {
            e.preventDefault();
            const msg = document.getElementById('admin-daily-msg-input').value.trim();
            if (!msg) return;
            await window.dbOps.updateSettings({ dailyMessage: msg });
            showToast("Message du jour publié", "Visible immédiatement par tous vos clients.", "success");
        }

        async function handleAddNotification(e) {
            e.preventDefault();
            const title = document.getElementById('admin-notif-title').value.trim();
            const body = document.getElementById('admin-notif-body').value.trim();
            if (!title || !body) return;

            await window.dbOps.addNotification({
                title,
                body,
                date: new Date().toLocaleDateString('fr-FR', { day: '2-digit', month: 'short' }),
                createdAt: Date.now()
            });

            e.target.reset();
            showToast("Notification envoyée", "L'annonce est publiée dans l'espace client.", "success");
        }

        function renderAdminNotifications() {
            const container = document.getElementById('admin-notifications-list');
            if (!container) return;
            container.innerHTML = window.appState.notifications.map(n => `
                <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-cream/10 text-xs">
                    <div class="truncate">
                        <strong class="text-cream block truncate">${escapeHtml(n.title)}</strong>
                        <span class="text-cream/70 truncate block">${escapeHtml(n.body)}</span>
                    </div>
                    <button type="button" onclick="window.dbOps.deleteNotification('${n.id}')" class="p-1.5 rounded-lg hover:bg-red-500/30 text-cream/80 hover:text-white shrink-0" title="Supprimer">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
            `).join('');
            safeRefreshIcons();
        }

        function promptChangeAdminPin() {
            document.getElementById('modal-change-pin').classList.remove('hidden');
        }
        function closeChangePinModal() {
            document.getElementById('modal-change-pin').classList.add('hidden');
        }
        async function handleSaveNewAdminPin(e) {
            e.preventDefault();
            const newPin = document.getElementById('new-admin-pin-val').value.trim();
            if (newPin.length === 4) {
                await window.dbOps.updateSettings({ adminPin: newPin });
                closeChangePinModal();
                showToast("Code PIN modifié", `Votre nouveau code gérant est ${newPin}.`, "success");
            }
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        // Rafraîchissement global réactif
        window.onDataUpdated = function() {
            const bannerMsg = document.getElementById('banner-daily-message');
            if (bannerMsg) bannerMsg.textContent = window.appState.settings.dailyMessage;

            const notifCount = document.getElementById('notif-count');
            if (notifCount) notifCount.textContent = window.appState.notifications.length;

            const hintPin = document.getElementById('hint-admin-pin');
            if (hintPin) hintPin.textContent = window.appState.settings.adminPin;

            const adminMsgInput = document.getElementById('admin-daily-msg-input');
            if (adminMsgInput && document.activeElement !== adminMsgInput) {
                adminMsgInput.value = window.appState.settings.dailyMessage;
            }

            renderNotifications();

            if (window.appState.activeClientId) {
                const activeClient = window.appState.clients.find(c => c.id === window.appState.activeClientId);
                if (activeClient) {
                    renderActiveClientCard(activeClient);
                }
            }

            renderAdminClients();
            renderAdminNotifications();
            safeRefreshIcons();
        };

        // =====================================================================
        // SCÈNE 3D THREE.JS EN ARRIÈRE-PLAN (Sécurisée par try/catch)
        // =====================================================================
        function initThreeBackground() {
            try {
                const canvas = document.getElementById('bg-canvas');
                if (!canvas || typeof THREE === 'undefined') return;

                const scene = new THREE.Scene();
                const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);
                camera.position.z = 18;

                const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true });
                renderer.setSize(window.innerWidth, window.innerHeight);
                renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

                const ambientLight = new THREE.AmbientLight(0xF4ECE4, 0.9);
                scene.add(ambientLight);

                const pointLight = new THREE.PointLight(0xFAF6F2, 1.4, 50);
                pointLight.position.set(8, 10, 12);
                scene.add(pointLight);

                const beanGeometry = new THREE.SphereGeometry(0.45, 16, 16);
                beanGeometry.scale(1, 1.35, 0.65);

                const materials = [
                    new THREE.MeshStandardMaterial({ color: 0xF4ECE4, roughness: 0.45, metalness: 0.1 }),
                    new THREE.MeshStandardMaterial({ color: 0x5E2611, roughness: 0.5, metalness: 0.15 }),
                    new THREE.MeshStandardMaterial({ color: 0xD4A373, roughness: 0.35, metalness: 0.25 })
                ];

                const floatingObjects = [];
                for (let i = 0; i < 26; i++) {
                    const mesh = new THREE.Mesh(beanGeometry, materials[i % materials.length]);
                    mesh.position.set(
                        (Math.random() - 0.5) * 32,
                        (Math.random() - 0.5) * 22,
                        (Math.random() - 0.5) * 14 - 4
                    );
                    mesh.rotation.set(Math.random() * Math.PI, Math.random() * Math.PI, 0);
                    const scale = 0.5 + Math.random() * 0.8;
                    mesh.scale.set(scale, scale * 1.35, scale * 0.65);

                    scene.add(mesh);
                    floatingObjects.push({
                        mesh,
                        rotSpeedX: (Math.random() - 0.5) * 0.008,
                        rotSpeedY: (Math.random() - 0.5) * 0.01,
                        floatOffset: Math.random() * Math.PI * 2,
                        floatSpeed: 0.004 + Math.random() * 0.005
                    });
                }

                let mouseX = 0, mouseY = 0;
                window.addEventListener('mousemove', (e) => {
                    mouseX = (e.clientX / window.innerWidth - 0.5) * 2;
                    mouseY = (e.clientY / window.innerHeight - 0.5) * 2;
                });

                window.addEventListener('resize', () => {
                    camera.aspect = window.innerWidth / window.innerHeight;
                    camera.updateProjectionMatrix();
                    renderer.setSize(window.innerWidth, window.innerHeight);
                });

                function animate() {
                    requestAnimationFrame(animate);
                    const time = Date.now() * 0.001;

                    floatingObjects.forEach(item => {
                        item.mesh.rotation.x += item.rotSpeedX;
                        item.mesh.rotation.y += item.rotSpeedY;
                        item.mesh.position.y += Math.sin(time + item.floatOffset) * item.floatSpeed;
                    });

                    camera.position.x += (mouseX * 1.5 - camera.position.x) * 0.03;
                    camera.position.y += (-mouseY * 1.2 - camera.position.y) * 0.03;
                    camera.lookAt(scene.position);

                    renderer.render(scene, camera);
                }

                animate();
            } catch (err) {
                console.warn("Rendu 3D désactivé sur cet appareil:", err);
            }
        }

        window.addEventListener('DOMContentLoaded', () => {
            window.onDataUpdated();
            generateCounterQRCode();
            initThreeBackground();
        });
    </script>

    <!-- Synchronisation Cloud Firebase optionnelle (non bloquante) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, deleteDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        async function connectCloudSync() {
            try {
                if (typeof __firebase_config === 'undefined') return;
                const appId = typeof __app_id !== 'undefined' ? __app_id : 'clove-house-atelier';
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                const db = getFirestore(app);
                const auth = getAuth(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                if (!auth.currentUser) return;

                window.firebaseSaveClient = async (clientData) => {
                    const clientRef = doc(db, 'artifacts', appId, 'public', 'data', 'clients', clientData.id);
                    await setDoc(clientRef, clientData);
                };

                window.firebaseUpdateSettings = async (newSettings) => {
                    const settingsRef = doc(db, 'artifacts', appId, 'public', 'data', 'shop_settings', 'main');
                    await setDoc(settingsRef, newSettings, { merge: true });
                };

                window.firebaseAddNotification = async (notif) => {
                    const notifRef = doc(db, 'artifacts', appId, 'public', 'data', 'shop_notifications', notif.id);
                    await setDoc(notifRef, notif);
                };

                window.firebaseDeleteNotification = async (notifId) => {
                    const notifRef = doc(db, 'artifacts', appId, 'public', 'data', 'shop_notifications', notifId);
                    await deleteDoc(notifRef);
                };

                onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'clients'), (snapshot) => {
                    if (!snapshot.empty) {
                        const list = [];
                        snapshot.forEach(d => list.push({ id: d.id, ...d.data() }));
                        list.sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0));
                        window.appState.clients = list;
                        window.onDataUpdated();
                    }
                });

                onSnapshot(doc(db, 'artifacts', appId, 'public', 'data', 'shop_settings', 'main'), (docSnap) => {
                    if (docSnap.exists()) {
                        window.appState.settings = { ...window.appState.settings, ...docSnap.data() };
                        window.onDataUpdated();
                    }
                });

                onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'shop_notifications'), (snapshot) => {
                    if (!snapshot.empty) {
                        const notifs = [];
                        snapshot.forEach(d => notifs.push({ id: d.id, ...d.data() }));
                        notifs.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                        window.appState.notifications = notifs;
                        window.onDataUpdated();
                    }
                });
            } catch (e) {
                console.warn("Mode local actif:", e);
            }
        }

        connectCloudSync();
    </script>
</body>
</html>