<!DOCTYPE html>
<html lang="en" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>John Maenard Adriano | Character Designer & Visual Development</title>
    
    <!-- Google Fonts: Plus Jakarta Sans (Clean UI) + Syne (Editorial Display) + JetBrains Mono (Hex/Specs) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Syne:wght@600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Tailwind Custom Configuration -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
                        display: ['"Syne"', 'system-ui', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        studio: {
                            darkBg: '#0e0f12',
                            darkCard: '#16181d',
                            darkElevated: '#1e2128',
                            darkBorder: '#282c36',
                            lightBg: '#f7f6f2',
                            lightCard: '#ffffff',
                            lightElevated: '#efede7',
                            lightBorder: '#e2dfd7',
                            amber: '#f5a623',
                            coral: '#ff5e5b'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom subtle scrollbar & gallery frame polish */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(156, 163, 175, 0.3);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(245, 166, 35, 0.6);
        }
        .art-grid-pattern {
            background-image: radial-gradient(rgba(255, 255, 255, 0.06) 1px, transparent 1px);
            background-size: 20px 20px;
        }
        html:not(.dark) .art-grid-pattern {
            background-image: radial-gradient(rgba(14, 15, 18, 0.07) 1px, transparent 1px);
            background-size: 20px 20px;
        }
    </style>
</head>
<body class="bg-studio-lightBg text-slate-900 dark:bg-studio-darkBg dark:text-slate-100 transition-colors duration-300 antialiased selection:bg-studio-amber selection:text-studio-darkBg">

    <!-- =====================================================================
         1. STICKY NAVIGATION BAR
         ===================================================================== -->
    <header class="sticky top-0 z-40 backdrop-blur-xl bg-studio-lightBg/85 dark:bg-studio-darkBg/85 border-b border-studio-lightBorder dark:border-studio-darkBorder transition-colors duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
            <!-- Artist Monogram & Name -->
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-studio-amber to-studio-coral flex items-center justify-center text-studio-darkBg font-display font-extrabold text-lg tracking-tighter shadow-md group-hover:scale-105 transition-transform">
                    <span id="nav-monogram">SV</span>
                </div>
                <div class="flex flex-col">
                    <span id="nav-artist-name" class="font-display font-bold text-base sm:text-lg tracking-tight leading-none">Sora Vance</span>
                    <span class="font-mono text-[11px] uppercase tracking-widest text-slate-500 dark:text-slate-400 mt-0.5">Character Artbook</span>
                </div>
            </a>

            <!-- Desktop Section Links -->
            <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600 dark:text-slate-400">
                <a href="#gallery" class="hover:text-studio-amber transition-colors">Character Gallery</a>
                <a href="#pipeline" class="hover:text-studio-amber transition-colors">Process & Turnarounds</a>
                <a href="#about" class="hover:text-studio-amber transition-colors">About & Tools</a>
                <a href="#contact" class="hover:text-studio-amber transition-colors">Commissions / Contact</a>
            </nav>

            <!-- Right Actions: Status Pill + Gallery Theme Toggle -->
            <div class="flex items-center gap-3">
                <a href="#contact" class="hidden sm:inline-flex items-center gap-2 px-3 py-1.5 rounded-full text-xs font-mono font-medium bg-emerald-500/10 text-emerald-700 dark:text-emerald-400 border border-emerald-500/25 hover:bg-emerald-500/20 transition-colors">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                    <span id="nav-status-text">Studio / Freelance: Open</span>
                </a>

                <button id="theme-toggle" aria-label="Toggle Light/Dark Gallery Mode" class="p-2.5 rounded-xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder text-slate-700 dark:text-slate-300 hover:border-studio-amber dark:hover:border-studio-amber transition-all cursor-pointer" title="Switch Gallery Lighting">
                    <i id="theme-icon" class="fa-solid fa-sun text-sm text-studio-amber"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         2. HERO / ARTIST SHOWCASE & FEATURED CHARACTER SPOTLIGHT
         ===================================================================== -->
    <section class="relative overflow-hidden border-b border-studio-lightBorder dark:border-studio-darkBorder art-grid-pattern">
        <!-- Ambient Radial Glow -->
        <div class="pointer-events-none absolute -top-32 -right-32 w-96 h-96 rounded-full bg-studio-amber/10 blur-3xl"></div>
        <div class="pointer-events-none absolute -bottom-32 -left-32 w-96 h-96 rounded-full bg-studio-coral/10 blur-3xl"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20 lg:py-24">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Left Column: Artist Bio, Tags & Links (7 cols) -->
                <div class="lg:col-span-7 space-y-7">
                    <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full text-xs font-mono uppercase tracking-wider bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder text-studio-amber shadow-xs">
                        <i class="fa-solid fa-wand-magic-sparkles"></i>
                        <span id="hero-role">Senior Character Designer & Visual Development Artist</span>
                    </div>

                    <h1 class="font-display font-extrabold text-4xl sm:text-5xl lg:text-6xl tracking-tight leading-[1.08]">
                        Crafting Iconic <span class="text-transparent bg-clip-text bg-gradient-to-r from-studio-amber via-orange-400 to-studio-coral">Silhouettes</span> & Living Worlds.
                    </h1>

                    <p id="hero-bio" class="text-base sm:text-lg text-slate-600 dark:text-slate-300 leading-relaxed max-w-2xl">
                        I design memorable heroes, stylized creatures, and production-ready orthographic turnarounds for AAA games, indie animation, and tabletop worlds. Focused on readable shape language, storytelling costumes, and expressive acting.
                    </p>

                    <!-- Specialization Tags -->
                    <div id="hero-specializations" class="flex flex-wrap gap-2">
                        <!-- Injected by JS -->
                    </div>

                    <!-- Social & Portfolio Links -->
                    <div class="flex flex-wrap items-center gap-3 pt-2">
                        <a href="#gallery" class="inline-flex items-center gap-2.5 px-6 py-3 rounded-xl font-semibold text-sm bg-gradient-to-r from-studio-amber to-orange-500 text-studio-darkBg hover:brightness-110 transition-all shadow-lg shadow-studio-amber/20">
                            <span>Explore Artbook</span>
                            <i class="fa-solid fa-arrow-down text-xs"></i>
                        </a>
                        <a id="social-artstation" href="https://www.artstation.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl font-medium text-sm bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber transition-all">
                            <i class="fa-brands fa-artstation text-sky-500"></i>
                            <span>ArtStation</span>
                        </a>
                        <a id="social-github" href="https://github.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-4 py-3 rounded-xl font-medium text-sm bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber transition-all">
                            <i class="fa-brands fa-github"></i>
                            <span>GitHub</span>
                        </a>
                        <a id="social-instagram" href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="p-3 rounded-xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber transition-all" aria-label="Instagram">
                            <i class="fa-brands fa-instagram text-pink-500"></i>
                        </a>
                        <a id="social-linkedin" href="https://linkedin.com" target="_blank" rel="noopener noreferrer" class="p-3 rounded-xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber transition-all" aria-label="LinkedIn">
                            <i class="fa-brands fa-linkedin text-blue-500"></i>
                        </a>
                    </div>
                </div>

                <!-- Right Column: Featured Hero Character Spotlight Card (5 cols) -->
                <div class="lg:col-span-5">
                    <div id="hero-spotlight-card" onclick="openCharacterModal('kaelen')" class="group relative rounded-3xl overflow-hidden bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder shadow-2xl cursor-pointer transition-all duration-500 hover:-translate-y-1.5 hover:border-studio-amber/60">
                        <!-- Top Artbook Plate Header -->
                        <div class="flex items-center justify-between px-5 py-3.5 bg-[#121418] border-b border-studio-darkBorder text-xs font-mono text-slate-400">
                            <span class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-studio-amber"></span>
                                PLATE 00 // HERO SPOTLIGHT
                            </span>
                            <span class="text-studio-amber group-hover:underline">Inspect Sheet &rarr;</span>
                        </div>

                        <!-- Artwork Container (Custom SVG Concept Illustration out-of-the-box) -->
                        <div id="hero-spotlight-art" class="relative aspect-[4/5] w-full bg-[#13161f] overflow-hidden">
                            <!-- Injected via JS from featured character -->
                        </div>

                        <!-- Bottom Character Caption Overlay -->
                        <div class="absolute inset-x-0 bottom-0 p-6 bg-gradient-to-t from-[#0b0c0f] via-[#0b0c0f]/90 to-transparent text-white">
                            <div class="flex items-end justify-between gap-4">
                                <div>
                                    <span class="font-mono text-[11px] uppercase tracking-widest text-studio-amber">Project: Cinder Crown</span>
                                    <h2 class="font-display font-bold text-2xl mt-0.5">Kaelen, The Solar Warden</h2>
                                    <p class="text-xs text-slate-300 mt-1">Stylized Action-RPG &bull; Key Art & Turnaround</p>
                                </div>
                                <span class="w-10 h-10 rounded-full bg-white/10 backdrop-blur-md flex items-center justify-center group-hover:bg-studio-amber group-hover:text-studio-darkBg transition-colors shrink-0">
                                    <i class="fa-solid fa-expand text-sm"></i>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- =====================================================================
         3. FILTERABLE CHARACTER DESIGN GALLERY
         ===================================================================== -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 space-y-28">
        
        <section id="gallery" class="space-y-8">
            <!-- Section Header & Category Filter Pills -->
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6">
                <div class="space-y-2">
                    <span class="font-mono text-xs uppercase tracking-widest text-studio-amber">01 // Curated Works</span>
                    <h2 class="font-display font-bold text-3xl sm:text-4xl tracking-tight">Character Design Gallery</h2>
                    <p class="text-sm sm:text-base text-slate-600 dark:text-slate-400">
                        Select any character plate to inspect orthographic turnarounds, expression sheets, and design rationale.
                    </p>
                </div>

                <!-- Filter Pills -->
                <div id="category-filters" class="flex flex-wrap gap-2" role="tablist" aria-label="Character Categories">
                    <!-- Filter buttons generated via JS -->
                </div>
            </div>

            <!-- Toast Notification for Hex Color Copy (Replaces alert()) -->
            <div id="hex-toast" class="fixed bottom-6 right-6 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300 flex items-center gap-3 px-4 py-3 rounded-2xl bg-studio-darkElevated text-white border border-studio-darkBorder shadow-2xl text-sm font-mono">
                <span id="hex-toast-swatch" class="w-4 h-4 rounded-full border border-white/30"></span>
                <span id="hex-toast-text">Copied #F5A623 to clipboard</span>
            </div>

            <!-- Responsive 3-Column Art Card Grid -->
            <div id="character-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7">
                <!-- Character cards injected by JavaScript -->
            </div>
        </section>

        <!-- =====================================================================
             5. PIPELINE, TOOLS & EXPERIENCE SECTION
             ===================================================================== -->
        <section id="pipeline" class="space-y-12 pt-6 border-t border-studio-lightBorder dark:border-studio-darkBorder">
            <div class="max-w-2xl space-y-2">
                <span class="font-mono text-xs uppercase tracking-widest text-studio-amber">02 // Visual Development</span>
                <h2 class="font-display font-bold text-3xl sm:text-4xl tracking-tight">Production Pipeline & Workflow</h2>
                <p class="text-sm sm:text-base text-slate-600 dark:text-slate-400">
                    From early thumbnail silhouettes to 3D-ready orthographic sheets and expression breakdowns.
                </p>
            </div>

            <!-- 4-Step Pipeline Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <div class="p-6 rounded-2xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder space-y-4">
                    <div class="flex items-center justify-between">
                        <span class="font-mono text-xs font-bold px-2.5 py-1 rounded-lg bg-studio-amber/15 text-studio-amber">STEP 01</span>
                        <i class="fa-solid fa-shapes text-slate-400"></i>
                    </div>
                    <h3 class="font-display font-bold text-lg">Silhouette Exploration</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        20–40 rapid black-and-white shape thumbnails testing primary, secondary, and tertiary massing so characters read instantly at gameplay distance.
                    </p>
                </div>

                <div class="p-6 rounded-2xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder space-y-4">
                    <div class="flex items-center justify-between">
                        <span class="font-mono text-xs font-bold px-2.5 py-1 rounded-lg bg-studio-coral/15 text-studio-coral">STEP 02</span>
                        <i class="fa-solid fa-swatchbook text-slate-400"></i>
                    </div>
                    <h3 class="font-display font-bold text-lg">Value & Color Keys</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Establishing 60-30-10 color harmony, focal contrast around the face/weapon, and material callouts (brushed brass, weathered linen, emissive energy).
                    </p>
                </div>

                <div class="p-6 rounded-2xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder space-y-4">
                    <div class="flex items-center justify-between">
                        <span class="font-mono text-xs font-bold px-2.5 py-1 rounded-lg bg-sky-500/15 text-sky-500">STEP 03</span>
                        <i class="fa-solid fa-compass-drafting text-slate-400"></i>
                    </div>
                    <h3 class="font-display font-bold text-lg">Orthographic Turnarounds</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Clean Front, 3/4, Side, and Back architectural elevations with un-occluded layering notes for 3D character modelers and riggers.
                    </p>
                </div>

                <div class="p-6 rounded-2xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder space-y-4">
                    <div class="flex items-center justify-between">
                        <span class="font-mono text-xs font-bold px-2.5 py-1 rounded-lg bg-emerald-500/15 text-emerald-500">STEP 04</span>
                        <i class="fa-regular fa-face-smile-beam text-slate-400"></i>
                    </div>
                    <h3 class="font-display font-bold text-lg">Expressions & Prop Callouts</h3>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                        Acting facial sheets, dynamic gesture poses, and exploded mechanical diagrams of signature weapons, backpacks, or companions.
                    </p>
                </div>
            </div>

            <!-- About & Studio Toolkit Split -->
            <div id="about" class="grid grid-cols-1 lg:grid-cols-12 gap-8 p-7 sm:p-9 rounded-3xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder">
                <div class="lg:col-span-6 space-y-4">
                    <span class="font-mono text-xs uppercase tracking-widest text-studio-amber">03 // Studio Background</span>
                    <h3 class="font-display font-bold text-2xl">About the Artist</h3>
                    <p class="text-sm sm:text-base text-slate-600 dark:text-slate-300 leading-relaxed">
                        With over 6 years of experience collaborating with indie game studios, animation teams, and tabletop publishers, I bridge narrative worldbuilding with practical 2D/3D production pipelines.
                    </p>
                    <div class="grid grid-cols-3 gap-4 pt-2">
                        <div>
                            <div class="font-display font-extrabold text-2xl text-studio-amber">45+</div>
                            <div class="text-xs text-slate-500 dark:text-slate-400">Shipped Characters</div>
                        </div>
                        <div>
                            <div class="font-display font-extrabold text-2xl text-studio-coral">12</div>
                            <div class="text-xs text-slate-500 dark:text-slate-400">Game & IP Titles</div>
                        </div>
                        <div>
                            <div class="font-display font-extrabold text-2xl text-sky-500">6+ Yrs</div>
                            <div class="text-xs text-slate-500 dark:text-slate-400">VisDev Experience</div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-6 space-y-4">
                    <span class="font-mono text-xs uppercase tracking-widest text-studio-amber">Software & Pipeline Tools</span>
                    <h3 class="font-display font-bold text-2xl">Creative & 3D Blockout Suite</h3>
                    <div id="tools-grid" class="flex flex-wrap gap-2.5 pt-1">
                        <!-- Tools injected by JS -->
                    </div>
                </div>
            </div>
        </section>

        <!-- =====================================================================
             6. CONTACT & COMMISSION / STUDIO INQUIRY SECTION
             ===================================================================== -->
        <section id="contact" class="rounded-3xl p-8 sm:p-12 bg-gradient-to-br from-studio-darkCard via-[#181b22] to-[#1f1a18] text-white border border-studio-darkBorder relative overflow-hidden">
            <div class="pointer-events-none absolute -right-20 -bottom-20 w-80 h-80 rounded-full bg-studio-amber/15 blur-3xl"></div>
            
            <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-8">
                <div class="space-y-3 max-w-xl">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-mono bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        <span id="contact-availability">Booking Q1/Q2 Studio Contracts & Character Commissions</span>
                    </div>
                    <h2 class="font-display font-bold text-3xl sm:text-4xl">Let's Bring Your Cast to Life.</h2>
                    <p class="text-sm sm:text-base text-slate-300 leading-relaxed">
                        Available for full-time remote character design roles, freelance concept art packages, key character illustrations, and IP visual development.
                    </p>
                </div>

                <div class="flex flex-col sm:flex-row lg:flex-col gap-3 shrink-0">
                    <button id="copy-email-btn" class="inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-xl font-semibold text-sm bg-studio-amber text-studio-darkBg hover:brightness-110 transition-all cursor-pointer shadow-lg shadow-studio-amber/20">
                        <i class="fa-regular fa-copy"></i>
                        <span id="copy-email-label">sora.vance.art@example.com</span>
                    </button>
                    <a id="contact-artstation" href="https://www.artstation.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl font-medium text-sm bg-white/10 hover:bg-white/15 border border-white/15 transition-all">
                        <i class="fa-brands fa-artstation text-sky-400"></i>
                        <span>Message on ArtStation</span>
                    </a>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="border-t border-studio-lightBorder dark:border-studio-darkBorder py-8 text-xs font-mono text-slate-500 dark:text-slate-400">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div>&copy; <span id="footer-year"></span> <span id="footer-artist">Sora Vance</span>. All Character Designs & IP Concepts Reserved.</div>
            <div class="flex items-center gap-5">
                <a href="#gallery" class="hover:text-studio-amber transition-colors">Gallery</a>
                <a href="#pipeline" class="hover:text-studio-amber transition-colors">Pipeline</a>
                <a href="https://pages.github.com" target="_blank" rel="noopener noreferrer" class="hover:text-studio-amber transition-colors">Hosted on GitHub Pages</a>
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         4. INTERACTIVE CHARACTER SHEET LIGHTBOX MODAL
         ===================================================================== -->
    <div id="character-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/85 backdrop-blur-md" role="dialog" aria-modal="true" aria-labelledby="modal-character-name">
        <div class="relative w-full max-w-6xl max-h-[92vh] flex flex-col rounded-3xl bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder shadow-2xl overflow-hidden">
            
            <!-- Modal Top Header -->
            <div class="flex items-center justify-between px-5 sm:px-7 py-4 border-b border-studio-lightBorder dark:border-studio-darkBorder bg-studio-lightElevated/60 dark:bg-studio-darkElevated/60">
                <div class="flex items-center gap-3 min-w-0">
                    <span id="modal-project-badge" class="px-2.5 py-1 rounded-lg font-mono text-xs bg-studio-amber/15 text-studio-amber font-semibold shrink-0">PROJECT</span>
                    <h3 id="modal-character-name" class="font-display font-bold text-lg sm:text-xl truncate">Character Name</h3>
                    <span id="modal-character-role" class="hidden sm:inline text-xs font-mono text-slate-500 dark:text-slate-400 truncate">&bull; Archetype</span>
                </div>

                <!-- Prev / Next / Close Controls -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="modal-prev-btn" aria-label="Previous Character" title="Previous (Left Arrow)" class="w-9 h-9 rounded-xl border border-studio-lightBorder dark:border-studio-darkBorder flex items-center justify-center hover:border-studio-amber transition-colors cursor-pointer">
                        <i class="fa-solid fa-chevron-left text-xs"></i>
                    </button>
                    <button id="modal-next-btn" aria-label="Next Character" title="Next (Right Arrow)" class="w-9 h-9 rounded-xl border border-studio-lightBorder dark:border-studio-darkBorder flex items-center justify-center hover:border-studio-amber transition-colors cursor-pointer">
                        <i class="fa-solid fa-chevron-right text-xs"></i>
                    </button>
                    <button id="modal-close-btn" aria-label="Close Inspector" title="Close (Esc)" class="w-9 h-9 rounded-xl bg-studio-coral/15 text-studio-coral hover:bg-studio-coral hover:text-white flex items-center justify-center transition-colors ml-1 cursor-pointer">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>
            </div>

            <!-- Modal Tab Bar -->
            <div class="flex items-center gap-1.5 px-5 sm:px-7 py-2.5 border-b border-studio-lightBorder dark:border-studio-darkBorder overflow-x-auto bg-studio-lightBg/50 dark:bg-studio-darkBg/50">
                <button data-tab="render" class="modal-tab-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all cursor-pointer">
                    <i class="fa-solid fa-paintbrush mr-1.5"></i>Full Render
                </button>
                <button data-tab="turnaround" class="modal-tab-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all cursor-pointer">
                    <i class="fa-solid fa-ruler-combined mr-1.5"></i>Turnaround & Orthographics
                </button>
                <button data-tab="expressions" class="modal-tab-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all cursor-pointer">
                    <i class="fa-regular fa-face-laugh-beam mr-1.5"></i>Expressions & Poses
                </button>
                <button data-tab="lore" class="modal-tab-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all cursor-pointer">
                    <i class="fa-solid fa-scroll mr-1.5"></i>Lore & Design Notes
                </button>
            </div>

            <!-- Modal Body (Scrollable) -->
            <div class="flex-1 overflow-y-auto grid grid-cols-1 lg:grid-cols-12">
                <!-- Left Visual Canvas / Artwork Stage (7 cols) -->
                <div id="modal-visual-stage" class="lg:col-span-7 bg-[#111318] flex items-center justify-center p-4 sm:p-8 min-h-[340px] sm:min-h-[460px] border-b lg:border-b-0 lg:border-r border-studio-lightBorder dark:border-studio-darkBorder">
                    <!-- Dynamic Tab Visual Content Injected Here -->
                </div>

                <!-- Right Design Breakdown & Metadata Panel (5 cols) -->
                <div class="lg:col-span-5 p-6 sm:p-7 space-y-6">
                    <div>
                        <span class="font-mono text-[11px] uppercase tracking-widest text-studio-amber">Character Brief</span>
                        <p id="modal-lore-summary" class="text-sm text-slate-600 dark:text-slate-300 leading-relaxed mt-1.5"></p>
                    </div>

                    <!-- Interactive Color Palette Swatches -->
                    <div class="space-y-2.5">
                        <div class="flex items-center justify-between">
                            <span class="font-mono text-[11px] uppercase tracking-widest text-slate-500 dark:text-slate-400">Color Script (Click to Copy Hex)</span>
                        </div>
                        <div id="modal-palette-swatches" class="grid grid-cols-4 gap-2">
                            <!-- Swatches injected by JS -->
                        </div>
                    </div>

                    <!-- Design Notes Accordion / Cards -->
                    <div class="space-y-3 pt-2 border-t border-studio-lightBorder dark:border-studio-darkBorder">
                        <div>
                            <h4 class="text-xs font-mono uppercase tracking-wider text-studio-amber">Silhouette & Shape Language</h4>
                            <p id="modal-note-silhouette" class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 leading-relaxed"></p>
                        </div>
                        <div>
                            <h4 class="text-xs font-mono uppercase tracking-wider text-studio-coral">Costume & Material Breakdown</h4>
                            <p id="modal-note-costume" class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 mt-1 leading-relaxed"></p>
                        </div>
                    </div>

                    <!-- Tools Used Badges -->
                    <div class="pt-2 border-t border-studio-lightBorder dark:border-studio-darkBorder">
                        <span class="font-mono text-[11px] uppercase tracking-widest text-slate-500 dark:text-slate-400 block mb-2">Pipeline Tools Used</span>
                        <div id="modal-tools-list" class="flex flex-wrap gap-1.5"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Hidden textarea for safe clipboard fallback -->
    <textarea id="clipboard-helper" class="sr-only" aria-hidden="true"></textarea>

    <!-- =====================================================================
         7. CENTRALIZED CONFIGURATION & INTERACTIVE PORTFOLIO SCRIPT
         ===================================================================== -->
    <script>
        /**
         * ====================================================================
         * EASY CUSTOMIZATION CONFIG (`CHARACTER_PORTFOLIO`)
         * Edit your name, bio, social links, tools, and character artworks here!
         *
         * HOW TO USE YOUR OWN PNG/WEBP IMAGES ON GITHUB PAGES:
         * 1. Create an `assets/characters/` folder in your GitHub repository.
         * 2. Upload your artwork (e.g., `kaelen-render.png`, `kaelen-turnaround.png`).
         * 3. Set `imageUrl: "assets/characters/kaelen-render.png"` below!
         *    (When `imageUrl` is empty `""`, the portfolio automatically renders
         *     custom stylized SVG concept art placeholders so it looks great immediately.)
         * ====================================================================
         */
        const CHARACTER_PORTFOLIO = {
            artist: {
                monogram: "SV",
                name: "Sora Vance",
                role: "Senior Character Designer & Visual Development Artist",
                status: "Studio / Freelance: Open",
                availabilityText: "Booking Q1/Q2 Studio Contracts & Character Commissions",
                bio: "I design memorable heroes, stylized creatures, and production-ready orthographic turnarounds for AAA games, indie animation, and tabletop worlds. Focused on readable shape language, storytelling costumes, and expressive acting.",
                email: "sora.vance.art@example.com",
                specializations: [
                    "Stylized 2D/3D Concept Art",
                    "Silhouette & Costume Design",
                    "Turnarounds & Expression Sheets",
                    "Lore & Worldbuilding"
                ],
                socials: {
                    artstation: "https://www.artstation.com",
                    github: "https://github.com",
                    instagram: "https://instagram.com",
                    linkedin: "https://linkedin.com"
                },
                tools: [
                    { name: "Adobe Photoshop", role: "Key Art & Color Scripts" },
                    { name: "Procreate", role: "Ideation & Thumbnails" },
                    { name: "Clip Studio Paint", role: "Lineart & Turnarounds" },
                    { name: "Blender 3D", role: "Lighting & Prop Blockouts" },
                    { name: "ZBrush", role: "Anatomy & Creature Maquettes" },
                    { name: "Marvelous Designer", role: "Garment Draping" },
                    { name: "Spine 2D", role: "Rig-Ready Cutouts" }
                ]
            },

            categories: [
                "All",
                "Fantasy / RPG",
                "Sci-Fi / Cyberpunk",
                "Stylized / Animation",
                "Creature Design",
                "Sketches & Turnarounds"
            ],

            characters: [
                {
                    id: "kaelen",
                    name: "Kaelen, The Solar Warden",
                    archetype: "Sun-Forged Paladin",
                    project: "Cinder Crown",
                    category: "Fantasy / RPG",
                    imageUrl: "", // Replace with e.g. "assets/characters/kaelen.png"
                    turnaroundUrl: "", // Replace with e.g. "assets/characters/kaelen-turnaround.png"
                    svgTheme: "solar-knight",
                    palette: ["#F5A623", "#FF5E5B", "#1E2433", "#F4EFE6"],
                    lore: "Keeper of the last eclipse brazier in the Ashlands. Kaelen channels trapped solar flares through articulated brass gauntlets, trading personal warmth to shield caravan pilgrims from night-wraiths.",
                    silhouetteNotes: "Top-heavy inverted triangle silhouette anchored by an asymmetrical solar halo mantle and oversized right-arm prism shield, creating a clear directional read in combat.",
                    costumeNotes: "Layered quilted gambeson beneath heat-oxidized bronze plates; scorched ceremonial prayer ribbons indicate years of front-line service.",
                    expressions: [
                        { label: "Stoic Vigil", mood: "Calm, narrowed eyes, slight downward brow" },
                        { label: "Solar Surge", mood: "Gritted teeth, glowing iris flare, wind-whipped hair" },
                        { label: "Wry Smirk", mood: "One raised eyebrow, relaxed jaw" },
                        { label: "Battle Exhaustion", mood: "Heavy eyelids, parted lips, soot smudge" }
                    ],
                    toolsUsed: ["Photoshop", "Blender", "ZBrush"]
                },
                {
                    id: "nyx-09",
                    name: "NYX-09 // 'Vesper'",
                    archetype: "Neon Courier & Net-Runner",
                    project: "Kowloon Drift 2099",
                    category: "Sci-Fi / Cyberpunk",
                    imageUrl: "",
                    turnaroundUrl: "",
                    svgTheme: "cyber-courier",
                    palette: ["#00F5D4", "#FF2A85", "#141622", "#9B5DE5"],
                    lore: "An augmented rooftop courier operating across vertical megastructures. Her carbon-fiber prosthetic legs store kinetic energy from high-altitude drops to power short-range optical camouflage.",
                    silhouetteNotes: "Sleek, agile diamond silhouette broken up by an oversized translucent tech-poncho and twin dorsal antenna fins for high-speed parkour readability.",
                    costumeNotes: "Hydrophobic ripstop streetwear paired with exposed anodized titanium knee actuators and magnetic parcel-lock harnesses.",
                    expressions: [
                        { label: "Focused Sprint", mood: "HUD visor engaged, tight smirk" },
                        { label: "Signal Glitch", mood: "Wincing left eye, static distortion" },
                        { label: "Deadpan", mood: "Chewing synth-gum, unimpressed stare" },
                        { label: "Adrenaline Rush", mood: "Wide grin during freefall" }
                    ],
                    toolsUsed: ["Procreate", "Photoshop", "Marvelous Designer"]
                },
                {
                    id: "pip-alchemist",
                    name: "Pip & Professor Bramble",
                    archetype: "Apprentice Botanist & Familiar",
                    project: "Whisperwood Tales",
                    category: "Stylized / Animation",
                    imageUrl: "",
                    turnaroundUrl: "",
                    svgTheme: "stylized-witch",
                    palette: ["#4ECDC4", "#FFE66D", "#2B2D42", "#FF6B6B"],
                    lore: "A hyper-curious junior herbalist who brews volatile spore-potions inside a copper kettle backpack—accompanied by Bramble, a grumpy moss-toad who critiques every recipe.",
                    silhouetteNotes: "Appeal-driven squash-and-stretch proportions: oversized witch-cap brim echoing a mushroom cap, paired with skinny boots and a round cauldron pack.",
                    costumeNotes: "Hand-stitched patchwork wool cloak, oversized brass spectacles, and glowing bioluminescent terrarium vials clipped to the belt.",
                    expressions: [
                        { label: "Eureka!", mood: "Starry wide eyes, huge open-mouth grin" },
                        { label: "Potion Backfire", mood: "Poofed frizzy hair, soot-covered nose" },
                        { label: "Sneaky Tiploe", mood: "Side-eye glance, pursed lips" },
                        { label: "Bramble Annoyed", mood: "Toad puffing cheeks in disapproval" }
                    ],
                    toolsUsed: ["Procreate", "Clip Studio Paint", "Spine 2D"]
                },
                {
                    id: "abyssal-leviathan",
                    name: "Valkora, Trench Sovereign",
                    archetype: "Bioluminescent Apex Predator",
                    project: "Sub-Zero Pelagic",
                    category: "Creature Design",
                    imageUrl: "",
                    turnaroundUrl: "",
                    svgTheme: "abyssal-creature",
                    palette: ["#38BDF8", "#818CF8", "#090D16", "#F43F5E"],
                    lore: "A deep-ocean ambush leviathan that mimics sunken lighthouse beacons with cranial lure filaments before unhinging its translucent mandible plates.",
                    silhouetteNotes: "Serpentine S-curve spine with sweeping ribbon-like pectoral fins and a crown of 7 bioluminescent sensory tendrils.",
                    costumeNotes: "Anatomical surfacing: chitinous abyssal carapace plates transitioning into semi-translucent jellyfish-like fin membranes.",
                    expressions: [
                        { label: "Lure Dormant", mood: "Soft cyan pulse, closed jaw plates" },
                        { label: "Threat Display", mood: "Dorsal crest flared crimson, 6 eyes dilated" },
                        { label: "Sonic Pulse", mood: "Throat sac inflated, rippling fin edges" },
                        { label: "Cruising Glide", mood: "Streamlined tucked fins" }
                    ],
                    toolsUsed: ["ZBrush", "Photoshop", "Blender"]
                },
                {
                    id: "ronin-orthographics",
                    name: "Kurogane Orthographic Sheet",
                    archetype: "Clockwork Samurai // Production Turnaround",
                    project: "Mecha-Edo Chronicle",
                    category: "Sketches & Turnarounds",
                    imageUrl: "",
                    turnaroundUrl: "",
                    svgTheme: "ronin-turnaround",
                    palette: ["#E63946", "#F1FAEE", "#1D3557", "#A8DADC"],
                    lore: "Complete 4-view production turnaround and mechanical joint callout sheet for a steam-driven automaton bodyguard.",
                    silhouetteNotes: "Broad geometric shoulder pauldrons tapering into a narrow mechanical waist and traditional hakama-inspired armor skirts.",
                    costumeNotes: "Lacquered crimson steel plates bound with braided indigo cord over exposed brass clockwork spinal pistons.",
                    expressions: [
                        { label: "Mask Closed", mood: "Engraved porcelain oni faceplate" },
                        { label: "Venting Steam", mood: "Cheek plates retracted, amber core glow" },
                        { label: "Combat Lock", mood: "Optic slits narrowed to horizontal bars" },
                        { label: "Maintenance Mode", mood: "Cranial hatch open showing gyro-core" }
                    ],
                    toolsUsed: ["Clip Studio Paint", "Blender", "Photoshop"]
                },
                {
                    id: "astrid-valkyrie",
                    name: "Astrid, Storm-Glass Lancer",
                    archetype: "Sky-Pirate Navigator",
                    project: "Aether Archipelago",
                    category: "Fantasy / RPG",
                    imageUrl: "",
                    turnaroundUrl: "",
                    svgTheme: "sky-lancer",
                    palette: ["#F59E0B", "#3B82F6", "#1E1B4B", "#FDE68A"],
                    lore: "Armed with a lightning-rod harpoon, Astrid leaps between floating sky-frigates to anchor storm-sails during high-altitude tempests.",
                    silhouetteNotes: "Dynamic diagonal thrust created by a sweeping cobalt aviator scarf and a 9-foot conductive glass-tipped lance.",
                    costumeNotes: "Shearling-lined leather flight jacket, brass altimeter bracers, and grounded rubber-soled climbing boots.",
                    expressions: [
                        { label: "Gale Laugh", mood: "Windblown hair, fearless grin" },
                        { label: "Aiming Harpoon", mood: "Left eye squinted, steady breath" },
                        { label: "Compass Check", mood: "Furrowed brow, focused concentration" },
                        { label: "Tavern Toast", mood: "Warm relaxed smile" }
                    ],
                    toolsUsed: ["Photoshop", "Procreate"]
                }
            ]
        };

        /**
         * ====================================================================
         * CUSTOM INLINE SVG CONCEPT ART GENERATOR
         * Renders high-craft stylized character illustrations when `imageUrl`
         * is blank, so the portfolio looks immediately striking on load.
         * ====================================================================
         */
        function generateCharacterSVG(theme, palette, mode = "render") {
            const [c1, c2, c3, c4] = palette;

            if (mode === "turnaround") {
                return `
                <svg viewBox="0 0 800 500" class="w-full h-full max-h-[460px]" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <pattern id="orthoGrid" width="25" height="25" patternUnits="userSpaceOnUse">
                            <path d="M 25 0 L 0 0 0 25" fill="none" stroke="rgba(255,255,255,0.06)" stroke-width="1"/>
                        </pattern>
                    </defs>
                    <rect width="800" height="500" fill="#12151c"/>
                    <rect width="800" height="500" fill="url(#orthoGrid)"/>
                    <!-- Proportion Guidelines -->
                    <g stroke="${c1}" stroke-opacity="0.28" stroke-dasharray="6 4" stroke-width="1">
                        <line x1="40" y1="65" x2="760" y2="65"/>
                        <line x1="40" y1="125" x2="760" y2="125"/>
                        <line x1="40" y1="225" x2="760" y2="225"/>
                        <line x1="40" y1="320" x2="760" y2="320"/>
                        <line x1="40" y1="435" x2="760" y2="435"/>
                    </g>
                    <g fill="#94a3b8" font-family="monospace" font-size="10">
                        <text x="45" y="58">HEAD CROWN (8.0 HEADS)</text>
                        <text x="45" y="120">CHIN / COLLAR</text>
                        <text x="45" y="220">WAIST / BELT RIG</text>
                        <text x="45" y="315">KNEE ARTICULATION</text>
                        <text x="45" y="430">GROUND PLANE</text>
                    </g>

                    <!-- View 1: FRONT -->
                    <g transform="translate(175, 0)">
                        <circle cx="0" cy="95" r="24" fill="${c3}" stroke="${c1}" stroke-width="2.5"/>
                        <path d="M-28,85 L0,52 L28,85 Z" fill="${c1}"/>
                        <path d="M-48,132 L48,132 L34,225 L-34,225 Z" fill="${c2}" stroke="${c4}" stroke-width="2"/>
                        <path d="M-48,132 L-72,220 L-56,225 L-38,155 Z" fill="${c3}" stroke="${c1}" stroke-width="2"/>
                        <path d="M48,132 L72,220 L56,225 L38,155 Z" fill="${c3}" stroke="${c1}" stroke-width="2"/>
                        <path d="M-32,225 L-10,225 L-14,435 L-38,435 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <path d="M10,225 L32,225 L38,435 L14,435 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <text x="0" y="468" text-anchor="middle" fill="${c4}" font-family="monospace" font-size="12" font-weight="bold">01. FRONT VIEW</text>
                    </g>

                    <!-- View 2: 3/4 HERO -->
                    <g transform="translate(400, 0)">
                        <circle cx="0" cy="95" r="24" fill="${c3}" stroke="${c1}" stroke-width="2.5"/>
                        <path d="M-24,85 L6,50 L30,85 Z" fill="${c1}"/>
                        <path d="M-42,132 L44,132 L30,225 L-30,225 Z" fill="${c1}" stroke="${c4}" stroke-width="2"/>
                        <path d="M-35,140 L-62,225 L-44,228 L-24,160 Z" fill="${c2}" stroke="${c4}" stroke-width="2"/>
                        <path d="M36,136 L65,215 L48,220 L26,158 Z" fill="${c3}" stroke="${c1}" stroke-width="2"/>
                        <path d="M-26,225 L-4,225 L-12,435 L-34,435 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <path d="M6,225 L28,225 L38,435 L16,435 Z" fill="${c2}" stroke="${c4}" stroke-width="2"/>
                        <text x="0" y="468" text-anchor="middle" fill="${c1}" font-family="monospace" font-size="12" font-weight="bold">02. 3/4 ELEVATION</text>
                    </g>

                    <!-- View 3: BACK -->
                    <g transform="translate(625, 0)">
                        <circle cx="0" cy="95" r="24" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <path d="M-46,132 L46,132 L54,285 L-54,285 Z" fill="${c3}" stroke="${c1}" stroke-width="2.5"/>
                        <circle cx="0" cy="175" r="18" fill="${c2}" stroke="${c4}" stroke-width="2"/>
                        <path d="M-30,285 L-10,285 L-14,435 L-36,435 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <path d="M10,285 L30,285 L36,435 L14,435 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                        <text x="0" y="468" text-anchor="middle" fill="${c4}" font-family="monospace" font-size="12" font-weight="bold">03. BACK / CAPE RIG</text>
                    </g>
                </svg>`;
            }

            // Full Render Custom Stylized Illustrations per Theme
            const compositions = {
                "solar-knight": `
                    <circle cx="250" cy="210" r="145" fill="none" stroke="${c1}" stroke-width="2" stroke-dasharray="10 6" opacity="0.7"/>
                    <circle cx="250" cy="210" r="115" fill="${c1}" opacity="0.14"/>
                    <!-- Dramatic Cape -->
                    <path d="M130,210 Q85,370 110,540 L390,540 Q415,370 370,210 Z" fill="${c2}" opacity="0.88"/>
                    <!-- Pauldrons & Torso -->
                    <path d="M145,215 L250,185 L355,215 L325,355 L175,355 Z" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <path d="M120,210 Q165,175 205,215 L175,265 Q130,255 120,210 Z" fill="${c1}"/>
                    <path d="M380,210 Q335,175 295,215 L325,265 Q370,255 380,210 Z" fill="${c1}"/>
                    <!-- Head & Crown -->
                    <circle cx="250" cy="155" r="36" fill="${c4}"/>
                    <path d="M210,145 L250,92 L290,145 L270,152 L250,122 L230,152 Z" fill="${c1}"/>
                    <!-- Glowing Eyes -->
                    <rect x="234" y="152" width="10" height="4" rx="2" fill="${c1}"/>
                    <rect x="256" y="152" width="10" height="4" rx="2" fill="${c1}"/>
                    <!-- Solar Lance / Shield -->
                    <path d="M345,110 L362,550 L345,550 Z" fill="${c4}"/>
                    <polygon points="353,75 372,125 353,145 334,125" fill="${c1}"/>
                `,
                "cyber-courier": `
                    <rect x="75" y="85" width="350" height="430" rx="24" fill="none" stroke="${c1}" stroke-width="1.5" opacity="0.35"/>
                    <circle cx="250" cy="240" r="150" fill="${c2}" opacity="0.16"/>
                    <!-- Tech Poncho Silhouette -->
                    <path d="M165,195 L335,195 L395,365 L105,365 Z" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <path d="M185,220 L315,220 L345,345 L155,345 Z" fill="${c4}" opacity="0.18"/>
                    <!-- Head & Visor -->
                    <circle cx="250" cy="148" r="36" fill="#f1d5c4"/>
                    <path d="M212,135 Q250,95 288,135 L294,165 L206,165 Z" fill="${c3}"/>
                    <rect x="216" y="142" width="68" height="16" rx="8" fill="${c1}"/>
                    <!-- Dorsal Antenna Fins -->
                    <line x1="215" y1="120" x2="185" y2="65" stroke="${c2}" stroke-width="4" stroke-linecap="round"/>
                    <line x1="285" y1="120" x2="315" y2="65" stroke="${c1}" stroke-width="4" stroke-linecap="round"/>
                    <!-- Kinetic Prosthetic Legs -->
                    <path d="M195,365 L225,365 L210,545 L182,545 Z" fill="${c1}"/>
                    <path d="M275,365 L305,365 L318,545 L290,545 Z" fill="${c2}"/>
                `,
                "stylized-witch": `
                    <circle cx="250" cy="275" r="155" fill="${c2}" opacity="0.18"/>
                    <!-- Oversized Mushroom Witch Hat -->
                    <ellipse cx="250" cy="175" rx="135" ry="34" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <path d="M165,172 Q220,65 295,85 Q275,135 320,172 Z" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <rect x="195" y="156" width="110" height="12" rx="6" fill="${c2}"/>
                    <!-- Stylized Character Head -->
                    <circle cx="250" cy="212" r="38" fill="#ffe0bd"/>
                    <circle cx="235" cy="212" r="11" fill="none" stroke="${c2}" stroke-width="3"/>
                    <circle cx="265" cy="212" r="11" fill="none" stroke="${c2}" stroke-width="3"/>
                    <!-- Cloak & Kettle Backpack -->
                    <circle cx="330" cy="315" r="46" fill="${c4}" stroke="${c2}" stroke-width="3"/>
                    <path d="M180,252 L320,252 L355,425 L145,425 Z" fill="${c1}"/>
                    <!-- Moss Toad Familiar -->
                    <ellipse cx="145" cy="455" rx="34" ry="24" fill="${c1}" stroke="${c2}" stroke-width="2.5"/>
                    <circle cx="133" cy="435" r="7" fill="${c2}"/>
                    <circle cx="155" cy="435" r="7" fill="${c2}"/>
                `,
                "abyssal-creature": `
                    <circle cx="250" cy="260" r="175" fill="${c1}" opacity="0.12"/>
                    <!-- Serpentine Leviathan Body -->
                    <path d="M120,460 Q95,310 215,255 Q335,200 265,115 Q225,75 185,120" fill="none" stroke="${c1}" stroke-width="38" stroke-linecap="round" opacity="0.85"/>
                    <path d="M120,460 Q95,310 215,255 Q335,200 265,115" fill="none" stroke="${c2}" stroke-width="14" stroke-linecap="round"/>
                    <!-- Bioluminescent Crown Tendrils -->
                    <path d="M210,110 Q165,55 130,85" fill="none" stroke="${c4}" stroke-width="3"/>
                    <circle cx="130" cy="85" r="8" fill="${c4}"/>
                    <path d="M250,95 Q250,35 285,45" fill="none" stroke="${c1}" stroke-width="3"/>
                    <circle cx="285" cy="45" r="9" fill="${c1}"/>
                    <path d="M295,125 Q355,85 375,125" fill="none" stroke="${c2}" stroke-width="3"/>
                    <circle cx="375" cy="125" r="8" fill="${c2}"/>
                    <!-- Eyes -->
                    <circle cx="225" cy="128" r="6" fill="${c4}"/>
                    <circle cx="245" cy="122" r="5" fill="${c4}"/>
                    <circle cx="264" cy="128" r="6" fill="${c4}"/>
                `,
                "ronin-turnaround": `
                    <circle cx="250" cy="250" r="160" fill="${c1}" opacity="0.16"/>
                    <!-- Kasa Straw/Steel Hat -->
                    <polygon points="250,85 115,168 385,168" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <rect x="215" y="168" width="70" height="44" rx="12" fill="${c2}"/>
                    <!-- Oni Visor Slits -->
                    <line x1="226" y1="186" x2="244" y2="190" stroke="${c1}" stroke-width="4" stroke-linecap="round"/>
                    <line x1="274" y1="186" x2="256" y2="190" stroke="${c1}" stroke-width="4" stroke-linecap="round"/>
                    <!-- Layered Samurai Pauldrons -->
                    <path d="M140,220 L360,220 L330,365 L170,365 Z" fill="${c1}" stroke="${c2}" stroke-width="3"/>
                    <path d="M120,225 L170,225 L155,305 L105,295 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                    <path d="M380,225 L330,225 L345,305 L395,295 Z" fill="${c3}" stroke="${c4}" stroke-width="2"/>
                    <!-- Katana -->
                    <line x1="115" y1="355" x2="395" y2="275" stroke="${c2}" stroke-width="7" stroke-linecap="round"/>
                `,
                "sky-lancer": `
                    <circle cx="250" cy="240" r="155" fill="${c2}" opacity="0.18"/>
                    <!-- Sweeping Aviator Scarf -->
                    <path d="M225,185 Q110,165 75,245 Q135,235 205,215 Z" fill="${c2}"/>
                    <!-- Aviator Jacket & Silhouette -->
                    <path d="M185,195 L315,195 L335,355 L165,355 Z" fill="${c3}" stroke="${c1}" stroke-width="3"/>
                    <circle cx="250" cy="148" r="35" fill="#f5d0b5"/>
                    <!-- Brass Goggles on Forehead -->
                    <rect x="216" y="122" width="68" height="18" rx="9" fill="${c1}"/>
                    <circle cx="234" cy="131" r="7" fill="${c4}"/>
                    <circle cx="266" cy="131" r="7" fill="${c4}"/>
                    <!-- Storm-Glass Harpoon Lance -->
                    <line x1="120" y1="490" x2="375" y2="85" stroke="${c4}" stroke-width="6" stroke-linecap="round"/>
                    <polygon points="392,58 355,92 378,108" fill="${c1}"/>
                `
            };

            const bodyArtwork = compositions[theme] || compositions["solar-knight"];

            return `
            <svg viewBox="0 0 500 580" class="w-full h-full object-cover" xmlns="http://www.w3.org/2000/svg">
                <defs>
                    <linearGradient id="bgGrad-${theme}" x1="0" y1="0" x2="1" y2="1">
                        <stop offset="0%" stop-color="#13161f"/>
                        <stop offset="100%" stop-color="#0b0d12"/>
                    </linearGradient>
                </defs>
                <rect width="500" height="580" fill="url(#bgGrad-${theme})"/>
                <!-- Subtle Framing Grid -->
                <line x1="250" y1="25" x2="250" y2="555" stroke="rgba(255,255,255,0.05)" stroke-dasharray="4 4"/>
                <line x1="25" y1="290" x2="475" y2="290" stroke="rgba(255,255,255,0.05)" stroke-dasharray="4 4"/>
                ${bodyArtwork}
            </svg>`;
        }

        /**
         * ====================================================================
         * STATE & DOM INITIALIZATION
         * ====================================================================
         */
        let activeCategory = "All";
        let currentModalCharIndex = 0;
        let currentModalTab = "render";

        // 1. Theme Toggle (Dark Studio Mode Default, Light Paper Gallery Option)
        const themeToggleBtn = document.getElementById("theme-toggle");
        const themeIcon = document.getElementById("theme-icon");
        const htmlEl = document.documentElement;

        function initTheme() {
            const saved = localStorage.getItem("char-portfolio-theme");
            if (saved === "light") {
                htmlEl.classList.remove("dark");
                themeIcon.className = "fa-solid fa-moon text-sm text-slate-700";
            } else {
                htmlEl.classList.add("dark");
                themeIcon.className = "fa-solid fa-sun text-sm text-studio-amber";
            }
        }

        themeToggleBtn.addEventListener("click", () => {
            const isDark = htmlEl.classList.toggle("dark");
            localStorage.setItem("char-portfolio-theme", isDark ? "dark" : "light");
            themeIcon.className = isDark
                ? "fa-solid fa-sun text-sm text-studio-amber"
                : "fa-solid fa-moon text-sm text-slate-700";
        });

        // 2. Populate Artist Profile & Tools
        function hydrateArtistProfile() {
            const { artist } = CHARACTER_PORTFOLIO;
            document.getElementById("nav-monogram").textContent = artist.monogram;
            document.getElementById("nav-artist-name").textContent = artist.name;
            document.getElementById("nav-status-text").textContent = artist.status;
            document.getElementById("hero-role").textContent = artist.role;
            document.getElementById("hero-bio").textContent = artist.bio;
            document.getElementById("contact-availability").textContent = artist.availabilityText;
            document.getElementById("copy-email-label").textContent = artist.email;
            document.getElementById("footer-artist").textContent = artist.name;
            document.getElementById("footer-year").textContent = new Date().getFullYear();

            document.getElementById("social-artstation").href = artist.socials.artstation;
            document.getElementById("social-github").href = artist.socials.github;
            document.getElementById("social-instagram").href = artist.socials.instagram;
            document.getElementById("social-linkedin").href = artist.socials.linkedin;
            document.getElementById("contact-artstation").href = artist.socials.artstation;

            // Specializations
            document.getElementById("hero-specializations").innerHTML = artist.specializations
                .map(spec => `
                    <span class="px-3 py-1.5 rounded-xl text-xs font-mono bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder text-slate-700 dark:text-slate-300">
                        ${escapeHTML(spec)}
                    </span>
                `).join("");

            // Tools Suite
            document.getElementById("tools-grid").innerHTML = artist.tools
                .map(tool => `
                    <div class="px-3.5 py-2.5 rounded-xl bg-studio-lightElevated/80 dark:bg-studio-darkElevated border border-studio-lightBorder dark:border-studio-darkBorder">
                        <div class="font-semibold text-xs text-slate-900 dark:text-white">${escapeHTML(tool.name)}</div>
                        <div class="font-mono text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">${escapeHTML(tool.role)}</div>
                    </div>
                `).join("");

            // Hero Spotlight Artwork (First Character)
            const spotlightChar = CHARACTER_PORTFOLIO.characters[0];
            const spotlightContainer = document.getElementById("hero-spotlight-art");
            if (spotlightChar.imageUrl) {
                spotlightContainer.innerHTML = `<img src="${escapeHTML(spotlightChar.imageUrl)}" alt="${escapeHTML(spotlightChar.name)}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700">`;
            } else {
                spotlightContainer.innerHTML = generateCharacterSVG(spotlightChar.svgTheme, spotlightChar.palette, "render");
            }
        }

        // 3. Render Category Filter Pills
        function renderFilters() {
            const container = document.getElementById("category-filters");
            container.innerHTML = CHARACTER_PORTFOLIO.categories.map(cat => {
                const isActive = cat === activeCategory;
                return `
                    <button onclick="setCategory('${escapeHTML(cat)}')"
                        role="tab"
                        aria-selected="${isActive}"
                        class="px-4 py-2 rounded-xl text-xs font-semibold transition-all cursor-pointer ${
                            isActive
                                ? "bg-studio-amber text-studio-darkBg shadow-md shadow-studio-amber/20"
                                : "bg-studio-lightCard dark:bg-studio-darkCard text-slate-600 dark:text-slate-300 border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber"
                        }">
                        ${escapeHTML(cat)}
                    </button>
                `;
            }).join("");
        }

        function setCategory(category) {
            activeCategory = category;
            renderFilters();
            renderGallery();
        }

        // 4. Render Character Gallery Grid
        function renderGallery() {
            const grid = document.getElementById("character-grid");
            const filtered = activeCategory === "All"
                ? CHARACTER_PORTFOLIO.characters
                : CHARACTER_PORTFOLIO.characters.filter(c => c.category === activeCategory);

            grid.innerHTML = filtered.map(char => {
                const artVisual = char.imageUrl
                    ? `<img src="${escapeHTML(char.imageUrl)}" alt="${escapeHTML(char.name)}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">`
                    : `<div class="w-full h-full group-hover:scale-105 transition-transform duration-500">${generateCharacterSVG(char.svgTheme, char.palette, "render")}</div>`;

                const swatchesHTML = char.palette.map(hex => `
                    <button type="button"
                        onclick="event.stopPropagation(); copyHexColor('${escapeHTML(hex)}')"
                        title="Copy ${escapeHTML(hex)}"
                        aria-label="Copy color ${escapeHTML(hex)}"
                        class="w-5 h-5 rounded-full border border-white/25 shadow-xs hover:scale-125 transition-transform cursor-pointer"
                        style="background-color: ${escapeHTML(hex)};">
                    </button>
                `).join("");

                return `
                    <article onclick="openCharacterModal('${escapeHTML(char.id)}')"
                        data-character-id="${escapeHTML(char.id)}"
                        class="group flex flex-col rounded-3xl overflow-hidden bg-studio-lightCard dark:bg-studio-darkCard border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber/70 shadow-sm hover:shadow-2xl transition-all duration-300 cursor-pointer">
                        
                        <!-- Artwork Frame -->
                        <div class="relative aspect-[4/5] w-full bg-[#12151c] overflow-hidden">
                            ${artVisual}
                            
                            <!-- Top Project Tag -->
                            <div class="absolute top-3.5 left-3.5 px-3 py-1 rounded-full text-[11px] font-mono font-medium bg-black/65 backdrop-blur-md text-white border border-white/10">
                                ${escapeHTML(char.project)}
                            </div>

                            <!-- Hover Inspect Pill -->
                            <div class="absolute bottom-3.5 right-3.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-studio-amber text-studio-darkBg opacity-0 translate-y-2 group-hover:opacity-100 group-hover:translate-y-0 transition-all duration-300 shadow-lg flex items-center gap-1.5">
                                <i class="fa-solid fa-layer-group text-[11px]"></i>
                                <span>Open Sheet</span>
                            </div>
                        </div>

                        <!-- Card Metadata & Interactive Swatches -->
                        <div class="p-5 flex-1 flex flex-col justify-between gap-4">
                            <div>
                                <div class="flex items-center justify-between gap-2 text-[11px] font-mono uppercase tracking-wider text-studio-amber">
                                    <span>${escapeHTML(char.archetype)}</span>
                                    <span class="text-slate-400">${escapeHTML(char.category.split(" ")[0])}</span>
                                </div>
                                <h3 class="font-display font-bold text-xl mt-1 group-hover:text-studio-amber transition-colors">
                                    ${escapeHTML(char.name)}
                                </h3>
                            </div>

                            <div class="flex items-center justify-between pt-3 border-t border-studio-lightBorder dark:border-studio-darkBorder">
                                <span class="font-mono text-[11px] text-slate-500 dark:text-slate-400">PALETTE</span>
                                <div class="flex items-center gap-1.5">
                                    ${swatchesHTML}
                                </div>
                            </div>
                        </div>
                    </article>
                `;
            }).join("");
        }

        // 5. Interactive Character Sheet Lightbox Modal
        const modalEl = document.getElementById("character-modal");

        function openCharacterModal(charId) {
            const idx = CHARACTER_PORTFOLIO.characters.findIndex(c => c.id === charId);
            if (idx === -1) return;
            currentModalCharIndex = idx;
            currentModalTab = "render";
            updateModalContent();
            modalEl.classList.remove("hidden");
            modalEl.classList.add("flex");
            document.body.style.overflow = "hidden";
        }

        function closeCharacterModal() {
            modalEl.classList.add("hidden");
            modalEl.classList.remove("flex");
            document.body.style.overflow = "";
        }

        function navigateModal(direction) {
            const total = CHARACTER_PORTFOLIO.characters.length;
            currentModalCharIndex = (currentModalCharIndex + direction + total) % total;
            updateModalContent();
        }

        function setModalTab(tabName) {
            currentModalTab = tabName;
            updateModalContent();
        }

        function updateModalContent() {
            const char = CHARACTER_PORTFOLIO.characters[currentModalCharIndex];

            // Header & Right Sidebar Details
            document.getElementById("modal-project-badge").textContent = char.project;
            document.getElementById("modal-character-name").textContent = char.name;
            document.getElementById("modal-character-role").textContent = `• ${char.archetype}`;
            document.getElementById("modal-lore-summary").textContent = char.lore;
            document.getElementById("modal-note-silhouette").textContent = char.silhouetteNotes;
            document.getElementById("modal-note-costume").textContent = char.costumeNotes;

            // Interactive Hex Swatches inside Modal
            document.getElementById("modal-palette-swatches").innerHTML = char.palette.map(hex => `
                <button type="button"
                    onclick="copyHexColor('${escapeHTML(hex)}')"
                    class="flex flex-col items-center gap-1.5 p-2 rounded-xl border border-studio-lightBorder dark:border-studio-darkBorder hover:border-studio-amber transition-all cursor-pointer group">
                    <span class="w-full h-7 rounded-lg shadow-inner" style="background-color: ${escapeHTML(hex)};"></span>
                    <span class="font-mono text-[10px] text-slate-500 dark:text-slate-400 group-hover:text-studio-amber">${escapeHTML(hex)}</span>
                </button>
            `).join("");

            // Tools Used
            document.getElementById("modal-tools-list").innerHTML = char.toolsUsed.map(tool => `
                <span class="px-2.5 py-1 rounded-lg font-mono text-xs bg-studio-lightElevated dark:bg-studio-darkElevated border border-studio-lightBorder dark:border-studio-darkBorder">
                    ${escapeHTML(tool)}
                </span>
            `).join("");

            // Active Tab Styling
            document.querySelectorAll(".modal-tab-btn").forEach(btn => {
                const isTabActive = btn.dataset.tab === currentModalTab;
                btn.className = `modal-tab-btn px-3.5 py-1.5 rounded-xl text-xs font-semibold transition-all cursor-pointer ${
                    isTabActive
                        ? "bg-studio-amber text-studio-darkBg shadow-xs"
                        : "text-slate-600 dark:text-slate-400 hover:bg-studio-lightElevated dark:hover:bg-studio-darkElevated"
                }`;
            });

            // Left Visual Stage Content based on Selected Tab
            const stage = document.getElementById("modal-visual-stage");

            if (currentModalTab === "render") {
                stage.innerHTML = char.imageUrl
                    ? `<img src="${escapeHTML(char.imageUrl)}" alt="${escapeHTML(char.name)}" class="max-h-[70vh] w-auto rounded-2xl shadow-2xl object-contain">`
                    : `<div class="w-full max-w-md aspect-[4/5] rounded-2xl overflow-hidden shadow-2xl border border-white/10">${generateCharacterSVG(char.svgTheme, char.palette, "render")}</div>`;
            } else if (currentModalTab === "turnaround") {
                stage.innerHTML = char.turnaroundUrl
                    ? `<img src="${escapeHTML(char.turnaroundUrl)}" alt="${escapeHTML(char.name)} Turnaround" class="max-h-[70vh] w-auto rounded-2xl shadow-2xl object-contain">`
                    : `<div class="w-full rounded-2xl overflow-hidden shadow-2xl border border-white/10">${generateCharacterSVG(char.svgTheme, char.palette, "turnaround")}</div>`;
            } else if (currentModalTab === "expressions") {
                stage.innerHTML = `
                    <div class="w-full space-y-4">
                        <div class="flex items-center justify-between text-xs font-mono text-slate-400 border-b border-white/10 pb-2">
                            <span>ACTING & FACIAL EXPRESSION STUDY</span>
                            <span>SHEET 02-B</span>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            ${char.expressions.map((exp, i) => `
                                <div class="p-4 rounded-2xl bg-[#181b23] border border-white/10 flex items-center gap-4">
                                    <div class="w-14 h-14 rounded-2xl flex items-center justify-center font-display font-bold text-lg shrink-0" style="background-color: ${char.palette[i % char.palette.length]}25; color: ${char.palette[i % char.palette.length]}; border: 1px solid ${char.palette[i % char.palette.length]}50;">
                                        0${i + 1}
                                    </div>
                                    <div>
                                        <h5 class="font-display font-bold text-white text-sm">${escapeHTML(exp.label)}</h5>
                                        <p class="text-xs text-slate-400 mt-1 leading-relaxed">${escapeHTML(exp.mood)}</p>
                                    </div>
                                </div>
                            `).join("")}
                        </div>
                    </div>
                `;
            } else if (currentModalTab === "lore") {
                stage.innerHTML = `
                    <div class="w-full max-w-xl p-6 sm:p-8 rounded-2xl bg-[#181b23] border border-white/10 text-slate-200 space-y-5">
                        <div class="flex items-center justify-between border-b border-white/10 pb-3">
                            <span class="font-mono text-xs text-studio-amber uppercase tracking-widest">Artbook Dossier // ${escapeHTML(char.project)}</span>
                            <span class="font-mono text-xs text-slate-400">${escapeHTML(char.category)}</span>
                        </div>
                        <h4 class="font-display font-bold text-2xl text-white">${escapeHTML(char.name)}</h4>
                        <p class="text-sm text-slate-300 leading-relaxed">${escapeHTML(char.lore)}</p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                            <div class="p-4 rounded-xl bg-black/30 border border-white/5">
                                <span class="font-mono text-[11px] text-studio-amber uppercase">Primary Silhouette</span>
                                <p class="text-xs text-slate-300 mt-1.5 leading-relaxed">${escapeHTML(char.silhouetteNotes)}</p>
                            </div>
                            <div class="p-4 rounded-xl bg-black/30 border border-white/5">
                                <span class="font-mono text-[11px] text-studio-coral uppercase">Material & Costume</span>
                                <p class="text-xs text-slate-300 mt-1.5 leading-relaxed">${escapeHTML(char.costumeNotes)}</p>
                            </div>
                        </div>
                    </div>
                `;
            }
        }

        // Modal Event Listeners
        document.getElementById("modal-close-btn").addEventListener("click", closeCharacterModal);
        document.getElementById("modal-prev-btn").addEventListener("click", () => navigateModal(-1));
        document.getElementById("modal-next-btn").addEventListener("click", () => navigateModal(1));

        document.querySelectorAll(".modal-tab-btn").forEach(btn => {
            btn.addEventListener("click", () => setModalTab(btn.dataset.tab));
        });

        modalEl.addEventListener("click", (e) => {
            if (e.target === modalEl) closeCharacterModal();
        });

        document.addEventListener("keydown", (e) => {
            if (modalEl.classList.contains("hidden")) return;
            if (e.key === "Escape") closeCharacterModal();
            if (e.key === "ArrowLeft") navigateModal(-1);
            if (e.key === "ArrowRight") navigateModal(1);
        });

        // 6. Safe Clipboard Utilities (Hex Swatches & Contact Email)
        let toastTimeout;
        function copyHexColor(hex) {
            copyToClipboard(hex);
            const toast = document.getElementById("hex-toast");
            document.getElementById("hex-toast-swatch").style.backgroundColor = hex;
            document.getElementById("hex-toast-text").textContent = `Copied ${hex.toUpperCase()} to clipboard`;
            
            toast.classList.remove("opacity-0", "translate-y-3");
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add("opacity-0", "translate-y-3");
            }, 2200);
        }

        document.getElementById("copy-email-btn").addEventListener("click", () => {
            const email = CHARACTER_PORTFOLIO.artist.email;
            const label = document.getElementById("copy-email-label");
            copyToClipboard(email);
            label.textContent = "Copied Email Address!";
            setTimeout(() => {
                label.textContent = email;
            }, 2400);
        });

        function copyToClipboard(text) {
            const helper = document.getElementById("clipboard-helper");
            helper.value = text;
            helper.select();
            helper.setSelectionRange(0, 99999);
            try {
                document.execCommand("copy");
            } catch (err) {
                console.warn("Clipboard copy fallback failed", err);
            }
        }

        function escapeHTML(str) {
            if (!str) return "";
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }

        // Boot Portfolio
        document.addEventListener("DOMContentLoaded", () => {
            initTheme();
            hydrateArtistProfile();
            renderFilters();
            renderGallery();
        });
    </script>
</body>
</html>
