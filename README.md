<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>KhmerTok - វីដេអូខ្លី & ពិភពលោក</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Font: Kantumruy Pro -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            background-color: #050505;
            font-family: 'Kantumruy Pro', sans-serif;
            overflow: hidden;
            color: #fff;
        }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        #app-shell {
            width: 100%;
            height: 100%;
            max-width: 440px;
            margin: 0 auto;
            position: relative;
            background: #000;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0, 0, 0, 0.9);
        }

        #video-feed {
            width: 100%;
            height: 100%;
            overflow-y: scroll;
            scroll-snap-type: y mandatory;
            scroll-behavior: smooth;
        }

        .video-item {
            width: 100%;
            height: 100%;
            scroll-snap-align: start;
            scroll-snap-stop: always;
            position: relative;
            overflow: hidden;
            background: #111;
        }

        .video-canvas {
            width: 100%;
            height: 100%;
            display: block;
            object-fit: cover;
        }

        .bottom-gradient {
            background: linear-gradient(0deg, rgba(0,0,0,0.85) 0%, rgba(0,0,0,0.35) 55%, rgba(0,0,0,0) 100%);
        }
        .top-gradient {
            background: linear-gradient(180deg, rgba(0,0,0,0.72) 0%, rgba(0,0,0,0) 100%);
        }

        @keyframes spinDisc {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .spin-disc { animation: spinDisc 4s linear infinite; }

        @keyframes marquee {
            0% { transform: translateX(0%); }
            100% { transform: translateX(-50%); }
        }
        .marquee-track {
            display: inline-flex;
            white-space: nowrap;
            animation: marquee 8s linear infinite;
        }

        @keyframes floatHeart {
            0% { transform: translate(-50%, -50%) scale(0) rotate(-15deg); opacity: 1; }
            35% { transform: translate(-50%, -65%) scale(1.25) rotate(8deg); opacity: 1; }
            100% { transform: translate(-50%, -140%) scale(1.6) rotate(0deg); opacity: 0; }
        }
        .heart-pop {
            position: absolute;
            pointer-events: none;
            color: #fe2c55;
            font-size: 90px;
            filter: drop-shadow(0 0 18px rgba(254, 44, 85, 0.75));
            animation: floatHeart 0.85s ease-out forwards;
            z-index: 30;
        }

        @keyframes likeBounce {
            0%, 100% { transform: scale(1); }
            40% { transform: scale(1.35); }
            70% { transform: scale(0.9); }
        }
        .like-bounce { animation: likeBounce 0.35s ease; }

        @keyframes toastFade {
            0% { opacity: 0; transform: translate(-50%, 10px); }
            15%, 85% { opacity: 1; transform: translate(-50%, 0); }
            100% { opacity: 0; transform: translate(-50%, -10px); }
        }
        .toast-anim { animation: toastFade 2s ease forwards; }

        .drawer-transition {
            transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
        }
    </style>
</head>
<body class="flex items-center justify-center">

    <div id="app-shell">
        <!-- 1. TOP BAR (Following | For You | Global) -->
        <header id="top-bar" class="fixed top-0 left-1/2 -translate-x-1/2 w-full max-w-[440px] z-30 top-gradient px-3 pt-4 pb-6 flex items-center justify-between pointer-events-none">
            <button id="btn-live" class="pointer-events-auto text-white/85 hover:text-white text-base px-2 py-1" title="ផ្សាយផ្ទាល់">
                <i class="fa-solid fa-tv"></i>
            </button>

            <div class="pointer-events-auto flex items-center gap-3.5 text-[14px] font-semibold tracking-wide">
                <button id="tab-following" data-feed="following" class="feed-tab text-white/60 hover:text-white transition relative pb-1">
                    កំពុងតាមដាន
                    <span class="tab-indicator hidden absolute bottom-0 left-1/2 -translate-x-1/2 w-6 h-[3px] bg-white rounded-full"></span>
                </button>
                <span class="text-white/25">|</span>
                <button id="tab-foryou" data-feed="foryou" class="feed-tab text-white transition relative pb-1">
                    សម្រាប់អ្នក
                    <span class="tab-indicator absolute bottom-0 left-1/2 -translate-x-1/2 w-6 h-[3px] bg-white rounded-full"></span>
                </button>
                <span class="text-white/25">|</span>
                <button id="tab-global" data-feed="global" class="feed-tab text-white/60 hover:text-white transition relative pb-1 flex items-center gap-1">
                    <i class="fa-solid fa-globe text-[12px]"></i> ពិភពលោក
                    <span class="tab-indicator hidden absolute bottom-0 left-1/2 -translate-x-1/2 w-6 h-[3px] bg-[#25f4ee] rounded-full"></span>
                </button>
            </div>

            <button id="btn-search" class="pointer-events-auto text-white/90 hover:text-white text-base px-2 py-1" title="ស្វែងរក">
                <i class="fa-solid fa-magnifying-glass"></i>
            </button>
        </header>

        <!-- 2. VERTICAL SCROLL-SNAP VIDEO FEED -->
        <main id="video-feed" class="no-scrollbar"></main>

        <!-- 3. COMMENT DRAWER -->
        <div id="comment-backdrop" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-black/50 z-40"></div>
        <div id="comment-drawer" class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[440px] h-[62%] bg-[#161823] rounded-t-2xl z-50 flex flex-col transform translate-y-full drawer-transition border-t border-white/10">
            <div class="flex items-center justify-between px-4 py-3 border-b border-white/10">
                <div class="w-6"></div>
                <h3 class="text-sm font-semibold" id="comment-count-header">0 មតិយោបល់</h3>
                <button id="close-comments" class="text-white/70 hover:text-white w-6 h-6 flex items-center justify-center">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div id="comments-list" class="flex-1 overflow-y-auto px-4 py-3 space-y-4 no-scrollbar"></div>
            <form id="comment-form" class="p-3 border-t border-white/10 flex items-center gap-2 bg-[#161823]">
                <div class="w-8 h-8 rounded-full bg-gradient-to-tr from-[#fe2c55] to-[#25f4ee] flex items-center justify-center text-xs font-bold shrink-0">
                    ខ្ញុំ
                </div>
                <input id="comment-input" type="text" placeholder="សរសេរមតិយោបល់..." class="flex-1 bg-white/10 text-sm text-white placeholder-white/50 rounded-full px-4 py-2 outline-none focus:ring-1 focus:ring-[#fe2c55]">
                <button type="submit" class="w-9 h-9 rounded-full bg-[#fe2c55] hover:bg-[#e02449] text-white flex items-center justify-center shrink-0 transition">
                    <i class="fa-solid fa-paper-plane text-sm"></i>
                </button>
            </form>
        </div>

        <!-- 4. CREATE POST MODAL -->
        <div id="create-modal" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-black/75 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="w-full bg-[#1a1c28] border border-white/10 rounded-2xl p-5 shadow-2xl">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-base font-bold flex items-center gap-2">
                        <i class="fa-solid fa-video text-[#fe2c55]"></i> បង្កើតវីដេអូថ្មី
                    </h3>
                    <button id="close-create" class="text-white/60 hover:text-white">
                        <i class="fa-solid fa-xmark text-xl"></i>
                    </button>
                </div>
                <form id="create-form" class="space-y-4">
                    <div>
                        <label class="block text-xs text-white/70 mb-1">ជ្រើសរើសផ្ទៃខាងក្រោយ (Visual Theme)</label>
                        <select id="new-theme" class="w-full bg-white/10 border border-white/15 rounded-xl px-3 py-2.5 text-sm text-white outline-none">
                            <option value="neon" class="bg-[#1a1c28]">Neon Cyber Waves</option>
                            <option value="sunset" class="bg-[#1a1c28]">ថ្ងៃលិចមាត់ទន្លេ (Sunset Glow)</option>
                            <option value="aurora" class="bg-[#1a1c28]">ពន្លឺអូរ៉ូរ៉ា (Aurora)</option>
                            <option value="stars" class="bg-[#1a1c28]">ផ្កាយរាត្រី (Starfield)</option>
                            <option value="cyberpunk" class="bg-[#1a1c28]">ទីក្រុង Cyberpunk (Tokyo/Global)</option>
                            <option value="ocean" class="bg-[#1a1c28]">រលកសមុទ្រ (Ocean Wave)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-white/70 mb-1">ចំណងជើង / Caption</label>
                        <textarea id="new-caption" rows="3" required placeholder="សរសេរអ្វីមួយអំពីវីដេអូរបស់អ្នក..." class="w-full bg-white/10 border border-white/15 rounded-xl px-3 py-2 text-sm text-white placeholder-white/40 outline-none focus:border-[#fe2c55]"></textarea>
                    </div>
                    <div>
                        <label class="block text-xs text-white/70 mb-1">Hashtags (ដកឃ្លាមួយៗ)</label>
                        <input id="new-hashtags" type="text" placeholder="#KhmerTok #Global #Music" class="w-full bg-white/10 border border-white/15 rounded-xl px-3 py-2 text-sm text-white placeholder-white/40 outline-none focus:border-[#fe2c55]">
                    </div>
                    <button type="submit" class="w-full py-3 rounded-xl bg-gradient-to-r from-[#fe2c55] to-[#ff5e7d] font-bold text-sm text-white shadow-lg hover:brightness-110 transition">
                        បង្ហោះចូល Feed
                    </button>
                </form>
            </div>
        </div>

        <!-- 5. EDIT PROFILE MODAL -->
        <div id="edit-profile-modal" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-black/75 backdrop-blur-sm z-50 flex items-center justify-center p-4">
            <div class="w-full bg-[#1a1c28] border border-white/10 rounded-2xl p-5 shadow-2xl">
                <div class="flex items-center justify-between mb-4">
                    <h3 class="text-base font-bold">កែសម្រួលប្រវត្តិរូប</h3>
                    <button id="close-edit-profile" class="text-white/60 hover:text-white">
                        <i class="fa-solid fa-xmark text-xl"></i>
                    </button>
                </div>
                <form id="edit-profile-form" class="space-y-4">
                    <div>
                        <label class="block text-xs text-white/70 mb-1">ឈ្មោះគណនី</label>
                        <input id="edit-name-input" type="text" class="w-full bg-white/10 border border-white/15 rounded-xl px-3 py-2 text-sm text-white outline-none focus:border-[#fe2c55]">
                    </div>
                    <div>
                        <label class="block text-xs text-white/70 mb-1">ជីវប្រវត្តិខ្លី (Bio)</label>
                        <textarea id="edit-bio-input" rows="2" class="w-full bg-white/10 border border-white/15 rounded-xl px-3 py-2 text-sm text-white outline-none focus:border-[#fe2c55]"></textarea>
                    </div>
                    <button type="submit" class="w-full py-2.5 rounded-xl bg-[#fe2c55] font-bold text-sm text-white hover:brightness-110 transition">
                        រក្សាទុក
                    </button>
                </form>
            </div>
        </div>

        <!-- 6. DISCOVER / SEARCH VIEW -->
        <section id="discover-view" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-[#0b0c10] z-20 flex flex-col overflow-y-auto no-scrollbar pb-[74px]">
            <div class="sticky top-0 bg-[#0b0c10]/95 backdrop-blur-md z-10 px-4 pt-4 pb-3 border-b border-white/10 space-y-3">
                <div class="flex items-center gap-2 bg-white/10 rounded-xl px-3 py-2.5 border border-white/10 focus-within:border-[#fe2c55]">
                    <i class="fa-solid fa-magnifying-glass text-white/50 text-sm"></i>
                    <input id="discover-search-input" type="text" placeholder="ស្វែងរកវីដេអូ, #hashtag, ឬ @គណនី..." class="flex-1 bg-transparent text-sm text-white placeholder-white/45 outline-none">
                    <button id="clear-search-btn" class="hidden text-white/50 hover:text-white text-xs">
                        <i class="fa-solid fa-circle-xmark"></i>
                    </button>
                </div>
                <!-- Trending Hashtag Chips -->
                <div id="hashtag-chips" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
                    <button data-tag="" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-[#fe2c55] text-white">ទាំងអស់</button>
                    <button data-tag="#KhmerTok" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#KhmerTok</button>
                    <button data-tag="#Global" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#Global</button>
                    <button data-tag="#Music" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#Music</button>
                    <button data-tag="#Remix" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#Remix</button>
                    <button data-tag="#Travel" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#Travel</button>
                    <button data-tag="#Dance" class="tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-white/10 text-white/80 hover:bg-white/20">#Dance</button>
                </div>
            </div>

            <div class="px-4 py-3 flex items-center justify-between">
                <h2 class="text-sm font-bold flex items-center gap-2">
                    <i class="fa-solid fa-fire text-[#fe2c55]"></i> វីដេអូពេញនិយម
                </h2>
                <span id="discover-count" class="text-xs text-white/50">0 វីដេអូ</span>
            </div>

            <div id="discover-grid" class="grid grid-cols-2 gap-2.5 px-4 pb-6"></div>
        </section>

        <!-- 7. INBOX / MESSAGES VIEW -->
        <section id="inbox-view" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-[#0b0c10] z-20 flex flex-col overflow-y-auto no-scrollbar pb-[74px]">
            <div class="sticky top-0 bg-[#0b0c10]/95 backdrop-blur-md z-10 px-4 py-3.5 border-b border-white/10 flex items-center justify-between">
                <div class="w-8"></div>
                <h2 class="text-[16px] font-bold">ប្រអប់សារ</h2>
                <button id="inbox-new-btn" class="text-white/80 hover:text-white text-lg w-8 h-8 flex items-center justify-center">
                    <i class="fa-regular fa-pen-to-square"></i>
                </button>
            </div>

            <!-- Active Now Horizontal Row -->
            <div class="px-4 py-3 border-b border-white/10">
                <p class="text-[11px] font-semibold text-white/50 mb-2.5">កំពុងអនឡាញ</p>
                <div id="inbox-active-row" class="flex items-center gap-4 overflow-x-auto no-scrollbar"></div>
            </div>

            <!-- Conversation List -->
            <div id="conversations-list" class="divide-y divide-white/5"></div>
        </section>

        <!-- 7.5. FULL-SCREEN CHAT ROOM -->
        <section id="chat-room" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-[#0b0c10] z-40 flex flex-col">
            <div class="px-3 py-3 border-b border-white/10 bg-[#12141d] flex items-center gap-3">
                <button id="chat-back-btn" class="w-9 h-9 rounded-full hover:bg-white/10 flex items-center justify-center text-white">
                    <i class="fa-solid fa-chevron-left text-lg"></i>
                </button>
                <div id="chat-room-avatar" class="w-10 h-10 rounded-full bg-gradient-to-tr from-[#fe2c55] to-[#25f4ee] flex items-center justify-center font-bold text-sm shrink-0"></div>
                <div class="flex-1 min-w-0">
                    <h3 id="chat-room-name" class="text-sm font-bold truncate">ឈ្មោះ</h3>
                    <p class="text-[11px] text-emerald-400 flex items-center gap-1">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 inline-block"></span> កំពុងអនឡាញ
                    </p>
                </div>
                <button class="w-9 h-9 rounded-full hover:bg-white/10 flex items-center justify-center text-white/75">
                    <i class="fa-solid fa-video text-sm"></i>
                </button>
            </div>

            <div id="chat-messages" class="flex-1 overflow-y-auto px-4 py-4 space-y-3 no-scrollbar"></div>

            <form id="chat-form" class="p-3 border-t border-white/10 bg-[#12141d] flex items-center gap-2">
                <input id="chat-input" type="text" placeholder="សរសេរសារ..." class="flex-1 bg-white/10 text-sm text-white placeholder-white/45 rounded-full px-4 py-2.5 outline-none focus:ring-1 focus:ring-[#fe2c55]">
                <button type="submit" class="w-10 h-10 rounded-full bg-[#fe2c55] hover:bg-[#e02449] text-white flex items-center justify-center shrink-0 transition active:scale-95">
                    <i class="fa-solid fa-paper-plane text-sm"></i>
                </button>
            </form>
        </section>

        <!-- 8. PROFILE VIEW OVERLAY -->
        <section id="profile-view" class="hidden fixed inset-0 max-w-[440px] mx-auto bg-[#0b0c10] z-20 flex flex-col overflow-y-auto no-scrollbar pb-[74px]">
            <div class="sticky top-0 bg-[#0b0c10]/95 backdrop-blur-md z-10 px-4 py-3.5 border-b border-white/10 flex items-center justify-between">
                <button id="profile-add-friend" class="text-white/80 hover:text-white text-lg w-8 h-8 flex items-center justify-center">
                    <i class="fa-solid fa-user-plus"></i>
                </button>
                <div class="flex items-center gap-1.5 font-bold text-[15px]">
                    <span id="profile-header-handle">@ខ្ញុំ_khmer</span>
                    <i class="fa-solid fa-chevron-down text-[10px] text-white/60"></i>
                </div>
                <button id="profile-menu-btn" class="text-white/80 hover:text-white text-lg w-8 h-8 flex items-center justify-center">
                    <i class="fa-solid fa-bars"></i>
                </button>
            </div>

            <div class="flex flex-col items-center px-4 pt-6 pb-4">
                <div class="w-24 h-24 rounded-full bg-gradient-to-tr from-[#fe2c55] via-pink-500 to-[#25f4ee] p-[3px] shadow-xl">
                    <div class="w-full h-full rounded-full bg-[#161823] flex items-center justify-center text-2xl font-bold text-white">
                        ខ្ញុំ
                    </div>
                </div>
                <h2 id="profile-name" class="mt-3 text-base font-bold">@ខ្ញុំ_khmer</h2>
                <p id="profile-bio" class="text-xs text-white/60 mt-1 text-center">អ្នកបង្កើតមាតិកាខ្មែរ • KhmerTok Creator 🇰🇭</p>

                <div class="flex items-center justify-center gap-7 mt-5">
                    <div class="flex flex-col items-center">
                        <span id="stat-following" class="text-base font-bold">0</span>
                        <span class="text-xs text-white/55">កំពុងតាមដាន</span>
                    </div>
                    <div class="w-px h-6 bg-white/10"></div>
                    <div class="flex flex-col items-center">
                        <span class="text-base font-bold">1.2K</span>
                        <span class="text-xs text-white/55">អ្នកតាមដាន</span>
                    </div>
                    <div class="w-px h-6 bg-white/10"></div>
                    <div class="flex flex-col items-center">
                        <span id="stat-likes" class="text-base font-bold">0</span>
                        <span class="text-xs text-white/55">ចូលចិត្ត</span>
                    </div>
                </div>

                <div class="flex items-center gap-2 mt-5 w-full max-w-[280px]">
                    <button id="btn-edit-profile" class="flex-1 py-2.5 rounded-lg bg-white/10 hover:bg-white/15 border border-white/15 text-sm font-semibold transition">
                        កែសម្រួលប្រវត្តិរូប
                    </button>
                    <button id="btn-share-profile" class="w-11 py-2.5 rounded-lg bg-white/10 hover:bg-white/15 border border-white/15 text-sm flex items-center justify-center transition">
                        <i class="fa-solid fa-share-nodes"></i>
                    </button>
                </div>
            </div>

            <div class="flex border-y border-white/10 sticky top-[52px] bg-[#0b0c10] z-10">
                <button data-ptab="posts" class="profile-tab-btn flex-1 py-3 text-white border-b-2 border-white flex items-center justify-center gap-1.5 text-xs font-semibold">
                    <i class="fa-solid fa-table-cells"></i> វីដេអូ
                </button>
                <button data-ptab="liked" class="profile-tab-btn flex-1 py-3 text-white/50 border-b-2 border-transparent flex items-center justify-center gap-1.5 text-xs font-semibold">
                    <i class="fa-solid fa-heart"></i> ចូលចិត្ត
                </button>
                <button data-ptab="saved" class="profile-tab-btn flex-1 py-3 text-white/50 border-b-2 border-transparent flex items-center justify-center gap-1.5 text-xs font-semibold">
                    <i class="fa-solid fa-bookmark"></i> រក្សាទុក
                </button>
            </div>

            <div id="profile-grid" class="grid grid-cols-3 gap-0.5 p-0.5"></div>
        </section>

        <!-- 9. TOAST NOTIFICATION -->
        <div id="toast" class="hidden fixed top-20 left-1/2 -translate-x-1/2 bg-white/95 text-black text-xs font-semibold px-4 py-2 rounded-full shadow-lg z-50 whitespace-nowrap"></div>

        <!-- 10. BOTTOM NAVIGATION BAR -->
        <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-[440px] h-[62px] bg-black/95 border-t border-white/10 z-30 flex items-center justify-around px-1">
            <button data-nav="home" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-white w-14">
                <i class="fa-solid fa-house text-lg"></i>
                <span class="text-[10px] font-medium">ទំព័រដើម</span>
            </button>
            <button data-nav="discover" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-white/60 hover:text-white w-14">
                <i class="fa-solid fa-compass text-lg"></i>
                <span class="text-[10px] font-medium">ស្វែងរក</span>
            </button>
            <button id="btn-create" class="relative w-12 h-8 flex items-center justify-center active:scale-95 transition">
                <span class="absolute left-0 w-9 h-full rounded-lg bg-[#25f4ee]"></span>
                <span class="absolute right-0 w-9 h-full rounded-lg bg-[#fe2c55]"></span>
                <span class="relative w-10 h-full rounded-lg bg-white text-black flex items-center justify-center font-bold text-lg">
                    <i class="fa-solid fa-plus"></i>
                </span>
            </button>
            <button data-nav="inbox" class="nav-btn relative flex flex-col items-center justify-center gap-0.5 text-white/60 hover:text-white w-14">
                <i class="fa-solid fa-comment-dots text-lg"></i>
                <span id="nav-unread-dot" class="absolute top-0.5 right-3 w-2 h-2 rounded-full bg-[#fe2c55]"></span>
                <span class="text-[10px] font-medium">សារ</span>
            </button>
            <button data-nav="profile" class="nav-btn flex flex-col items-center justify-center gap-0.5 text-white/60 hover:text-white w-14">
                <i class="fa-solid fa-user text-lg"></i>
                <span class="text-[10px] font-medium">គណនី</span>
            </button>
        </nav>
    </div>

    <script>
        // ============================================================
        // 1. STATE & DATA (Local Khmer + Global International Videos)
        // ============================================================
        let currentFeedTab = 'foryou'; // 'following' | 'foryou' | 'global'

        let videos = [
            // --- LOCAL KHMER VIDEOS ---
            {
                id: 1,
                region: 'local',
                country: '🇰🇭 កម្ពុជា',
                theme: 'sunset',
                username: '@dara_phnompenh',
                avatarColor: 'from-amber-400 to-rose-500',
                avatarText: 'ដា',
                caption: 'ទិដ្ឋភាពថ្ងៃលិចដ៏ស្រស់ស្អាតនៅមាត់ទន្លេចតុមុខ រាជធានីភ្នំពេញ!',
                hashtags: '#ភ្នំពេញ #Travel #KhmerTok #Sunset',
                music: 'សំនៀងមាត់ទន្លេ - Remix 2026',
                likes: 12450,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 342,
                comments: [
                    { user: '@sokha_99', text: 'ស្អាតណាស់បង! ល្ងាចនេះចង់ទៅលេងដែរ 😍' },
                    { user: '@vannak_cam', text: 'ខ្យល់បក់ត្រជាក់ស្រួលណាស់នៅទីនោះ' }
                ]
            },
            {
                id: 2,
                region: 'local',
                country: '🇰🇭 កម្ពុជា',
                theme: 'neon',
                username: '@tech_khmer_ai',
                avatarColor: 'from-cyan-400 to-blue-600',
                avatarText: 'T',
                caption: 'ការរចនា UI បែប Cyberpunk និង Neon ដ៏ទំនើបសម្រាប់អ្នកបង្កើតកម្មវិធី',
                hashtags: '#KhmerTok #Remix #Music #UIUX',
                music: 'Cyber Night Beat - Original Sound',
                likes: 8920,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 198,
                comments: [
                    { user: '@dev_cambodia', text: 'ឡូយខ្លាំងណាស់! សុំកូដរៀនផងបង 🔥' }
                ]
            },
            {
                id: 3,
                region: 'local',
                country: '🇰🇭 កម្ពុជា',
                theme: 'aurora',
                username: '@sreyneat_travel',
                avatarColor: 'from-emerald-400 to-teal-600',
                avatarText: 'នា',
                caption: 'សម្រាកលំហែកាយជាមួយពន្លឺរាត្រី និងធម្មជាតិដ៏ស្ងប់ស្ងាត់ 🌌✨',
                hashtags: '#Travel #KhmerTok #Music',
                music: 'Chill Ambient Piano - Sreyneat',
                likes: 23100,
                liked: true,
                bookmarked: false,
                followed: true,
                shares: 815,
                comments: [
                    { user: '@bopha_lee', text: 'មើលហើយមានអារម្មណ៍ស្រស់ស្រាយណាស់' }
                ]
            },
            // --- GLOBAL / INTERNATIONAL VIDEOS ---
            {
                id: 101,
                region: 'global',
                country: '🇯🇵 ជប៉ុន',
                theme: 'cyberpunk',
                username: '@yuki_tokyo',
                avatarColor: 'from-fuchsia-500 to-cyan-400',
                avatarText: 'JP',
                caption: 'រាត្រីនៅទីក្រុងតូក្យូ ភ្លើងណេអុង និងបទភ្លេង Lo-fi 🌃🎶',
                hashtags: '#Global #Travel #Music #Tokyo',
                music: 'Shibuya Neon Lights - DJ Yuki',
                likes: 84200,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 2140,
                comments: [
                    { user: '@kenji_osaka', text: 'Tokyo nights never sleep! 🔥' }
                ]
            },
            {
                id: 102,
                region: 'global',
                country: '🇰🇷 កូរ៉េ',
                theme: 'neon',
                username: '@minji_dance',
                avatarColor: 'from-pink-400 to-rose-500',
                avatarText: 'KR',
                caption: 'Challenge រាំបទថ្មីកំពុងផ្ទុះនៅសេអ៊ូល! អ្នកណាចង់រាំដែរ? 💃✨',
                hashtags: '#Global #Dance #Music #Remix',
                music: 'Seoul Beat Drop - K-Pop Remix',
                likes: 156000,
                liked: true,
                bookmarked: false,
                followed: true,
                shares: 5400,
                comments: [
                    { user: '@jisoo_fan', text: 'So smooth!! Amazing moves 😍' }
                ]
            },
            {
                id: 103,
                region: 'global',
                country: '🇺🇸 អាមេរិក',
                theme: 'stars',
                username: '@alex_galaxy',
                avatarColor: 'from-indigo-500 to-purple-600',
                avatarText: 'US',
                caption: 'ទិដ្ឋភាពមេឃរាត្រី និងផ្កាយនៅរដ្ឋកាលីហ្វ័រញ៉ា ✨🚀',
                hashtags: '#Global #Travel #Stars',
                music: 'Midnight Drive - Synthwave USA',
                likes: 62300,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 1290,
                comments: []
            },
            {
                id: 104,
                region: 'global',
                country: '🇫🇷 បារាំង',
                theme: 'sunset',
                username: '@claire_paris',
                avatarColor: 'from-amber-400 to-orange-500',
                avatarText: 'FR',
                caption: 'ថ្ងៃលិចដ៏រ៉ូមែនទិកនៅទីក្រុងប៉ារីស 🥐🌇',
                hashtags: '#Global #Travel #Paris #Sunset',
                music: 'La Vie En Rose - Chill Remix',
                likes: 47800,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 980,
                comments: []
            },
            {
                id: 105,
                region: 'global',
                country: '🇧🇷 ប្រេស៊ីល',
                theme: 'ocean',
                username: '@lucas_rio',
                avatarColor: 'from-emerald-400 to-blue-500',
                avatarText: 'BR',
                caption: 'រលកសមុទ្រពណ៌ខៀវ និងចង្វាក់ភ្លេង Samba នៅរីយ៉ូ! 🌊🥁',
                hashtags: '#Global #Dance #Ocean #Remix',
                music: 'Rio Summer Wave - Samba Mix',
                likes: 91400,
                liked: false,
                bookmarked: false,
                followed: false,
                shares: 3120,
                comments: []
            }
        ];

        // --- CHAT / INBOX CONVERSATIONS ---
        let conversations = [
            {
                id: 'c1',
                name: 'Dara Phnom Penh',
                handle: '@dara_phnompenh',
                avatarText: 'ដា',
                avatarColor: 'from-amber-400 to-rose-500',
                time: '2 នាទីមុន',
                unread: 2,
                messages: [
                    { sender: 'them', text: 'សួស្តី! វីដេអូថ្ងៃលិចស្អាតអត់? 😍', time: '01:12' },
                    { sender: 'them', text: 'ល្ងាចស្អែកទៅមាត់ទន្លេជាមួយគ្នាអត់?', time: '01:15' }
                ]
            },
            {
                id: 'c2',
                name: 'Sreyneat Travel',
                handle: '@sreyneat_travel',
                avatarText: 'នា',
                avatarColor: 'from-emerald-400 to-teal-600',
                time: '15 នាទីមុន',
                unread: 1,
                messages: [
                    { sender: 'them', text: 'អរគុណដែលបាន Follow ខ្ញុំណា! 🌿✨', time: '01:02' }
                ]
            },
            {
                id: 'c3',
                name: 'Yuki Tokyo 🇯🇵',
                handle: '@yuki_tokyo',
                avatarText: 'JP',
                avatarColor: 'from-fuchsia-500 to-cyan-400',
                time: '1 ម៉ោងមុន',
                unread: 0,
                messages: [
                    { sender: 'me', text: 'Love your Tokyo video! 🔥', time: '00:10' },
                    { sender: 'them', text: 'Thank you so much!Greetings from Japan 🇯🇵❤️', time: '00:14' }
                ]
            },
            {
                id: 'c4',
                name: 'Minji Dance 🇰🇷',
                handle: '@minji_dance',
                avatarText: 'KR',
                avatarColor: 'from-pink-400 to-rose-500',
                time: 'ម្សិលមិញ',
                unread: 0,
                messages: [
                    { sender: 'them', text: 'Let’s do a duet dance remix soon! 💃', time: 'ម្សិលមិញ' }
                ]
            }
        ];

        const autoReplies = [
            'អរគុណច្រើនណា! 😊✨',
            'ពិតជាអស្ចារ្យមែន! 🔥',
            'យល់ព្រម! ជួបគ្នាឆាប់ៗនេះ 😍',
            'ហាហា ឡូយខ្លាំងណាស់បង! 🎉',
            'កុំភ្លេចចុច Like វីដេអូថ្មីផងណា ❤️'
        ];

        function formatCount(num) {
            if (num >= 1000000) return (num / 1000000).toFixed(1) + 'M';
            if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
            return String(num);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('hidden', 'toast-anim');
            void toast.offsetWidth;
            toast.classList.add('toast-anim');
            setTimeout(() => toast.classList.add('hidden'), 2000);
        }

        // ============================================================
        // 2. CANVAS ANIMATION ENGINE (Sunset, Neon, Aurora, Stars, Cyberpunk, Ocean)
        // ============================================================
        const canvasRenderers = new Map();

        function setupCanvasAnimation(canvas, theme) {
            const ctx = canvas.getContext('2d');
            let width = canvas.width = canvas.offsetWidth || 400;
            let height = canvas.height = canvas.offsetHeight || 750;
            let t = Math.random() * 100;

            const particles = Array.from({ length: 42 }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                r: Math.random() * 2.8 + 0.8,
                vx: (Math.random() - 0.5) * 0.8,
                vy: (Math.random() - 0.5) * 0.8 - 0.3,
                alpha: Math.random() * 0.7 + 0.3
            }));

            function resize() {
                width = canvas.width = canvas.offsetWidth || 400;
                height = canvas.height = canvas.offsetHeight || 750;
            }

            function draw() {
                t += 0.016;
                if (theme === 'sunset') {
                    const grad = ctx.createLinearGradient(0, 0, 0, height);
                    grad.addColorStop(0, '#1e1b4b');
                    grad.addColorStop(0.45, '#9d174d');
                    grad.addColorStop(0.75, '#f97316');
                    grad.addColorStop(1, '#fbbf24');
                    ctx.fillStyle = grad;
                    ctx.fillRect(0, 0, width, height);

                    const sunY = height * 0.5 + Math.sin(t) * 10;
                    const sunGrad = ctx.createRadialGradient(width / 2, sunY, 10, width / 2, sunY, 110);
                    sunGrad.addColorStop(0, 'rgba(255, 251, 235, 0.95)');
                    sunGrad.addColorStop(0.5, 'rgba(251, 146, 60, 0.5)');
                    sunGrad.addColorStop(1, 'rgba(251, 146, 60, 0)');
                    ctx.fillStyle = sunGrad;
                    ctx.beginPath();
                    ctx.arc(width / 2, sunY, 110, 0, Math.PI * 2);
                    ctx.fill();

                    for (let i = 0; i < 4; i++) {
                        ctx.beginPath();
                        ctx.moveTo(0, height);
                        for (let x = 0; x <= width; x += 20) {
                            const y = height * 0.68 + i * 28 + Math.sin(x * 0.015 + t * (1.2 + i * 0.3)) * 12;
                            ctx.lineTo(x, y);
                        }
                        ctx.lineTo(width, height);
                        ctx.fillStyle = `rgba(15, 23, 42, ${0.22 + i * 0.14})`;
                        ctx.fill();
                    }
                } else if (theme === 'neon') {
                    const grad = ctx.createLinearGradient(0, 0, width, height);
                    grad.addColorStop(0, '#09090b');
                    grad.addColorStop(0.5, '#1e1b4b');
                    grad.addColorStop(1, '#0c4a6e');
                    ctx.fillStyle = grad;
                    ctx.fillRect(0, 0, width, height);

                    for (let i = 0; i < 3; i++) {
                        ctx.beginPath();
                        for (let x = 0; x <= width; x += 15) {
                            const y = height * 0.5 + Math.sin(x * 0.012 + t * 2 + i * 2) * (60 + i * 25);
                            if (x === 0) ctx.moveTo(x, y);
                            else ctx.lineTo(x, y);
                        }
                        ctx.strokeStyle = i === 0 ? '#25f4ee' : i === 1 ? '#fe2c55' : '#a855f7';
                        ctx.lineWidth = 4;
                        ctx.shadowColor = ctx.strokeStyle;
                        ctx.shadowBlur = 18;
                        ctx.stroke();
                    }
                    ctx.shadowBlur = 0;
                } else if (theme === 'aurora') {
                    const grad = ctx.createLinearGradient(0, 0, 0, height);
                    grad.addColorStop(0, '#020617');
                    grad.addColorStop(0.6, '#064e3b');
                    grad.addColorStop(1, '#042f2e');
                    ctx.fillStyle = grad;
                    ctx.fillRect(0, 0, width, height);

                    for (let i = 0; i < 3; i++) {
                        const aGrad = ctx.createLinearGradient(0, 0, width, height);
                        aGrad.addColorStop(0, 'rgba(16, 185, 129, 0)');
                        aGrad.addColorStop(0.5, i % 2 === 0 ? 'rgba(52, 211, 153, 0.25)' : 'rgba(56, 189, 248, 0.2)');
                        aGrad.addColorStop(1, 'rgba(16, 185, 129, 0)');
                        ctx.fillStyle = aGrad;
                        ctx.beginPath();
                        ctx.moveTo(0, height * (0.2 + i * 0.15));
                        for (let x = 0; x <= width; x += 25) {
                            const y = height * (0.3 + i * 0.12) + Math.sin(x * 0.01 + t * (0.8 + i * 0.4)) * 55;
                            ctx.lineTo(x, y);
                        }
                        ctx.lineTo(width, height * 0.85);
                        ctx.lineTo(0, height * 0.85);
                        ctx.fill();
                    }
                } else if (theme === 'cyberpunk') {
                    const grad = ctx.createLinearGradient(0, 0, 0, height);
                    grad.addColorStop(0, '#0b0420');
                    grad.addColorStop(0.55, '#3b0764');
                    grad.addColorStop(1, '#0f172a');
                    ctx.fillStyle = grad;
                    ctx.fillRect(0, 0, width, height);

                    // Perspective Neon Grid
                    ctx.strokeStyle = 'rgba(37, 244, 238, 0.35)';
                    ctx.lineWidth = 1.5;
                    const horizon = height * 0.56;
                    for (let i = -6; i <= 6; i++) {
                        ctx.beginPath();
                        ctx.moveTo(width / 2 + i * 24, horizon);
                        ctx.lineTo(width / 2 + i * 110, height);
                        ctx.stroke();
                    }
                    const offset = (t * 45) % 40;
                    for (let y = horizon + offset; y < height; y += 40) {
                        ctx.beginPath();
                        ctx.moveTo(0, y);
                        ctx.lineTo(width, y);
                        ctx.stroke();
                    }
                    // Glowing Orb
                    ctx.fillStyle = 'rgba(254, 44, 85, 0.65)';
                    ctx.beginPath();
                    ctx.arc(width / 2, horizon - 55, 58, 0, Math.PI * 2);
                    ctx.fill();
                } else if (theme === 'ocean') {
                    const grad = ctx.createLinearGradient(0, 0, 0, height);
                    grad.addColorStop(0, '#0369a1');
                    grad.addColorStop(0.5, '#0284c7');
                    grad.addColorStop(1, '#0c4a6e');
                    ctx.fillStyle = grad;
                    ctx.fillRect(0, 0, width, height);

                    for (let i = 0; i < 5; i++) {
                        ctx.beginPath();
                        ctx.moveTo(0, height);
                        for (let x = 0; x <= width; x += 18) {
                            const y = height * 0.42 + i * 52 + Math.sin(x * 0.015 + t * (1.4 + i * 0.25) + i) * 18;
                            ctx.lineTo(x, y);
                        }
                        ctx.lineTo(width, height);
                        ctx.fillStyle = `rgba(125, 211, 252, ${0.12 + i * 0.07})`;
                        ctx.fill();
                    }
                } else {
                    ctx.fillStyle = '#050816';
                    ctx.fillRect(0, 0, width, height);
                    const g = ctx.createRadialGradient(width / 2, height / 2, 20, width / 2, height / 2, height * 0.6);
                    g.addColorStop(0, 'rgba(124, 58, 237, 0.35)');
                    g.addColorStop(1, 'rgba(5, 8, 22, 0)');
                    ctx.fillStyle = g;
                    ctx.fillRect(0, 0, width, height);
                }

                for (const p of particles) {
                    p.x += p.vx;
                    p.y += p.vy;
                    if (p.y < 0) p.y = height;
                    if (p.x < 0) p.x = width;
                    if (p.x > width) p.x = 0;

                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(255, 255, 255, ${p.alpha})`;
                    ctx.fill();
                }
            }

            return { draw, resize };
        }

        function animationLoop() {
            for (const renderer of canvasRenderers.values()) {
                renderer.draw();
            }
            requestAnimationFrame(animationLoop);
        }

        // ============================================================
        // 3. RENDER VIDEO FEED (Filtered by Top Tab)
        // ============================================================
        const feedEl = document.getElementById('video-feed');
        let activeVideoId = null;

        function getFilteredVideos() {
            if (currentFeedTab === 'global') {
                return videos.filter(v => v.region === 'global');
            }
            if (currentFeedTab === 'following') {
                const followed = videos.filter(v => v.followed);
                return followed.length > 0 ? followed : videos.slice(0, 2);
            }
            return videos;
        }

        function renderFeed(targetVideoId = null) {
            feedEl.innerHTML = '';
            canvasRenderers.clear();

            const list = getFilteredVideos();
            list.forEach((v) => {
                const section = document.createElement('section');
                section.className = 'video-item';
                section.dataset.id = v.id;

                section.innerHTML = `
                    <canvas class="video-canvas"></canvas>
                    <div class="absolute inset-x-0 bottom-0 h-[45%] bottom-gradient pointer-events-none"></div>

                    <!-- Country Badge -->
                    <div class="absolute top-[64px] left-3 z-20 px-2.5 py-1 rounded-full bg-black/45 backdrop-blur-md border border-white/15 text-[11px] font-semibold flex items-center gap-1">
                        <span>${v.country || '🇰🇭 កម្ពុជា'}</span>
                    </div>

                    <!-- RIGHT ACTION BAR -->
                    <aside class="absolute right-3 bottom-[84px] flex flex-col items-center gap-5 z-20">
                        <div class="relative mb-1">
                            <div class="w-12 h-12 rounded-full bg-gradient-to-tr ${v.avatarColor} border-2 border-white flex items-center justify-center font-bold text-sm shadow-lg">
                                ${v.avatarText}
                            </div>
                            <button class="follow-btn absolute -bottom-2.5 left-1/2 -translate-x-1/2 w-5 h-5 rounded-full ${v.followed ? 'bg-white text-[#fe2c55]' : 'bg-[#fe2c55] text-white'} flex items-center justify-center text-[10px] shadow transition">
                                <i class="fa-solid ${v.followed ? 'fa-check' : 'fa-plus'}"></i>
                            </button>
                        </div>

                        <button class="like-btn flex flex-col items-center gap-1 active:scale-90 transition">
                            <i class="fa-solid fa-heart text-[32px] drop-shadow ${v.liked ? 'text-[#fe2c55]' : 'text-white'}"></i>
                            <span class="like-count text-xs font-semibold drop-shadow">${formatCount(v.likes)}</span>
                        </button>

                        <button class="comment-btn flex flex-col items-center gap-1 active:scale-90 transition">
                            <i class="fa-solid fa-comment-dots text-[30px] text-white drop-shadow"></i>
                            <span class="comment-count text-xs font-semibold drop-shadow">${v.comments.length}</span>
                        </button>

                        <button class="bookmark-btn flex flex-col items-center gap-1 active:scale-90 transition">
                            <i class="fa-solid fa-bookmark text-[27px] drop-shadow ${v.bookmarked ? 'text-amber-400' : 'text-white'}"></i>
                            <span class="text-[11px] font-medium drop-shadow">រក្សាទុក</span>
                        </button>

                        <button class="share-btn flex flex-col items-center gap-1 active:scale-90 transition">
                            <i class="fa-solid fa-share text-[27px] text-white drop-shadow"></i>
                            <span class="text-xs font-semibold drop-shadow">${formatCount(v.shares)}</span>
                        </button>

                        <div class="w-11 h-11 rounded-full bg-zinc-900 border-[7px] border-zinc-800 shadow-lg flex items-center justify-center spin-disc mt-1">
                            <div class="w-5 h-5 rounded-full bg-gradient-to-tr ${v.avatarColor}"></div>
                        </div>
                    </aside>

                    <!-- BOTTOM INFO OVERLAY -->
                    <div class="absolute left-3 right-20 bottom-[76px] z-20 space-y-2 pointer-events-none">
                        <h2 class="font-bold text-[15px] drop-shadow">${v.username}</h2>
                        <p class="text-[13.5px] leading-snug text-white/95 drop-shadow">${v.caption}</p>
                        <p class="text-[13px] font-semibold text-white/90 drop-shadow">${v.hashtags}</p>
                        <div class="flex items-center gap-2 pt-1">
                            <i class="fa-solid fa-music text-xs"></i>
                            <div class="overflow-hidden w-48">
                                <div class="marquee-track text-xs font-medium text-white/95">
                                    <span class="pr-8">${v.music}</span>
                                    <span class="pr-8">${v.music}</span>
                                </div>
                            </div>
                        </div>
                    </div>
                `;

                const canvas = section.querySelector('.video-canvas');
                feedEl.appendChild(section);
                canvasRenderers.set(v.id, setupCanvasAnimation(canvas, v.theme));

                let lastTap = 0;
                canvas.addEventListener('click', (e) => {
                    const now = Date.now();
                    if (now - lastTap < 300) {
                        const rect = section.getBoundingClientRect();
                        spawnHeart(section, e.clientX - rect.left, e.clientY - rect.top);
                        if (!v.liked) toggleLike(v, section);
                    }
                    lastTap = now;
                });

                section.querySelector('.like-btn').addEventListener('click', () => toggleLike(v, section));

                section.querySelector('.follow-btn').addEventListener('click', (e) => {
                    v.followed = !v.followed;
                    const btn = e.currentTarget;
                    btn.className = `follow-btn absolute -bottom-2.5 left-1/2 -translate-x-1/2 w-5 h-5 rounded-full ${v.followed ? 'bg-white text-[#fe2c55]' : 'bg-[#fe2c55] text-white'} flex items-center justify-center text-[10px] shadow transition`;
                    btn.innerHTML = `<i class="fa-solid ${v.followed ? 'fa-check' : 'fa-plus'}"></i>`;
                    showToast(v.followed ? `បានតាមដាន ${v.username}` : `បានបញ្ឈប់ការតាមដាន ${v.username}`);
                });

                section.querySelector('.bookmark-btn').addEventListener('click', (e) => {
                    v.bookmarked = !v.bookmarked;
                    const icon = e.currentTarget.querySelector('i');
                    icon.classList.toggle('text-amber-400', v.bookmarked);
                    icon.classList.toggle('text-white', !v.bookmarked);
                    showToast(v.bookmarked ? 'បានរក្សាទុកវីដេអូ!' : 'បានដកចេញពីការរក្សាទុក');
                });

                section.querySelector('.share-btn').addEventListener('click', () => {
                    showToast('បានចម្លងតំណរភ្ជាប់វីដេអូ!');
                });

                section.querySelector('.comment-btn').addEventListener('click', () => openComments(v.id));
            });

            if (targetVideoId) {
                const target = feedEl.querySelector(`.video-item[data-id="${targetVideoId}"]`);
                if (target) target.scrollIntoView({ behavior: 'auto' });
            } else {
                feedEl.scrollTop = 0;
            }
        }

        function toggleLike(v, section) {
            v.liked = !v.liked;
            v.likes += v.liked ? 1 : -1;
            const icon = section.querySelector('.like-btn i');
            const countEl = section.querySelector('.like-count');
            icon.classList.toggle('text-[#fe2c55]', v.liked);
            icon.classList.toggle('text-white', !v.liked);
            icon.classList.remove('like-bounce');
            void icon.offsetWidth;
            icon.classList.add('like-bounce');
            countEl.textContent = formatCount(v.likes);
        }

        function spawnHeart(container, x, y) {
            const heart = document.createElement('i');
            heart.className = 'fa-solid fa-heart heart-pop';
            heart.style.left = `${x}px`;
            heart.style.top = `${y}px`;
            container.appendChild(heart);
            setTimeout(() => heart.remove(), 850);
        }

        // ============================================================
        // 4. COMMENT DRAWER
        // ============================================================
        const commentDrawer = document.getElementById('comment-drawer');
        const commentBackdrop = document.getElementById('comment-backdrop');
        const commentsList = document.getElementById('comments-list');
        const commentCountHeader = document.getElementById('comment-count-header');
        const commentForm = document.getElementById('comment-form');
        const commentInput = document.getElementById('comment-input');

        function openComments(videoId) {
            activeVideoId = videoId;
            renderComments();
            commentBackdrop.classList.remove('hidden');
            commentDrawer.classList.remove('translate-y-full');
        }

        function closeComments() {
            commentBackdrop.classList.add('hidden');
            commentDrawer.classList.add('translate-y-full');
        }

        function renderComments() {
            const v = videos.find(item => item.id === activeVideoId);
            if (!v) return;
            commentCountHeader.textContent = `${v.comments.length} មតិយោបល់`;
            commentsList.innerHTML = v.comments.length === 0
                ? `<p class="text-center text-white/40 text-sm py-10">មិនទាន់មានមតិយោបល់ទេ។ ក្លាយជាអ្នកដំបូង!</p>`
                : v.comments.map(c => `
                    <div class="flex items-start gap-3">
                        <div class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-xs font-bold shrink-0">
                            ${c.user.replace('@', '').slice(0, 1).toUpperCase()}
                        </div>
                        <div class="flex-1">
                            <p class="text-xs font-semibold text-white/60">${c.user}</p>
                            <p class="text-sm text-white/95 mt-0.5">${c.text}</p>
                        </div>
                        <i class="fa-regular fa-heart text-xs text-white/40 mt-2"></i>
                    </div>
                `).join('');
        }

        document.getElementById('close-comments').addEventListener('click', closeComments);
        commentBackdrop.addEventListener('click', closeComments);
        commentForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = commentInput.value.trim();
            if (!text || activeVideoId === null) return;
            const v = videos.find(item => item.id === activeVideoId);
            v.comments.unshift({ user: '@ខ្ញុំ', text });
            commentInput.value = '';
            renderComments();
            const card = feedEl.querySelector(`.video-item[data-id="${activeVideoId}"] .comment-count`);
            if (card) card.textContent = v.comments.length;
        });

        // ============================================================
        // 5. CREATE POST MODAL
        // ============================================================
        const createModal = document.getElementById('create-modal');
        document.getElementById('btn-create').addEventListener('click', () => createModal.classList.remove('hidden'));
        document.getElementById('close-create').addEventListener('click', () => createModal.classList.add('hidden'));
        document.getElementById('create-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const theme = document.getElementById('new-theme').value;
            const caption = document.getElementById('new-caption').value.trim();
            const hashtags = document.getElementById('new-hashtags').value.trim() || '#KhmerTok #Global';

            const newVideo = {
                id: Date.now(),
                region: 'local',
                country: '🇰🇭 កម្ពុជា',
                theme,
                username: '@ខ្ញុំ_khmer',
                avatarColor: 'from-pink-500 to-rose-500',
                avatarText: 'ខ្ញុំ',
                caption,
                hashtags,
                music: 'សំឡេងដើម - @ខ្ញុំ_khmer',
                likes: 1,
                liked: true,
                bookmarked: false,
                followed: false,
                shares: 0,
                comments: []
            };
            videos.unshift(newVideo);
            switchFeedTab('foryou');
            showView('home');
            createModal.classList.add('hidden');
            e.target.reset();
            showToast('បានបង្ហោះវីដេអូថ្មីជោគជ័យ!');
        });

        // ============================================================
        // 6. DISCOVER / SEARCH VIEW
        // ============================================================
        const themeGradients = {
            sunset: 'from-indigo-900 via-pink-700 to-amber-500',
            neon: 'from-zinc-900 via-indigo-900 to-cyan-600',
            aurora: 'from-slate-950 via-emerald-800 to-teal-500',
            stars: 'from-slate-950 via-purple-900 to-fuchsia-700',
            cyberpunk: 'from-purple-950 via-fuchsia-800 to-cyan-500',
            ocean: 'from-sky-900 via-blue-700 to-cyan-400'
        };

        const discoverSearchInput = document.getElementById('discover-search-input');
        const clearSearchBtn = document.getElementById('clear-search-btn');
        const discoverGrid = document.getElementById('discover-grid');
        const discoverCount = document.getElementById('discover-count');
        let activeTagFilter = '';

        function renderDiscoverGrid() {
            const q = discoverSearchInput.value.trim().toLowerCase();
            clearSearchBtn.classList.toggle('hidden', q.length === 0);

            const filtered = videos.filter(v => {
                const hay = `${v.username} ${v.caption} ${v.hashtags} ${v.country}`.toLowerCase();
                const matchesQuery = !q || hay.includes(q);
                const matchesTag = !activeTagFilter || v.hashtags.toLowerCase().includes(activeTagFilter.toLowerCase());
                return matchesQuery && matchesTag;
            });

            discoverCount.textContent = `${filtered.length} វីដេអូ`;

            if (filtered.length === 0) {
                discoverGrid.className = 'flex items-center justify-center py-20 px-6 text-center text-white/45 text-sm';
                discoverGrid.innerHTML = `<p>រកមិនឃើញវីដេអូដែលត្រូវគ្នាទេ 😔</p>`;
                return;
            }

            discoverGrid.className = 'grid grid-cols-2 gap-2.5 px-4 pb-6';
            discoverGrid.innerHTML = filtered.map(v => `
                <div data-vid="${v.id}" class="discover-card relative rounded-xl overflow-hidden aspect-[3/4] bg-gradient-to-br ${themeGradients[v.theme] || themeGradients.neon} cursor-pointer shadow-lg border border-white/10 group">
                    <div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition"></div>
                    <span class="absolute top-2 left-2 px-2 py-0.5 rounded-full bg-black/50 backdrop-blur-sm text-[10px] font-semibold">${v.country}</span>
                    <div class="absolute inset-x-0 bottom-0 p-2.5 bg-gradient-to-t from-black/85 via-black/40 to-transparent">
                        <p class="text-[11px] font-semibold line-clamp-2 leading-snug mb-1">${v.caption}</p>
                        <div class="flex items-center justify-between text-[10px] text-white/80">
                            <span class="truncate max-w-[95px]">${v.username}</span>
                            <span class="flex items-center gap-1 shrink-0"><i class="fa-solid fa-heart text-[#fe2c55]"></i> ${formatCount(v.likes)}</span>
                        </div>
                    </div>
                </div>
            `).join('');

            discoverGrid.querySelectorAll('.discover-card').forEach(card => {
                card.addEventListener('click', () => {
                    const vid = Number(card.dataset.vid);
                    const target = videos.find(item => item.id === vid);
                    currentFeedTab = target && target.region === 'global' ? 'global' : 'foryou';
                    updateTopTabUI();
                    showView('home');
                    renderFeed(vid);
                });
            });
        }

        discoverSearchInput.addEventListener('input', renderDiscoverGrid);
        clearSearchBtn.addEventListener('click', () => {
            discoverSearchInput.value = '';
            renderDiscoverGrid();
        });

        document.querySelectorAll('.tag-chip').forEach(chip => {
            chip.addEventListener('click', () => {
                activeTagFilter = chip.dataset.tag;
                document.querySelectorAll('.tag-chip').forEach(c => {
                    const isSelected = c === chip;
                    c.className = `tag-chip shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold ${isSelected ? 'bg-[#fe2c55] text-white' : 'bg-white/10 text-white/80 hover:bg-white/20'}`;
                });
                renderDiscoverGrid();
            });
        });

        // ============================================================
        // 7. INBOX & CHAT ROOM
        // ============================================================
        const conversationsList = document.getElementById('conversations-list');
        const inboxActiveRow = document.getElementById('inbox-active-row');
        const chatRoom = document.getElementById('chat-room');
        const chatMessagesEl = document.getElementById('chat-messages');
        const chatForm = document.getElementById('chat-form');
        const chatInput = document.getElementById('chat-input');
        let activeChatId = null;

        function updateUnreadBadge() {
            const total = conversations.reduce((sum, c) => sum + c.unread, 0);
            document.getElementById('nav-unread-dot').classList.toggle('hidden', total === 0);
        }

        function renderInbox() {
            inboxActiveRow.innerHTML = conversations.map(c => `
                <button data-cid="${c.id}" class="open-chat-btn flex flex-col items-center gap-1.5 shrink-0">
                    <div class="relative">
                        <div class="w-14 h-14 rounded-full bg-gradient-to-tr ${c.avatarColor} flex items-center justify-center font-bold text-base border-2 border-[#0b0c10] ring-2 ring-emerald-400">
                            ${c.avatarText}
                        </div>
                        <span class="absolute bottom-0 right-0 w-3.5 h-3.5 rounded-full bg-emerald-400 border-2 border-[#0b0c10]"></span>
                    </div>
                    <span class="text-[11px] text-white/80 max-w-[64px] truncate">${c.name.split(' ')[0]}</span>
                </button>
            `).join('');

            conversationsList.innerHTML = conversations.map(c => {
                const last = c.messages[c.messages.length - 1];
                return `
                    <button data-cid="${c.id}" class="open-chat-btn w-full px-4 py-3.5 flex items-center gap-3 hover:bg-white/5 active:bg-white/10 transition text-left">
                        <div class="w-12 h-12 rounded-full bg-gradient-to-tr ${c.avatarColor} flex items-center justify-center font-bold text-sm shrink-0">
                            ${c.avatarText}
                        </div>
                        <div class="flex-1 min-w-0">
                            <div class="flex items-center justify-between">
                                <h3 class="text-sm font-bold truncate">${c.name}</h3>
                                <span class="text-[11px] text-white/45 shrink-0">${c.time}</span>
                            </div>
                            <p class="text-xs text-white/60 truncate mt-0.5">${last ? (last.sender === 'me' ? 'អ្នក: ' : '') + last.text : ''}</p>
                        </div>
                        ${c.unread > 0 ? `<span class="w-5 h-5 rounded-full bg-[#fe2c55] text-white text-[10px] font-bold flex items-center justify-center shrink-0">${c.unread}</span>` : ''}
                    </button>
                `;
            }).join('');

            document.querySelectorAll('.open-chat-btn').forEach(btn => {
                btn.addEventListener('click', () => openChatRoom(btn.dataset.cid));
            });

            updateUnreadBadge();
        }

        function openChatRoom(cid) {
            activeChatId = cid;
            const c = conversations.find(item => item.id === cid);
            if (!c) return;
            c.unread = 0;
            updateUnreadBadge();

            document.getElementById('chat-room-name').textContent = c.name;
            const avatar = document.getElementById('chat-room-avatar');
            avatar.className = `w-10 h-10 rounded-full bg-gradient-to-tr ${c.avatarColor} flex items-center justify-center font-bold text-sm shrink-0`;
            avatar.textContent = c.avatarText;

            renderChatMessages();
            chatRoom.classList.remove('hidden');
            renderInbox();
        }

        function renderChatMessages() {
            const c = conversations.find(item => item.id === activeChatId);
            if (!c) return;
            chatMessagesEl.innerHTML = c.messages.map(m => `
                <div class="flex flex-col ${m.sender === 'me' ? 'items-end' : 'items-start'}">
                    <div class="max-w-[78%] px-3.5 py-2 rounded-2xl text-sm leading-relaxed ${m.sender === 'me' ? 'bg-[#fe2c55] text-white rounded-br-sm' : 'bg-white/12 text-white/95 rounded-bl-sm bg-[#1f2230]'}">
                        ${m.text}
                    </div>
                    <span class="text-[10px] text-white/35 mt-1 px-1">${m.time}</span>
                </div>
            `).join('');
            chatMessagesEl.scrollTop = chatMessagesEl.scrollHeight;
        }

        document.getElementById('chat-back-btn').addEventListener('click', () => {
            chatRoom.classList.add('hidden');
            activeChatId = null;
        });

        chatForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = chatInput.value.trim();
            if (!text || !activeChatId) return;
            const c = conversations.find(item => item.id === activeChatId);
            const now = new Date();
            const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

            c.messages.push({ sender: 'me', text, time: timeStr });
            c.time = 'ឥឡូវនេះ';
            chatInput.value = '';
            renderChatMessages();
            renderInbox();

            // Playful automatic reply
            setTimeout(() => {
                if (!c) return;
                const reply = autoReplies[Math.floor(Math.random() * autoReplies.length)];
                c.messages.push({ sender: 'them', text: reply, time: timeStr });
                c.time = 'ឥឡូវនេះ';
                if (activeChatId === c.id) {
                    renderChatMessages();
                } else {
                    c.unread += 1;
                }
                renderInbox();
            }, 900);
        });

        document.getElementById('inbox-new-btn').addEventListener('click', () => showToast('ចុចលើមិត្តភក្តិណាម្នាក់ដើម្បីចាប់ផ្តើមឆាត!'));

        // ============================================================
        // 8. PROFILE VIEW & EDIT PROFILE
        // ============================================================
        const profileGrid = document.getElementById('profile-grid');
        let currentProfileTab = 'posts';

        function updateProfileStats() {
            document.getElementById('stat-following').textContent = videos.filter(v => v.followed).length;
            document.getElementById('stat-likes').textContent = videos.filter(v => v.liked).length;
        }

        function renderProfileGrid(tab = currentProfileTab) {
            currentProfileTab = tab;
            updateProfileStats();

            let list = [];
            if (tab === 'posts') list = videos.filter(v => v.username === '@ខ្ញុំ_khmer');
            else if (tab === 'liked') list = videos.filter(v => v.liked);
            else if (tab === 'saved') list = videos.filter(v => v.bookmarked);

            if (list.length === 0) {
                const emptyText = tab === 'posts'
                    ? 'មិនទាន់មានវីដេអូទេ។ ចុចប៊ូតុង (+) ដើម្បីបង្ហោះ!'
                    : tab === 'liked'
                    ? 'មិនទាន់មានវីដេអូដែលអ្នកបានចូលចិត្តទេ'
                    : 'មិនទាន់មានវីដេអូដែលអ្នកបានរក្សាទុកទេ';
                profileGrid.className = 'flex items-center justify-center py-16 px-6 text-center text-white/45 text-xs';
                profileGrid.innerHTML = `<p>${emptyText}</p>`;
                return;
            }

            profileGrid.className = 'grid grid-cols-3 gap-0.5 p-0.5';
            profileGrid.innerHTML = list.map(v => `
                <div data-vid="${v.id}" class="profile-grid-item relative aspect-[3/4] bg-gradient-to-br ${themeGradients[v.theme] || themeGradients.neon} cursor-pointer overflow-hidden group">
                    <div class="absolute inset-0 bg-black/20 group-hover:bg-black/10 transition"></div>
                    <div class="absolute bottom-1.5 left-1.5 right-1.5 flex items-center gap-1 text-[11px] font-semibold text-white drop-shadow">
                        <i class="fa-solid fa-play text-[9px]"></i>
                        <span>${formatCount(v.likes)}</span>
                    </div>
                </div>
            `).join('');

            profileGrid.querySelectorAll('.profile-grid-item').forEach(item => {
                item.addEventListener('click', () => {
                    const vid = Number(item.dataset.vid);
                    const target = videos.find(v => v.id === vid);
                    currentFeedTab = target && target.region === 'global' ? 'global' : 'foryou';
                    updateTopTabUI();
                    showView('home');
                    renderFeed(vid);
                });
            });
        }

        document.querySelectorAll('.profile-tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.profile-tab-btn').forEach(b => {
                    b.classList.remove('text-white', 'border-white');
                    b.classList.add('text-white/50', 'border-transparent');
                });
                btn.classList.add('text-white', 'border-white');
                btn.classList.remove('text-white/50', 'border-transparent');
                renderProfileGrid(btn.dataset.ptab);
            });
        });

        // Edit Profile Modal
        const editProfileModal = document.getElementById('edit-profile-modal');
        document.getElementById('btn-edit-profile').addEventListener('click', () => {
            document.getElementById('edit-name-input').value = document.getElementById('profile-name').textContent;
            document.getElementById('edit-bio-input').value = document.getElementById('profile-bio').textContent;
            editProfileModal.classList.remove('hidden');
        });
        document.getElementById('close-edit-profile').addEventListener('click', () => editProfileModal.classList.add('hidden'));
        document.getElementById('edit-profile-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const newName = document.getElementById('edit-name-input').value.trim();
            const newBio = document.getElementById('edit-bio-input').value.trim();
            if (newName) {
                document.getElementById('profile-name').textContent = newName;
                document.getElementById('profile-header-handle').textContent = newName;
            }
            if (newBio) document.getElementById('profile-bio').textContent = newBio;
            editProfileModal.classList.add('hidden');
            showToast('បានរក្សាទុកប្រវត្តិរូប!');
        });

        document.getElementById('btn-share-profile').addEventListener('click', () => showToast('បានចម្លងតំណរភ្ជាប់គណនី!'));
        document.getElementById('profile-add-friend').addEventListener('click', () => showToast('ស្វែងរកមិត្តភក្តិ'));
        document.getElementById('profile-menu-btn').addEventListener('click', () => showToast('ការកំណត់គណនី'));

        // ============================================================
        // 9. NAVIGATION & TOP TABS
        // ============================================================
        const discoverView = document.getElementById('discover-view');
        const inboxView = document.getElementById('inbox-view');
        const profileView = document.getElementById('profile-view');
        const topBar = document.getElementById('top-bar');

        function updateTopTabUI() {
            document.querySelectorAll('.feed-tab').forEach(btn => {
                const isActive = btn.dataset.feed === currentFeedTab;
                btn.classList.toggle('text-white', isActive);
                btn.classList.toggle('text-white/60', !isActive);
                btn.querySelector('.tab-indicator').classList.toggle('hidden', !isActive);
            });
        }

        function switchFeedTab(feedName) {
            currentFeedTab = feedName;
            updateTopTabUI();
            renderFeed();
            const labels = { following: 'កំពុងតាមដាន', foryou: 'សម្រាប់អ្នក', global: 'ពិភពលោក 🌍' };
            showToast(`កំពុងបង្ហាញ: ${labels[feedName]}`);
        }

        document.querySelectorAll('.feed-tab').forEach(btn => {
            btn.addEventListener('click', () => switchFeedTab(btn.dataset.feed));
        });

        function showView(navName) {
            discoverView.classList.toggle('hidden', navName !== 'discover');
            inboxView.classList.toggle('hidden', navName !== 'inbox');
            profileView.classList.toggle('hidden', navName !== 'profile');
            topBar.classList.toggle('hidden', navName !== 'home');

            document.querySelectorAll('.nav-btn').forEach(b => {
                const isActive = b.dataset.nav === navName;
                b.classList.toggle('text-white', isActive);
                b.classList.toggle('text-white/60', !isActive);
            });

            if (navName === 'discover') renderDiscoverGrid();
            if (navName === 'inbox') renderInbox();
            if (navName === 'profile') renderProfileGrid();
        }

        document.querySelectorAll('.nav-btn').forEach(btn => {
            btn.addEventListener('click', () => showView(btn.dataset.nav));
        });

        document.getElementById('btn-search').addEventListener('click', () => showView('discover'));
        document.getElementById('btn-live').addEventListener('click', () => showToast('មិនទាន់មានការផ្សាយផ្ទាល់នៅពេលនេះ'));

        window.addEventListener('resize', () => {
            for (const renderer of canvasRenderers.values()) {
                renderer.resize();
            }
        });

        window.onload = function () {
            renderFeed();
            updateUnreadBadge();
            animationLoop();
        };
    </script>
</body>
</html>
