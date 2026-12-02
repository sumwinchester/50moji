# 50moji<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ことばのれんしゅう 50音もじばん</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: 丸みがあって読みやすい「Zen Maru Gothic」を採用 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Zen+Maru+Gothic:wght@500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Zen Maru Gothic', sans-serif;
            touch-action: manipulation; /* ダブルタップズーム防止 */
            user-select: none; /* テキスト選択防止 */
            -webkit-user-select: none;
            background-color: #fdfbf7;
            overflow: hidden; /* スクロールなしの1画面フィット */
        }

        /* ボタンの弾むアニメーション */
        @keyframes popBounce {
            0% { transform: scale(1); }
            40% { transform: scale(0.88); }
            75% { transform: scale(1.08); }
            100% { transform: scale(1); }
        }
        .animate-pop {
            animation: popBounce 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* 読み上げ中の文字ハイライト */
        @keyframes speakingPulse {
            0%, 100% { transform: scale(1.15) translateY(-4px); }
            50% { transform: scale(1.22) translateY(-6px); }
        }
        .char-speaking {
            background-color: #fef08a !important;
            border-color: #eab308 !important;
            color: #854d0e !important;
            box-shadow: 0 6px 15px rgba(234, 179, 8, 0.4);
            animation: speakingPulse 0.4s infinite ease-in-out;
            z-index: 10;
        }

        /* 画面上に舞うキラキラ・音符エフェクト */
        @keyframes floatUpFade {
            0% {
                opacity: 1;
                transform: translate(-50%, -50%) scale(0.5) rotate(0deg);
            }
            60% {
                opacity: 1;
                transform: translate(calc(-50% + var(--tx)), calc(-50% + var(--ty))) scale(1.2) rotate(var(--rot));
            }
            100% {
                opacity: 0;
                transform: translate(calc(-50% + var(--tx)), calc(-50% + var(--ty) - 25px)) scale(0.8) rotate(var(--rot));
            }
        }
        .particle {
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            font-size: 1.5rem;
            animation: floatUpFade 0.75s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        /* 立体感のあるぷっくりボタン */
        .kana-btn {
            transition: background-color 0.15s, box-shadow 0.1s;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.12);
        }
        .kana-btn:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.12);
        }

        /* カスタムスクロールバー（ことばボード用） */
        .board-scroll::-webkit-scrollbar {
            height: 6px;
        }
        .board-scroll::-webkit-scrollbar-track {
            background: #f1f5f9;
            border-radius: 999px;
        }
        .board-scroll::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 999px;
        }
    </style>
