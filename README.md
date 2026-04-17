# market-regulatory-platform[index.html](https://github.com/user-attachments/files/26815927/index.html)

<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>为何执法 为谁执法 - 大学习大讨论大提升活动交互平台</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'regulatory-blue': '#0056b3',
                        'party-red': '#d32f2f',
                        'light-gray': '#f5f7fa',
                    },
                    fontFamily: {
                        sans: ['Source Han Sans CN', 'Microsoft YaHei', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto {
                content-visibility: auto;
            }
            .fade-in {
                animation: fadeInUp 0.6s ease-out forwards;
                opacity: 0;
            }
            .rotate-slow {
                animation: rotateSlow 10s linear infinite;
            }
            .paused {
                animation-play-state: paused;
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes rotateSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.12);
        }
        .card-hover:hover .icon-scale {
            transform: scale(1.05);
        }
    </style>
</head>
<body class="bg-light-gray min-h-screen">
    <!-- 首页 -->
    <div id="homePage" class="min-h-screen flex flex-col">
        <!-- 顶部标题栏 -->
        <header class="bg-gradient-to-r from-regulatory-blue to-[#004494] h-32 flex items-center justify-center relative overflow-hidden">
            <!-- 背景纹理 -->
            <div class="absolute inset-0 opacity-10" style="background-image: linear-gradient(rgba(255,255,255,0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.1) 1px, transparent 1px); background-size: 20px 20px;"></div>
            
            <!-- 标题 -->
            <div class="text-center z-10 fade-in">
                <h1 class="text-white text-3xl md:text-4xl font-bold">为何执法 为谁执法</h1>
                <p class="text-gray-200 text-base md:text-lg mt-2">市场监管初心使命交互平台</p>
            </div>
        </header>

        <!-- 三卡片功能区 -->
        <main class="flex-grow flex items-center justify-center p-6 md:p-10">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-6xl w-full">
                <!-- 模块一：总局专题页 -->
                <div class="card-hover bg-white rounded-xl shadow-lg p-8 cursor-pointer fade-in" style="animation-delay: 0.2s" onclick="openNewTab('https://www.samr.gov.cn/zt/ndzt/2026n/slhjxzqzjgxxjy/index.html')">
                    <div class="flex flex-col items-center text-center">
                        <div class="icon-scale transition-transform duration-300 mb-6">
                            <i class="fa fa-book text-regulatory-blue text-6xl"></i>
                            <i class="fa fa-star text-party-red text-2xl absolute -mt-8 ml-8"></i>
                        </div>
                        <h3 class="text-regulatory-blue text-xl font-bold mb-3">总局网站树立和践行正确政绩观专题页</h3>
                        <p class="text-gray-500 text-sm mb-4">学习重要论述，践行监管为民</p>
                        <p class="text-regulatory-blue text-xs self-end">点击跳转 <i class="fa fa-arrow-right"></i></p>
                    </div>
                </div>

                <!-- 模块二：清风铁纪播放器 -->
                <div class="card-hover bg-white rounded-xl shadow-lg p-8 cursor-pointer fade-in" style="animation-delay: 0.4s" onclick="showPlayer()">
                    <div class="flex flex-col items-center text-center">
                        <div class="icon-scale transition-transform duration-300 mb-6 relative">
                            <i class="fa fa-microphone text-party-red text-6xl"></i>
                            <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-20 h-20 flex items-center justify-center">
                                <span class="absolute w-16 h-16 border-2 border-regulatory-blue rounded-full opacity-30 animate-ping"></span>
                                <span class="absolute w-12 h-12 border-2 border-regulatory-blue rounded-full opacity-50"></span>
                            </div>
                        </div>
                        <h3 class="text-regulatory-blue text-xl font-bold mb-3">“清风铁纪”最新新闻动态</h3>
                        <p class="text-gray-500 text-sm mb-4">听新闻，守纪律——自动朗读最新廉政动态</p>
                        <p class="text-regulatory-blue text-xs self-end">进入播放器 <i class="fa fa-arrow-right"></i></p>
                    </div>
                </div>

                <!-- 模块三：初心传声墙 -->
                <div class="card-hover bg-white rounded-xl shadow-lg p-8 cursor-pointer fade-in md:col-span-2 lg:col-span-1" style="animation-delay: 0.6s" onclick="openNewTab('https://work.weixin.qq.com/wework_admin/common/openBotProfile/24853c2c3f74f2dff5ff107ed9fda18e40')">
                    <div class="flex flex-col items-center text-center">
                        <div class="icon-scale transition-transform duration-300 mb-6">
                            <i class="fa fa-microphone text-regulatory-blue text-6xl"></i>
                            <i class="fa fa-heart text-party-red text-2xl absolute -mt-8 ml-8"></i>
                        </div>
                        <h3 class="text-party-red text-xl font-bold mb-3">“为谁执法 为何执法”初心传声墙</h3>
                        <p class="text-gray-500 text-sm mb-4">欢迎与AI“头脑风暴”开展讨论</p>
                        <p class="text-party-red text-xs self-end">进入传声墙 <i class="fa fa-arrow-right"></i></p>
                    </div>
                </div>
            </div>
        </main>

        <!-- 底部版权栏 -->
        <footer class="bg-light-gray h-16 flex items-center justify-center">
            <p class="text-gray-500 text-sm">沧州市市市场监管综合执法局 制作</p>
        </footer>
    </div>

    <!-- 播放器页面 -->
    <div id="playerPage" class="min-h-screen flex flex-col hidden">
        <!-- 顶部标题栏 -->
        <header class="bg-gradient-to-r from-regulatory-blue to-[#004494] h-20 flex items-center px-4 md:px-10 relative overflow-hidden">
            <!-- 背景纹理 -->
            <div class="absolute inset-0 opacity-10" style="background-image: linear-gradient(rgba(255,255,255,0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.1) 1px, transparent 1px); background-size: 20px 20px;"></div>
            
            <!-- 返回按钮 -->
            <button onclick="showHome()" class="z-10 text-white text-xl hover:text-gray-200 transition-colors">
                <i class="fa fa-arrow-left"></i>
                <span class="ml-2 hidden md:inline">返回首页</span>
            </button>
            
            <!-- 标题 -->
            <div class="absolute left-1/2 transform -translate-x-1/2 text-center z-10">
                <h2 class="text-white text-xl md:text-2xl font-bold">“清风铁纪”新闻朗读厅</h2>
            </div>

            <!-- 自动朗读开关 -->
            <div class="ml-auto z-10 flex items-center">
                <span class="text-gray-200 text-sm mr-2">自动朗读</span>
                <label class="relative inline-flex items-center cursor-pointer">
                    <input type="checkbox" id="autoPlaySwitch" class="sr-only peer" checked>
                    <div class="w-11 h-6 bg-gray-400 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-party-red"></div>
                </label>
            </div>
        </header>

        <!-- 播放器主体 -->
        <main class="flex-grow flex flex-col items-center justify-center p-6 md:p-10">
            <!-- 封面图 -->
            <div class="mb-8">
                <div id="coverImage" class="w-48 h-48 md:w-52 md:h-52 rounded-full overflow-hidden shadow-xl paused">
                    <img src="https://aka.doubaocdn.com/s/VPi61wGAuD" alt="清风铁纪" class="w-full h-full object-cover">
                </div>
            </div>

            <!-- 新闻标题 -->
            <div class="w-full max-w-xl text-center mb-8 overflow-hidden">
                <h3 id="newsTitle" class="text-xl md:text-2xl font-bold text-gray-800 whitespace-nowrap">
                    2026年4月17日：随州开展市场监管“清风铁纪”专项行动
                </h3>
            </div>

            <!-- 播放控制栏 -->
            <div class="flex items-center gap-6 mb-6">
                <button id="prevBtn" onclick="prevNews()" class="text-regulatory-blue text-2xl hover:text-regulatory-blue/80 transition-colors">
                    <i class="fa fa-step-backward"></i>
                </button>
                <button id="playBtn" onclick="togglePlay()" class="w-16 h-16 md:w-16 md:h-16 rounded-full bg-party-red text-white text-2xl flex items-center justify-center shadow-lg hover:bg-party-red/90 transition-colors">
                    <i id="playIcon" class="fa fa-pause"></i>
                </button>
                <button id="nextBtn" onclick="nextNews()" class="text-regulatory-blue text-2xl hover:text-regulatory-blue/80 transition-colors">
                    <i class="fa fa-step-forward"></i>
                </button>
            </div>

            <!-- 进度条和时间 -->
            <div class="w-full max-w-xl flex items-center gap-4 mb-8">
                <span id="currentTime" class="text-gray-500 text-xs w-12 text-right">00:00</span>
                <div class="flex-grow h-2 bg-gray-200 rounded-full overflow-hidden">
                    <div id="progressBar" class="h-full bg-regulatory-blue w-0 transition-all duration-300"></div>
                </div>
                <span id="totalTime" class="text-gray-500 text-xs w-12">00:00</span>
            </div>

            <!-- 音量控制 -->
            <div class="flex items-center gap-2 mb-10">
                <i class="fa fa-volume-up text-regulatory-blue"></i>
                <input type="range" id="volumeSlider" min="0" max="1" step="0.1" value="1" class="w-32 accent-regulatory-blue">
            </div>

            <!-- 新闻列表 -->
            <div class="w-full max-w-2xl">
                <h4 class="text-regulatory-blue text-lg font-bold mb-2">往期新闻</h4>
                <p class="text-gray-500 text-xs mb-3">💡 新闻每12小时自动更新一次，当前为最新内容</p>
                <div id="newsList" class="space-y-3 max-h-64 overflow-y-auto">
                    <!-- 新闻列表会通过JS动态生成 -->
                </div>
            </div>
        </main>
    </div>

    <script>
        // 工具函数：检测是否为移动端
        function isMobile() {
            return /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
        }

        // 工具函数：显示提示Toast
        function showToast(message) {
            const toast = document.createElement('div');
            toast.className = 'fixed top-20 left-1/2 transform -translate-x-1/2 bg-gray-800 text-white px-4 py-2 rounded-lg text-sm z-50 opacity-0 transition-opacity duration-300';
            toast.textContent = message;
            document.body.appendChild(toast);
            setTimeout(() => {
                toast.classList.remove('opacity-0');
                toast.classList.add('opacity-90');
            }, 10);
            setTimeout(() => {
                toast.classList.remove('opacity-90');
                toast.classList.add('opacity-0');
                setTimeout(() => {
                    document.body.removeChild(toast);
                }, 300);
            }, 3000);
        }

        // 新闻数据，支持自动更新
        let newsList = [];

        // 语音合成
        const synth = window.speechSynthesis;
        let currentUtterance = null;
        let currentIndex = 0;
        let isPlaying = false;
        let progressInterval = null;
        let utteranceDuration = 0;
        let utteranceStartTime = 0;

        // 初始化
        document.addEventListener('DOMContentLoaded', async function() {
            // 默认备用新闻数据，防止网络加载失败
            newsList = [
                {
                    date: "2026-04-17",
                    title: "随州开展市场监管“清风铁纪”专项行动",
                    content: "随州日报讯（通讯员王高伟）近日，市市场监督管理局全面启动全市市场监管系统执法队伍清风铁纪教育整顿专项行动。此次专项行动聚焦执法队伍纪律作风突出问题，切实提升执法公信力和群众满意度，锻造忠诚干净担当的市场监管执法队伍。此次清风铁纪教育整顿专项行动聚焦理论武装、自查自纠、执纪问责、能力提升、机制建设五大重点，打出一套学、查、改、治、建组合拳。"
                },
                {
                    date: "2026-04-16",
                    title: "省市场监管局召开行风建设三年攻坚总结暨执法队伍“清风铁纪”教育整顿专项行动动员部署会",
                    content: "会议强调，今年是行风建设三年攻坚的收官之年。会议要求，全省市场监管系统要高度重视此次教育整顿专项行动，对照省局《“清风铁纪”教育整顿专项行动方案》要求，抓好学习讨论、开展自查自纠、查处突出问题、提高执法能力、狠抓责任落实，展示市场监管“执法为民”良好形象。要以此次教育整顿为契机，推动作风纪律进一步优化、执法效能进一步提高，为谱写中原大地推进中国式现代化新篇章作出积极贡献。"
                },
                {
                    date: "2026-04-16",
                    title: "高新区市场监管分局启动“清风铁纪”教育整顿专项行动",
                    content: "此次行动聚焦执法队伍思想、作风、纪律、能力、监督五大维度，重点纠治五类突出问题：违反执法管理制度、破坏执法形象、不作为慢作为、侵害群众和企业合法权益、破坏法治精神，实施“铁纪铸魂、铁拳纠风、铁规束行、铁肩砺能、铁面监督”五大工程，靶向纠治顽瘴痼疾。该局将深入开展案源起底、案卷评查、案件回访，全面排查执法过程中的风险隐患。"
                },
                {
                    date: "2026-04-13",
                    title: "市场监管总局赴四川实地暗访并开展“清风铁纪”教育整顿现场督导",
                    content: "4月9日至10日，市场监管总局行风办采取“四不两直”方式，对四川省成都市郫都区食品生产企业开展突击暗访检查，并到郫都区市场监管局开展执法队伍“清风铁纪”教育整顿问题查摆督导。其间，总局行风办先后召开部分省(市)市场监管执法队伍“清风铁纪”教育整顿推进工作座谈会、食品安全监管能力提升专题座谈会，督促市、区县、基层所三级市场监管部门层层压实责任，确保教育整顿取得实效。"
                },
                {
                    date: "2026-04-10",
                    title: "深圳市市场监督管理局召开2026年党风廉政建设工作会议暨执法队伍“清风铁纪”教育整顿专项行动动员部署会",
                    content: "4月9日，深圳市市场监督管理局召开2026年党风廉政建设工作会议暨执法队伍“清风铁纪”教育整顿专项行动动员部署会，深入学习贯彻习近平总书记在二十届中央纪委五次全会上的重要讲话精神，贯彻落实二十届中央纪委五次全会、国务院第四次廉政工作会议精神，要深入推进党风廉政建设，以清风铁纪教育整顿为抓手，打造忠诚干净担当的市场监管执法铁军。"
                },
                {
                    date: "2026-04-07",
                    title: "市场监管总局召开“清风铁纪”教育整顿推进工作座谈会",
                    content: "4月1日，市场监管总局执法队伍“清风铁纪”教育整顿专项行动推进工作座谈会在山东省临沂市举办。会议指出，开展执法队伍“清风铁纪”教育整顿专项行动，旨在提升监管执法质效，推动从被动监管转为主动监管，切实提升市场监管执法队伍形象。会议强调，要通过开展“为何执法、为谁执法”大学习大讨论大提升活动，持续深化思想认识，着力破解监管执法的动力不足问题。"
                },
                {
                    date: "2026-03-19",
                    title: "市场监管总局召开行风建设三年攻坚总结暨执法队伍“清风铁纪”教育整顿专项行动动员部署会",
                    content: "会议强调，在行风建设三年攻坚的基础上，进一步以执法队伍为重点开展“清风铁纪”教育整顿专项行动，是树立和践行正确政绩观学习教育的重要抓手，是推动“十五五”开好局起好步的重要保障，是维护市场监管行政执法权威的现实需要，是树立市场监管系统良好形象的必然要求。会议要求，全系统要高度重视此次教育整顿专项行动，大力纠治五类问题，重点提升执法队伍纪律作风。"
                }
            ];

            // 缓存配置：12小时更新一次
            const cacheKey = 'qingfeng_news_cache';
            const cacheTimeKey = 'qingfeng_news_cache_time';
            const twelveHours = 12 * 60 * 60 * 1000; // 12小时的毫秒数
            const now = Date.now();

            try {
                // 先检查本地缓存
                const cachedNews = localStorage.getItem(cacheKey);
                const cachedTime = localStorage.getItem(cacheTimeKey);
                if (cachedNews && cachedTime && (now - parseInt(cachedTime)) < twelveHours) {
                    // 缓存未过期，使用缓存数据
                    newsList = JSON.parse(cachedNews);
                    // 直接初始化页面
                    renderNewsList();
                    loadNews(0);
                    document.getElementById('volumeSlider').addEventListener('input', function(e) {
                        if (currentUtterance) {
                            currentUtterance.volume = e.target.value;
                        }
                    });
                    return;
                }

                // 缓存过期了，拉取最新的新闻
                const proxyUrl = 'https://api.allorigins.win/raw?url=';
                const searchQuery = encodeURIComponent('市场监管 清风铁纪 最新新闻');
                const searchUrl = `https://cn.bing.com/search?q=${searchQuery}&count=10&offset=0&mkt=zh-CN`;
                
                // 通过跨域代理获取搜索结果
                const response = await fetch(proxyUrl + searchUrl);
                const html = await response.text();
                
                // 解析搜索结果HTML
                const parser = new DOMParser();
                const doc = parser.parseFromString(html, 'text/html');
                const items = doc.querySelectorAll('.b_algo');
                
                const latestNews = [];
                items.forEach(item => {
                    const titleEl = item.querySelector('h2');
                    const descEl = item.querySelector('.b_caption p');
                    if (!titleEl || !descEl) return;
                    
                    const title = titleEl.textContent.trim();
                    const content = descEl.textContent.trim();
                    
                    // 提取新闻日期
                    const dateMatch = content.match(/(\d{4})-(\d{2})-(\d{2})/) || title.match(/(\d{4})-(\d{2})-(\d{2})/);
                    let date = new Date().toISOString().split('T')[0];
                    if (dateMatch) {
                        date = `${dateMatch[1]}-${dateMatch[2]}-${dateMatch[3]}`;
                    }
                    
                    // 过滤相关新闻
                    if ((title.includes('清风铁纪') || content.includes('清风铁纪')) && title.includes('市场监管')) {
                        latestNews.push({
                            date: date,
                            title: title,
                            content: content
                        });
                    }
                });
                
                // 如果获取到了最新新闻，替换默认数据
                if (latestNews.length > 0) {
                    // 按日期倒序排序，最新的在前
                    latestNews.sort((a, b) => new Date(b.date) - new Date(a.date));
                    newsList = latestNews;
                    // 保存到本地缓存，更新缓存时间
                    localStorage.setItem(cacheKey, JSON.stringify(newsList));
                    localStorage.setItem(cacheTimeKey, now.toString());
                }
            } catch (error) {
                console.log('自动更新新闻失败，将使用默认数据：', error);
            }

            // 初始化页面
            renderNewsList();
            loadNews(0);
            // 音量控制
            document.getElementById('volumeSlider').addEventListener('input', function(e) {
                if (currentUtterance) {
                    currentUtterance.volume = e.target.value;
                }
            });
        });

        // 渲染新闻列表
        function renderNewsList() {
            const listContainer = document.getElementById('newsList');
            listContainer.innerHTML = '';
            newsList.forEach((news, index) => {
                const item = document.createElement('div');
                item.className = `p-4 rounded-lg cursor-pointer transition-colors ${index === currentIndex ? 'bg-blue-50 text-regulatory-blue font-bold' : 'bg-white hover:bg-gray-50'}`;
                item.innerHTML = `
                    <span class="text-gray-400">${news.date}</span> | ${news.title}
                `;
                item.onclick = () => loadNews(index);
                listContainer.appendChild(item);
            });
        }

        // 加载新闻
        function loadNews(index) {
            currentIndex = index;
            const news = newsList[index];
            document.getElementById('newsTitle').textContent = `${news.date}：${news.title}`;
            // 停止当前播放
            stopSpeaking();
            // 更新列表高亮
            renderNewsList();
            // 如果自动朗读开启，自动播放
            if (document.getElementById('autoPlaySwitch').checked) {
                setTimeout(() => playNews(), 300);
            }
        }

        // 播放新闻
        function playNews() {
            const news = newsList[currentIndex];
            // 停止之前的
            stopSpeaking();
            // 创建语音
            currentUtterance = new SpeechSynthesisUtterance(news.content);
            currentUtterance.lang = 'zh-CN';
            currentUtterance.volume = document.getElementById('volumeSlider').value;
            currentUtterance.rate = 1;
            currentUtterance.pitch = 1;

            // 估算时长：中文大概每分钟250字
            utteranceDuration = (news.content.length / 250) * 60 * 1000;
            utteranceStartTime = Date.now();

            // 事件
            currentUtterance.onend = function() {
                isPlaying = false;
                updatePlayButton();
                clearInterval(progressInterval);
                // 自动播放下一条
                if (document.getElementById('autoPlaySwitch').checked && currentIndex < newsList.length - 1) {
                    setTimeout(() => {
                        nextNews();
                    }, 1000);
                }
            };

            currentUtterance.onerror = function() {
                isPlaying = false;
                updatePlayButton();
                clearInterval(progressInterval);
            };

            // 开始播放
            synth.speak(currentUtterance);
            isPlaying = true;
            updatePlayButton();
            // 启动进度条
            startProgressUpdate();
        }

        // 停止播放
        function stopSpeaking() {
            if (synth.speaking) {
                synth.cancel();
            }
            isPlaying = false;
            clearInterval(progressInterval);
            updatePlayButton();
        }

        // 切换播放暂停
        function togglePlay() {
            if (isPlaying) {
                synth.pause();
                isPlaying = false;
                document.getElementById('coverImage').classList.add('paused');
            } else {
                if (synth.paused) {
                    synth.resume();
                } else {
                    playNews();
                }
                isPlaying = true;
                document.getElementById('coverImage').classList.remove('paused');
            }
            updatePlayButton();
        }

        // 更新播放按钮
        function updatePlayButton() {
            const icon = document.getElementById('playIcon');
            const cover = document.getElementById('coverImage');
            if (isPlaying) {
                icon.className = 'fa fa-pause';
                cover.classList.remove('paused');
            } else {
                icon.className = 'fa fa-play';
                cover.classList.add('paused');
            }
        }

        // 上一条
        function prevNews() {
            if (currentIndex > 0) {
                loadNews(currentIndex - 1);
            }
        }

        // 下一条
        function nextNews() {
            if (currentIndex < newsList.length - 1) {
                loadNews(currentIndex + 1);
            }
        }

        // 进度条更新
        function startProgressUpdate() {
            clearInterval(progressInterval);
            progressInterval = setInterval(() => {
                if (isPlaying && utteranceDuration > 0) {
                    const elapsed = Date.now() - utteranceStartTime;
                    const progress = Math.min(elapsed / utteranceDuration, 1);
                    document.getElementById('progressBar').style.width = `${progress * 100}%`;
                    // 更新时间
                    const current = formatTime(elapsed / 1000);
                    const total = formatTime(utteranceDuration / 1000);
                    document.getElementById('currentTime').textContent = current;
                    document.getElementById('totalTime').textContent = total;
                }
            }, 100);
        }

        // 格式化时间
        function formatTime(seconds) {
            const m = Math.floor(seconds / 60);
            const s = Math.floor(seconds % 60);
            return `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
        }

        // 页面切换
        function showPlayer() {
            document.getElementById('homePage').classList.add('hidden');
            document.getElementById('playerPage').classList.remove('hidden');
            // 自动播放
            if (document.getElementById('autoPlaySwitch').checked) {
                playNews();
            }
        }

        function showHome() {
            stopSpeaking();
            document.getElementById('playerPage').classList.add('hidden');
            document.getElementById('homePage').classList.remove('hidden');
        }

        // 新标签页打开
        function openNewTab(url) {
            // 加载动画
            const loading = document.createElement('div');
            loading.className = 'fixed inset-0 bg-black/30 flex items-center justify-center z-50';
            loading.innerHTML = '<div class="w-10 h-10 border-4 border-white border-t-regulatory-blue rounded-full animate-spin"></div>';
            document.body.appendChild(loading);
            setTimeout(() => {
                window.open(url, '_blank');
                document.body.removeChild(loading);
            }, 200);
        }
    </script>
</body>
</html>
