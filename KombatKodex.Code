# KombatCodex
This Website helps u learn about MK characters I made it with help
```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mortal Kombat: Kompendium</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Google Fonts: Cinzel for ancient scroll headers & Inter for clean readability -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#0b0b0f',
            charcoal: '#14141c',
            crimson: '#b91c1c',
            blood: '#7f1d1d',
            ember: '#f59e0b',
            gold: '#d97706',
          },
          fontFamily: {
            display: ['Cinzel', 'serif'],
            sans: ['Inter', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    /* Custom scrollbars and subtle arcade glow aesthetics */
    body {
      background-color: #0b0b0f;
      color: #f3f4f6;
      background-image:
        radial-gradient(circle at 15% 15%, rgba(185, 28, 28, 0.14), transparent 35%),
        radial-gradient(circle at 85% 25%, rgba(245, 158, 11, 0.10), transparent 35%),
        radial-gradient(circle at 50% 85%, rgba(127, 29, 29, 0.12), transparent 40%);
      background-attachment: fixed;
    }

    .scroll-border {
      border: 1px solid rgba(245, 158, 11, 0.25);
      box-shadow: 0 0 25px rgba(0, 0, 0, 0.65), inset 0 0 20px rgba(245, 158, 11, 0.04);
    }

    .card-hover {
      transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
    }
    .card-hover:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.7), 0 0 18px var(--aura-color, rgba(245, 158, 11, 0.35));
      border-color: var(--aura-color, #f59e0b);
    }

    /* Subtle dragon-scale / scroll texture overlay */
    .dragon-bg {
      background-image: repeating-linear-gradient(
        45deg,
        rgba(255, 255, 255, 0.015) 0px,
        rgba(255, 255, 255, 0.015) 1px,
        transparent 1px,
        transparent 12px
      );
    }

    /* Custom modal animation */
    @keyframes modalFadeIn {
      from { opacity: 0; transform: scale(0.96) translateY(12px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }
    .modal-animate {
      animation: modalFadeIn 0.22s ease-out forwards;
    }

    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0b0f;
    }
    ::-webkit-scrollbar-thumb {
      background: #3f1d24;
      border-radius: 9999px;
      border: 1px solid rgba(245, 158, 11, 0.2);
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #b91c1c;
    }
  </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col dragon-bg">

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-obsidian/90 backdrop-blur-md border-b border-ember/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#top" class="flex items-center gap-3 group">
        <!-- Custom inline SVG Dragon Medallion -->
        <div class="w-10 h-10 rounded-full bg-gradient-to-br from-crimson to-black border border-ember/60 flex items-center justify-center shadow-lg group-hover:scale-105 transition">
          <svg viewBox="0 0 24 24" class="w-6 h-6 text-ember fill-current" aria-hidden="true">
            <path d="M12 2C7 2 3 6 3 11c0 3.2 1.7 6 4.2 7.6L6 21l3.6-1.2c.8.2 1.6.2 2.4.2 5 0 9-4 9-9S17 2 12 2zm1 13.5c-1.8 0-3.2-.9-3.9-2.2.7.2 1.4.2 2-.1 1-.5 1.3-1.6.8-2.4-.5-.9-1.6-1.2-2.6-.7.4-1.6 1.9-2.6 3.7-2.6 2.1 0 3.8 1.7 3.8 3.8S15.1 15.5 13 15.5z"/>
          </svg>
        </div>
        <div>
          <span class="font-display text-lg sm:text-xl font-black tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-amber-300 via-ember to-red-500">
            MK: KOMPENDIUM
          </span>
          <span class="hidden sm:block text-[10px] uppercase tracking-[0.25em] text-gray-400 -mt-1">
            Lore & Combat Archive
          </span>
        </div>
      </a>

      <nav class="hidden md:flex items-center gap-6 text-sm font-medium">
        <a href="#roster" class="text-gray-300 hover:text-ember transition">Roster</a>
        <a href="#realms" class="text-gray-300 hover:text-ember transition">Realms &amp; Lore</a>
        <a href="#outfits-spotlight" class="text-gray-300 hover:text-ember transition">Outfits &amp; Styles</a>
        <a href="#trivia" class="px-4 py-1.5 rounded-full bg-crimson/20 border border-crimson/50 text-amber-300 hover:bg-crimson hover:text-white transition">
          Quiz / Trivia
        </a>
      </nav>

      <!-- Mobile menu button -->
      <button id="mobileMenuBtn" class="md:hidden p-2 rounded-lg text-gray-300 hover:text-ember hover:bg-white/5 transition" aria-label="Toggle Menu">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
      </button>
    </div>

    <!-- Mobile Dropdown Nav -->
    <div id="mobileMenu" class="hidden md:hidden bg-charcoal border-b border-ember/20 px-4 py-3 space-y-2 text-sm">
      <a href="#roster" class="block py-2 text-gray-200 hover:text-ember">Roster</a>
      <a href="#realms" class="block py-2 text-gray-200 hover:text-ember">Realms &amp; Lore</a>
      <a href="#outfits-spotlight" class="block py-2 text-gray-200 hover:text-ember">Outfits &amp; Styles</a>
      <a href="#trivia" class="block py-2 text-ember font-semibold">Quiz / Trivia</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="top" class="relative overflow-hidden py-14 sm:py-20 px-4 sm:px-6 lg:px-8 border-b border-ember/15">
    <div class="max-w-5xl mx-auto text-center relative z-10">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-crimson/15 border border-crimson/40 text-amber-300 text-xs uppercase tracking-[0.2em] mb-5">
        <span class="w-2 h-2 rounded-full bg-ember animate-pulse"></span>
        Sacred Scrolls of the Tournament
      </div>
      <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-black tracking-wide text-white drop-shadow-lg">
        MORTAL KOMBAT:
        <span class="block mt-1 text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-ember to-red-600">
          KOMPENDIUM
        </span>
      </h1>
      <p class="mt-5 max-w-2xl mx-auto text-gray-300 text-base sm:text-lg leading-relaxed">
        Explore the origin stories, supernatural powers, tournament motivations, and iconic attire—including classic barefoot martial arts and royal Edenian designs—of the realms' most legendary kombatants.
      </p>
      <div class="mt-8 flex flex-wrap justify-center gap-4">
        <a href="#roster" class="px-6 py-3 rounded-xl bg-gradient-to-r from-crimson to-red-700 hover:from-red-600 hover:to-amber-600 text-white font-semibold shadow-lg shadow-red-900/40 transition transform hover:-translate-y-0.5">
          Explore the Roster (14)
        </a>
        <button id="quickBarefootFilterBtn" class="px-6 py-3 rounded-xl bg-charcoal hover:bg-white/10 border border-ember/40 text-amber-300 font-semibold transition transform hover:-translate-y-0.5">
          View Barefoot Fighters
        </button>
      </div>
    </div>
  </section>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-12 space-y-20">

    <!-- 2. Interactive Character Roster & Filter Bar -->
    <section id="roster" class="scroll-mt-24">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
        <div>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-white flex items-center gap-3">
            <span class="w-2 h-8 bg-gradient-to-b from-ember to-crimson rounded-full"></span>
            Kombatant Roster
          </h2>
          <p class="text-sm text-gray-400 mt-1">
            Click any fighter card to open their full archive scroll (Origin, Motivation, Powers, and Outfits).
          </p>
        </div>
        <div id="rosterCount" class="text-xs uppercase tracking-widest text-amber-300 bg-charcoal/80 border border-ember/25 px-3 py-1.5 rounded-lg self-start md:self-auto">
          Showing 14 of 14 Fighters
        </div>
      </div>

      <!-- Search & Filters Box -->
      <div class="bg-charcoal/90 scroll-border rounded-2xl p-4 sm:p-5 mb-8 space-y-4">
        <div class="relative">
          <svg class="w-5 h-5 text-gray-400 absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z"/>
          </svg>
          <input
            id="searchInput"
            type="text"
            placeholder="Search by name, alias, realm, or power (e.g., Kitana, blood magic, hellfire, barefoot)..."
            class="w-full pl-11 pr-4 py-3 rounded-xl bg-obsidian border border-white/10 focus:border-ember focus:ring-1 focus:ring-ember outline-none text-sm text-gray-100 placeholder-gray-500 transition"
          />
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <!-- Realm Filters -->
          <div>
            <p class="text-[11px] uppercase tracking-wider text-gray-400 mb-2 font-semibold">Filter by Realm</p>
            <div id="realmFilters" class="flex flex-wrap gap-2">
              <!-- Populated by JS -->
            </div>
          </div>

          <!-- Style / Trait Filters -->
          <div>
            <p class="text-[11px] uppercase tracking-wider text-gray-400 mb-2 font-semibold">Filter by Style / Trait</p>
            <div id="traitFilters" class="flex flex-wrap gap-2">
              <!-- Populated by JS -->
            </div>
          </div>
        </div>
      </div>

      <!-- Roster Grid -->
      <div id="rosterGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
        <!-- Populated dynamically by JavaScript -->
      </div>

      <!-- Empty State -->
      <div id="emptyState" class="hidden text-center py-16 bg-charcoal/60 rounded-2xl border border-white/10">
        <p class="font-display text-xl text-amber-300">No Kombatants Found</p>
        <p class="text-sm text-gray-400 mt-1">Try adjusting your search query or clearing your realm/trait filters.</p>
        <button id="resetFiltersBtn" class="mt-4 px-5 py-2 rounded-lg bg-crimson/80 hover:bg-crimson text-white text-sm font-medium transition">
          Reset All Filters
        </button>
      </div>
    </section>

    <!-- Outfits & Styles Spotlight Section -->
    <section id="outfits-spotlight" class="scroll-mt-24 bg-charcoal/80 scroll-border rounded-3xl p-6 sm:p-8">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
        <div>
          <h2 class="font-display text-2xl sm:text-3xl font-bold text-white">
            Outfits &amp; <span class="text-ember">Barefoot Martial Styles</span>
          </h2>
          <p class="text-sm text-gray-300 mt-1 max-w-2xl">
            Across Mortal Kombat history, attire reflects a fighter's realm, discipline, and supernatural nature. Many warriors favor barefoot or lightly wrapped stances for grounded agility, sensory connection, or royal Edenian tradition.
          </p>
        </div>
        <button id="spotlightFilterBtn" class="self-start px-4 py-2 rounded-xl bg-amber-500/15 border border-amber-500/40 text-amber-300 hover:bg-amber-500 hover:text-black text-sm font-semibold transition">
          Filter Roster to Barefoot
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-5">
          <div class="text-xs uppercase tracking-widest text-amber-400 font-semibold mb-2">Edenian Royal Elegance</div>
          <h3 class="font-display text-lg text-white mb-2">Silks, Sashes &amp; Barefoot Grace</h3>
          <p class="text-sm text-gray-400 leading-relaxed">
            Fighters like <strong class="text-gray-200">Sindel</strong>, <strong class="text-gray-200">Kitana</strong>, <strong class="text-gray-200">Jade</strong>, and <strong class="text-gray-200">Mileena</strong> have worn iconic open-foot, sash-wrapped, or barefoot alternate costumes that emphasize acrobatic aerial kicks and royal ceremonial silhouettes.
          </p>
        </div>
        <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-5">
          <div class="text-xs uppercase tracking-widest text-red-400 font-semibold mb-2">Blood &amp; Netherrealm Ascetics</div>
          <h3 class="font-display text-lg text-white mb-2">Mystic Wraps &amp; Winged Predators</h3>
          <p class="text-sm text-gray-400 leading-relaxed">
            <strong class="text-gray-200">Nitara</strong> fights barefoot to match her agile vampire anatomy, <strong class="text-gray-200">Ashrah</strong> embodies purified demon-hunter robes, and <strong class="text-gray-200">Skarlet</strong> channels raw blood magic through form-fitting crimson wraps.
          </p>
        </div>
        <div class="bg-obsidian/80 border border-white/10 rounded-2xl p-5">
          <div class="text-xs uppercase tracking-widest text-emerald-400 font-semibold mb-2">Primal &amp; Monk Traditions</div>
          <h3 class="font-display text-lg text-white mb-2">Grounded Power &amp; Claws</h3>
          <p class="text-sm text-gray-400 leading-relaxed">
            <strong class="text-gray-200">Liu Kang</strong>'s classic Shaolin looks honor traditional monk footwork, while Outworld warriors like <strong class="text-gray-200">Reptile</strong>, <strong class="text-gray-200">Baraka</strong>, and <strong class="text-gray-200">Goro</strong> fight barefoot for natural traction and lethal beast-like balance.
          </p>
        </div>
      </div>
    </section>

    <!-- 4. Interactive Realms & Timeline Section -->
    <section id="realms" class="scroll-mt-24">
      <div class="mb-6">
        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white flex items-center gap-3">
          <span class="w-2 h-8 bg-gradient-to-b from-ember to-crimson rounded-full"></span>
          Realms &amp; Sacred Lore
        </h2>
        <p class="text-sm text-gray-400 mt-1">
          Select a realm below to inspect its history, ruling powers, and role in the Mortal Kombat tournament.
        </p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6" id="realmCards">
        <!-- Populated by JS -->
      </div>

      <!-- Active Realm Details Panel -->
      <div id="realmDetailPanel" class="bg-charcoal/90 scroll-border rounded-2xl p-6 sm:p-8 transition-all">
        <!-- Populated by JS -->
      </div>
    </section>

    <!-- 5. Interactive Lore Trivia Mini-Game -->
    <section id="trivia" class="scroll-mt-24">
      <div class="bg-charcoal/90 scroll-border rounded-3xl p-6 sm:p-8 max-w-4xl mx-auto">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-white/10 pb-5 mb-6">
          <div>
            <h2 class="font-display text-2xl sm:text-3xl font-bold text-white">
              Test Your Might: <span class="text-ember">Lore Trivia</span>
            </h2>
            <p class="text-sm text-gray-400 mt-1">5 quick questions covering origins, powers, motivations, and outfits.</p>
          </div>
          <div class="flex items-center gap-3">
            <span id="quizProgress" class="text-xs uppercase tracking-widest text-gray-300 bg-obsidian px-3 py-1.5 rounded-lg border border-white/10">
              Question 1 / 5
            </span>
            <span id="quizScore" class="text-xs uppercase tracking-widest text-amber-300 bg-amber-500/10 px-3 py-1.5 rounded-lg border border-amber-500/30">
              Score: 0
            </span>
          </div>
        </div>

        <div id="quizContainer">
          <!-- Populated dynamically by JS -->
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="border-t border-ember/15 bg-obsidian py-8 px-4 text-center text-xs text-gray-500">
    <p class="font-display text-amber-400/80 tracking-widest text-sm mb-1">MORTAL KOMBAT: KOMPENDIUM</p>
    <p>Interactive fan lore encyclopedia built with stylized SVG emblems &amp; pure CSS aura effects. All character concepts &amp; lore inspired by classic Mortal Kombat mythology.</p>
  </footer>

  <!-- Character Detail Modal / Drawer -->
  <div id="characterModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-6 bg-black/80 backdrop-blur-sm">
    <div class="relative w-full max-w-4xl max-h-[92vh] bg-charcoal scroll-border rounded-3xl overflow-hidden flex flex-col modal-animate">
      <!-- Modal Header -->
      <div id="modalHeader" class="relative p-5 sm:p-7 border-b border-white/10 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div class="flex items-center gap-4">
          <div id="modalEmblem" class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl flex items-center justify-center border border-white/20 shadow-xl shrink-0">
            <!-- SVG emblem injected here -->
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2 mb-1" id="modalBadges">
              <!-- Badges injected here -->
            </div>
            <h3 id="modalName" class="font-display text-2xl sm:text-3xl font-black text-white">Character Name</h3>
            <p id="modalTitle" class="text-sm text-amber-300 font-medium">Title / Alias</p>
          </div>
        </div>
        <button id="closeModalBtn" class="absolute top-4 right-4 sm:static w-10 h-10 rounded-full bg-white/10 hover:bg-crimson text-white flex items-center justify-center transition" aria-label="Close modal">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Tab Bar -->
      <div class="flex overflow-x-auto border-b border-white/10 bg-obsidian/70 px-4 sm:px-6 gap-2" id="modalTabs">
        <button data-tab="origin" class="tab-btn whitespace-nowrap px-4 py-3 text-sm font-semibold border-b-2 transition">Origin Story</button>
        <button data-tab="motivation" class="tab-btn whitespace-nowrap px-4 py-3 text-sm font-semibold border-b-2 transition">Why They Fight</button>
        <button data-tab="powers" class="tab-btn whitespace-nowrap px-4 py-3 text-sm font-semibold border-b-2 transition">Powers &amp; Acquisition</button>
        <button data-tab="outfits" class="tab-btn whitespace-nowrap px-4 py-3 text-sm font-semibold border-b-2 transition">Outfits &amp; Styles</button>
      </div>

      <!-- Modal Body -->
      <div id="modalBody" class="p-5 sm:p-7 overflow-y-auto flex-1 space-y-5 text-gray-200 leading-relaxed text-sm sm:text-base">
        <!-- Dynamic tab content injected here -->
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. CHARACTER DATABASE (14 Iconic Fighters)
    // ==========================================
    const characters = [
      {
        id: 'scorpion',
        name: 'Scorpion',
        alias: 'Hanzo Hasashi',
        realm: 'Netherrealm',
        traits: ['Elemental', 'Sorcery/Magic'],
        barefoot: false,
        aura: '#f59e0b',
        gradient: 'from-amber-600/40 v
