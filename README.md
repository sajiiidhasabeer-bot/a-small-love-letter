
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sealed With Love</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Romantic Serif, Script & Clean Body -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Lora:ital,wght@0,400;0,500;0,600;1,400&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: {
                            light: '#FAF3E8',
                            DEFAULT: '#F2E5D0',
                            dark: '#E4CFAF',
                        },
                        espresso: {
                            light: '#7A5442',
                            DEFAULT: '#4E342E',
                            dark: '#3E2723',
                        },
                        velvet: {
                            light: '#9B1B30',
                            DEFAULT: '#7B1113',
                            dark: '#5E0C0E',
                            deep: '#3D0708',
                        }
                    },
                    fontFamily: {
                        script: ['"Great Vibes"', 'cursive'],
                        serif: ['"Playfair Display"', 'serif'],
                        body: ['"Lora"', 'serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Base Vintage Cream & Brown Graph Paper Atmosphere */
        body {
            background-color: #FAF3E8;
            background-image:
                /* Stronger major graph lines every 120px */
                linear-gradient(to right, rgba(139, 94, 60, 0.24) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(139, 94, 60, 0.24) 1px, transparent 1px),
                /* Delicate fine graph lines every 24px */
                linear-gradient(to right, rgba(139, 94, 60, 0.14) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(139, 94, 60, 0.14) 1px, transparent 1px);
            background-size: 120px 120px, 120px 120px, 24px 24px, 24px 24px;
            background-position: -1px -1px;
            color: #3E2723;
            font-family: 'Lora', serif;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Subtle warm vignette around the graph paper */
        .paper-texture::before {
            content: '';
            position: fixed;
            inset: 0;
            pointer-events: none;
            background: radial-gradient(circle at 50% 45%, transparent 45%, rgba(78, 52, 46, 0.08) 100%);
            z-index: 0;
        }

        /* Vintage bullet-journal / pinned graph stationery card */
        .stationery-card {
            position: relative;
            background-color: #FAF3E8;
            background-image:
                linear-gradient(to right, rgba(139, 94, 60, 0.08) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(139, 94, 60, 0.08) 1px, transparent 1px);
            background-size: 24px 24px;
            border: 1.5px dashed rgba(78, 52, 46, 0.44);
            box-shadow:
                0 16px 36px -12px rgba(62, 39, 35, 0.2),
                0 0 0 6px #FAF3E8,
                0 0 0 7px rgba(139, 94, 60, 0.28);
        }

        /* Pinned paper tape detail at top of stationery cards */
        .stationery-card::before {
            content: '';
            position: absolute;
            top: -11px;
            left: 50%;
            transform: translateX(-50%) rotate(-1.5deg);
            width: 88px;
            height: 22px;
            background: rgba(228, 207, 175, 0.78);
            border: 1px dashed rgba(139, 94, 60, 0.38);
            box-shadow: 0 2px 6px rgba(62, 39, 35, 0.14);
            border-radius: 2px;
            pointer-events: none;
        }

        /* Floating ambient particles */
        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0.8) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.55;
            }
            85% {
                opacity: 0.35;
            }
            100% {
                transform: translateY(-15vh) scale(1.15) rotate(25deg);
                opacity: 0;
            }
        }

        .ambient-particle {
            position: fixed;
            pointer-events: none;
            z-index: 0;
            animation: floatUp linear infinite;
        }

        /* Pulsing Velvet Heart Seal */
        @keyframes gentlePulse {
            0%, 100% {
                transform: scale(1);
                filter: drop-shadow(0 18px 28px rgba(110, 20, 20, 0.38));
            }
            50% {
                transform: scale(1.04);
                filter: drop-shadow(0 24px 36px rgba(139, 30, 36, 0.52));
            }
        }

        .heart-stage {
            position: relative;
            width: 300px;
            height: 280px;
            perspective: 1200px;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        @media (min-width: 640px) {
            .heart-stage {
                width: 340px;
                height: 310px;
            }
        }

        .heart-closed .heart-pulse-wrapper {
            animation: gentlePulse 2.8s ease-in-out infinite;
        }

        .heart-stage:active .heart-pulse-wrapper {
            transform: scale(0.97);
        }

        /* Left & Right Split Heart Halves */
        .heart-half {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            transition: transform 1.25s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.9s ease 0.35s;
            transform-style: preserve-3d;
            pointer-events: none;
        }

        .heart-half-left {
            clip-path: inset(0 50% 0 0);
            transform-origin: 50% 60%;
        }

        .heart-half-right {
            clip-path: inset(0 0 0 50%);
            transform-origin: 50% 60%;
        }

        .heart-open .heart-half-left {
            transform: translateX(-62%) rotateY(-58deg) rotateZ(-14deg) scale(0.9);
            opacity: 0;
        }

        .heart-open .heart-half-right {
            transform: translateX(62%) rotateY(58deg) rotateZ(14deg) scale(0.9);
            opacity: 0;
        }

        /* Unfolding Letter Card */
        .letter-reveal {
            opacity: 0;
            transform: translateY(26px) scale(0.92);
            transition: opacity 0.9s ease 0.45s, transform 1.1s cubic-bezier(0.22, 1, 0.36, 1) 0.45s;
            pointer-events: none;
        }

        .letter-reveal.is-visible {
            opacity: 1;
            transform: translateY(0) scale(1);
            pointer-events: auto;
        }

        /* Burst Particles on Heart Open */
        @keyframes burstOut {
            0% {
                transform: translate(-50%, -50%) scale(0.3) rotate(0deg);
                opacity: 1;
            }
            70% {
                opacity: 0.95;
            }
            100% {
                transform: translate(calc(-50% + var(--tx)), calc(-50% + var(--ty))) scale(var(--sc)) rotate(var(--rot));
                opacity: 0;
            }
        }

        .burst-heart {
            position: fixed;
            pointer-events: none;
            z-index: 40;
            animation: burstOut 1.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* Custom subtle scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F5E6D3;
        }
        ::-webkit-scrollbar-thumb {
            background: #8C5A4A;
            border-radius: 9999px;
        }

        /* Smooth view visibility toggle */
        .view-section {
            transition: opacity 0.4s ease, transform 0.4s ease;
        }
        .hidden-view {
            display: none !important;
        }

        /* Wax seal button shimmer */
        .btn-velvet {
            background: linear-gradient(135deg, #9B1B30 0%, #7B1113 100%);
            box-shadow: 0 8px 20px -6px rgba(123, 17, 19, 0.52), inset 0 1px 1px rgba(255, 255, 255, 0.2);
            transition: all 0.25s ease;
        }
        .btn-velvet:hover {
            background: linear-gradient(135deg, #AD2238 0%, #8A1618 100%);
            transform: translateY(-1px);
            box-shadow: 0 12px 24px -6px rgba(123, 17, 19, 0.62), inset 0 1px 1px rgba(255, 255, 255, 0.25);
        }
        .btn-velvet:active {
            transform: translateY(0);
        }

        .input-stationery {
            background-color: rgba(250, 243, 232, 0.94);
            border: 1px dashed rgba(78, 52, 46, 0.45);
            color: #3E2723;
            transition: border-color 0.25s ease, box-shadow 0.25s ease, border-style 0.25s ease;
        }
        .input-stationery:focus {
            outline: none;
            border-style: solid;
            border-color: #7B1113;
            box-shadow: 0 0 0 3px rgba(123, 17, 19, 0.12);
        }
        .input-stationery::placeholder {
            color: rgba(122, 84, 66, 0.65);
        }
    </style>
</head>
<body class="paper-texture flex flex-col items-center justify-center relative selection:bg-velvet/20 selection:text-velvet-dark">

    <!-- Ambient Floating Particles Container -->
    <div id="ambient-container" aria-hidden="true"></div>

    <!-- Custom Toast Notification (replaces alert()) -->
    <div id="toast-message" class="fixed top-6 left-1/2 -translate-x-1/2 z-50 px-6 py-3 rounded-full bg-espresso-dark text-cream-light text-sm font-medium shadow-xl border border-cream-dark/30 opacity-0 pointer-events-none transition-all duration-300 flex items-center gap-2 whitespace-nowrap">
        <span id="toast-icon">✦</span>
        <span id="toast-text">Notification</span>
    </div>

    <!-- Main App Shell -->
    <main class="relative z-10 w-full max-w-2xl px-4 py-10 sm:py-14 flex flex-col items-center justify-center min-h-screen">

        <!-- ============================================================ -->
        <!-- 1. CREATOR MODE (Default when no #msg= is present)           -->
        <!-- ============================================================ -->
        <section id="creator-view" class="view-section w-full">
            <!-- Header -->
            <header class="text-center mb-8">
                <div class="inline-flex items-center justify-center gap-2 mb-2 text-velvet/80 text-xs tracking-[0.25em] uppercase font-semibold">
                    <span>✦</span>
                    <span>A Private Keepsake</span>
                    <span>✦</span>
                </div>
                <h1 class="font-script text-5xl sm:text-6xl text-velvet-dark leading-tight drop-shadow-sm">
                    Sealed With Love
                </h1>
                <p class="font-body text-espresso-light text-sm sm:text-base mt-2 max-w-md mx-auto">
                    Write a heartfelt note tucked inside a velvet red heart, and share a private link made just for them.
                </p>
            </header>

            <!-- Vintage Stationery Composer Card -->
            <div class="stationery-card rounded-2xl p-6 sm:p-10 w-full">
                <form id="love-form" class="space-y-5">
                    <!-- Recipient & Sender Row -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label for="input-recipient" class="block text-xs uppercase tracking-widest text-espresso font-semibold mb-1.5">
                                For Whom <span class="text-espresso-light/70 font-normal normal-case">(optional)</span>
                            </label>
                            <input type="text" id="input-recipient" maxlength="60" placeholder="e.g., My Dearest"
                                class="input-stationery w-full rounded-xl px-4 py-3 text-sm sm:text-base">
                        </div>
                        <div>
                            <label for="input-sender" class="block text-xs uppercase tracking-widest text-espresso font-semibold mb-1.5">
                                From <span class="text-espresso-light/70 font-normal normal-case">(optional)</span>
                            </label>
                            <input type="text" id="input-sender" maxlength="60" placeholder="e.g., Yours Always"
                                class="input-stationery w-full rounded-xl px-4 py-3 text-sm sm:text-base">
                        </div>
                    </div>

                    <!-- Main Headline -->
                    <div>
                        <label for="input-headline" class="block text-xs uppercase tracking-widest text-espresso font-semibold mb-1.5">
                            Main Headline
                        </label>
                        <input type="text" id="input-headline" maxlength="60" value="I love u"
                            class="input-stationery w-full rounded-xl px-4 py-3 font-script text-2xl text-velvet-dark">
                    </div>

                    <!-- Personalized Message -->
                    <div>
                        <label for="input-message" class="block text-xs uppercase tracking-widest text-espresso font-semibold mb-1.5">
                            Your Love Message
                        </label>
                        <textarea id="input-message" rows="4" maxlength="1200"
                            placeholder="Write what is in your heart..."
                            class="input-stationery w-full rounded-xl px-4 py-3 text-sm sm:text-base leading-relaxed resize-none">Every ordinary moment feels warm and golden when I share it with you. Thank you for being my favorite person, my calm place, and my brightest smile.</textarea>
                    </div>

                    <!-- Closing Line -->
                    <div>
                        <label for="input-closing" class="block text-xs uppercase tracking-widest text-espresso font-semibold mb-1.5">
                            Closing Line <span class="text-espresso-light/70 font-normal normal-case">(optional)</span>
                        </label>
                        <input type="text" id="input-closing" maxlength="80" value="Forever yours"
                            placeholder="e.g., Always & always"
                            class="input-stationery w-full rounded-xl px-4 py-3 text-sm sm:text-base italic">
                    </div>

                    <!-- Action Buttons -->
                    <div class="pt-3 flex flex-col sm:flex-row gap-3">
                        <button type="button" id="btn-live-preview"
                            class="flex-1 px-5 py-3.5 rounded-xl border border-espresso/40 bg-cream/60 hover:bg-cream text-espresso-dark font-medium text-sm sm:text-base transition-all flex items-center justify-center gap-2">
                            <svg class="w-4 h-4 text-velvet" fill="currentColor" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
                            <span>Live Preview</span>
                        </button>
                        <button type="submit" id="btn-create-link"
                            class="flex-1 btn-velvet text-cream-light px-6 py-3.5 rounded-xl font-medium text-sm sm:text-base flex items-center justify-center gap-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1"/></svg>
                            <span>Create Shareable Link</span>
                        </button>
                    </div>
                </form>

                <!-- Share Link Result Panel -->
                <div id="share-panel" class="hidden-view mt-8 pt-6 border-t border-espresso/20 text-center">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-velvet/10 text-velvet-dark text-xs font-semibold tracking-wider uppercase mb-3">
                        <span>❤</span>
                        <span>Sealed &amp; Private For Them</span>
                    </div>
                    <p class="text-sm text-espresso mb-4">
                        Your message is encoded right inside this link—no account or server needed. Share it with your favorite person!
                    </p>

                    <div class="flex flex-col sm:flex-row items-stretch gap-2 mb-4">
                        <input type="text" id="share-url-input" readonly
                            class="input-stationery flex-1 rounded-xl px-4 py-3 text-xs sm:text-sm font-mono text-espresso-dark select-all">
                        <button type="button" id="btn-copy-link"
                            class="btn-velvet text-cream-light px-5 py-3 rounded-xl text-sm font-medium whitespace-nowrap flex items-center justify-center gap-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
                            <span>Copy Link</span>
                        </button>
                    </div>

                    <button type="button" id="btn-preview-their-view"
                        class="text-sm font-serif italic text-velvet-dark hover:text-velvet underline underline-offset-4 transition-colors">
                        Preview Their View →
                    </button>
                </div>
            </div>

            <footer class="text-center mt-6 text-xs text-espresso-light/80">
                Crafted in warm cream, espresso &amp; velvet red
            </footer>
        </section>

        <!-- ============================================================ -->
        <!-- 2. RECIPIENT VIEW (Heart Locket + Unfolding Love Letter)     -->
        <!-- ============================================================ -->
        <section id="recipient-view" class="hidden-view view-section w-full flex flex-col items-center justify-center text-center relative">

            <!-- Back to Editor Pill (Only shown during Creator Live Preview) -->
            <button type="button" id="btn-back-to-editor" class="hidden-view mb-6 px-4 py-1.5 rounded-full border border-espresso/30 bg-cream-light/80 text-espresso-dark text-xs font-medium hover:bg-cream transition-all shadow-sm">
                ← Back to Editor
            </button>

            <!-- Recipient Header Prompt (Hides gracefully after opening) -->
            <div id="heart-prompt-header" class="mb-4 transition-opacity duration-700">
                <p id="recipient-for-label" class="font-serif italic text-espresso text-lg sm:text-xl mb-1"></p>
                <p class="text-xs uppercase tracking-[0.25em] text-velvet/80 font-semibold">A Sealed Letter Awaits</p>
            </div>

            <!-- Interactive Container for Heart & Revealed Letter -->
            <div class="relative w-full flex flex-col items-center justify-center min-h-[360px] sm:min-h-[420px]">

                <!-- 3D-Style Split Dark Red Velvet Heart Locket -->
                <div id="heart-stage" class="heart-stage heart-closed flex items-center justify-center" role="button" tabindex="0" aria-label="Tap the velvet heart to open your love message">
                    <div class="heart-pulse-wrapper relative w-full h-full">
                        <!-- Soft radial glow behind the heart -->
                        <div class="absolute inset-4 rounded-full bg-velvet/15 blur-2xl pointer-events-none"></div>

                        <!-- Left Half of the Velvet Heart -->
                        <div class="heart-half heart-half-left">
                            <svg viewBox="0 0 200 185" class="w-full h-full overflow-visible">
                                <defs>
                                    <radialGradient id="velvetGradL" cx="35%" cy="32%" r="72%">
                                        <stop offset="0%" stop-color="#B82B3E"/>
                                        <stop offset="38%" stop-color="#8B1E24"/>
                                        <stop offset="78%" stop-color="#6E1414"/>
                                        <stop offset="100%" stop-color="#4A0A0A"/>
                                    </radialGradient>
                                    <linearGradient id="rimLightL" x1="0%" y1="0%" x2="100%" y2="100%">
                                        <stop offset="0%" stop-color="#F5E6D3" stop-opacity="0.45"/>
                                        <stop offset="40%" stop-color="#F5E6D3" stop-opacity="0.05"/>
                                        <stop offset="100%" stop-color="#4A2C2A" stop-opacity="0.35"/>
                                    </linearGradient>
                                    <linearGradient id="seamGold" x1="0%" y1="0%" x2="0%" y2="100%">
                                        <stop offset="0%" stop-color="#E8D3B9" stop-opacity="0.8"/>
                                        <stop offset="50%" stop-color="#D4AF37" stop-opacity="0.9"/>
                                        <stop offset="100%" stop-color="#6B3E2E" stop-opacity="0.6"/>
                                    </linearGradient>
                                </defs>
                                <path d="M100 172 C100 172 16 116 16 58 C16 26 42 8 68 8 C84 8 94 18 100 30 C106 18 116 8 132 8 C158 8 184 26 184 58 C184 116 100 172 100 172 Z" fill="url(#velvetGradL)" stroke="#4D0C0C" stroke-width="1.5"/>
                                <path d="M40 52 C40 34 55 24 70 24 C60 32 52 44 50 58 C46 58 40 56 40 52 Z" fill="#FDF6EC" fill-opacity="0.22"/>
                                <path d="M100 162 C100 162 26 111 26 59 C26 32 47 17 69 17 C83 17 92 26 100 39" fill="none" stroke="url(#rimLightL)" stroke-width="1.5"/>
                                <line x1="100" y1="30" x2="100" y2="172" stroke="url(#seamGold)" stroke-width="1.2" stroke-opacity="0.65"/>
                            </svg>
                        </div>

                        <!-- Right Half of the Velvet Heart -->
                        <div class="heart-half heart-half-right">
                            <svg viewBox="0 0 200 185" class="w-full h-full overflow-visible">
                                <defs>
                                    <radialGradient id="velvetGradR" cx="35%" cy="32%" r="72%">
                                        <stop offset="0%" stop-color="#A62639"/>
                                        <stop offset="40%" stop-color="#7A1C1C"/>
                                        <stop offset="80%" stop-color="#5E1010"/>
                                        <stop offset="100%" stop-color="#3E0808"/>
                                    </radialGradient>
                                </defs>
                                <path d="M100 172 C100 172 16 116 16 58 C16 26 42 8 68 8 C84 8 94 18 100 30 C106 18 116 8 132 8 C158 8 184 26 184 58 C184 116 100 172 100 172 Z" fill="url(#velvetGradR)" stroke="#4D0C0C" stroke-width="1.5"/>
                                <path d="M100 39 C108 26 117 17 131 17 C153 17 174 32 174 59 C174 111 100 162 100 162" fill="none" stroke="#F5E6D3" stroke-opacity="0.18" stroke-width="1.5"/>
                                <line x1="100" y1="30" x2="100" y2="172" stroke="#E8D3B9" stroke-width="1.2" stroke-opacity="0.55"/>
                            </svg>
                        </div>

                        <!-- Center Embossed Monogram / Wax Emblem -->
                        <div id="heart-center-emblem" class="absolute inset-0 flex items-center justify-center pointer-events-none transition-opacity duration-500">
                            <span class="font-script text-3xl sm:text-4xl text-cream/90 drop-shadow-[0_2px_4px_rgba(0,0,0,0.45)] translate-y-[-6px]">Open</span>
                        </div>
                    </div>
                </div>

                <!-- Unfolding Love Letter Card -->
                <div id="letter-card" class="letter-reveal stationery-card absolute inset-x-0 mx-auto w-full max-w-lg rounded-2xl p-7 sm:p-11 text-center shadow-2xl">
                    <div class="text-velvet text-xl mb-3 opacity-80">❦</div>
                    <p id="letter-recipient" class="font-serif italic text-espresso-light text-base sm:text-lg mb-2"></p>
                    <h2 id="letter-headline" class="font-script text-5xl sm:text-6xl text-velvet-dark leading-tight mb-5 drop-shadow-sm">
                        I love u
                    </h2>
                    <div class="w-16 h-[1px] bg-gradient-to-r from-transparent via-espresso/40 to-transparent mx-auto mb-6"></div>
                    <div id="letter-body" class="font-body text-espresso-dark text-base sm:text-lg leading-relaxed whitespace-pre-line mb-7"></div>
                    <div class="pt-2">
                        <p id="letter-closing" class="font-serif italic text-velvet text-base sm:text-lg"></p>
                        <p id="letter-sender" class="font-script text-3xl text-espresso-dark mt-1"></p>
                    </div>
                </div>
            </div>

            <!-- Tap Prompt Below Closed Heart -->
            <p id="tap-prompt" class="mt-6 text-sm sm:text-base font-serif italic text-espresso animate-pulse transition-opacity duration-500">
                Tap the heart to open your message
            </p>

            <!-- Post-Open Controls -->
            <div id="post-open-controls" class="opacity-0 pointer-events-none transition-opacity duration-700 mt-10 flex flex-col items-center gap-3">
                <button type="button" id="btn-replay"
                    class="px-5 py-2.5 rounded-full border border-espresso/30 bg-cream-light/80 hover:bg-cream text-espresso-dark text-xs uppercase tracking-widest font-semibold transition-all flex items-center gap-2 shadow-sm">
                    <svg class="w-3.5 h-3.5 text-velvet" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
                    <span>Replay Animation</span>
                </button>
                <a href="?" id="link-create-own" class="text-xs font-body text-espresso-light hover:text-velvet-dark underline underline-offset-4 transition-colors mt-1">
                    Create your own love letter
                </a>
            </div>
        </section>

    </main>

    <!-- Self-Contained Zero-Backend Application Logic -->
    <script>
        (function () {
            // DOM Elements
            const creatorView = document.getElementById('creator-view');
            const recipientView = document.getElementById('recipient-view');

            const loveForm = document.getElementById('love-form');
            const inputRecipient = document.getElementById('input-recipient');
            const inputSender = document.getElementById('input-sender');
            const inputHeadline = document.getElementById('input-headline');
            const inputMessage = document.getElementById('input-message');
            const inputClosing = document.getElementById('input-closing');

            const btnLivePreview = document.getElementById('btn-live-preview');
            const sharePanel = document.getElementById('share-panel');
            const shareUrlInput = document.getElementById('share-url-input');
            const btnCopyLink = document.getElementById('btn-copy-link');
            const btnPreviewTheirView = document.getElementById('btn-preview-their-view');

            const btnBackToEditor = document.getElementById('btn-back-to-editor');
            const heartStage = document.getElementById('heart-stage');
            const heartCenterEmblem = document.getElementById('heart-center-emblem');
            const heartPromptHeader = document.getElementById('heart-prompt-header');
            const recipientForLabel = document.getElementById('recipient-for-label');
            const tapPrompt = document.getElementById('tap-prompt');
            const letterCard = document.getElementById('letter-card');
            const letterRecipient = document.getElementById('letter-recipient');
            const letterHeadline = document.getElementById('letter-headline');
            const letterBody = document.getElementById('letter-body');
            const letterClosing = document.getElementById('letter-closing');
            const letterSender = document.getElementById('letter-sender');
            const postOpenControls = document.getElementById('post-open-controls');
            const btnReplay = document.getElementById('btn-replay');

            const toastEl = document.getElementById('toast-message');
            const toastText = document.getElementById('toast-text');
            const toastIcon = document.getElementById('toast-icon');

            let isHeartOpened = false;
            let toastTimer = null;

            // Toast notification helper
            function showToast(message, icon = '✦') {
                toastText.textContent = message;
                toastIcon.textContent = icon;
                toastEl.classList.remove('opacity-0', 'pointer-events-none', '-translate-y-2');
                toastEl.classList.add('opacity-100', 'translate-y-0');

                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => {
                    toastEl.classList.add('opacity-0', 'pointer-events-none', '-translate-y-2');
                    toastEl.classList.remove('opacity-100', 'translate-y-0');
                }, 3000);
            }

            // Ambient floating background particles
            function createAmbientParticles() {
                const container = document.getElementById('ambient-container');
                const symbols = ['♥', '✦', '•', '❦'];
                const colors = ['rgba(139,30,36,0.28)', 'rgba(107,62,46,0.22)', 'rgba(166,38,57,0.2)', 'rgba(228,207,175,0.65)'];

                for (let i = 0; i < 18; i++) {
                    const el = document.createElement('span');
                    el.className = 'ambient-particle select-none';
                    el.textContent = symbols[i % symbols.length];
                    el.style.left = `${Math.random() * 100}vw`;
                    el.style.fontSize = `${10 + Math.random() * 14}px`;
                    el.style.color = colors[i % colors.length];
                    el.style.animationDuration = `${12 + Math.random() * 14}s`;
                    el.style.animationDelay = `-${Math.random() * 18}s`;
                    container.appendChild(el);
                }
            }

            // Heart-burst celebration particles
            function triggerHeartBurst(originEl) {
                const rect = originEl.getBoundingClientRect();
                const centerX = rect.left + rect.width / 2;
                const centerY = rect.top + rect.height / 2;
                const colors = ['#8B1E24', '#A62639', '#6E1414', '#E8D3B9', '#6B3E2E'];
                const symbols = ['♥', '❤', '✦', '❦'];

                for (let i = 0; i < 22; i++) {
                    const particle = document.createElement('span');
                    particle.className = 'burst-heart select-none';
                    particle.textContent = symbols[i % symbols.length];
                    particle.style.left = `${centerX}px`;
                    particle.style.top = `${centerY}px`;
                    particle.style.fontSize = `${14 + Math.random() * 18}px`;
                    particle.style.color = colors[i % colors.length];

                    const angle = (Math.PI * 2 * i) / 22 + (Math.random() - 0.5) * 0.4;
                    const distance = 90 + Math.random() * 150;
                    const tx = Math.cos(angle) * distance;
                    const ty = Math.sin(angle) * distance - 25;
                    const rot = (Math.random() - 0.5) * 140;
                    const sc = 0.6 + Math.random() * 0.9;

                    particle.style.setProperty('--tx', `${tx}px`);
                    particle.style.setProperty('--ty', `${ty}px`);
                    particle.style.setProperty('--rot', `${rot}deg`);
                    particle.style.setProperty('--sc', sc);

                    document.body.appendChild(particle);
                    setTimeout(() => particle.remove(), 1450);
                }
            }

            // UTF-8 safe URL-hash encoding & decoding (Zero backend needed)
            function encodeMessageHash(data) {
                const jsonStr = JSON.stringify(data);
                const bytes = new TextEncoder().encode(jsonStr);
                let binary = '';
                bytes.forEach((b) => { binary += String.fromCharCode(b); });
                return btoa(binary).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
            }

            function decodeMessageHash(encoded) {
                let base64 = encoded.replace(/-/g, '+').replace(/_/g, '/');
                while (base64.length % 4) base64 += '=';
                const binary = atob(base64);
                const bytes = new Uint8Array(binary.length);
                for (let i = 0; i < binary.length; i++) {
                    bytes[i] = binary.charCodeAt(i);
                }
                const jsonStr = new TextDecoder().decode(bytes);
                return JSON.parse(jsonStr);
            }

            // Collect form data
            function getFormData() {
                return {
                    recipient: inputRecipient.value.trim(),
                    sender: inputSender.value.trim(),
                    headline: inputHeadline.value.trim() || 'I love u',
                    message: inputMessage.value.trim() || 'You mean the world to me.',
                    closing: inputClosing.value.trim()
                };
            }

            // Open Recipient View
            function openRecipientView(data, isPreview = false) {
                recipientForLabel.textContent = data.recipient ? `For ${data.recipient}` : '';
                letterRecipient.textContent = data.recipient ? `Dearest ${data.recipient},` : '';
                letterHeadline.textContent = data.headline || 'I love u';
                letterBody.textContent = data.message || '';
                letterClosing.textContent = data.closing || '';
                letterSender.textContent = data.sender ? `— ${data.sender}` : '';

                recipientForLabel.style.display = data.recipient ? 'block' : 'none';
                letterRecipient.style.display = data.recipient ? 'block' : 'none';
                letterClosing.style.display = data.closing ? 'block' : 'none';
                letterSender.style.display = data.sender ? 'block' : 'none';

                if (isPreview) {
                    btnBackToEditor.classList.remove('hidden-view');
                } else {
                    btnBackToEditor.classList.add('hidden-view');
                }

                resetHeartAnimation();
                creatorView.classList.add('hidden-view');
                recipientView.classList.remove('hidden-view');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            function resetHeartAnimation() {
                isHeartOpened = false;
                heartStage.classList.remove('heart-open');
                heartStage.classList.add('heart-closed');
                heartCenterEmblem.style.opacity = '1';
                heartPromptHeader.style.opacity = '1';
                tapPrompt.style.opacity = '1';
                letterCard.classList.remove('is-visible');
                postOpenControls.classList.add('opacity-0', 'pointer-events-none');
            }

            function triggerOpenHeart() {
                if (isHeartOpened) return;
                isHeartOpened = true;

                heartStage.classList.remove('heart-closed');
                heartStage.classList.add('heart-open');
                heartCenterEmblem.style.opacity = '0';
                heartPromptHeader.style.opacity = '0';
                tapPrompt.style.opacity = '0';

                triggerHeartBurst(heartStage);

                setTimeout(() => {
                    letterCard.classList.add('is-visible');
                }, 150);

                setTimeout(() => {
                    postOpenControls.classList.remove('opacity-0', 'pointer-events-none');
                }, 1100);
            }

            // Event Listeners
            heartStage.addEventListener('click', triggerOpenHeart);
            heartStage.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    triggerOpenHeart();
                }
            });

            btnReplay.addEventListener('click', () => {
                resetHeartAnimation();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });

            btnBackToEditor.addEventListener('click', () => {
                recipientView.classList.add('hidden-view');
                creatorView.classList.remove('hidden-view');
                window.scrollTo({ top: 0, behavior: 'smooth' });
            });

            btnLivePreview.addEventListener('click', () => openRecipientView(getFormData(), true));
            btnPreviewTheirView.addEventListener('click', () => openRecipientView(getFormData(), true));

            loveForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const payload = getFormData();
                if (!payload.message) {
                    showToast('Please write a short message first.', '♥');
                    return;
                }

                const baseUrl = window.location.href.split('?')[0].split('#')[0];
                const encoded = encodeMessageHash(payload);
                const shareUrl = `${baseUrl}#msg=${encoded}`;

                shareUrlInput.value = shareUrl;
                sharePanel.classList.remove('hidden-view');
                sharePanel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
                showToast('Your private link is ready!', '❤');
            });

            btnCopyLink.addEventListener('click', () => {
                if (!shareUrlInput.value) return;
                shareUrlInput.select();
                shareUrlInput.setSelectionRange(0, 99999);
                try {
                    document.execCommand('copy');
                    showToast('Private link copied to clipboard!', '❤');
                } catch (err) {
                    showToast('Please copy the link from the box.', '✦');
                }
            });

            // Boot & URL-hash detection
            function boot() {
                createAmbientParticles();
                const hash = window.location.hash || '';
                if (hash.startsWith('#msg=')) {
                    try {
                        const data = decodeMessageHash(hash.slice(5));
                        openRecipientView(data, false);
                    } catch (err) {
                        console.error('Invalid message hash:', err);
                        creatorView.classList.remove('hidden-view');
                        showToast('This link looks incomplete. Create a new note below.', '✦');
                    }
                }
            }

            window.addEventListener('DOMContentLoaded', boot);
        })();
    </script>
</body>
</html>
```