</head>
<body class="h-[100dvh] w-screen flex flex-col justify-between p-2 sm:p-3 md:p-4 text-slate-800">

    <!-- ==================== 上部：ことばボード & コントロール ==================== -->
    <header class="flex flex-col gap-2 shrink-0">
        <!-- テキスト表示エリア（ことばボード） -->
        <div class="relative flex items-center bg-white border-4 border-amber-300 rounded-2xl sm:rounded-3xl px-3 sm:px-5 h-16 sm:h-20 md:h-24 shadow-sm">
            <!-- 左アイコン -->
            <div class="hidden sm:flex items-center justify-center w-10 h-10 md:w-12 md:h-12 rounded-full bg-amber-100 text-amber-600 mr-3 shrink-0 text-xl md:text-2xl">
                💬
            </div>

            <!-- 文字が並ぶエリア -->
            <div id="word-board" class="board-scroll flex-1 flex items-center gap-1.5 sm:gap-2 overflow-x-auto overflow-y-hidden h-full py-1">
                <span id="placeholder-text" class="text-slate-400 text-base sm:text-xl md:text-2xl font-bold tracking-wider select-none">
                    もじを おしてね！
                </span>
            </div>

            <!-- 編集アクションボタン群（ボード内右端） -->
            <div class="flex items-center gap-1.5 sm:gap-2 ml-2 shrink-0">
                <button onclick="addSpace(event)" title="くうはく" class="kana-btn bg-slate-100 hover:bg-slate-200 border-2 border-slate-300 text-slate-700 font-bold rounded-xl sm:rounded-2xl px-2.5 sm:px-3.5 py-2 sm:py-2.5 text-xs sm:text-sm md:text-base flex flex-col items-center justify-center leading-tight">
                    <span>␣</span>
                    <span class="text-[10px] sm:text-xs">あける</span>
                </button>
                <button onclick="backspaceChar(event)" title="1もじけす" class="kana-btn bg-orange-100 hover:bg-orange-200 border-2 border-orange-300 text-orange-800 font-bold rounded-xl sm:rounded-2xl px-2.5 sm:px-3.5 py-2 sm:py-2.5 text-xs sm:text-sm md:text-base flex flex-col items-center justify-center leading-tight">
                    <span>⌫</span>
                    <span class="text-[10px] sm:text-xs">1もじけす</span>
                </button>
                <button onclick="clearBoard(event)" title="ぜんぶけす" class="kana-btn bg-rose-100 hover:bg-rose-200 border-2 border-rose-300 text-rose-800 font-bold rounded-xl sm:rounded-2xl px-2.5 sm:px-3.5 py-2 sm:py-2.5 text-xs sm:text-sm md:text-base flex flex-col items-center justify-center leading-tight">
                    <span>🗑️</span>
                    <span class="text-[10px] sm:text-xs">ぜんぶ</span>
                </button>
            </div>
        </div>

        <!-- 再生・モード切替・補助ツールバー -->
        <div class="flex flex-wrap items-center justify-between gap-1.5 sm:gap-2">
            <!-- 左側：文字種切り替えタブ（清音 / 濁音・半濁音 / 拗音・促音） -->
            <div class="flex items-center bg-slate-200/80 p-1 rounded-2xl gap-1">
                <button id="tab-seion" onclick="switchMode('seion', event)" class="px-2.5 sm:px-4 py-1.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm md:text-base transition-all bg-white text-sky-700 shadow-sm">
                    あいうえお
                </button>
                <button id="tab-dakuon" onclick="switchMode('dakuon', event)" class="px-2.5 sm:px-4 py-1.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm md:text-base transition-all text-slate-600 hover:text-slate-800">
                    がぎぐ・ぱぴぷ
                </button>
                <button id="tab-youon" onclick="switchMode('youon', event)" class="px-2.5 sm:px-4 py-1.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm md:text-base transition-all text-slate-600 hover:text-slate-800">
                    ゃゅょ・っ
                </button>
            </div>

            <!-- 中央：大きく押しやすい「よみあげ」ボタン -->
            <button id="speak-all-btn" onclick="speakAllText(event)" class="kana-btn flex-1 sm:flex-initial min-w-[130px] sm:min-w-[180px] bg-gradient-to-b from-emerald-400 to-emerald-500 hover:from-emerald-500 hover:to-emerald-600 border-2 border-emerald-600 text-white font-black rounded-2xl px-4 sm:px-6 py-1.5 sm:py-2 text-sm sm:text-lg md:text-xl shadow-md flex items-center justify-center gap-2">
                <span class="text-lg sm:text-2xl">🔊</span>
                <span>よみあげ</span>
            </button>

            <!-- 右側：よく使うことばボタン & おとな向け設定ボタン -->
            <div class="flex items-center gap-1.5 sm:gap-2">
                <button onclick="togglePresetDrawer(event)" id="preset-toggle-btn" class="kana-btn bg-purple-100 hover:bg-purple-200 border-2 border-purple-300 text-purple-800 font-bold rounded-2xl px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm md:text-base flex items-center gap-1">
                    <span>🌟</span>
                    <span>よくつかうことば</span>
                </button>
                <button onclick="toggleSettingsModal(true)" title="おとなのせってい" class="kana-btn bg-slate-100 hover:bg-slate-200 border-2 border-slate-300 text-slate-700 font-bold rounded-2xl px-2.5 sm:px-3 py-1.5 sm:py-2 text-xs sm:text-sm md:text-base flex items-center gap-1">
                    <span>⚙️</span>
                    <span class="hidden md:inline">せってい</span>
                </button>
            </div>
        </div>

        <!-- よく使う単語・あいさつプリセットパネル（開閉式） -->
        <div id="preset-drawer" class="hidden bg-purple-50/95 border-2 border-purple-200 rounded-2xl p-2 sm:p-3 shadow-inner transition-all">
            <div class="flex items-center justify-between mb-1.5">
                <span class="text-xs sm:text-sm font-bold text-purple-800">タップすると ことばが はいって よみあげるよ！</span>
                <button onclick="togglePresetDrawer(event)" class="text-xs font-bold text-purple-600 hover:text-purple-900 px-2 py-0.5 rounded-lg bg-purple-100">とじる ✕</button>
            </div>
            <div id="preset-buttons-container" class="grid grid-cols-3 sm:grid-cols-6 gap-1.5 sm:gap-2">
                <!-- JSで動的生成 -->
            </div>
        </div>
    </header>

    <!-- ==================== メイン：50音文字盤グリッド ==================== -->
    <main class="flex-1 min-h-0 my-1.5 sm:my-2 flex flex-col justify-center">
        <!-- 
            日本の標準的な50音表（右列から「あいうえお」「かきくけこ」…「わをん」）
            10列 × 5行のグリッド構成
        -->
        <div id="kana-grid" class="w-full h-full grid grid-cols-10 grid-rows-5 gap-1 sm:gap-1.5 md:gap-2">
            <!-- JSで50音ボタンを自動生成 -->
        </div>
    </main>

    <!-- ==================== 設定モーダル（保護者・指導者向け） ==================== -->
    <div id="settings-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl border-4 border-sky-200 max-w-md w-full p-5 sm:p-6 shadow-2xl">
            <div class="flex items-center justify-between border-b-2 border-slate-100 pb-3 mb-4">
                <h2 class="text-lg sm:text-xl font-black text-slate-800 flex items-center gap-2">
                    <span>⚙️</span>
                    <span>おとなの せってい（音声・効果音）</span>
                </h2>
                <button onclick="toggleSettingsModal(false)" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center font-bold text-slate-600">✕</button>
            </div>

            <div class="space-y-4 text-sm sm:text-base">
                <!-- 読み上げのはやさ -->
                <div>
                    <label class="block font-bold text-slate-700 mb-1.5">🐢 よみあげの はやさ</label>
                    <div class="grid grid-cols-2 gap-2">
                        <button id="rate-slow" onclick="setSpeechRate(0.75)" class="py-2.5 px-3 rounded-xl border-2 font-bold transition-all">
                            ゆっくり（れんしゅう用）
                        </button>
                        <button id="rate-normal" onclick="setSpeechRate(1.0)" class="py-2.5 px-3 rounded-xl border-2 font-bold transition-all">
                            ふつう
                        </button>
                    </div>
                </div>

                <!-- 声の高さ -->
                <div>
                    <label class="block font-bold text-slate-700 mb-1.5">🎵 こえの たかさ</label>
                    <div class="grid grid-cols-2 gap-2">
                        <button id="pitch-high" onclick="setSpeechPitch(1.25)" class="py-2.5 px-3 rounded-xl border-2 font-bold transition-all">
                            たかめ（こども向け）
                        </button>
                        <button id="pitch-normal" onclick="setSpeechPitch(1.0)" class="py-2.5 px-3 rounded-xl border-2 font-bold transition-all">
                            ふつう
                        </button>
                    </div>
                </div>

                <!-- 効果音（ポコッという音）のON/OFF -->
                <div class="flex items-center justify-between bg-slate-50 p-3 rounded-2xl border border-slate-200">
                    <div>
                        <div class="font-bold text-slate-800">🔔 タッチ効果音（ポコッ）</div>
                        <div class="text-xs text-slate-500">ボタンを押した時のやさしい操作音</div>
                    </div>
                    <button id="sfx-toggle" onclick="toggleSfx()" class="w-14 h-8 rounded-full bg-emerald-500 relative transition-colors p-1">
                        <div id="sfx-knob" class="w-6 h-6 rounded-full bg-white shadow-md transform translate-x-6 transition-transform"></div>
                    </button>
                </div>

                <!-- 音声テストボタン -->
                <div class="pt-2">
                    <button onclick="testVoice()" class="w-full py-2.5 bg-sky-100 hover:bg-sky-200 text-sky-800 font-bold rounded-xl border-2 border-sky-300 transition-colors">
                        🔊 こえの テスト（「あいうえお」）
                    </button>
                </div>
            </div>

            <div class="mt-6">
                <button onclick="toggleSettingsModal(false)" class="w-full py-3 bg-sky-500 hover:bg-sky-600 text-white font-black rounded-2xl shadow-md text-base">
                    けってい（とじる）
                </button>
            </div>
        </div>
    </div>

    <!-- トースト通知（音声非対応時などのやさしいメッセージ表示） -->
    <div id="toast-msg" class="fixed bottom-4 left-1/2 -translate-x-1/2 bg-slate-800/90 text-white px-4 py-2 rounded-full text-sm font-bold shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50">
    </div>

    <script>
        /**
         * ============================================================================
         * 1. データ定義（50音配列・行ごとのパステルカラー・プリセット単語）
         * ============================================================================
         */
        
        // 行ごとのやさしいパステルカラー定義（右から左へ：あ行〜わ行）
        const COL_THEMES = [
            { name: 'あ行', bg: 'bg-rose-100 hover:bg-rose-200', border: 'border-rose-300', text: 'text-rose-900' },       // 0: あ
            { name: 'か行', bg: 'bg-orange-100 hover:bg-orange-200', border: 'border-orange-300', text: 'text-orange-900' }, // 1: か
            { name: 'さ行', bg: 'bg-amber-100 hover:bg-amber-200', border: 'border-amber-300', text: 'text-amber-900' },   // 2: さ
            { name: 'た行', bg: 'bg-lime-100 hover:bg-lime-200', border: 'border-lime-300', text: 'text-lime-900' },       // 3: た
            { name: 'な行', bg: 'bg-emerald-100 hover:bg-emerald-200', border: 'border-emerald-300', text: 'text-emerald-900' }, // 4: な
            { name: 'は行', bg: 'bg-teal-100 hover:bg-teal-200', border: 'border-teal-300', text: 'text-teal-900' },       // 5: は
            { name: 'ま行', bg: 'bg-sky-100 hover:bg-sky-200', border: 'border-sky-300', text: 'text-sky-900' },          // 6: ま
            { name: 'や行', bg: 'bg-indigo-100 hover:bg-indigo-200', border: 'border-indigo-300', text: 'text-indigo-900' }, // 7: や
            { name: 'ら行', bg: 'bg-purple-100 hover:bg-purple-200', border: 'border-purple-300', text: 'text-purple-900' }, // 8: ら
            { name: 'わ行', bg: 'bg-pink-100 hover:bg-pink-200', border: 'border-pink-300', text: 'text-pink-900' }        // 9: わ
        ];

        // 各モードの10列（右から左の順で定義し、描画時に右から配置）× 5行データ
        // 配列のインデックス0が「右端の列（あ行など）」になるように定義
        const KANA_DATA = {
            seion: [
                ['あ', 'い', 'う', 'え', 'お'],
                ['か', 'き', 'く', 'け', 'こ'],
                ['さ', 'し', 'す', 'せ', 'そ'],
                ['た', 'ち', 'つ', 'て', 'と'],
                ['な', 'に', 'ぬ', 'ね', 'の'],
                ['は', 'ひ', 'ふ', 'へ', 'ほ'],
                ['ま', 'み', 'む', 'め', 'も'],
                ['や', '',   'ゆ', '',   'よ'],
                ['ら', 'り', 'る', 'れ', 'ろ'],
                ['わ', '',   'を', '',   'ん']
            ],
            dakuon: [
                ['が', 'ぎ', 'ぐ', 'げ', 'ご'],
                ['ざ', 'じ', 'ず', 'ぜ', 'ぞ'],
                ['だ', 'ぢ', 'づ', 'で', 'ど'],
                ['ば', 'び', 'ぶ', 'べ', 'ぼ'],
                ['ぱ', 'ぴ', 'ぷ', 'ぺ', 'ぽ'],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', '']
            ],
            youon: [
                ['ゃ', '',   'ゅ', '',   'ょ'],
                ['っ', '',   'ー', '',   ''],
                ['ぁ', 'ぃ', 'ぅ', 'ぇ', 'ぉ'],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', ''],
                ['', '', '', '', '']
            ]
        };

        // 単音読み上げ時にWeb Speech APIが誤読（例：「は」を「わ」、「へ」を「え」、「を」を「お」等）しないための読み仮名マッピング
        const PHONETIC_MAP = {
            'は': 'は',
            'へ': 'へ',
            'を': 'を',
            'っ': 'つ',
            'ゃ': 'や',
            'ゅ': 'ゆ',
            'ょ': 'よ',
            'ぁ': 'あ',
            'ぃ': 'い',
            'ぅ': 'う',
            'ぇ': 'え',
            'ぉ': 'お',
            'ー': 'のばす'
        };

        // よく使うことばプリセット
        const PRESET_WORDS = [
            { text: 'おはよう', emoji: '☀️' },
            { text: 'ありがとう', emoji: '🌸' },
            { text: 'ごめんなさい', emoji: '🙇' },
            { text: 'はい', emoji: '⭕' },
            { text: 'いいえ', emoji: '❌' },
            { text: 'すき', emoji: '❤️' },
            { text: 'いや', emoji: '😣' },
            { text: 'いたい', emoji: '🩹' },
            { text: 'トイレ', emoji: '🚽' },
            { text: 'おみず', emoji: '💧' },
            { text: 'おなかすいた', emoji: '🍙' },
            { text: 'たすけて', emoji: '🆘' }
        ];

        /**
         * ============================================================================
         * 2. アプリ状態管理
         * ============================================================================
         */
        let currentMode = 'seion';     // 'seion' | 'dakuon' | 'youon'
        let boardChars = [];           // 入力された文字の配列
        let isSpeakingAll = false;     // 全文読み上げ中フラグ
        let speechRate = 0.85;         // 読み上げ速度（デフォルトは少しゆっくり）
        let speechPitch = 1.2;         // 声の高さ（デフォルトは子ども向けに少し高め）
        let sfxEnabled = true;         // Web Audio API効果音の有効/無効
        let jaVoice = null;            // 日本語音声オブジェクト
        let audioCtx = null;           // Web Audio API コンテキスト

        /**
         * ============================================================================
         * 3. 音声・効果音エンジン (Web Speech API & Web Audio API)
         * ============================================================================
         */
        
        // 日本語音声の初期化・取得
        function initVoices() {
            if (!('speechSynthesis' in window)) return;
            const voices = window.speechSynthesis.getVoices();
            // 日本語音声を優先順位をつけて選択（Google日本語やKyoko、Otoyaなど自然な音声を優先）
            const jaVoices = voices.filter(v => v.lang.includes('ja') || v.lang.includes('JP'));
            if (jaVoices.length > 0) {
                jaVoice = jaVoices.find(v => v.name.includes('Google') || v.name.includes('Kyoko') || v.name.includes('Nanami')) || jaVoices[0];
            }
        }

        if ('speechSynthesis' in window) {
            initVoices();
            window.speechSynthesis.onvoiceschanged = initVoices;
        }

        // Web Audio API による優しい「ポコッ」というタッチ音
        function playPopSound(pitchMultiplier = 1.0) {
            if (!sfxEnabled) return;
            try {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContext();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }

                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                // 丸みのあるサイン波で水滴・木琴のような優しい音を作る
                osc.type = 'sine';
                const baseFreq = 420 * pitchMultiplier;
                osc.frequency.setValueAtTime(baseFreq, now);
                osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.45, now + 0.08);

                gain.gain.setValueAtTime(0.01, now);
                gain.gain.linearRampToValueAtTime(0.22, now + 0.015);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start(now);
                osc.stop(now + 0.13);
            } catch (e) {
                // オーディオ再生エラーは無視して動作継続
            }
        }

        // 消去時の軽い「シュッ」音
        function playEraseSound() {
            if (!sfxEnabled) return;
            try {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContext();
                }
                if (audioCtx.state === 'suspended') audioCtx.resume();

                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                osc.type = 'triangle';
                osc.frequency.setValueAtTime(340, now);
                osc.frequency.exponentialRampToValueAtTime(160, now + 0.09);

                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start(now);
                osc.stop(now + 0.11);
            } catch (e) {}
        }

        // 1文字をクリアに発音する
        function speakSingleChar(char) {
            if (!('speechSynthesis' in window)) {
                showToast('このブラウザは音声読み上げに対応していません');
                return;
            }
            // 連続タップ時は前の発話をキャンセルして即座に反応させる
            window.speechSynthesis.cancel();
            isSpeakingAll = false;
            clearHighlight();

            const textToSpeak = PHONETIC_MAP[char] || char;
            const utter = new SpeechSynthesisUtterance(textToSpeak);
            utter.lang = 'ja-JP';
            if (jaVoice) utter.voice = jaVoice;
            utter.rate = speechRate;
            utter.pitch = speechPitch;
            utter.volume = 1.0;

            window.speechSynthesis.speak(utter);
        }

        // ことばボードの文字をまとめて読み上げ＆1文字ずつハイライト
        function speakAllText(event) {
            if (event) spawnParticles(event.clientX, event.clientY, ['🎵', '✨', '🎶']);
            playPopSound(1.2);

            if (boardChars.length === 0) {
                showToast('まずは もじを おして ことばを つくってね！');
                return;
            }

            if (!('speechSynthesis' in window)) {
                showToast('音声読み上げ機能が使えません');
                return;
            }

            window.speechSynthesis.cancel();
            clearHighlight();

            const fullText = boardChars.join('');
            const utter = new SpeechSynthesisUtterance(fullText);
            utter.lang = 'ja-JP';
            if (jaVoice) utter.voice = jaVoice;
            utter.rate = speechRate;
            utter.pitch = speechPitch;
            utter.volume = 1.0;

            isSpeakingAll = true;
            const speakBtn = document.getElementById('speak-all-btn');
            speakBtn.classList.add('ring-4', 'ring-amber-300');

            // 1文字ずつのハイライトアニメーション（onboundary対応 + フォールバックタイマー）
            let boundaryTriggered = false;
            utter.onboundary = (e) => {
                if (e.name === 'word' || e.charIndex !== undefined) {
                    boundaryTriggered = true;
                    highlightCharAt(e.charIndex);
                }
            };

            // onboundaryが発火しないブラウザ（一部のiOS Safari等）向けの推定タイマーハイライト
            const estimatedCharDuration = (320 / speechRate); // 1文字あたりの目安ms
            let fallbackTimers = [];
            boardChars.forEach((_, idx) => {
                const timer = setTimeout(() => {
                    if (!boundaryTriggered && isSpeakingAll) {
                        highlightCharAt(idx);
                    }
                }, idx * estimatedCharDuration);
                fallbackTimers.push(timer);
            });

            utter.onend = () => {
                isSpeakingAll = false;
                fallbackTimers.forEach(clearTimeout);
                clearHighlight();
                speakBtn.classList.remove('ring-4', 'ring-amber-300');
            };

            utter.onerror = () => {
                isSpeakingAll = false;
                fallbackTimers.forEach(clearTimeout);
                clearHighlight();
                speakBtn.classList.remove('ring-4', 'ring-amber-300');
            };

            window.speechSynthesis.speak(utter);
        }

        // 指定インデックスの文字カードをハイライト
        function highlightCharAt(index) {
            clearHighlight();
            const cards = document.querySelectorAll('.board-char-card');
            if (cards[index]) {
                cards[index].classList.add('char-speaking');
                cards[index].scrollIntoView({ behavior: 'smooth', inline: 'center', block: 'nearest' });
            }
        }

        function clearHighlight() {
            document.querySelectorAll('.board-char-card').forEach(el => {
                el.classList.remove('char-speaking');
            });
        }

        /**
         * ============================================================================
         * 4. UIレンダリング & インタラクション処理
         * ============================================================================
         */
        
        // 50音グリッドの描画（日本の標準配列：右列から「あいうえお」…左列「わをん」）
        function renderKanaGrid() {
            const grid = document.getElementById('kana-grid');
            grid.innerHTML = '';

            const columns = KANA_DATA[currentMode]; // index 0 が右端（あ行）

            // CSS Gridは左から右へ配置されるため、
            // row = 0..4 (あ段〜お段) のループの中で、
            // visualCol = 0..9 (左端〜右端) に対して dataColIndex = 9 - visualCol を参照する
            for (let row = 0; row < 5; row++) {
                for (let visualCol = 0; visualCol < 10; visualCol++) {
                    const dataColIndex = 9 - visualCol;
                    const char = columns[dataColIndex][row];
                    const theme = COL_THEMES[dataColIndex];

                    const cell = document.createElement('div');
                    cell.className = 'w-full h-full flex items-center justify-center';

                    if (char) {
                        const btn = document.createElement('button');
                        btn.type = 'button';
                        btn.textContent = char;
                        btn.setAttribute('aria-label', char);
                        btn.className = `kana-btn w-full h-full rounded-xl sm:rounded-2xl md:rounded-3xl border-2 sm:border-[3px] ${theme.bg} ${theme.border} ${theme.text} font-black text-xl sm:text-3xl md:text-4xl lg:text-[2.6rem] flex items-center justify-center cursor-pointer select-none`;

                        // タッチ・クリックイベント
                        btn.addEventListener('click', (e) => {
                            handleKanaPress(char, btn, e, row);
                        });

                        cell.appendChild(btn);
                    } else {
                        // 空マス（や行のい・え、わ行のい・え等）は薄いプレースホルダーにして50音の空間認識を助ける
                        const emptySlot = document.createElement('div');
                        emptySlot.className = 'w-full h-full rounded-xl sm:rounded-2xl bg-slate-100/50 border border-dashed border-slate-200/70';
                        cell.appendChild(emptySlot);
                    }

                    grid.appendChild(cell);
                }
            }
        }

        // 文字ボタンが押された時の総合フィードバック処理
        function handleKanaPress(char, btnElement, event, rowIndex) {
            // 1. 弾むアニメーション
            btnElement.classList.remove('animate-pop');
            void btnElement.offsetWidth; // リフロー強制で連続クリック時もアニメーション再生
            btnElement.classList.add('animate-pop');

            // 2. 効果音（段によって少しずつ音程を変えて楽しくする）
            const pitchScale = 1.0 + (4 - rowIndex) * 0.04;
            playPopSound(pitchScale);

            // 3. 星・音符のパーティクル演出
            const rect = btnElement.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            spawnParticles(centerX, centerY, ['⭐', '🎵', '✨', '🌸']);

            // 4. 単音音声フィードバック
            speakSingleChar(char);

            // 5. 上部の「ことばボード」に追加
            boardChars.push(char);
            renderWordBoard();
        }

        // 上部の「ことばボード」の描画
        function renderWordBoard() {
            const board = document.getElementById('word-board');
            board.innerHTML = '';

            if (boardChars.length === 0) {
                const placeholder = document.createElement('span');
                placeholder.id = 'placeholder-text';
                placeholder.className = 'text-slate-400 text-base sm:text-xl md:text-2xl font-bold tracking-wider select-none';
                placeholder.textContent = 'もじを おしてね！';
                board.appendChild(placeholder);
                return;
            }

            boardChars.forEach((char, idx) => {
                const card = document.createElement('button');
                card.type = 'button';
                card.className = 'board-char-card shrink-0 min-w-[2.4rem] sm:min-w-[3.2rem] md:min-w-[3.8rem] h-11 sm:h-14 md:h-16 px-2 rounded-xl sm:rounded-2xl bg-amber-50 border-2 border-amber-300 text-slate-800 font-black text-xl sm:text-3xl md:text-4xl flex items-center justify-center shadow-xs transition-transform hover:scale-105 cursor-pointer';
                
                if (char === '　') {
                    card.innerHTML = '<span class="text-slate-300 text-sm">␣</span>';
                } else {
                    card.textContent = char;
                }

                // ボード上の文字をタップしてもその1音を確認できる
                card.addEventListener('click', () => {
                    if (char !== '　') {
                        playPopSound(1.1);
                        speakSingleChar(char);
                        highlightCharAt(idx);
                        setTimeout(clearHighlight, 500);
                    }
                });

                board.appendChild(card);
            });

            // 自動で右端（最新文字）へスクロール
            board.scrollLeft = board.scrollWidth;
        }

        // スペース（空白）追加
        function addSpace(event) {
            if (event) spawnParticles(event.clientX, event.clientY, ['✨']);
            playPopSound(0.9);
            boardChars.push('　');
            renderWordBoard();
        }

        // 1文字消去（バックスペース）
        function backspaceChar(event) {
            if (boardChars.length === 0) return;
            playEraseSound();
            boardChars.pop();
            renderWordBoard();
        }

        // 全消去（クリア）
        function clearBoard(event) {
            if (boardChars.length === 0) return;
            if ('speechSynthesis' in window) window.speechSynthesis.cancel();
            playEraseSound();
            boardChars = [];
            renderWordBoard();
        }

        // 文字種タブ切り替え（清音 / 濁音・半濁音 / 拗音・促音）
        function switchMode(mode, event) {
            currentMode = mode;
            playPopSound(1.15);

            const tabs = {
                seion: document.getElementById('tab-seion'),
                dakuon: document.getElementById('tab-dakuon'),
                youon: document.getElementById('tab-youon')
            };

            Object.keys(tabs).forEach(key => {
                if (key === mode) {
                    tabs[key].className = 'px-2.5 sm:px-4 py-1.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm md:text-base transition-all bg-white text-sky-700 shadow-sm scale-105';
                } else {
                    tabs[key].className = 'px-2.5 sm:px-4 py-1.5 sm:py-2 rounded-xl font-bold text-xs sm:text-sm md:text-base transition-all text-slate-600 hover:text-slate-800';
                }
            });

            renderKanaGrid();
        }

        // よく使うことばパネルの描画＆開閉
        function initPresetDrawer() {
            const container = document.getElementById('preset-buttons-container');
            container.innerHTML = '';

            PRESET_WORDS.forEach(item => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'kana-btn bg-white hover:bg-purple-100 border-2 border-purple-200 rounded-xl py-1.5 sm:py-2 px-2 flex items-center justify-center gap-1.5 text-xs sm:text-sm md:text-base font-bold text-slate-800 shadow-xs';
                btn.innerHTML = `<span class="text-base sm:text-lg">${item.emoji}</span><span>${item.text}</span>`;

                btn.addEventListener('click', (e) => {
                    // ボードに単語をセットして読み上げる
                    boardChars = item.text.split('');
                    renderWordBoard();
                    speakAllText(e);
                });

                container.appendChild(btn);
            });
        }

        function togglePresetDrawer(event) {
            playPopSound(1.1);
            const drawer = document.getElementById('preset-drawer');
            drawer.classList.toggle('hidden');
        }

        // パーティクル（星・音符）アニメーション生成
        function spawnParticles(x, y, emojis) {
            const count = 3;
            for (let i = 0; i < count; i++) {
                const el = document.createElement('div');
                el.className = 'particle';
                el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                
                // ランダムな飛び散り方向
                const angle = (Math.random() * Math.PI) - Math.PI; // 主に上方向へ
                const dist = 35 + Math.random() * 45;
                const tx = Math.cos(angle) * dist + (Math.random() * 30 - 15);
                const ty = Math.sin(angle) * dist - 10;
                const rot = (Math.random() * 60 - 30) + 'deg';

                el.style.left = `${x}px`;
                el.style.top = `${y}px`;
                el.style.setProperty('--tx', `${tx}px`);
                el.style.setProperty('--ty', `${ty}px`);
                el.style.setProperty('--rot', rot);

                document.body.appendChild(el);
                setTimeout(() => el.remove(), 800);
            }
        }

        /**
         * ============================================================================
         * 5. 設定モーダル制御
         * ============================================================================
         */
        function toggleSettingsModal(show) {
            const modal = document.getElementById('settings-modal');
            if (show) {
                updateSettingsUI();
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        }

        function setSpeechRate(rate) {
            speechRate = rate;
            playPopSound(1.0);
            updateSettingsUI();
        }

        function setSpeechPitch(pitch) {
            speechPitch = pitch;
            playPopSound(1.1);
            updateSettingsUI();
        }

        function toggleSfx() {
            sfxEnabled = !sfxEnabled;
            if (sfxEnabled) playPopSound(1.2);
            updateSettingsUI();
        }

        function updateSettingsUI() {
            const slowBtn = document.getElementById('rate-slow');
            const normalRateBtn = document.getElementById('rate-normal');
            const highPitchBtn = document.getElementById('pitch-high');
            const normalPitchBtn = document.getElementById('pitch-normal');
            const sfxToggle = document.getElementById('sfx-toggle');
            const sfxKnob = document.getElementById('sfx-knob');

            const activeClass = 'bg-sky-100 border-sky-500 text-sky-900';
            const inactiveClass = 'bg-white border-slate-200 text-slate-600';

            slowBtn.className = `py-2.5 px-3 rounded-xl border-2 font-bold transition-all ${speechRate < 1.0 ? activeClass : inactiveClass}`;
            normalRateBtn.className = `py-2.5 px-3 rounded-xl border-2 font-bold transition-all ${speechRate >= 1.0 ? activeClass : inactiveClass}`;

            highPitchBtn.className = `py-2.5 px-3 rounded-xl border-2 font-bold transition-all ${speechPitch > 1.0 ? activeClass : inactiveClass}`;
            normalPitchBtn.className = `py-2.5 px-3 rounded-xl border-2 font-bold transition-all ${speechPitch <= 1.0 ? activeClass : inactiveClass}`;

            if (sfxEnabled) {
                sfxToggle.classList.remove('bg-slate-300');
                sfxToggle.classList.add('bg-emerald-500');
                sfxKnob.classList.add('translate-x-6');
            } else {
                sfxToggle.classList.remove('bg-emerald-500');
                sfxToggle.classList.add('bg-slate-300');
                sfxKnob.classList.remove('translate-x-6');
            }
        }

        function testVoice() {
            if (!('speechSynthesis' in window)) {
                showToast('この端末は音声読み上げに対応していません');
                return;
            }
            window.speechSynthesis.cancel();
            const utter = new SpeechSynthesisUtterance('あ、い、う、え、お');
            utter.lang = 'ja-JP';
            if (jaVoice) utter.voice = jaVoice;
            utter.rate = speechRate;
            utter.pitch = speechPitch;
            window.speechSynthesis.speak(utter);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast-msg');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2600);
        }

        // 初期描画実行
        window.addEventListener('DOMContentLoaded', () => {
            renderKanaGrid();
            renderWordBoard();
            initPresetDrawer();
        });
    </script>
</body>
</html>
