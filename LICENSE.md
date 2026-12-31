```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KovraPulse | Independent Audio Space</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#10b981', // Emerald 500
                            hover: '#34d399',   // Emerald 400
                            accent: '#06b6d4',  // Cyan 500
                            dark: '#09090b',    // Zinc 950
                            card: '#121215',
                            cardHover: '#1c1c21',
                            surface: '#050507'
                        }
                    },
                    animation: {
                        'fade-in': 'fadeIn 0.35s ease-out forwards',
                        'slide-up': 'slideUp 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                        'float': 'float 6s ease-in-out infinite',
                    },
                    keyframes: {
                        fadeIn: {
                            '0%': { opacity: '0' },
                            '100%': { opacity: '1' },
                        },
                        slideUp: {
                            '0%': { transform: 'translateY(18px)', opacity: '0' },
                            '100%': { transform: 'translateY(0)', opacity: '1' },
                        },
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-6px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Smooth Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.15); border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #10b981; }

        /* Refined Glassmorphism */
        .glass {
            background: rgba(12, 12, 15, 0.78);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.06);
        }

        /* Ambient Background Glow */
        .ambient-bg {
            background: 
                radial-gradient(circle at 15% 0%, rgba(16, 185, 129, 0.16), transparent 40%),
                radial-gradient(circle at 85% 15%, rgba(6, 182, 212, 0.14), transparent 35%),
                #09090b;
        }

        /* Custom Audio Sliders */
        input[type=range] {
            -webkit-appearance: none;
            background: transparent;
            cursor: pointer;
        }
        input[type=range]::-webkit-slider-runnable-track {
            background: rgba(255,255,255,0.18);
            height: 4px;
            border-radius: 4px;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 12px;
            width: 12px;
            border-radius: 50%;
            background: #ffffff;
            margin-top: -4px;
            opacity: 0;
            transition: opacity 0.2s, transform 0.2s;
            box-shadow: 0 0 10px rgba(16, 185, 129, 0.8);
        }
        .group:hover input[type=range]::-webkit-slider-thumb,
        input[type=range]:focus::-webkit-slider-thumb {
            opacity: 1;
        }
        input[type=range]:hover::-webkit-slider-runnable-track {
            background: linear-gradient(90deg, #10b981, #06b6d4);
        }

        /* Equalizer Animation */
        .eq-bar {
            width: 3px;
            background: linear-gradient(to top, #10b981, #06b6d4);
            border-radius: 2px;
            animation: eq 0.75s ease-in-out infinite alternate;
        }
        .eq-bar:nth-child(2) { animation-delay: 0.2s; height: 60%; }
        .eq-bar:nth-child(3) { animation-delay: 0.4s; height: 100%; }
        @keyframes eq {
            0% { height: 20%; }
            100% { height: 100%; }
        }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-brand-surface text-white font-sans antialiased h-screen flex flex-col overflow-hidden select-none">

    <!-- Animated Splash Screen -->
    <div id="splash-screen" class="fixed inset-0 z-[100] bg-brand-surface flex flex-col items-center justify-center transition-all duration-700 ease-in-out">
        <div class="w-24 h-24 rounded-3xl bg-gradient-to-tr from-emerald-500 via-teal-400 to-cyan-400 p-[2px] shadow-2xl shadow-emerald-500/30 animate-float">
            <div class="w-full h-full bg-brand-dark rounded-[22px] flex items-center justify-center p-3">
                <svg viewBox="0 0 120 120" class="w-full h-full" aria-hidden="true">
                    <defs>
                        <linearGradient id="kpGradSplash" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#34d399"/>
                            <stop offset="100%" stop-color="#22d3ee"/>
                        </linearGradient>
                    </defs>
                    <circle cx="60" cy="60" r="46" fill="none" stroke="url(#kpGradSplash)" stroke-width="4" stroke-dasharray="14 8"/>
                    <path d="M40 34v52M40 60l32-26M48 53l28 33" stroke="url(#kpGradSplash)" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                    <circle cx="88" cy="40" r="6" fill="#34d399"/>
                </svg>
            </div>
        </div>
        <h1 class="mt-6 text-4xl font-extrabold tracking-tight bg-gradient-to-r from-white via-emerald-200 to-cyan-300 bg-clip-text text-transparent">KovraPulse</h1>
        <p class="text-xs text-zinc-400 tracking-[0.3em] uppercase mt-2 font-semibold animate-pulse">Original Sound Vault</p>
    </div>

    <!-- App Shell -->
    <div class="flex flex-1 overflow-hidden p-2 gap-2 pb-24 md:pb-2">
        
        <!-- Sidebar (Desktop) -->
        <aside class="hidden md:flex flex-col w-64 bg-brand-dark rounded-2xl p-4 gap-6 shrink-0 border border-white/5">
            <!-- Brand Identity with Custom Artwork -->
            <div class="flex items-center gap-3 px-1">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-tr from-emerald-500 via-teal-400 to-cyan-400 p-[1.5px] shadow-lg shadow-emerald-500/20">
                    <div class="w-full h-full bg-brand-dark rounded-[10px] flex items-center justify-center p-1.5">
                        <svg viewBox="0 0 120 120" class="w-full h-full" aria-hidden="true">
                            <defs>
                                <linearGradient id="kpGradSide" x1="0%" y1="0%" x2="100%" y2="100%">
                                    <stop offset="0%" stop-color="#34d399"/>
                                    <stop offset="100%" stop-color="#22d3ee"/>
                                </linearGradient>
                            </defs>
                            <circle cx="60" cy="60" r="46" fill="none" stroke="url(#kpGradSide)" stroke-width="5"/>
                            <path d="M40 34v52M40 60l32-26M48 53l28 33" stroke="url(#kpGradSide)" stroke-width="9" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                        </svg>
                    </div>
                </div>
                <div>
                    <h1 class="text-xl font-extrabold tracking-tight bg-gradient-to-r from-white via-emerald-200 to-cyan-300 bg-clip-text text-transparent">KovraPulse</h1>
                    <p class="text-[10px] text-zinc-400 tracking-widest uppercase font-semibold">Audio Space</p>
                </div>
            </div>

            <!-- Navigation -->
            <nav class="flex flex-col gap-1.5">
                <button onclick="switchTab('home')" id="nav-home" class="nav-btn flex items-center gap-3.5 px-3.5 py-2.5 rounded-xl text-white bg-white/10 font-medium transition-all hover:bg-white/15">
                    <i class="fa-solid fa-compass w-5 text-center text-brand"></i>
                    <span>Discover</span>
                </button>
                <button onclick="switchTab('allsongs')" id="nav-allsongs" class="nav-btn flex items-center gap-3.5 px-3.5 py-2.5 rounded-xl text-zinc-400 font-medium transition-all hover:text-white hover:bg-white/5">
                    <i class="fa-solid fa-list-ul w-5 text-center"></i>
                    <span>All Songs</span>
                </button>
                <button onclick="switchTab('search')" id="nav-search" class="nav-btn flex items-center gap-3.5 px-3.5 py-2.5 rounded-xl text-zinc-400 font-medium transition-all hover:text-white hover:bg-white/5">
                    <i class="fa-solid fa-magnifying-glass w-5 text-center"></i>
                    <span>Search</span>
                </button>
                <button onclick="switchTab('library')" id="nav-library" class="nav-btn flex items-center gap-3.5 px-3.5 py-2.5 rounded-xl text-zinc-400 font-medium transition-all hover:text-white hover:bg-white/5">
                    <i class="fa-solid fa-heart w-5 text-center"></i>
                    <span>My Favorite Songs</span>
                    <span id="sidebar-fav-count" class="ml-auto text-[11px] bg-emerald-500/20 text-emerald-400 px-2 py-0.5 rounded-full font-bold">0</span>
                </button>
            </nav>

            <!-- Quick Tip Box -->
            <div class="mt-auto bg-gradient-to-br from-zinc-900 to-zinc-950 rounded-2xl p-4 border border-white/10 relative overflow-hidden">
                <div class="absolute -right-6 -top-6 w-24 h-24 bg-emerald-500/15 rounded-full blur-2xl"></div>
                <p class="text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1">KovraPulse</p>
                <p class="text-xs text-zinc-300 leading-relaxed mb-3">Search any song or artist and play instantly.</p>
                <button onclick="switchTab('allsongs')" class="w-full py-2 bg-gradient-to-r from-emerald-500 to-cyan-500 text-black text-xs font-bold rounded-full hover:opacity-90 active:scale-95 transition-all shadow-lg shadow-emerald-500/20">
                    Explore All Songs
                </button>
            </div>
        </aside>

        <!-- Main Scrollable Content -->
        <main class="flex-1 ambient-bg rounded-2xl overflow-y-auto relative border border-white/5 scroll-smooth" id="main-scroll">
            
            <!-- Sticky Header -->
            <header class="sticky top-0 z-20 glass px-4 md:px-6 py-3.5 flex items-center justify-between gap-4 border-b border-white/5">
                <!-- Mobile Brand -->
                <div class="flex md:hidden items-center gap-2 shrink-0">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-tr from-emerald-500 to-cyan-400 flex items-center justify-center p-1">
                        <svg viewBox="0 0 120 120" class="w-full h-full" aria-hidden="true">
                            <path d="M40 34v52M40 60l32-26M48 53l28 33" stroke="#050507" stroke-width="11" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                        </svg>
                    </div>
                    <span class="font-bold text-base tracking-tight">KovraPulse</span>
                </div>

                <!-- Search Bar -->
                <div class="flex-1 min-w-0 max-w-lg relative group">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-400 group-focus-within:text-emerald-400 transition-colors text-xs sm:text-sm"></i>
                    <input type="text" id="global-search-input" placeholder="Search" 
                        class="w-full bg-white/5 hover:bg-white/10 focus:bg-white/10 text-xs sm:text-sm text-white placeholder-zinc-400 pl-9 pr-8 py-2 sm:py-2.5 rounded-full border border-white/10 focus:border-emerald-500/50 focus:outline-none transition-all">
                    <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-zinc-400 hover:text-white transition-colors">
                        <i class="fa-solid fa-xmark text-sm"></i>
                    </button>
                </div>

                <!-- Right Header Status Badge (Clean & Minimal) -->
                <div class="flex items-center gap-2 shrink-0">
                    <button onclick="openFullPlayer()" id="open-full-player-btn" class="hidden items-center gap-1.5 bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/30 px-3 py-1.5 rounded-full text-xs font-bold transition-all">
                        <i class="fa-solid fa-expand"></i>
                        <span class="hidden sm:inline">Now Playing</span>
                    </button>
                    <div class="hidden sm:flex items-center gap-2 bg-white/5 px-3.5 py-1.5 rounded-full border border-white/10">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        <span class="text-xs font-medium text-zinc-300">HD Audio</span>
                    </div>
                </div>
            </header>

            <!-- VIEW 1: DISCOVER (HOME) -->
            <section id="view-home" class="p-4 md:p-6 space-y-8 animate-fade-in">
                <!-- Hero Banner with Custom Generated Cover Art -->
                <div class="relative rounded-3xl overflow-hidden bg-gradient-to-r from-emerald-950/90 via-zinc-900/90 to-cyan-950/80 p-6 md:p-8 border border-white/10 shadow-2xl flex flex-col md:flex-row items-center justify-between gap-6">
                    <div class="relative z-10 max-w-xl">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 text-xs font-bold mb-3 border border-emerald-500/30">
                            <i class="fa-solid fa-sparkles"></i> KovraPulse Originals
                        </span>
                        <h2 id="greeting-text" class="text-3xl md:text-4xl font-extrabold mb-2 tracking-tight leading-tight">Good Day!</h2>
                        <p class="text-zinc-300 text-sm md:text-base mb-6 leading-relaxed">Search and listen to songs seamlessly without sign-in, IDs, or clutter.</p>
                        <div class="flex flex-wrap gap-3">
                            <button onclick="quickSearch('Global Top Hits')" class="px-5 py-2.5 bg-gradient-to-r from-emerald-500 to-cyan-400 text-black font-bold rounded-full text-sm transition-transform hover:scale-105 active:scale-95 flex items-center gap-2 shadow-lg shadow-emerald-500/25">
                                <i class="fa-solid fa-play"></i> Play Trending
                            </button>
                            <button onclick="switchTab('allsongs')" class="px-5 py-2.5 bg-white/10 hover:bg-white/20 text-white font-semibold rounded-full text-sm transition-all border border-white/10">
                                Browse All Songs
                            </button>
                        </div>
                    </div>

                    <!-- Custom SVG Emblem Artwork -->
                    <div class="relative shrink-0 animate-float">
                        <div class="w-36 h-36 md:w-44 md:h-44 rounded-2xl bg-gradient-to-br from-emerald-950 via-zinc-950 to-cyan-950 p-4 shadow-2xl shadow-emerald-500/20 border border-white/15 flex items-center justify-center">
                            <svg viewBox="0 0 180 180" class="w-full h-full" aria-label="KovraPulse Emblem">
                                <defs>
                                    <linearGradient id="kpHero" x1="0%" y1="0%" x2="100%" y2="100%">
                                        <stop offset="0%" stop-color="#34d399"/>
                                        <stop offset="100%" stop-color="#22d3ee"/>
                                    </linearGradient>
                                </defs>
                                <circle cx="90" cy="90" r="72" fill="none" stroke="url(#kpHero)" stroke-width="3" opacity="0.45"/>
                                <circle cx="90" cy="90" r="54" fill="none" stroke="url(#kpHero)" stroke-width="2" stroke-dasharray="10 8" opacity="0.7"/>
                                <path d="M62 50v80M62 90l48-40M74 80l42 50" stroke="url(#kpHero)" stroke-width="11" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
                                <circle cx="130" cy="60" r="8" fill="#34d399"/>
                            </svg>
                        </div>
                        <div class="absolute -bottom-3 -right-3 bg-brand-dark border border-white/10 px-3 py-1.5 rounded-full shadow-xl flex items-center gap-2 text-xs font-semibold">
                            <i class="fa-solid fa-wave-square text-emerald-400"></i> KovraPulse
                        </div>
                    </div>
                </div>

                <!-- Quick Genres / Moods -->
                <div>
                    <h3 class="text-sm font-bold uppercase tracking-wider text-zinc-400 mb-3">Quick Picks</h3>
                    <div class="flex gap-2 overflow-x-auto no-scrollbar pb-1">
                        <button onclick="quickSearch('The Weeknd')" class="shrink-0 px-4 py-2 rounded-full bg-brand-card hover:bg-brand-cardHover border border-white/10 text-xs font-semibold transition-all hover:border-emerald-500/50">The Weeknd</button>
                        <button onclick="quickSearch('Arijit Singh')" class="shrink-0 px-4 py-2 rounded-full bg-brand-card hover:bg-brand-cardHover border border-white/10 text-xs font-semibold transition-all hover:border-emerald-500/50">Arijit Singh</button>
                        <button onclick="quickSearch('Lofi Chill')" class="shrink-0 px-4 py-2 rounded-full bg-brand-card hover:bg-brand-cardHover border border-white/10 text-xs font-semibold transition-all hover:border-emerald-500/50">Lofi Chill</button>
                        <button onclick="quickSearch('Pop Hits 2026')" class="shrink-0 px-4 py-2 rounded-full bg-brand-card hover:bg-brand-cardHover border border-white/10 text-xs font-semibold transition-all hover:border-emerald-500/50">Pop Hits</button>
                        <button onclick="quickSearch('EDM Electronic')" class="shrink-0 px-4 py-2 rounded-full bg-brand-card hover:bg-brand-cardHover border border-white/10 text-xs font-semibold transition-all hover:border-emerald-500/50">Electronic</button>
                    </div>
                </div>

                <!-- Trending Grid -->
                <div>
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-xl font-bold tracking-tight">Trending Now</h3>
                        <button onclick="switchTab('allsongs')" class="text-xs text-emerald-400 hover:underline font-semibold">View All</button>
                    </div>
                    <div id="home-trending-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4">
                        <!-- Rendered via JS -->
                    </div>
                    <div id="discover-load-more-status" class="py-6 text-center text-xs text-zinc-400">
                        <span id="discover-loader" class="hidden inline-flex items-center gap-2 text-emerald-400 font-medium">
                            <span class="w-4 h-4 border-2 border-emerald-400/30 border-t-emerald-400 rounded-full animate-spin"></span>
                            Loading more songs...
                        </span>
                        <span id="discover-scroll-hint">Scroll down for more songs</span>
                    </div>
                </div>
            </section>

            <!-- VIEW 2: ALL SONGS (CLEAN LIST VIEW) -->
            <section id="view-allsongs" class="hidden p-4 md:p-6 space-y-5 animate-fade-in">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-white/10 pb-4">
                    <div>
                        <h2 class="text-2xl font-bold tracking-tight">All Songs</h2>
                        <p class="text-sm text-zinc-400">Tap any song to play or remove it from the list.</p>
                    </div>
                    <button onclick="refreshAllSongs()" class="self-start sm:self-auto px-4 py-2 bg-white/10 hover:bg-white/20 rounded-full text-xs font-semibold transition-all flex items-center gap-2">
                        <i class="fa-solid fa-rotate"></i> Load Fresh Tracks
                    </button>
                </div>
                <div id="all-songs-list" class="space-y-2">
                    <!-- Rendered via JS -->
                </div>
                <div id="allsongs-load-more-status" class="py-6 text-center text-xs text-zinc-400">
                    <span id="allsongs-loader" class="hidden inline-flex items-center gap-2 text-emerald-400 font-medium">
                        <span class="w-4 h-4 border-2 border-emerald-400/30 border-t-emerald-400 rounded-full animate-spin"></span>
                        Loading more songs...
                    </span>
                    <span id="allsongs-scroll-hint">Scroll down for more songs</span>
                </div>
            </section>

            <!-- VIEW 3: SEARCH RESULTS -->
            <section id="view-search" class="hidden p-4 md:p-6 space-y-6 animate-fade-in">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                    <div>
                        <h2 id="search-heading" class="text-2xl font-bold tracking-tight">Search Music</h2>
                        <p id="search-subheading" class="text-sm text-zinc-400 mt-1">Type any song, artist, or genre in the top search bar</p>
                    </div>
                    <div class="relative w-full md:w-80 group">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-zinc-400 group-focus-within:text-emerald-400 transition-colors text-xs sm:text-sm"></i>
                        <input type="text" id="tab-search-input" oninput="handleTabSearchInput(event)" onkeypress="handleTabSearchKeypress(event)" placeholder="Type a song or artist..."
                            class="w-full bg-white/5 hover:bg-white/10 focus:bg-white/10 text-xs sm:text-sm text-white placeholder-zinc-400 pl-9 pr-4 py-2.5 rounded-full border border-white/10 focus:border-emerald-500/50 focus:outline-none transition-all">
                    </div>
                </div>

                <div id="search-loader" class="hidden py-16 flex flex-col items-center justify-center gap-4">
                    <div class="w-10 h-10 border-4 border-white/10 border-t-emerald-400 rounded-full animate-spin"></div>
                    <p class="text-sm text-zinc-400 animate-pulse">Fetching tracks...</p>
                </div>

                <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4"></div>
                <div id="search-load-more-status" class="hidden py-6 text-center text-xs text-zinc-400">
                    <span id="search-more-loader" class="hidden inline-flex items-center gap-2 text-emerald-400 font-medium">
                        <span class="w-4 h-4 border-2 border-emerald-400/30 border-t-emerald-400 rounded-full animate-spin"></span>
                        Loading more results...
                    </span>
                    <span id="search-scroll-hint">Scroll down for more results</span>
                </div>

                <div id="search-empty" class="hidden py-16 text-center">
                    <div class="w-16 h-16 rounded-full bg-white/5 flex items-center justify-center mx-auto mb-4 text-zinc-500 text-2xl">
                        <i class="fa-solid fa-music"></i>
                    </div>
                    <h3 class="text-lg font-semibold mb-1">No songs found</h3>
                    <p class="text-sm text-zinc-400">Try searching with a different song title or artist name.</p>
                </div>
            </section>

            <!-- VIEW 4: MY FAVORITE SONGS -->
            <section id="view-library" class="hidden p-4 md:p-6 space-y-6 animate-fade-in">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-white/10 pb-4">
                    <div class="flex items-center gap-4">
                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-emerald-500 to-cyan-500 flex items-center justify-center shadow-lg shadow-emerald-500/20">
                            <i class="fa-solid fa-heart text-2xl text-black"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-bold tracking-tight">My Favorite Songs</h2>
                            <p id="library-count-text" class="text-sm text-zinc-400">0 songs saved</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="clearEntireLibrary()" class="px-4 py-2 bg-red-500/15 hover:bg-red-500/25 text-red-400 border border-red-500/20 rounded-full text-xs font-semibold transition-all flex items-center gap-2">
                            <i class="fa-solid fa-trash"></i> Clear All
                        </button>
                        <button onclick="loadFavoritePickerSongs()" class="px-4 py-2 bg-white/10 hover:bg-white/20 rounded-full text-xs font-semibold transition-all flex items-center gap-2">
                            <i class="fa-solid fa-rotate"></i> More Songs
                        </button>
                    </div>
                </div>

                <div id="library-list" class="space-y-2"></div>

                <div id="library-empty" class="hidden py-10 text-center">
                    <div class="w-16 h-16 rounded-full bg-white/5 flex items-center justify-center mx-auto mb-4 text-zinc-500 text-2xl">
                        <i class="fa-regular fa-heart"></i>
                    </div>
                    <h3 class="text-lg font-semibold mb-1">No favorite songs yet</h3>
                    <p class="text-sm text-zinc-400">Listen to songs below and tap the heart to add them to your favorites.</p>
                </div>

                <!-- Listen & Add to Favorites Picker -->
                <div class="pt-4 border-t border-white/10 space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <h3 class="text-lg font-bold tracking-tight">Listen & Add Favorites</h3>
                            <p class="text-xs text-zinc-400">Tap any song to listen, then tap the heart to save it.</p>
                        </div>
                        <div class="relative w-full sm:w-64">
                            <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-zinc-400 text-xs"></i>
                            <input type="text" id="fav-picker-search" oninput="handleFavPickerSearch(event)" placeholder="Search songs to favorite..."
                                class="w-full bg-white/5 focus:bg-white/10 text-xs text-white placeholder-zinc-400 pl-8 pr-3 py-2 rounded-full border border-white/10 focus:border-emerald-500/50 focus:outline-none">
                        </div>
                    </div>
                    <div id="fav-picker-loader" class="hidden py-8 flex justify-center">
                        <div class="w-8 h-8 border-4 border-white/10 border-t-emerald-400 rounded-full animate-spin"></div>
                    </div>
                    <div id="fav-picker-list" class="space-y-2"></div>
                    <div id="fav-picker-load-more-status" class="py-4 text-center text-xs text-zinc-400">
                        <span id="fav-picker-more-loader" class="hidden inline-flex items-center gap-2 text-emerald-400 font-medium">
                            <span class="w-4 h-4 border-2 border-emerald-400/30 border-t-emerald-400 rounded-full animate-spin"></span>
                            Loading more songs...
                        </span>
                        <span id="fav-picker-scroll-hint">Scroll down for more songs</span>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- Mobile Bottom Navigation Bar -->
    <nav id="mobile-bottom-nav" class="md:hidden fixed bottom-0 left-0 right-0 z-30 glass border-t border-white/10 px-2 py-1.5 flex items-center justify-around">
        <button onclick="switchTab('home')" id="mob-nav-home" class="flex flex-col items-center gap-0.5 py-1 px-3 text-emerald-400 text-[10px] font-semibold">
            <i class="fa-solid fa-compass text-base"></i>
            <span>Discover</span>
        </button>
        <button onclick="switchTab('allsongs')" id="mob-nav-allsongs" class="flex flex-col items-center gap-0.5 py-1 px-3 text-zinc-400 text-[10px] font-semibold">
            <i class="fa-solid fa-list-ul text-base"></i>
            <span>Songs</span>
        </button>
        <button onclick="switchTab('search')" id="mob-nav-search" class="flex flex-col items-center gap-0.5 py-1 px-3 text-zinc-400 text-[10px] font-semibold">
            <i class="fa-solid fa-magnifying-glass text-base"></i>
            <span>Search</span>
        </button>
        <button onclick="switchTab('library')" id="mob-nav-library" class="flex flex-col items-center gap-0.5 py-1 px-3 text-zinc-400 text-[10px] font-semibold">
            <i class="fa-solid fa-heart text-base"></i>
            <span>Favorites</span>
        </button>
    </nav>

    <!-- Bottom Sticky Player (Hidden until a song is clicked) -->
    <footer id="bottom-player" onclick="handlePlayerBarClick(event)" class="fixed bottom-0 left-0 right-0 z-40 glass border-t border-white/10 px-3 md:px-6 py-2.5 md:py-3 transition-all duration-500 ease-out transform translate-y-full opacity-0 pointer-events-none cursor-pointer">
        <div class="max-w-screen-2xl mx-auto flex flex-col md:flex-row items-center justify-between gap-2 md:gap-4">
            
            <!-- Left: Active Track -->
            <div class="flex items-center gap-3 w-full md:w-1/3">
                <div class="relative shrink-0">
                    <img id="player-art" src="https://placehold.co/100x100/0f172a/34d399?text=KP" alt="Cover" class="w-12 h-12 rounded-xl object-cover shadow-md border border-white/10">
                    <div id="player-eq" class="hidden absolute inset-0 bg-black/50 rounded-xl items-end justify-center gap-0.5 p-2.5">
                        <div class="eq-bar"></div>
                        <div class="eq-bar"></div>
                        <div class="eq-bar"></div>
                    </div>
                </div>
                <div class="min-w-0 flex-1">
                    <h4 id="player-title" class="text-sm font-semibold truncate text-white">No track selected</h4>
                    <p id="player-artist" class="text-xs text-zinc-400 truncate">Pick a song to start listening</p>
                </div>
                <button id="player-fav-btn" onclick="toggleCurrentFavorite()" class="text-zinc-400 hover:text-emerald-400 p-1.5 transition-transform active:scale-75" title="Favorite Song">
                    <i class="fa-regular fa-heart text-base"></i>
                </button>
            </div>

            <!-- Center: Controls & Seek -->
            <div class="flex flex-col items-center w-full md:w-1/3 gap-1">
                <div class="flex items-center gap-5">
                    <button onclick="playPrev()" class="text-zinc-400 hover:text-white transition-colors p-1" title="Previous">
                        <i class="fa-solid fa-backward-step text-lg"></i>
                    </button>
                    <button id="play-pause-btn" onclick="togglePlay()" class="w-10 h-10 rounded-full bg-gradient-to-tr from-emerald-400 to-cyan-400 text-black hover:scale-105 active:scale-95 transition-all flex items-center justify-center shadow-lg shadow-emerald-500/25">
                        <i class="fa-solid fa-play ml-0.5"></i>
                    </button>
                    <button onclick="playNext()" class="text-zinc-400 hover:text-white transition-colors p-1" title="Next">
                        <i class="fa-solid fa-forward-step text-lg"></i>
                    </button>
                </div>
                <div class="flex items-center gap-2 w-full max-w-md group">
                    <span id="current-time" class="text-[10px] text-zinc-400 w-8 text-right font-mono">0:00</span>
                    <input type="range" id="progress-bar" value="0" min="0" max="100" step="0.1" class="flex-1">
                    <span id="total-duration" class="text-[10px] text-zinc-400 w-8 font-mono">0:30</span>
                </div>
            </div>
        </div>
    </footer>

    <!-- Full-Screen Now Playing View (Simple Player) -->
    <div id="full-player-modal" class="fixed inset-0 z-[70] hidden flex-col bg-brand-surface/95 backdrop-blur-2xl overflow-y-auto p-4 md:p-8 animate-fade-in">
        <div class="max-w-2xl w-full mx-auto space-y-6 pb-10">
            <div class="flex items-center justify-between border-b border-white/10 pb-4">
                <button onclick="closeFullPlayer()" class="flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 hover:bg-white/20 text-sm font-semibold transition-all">
                    <i class="fa-solid fa-chevron-down"></i>
                    <span>Minimize</span>
                </button>
                <span class="text-xs font-semibold text-emerald-300 bg-emerald-500/15 border border-emerald-500/30 px-3 py-1 rounded-full">Now Playing</span>
            </div>

            <div class="flex flex-col md:flex-row items-center gap-6 bg-brand-card border border-white/10 rounded-3xl p-6 shadow-2xl">
                <img id="fp-art" src="https://placehold.co/320x320/121215/10b981?text=KP" alt="Cover" class="w-48 h-48 md:w-56 md:h-56 rounded-2xl object-cover shadow-2xl border border-white/10 shrink-0">
                <div class="flex-1 min-w-0 text-center md:text-left space-y-3 w-full">
                    <div>
                        <h2 id="fp-title" class="text-2xl md:text-3xl font-extrabold truncate">No Track</h2>
                        <p id="fp-artist" class="text-sm text-zinc-400 truncate mt-1">Artist</p>
                    </div>

                    <div class="pt-2 space-y-1">
                        <input type="range" id="fp-progress-bar" value="0" min="0" max="100" step="0.1" class="w-full">
                        <div class="flex justify-between text-[11px] font-mono text-zinc-400">
                            <span id="fp-current-time">0:00</span>
                            <span id="fp-total-duration">0:30</span>
                        </div>
                    </div>

                    <div class="flex items-center justify-center md:justify-start gap-6 pt-1">
                        <button onclick="playPrev()" class="text-zinc-300 hover:text-white text-xl"><i class="fa-solid fa-backward-step"></i></button>
                        <button id="fp-play-btn" onclick="togglePlay()" class="w-12 h-12 rounded-full bg-gradient-to-tr from-emerald-400 to-cyan-400 text-black flex items-center justify-center shadow-lg"><i class="fa-solid fa-play ml-0.5"></i></button>
                        <button onclick="playNext()" class="text-zinc-300 hover:text-white text-xl"><i class="fa-solid fa-forward-step"></i></button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed top-20 right-4 z-50 transform translate-x-full opacity-0 transition-all duration-300 pointer-events-none">
        <div class="glass border border-emerald-500/40 text-white px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-sm font-medium">
            <i id="toast-icon" class="fa-solid fa-circle-check text-emerald-400"></i>
            <span id="toast-msg">Updated</span>
        </div>
    </div>

    <audio id="audio-player" preload="metadata"></audio>

    <script>
        // --- Safe Storage Helper ---
        function readLibraryStorage() {
            try {
                const raw = localStorage.getItem('kovrapulse_library');
                const parsed = raw ? JSON.parse(raw) : [];
                return Array.isArray(parsed) ? parsed : [];
            } catch (e) {
                return [];
            }
        }
        function writeLibraryStorage(list) {
            try {
                localStorage.setItem('kovrapulse_library', JSON.stringify(list));
            } catch (e) {}
        }

        // --- Persistent State ---
        let savedLibrary = readLibraryStorage();
        let allLoadedSongs = [];
        let allSongsTopicIndex = 0;
        let isLoadingMoreAllSongs = false;
        let hasMoreAllSongs = true;
        let discoverSongs = [];
        let discoverTopicIndex = 0;
        let isLoadingMoreDiscover = false;
        let hasMoreDiscover = true;
        const discoverTopics = [
            'Top Hits Pop',
            'Bangla Songs',
            'Arijit Singh',
            'Lofi Chill',
            'Electronic Dance',
            'Acoustic Vibes',
            'Bollywood Hits'
        ];
        let favPickerSongs = [];
        let favPickerTopicIndex = 0;
        let isLoadingMoreFavPicker = false;
        let hasMoreFavPicker = true;
        let favPickerSearchTimer = null;
        let searchQueryCurrent = '';
        let searchResultsList = [];
        let searchPageOffset = 0;
        let searchExpansionIndex = 0;
        let isLoadingMoreSearch = false;
        let hasMoreSearch = true;
        const searchExpansionSuffixes = [
            '',
            'official audio',
            'remix',
            'acoustic',
            'live',
            'hits',
            'cover'
        ];
        let currentPlaylist = [];
        let currentTrackIndex = -1;
        let currentTrack = null;
        let isPlaying = false;
        let searchTimeout = null;

        // DOM Refs
        const audio = document.getElementById('audio-player');
        const playPauseBtn = document.getElementById('play-pause-btn');
        const progressBar = document.getElementById('progress-bar');
        const currentTimeEl = document.getElementById('current-time');
        const totalDurationEl = document.getElementById('total-duration');
        const playerArt = document.getElementById('player-art');
        const playerEq = document.getElementById('player-eq');
        const searchInput = document.getElementById('global-search-input');
        const clearSearchBtn = document.getElementById('clear-search-btn');

        window.addEventListener('DOMContentLoaded', () => {
            try {
                setDynamicGreeting();
                updateBadges();
                loadHomeTrending();
                setupDiscoverInfiniteScroll();
                if (audio) audio.volume = 0.85;
            } catch (err) {
                console.error('Init error:', err);
            }

            setTimeout(() => {
                const splash = document.getElementById('splash-screen');
                if (splash) {
                    splash.classList.add('opacity-0', 'scale-105', 'pointer-events-none');
                    setTimeout(() => splash.remove(), 700);
                }
            }, 1800);
        });

        async function loadHomeTrending() {
            const grid = document.getElementById('home-trending-grid');
            if (!grid) return;
            grid.innerHTML = Array(5).fill(0).map(() => `
                <div class="bg-brand-card p-3 rounded-2xl animate-pulse">
                    <div class="w-full aspect-square bg-white/10 rounded-xl mb-3"></div>
                    <div class="h-4 bg-white/10 rounded w-3/4 mb-2"></div>
                    <div class="h-3 bg-white/10 rounded w-1/2"></div>
                </div>
            `).join('');

            discoverTopicIndex = 0;
            hasMoreDiscover = true;
            const songs = await fetchSongsFromAPI(discoverTopics[0], 15);
            discoverSongs = songs;
            allLoadedSongs = [...songs];
            currentPlaylist = discoverSongs;
            renderSongCards(discoverSongs, grid);
            updateDiscoverStatusUI();
        }

        function setupDiscoverInfiniteScroll() {
            const mainScroll = document.getElementById('main-scroll');
            if (!mainScroll) return;

            mainScroll.addEventListener('scroll', () => {
                const distanceFromBottom = mainScroll.scrollHeight - (mainScroll.scrollTop + mainScroll.clientHeight);
                if (distanceFromBottom >= 260) return;

                const homeView = document.getElementById('view-home');
                if (homeView && !homeView.classList.contains('hidden')) {
                    if (!isLoadingMoreDiscover && hasMoreDiscover) {
                        loadMoreDiscoverSongs();
                    }
                    return;
                }

                const allSongsView = document.getElementById('view-allsongs');
                if (allSongsView && !allSongsView.classList.contains('hidden')) {
                    if (!isLoadingMoreAllSongs && hasMoreAllSongs) {
                        loadMoreAllSongs();
                    }
                    return;
                }

                const libraryView = document.getElementById('view-library');
                if (libraryView && !libraryView.classList.contains('hidden')) {
                    if (!isLoadingMoreFavPicker && hasMoreFavPicker) {
                        loadMoreFavPickerSongs();
                    }
                    return;
                }

                const searchView = document.getElementById('view-search');
                if (searchView && !searchView.classList.contains('hidden')) {
                    if (!isLoadingMoreSearch && hasMoreSearch && searchQueryCurrent) {
                        loadMoreSearchResults();
                    }
                }
            }, { passive: true });
        }

        async function loadMoreDiscoverSongs() {
            if (isLoadingMoreDiscover || !hasMoreDiscover) return;
            isLoadingMoreDiscover = true;
            updateDiscoverStatusUI();

            discoverTopicIndex += 1;
            if (discoverTopicIndex >= discoverTopics.length) {
                hasMoreDiscover = false;
                isLoadingMoreDiscover = false;
                updateDiscoverStatusUI();
                return;
            }

            const topic = discoverTopics[discoverTopicIndex];
            const moreSongs = await fetchSongsFromAPI(topic, 12);
            const existingIds = new Set(discoverSongs.map(s => s.id));
            const uniqueNew = moreSongs.filter(s => !existingIds.has(s.id));

            if (uniqueNew.length) {
                discoverSongs = [...discoverSongs, ...uniqueNew];
                allLoadedSongs = [...allLoadedSongs, ...uniqueNew];
                currentPlaylist = discoverSongs;

                const grid = document.getElementById('home-trending-grid');
                if (grid) appendSongCards(uniqueNew, discoverSongs, grid);
            }

            if (discoverTopicIndex >= discoverTopics.length - 1) {
                hasMoreDiscover = false;
            }

            isLoadingMoreDiscover = false;
            updateDiscoverStatusUI();
        }

        function updateDiscoverStatusUI() {
            const loader = document.getElementById('discover-loader');
            const hint = document.getElementById('discover-scroll-hint');
            if (!loader || !hint) return;
            loader.classList.toggle('hidden', !isLoadingMoreDiscover);
            if (isLoadingMoreDiscover) {
                hint.classList.add('hidden');
            } else {
                hint.classList.remove('hidden');
                hint.textContent = hasMoreDiscover
                    ? 'Scroll down for more songs'
                    : `Showing ${discoverSongs.length} songs`;
            }
        }

        // --- Search ---
        if (searchInput) {
            searchInput.addEventListener('input', (e) => {
                const q = e.target.value.trim();
                if (clearSearchBtn) clearSearchBtn.classList.toggle('hidden', q.length === 0);
                clearTimeout(searchTimeout);
                if (q.length > 1) {
                    switchTab('search');
                    searchTimeout = setTimeout(() => performSearch(q), 450);
                }
            });

            searchInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter' && searchInput.value.trim().length > 0) {
                    clearTimeout(searchTimeout);
                    switchTab('search');
                    performSearch(searchInput.value.trim());
                }
            });
        }

        function quickSearch(q) {
            if (searchInput) searchInput.value = q;
            const tabInput = document.getElementById('tab-search-input');
            if (tabInput) tabInput.value = q;
            if (clearSearchBtn) clearSearchBtn.classList.remove('hidden');
            switchTab('search');
            performSearch(q);
        }

        function handleTabSearchInput(e) {
            const q = (e.target.value || '').trim();
            if (searchInput) searchInput.value = q;
            if (clearSearchBtn) clearSearchBtn.classList.toggle('hidden', q.length === 0);
            clearTimeout(searchTimeout);
            if (q.length > 0) {
                searchTimeout = setTimeout(() => performSearch(q), 350);
            }
        }

        function handleTabSearchKeypress(e) {
            if (e.key === 'Enter') {
                const q = (e.target.value || '').trim();
                if (!q) return;
                clearTimeout(searchTimeout);
                performSearch(q);
            }
        }

        function clearSearch() {
            if (!searchInput) return;
            searchInput.value = '';
            const tabInput = document.getElementById('tab-search-input');
            if (tabInput) tabInput.value = '';
            if (clearSearchBtn) clearSearchBtn.classList.add('hidden');
            searchInput.focus();
        }

        async function performSearch(query) {
            const loader = document.getElementById('search-loader');
            const grid = document.getElementById('search-results-grid');
            const empty = document.getElementById('search-empty');
            const heading = document.getElementById('search-heading');
            const subheading = document.getElementById('search-subheading');
            const statusWrap = document.getElementById('search-load-more-status');

            searchQueryCurrent = query;
            searchPageOffset = 0;
            searchExpansionIndex = 0;
            hasMoreSearch = true;
            isLoadingMoreSearch = false;
            searchResultsList = [];

            if (heading) heading.textContent = `Results for "${query}"`;
            if (subheading) subheading.textContent = 'Searching catalog...';
            if (grid) grid.innerHTML = '';
            if (empty) empty.classList.add('hidden');
            if (statusWrap) statusWrap.classList.add('hidden');
            if (loader) loader.classList.remove('hidden');

            const results = await fetchSongsFromAPI(query, 24, 0);
            if (loader) loader.classList.add('hidden');

            if (results.length) {
                searchResultsList = results;
                searchPageOffset = results.length;
                hasMoreSearch = true;
                if (subheading) subheading.textContent = `${results.length} songs found`;
                allLoadedSongs = results;
                currentPlaylist = results;
                if (grid) renderSongCards(results, grid);
                if (statusWrap) statusWrap.classList.remove('hidden');
                updateSearchStatusUI();
            } else {
                hasMoreSearch = false;
                if (subheading) subheading.textContent = '0 songs found';
                if (empty) empty.classList.remove('hidden');
            }
        }

        async function loadMoreSearchResults() {
            if (isLoadingMoreSearch || !hasMoreSearch || !searchQueryCurrent) return;
            isLoadingMoreSearch = true;
            updateSearchStatusUI();

            const existingIds = new Set(searchResultsList.map(s => s.id));
            let uniqueNew = [];

            const offsetSongs = await fetchSongsFromAPI(searchQueryCurrent, 24, searchPageOffset);
            searchPageOffset += 24;
            uniqueNew = offsetSongs.filter(s => !existingIds.has(s.id));

            while (uniqueNew.length === 0 && searchExpansionIndex < searchExpansionSuffixes.length) {
                const suffix = searchExpansionSuffixes[searchExpansionIndex++];
                if (!suffix) continue;
                const expandedQuery = `${searchQueryCurrent} ${suffix}`.trim();
                const expandedSongs = await fetchSongsFromAPI(expandedQuery, 20, 0);
                uniqueNew = expandedSongs.filter(s => !existingIds.has(s.id));
            }

            if (uniqueNew.length) {
                searchResultsList = [...searchResultsList, ...uniqueNew];
                currentPlaylist = searchResultsList;
                const grid = document.getElementById('search-results-grid');
                if (grid) appendSongCards(uniqueNew, searchResultsList, grid);
                const subheading = document.getElementById('search-subheading');
                if (subheading) subheading.textContent = `${searchResultsList.length} songs found`;
            } else {
                hasMoreSearch = false;
            }

            isLoadingMoreSearch = false;
            updateSearchStatusUI();
        }

        function updateSearchStatusUI() {
            const loader = document.getElementById('search-more-loader');
            const hint = document.getElementById('search-scroll-hint');
            if (!loader || !hint) return;
            loader.classList.toggle('hidden', !isLoadingMoreSearch);
            if (isLoadingMoreSearch) {
                hint.classList.add('hidden');
            } else {
                hint.classList.remove('hidden');
                hint.textContent = hasMoreSearch
                    ? 'Scroll down for more results'
                    : `Showing ${searchResultsList.length} results`;
            }
        }

        // --- Render Cards (Discover & Search) ---
        function buildSongCard(song, index, songs) {
            const isFav = savedLibrary.some(s => s.id === song.id);
            const encoded = encodeURIComponent(JSON.stringify(song));
            const desc = song.description || `${song.genre || 'Music'} • ${song.album || 'Single'}`;

            const card = document.createElement('div');
            card.className = 'group bg-brand-card hover:bg-brand-cardHover p-3 rounded-2xl transition-all duration-300 border border-white/5 hover:border-emerald-500/30 animate-slide-up flex flex-col cursor-pointer';
            card.innerHTML = `
                <div class="relative aspect-square rounded-xl overflow-hidden mb-3 bg-zinc-900">
                    <img src="${song.artwork}" onerror="this.src='https://placehold.co/300x300/121215/10b981?text=KP'" alt="${song.title}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <button onclick="event.stopPropagation(); toggleFavorite('${encoded}')" 
                        class="absolute top-2 right-2 w-8 h-8 rounded-full bg-black/60 backdrop-blur-md flex items-center justify-center transition-all ${isFav ? 'text-emerald-400 opacity-100' : 'text-white/80 opacity-0 group-hover:opacity-100 hover:text-emerald-400'}" title="Favorite Song">
                        <i class="${isFav ? 'fa-solid' : 'fa-regular'} fa-heart text-xs"></i>
                    </button>
                    <div class="absolute bottom-2 right-2 w-10 h-10 rounded-full bg-gradient-to-tr from-emerald-400 to-cyan-400 text-black flex items-center justify-center shadow-xl opacity-0 translate-y-2 group-hover:opacity-100 group-hover:translate-y-0 transition-all duration-300">
                        <i class="fa-solid fa-play ml-0.5 text-sm"></i>
                    </div>
                </div>
                <h4 class="font-semibold text-sm truncate text-white group-hover:text-emerald-400 transition-colors">${song.title}</h4>
                <p class="text-xs text-zinc-400 truncate mt-0.5">${song.artist}</p>
                <p class="text-[11px] text-zinc-500 line-clamp-2 mt-1.5 leading-snug">${desc}</p>
            `;
            card.addEventListener('click', () => playSong(song, songs, index));
            return card;
        }

        function renderSongCards(songs, container) {
            container.innerHTML = '';
            songs.forEach((song, index) => {
                container.appendChild(buildSongCard(song, index, songs));
            });
        }

        function appendSongCards(newSongs, fullList, container) {
            const startIdx = fullList.length - newSongs.length;
            newSongs.forEach((song, offset) => {
                container.appendChild(buildSongCard(song, startIdx + offset, fullList));
            });
        }

        // --- Render All Songs List ---
        async function refreshAllSongs() {
            allSongsTopicIndex = 0;
            hasMoreAllSongs = true;
            isLoadingMoreAllSongs = true;
            updateAllSongsStatusUI();

            const container = document.getElementById('all-songs-list');
            if (container) {
                container.innerHTML = `<div class="py-12 text-center text-zinc-400 text-sm">Loading songs...</div>`;
            }

            const fresh = await fetchSongsFromAPI(discoverTopics[0], 18);
            if (fresh.length) {
                const existingIds = new Set(allLoadedSongs.map(s => s.id));
                const merged = [...fresh, ...allLoadedSongs.filter(s => !existingIds.has(s.id))];
                allLoadedSongs = merged;
            }

            isLoadingMoreAllSongs = false;
            renderAllSongsUI();
            updateAllSongsStatusUI();
        }

        async function loadMoreAllSongs() {
            if (isLoadingMoreAllSongs || !hasMoreAllSongs) return;
            isLoadingMoreAllSongs = true;
            updateAllSongsStatusUI();

            allSongsTopicIndex = (allSongsTopicIndex + 1) % discoverTopics.length;
            const topic = discoverTopics[allSongsTopicIndex];
            const moreSongs = await fetchSongsFromAPI(topic, 14);
            const existingIds = new Set(allLoadedSongs.map(s => s.id));
            const uniqueNew = moreSongs.filter(s => !existingIds.has(s.id));

            if (uniqueNew.length) {
                allLoadedSongs = [...allLoadedSongs, ...uniqueNew];
                const container = document.getElementById('all-songs-list');
                if (container) {
                    const startIdx = allLoadedSongs.length - uniqueNew.length;
                    uniqueNew.forEach((song, offset) => {
                        renderRow(song, startIdx + offset, allLoadedSongs, container, 'all');
                    });
                }
            } else {
                hasMoreAllSongs = false;
            }

            isLoadingMoreAllSongs = false;
            updateAllSongsStatusUI();
        }

        function updateAllSongsStatusUI() {
            const loader = document.getElementById('allsongs-loader');
            const hint = document.getElementById('allsongs-scroll-hint');
            if (!loader || !hint) return;
            loader.classList.toggle('hidden', !isLoadingMoreAllSongs);
            if (isLoadingMoreAllSongs) {
                hint.classList.add('hidden');
            } else {
                hint.classList.remove('hidden');
                hint.textContent = hasMoreAllSongs
                    ? 'Scroll down for more songs'
                    : `Showing ${allLoadedSongs.length} songs`;
            }
        }

        function renderAllSongsUI() {
            const container = document.getElementById('all-songs-list');
            if (!container) return;
            container.innerHTML = '';
            if (!allLoadedSongs.length) {
                container.innerHTML = `<div class="py-12 text-center text-zinc-400 text-sm">Loading songs...</div>`;
                return;
            }
            allLoadedSongs.forEach((song, index) => renderRow(song, index, allLoadedSongs, container, 'all'));
            updateAllSongsStatusUI();
        }

        // --- Render Library (My Favorite Songs) ---
        function renderLibraryUI() {
            updateBadges();
            const list = document.getElementById('library-list');
            const empty = document.getElementById('library-empty');
            if (!list || !empty) return;
            list.innerHTML = '';
            if (savedLibrary.length === 0) {
                empty.classList.remove('hidden');
            } else {
                empty.classList.add('hidden');
                savedLibrary.forEach((song, idx) => renderRow(song, idx, savedLibrary, list, 'library'));
            }
            if (!favPickerSongs.length) {
                loadFavoritePickerSongs();
            } else {
                renderFavPickerList();
            }
        }

        async function loadFavoritePickerSongs(query = '') {
            const loader = document.getElementById('fav-picker-loader');
            const list = document.getElementById('fav-picker-list');
            if (loader) loader.classList.remove('hidden');
            const seeds = ['Bangla Hits', 'Romantic Pop', 'Lofi Beats', 'Arijit Singh', 'Top 50 Global'];
            favPickerTopicIndex = 0;
            hasMoreFavPicker = true;
            const term = query.trim() || seeds[0];
            const songs = await fetchSongsFromAPI(term, 18);
            if (loader) loader.classList.add('hidden');
            favPickerSongs = songs.length ? songs : allLoadedSongs;
            renderFavPickerList();
            updateFavPickerStatusUI();
            if (!favPickerSongs.length && list) {
                list.innerHTML = `<div class="py-6 text-center text-zinc-400 text-xs">No songs available right now.</div>`;
            }
        }

        async function loadMoreFavPickerSongs() {
            if (isLoadingMoreFavPicker || !hasMoreFavPicker) return;
            isLoadingMoreFavPicker = true;
            updateFavPickerStatusUI();

            const seeds = ['Bangla Hits', 'Romantic Pop', 'Lofi Beats', 'Arijit Singh', 'Top 50 Global', 'Acoustic Vibes'];
            favPickerTopicIndex += 1;
            if (favPickerTopicIndex >= seeds.length) {
                hasMoreFavPicker = false;
                isLoadingMoreFavPicker = false;
                updateFavPickerStatusUI();
                return;
            }

            const input = document.getElementById('fav-picker-search');
            const customQuery = input ? input.value.trim() : '';
            const topic = customQuery ? `${customQuery} ${seeds[favPickerTopicIndex]}` : seeds[favPickerTopicIndex];
            const moreSongs = await fetchSongsFromAPI(topic, 14);
            const existingIds = new Set(favPickerSongs.map(s => s.id));
            const uniqueNew = moreSongs.filter(s => !existingIds.has(s.id));

            if (uniqueNew.length) {
                favPickerSongs = [...favPickerSongs, ...uniqueNew];
                const container = document.getElementById('fav-picker-list');
                if (container) {
                    const startIdx = favPickerSongs.length - uniqueNew.length;
                    uniqueNew.forEach((song, offset) => {
                        renderRow(song, startIdx + offset, favPickerSongs, container, 'picker');
                    });
                }
            }

            if (favPickerTopicIndex >= seeds.length - 1) {
                hasMoreFavPicker = false;
            }

            isLoadingMoreFavPicker = false;
            updateFavPickerStatusUI();
        }

        function updateFavPickerStatusUI() {
            const loader = document.getElementById('fav-picker-more-loader');
            const hint = document.getElementById('fav-picker-scroll-hint');
            if (!loader || !hint) return;
            loader.classList.toggle('hidden', !isLoadingMoreFavPicker);
            if (isLoadingMoreFavPicker) {
                hint.classList.add('hidden');
            } else {
                hint.classList.remove('hidden');
                hint.textContent = hasMoreFavPicker
                    ? 'Scroll down for more songs'
                    : `Showing ${favPickerSongs.length} songs`;
            }
        }

        function handleFavPickerSearch(e) {
            const q = e.target.value || '';
            clearTimeout(favPickerSearchTimer);
            favPickerSearchTimer = setTimeout(() => {
                loadFavoritePickerSongs(q);
            }, 400);
        }

        function renderFavPickerList() {
            const container = document.getElementById('fav-picker-list');
            if (!container) return;
            container.innerHTML = '';
            favPickerSongs.forEach((song, idx) => renderRow(song, idx, favPickerSongs, container, 'picker'));
        }

        function renderRow(song, index, listRef, container, mode) {
            const isCurrent = currentTrack && currentTrack.id === song.id;
            const isFav = savedLibrary.some(s => s.id === song.id);
            const encoded = encodeURIComponent(JSON.stringify(song));
            const desc = song.description || `${song.genre || 'Music'} • ${song.album || 'Single'}`;

            const row = document.createElement('div');
            row.className = `group flex items-center gap-3 p-2.5 rounded-xl transition-all cursor-pointer border ${isCurrent ? 'bg-white/10 border-emerald-500/30' : 'bg-brand-card/50 border-white/5 hover:bg-white/10'}`;
            row.innerHTML = `
                <span class="w-6 text-center text-xs text-zinc-500 font-mono group-hover:hidden">${index + 1}</span>
                <button class="w-6 text-center text-emerald-400 hidden group-hover:block"><i class="fa-solid fa-play text-xs"></i></button>
                <img src="${song.artwork}" onerror="this.src='https://placehold.co/100x100/121215/10b981?text=KP'" class="w-11 h-11 rounded-lg object-cover shrink-0">
                <div class="flex-1 min-w-0">
                    <h4 class="text-sm font-semibold truncate ${isCurrent ? 'text-emerald-400' : 'text-white'}">${song.title}</h4>
                    <p class="text-xs text-zinc-400 truncate">${song.artist}</p>
                    <p class="text-[11px] text-zinc-500 truncate mt-0.5">${desc}</p>
                </div>
                <div class="flex items-center gap-1.5">
                    <button onclick="event.stopPropagation(); toggleFavorite('${encoded}')" class="p-2 rounded-full hover:bg-white/10 ${isFav ? 'text-emerald-400' : 'text-zinc-400'}" title="Favorite">
                        <i class="${isFav ? 'fa-solid' : 'fa-regular'} fa-heart text-sm"></i>
                    </button>
                    ${mode === 'picker' ? '' : `<button onclick="event.stopPropagation(); removeSong(${song.id}, '${mode}')" class="p-2 rounded-full text-zinc-500 hover:text-red-400 hover:bg-red-500/10 transition-all" title="Remove">
                        <i class="fa-solid fa-xmark text-sm"></i>
                    </button>`}
                </div>
            `;
            row.addEventListener('click', () => playSong(song, listRef, index));
            container.appendChild(row);
        }

        // --- Actions ---
        function toggleFavorite(encodedSong) {
            let song = encodedSong;
            if (typeof encodedSong === 'string') {
                try {
                    song = JSON.parse(decodeURIComponent(encodedSong));
                } catch (e) {
                    return;
                }
            }
            if (!song || song.id === undefined) return;
            const idx = savedLibrary.findIndex(s => s.id === song.id);
            if (idx > -1) {
                savedLibrary.splice(idx, 1);
                showToast('Removed from Favorites', 'fa-heart-crack text-zinc-300');
            } else {
                savedLibrary.unshift(song);
                showToast('Added to Favorites!', 'fa-heart text-emerald-400');
            }
            writeLibraryStorage(savedLibrary);
            refreshVisibleViews();
        }

        function removeSong(id, mode) {
            if (mode === 'library') {
                savedLibrary = savedLibrary.filter(s => s.id !== id);
                writeLibraryStorage(savedLibrary);
            } else {
                allLoadedSongs = allLoadedSongs.filter(s => s.id !== id);
            }
            showToast('Song removed', 'fa-trash text-red-400');
            refreshVisibleViews();
        }

        function clearEntireLibrary() {
            if (!savedLibrary.length) return;
            savedLibrary = [];
            writeLibraryStorage(savedLibrary);
            showToast('Favorites cleared', 'fa-trash text-red-400');
            refreshVisibleViews();
        }

        function toggleCurrentFavorite() { if (currentTrack) toggleFavorite(currentTrack); }

        function updateBadges() {
            const favCount = document.getElementById('sidebar-fav-count');
            const libText = document.getElementById('library-count-text');
            if (favCount) favCount.textContent = savedLibrary.length;
            if (libText) libText.textContent = `${savedLibrary.length} songs saved`;
        }

        function handlePlayerBarClick(e) {
            if (e.target.closest('button') || e.target.closest('input')) return;
            openFullPlayer();
        }

        function openFullPlayer() {
            if (!currentTrack) return;
            const modal = document.getElementById('full-player-modal');
            if (!modal) return;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            syncFullPlayerUI();
        }

        function closeFullPlayer() {
            const modal = document.getElementById('full-player-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function syncFullPlayerUI() {
            if (!currentTrack) return;
            const art = document.getElementById('fp-art');
            const title = document.getElementById('fp-title');
            const artist = document.getElementById('fp-artist');
            const btn = document.getElementById('fp-play-btn');
            if (art) art.src = currentTrack.artwork;
            if (title) title.textContent = currentTrack.title;
            if (artist) artist.textContent = currentTrack.artist;
            if (btn) btn.innerHTML = isPlaying ? '<i class="fa-solid fa-pause"></i>' : '<i class="fa-solid fa-play ml-0.5"></i>';
        }

        function updatePlayerActionButtons() {
            if (!currentTrack) return;
            const btn = document.getElementById('player-fav-btn');
            if (!btn) return;
            const isFav = savedLibrary.some(s => s.id === currentTrack.id);
            btn.innerHTML = `<i class="${isFav ? 'fa-solid text-emerald-400' : 'fa-regular'} fa-heart text-base"></i>`;
        }

        function refreshVisibleViews() {
            updateBadges();
            updatePlayerActionButtons();
            const libView = document.getElementById('view-library');
            if (libView && !libView.classList.contains('hidden')) {
                const list = document.getElementById('library-list');
                const empty = document.getElementById('library-empty');
                if (list && empty) {
                    list.innerHTML = '';
                    if (savedLibrary.length === 0) {
                        empty.classList.remove('hidden');
                    } else {
                        empty.classList.add('hidden');
                        savedLibrary.forEach((song, idx) => renderRow(song, idx, savedLibrary, list, 'library'));
                    }
                }
                renderFavPickerList();
            }
            const allView = document.getElementById('view-allsongs');
            if (allView && !allView.classList.contains('hidden')) renderAllSongsUI();
        }

        // --- Audio Engine ---
        function playSong(song, playlist, index) {
            if (!song || !audio) return;
            currentTrack = song;
            currentPlaylist = playlist || currentPlaylist;
            currentTrackIndex = index;

            const bottomPlayer = document.getElementById('bottom-player');
            const openFpBtn = document.getElementById('open-full-player-btn');
            if (bottomPlayer) {
                bottomPlayer.classList.remove('translate-y-full', 'opacity-0', 'pointer-events-none');
                if (window.innerWidth < 768) {
                    bottomPlayer.style.bottom = '56px';
                }
            }
            if (openFpBtn) {
                openFpBtn.classList.remove('hidden');
                openFpBtn.classList.add('flex');
            }

            const tEl = document.getElementById('player-title');
            const aEl = document.getElementById('player-artist');
            if (tEl) tEl.textContent = song.title;
            if (aEl) aEl.textContent = song.artist;
            if (playerArt) playerArt.src = song.artwork;
            updatePlayerActionButtons();

            audio.src = song.previewUrl;
            audio.play().then(() => {
                isPlaying = true;
                updatePlayButtonUI();
                updateMediaSession(song);
                setMediaPlaybackState('playing');
                updateMediaPosition();
            }).catch(() => {});
        }

        // --- Background Playback & Lock Screen Controls (Media Session API) ---
        function setMediaPlaybackState(state) {
            if ('mediaSession' in navigator) {
                try {
                    navigator.mediaSession.playbackState = state;
                } catch (e) {}
            }
        }

        function updateMediaSession(song) {
            if ('mediaSession' in navigator && typeof MediaMetadata !== 'undefined') {
                const artUrl = song.artwork || 'https://placehold.co/512x512/121215/10b981?text=KovraPulse';
                try {
                    navigator.mediaSession.metadata = new MediaMetadata({
                        title: song.title || 'Unknown Track',
                        artist: song.artist || 'KovraPulse',
                        album: song.album || 'KovraPulse Audio',
                        artwork: [
                            { src: artUrl, sizes: '96x96', type: 'image/jpeg' },
                            { src: artUrl, sizes: '256x256', type: 'image/jpeg' },
                            { src: artUrl, sizes: '512x512', type: 'image/jpeg' }
                        ]
                    });
                } catch (e) {}
            }
        }

        function updateMediaPosition() {
            if ('mediaSession' in navigator && 'setPositionState' in navigator.mediaSession && audio && audio.duration && !isNaN(audio.duration)) {
                try {
                    navigator.mediaSession.setPositionState({
                        duration: audio.duration,
                        playbackRate: audio.playbackRate || 1,
                        position: Math.min(audio.currentTime || 0, audio.duration)
                    });
                } catch (e) {}
            }
        }

        document.addEventListener('visibilitychange', () => {
            if (!currentTrack || !audio) return;
            if (document.hidden && isPlaying && audio.paused) {
                audio.play().then(() => {
                    setMediaPlaybackState('playing');
                    updateMediaPosition();
                }).catch(() => {});
            } else if (!document.hidden) {
                isPlaying = !audio.paused;
                updatePlayButtonUI();
                setMediaPlaybackState(isPlaying ? 'playing' : 'paused');
                updateMediaPosition();
            }
        });

        if (audio) {
            audio.addEventListener('play', () => {
                isPlaying = true;
                updatePlayButtonUI();
                setMediaPlaybackState('playing');
            });

            audio.addEventListener('pause', () => {
                isPlaying = false;
                updatePlayButtonUI();
                setMediaPlaybackState('paused');
            });

            audio.addEventListener('loadedmetadata', () => {
                updateMediaPosition();
            });

            audio.addEventListener('timeupdate', () => {
                if (!audio.duration) return;
                const pct = (audio.currentTime / audio.duration) * 100;
                if (progressBar) progressBar.value = pct;
                if (currentTimeEl) currentTimeEl.textContent = formatTime(audio.currentTime);
                if (totalDurationEl) totalDurationEl.textContent = formatTime(audio.duration);
                const fpBar = document.getElementById('fp-progress-bar');
                if (fpBar) fpBar.value = pct;
                const fpCur = document.getElementById('fp-current-time');
                const fpTot = document.getElementById('fp-total-duration');
                if (fpCur) fpCur.textContent = formatTime(audio.currentTime);
                if (fpTot) fpTot.textContent = formatTime(audio.duration);
                updateMediaPosition();
            });

            audio.addEventListener('ended', () => playNext());

            audio.addEventListener('error', () => {
                isPlaying = false;
                updatePlayButtonUI();
                setMediaPlaybackState('none');
                showToast('Unable to play this track right now.', 'fa-triangle-exclamation text-amber-400');
            });
        }

        if ('mediaSession' in navigator) {
            try {
                navigator.mediaSession.setActionHandler('play', () => {
                    if (currentTrack && audio) audio.play().catch(() => {});
                });
                navigator.mediaSession.setActionHandler('pause', () => {
                    if (audio) audio.pause();
                });
                navigator.mediaSession.setActionHandler('previoustrack', () => playPrev());
                navigator.mediaSession.setActionHandler('nexttrack', () => playNext());
            } catch (e) {}
        }

        let toastTimer = null;
        function showToast(message, iconClass = 'fa-circle-check text-emerald-400') {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-msg');
            const iconEl = document.getElementById('toast-icon');
            if (!toast || !msgEl || !iconEl) return;

            msgEl.textContent = message;
            iconEl.className = `fa-solid ${iconClass}`;
            toast.classList.remove('translate-x-full', 'opacity-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('translate-x-full', 'opacity-0');
            }, 2500);
        }

        function togglePlay() {
            if (!currentTrack || !audio) return;
            if (isPlaying) {
                audio.pause();
                isPlaying = false;
            } else {
                audio.play().catch(() => {});
                isPlaying = true;
            }
            updatePlayButtonUI();
        }

        function playNext() {
            if (!currentPlaylist.length) return;
            const nextIdx = (currentTrackIndex + 1) % currentPlaylist.length;
            playSong(currentPlaylist[nextIdx], currentPlaylist, nextIdx);
        }

        function playPrev() {
            if (!currentPlaylist.length) return;
            const prevIdx = (currentTrackIndex - 1 + currentPlaylist.length) % currentPlaylist.length;
            playSong(currentPlaylist[prevIdx], currentPlaylist, prevIdx);
        }

        function formatTime(sec) {
            if (isNaN(sec)) return '0:00';
            const m = Math.floor(sec / 60);
            const s = Math.floor(sec % 60);
            return `${m}:${s < 10 ? '0' : ''}${s}`;
        }

        if (progressBar && audio) {
            progressBar.addEventListener('input', () => {
                if (!audio.duration) return;
                audio.currentTime = (progressBar.value / 100) * audio.duration;
            });
        }

        function updatePlayButtonUI() {
            if (playPauseBtn) {
                playPauseBtn.innerHTML = isPlaying ? '<i class="fa-solid fa-pause"></i>' : '<i class="fa-solid fa-play ml-0.5"></i>';
            }
            if (playerEq) {
                playerEq.classList.toggle('hidden', !isPlaying);
                playerEq.classList.toggle('flex', isPlaying);
            }
            const fpPlayBtn = document.getElementById('fp-play-btn');
            if (fpPlayBtn) fpPlayBtn.innerHTML = isPlaying ? '<i class="fa-solid fa-pause"></i>' : '<i class="fa-solid fa-play ml-0.5"></i>';
            const fpModal = document.getElementById('full-player-modal');
            if (fpModal && !fpModal.classList.contains('hidden')) {
                syncFullPlayerUI();
            }
        }

        function setDynamicGreeting() {
            const h = new Date().getHours();
            const el = document.getElementById('greeting-text');
            if (!el) return;
            if (h < 12) el.textContent = 'Good Morning!';
            else if (h < 18) el.textContent = 'Good Afternoon!';
            else el.textContent = 'Good Evening!';
        }

        function switchTab(tab) {
            const views = ['home', 'allsongs', 'search', 'library'];
            views.forEach(v => {
                const section = document.getElementById(`view-${v}`);
                if (section) section.classList.toggle('hidden', v !== tab);
                const navBtn = document.getElementById(`nav-${v}`);
                if (navBtn) {
                    navBtn.classList.toggle('bg-white/10', v === tab);
                    navBtn.classList.toggle('text-white', v === tab);
                    navBtn.classList.toggle('text-zinc-400', v !== tab);
                }
                const mobBtn = document.getElementById(`mob-nav-${v}`);
                if (mobBtn) {
                    mobBtn.classList.toggle('text-emerald-400', v === tab);
                    mobBtn.classList.toggle('text-zinc-400', v !== tab);
                }
            });
            if (tab === 'allsongs') renderAllSongsUI();
            if (tab === 'library') renderLibraryUI();
            const mainScroll = document.getElementById('main-scroll');
            if (mainScroll) mainScroll.scrollTop = 0;
        }

        async function fetchSongsFromAPI(query, limit = 20, offset = 0) {
            try {
                const safeOffset = Math.max(0, Number(offset) || 0);
                const url = `https://itunes.apple.com/search?term=${encodeURIComponent(query)}&media=music&entity=song&limit=${limit}&offset=${safeOffset}`;
                const res = await fetch(url);
                const data = await res.json();
                return (data.results || [])
                    .filter(item => item.previewUrl)
                    .map(item => ({
                        id: item.trackId,
                        title: item.trackName,
                        artist: item.artistName,
                        album: item.collectionName || 'Single',
                        genre: item.primaryGenreName || 'Music',
                        description: `${item.primaryGenreName || 'Music'} • ${item.collectionName || 'Single'} (${Math.max(1, Math.round((item.trackTimeMillis || 30000) / 60000))}m preview)`,
                        artwork: (item.artworkUrl100 || '').replace('100x100bb', '400x400bb'),
                        previewUrl: item.previewUrl
                    }));
            } catch (err) {
                console.error('Fetch error:', err);
                showToast('Could not load songs. Check internet.', 'fa-triangle-exclamation text-amber-400');
                return [];
            }
        }
    </script>
</body>
</html>
```
