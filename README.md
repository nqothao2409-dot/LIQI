<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="StudyMate - Ứng dụng học tập thông minh với AI, Timer, Camera Time-lapse">
    <title>StudyMate - Ứng dụng học tập thông minh</title>
    
    <!-- Font Awesome CDN -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        /* ==================== CUSTOM STYLES ==================== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
        }

        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .glass-effect {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .tab-btn {
            transition: all 0.3s ease;
        }

        .tab-btn.active {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .timer-mode-btn, .music-btn {
            transition: all 0.3s ease;
        }

        .timer-mode-btn.active {
            background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
            color: white;
        }

        .music-btn.playing {
            background: #eff6ff;
            border: 2px solid #3b82f6;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .animate-slideIn {
            animation: slideIn 0.3s ease-out;
        }

        .animate-pulse {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }

        .toast {
            animation: slideIn 0.3s ease-out;
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }

        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }

        ::-webkit-scrollbar-thumb {
            background: #888;
            border-radius: 3px;
        }

        .scrollbar-hide::-webkit-scrollbar {
            display: none;
        }

        #chatMessages::-webkit-scrollbar {
            width: 6px;
        }

        #chatMessages::-webkit-scrollbar-thumb {
            background: #d1d5db;
            border-radius: 3px;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Header -->
    <header class="gradient-bg text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <i class="fas fa-graduation-cap text-3xl"></i>
                    <div>
                        <h1 class="text-2xl font-bold">StudyMate</h1>
                        <p class="text-xs opacity-90">Học tập thông minh</p>
                    </div>
                </div>
                <div class="flex items-center gap-3 flex-wrap">
                    <div class="glass-effect px-3 py-1.5 rounded-full text-sm">
                        <i class="fas fa-trophy text-yellow-400"></i>
                        <span class="ml-1">Lv <span id="userLevel">1</span></span>
                    </div>
                    <div class="glass-effect px-3 py-1.5 rounded-full text-sm">
                        <i class="fas fa-bolt text-yellow-400"></i>
                        <span id="userXP" class="ml-1 font-bold">0 XP</span>
                    </div>
                    <div class="glass-effect px-3 py-1.5 rounded-full text-sm">
                        <i class="fas fa-fire text-orange-400"></i>
                        <span id="streak" class="ml-1 font-bold">0</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <div class="container mx-auto px-4 py-6">
        <!-- Tab Navigation -->
        <div class="bg-white rounded-lg shadow-md p-2 mb-6 overflow-x-auto">
            <div class="flex gap-2 min-w-max">
                <button onclick="showTab('deep-work')" class="tab-btn active px-4 py-2 rounded-lg font-medium whitespace-nowrap">
                    <i class="fas fa-brain mr-2"></i>Deep Work
                </button>
                <button onclick="showTab('ai-assistant')" class="tab-btn px-4 py-2 rounded-lg font-medium whitespace-nowrap hover:bg-gray-100">
                    <i class="fas fa-robot mr-2"></i>AI Assistant
                </button>
                <button onclick="showTab('schedule')" class="tab-btn px-4 py-2 rounded-lg font-medium whitespace-nowrap hover:bg-gray-100">
                    <i class="fas fa-calendar mr-2"></i>Lịch học
                </button>
                <button onclick="showTab('community')" class="tab-btn px-4 py-2 rounded-lg font-medium whitespace-nowrap hover:bg-gray-100">
                    <i class="fas fa-users mr-2"></i>Cộng đồng
                </button>
            </div>
        </div>

        <!-- Deep Work Tab -->
        <div id="deep-work-tab" class="tab-content">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Timer Section -->
                <div class="lg:col-span-2 space-y-6">
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h2 class="text-xl font-bold mb-4 flex items-center gap-2">
                            <i class="fas fa-clock text-blue-500"></i>
                            Timer Học Tập
                        </h2>
                        
                        <!-- Timer Mode Selection -->
                        <div class="flex gap-2 mb-6">
                            <button onclick="setTimerMode('pomodoro')" class="timer-mode-btn active flex-1 px-4 py-2 rounded-lg font-medium bg-gray-100">
                                Pomodoro
                            </button>
                            <button onclick="setTimerMode('countdown')" class="timer-mode-btn flex-1 px-4 py-2 rounded-lg font-medium bg-gray-100">
                                Đếm ngược
                            </button>
                            <button onclick="setTimerMode('stopwatch')" class="timer-mode-btn flex-1 px-4 py-2 rounded-lg font-medium bg-gray-100">
                                Stopwatch
                            </button>
                        </div>

                        <!-- Timer Display -->
                        <div class="text-center py-8">
                            <div id="timerDisplay" class="text-6xl md:text-7xl font-bold text-gray-800 mb-4 font-mono">25:00</div>
                            <div id="timerPhase" class="text-lg text-gray-500 mb-6">Sẵn sàng học tập 🎯</div>
                            
                            <!-- Timer Controls -->
                            <div class="flex justify-center gap-4">
                                <button onclick="toggleTimer()" id="playPauseBtn" class="bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 text-white px-8 py-3 rounded-lg font-bold text-lg transition-all shadow-lg hover:shadow-xl">
                                    <i class="fas fa-play mr-2"></i>Bắt đầu
                                </button>
                                <button onclick="resetTimer()" class="bg-gray-200 hover:bg-gray-300 text-gray-800 px-6 py-3 rounded-lg font-bold transition-all">
                                    <i class="fas fa-redo mr-2"></i>Reset
                                </button>
                            </div>
                        </div>

                        <!-- Settings -->
                        <details class="border-t pt-4 mt-4">
                            <summary class="cursor-pointer font-semibold mb-3 flex items-center gap-2 hover:text-blue-600">
                                <i class="fas fa-cog text-gray-500"></i>Cài đặt Timer
                            </summary>
                            <div class="grid grid-cols-3 gap-4 mt-3">
                                <div>
                                    <label class="text-xs text-gray-500 block mb-1">Làm việc (phút)</label>
                                    <input type="number" id="workMinutes" value="25" min="1" max="60" class="w-full border rounded-lg px-3 py-2">
                                </div>
                                <div>
                                    <label class="text-xs text-gray-500 block mb-1">Nghỉ ngắn (phút)</label>
                                    <input type="number" id="shortBreak" value="5" min="1" max="30" class="w-full border rounded-lg px-3 py-2">
                                </div>
                                <div>
                                    <label class="text-xs text-gray-500 block mb-1">Nghỉ dài (phút)</label>
                                    <input type="number" id="longBreak" value="15" min="1" max="60" class="w-full border rounded-lg px-3 py-2">
                                </div>
                            </div>
                        </details>
                    </div>

                    <!-- Camera Section -->
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h2 class="text-xl font-bold flex items-center gap-2">
                                <i class="fas fa-camera text-purple-500"></i>
                                Camera Time-lapse
                            </h2>
                            <button onclick="downloadFrames()" id="downloadBtn" class="hidden text-sm bg-purple-500 text-white px-3 py-1 rounded-lg hover:bg-purple-600">
                                <i class="fas fa-download mr-1"></i>Tải xuống
                            </button>
                        </div>
                        <div id="cameraContainer" class="relative bg-gray-900 rounded-lg overflow-hidden" style="min-height: 300px;">
                            <video id="cameraVideo" autoplay playsinline muted class="w-full h-full object-cover hidden"></video>
                            <canvas id="cameraCanvas" class="hidden"></canvas>
                            <div id="cameraPlaceholder" class="flex items-center justify-center h-80 text-gray-400">
                                <div class="text-center">
                                    <i class="fas fa-video-slash text-6xl mb-4 opacity-50"></i>
                                    <p class="mb-4">Camera chưa bật</p>
                                    <button onclick="startCamera()" class="bg-gradient-to-r from-purple-500 to-pink-600 hover:from-purple-600 hover:to-pink-700 text-white px-6 py-2 rounded-lg font-medium">
                                        <i class="fas fa-video mr-2"></i>Bật camera
                                    </button>
                                </div>
                            </div>
                            <div id="recordingIndicator" class="hidden absolute top-4 right-4 bg-red-500 text-white px-3 py-1 rounded-full text-sm animate-pulse">
                                <i class="fas fa-circle mr-1"></i>Đang ghi
                            </div>
                            <div id="frameCount" class="hidden absolute bottom-4 left-4 bg-black bg-opacity-70 text-white px-3 py-1 rounded-lg text-sm">
                                <i class="fas fa-images mr-1"></i><span>0</span> khung hình
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Sidebar -->
                <div class="space-y-6">
                    <!-- Music Player -->
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h2 class="text-xl font-bold mb-4 flex items-center gap-2">
                            <i class="fas fa-music text-green-500"></i>
                            Nhạc Tập Trung
                        </h2>
                        
                        <div class="space-y-2 mb-4">
                            <button onclick="playMusic('lofi')" class="music-btn w-full text-left px-4 py-3 rounded-lg bg-gray-50 hover:bg-gray-100 border-2 border-transparent flex items-center justify-between">
                                <span><i class="fas fa-headphones text-blue-500 mr-2"></i>Lo-fi Beats</span>
                                <i class="fas fa-play text-xs opacity-50"></i>
                            </button>
                            <button onclick="playMusic('rain')" class="music-btn w-full text-left px-4 py-3 rounded-lg bg-gray-50 hover:bg-gray-100 border-2 border-transparent flex items-center justify-between">
                                <span><i class="fas fa-cloud-rain text-cyan-500 mr-2"></i>Tiếng Mưa</span>
                                <i class="fas fa-play text-xs opacity-50"></i>
                            </button>
                            <button onclick="playMusic('white-noise')" class="music-btn w-full text-left px-4 py-3 rounded-lg bg-gray-50 hover:bg-gray-100 border-2 border-transparent flex items-center justify-between">
                                <span><i class="fas fa-wave-square text-gray-500 mr-2"></i>White Noise</span>
                                <i class="fas fa-play text-xs opacity-50"></i>
                            </button>
                        </div>

                        <div id="musicControls" class="hidden">
                            <div class="flex items-center justify-center gap-4 mb-3">
                                <button onclick="pauseMusic()" class="p-3 bg-gray-100 hover:bg-gray-200 rounded-full transition">
                                    <i class="fas fa-pause"></i>
                                </button>
                                <button onclick="stopMusic()" class="p-3 bg-gray-100 hover:bg-gray-200 rounded-full transition">
                                    <i class="fas fa-stop"></i>
                                </button>
                            </div>
                            <div class="flex items-center gap-2">
                                <i class="fas fa-volume-up text-gray-500"></i>
                                <input type="range" id="volumeSlider" min="0" max="100" value="50" class="flex-1" oninput="setVolume(this.value)">
                                <span id="volumeValue" class="text-sm text-gray-500 w-10">50%</span>
                            </div>
                        </div>
                    </div>

                    <!-- Today Stats -->
                    <div class="bg-gradient-to-br from-blue-50 to-indigo-50 rounded-lg shadow-md p-6">
                        <h3 class="font-semibold mb-4 flex items-center gap-2">
                            <i class="fas fa-chart-line text-blue-500"></i>
                            Thống kê hôm nay
                        </h3>
                        <div class="space-y-3">
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-600">Thời gian học</span>
                                <span id="todayStudyTime" class="font-bold text-blue-600">0h 0m</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-600">Pomodoro hoàn thành</span>
                                <span id="todayPomodoros" class="font-bold text-blue-600">0</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-600">XP kiếm được</span>
                                <span id="todayXP" class="font-bold text-yellow-600">+0 XP</span>
                            </div>
                        </div>
                    </div>

                    <!-- Study Tip -->
                    <div class="bg-gradient-to-br from-yellow-50 to-orange-50 rounded-lg shadow-md p-6">
                        <h3 class="font-semibold mb-2 flex items-center gap-2">
                            <i class="fas fa-lightbulb text-yellow-500"></i>
                            Mẹo học tập
                        </h3>
                        <p class="text-sm text-gray-700" id="studyTip">Kỹ thuật Pomodoro giúp bạn duy trì sự tập trung cao trong thời gian ngắn, tránh kiệt sức.</p>
                        <button onclick="nextTip()" class="text-xs text-blue-600 hover:text-blue-700 mt-2">
                            <i class="fas fa-sync-alt mr-1"></i>Mẹo khác
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- AI Assistant Tab -->
        <div id="ai-assistant-tab" class="tab-content hidden">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Document Processor -->
                <div class="bg-white rounded-lg shadow-md p-6">
                    <h2 class="text-xl font-bold mb-4 flex items-center gap-2">
                        <i class="fas fa-file-upload text-blue-500"></i>
                        Xử Lý Tài Liệu AI
                    </h2>
                    
                    <div class="border-2 border-dashed border-gray-300 rounded-lg p-8 text-center hover:border-blue-400 transition-colors cursor-pointer" onclick="document.getElementById('docUpload').click()">
                        <i class="fas fa-cloud-upload-alt text-6xl text-gray-400 mb-4"></i>
                        <p class="text-sm text-gray-600 mb-2">Kéo thả file hoặc click để chọn</p>
                        <p class="text-xs text-gray-400 mb-4">Hỗ trợ: TXT, PDF, DOC</p>
                        <input type="file" id="docUpload" accept=".txt,.pdf,.doc,.docx" class="hidden" onchange="processDocument(this.files[0])">
                        <button class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-2 rounded-lg font-medium">
                            <i class="fas fa-folder-open mr-2"></i>Chọn file
                        </button>
                    </div>

                    <div id="docProcessing" class="hidden mt-6 text-center">
                        <div class="inline-block animate-spin rounded-full h-12 w-12 border-b-2 border-blue-500 mb-3"></div>
                        <p class="text-sm text-gray-600">Đang xử lý tài liệu...</p>
                    </div>

                    <div id="docResult" class="hidden mt-6 space-y-4">
                        <div>
                            <h3 class="font-semibold mb-2 flex items-center gap-2">
                                <i class="fas fa-file-alt text-blue-500"></i>
                                Tóm tắt
                            </h3>
                            <div id="docSummary" class="bg-gray-50 p-4 rounded-lg text-sm"></div>
                        </div>
                        
                        <div>
                            <h3 class="font-semibold mb-2 flex items-center gap-2">
                                <i class="fas fa-list-ul text-green-500"></i>
                                Ý chính
                            </h3>
                            <ul id="keyPoints" class="space-y-2"></ul>
                        </div>

                        <div>
                            <h3 class="font-semibold mb-2 flex items-center gap-2">
                                <i class="fas fa-question-circle text-purple-500"></i>
                                Câu hỏi ôn tập
                            </h3>
                            <div id="quizQuestions" class="space-y-3"></div>
                        </div>
                    </div>
                </div>

                <!-- AI Coach Chatbot -->
                <div class="bg-white rounded-lg shadow-md p-6 flex flex-col h-[700px]">
                    <h2 class="text-xl font-bold mb-4 flex items-center gap-2">
                        <i class="fas fa-robot text-purple-500"></i>
                        AI Coach
                    </h2>
                    
                    <div id="chatMessages" class="flex-1 overflow-y-auto space-y-3 mb-4 p-4 bg-gray-50 rounded-lg">
                        <div class="flex gap-3 animate-slideIn">
                            <div class="w-8 h-8 bg-gradient-to-br from-purple-500 to-pink-500 rounded-full flex items-center justify-center flex-shrink-0">
                                <i class="fas fa-robot text-white text-sm"></i>
                            </div>
                            <div class="bg-white p-3 rounded-lg shadow-sm max-w-[85%]">
                                <p class="text-sm">👋 Chào bạn! Tôi là <strong>AI Coach</strong>. Tôi có thể giúp bạn về học tập, quản lý thời gian và tư vấn nghề nghiệp. Bạn cần hỗ trợ gì? 🚀</p>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <div class="flex gap-2">
                            <input 
                                type="text" 
                                id="chatInput" 
                                placeholder="Nhập câu hỏi..." 
                                class="flex-1 border rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-purple-500"
                                onkeypress="if(event.key === 'Enter') sendMessage()"
                            >
                            <button onclick="sendMessage()" class="bg-gradient-to-r from-purple-500 to-pink-600 hover:from-purple-600 hover:to-pink-700 text-white px-6 py-2 rounded-lg">
                                <i class="fas fa-paper-plane"></i>
                            </button>
                        </div>

                        <div class="flex flex-wrap gap-2">
                            <button onclick="quickQuestion('Làm sao học hiệu quả?')" class="text-xs bg-gray-100 hover:bg-gray-200 px-3 py-1 rounded-full">
                                💡 Học hiệu quả
                            </button>
                            <button onclick="quickQuestion('Chọn ngành gì?')" class="text-xs bg-gray-100 hover:bg-gray-200 px-3 py-1 rounded-full">
                                🎯 Chọn ngành
                            </button>
                            <button onclick="quickQuestion('Quản lý thời gian?')" class="text-xs bg-gray-100 hover:bg-gray-200 px-3 py-1 rounded-full">
                                ⏰ Quản lý TG
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Schedule Tab -->
        <div id="schedule-tab" class="tab-content hidden">
            <div class="bg-white rounded-lg shadow-md p-6">
                <h2 class="text-xl font-bold mb-6 flex items-center gap-2">
                    <i class="fas fa-calendar-alt text-green-500"></i>
                    Lịch Học Của Bạn
                </h2>
                
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="bg-gray-50 p-6 rounded-lg">
                        <h3 class="font-semibold mb-4">Thêm sự kiện mới</h3>
                        <div class="space-y-3">
                            <input type="text" id="eventTitle" placeholder="Tiêu đề" class="w-full border rounded-lg px-4 py-2">
                            <input type="datetime-local" id="eventTime" class="w-full border rounded-lg px-4 py-2">
                            <textarea id="eventDesc" placeholder="Mô tả" class="w-full border rounded-lg px-4 py-2" rows="3"></textarea>
                            <button onclick="addEvent()" class="w-full bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded-lg font-medium">
                                <i class="fas fa-plus mr-2"></i>Thêm sự kiện
                            </button>
                        </div>
                    </div>

                    <div>
                        <h3 class="font-semibold mb-4">Sự kiện sắp tới</h3>
                        <div id="eventsList" class="space-y-3 max-h-96 overflow-y-auto">
                            <div class="text-center text-gray-400 py-12">
                                <i class="fas fa-calendar-times text-5xl mb-3 opacity-50"></i>
                                <p>Chưa có sự kiện nào</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Community Tab -->
        <div id="community-tab" class="tab-content hidden">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 space-y-6">
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h2 class="text-xl font-bold mb-4">Chia sẻ suy nghĩ</h2>
                        <textarea id="postContent" placeholder="Bạn đang nghĩ gì?" class="w-full border rounded-lg px-4 py-2" rows="3"></textarea>
                        <div class="flex justify-end mt-3">
                            <button onclick="createPost()" class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-2 rounded-lg">
                                <i class="fas fa-paper-plane mr-2"></i>Đăng bài
                            </button>
                        </div>
                    </div>

                    <div id="postsFeed">
                        <div class="bg-white rounded-lg shadow-md p-6">
                            <div class="flex items-start gap-3">
                                <div class="w-12 h-12 bg-gradient-to-br from-blue-400 to-purple-500 rounded-full flex items-center justify-center text-white font-bold text-lg">S</div>
                                <div class="flex-1">
                                    <div class="flex items-center gap-2 mb-2">
                                        <span class="font-semibold">StudyMate Team</span>
                                        <span class="text-xs text-gray-500">• Vừa xong</span>
                                    </div>
                                    <p class="text-gray-700 mb-3">🎉 Chào mừng đến với StudyMate! Hãy bắt đầu hành trình học tập của bạn ngay hôm nay! 🚀</p>
                                    <div class="flex gap-4 text-sm text-gray-500">
                                        <button class="hover:text-red-500"><i class="fas fa-heart mr-1"></i>15</button>
                                        <button class="hover:text-blue-500"><i class="fas fa-comment mr-1"></i>3</button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="space-y-6">
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h2 class="text-xl font-bold mb-4 flex items-center gap-2">
                            <i class="fas fa-trophy text-yellow-500"></i>
                            Top Học Viên
                        </h2>
                        <div id="leaderboard" class="space-y-3"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast Container -->
    <div id="toastContainer" class="fixed top-20 right-4 z-50 space-y-2"></div>

    <script>
        // ==================== GLOBAL STATE ====================
        let userData = JSON.parse(localStorage.getItem('studyMateData')) || {
            xp: 0,
            level: 1,
            streak: 0,
            todayStudyTime: 0,
            todayPomodoros: 0,
            todayXP: 0,
            lastStudyDate: null,
            events: []
        };

        let timerMode = 'pomodoro';
        let timerSeconds = 25 * 60;
        let timerRunning = false;
        let timerInterval = null;
        let pomodoroCount = 0;

        let cameraStream = null;
        let cameraFrames = [];
        let recording = false;
        let captureInterval = null;

        let audioContext = null;
        let currentAudio = null;
        let gainNode = null;

        const studyTips = [
            "Kỹ thuật Pomodoro giúp bạn duy trì sự tập trung cao, tránh kiệt sức.",
            "Học vào buổi sáng giúp tăng 30% khả năng ghi nhớ.",
            "Active Recall hiệu quả hơn đọc lại 200% trong ghi nhớ dài hạn.",
            "Nghỉ 5-10 phút mỗi 25 phút học giúp não củng cố thông tin.",
            "Spaced Repetition giúp ghi nhớ lâu gấp 10 lần học gạo.",
            "Giải thích kiến thức cho người khác là cách học hiệu quả nhất.",
            "Tắt thông báo điện thoại khi học tăng 40% hiệu suất.",
            "Ngủ đủ 7-8 tiếng giúp não xử lý thông tin tốt hơn.",
            "Tập thể dục 20-30 phút trước học tăng lưu lượng máu lên não."
        ];
        let currentTipIndex = 0;

        // ==================== INITIALIZATION ====================
        window.onload = function() {
            updateUI();
            checkStreak();
            loadLeaderboard();
            requestNotifications();
            setInterval(saveData, 60000);
        };

        // ==================== UI FUNCTIONS ====================
        function showTa
