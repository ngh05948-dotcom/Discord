<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Discord - Lời mời tham gia máy chủ</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts for Discord-like typography -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #1a1c1e;
            background-image: url('https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
        }

        /* Glitch Animation for Troll Screen */
        @keyframes glitch {
            0% {
                text-shadow: 0.05em 0 0 rgba(255, 0, 0, 0.75),
                            -0.025em -0.05em 0 rgba(0, 255, 0, 0.75),
                            0.025em 0.05em 0 rgba(0, 0, 255, 0.75);
            }
            14% {
                text-shadow: 0.05em 0 0 rgba(255, 0, 0, 0.75),
                            -0.025em -0.05em 0 rgba(0, 255, 0, 0.75),
                            0.025em 0.05em 0 rgba(0, 0, 255, 0.75);
            }
            15% {
                text-shadow: -0.05em -0.025em 0 rgba(255, 0, 0, 0.75),
                            0.025em 0.025em 0 rgba(0, 255, 0, 0.75),
                            -0.05em -0.05em 0 rgba(0, 0, 255, 0.75);
            }
            49% {
                text-shadow: -0.05em -0.025em 0 rgba(255, 0, 0, 0.75),
                            0.025em 0.025em 0 rgba(0, 255, 0, 0.75),
                            -0.05em -0.05em 0 rgba(0, 0, 255, 0.75);
            }
            50% {
                text-shadow: 0.025em 0.05em 0 rgba(255, 0, 0, 0.75),
                            0.05em 0 0 rgba(0, 255, 0, 0.75),
                            0 -0.05em 0 rgba(0, 0, 255, 0.75);
            }
            99% {
                text-shadow: 0.025em 0.05em 0 rgba(255, 0, 0, 0.75),
                            0.05em 0 0 rgba(0, 255, 0, 0.75),
                            0 -0.05em 0 rgba(0, 0, 255, 0.75);
            }
            100% {
                text-shadow: -0.025em 0 0 rgba(255, 0, 0, 0.75),
                            -0.025em -0.025em 0 rgba(0, 255, 0, 0.75),
                            -0.025em -0.05em 0 rgba(0, 0, 255, 0.75);
            }
        }

        .glitch-text {
            animation: glitch 1s infinite;
        }

        /* Shake animation for epic impact */
        @keyframes extreme-shake {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            10% { transform: translate(-3px, -2px) rotate(-1deg); }
            20% { transform: translate(-1px, 0px) rotate(1deg); }
            30% { transform: translate(0px, 2px) rotate(0deg); }
            40% { transform: translate(1px, -1px) rotate(1deg); }
            50% { transform: translate(-1px, 2px) rotate(-1deg); }
            60% { transform: translate(-3px, 1px) rotate(0deg); }
            70% { transform: translate(2px, 1px) rotate(-1deg); }
            80% { transform: translate(-1px, -1px) rotate(1deg); }
            90% { transform: translate(2px, 2px) rotate(0deg); }
        }

        .shake-element {
            animation: extreme-shake 0.4s ease-in-out;
        }

        /* Custom Discord blurple glow */
        .discord-glow {
            box-shadow: 0 10px 40px -10px rgba(88, 101, 242, 0.5);
        }

        /* Pulse for glowing buttons */
        @keyframes pulse-glow {
            0%, 100% { box-shadow: 0 0 15px rgba(239, 68, 68, 0.4); }
            50% { box-shadow: 0 0 30px rgba(239, 68, 68, 0.8); }
        }
        .pulse-red {
            animation: pulse-glow 2s infinite;
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-4 overflow-hidden relative">

    <!-- Blur background overlay -->
    <div class="absolute inset-0 bg-black/70 backdrop-blur-md z-0"></div>

    <!-- MAIN CONTAINER -->
    <div class="w-full max-w-[480px] z-10 transition-all duration-500 ease-out" id="app-card">
        
        <!-- CARD 1: FAKE DISCORD INVITE CARD -->
        <div id="invite-view" class="bg-[#313338] text-white rounded-lg p-6 sm:p-8 discord-glow border border-[#ffffff0a] relative overflow-hidden">
            <!-- Discord Decorative Header Accent -->
            <div class="absolute top-0 left-0 right-0 h-[6px] bg-[#5865F2]"></div>

            <!-- Discord Logo / Header -->
            <div class="flex justify-center mb-6 mt-2">
                <svg class="h-9 text-[#5865F2]" viewBox="0 0 127.14 96.36" fill="currentColor">
                    <path d="M107.7,8.07A105.15,105.15,0,0,0,77.26,0a77.19,77.19,0,0,0,-3.3,6.83A96.67,96.67,0,0,0,53.22,6.83,77.19,77.19,0,0,0,49.88,0,105.15,105.15,0,0,0,19.44,8.07C3.66,31.58,-1.93,54.65,1,77.53A105.73,105.73,0,0,0,32,96.36a77.7,77.7,0,0,0,6.63,-10.85,68.43,68.43,0,0,1,-10.5-5c1-.74,2-1.5,3-2.3a74.37,74.37,0,0,0,72.06,0c1,.8,2,1.56,3,2.3a68.17,68.17,0,0,1,-10.5,5,78.91,78.91,0,0,0,6.63,10.85,105.73,105.73,0,0,0,31-18.83C129.87,48.12,123.3,25.39,107.7,8.07ZM42.45,65.69C36.18,65.69,31,60,31,53S36.18,40.36,42.45,40.36,53.83,46,53.83,53,48.72,65.69,42.45,65.69Zm42.24,0C78.41,65.69,73.24,60,73.24,53S78.41,40.36,84.69,40.36,96.07,46,96.07,53,91,65.69,84.69,65.69Z"/>
                </svg>
            </div>

            <!-- Server Information (Enticing Clickbait) -->
            <div class="text-center mb-6">
                <p class="text-xs font-bold text-[#b5bac1] uppercase tracking-wider mb-2">BẠN ĐƯỢC MỜI THAM GIA MÁY CHỦ</p>
                
                <!-- Avatar Server (Fake) -->
                <div class="relative w-20 h-20 mx-auto my-4">
                    <div class="w-full h-full rounded-2xl bg-gradient-to-tr from-[#5865f2] to-[#eb459e] flex items-center justify-center text-3xl font-extrabold shadow-inner relative group-hover:scale-105 transition-transform duration-300">
                        🎁
                        <!-- Online Status Indicator -->
                        <div class="absolute -bottom-1 -right-1 w-5 h-5 bg-[#23a55a] rounded-full border-4 border-[#313338]"></div>
                    </div>
                </div>

                <h1 class="text-xl font-bold text-white mb-1 tracking-tight">Cộng Đồng Acc Premium & Nitro Free 2026</h1>
                <p class="text-sm text-[#949ba4] flex items-center justify-center gap-1.5 mt-1">
                    <span class="inline-block w-2.5 h-2.5 rounded-full bg-[#23a55a]"></span>
                    <strong class="text-[#23a55a] font-semibold">12,492</strong> Trực tuyến
                    <span class="mx-1">•</span>
                    <strong class="text-gray-300 font-semibold">89,105</strong> Thành viên
                </p>
            </div>

            <!-- Fake Description Box -->
            <div class="bg-[#2b2d31] rounded-md p-3.5 mb-6 text-sm text-[#dbdee1] border border-[#ffffff05] text-left">
                <div class="font-semibold text-white mb-1">🎁 Quà tặng độc quyền hôm nay:</div>
                <ul class="space-y-1 text-xs text-[#b5bac1]">
                    <li>• Nhận ngay Discord Nitro 1 Tháng miễn phí.</li>
                    <li>• Share tài khoản Netflix, Spotify Premium số lượng lớn.</li>
                    <li>• Đã phát hơn 4,200 phần quà thành công!</li>
                </ul>
            </div>

            <!-- Button CTA -->
            <button id="btn-accept" class="w-full bg-[#5865F2] hover:bg-[#4752c4] active:bg-[#3c45a5] text-white font-medium py-3 px-4 rounded transition-colors duration-200 text-sm tracking-wide focus:outline-none focus:ring-2 focus:ring-[#5865F2] focus:ring-offset-2 focus:ring-offset-[#313338]">
                Chấp Nhận Lời Mời
            </button>

            <div class="mt-4 text-center">
                <span class="text-xs text-[#949ba4]">Sự kiện giới hạn thời gian. Không yêu cầu đăng nhập.</span>
            </div>
        </div>


        <!-- CARD 2: FAKE CONNECTION / LOADING SCREEN (Hidden initially) -->
        <div id="loading-view" class="hidden bg-[#313338] text-white rounded-lg p-8 text-center discord-glow border border-[#ffffff0a]">
            <!-- Discord custom loading wheel -->
            <div class="flex justify-center mb-6">
                <div class="relative w-16 h-16">
                    <!-- Spinning Outer -->
                    <div class="absolute inset-0 border-4 border-[#5865f2]/20 rounded-full"></div>
                    <div class="absolute inset-0 border-4 border-t-[#5865f2] rounded-full animate-spin"></div>
                    <!-- Icon Centered -->
                    <div class="absolute inset-0 flex items-center justify-center">
                        <span class="text-xl">⚡</span>
                    </div>
                </div>
            </div>
            
            <h2 class="text-lg font-bold text-white mb-2">Đang kết nối tới máy chủ...</h2>
            <p id="loading-step" class="text-sm text-[#b5bac1] italic">Đang định tuyến an toàn...</p>
            
            <div class="w-full bg-[#2b2d31] rounded-full h-1.5 mt-6 overflow-hidden">
                <div id="progress-bar" class="bg-[#5865f2] h-1.5 w-0 rounded-full transition-all duration-300 ease-out"></div>
            </div>
        </div>


        <!-- CARD 3: THE EPIC TROLL REVEAL SCREEN (Hidden initially) -->
        <div id="troll-view" class="hidden bg-[#1e1f22] text-white rounded-lg p-6 sm:p-8 border-2 border-red-500 shadow-[0_0_50px_rgba(239,68,68,0.3)] relative overflow-hidden text-center">
            
            <!-- Red Warning Accent -->
            <div class="absolute top-0 left-0 right-0 h-[6px] bg-red-500"></div>
            
            <!-- Funny Meme Header Badge -->
            <span class="bg-red-500/10 text-red-500 border border-red-500/30 text-[10px] font-bold uppercase tracking-widest px-3 py-1 rounded-full inline-block mb-4">
                ⚠️ THÔNG BÁO QUAN TRỌNG ⚠️
            </span>

            <!-- Main Troll Quote -->
            <div class="my-4">
                <h1 class="text-4xl sm:text-5xl font-extrabold text-red-500 tracking-wider uppercase mb-2 glitch-text select-none">
                    CÓ CÁI LỒN!
                </h1>
                <p class="text-xl text-yellow-400 font-bold tracking-wide italic mb-4">
                    Nghĩ sao mà có quà ngon ăn dễ thế ba? 😂
                </p>
            </div>

            <!-- Funny Meme Box -->
            <div class="bg-black/40 rounded-lg p-4 border border-red-500/20 text-[#dbdee1] mb-6 text-sm text-center relative">
                <div class="text-3xl mb-2">🤡🤡🤡</div>
                <p class="text-gray-300 font-medium">Bạn vừa nhận được 1 vé tham gia khóa học:</p>
                <p class="text-yellow-400 font-bold text-base mt-1">"Bớt Ngây Thơ & Cai Nghiện Quà Miễn Phí"</p>
                <p class="text-xs text-gray-500 mt-2">Đã lừa thành công thêm một người nữa rồi!</p>
            </div>

            <!-- Buttons Interaction Section -->
            <div class="space-y-3">
                <button id="btn-copy-link" class="w-full pulse-red bg-red-600 hover:bg-red-700 active:bg-red-800 text-white font-bold py-3 px-4 rounded transition-all duration-200 text-sm uppercase tracking-wider flex items-center justify-center gap-2">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M8.684 10.742l4.992-2.854m0 0a3 3 0 10-3.417-2.19l-4.992 2.854m4.992 2.854a3 3 0 11-3.413 2.19l-4.992-2.853m0 0.002a3 3 0 103.417 2.19L8.684 10.74"></path>
                    </svg>
                    Copy Link Troll Đứa Khác!
                </button>

                <button id="btn-reset" class="w-full bg-zinc-800 hover:bg-zinc-700 text-zinc-300 font-medium py-2.5 px-4 rounded transition-colors duration-200 text-xs">
                    Quay lại giao diện dụ dỗ
                </button>
            </div>

            <!-- Success Alert Custom Banner for Link Copying -->
            <div id="toast-message" class="opacity-0 pointer-events-none transition-all duration-300 absolute bottom-4 left-1/2 -translate-x-1/2 bg-green-500 text-white text-xs font-bold py-2 px-4 rounded-full shadow-lg flex items-center gap-1.5">
                <span>✓</span> Đã copy link thành công! Đi gửi thôi nào!
            </div>
        </div>

    </div>

    <!-- Hidden audio element for a subtle click impact or error effect -->
    <audio id="sound-error" src="https://assets.mixkit.co/active_storage/sfx/2869/2869-84.wav" preload="auto"></audio>
    <audio id="sound-troll" src="https://assets.mixkit.co/active_storage/sfx/951/951-84.wav" preload="auto"></audio>

    <script>
        const btnAccept = document.getElementById('btn-accept');
        const btnCopyLink = document.getElementById('btn-copy-link');
        const btnReset = document.getElementById('btn-reset');
        
        const inviteView = document.getElementById('invite-view');
        const loadingView = document.getElementById('loading-view');
        const trollView = document.getElementById('troll-view');
        
        const appCard = document.getElementById('app-card');
        const loadingStep = document.getElementById('loading-step');
        const progressBar = document.getElementById('progress-bar');
        const toastMessage = document.getElementById('toast-message');
        
        const soundError = document.getElementById('sound-error');
        const soundTroll = document.getElementById('sound-troll');

        // Loading steps for realism
        const steps = [
            { text: "Đang yêu cầu kết nối...", progress: 20 },
            { text: "Đang xác minh mã lời mời...", progress: 45 },
            { text: "Đang bỏ qua bảo mật tường lửa...", progress: 70 },
            { text: "Đang khởi tạo gói quà tặng Nitro...", progress: 95 },
            { text: "Hoàn tất! Đang chuyển hướng...", progress: 100 }
        ];

        // Trigger Accept Invite Event
        btnAccept.addEventListener('click', () => {
            // Play initial click sound safely
            try { soundError.play(); } catch(e){}

            // Switch to loading view
            inviteView.classList.add('hidden');
            loadingView.classList.remove('hidden');

            let currentStepIdx = 0;
            
            const runSteps = () => {
                if (currentStepIdx < steps.length) {
                    const step = steps[currentStepIdx];
                    loadingStep.textContent = step.text;
                    progressBar.style.width = `${step.progress}%`;
                    
                    currentStepIdx++;
                    // Randomized timing for believable progression
                    const nextDelay = 500 + Math.random() * 600;
                    setTimeout(runSteps, nextDelay);
                } else {
                    // Transition to the Troll view!
                    revealTroll();
                }
            };

            setTimeout(runSteps, 300);
        });

        // The Ultimate Reveal
        function revealTroll() {
            loadingView.classList.add('hidden');
            trollView.classList.remove('hidden');
            
            // Add custom shaking effect on active card
            appCard.classList.add('shake-element');
            
            // Sound play
            try {
                soundTroll.volume = 0.8;
                soundTroll.play();
            } catch(e){}

            setTimeout(() => {
                appCard.classList.remove('shake-element');
            }, 500);
        }

        // Action Copy Link to share with friends
        btnCopyLink.addEventListener('click', () => {
            // Standard fallback using document.execCommand('copy') as specified by rules
            const currentUrl = window.location.href;
            const dummyInput = document.createElement('input');
            document.body.appendChild(dummyInput);
            dummyInput.value = currentUrl;
            dummyInput.select();
            
            try {
                document.execCommand('copy');
                // Show dynamic toast success
                toastMessage.classList.remove('opacity-0', 'pointer-events-none');
                setTimeout(() => {
                    toastMessage.classList.add('opacity-0', 'pointer-events-none');
                }, 2500);
            } catch (err) {
                console.error('Không thể copy link: ', err);
            } finally {
                document.body.removeChild(dummyInput);
            }
        });

        // Reset App to original invite view
        btnReset.addEventListener('click', () => {
            trollView.classList.add('hidden');
            inviteView.classList.remove('hidden');
            progressBar.style.width = '0%';
        });
    </script>
</body>
</html>
