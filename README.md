# SunnyLand
Xây dựng Website dịch vụ khu vui chơi trẻ em
<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HappyKids Zone — Khu Vui Chơi & Giải Trí Trẻ Em</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Quicksand -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome 6.5.1 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Quicksand', 'sans-serif'],
                    },
                    colors: {
                        sunny: {
                            yellow: '#FFC800',
                            lightYellow: '#FFF1A8',
                            coral: '#F4367C',
                            lightCoral: '#FFD9E8',
                            blue: '#2563EB',
                            lightBlue: '#D6E8FF',
                            green: '#16A34A',
                            lightGreen: '#D2F7DC',
                            purple: '#8B3FE8',
                            lightPurple: '#EBDCFF'
                        }
                    },
                    boxShadow: {
                        'playful': '0 10px 25px -5px rgba(255, 107, 107, 0.25), 0 8px 10px -6px rgba(255, 107, 107, 0.1)',
                        'card': '0 12px 30px -10px rgba(77, 150, 255, 0.15)',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Quicksand', sans-serif;
            background-color: #FFFDF7;
            color: #1E293B;
            overflow-x: hidden;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(3deg); }
        }
        @keyframes float-slow {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(-3deg); }
        }
        .animate-float { animation: float 4s ease-in-out infinite; }
        .animate-float-slow { animation: float-slow 6s ease-in-out infinite; }

        .btn-bounce {
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease;
        }
        .btn-bounce:hover { transform: translateY(-2px) scale(1.02); }
        .btn-bounce:active { transform: translateY(1px) scale(0.98); }

        .modal-hidden { opacity: 0; pointer-events: none; }
        .modal-hidden .modal-box { transform: scale(0.92) translateY(16px); }
        .modal-box { transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1); }

        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        .toast-enter { animation: slideIn 0.3s cubic-bezier(0.34, 1.56, 0.64, 1) forwards; }

        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #F1F5F9; }
        ::-webkit-scrollbar-thumb { background: #CBD5E1; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #94A3B8; }

        @media print {
            body * { visibility: hidden; }
            #print-receipt-area, #print-receipt-area * { visibility: visible; }
            #print-receipt-area { position: fixed; left: 0; top: 0; width: 100%; background: white; padding: 20px; }
            .no-print { display: none !important; }
        }
    </style>
<style>
#public-view>header{border-bottom:5px solid;border-image:linear-gradient(90deg,#F4367C,#FF8A00,#FFC800,#16A34A,#2563EB,#8B3FE8) 1}
#home{background:linear-gradient(135deg,#1D4ED8,#7C3AED 55%,#DB2777)}
#home h1,#home p{color:#fff}
#home h1 span{background:none;color:#FFE45C}
#home button,#public-view>header button[onclick="openBookingModal()"]{background:#FFD000;color:#3B0764;box-shadow:0 8px 20px rgba(255,208,0,.45)}
#play-zones{background:#EEFBF1}
#pricing{background:linear-gradient(160deg,#4C1D95,#1E3A8A)}
#pricing .max-w-3xl h2,#pricing .max-w-3xl p{color:#fff}
#birthday{background:#FFEAF2}
#services{background:#FFF6C7}
#services .group{border-top:8px solid #F4367C}
#services .group:nth-child(2){border-top-color:#2563EB}
#services .group:nth-child(3){border-top-color:#16A34A}
#services .group:nth-child(4){border-top-color:#F59E0B}
#services .group:nth-child(5){border-top-color:#8B3FE8}
#services .group:nth-child(6){border-top-color:#0D9488}
#safety{background:linear-gradient(135deg,#C9F2FF,#D2F7DC)}
#contact{background:linear-gradient(135deg,#2E1A73,#5B21B6 60%,#9D174D)}
#contact p,#contact>div:last-child{color:#EDE9FE}
#admin-sidebar{background:linear-gradient(180deg,#1E1B69,#4C1D95)}
#admin-view{background:#F3F1FF}
</style>
<style>
#public-view>header{border-bottom:5px solid;border-image:linear-gradient(90deg,#F4367C,#FF8A00,#FFC800,#16A34A,#2563EB,#8B3FE8) 1}
#home{background:linear-gradient(135deg,#1D4ED8,#7C3AED 55%,#DB2777)}
#home h1,#home p{color:#fff}
#home h1 span{background:none;color:#FFE45C}
#home button,#public-view>header button[onclick="openBookingModal()"]{background:#FFD000;color:#3B0764;box-shadow:0 8px 20px rgba(255,208,0,.45)}
#play-zones{background:#EEFBF1}
#pricing{background:linear-gradient(160deg,#4C1D95,#1E3A8A)}
#pricing .max-w-3xl h2,#pricing .max-w-3xl p{color:#fff}
#birthday{background:#FFEAF2}
#services{background:#FFF6C7}
#services .group{border-top:8px solid #F4367C}
#services .group:nth-child(2){border-top-color:#2563EB}
#services .group:nth-child(3){border-top-color:#16A34A}
#services .group:nth-child(4){border-top-color:#F59E0B}
#services .group:nth-child(5){border-top-color:#8B3FE8}
#services .group:nth-child(6){border-top-color:#0D9488}
#safety{background:linear-gradient(135deg,#C9F2FF,#D2F7DC)}
#contact{background:linear-gradient(135deg,#d1d0d4,#5B21B6 60%,#9D174D)}
#contact p,#contact>div:last-child{color:#EDE9FE}
#admin-sidebar{background:linear-gradient(180deg,#666579,#8673a1)}
#admin-view{background:#F3F1FF}
</style>
</head>
<body class="antialiased selection:bg-sunny-yellow selection:text-gray-900">

    <!-- TOAST NOTIFICATION CONTAINER -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-[100] flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================== -->
    <!-- VIEW 1: TRANG CHỦ KHÁCH HÀNG (PUBLIC LANDING PAGE)         -->
    <!-- ========================================================== -->
    <div id="public-view" class="min-h-screen">
        <!-- Header / Navbar -->
        <header class="fixed top-0 left-0 right-0 z-40 bg-white/90 backdrop-blur-md shadow-sm">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-20">
                    <a href="#home" class="flex items-center gap-3 group">
                        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-sunny-yellow to-sunny-coral flex items-center justify-center text-white shadow-md transform group-hover:rotate-12 transition-transform">
                            <i class="fa-solid fa-sun text-xl"></i>
                        </div>
                        <div class="flex flex-col">
                            <span class="text-2xl font-bold tracking-tight text-sunny-blue leading-none">
                                Sunny<span class="text-sunny-coral">Land</span>
                            </span>
                            <span class="text-[10px] font-bold tracking-widest text-sunny-green uppercase mt-0.5">Kids Playground</span>
                        </div>
                    </a>

                    <nav class="hidden lg:flex items-center space-x-6">
                        <a href="#home" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Trang chủ</a>
                        <a href="#play-zones" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Khu trò chơi</a>
                        <a href="#pricing" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Bảng giá</a>
                        <a href="#birthday" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Sinh nhật</a>
                        <a href="#services" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Dịch vụ</a>
                        <a href="#safety" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">An toàn</a>
                        <a href="#contact" class="font-bold text-gray-700 hover:text-sunny-coral transition-colors text-sm">Liên hệ</a>
                    </nav>

                    <div class="flex items-center gap-2.5">
                        <button onclick="switchToAdmin()" class="btn-bounce hidden sm:inline-flex items-center gap-2 bg-sunny-lightBlue text-sunny-blue hover:bg-sunny-blue hover:text-white font-bold px-4 py-2.5 rounded-full text-sm transition-colors cursor-pointer">
                            <i class="fa-solid fa-user-shield"></i>
                            <span>Quản trị Admin</span>
                        </button>
                        <button onclick="openBookingModal()" class="btn-bounce inline-flex items-center gap-2 bg-gradient-to-r from-sunny-coral to-pink-500 text-white font-bold px-5 py-2.5 rounded-full shadow-playful cursor-pointer text-sm sm:text-base">
                            <i class="fa-solid fa-ticket"></i>
                            <span>Đặt vé</span>
                        </button>
                        <button id="mobile-menu-btn" class="lg:hidden p-2.5 rounded-xl bg-sunny-lightBlue text-sunny-blue" aria-label="Menu">
                            <i class="fa-solid fa-bars text-xl"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Mobile Drawer -->
            <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-gray-100 shadow-lg absolute w-full left-0">
                <div class="px-4 py-4 space-y-2 flex flex-col">
                    <a href="#home" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-sunny-lightYellow">Trang chủ</a>
                    <a href="#play-zones" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-sunny-lightBlue">Khu trò chơi</a>
                    <a href="#pricing" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-sunny-lightGreen">Bảng giá</a>
                    <a href="#birthday" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-sunny-lightCoral">Tiệc sinh nhật</a>
                    <a href="#services" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-amber-100">Dịch vụ bổ sung</a>
                    <a href="#safety" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-sunny-lightPurple">An toàn & Vệ sinh</a>
                    <a href="#contact" class="mobile-link px-4 py-2.5 rounded-xl font-bold text-gray-700 hover:bg-gray-100">Liên hệ</a>
                    <button onclick="switchToAdmin(); toggleMobileMenu();" class="mt-2 w-full bg-gray-900 text-white font-bold px-4 py-3 rounded-xl flex items-center justify-center gap-2">
                        <i class="fa-solid fa-user-shield text-sunny-yellow"></i>
                        <span>Vào Trang Quản Trị Admin</span>
                    </button>
                </div>
            </div>
        </header>

        <!-- Hero Section -->
        <section id="home" class="relative pt-28 pb-16 lg:pt-36 lg:pb-24 overflow-hidden bg-gradient-to-b from-sky-100 via-yellow-50 to-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                    <div class="lg:col-span-6 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 bg-white px-4 py-2 rounded-full shadow-sm border border-yellow-200 mb-6">
                            <span class="text-xl">🎈</span>
                            <span class="text-sm font-bold text-amber-600">Thế giới tuổi thơ diệu kỳ!</span>
                        </div>
                        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-gray-800 leading-tight mb-6">
                            Khám phá niềm vui bất tận tại <span class="text-transparent bg-clip-text bg-gradient-to-r from-sunny-coral via-orange-400 to-sunny-blue">SunnyLand Kids</span>
                        </h1>
                        <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto lg:mx-0 font-medium">
                            Không gian vui chơi trong nhà chuẩn quốc tế, nơi bé thỏa sức vận động, phát triển trí sáng tạo và lưu giữ những khoảnh khắc tuổi thơ rực rỡ nhất.
                        </p>
                        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                            <button onclick="openBookingModal()" class="btn-bounce w-full sm:w-auto px-8 py-4 rounded-full bg-gradient-to-r from-sunny-coral to-orange-400 text-white font-bold text-lg shadow-playful flex items-center justify-center gap-2 cursor-pointer">
                                <i class="fa-solid fa-calendar-check"></i>
                                <span>Đặt vé online</span>
                            </button>
                            <a href="#services" class="btn-bounce w-full sm:w-auto px-8 py-4 rounded-full bg-white text-sunny-blue border-2 border-sunny-blue font-bold text-lg shadow-sm hover:bg-sunny-lightBlue flex items-center justify-center gap-2">
                                <i class="fa-solid fa-sparkles"></i>
                                <span>Xem dịch vụ</span>
                            </a>
                        </div>
                    </div>

                    <div class="lg:col-span-6 relative">
                        <div class="relative rounded-[3rem] bg-gradient-to-tr from-sunny-blue via-sky-300 to-sunny-yellow p-3 shadow-2xl transform rotate-1 hover:rotate-0 transition-transform duration-500">
                            <div class="bg-white rounded-[2.5rem] overflow-hidden relative aspect-[4/3] flex flex-col items-center justify-center p-6 text-center bg-gradient-to-br from-blue-50 via-white to-yellow-50">
                                <div class="text-7xl sm:text-8xl mb-4 animate-float">🏰</div>
                                <div class="flex items-center justify-center gap-4 text-4xl sm:text-5xl mb-4">
                                    <span class="animate-float-slow">🧸</span>
                                    <span class="animate-float" style="animation-delay:0.4s;">🎨</span>
                                    <span class="animate-float-slow" style="animation-delay:0.8s;">🚀</span>
                                    <span class="animate-float" style="animation-delay:1.2s;">🧩</span>
                                </div>
                                <div class="inline-block bg-sunny-lightCoral text-sunny-coral font-bold px-5 py-2 rounded-full text-sm sm:text-base">
                                    Hơn 25+ trò chơi & dịch vụ tiện ích!
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Play Zones Section (Đồng bộ trực tiếp với Admin) -->
        <section id="play-zones" class="py-20 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-14">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-sunny-lightBlue text-sunny-blue font-bold text-sm uppercase tracking-wider mb-3">Khám phá không gian</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-gray-800 mb-4">Các Khu Vực Trò Chơi Đầy Màu Sắc</h2>
                    <p class="text-gray-600 text-lg font-medium">Trạng thái hoạt động và sức chứa được đồng bộ trực tiếp từ hệ thống quản trị SunnyLand.</p>
                </div>
                <div id="public-zones-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8"></div>
            </div>
        </section>

        <!-- Pricing Section -->
        <section id="pricing" class="py-20 bg-gradient-to-b from-blue-50/70 to-yellow-50/50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-14">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-sunny-lightGreen text-green-700 font-bold text-sm uppercase tracking-wider mb-3">Giá vé minh bạch</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-gray-800 mb-4">Bảng Giá Vé Vào Cổng</h2>
                    <p class="text-gray-600 text-lg font-medium">Vui chơi không giới hạn thời gian! Miễn phí 01 phụ huynh đi kèm mỗi bé.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-stretch">
                    <div class="bg-white rounded-[2.5rem] p-8 shadow-sm border-2 border-gray-100 flex flex-col">
                        <div class="text-center pb-6 border-b border-dashed border-gray-200">
                            <span class="inline-block px-4 py-1 rounded-full bg-sunny-lightBlue text-sunny-blue font-bold text-sm mb-3">Thứ 2 - Thứ 6</span>
                            <h3 class="text-2xl font-bold text-gray-800">Vé Ngày Thường</h3>
                            <div class="mt-4"><span class="text-4xl font-bold text-sunny-blue">100.000đ</span><span class="text-gray-500 font-semibold"> / bé</span></div>
                        </div>
                        <ul class="space-y-3 my-8 flex-grow font-medium text-gray-600">
                            <li><i class="fa-solid fa-circle-check text-sunny-green mr-2"></i>Chơi không giới hạn thời gian</li>
                            <li><i class="fa-solid fa-circle-check text-sunny-green mr-2"></i>Miễn phí 01 phụ huynh đi kèm</li>
                            <li><i class="fa-solid fa-circle-check text-sunny-green mr-2"></i>Trải nghiệm tất cả 5 khu trò chơi</li>
                        </ul>
                        <button onclick="openBookingModal('Vé Ngày Thường')" class="btn-bounce w-full py-3.5 rounded-2xl bg-sunny-lightBlue text-sunny-blue font-bold hover:bg-sunny-blue hover:text-white transition-colors cursor-pointer">Chọn gói này</button>
                    </div>

                    <div class="bg-white rounded-[2.5rem] p-8 shadow-xl border-4 border-sunny-coral flex flex-col relative transform md:-translate-y-3">
                        <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-gradient-to-r from-sunny-coral to-orange-400 text-white font-bold text-xs uppercase px-5 py-1.5 rounded-full shadow-md">Phổ biến nhất</div>
                        <div class="text-center pb-6 border-b border-dashed border-gray-200 mt-2">
                            <span class="inline-block px-4 py-1 rounded-full bg-sunny-lightCoral text-sunny-coral font-bold text-sm mb-3">Thứ 7, CN & Lễ</span>
                            <h3 class="text-2xl font-bold text-gray-800">Vé Cuối Tuần / Lễ</h3>
                            <div class="mt-4"><span class="text-5xl font-bold text-sunny-coral">150.000đ</span><span class="text-gray-500 font-semibold"> / bé</span></div>
                        </div>
                        <ul class="space-y-3 my-8 flex-grow font-medium text-gray-600">
                            <li><i class="fa-solid fa-circle-check text-sunny-coral mr-2"></i>Chơi không giới hạn thời gian</li>
                            <li><i class="fa-solid fa-circle-check text-sunny-coral mr-2"></i>Tham gia hoạt náo & Workshop miễn phí</li>
                            <li><i class="fa-solid fa-circle-check text-sunny-coral mr-2"></i>Tặng 01 chai nước suối cho bé</li>
                        </ul>
                        <button onclick="openBookingModal('Vé Cuối Tuần / Lễ')" class="btn-bounce w-full py-4 rounded-2xl bg-gradient-to-r from-sunny-coral to-pink-500 text-white font-bold shadow-playful cursor-pointer">Chọn gói này ngay</button>
                    </div>

                    <div class="bg-white rounded-[2.5rem] p-8 shadow-sm border-2 border-gray-100 flex flex-col">
                        <div class="text-center pb-6 border-b border-dashed border-gray-200">
                            <span class="inline-block px-4 py-1 rounded-full bg-sunny-lightYellow text-amber-700 font-bold text-sm mb-3">Tiết kiệm 50%</span>
                            <h3 class="text-2xl font-bold text-gray-800">Thành Viên Tháng</h3>
                            <div class="mt-4"><span class="text-4xl font-bold text-amber-500">699.000đ</span><span class="text-gray-500 font-semibold"> / tháng</span></div>
                        </div>
                        <ul class="space-y-3 my-8 flex-grow font-medium text-gray-600">
                            <li><i class="fa-solid fa-circle-check text-amber-500 mr-2"></i>Ra vào không giới hạn cả tháng</li>
                            <li><i class="fa-solid fa-circle-check text-amber-500 mr-2"></i>Áp dụng cả Thứ 7, CN & Lễ</li>
                            <li><i class="fa-solid fa-circle-check text-amber-500 mr-2"></i>Tặng 01 đôi vớ chống trượt cao cấp</li>
                        </ul>
                        <button onclick="openBookingModal('Gói Thành Viên Tháng')" class="btn-bounce w-full py-3.5 rounded-2xl bg-sunny-lightYellow text-amber-700 font-bold hover:bg-sunny-yellow transition-colors cursor-pointer">Đăng ký thành viên</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Birthday Section WITH IMAGES -->
        <section id="birthday" class="py-20 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-14">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-sunny-lightCoral text-sunny-coral font-bold text-sm uppercase tracking-wider mb-3">Kỷ niệm đáng nhớ</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-gray-800 mb-3">Dịch Vụ Tổ Chức Tiệc Sinh Nhật</h2>
                    <p class="text-gray-600 text-lg font-medium">Không gian lung linh, trọn gói trang trí và hoạt náo chuyên nghiệp cho bé yêu.</p>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <!-- Gói Cơ Bản -->
                    <div class="group rounded-[2rem] bg-white border-2 border-green-100 overflow-hidden shadow-sm hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-56 overflow-hidden bg-gradient-to-br from-emerald-100 to-green-200">
                            <img src="https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=800&q=80"
                                 alt="Tiệc Sinh Nhật Gói Cơ Bản"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/E6F7E9/15803D?text=Tiec+Sinh+Nhat+Co+Ban';">
                            <span class="absolute top-4 left-4 px-3 py-1 rounded-full bg-white/95 text-green-700 font-bold text-xs shadow-sm">🎂 Nhóm 10 bé</span>
                            <span class="absolute bottom-4 right-4 px-3.5 py-1.5 rounded-full bg-sunny-green text-white font-bold text-sm shadow-md">2.500.000đ</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="text-2xl font-bold text-gray-800 mb-2">Gói Cơ Bản</h3>
                            <p class="text-sm text-gray-600 font-medium mb-6 flex-grow">Phòng tiệc riêng 2 giờ • Trang trí bóng bay & banner cơ bản • Vé vui chơi cho 10 bé & thiệp mời điện tử.</p>
                            <button onclick="openBookingModal('Tiệc Sinh Nhật - Cơ Bản')" class="btn-bounce w-full py-3 rounded-xl bg-sunny-green text-white font-bold cursor-pointer">Đặt gói Cơ Bản</button>
                        </div>
                    </div>

                    <!-- Gói Vui Nhộn -->
                    <div class="group rounded-[2rem] bg-white border-2 border-sky-200 overflow-hidden shadow-md hover:shadow-xl transition-all duration-300 flex flex-col">
                        <div class="relative h-56 overflow-hidden bg-gradient-to-br from-sky-100 to-blue-200">
                            <img src="https://images.unsplash.com/photo-1464349153735-7db50ed83c84?auto=format&fit=crop&w=800&q=80"
                                 alt="Tiệc Sinh Nhật Gói Vui Nhộn"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/E7F1FF/1D4ED8?text=Tiec+Sinh+Nhat+Vui+Nhon';">
                            <span class="absolute top-4 left-4 px-3 py-1 rounded-full bg-sunny-coral text-white font-bold text-xs shadow-sm">🔥 Được yêu thích</span>
                            <span class="absolute bottom-4 right-4 px-3.5 py-1.5 rounded-full bg-sunny-blue text-white font-bold text-sm shadow-md">4.500.000đ</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="text-2xl font-bold text-gray-800 mb-2">Gói Vui Nhộn</h3>
                            <p class="text-sm text-gray-600 font-medium mb-6 flex-grow">Nhóm 15 - 20 bé • MC hoạt náo & chú hề vặn bóng • Trang trí theo chủ đề bé thích • Set đồ ăn nhẹ & nước uống.</p>
                            <button onclick="openBookingModal('Tiệc Sinh Nhật - Vui Nhộn')" class="btn-bounce w-full py-3 rounded-xl bg-sunny-blue text-white font-bold cursor-pointer">Đặt gói Vui Nhộn</button>
                        </div>
                    </div>

                    <!-- Gói Hoàng Gia -->
                    <div class="group rounded-[2rem] bg-white border-2 border-amber-200 overflow-hidden shadow-sm hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-56 overflow-hidden bg-gradient-to-br from-amber-100 to-orange-200">
                            <img src="https://images.unsplash.com/photo-1513151233558-d860c5398176?auto=format&fit=crop&w=800&q=80"
                                 alt="Tiệc Sinh Nhật Gói Hoàng Gia"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/FFF9DB/B45309?text=Tiec+Sinh+Nhat+Hoang+Gia';">
                            <span class="absolute top-4 left-4 px-3 py-1 rounded-full bg-white/95 text-amber-600 font-bold text-xs shadow-sm">👑 Trọn gói cao cấp</span>
                            <span class="absolute bottom-4 right-4 px-3.5 py-1.5 rounded-full bg-amber-500 text-white font-bold text-sm shadow-md">7.900.000đ</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="text-2xl font-bold text-gray-800 mb-2">Gói Hoàng Gia</h3>
                            <p class="text-sm text-gray-600 font-medium mb-6 flex-grow">Đại tiệc 25+ bé • Biểu diễn ảo thuật & bong bóng xà phòng • Nhiếp ảnh gia chụp ảnh trọn gói • Bánh kem thiết kế.</p>
                            <button onclick="openBookingModal('Tiệc Sinh Nhật - Hoàng Gia')" class="btn-bounce w-full py-3 rounded-xl bg-gradient-to-r from-amber-400 to-orange-400 text-white font-bold cursor-pointer">Đặt gói Hoàng Gia</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Additional Services Section WITH IMAGES (6 SERVICES) -->
        <section id="services" class="py-20 bg-amber-50/60">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-14">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-sunny-lightYellow text-amber-700 font-bold text-sm uppercase tracking-wider mb-3">Tiện ích đi kèm</span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-gray-800 mb-3">Dịch Vụ Bổ Sung & Tiện Ích</h2>
                    <p class="text-gray-600 text-lg font-medium">Lựa chọn thêm dịch vụ tiện ích giúp buổi vui chơi của bé và gia đình trọn vẹn hơn.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- 1. Vớ chống trượt cao cấp -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-rose-100 to-pink-100">
                            <img src="https://images.unsplash.com/photo-1586350977771-b3b0abd50c82?auto=format&fit=crop&w=800&q=80"
                                 alt="Vớ chống trượt cao cấp"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/FFE3E3/E11D48?text=Vo+Chong+Truot+Cao+Cap';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-sunny-coral text-white font-bold text-xs shadow-sm">Bắt buộc an toàn</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Vớ chống trượt cao cấp</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Chất liệu cotton thấm hút mồ hôi kết hợp đế silicon bám sàn, giúp bé an toàn khi chạy nhảy và leo trèo.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Giá chỉ từ</span>
                                    <span class="text-xl font-bold text-sunny-coral">35.000đ</span><span class="text-xs text-gray-500"> / đôi</span>
                                </div>
                                <button onclick="openBookingModal('Vớ chống trượt cao cấp')" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-lightCoral text-sunny-coral hover:bg-sunny-coral hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 2. Combo ăn nhẹ & nước uống -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-sky-100 to-blue-100">
                            <img src="https://images.unsplash.com/photo-1551024709-8f23befc6f87?auto=format&fit=crop&w=800&q=80"
                                 alt="Combo ăn nhẹ & nước uống"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/E7F1FF/2563EB?text=Combo+An+Nhe+Nuoc+Uong';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-sunny-blue text-white font-bold text-xs shadow-sm">Bán chạy nhất</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Combo ăn nhẹ & nước uống</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Gồm sữa tươi hoặc nước ép trái cây, bánh quy hữu cơ và phần trái cây cắt sẵn tươi ngon nạp năng lượng cho bé.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Giá trọn gói</span>
                                    <span class="text-xl font-bold text-sunny-blue">55.000đ</span><span class="text-xs text-gray-500"> / set</span>
                                </div>
                                <button onclick="openBookingModal('Combo ăn nhẹ & nước uống')" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-lightBlue text-sunny-blue hover:bg-sunny-blue hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 3. Thuê tủ khóa & gửi xe đẩy -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-emerald-100 to-green-100">
                            <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30?auto=format&fit=crop&w=800&q=80"
                                 alt="Thuê tủ khóa & gửi xe đẩy"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/E6F7E9/16A34A?text=Tu+Khoa+%26+Gui+Xe+Day';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-sunny-green text-white font-bold text-xs shadow-sm">Tiện lợi</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Thuê tủ khóa & gửi xe đẩy</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Khu vực giữ đồ cá nhân có khóa an toàn và bãi đỗ xe đẩy rộng rãi dành riêng cho gia đình có bé dưới 3 tuổi.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Phí dịch vụ</span>
                                    <span class="text-xl font-bold text-green-600">20.000đ</span><span class="text-xs text-gray-500"> / lượt</span>
                                </div>
                                <button onclick="openBookingModal('Thuê tủ khóa & gửi xe đẩy')" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-lightGreen text-green-700 hover:bg-sunny-green hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 4. Workshop cuối tuần STEM/Tô tượng -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-amber-100 to-yellow-100">
                            <img src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&fit=crop&w=800&q=80"
                                 alt="Workshop cuối tuần STEM/Tô tượng"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/FFF9DB/D97706?text=Workshop+STEM+%26+To+Tuong';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-amber-500 text-white font-bold text-xs shadow-sm">Sáng tạo</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Workshop cuối tuần STEM/Tô tượng</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Bé tự tay tô tượng nghệ thuật, làm slime hoặc thí nghiệm STEM thú vị với đầy đủ học liệu và giáo viên hướng dẫn.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Vé tham gia</span>
                                    <span class="text-xl font-bold text-amber-600">85.000đ</span><span class="text-xs text-gray-500"> / bé</span>
                                </div>
                                <button onclick="openBookingModal('Workshop cuối tuần (STEM/Tô tượng)')" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-lightYellow text-amber-700 hover:bg-amber-500 hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 5. Chụp ảnh kỷ niệm cho bé -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-purple-100 to-fuchsia-100">
                            <img src="https://images.unsplash.com/photo-1516627145497-ae6968895b74?auto=format&fit=crop&w=800&q=80"
                                 alt="Chụp ảnh kỷ niệm cho bé"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/F3EBFA/7E22CE?text=Chup+Anh+Ky+Niem+Cho+Be';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-sunny-purple text-white font-bold text-xs shadow-sm">Lưu giữ khoảnh khắc</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Chụp ảnh kỷ niệm cho bé</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Nhiếp ảnh gia chuyên chụp trẻ em ghi lại những khoảnh khắc tự nhiên nhất của bé, tặng kèm 10 ảnh chỉnh sửa & in lấy ngay.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Gói chụp</span>
                                    <span class="text-xl font-bold text-sunny-purple">150.000đ</span><span class="text-xs text-gray-500"> / bộ</span>
                                </div>
                                <button onclick="openBookingModal('Chụp ảnh kỷ niệm cho bé')" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-lightPurple text-sunny-purple hover:bg-sunny-purple hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- 6. Trông giữ bé theo giờ -->
                    <div class="group bg-white rounded-[2rem] overflow-hidden shadow-sm border border-amber-100 hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-52 overflow-hidden bg-gradient-to-br from-teal-100 to-cyan-100">
                            <img src="https://images.unsplash.com/photo-1587654780291-39c9404d746b?auto=format&fit=crop&w=800&q=80"
                                 alt="Trông giữ bé theo giờ"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='https://placehold.co/800x500/CCFBF1/0F766E?text=Trong+Giu+Be+Theo+Gio';">
                            <span class="absolute top-3 left-3 px-3 py-1 rounded-full bg-teal-600 text-white font-bold text-xs shadow-sm">An tâm tuyệt đối</span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="font-bold text-xl text-gray-800 mb-2">Trông giữ bé theo giờ</h3>
                            <p class="text-sm text-gray-600 font-medium mb-5 flex-grow">Đội ngũ bảo mẫu yêu trẻ, có chứng chỉ sơ cấp cứu chăm sóc bé chu đáo giúp ba mẹ yên tâm mua sắm, thư giãn.</p>
                            <div class="flex items-center justify-between pt-4 border-t border-slate-100">
                                <div>
                                    <span class="text-xs text-slate-400 block font-semibold">Giá dịch vụ</span>
                                    <span class="text-xl font-bold text-teal-600">70.000đ</span><span class="text-xs text-gray-500"> / giờ</span>
                                </div>
                                <button onclick="openBookingModal('Trông giữ bé theo giờ')" class="btn-bounce px-4 py-2.5 rounded-xl bg-teal-50 text-teal-700 hover:bg-teal-600 hover:text-white font-bold text-sm cursor-pointer">
                                    <i class="fa-solid fa-plus mr-1"></i>Đặt thêm
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Safety Section -->
        <section id="safety" class="py-16 bg-sunny-lightBlue/40">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="bg-white rounded-[2.5rem] p-8 sm:p-12 shadow-card grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 text-center">
                    <div><div class="w-14 h-14 mx-auto rounded-full bg-sunny-lightGreen text-sunny-green flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-spray-can-sparkles"></i></div><h3 class="font-bold text-lg mb-1">Khử khuẩn hàng ngày</h3><p class="text-sm text-gray-600">Vệ sinh an toàn cho trẻ mỗi tối.</p></div>
                    <div><div class="w-14 h-14 mx-auto rounded-full bg-sunny-lightBlue text-sunny-blue flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-shield-heart"></i></div><h3 class="font-bold text-lg mb-1">Vật liệu chuẩn quốc tế</h3><p class="text-sm text-gray-600">Nhựa nguyên sinh không chứa BPA.</p></div>
                    <div><div class="w-14 h-14 mx-auto rounded-full bg-sunny-lightCoral text-sunny-coral flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-user-nurse"></i></div><h3 class="font-bold text-lg mb-1">Giám sát tận tình</h3><p class="text-sm text-gray-600">Nhân viên kỹ năng sơ cấp cứu 24/7.</p></div>
                    <div><div class="w-14 h-14 mx-auto rounded-full bg-sunny-lightYellow text-amber-500 flex items-center justify-center text-2xl mb-3"><i class="fa-solid fa-wind"></i></div><h3 class="font-bold text-lg mb-1">Không khí trong lành</h3><p class="text-sm text-gray-600">Máy lọc không khí HEPA liên tục.</p></div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer id="contact" class="bg-gray-900 text-white pt-14 pb-8 rounded-t-[2.5rem]">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-3 gap-10 pb-10 border-b border-gray-800">
                <div>
                    <div class="text-2xl font-bold mb-3">Sunny<span class="text-sunny-coral">Land</span> Kids</div>
                    <p class="text-gray-400 text-sm">Thiên đường vui chơi trong nhà dành cho bé từ 0 - 12 tuổi. Mở cửa mỗi ngày từ 08:30 đến 21:30.</p>
                </div>
                <div>
                    <h4 class="font-bold text-sunny-yellow mb-3">Liên hệ</h4>
                    <p class="text-gray-400 text-sm mb-2"><i class="fa-solid fa-location-dot text-sunny-coral mr-2"></i>Phú Ân Trung Ngãi Vĩnh Long</p>
                    <p class="text-gray-400 text-sm"><i class="fa-solid fa-phone text-sunny-green mr-2"></i>Hotline: <strong class="text-white">0357178230</strong></p>
                    <p class="text-gray-400 text-sm mt-2"><i class="fa-solid fa-envelope text-sunny-yellow mr-2"></i>phungquoccuongvlvl@gmail.com</p>
                </div>
                <div class="flex flex-col items-start md:items-end justify-center">
                    <button onclick="switchToAdmin()" class="btn-bounce px-5 py-2.5 rounded-full bg-gray-800 hover:bg-sunny-blue text-white font-bold text-sm cursor-pointer">
                        <i class="fa-solid fa-lock mr-2"></i>Đăng nhập Admin Portal
                    </button>
                </div>
            </div>
            <div class="pt-6 text-center text-gray-500 text-sm">© 2026 SunnyLand Kids Playground. Tất cả quyền được bảo lưu.</div>
        </footer>
    </div>

    <!-- ========================================================== -->
    <!-- VIEW 2: TRANG QUẢN TRỊ ADMIN PORTAL                        -->
    <!-- ========================================================== -->
    <div id="admin-view" class="hidden min-h-screen bg-slate-50 flex flex-col lg:flex-row">
        <aside id="admin-sidebar" class="w-full lg:w-64 bg-slate-900 text-white flex flex-col shrink-0">
            <div class="h-20 px-6 flex items-center justify-between border-b border-slate-800">
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sunny-yellow to-sunny-coral flex items-center justify-center text-white">
                        <i class="fa-solid fa-sun"></i>
                    </div>
                    <div>
                        <div class="font-bold text-lg leading-none">Sunny<span class="text-sunny-coral">Admin</span></div>
                        <div class="text-[10px] text-slate-400 uppercase tracking-widest mt-0.5">Management</div>
                    </div>
                </div>
            </div>

            <nav class="p-4 space-y-1.5 flex-grow overflow-x-auto lg:overflow-visible flex lg:flex-col gap-1 lg:gap-0">
                <button onclick="setAdminTab('dashboard')" data-tab="dashboard" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-chart-pie w-5 text-center"></i><span>Tổng quan</span>
                </button>
                <button onclick="setAdminTab('customers')" data-tab="customers" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-users w-5 text-center"></i><span>Khách hàng</span>
                </button>
                <button onclick="setAdminTab('children')" data-tab="children" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-child-reaching w-5 text-center"></i><span>Trẻ em</span>
                </button>
                <button onclick="setAdminTab('staff')" data-tab="staff" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-id-badge w-5 text-center"></i><span>Nhân viên</span>
                </button>
                <button onclick="setAdminTab('zones')" data-tab="zones" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-shapes w-5 text-center"></i><span>Khu vui chơi</span>
                </button>
                <button onclick="setAdminTab('tickets')" data-tab="tickets" class="admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap transition-colors cursor-pointer">
                    <i class="fa-solid fa-cash-register w-5 text-center"></i><span>Bán vé & Hóa đơn</span>
                </button>
            </nav>

            <div class="p-4 border-t border-slate-800 space-y-2 hidden lg:block">
                
                <button onclick="switchToPublic()" class="w-full px-4 py-2.5 rounded-xl bg-sunny-coral hover:bg-pink-500 text-white text-sm font-bold flex items-center justify-center gap-2 cursor-pointer">
                    <i class="fa-solid fa-arrow-left"></i> Về trang chủ
                </button>
            </div>
        </aside>

        <main class="flex-1 flex flex-col min-w-0">
            <header class="h-16 bg-white border-b border-slate-200 px-4 sm:px-8 flex items-center justify-between sticky top-0 z-20">
                <h2 id="admin-page-title" class="text-xl font-bold text-slate-800">Tổng quan hệ thống</h2>
                <div class="flex items-center gap-3">
                    <button onclick="switchToPublic()" class="lg:hidden px-3 py-1.5 rounded-lg bg-sunny-lightCoral text-sunny-coral font-bold text-xs cursor-pointer">
                        <i class="fa-solid fa-globe mr-1"></i> Trang chủ
                    </button>
                    <div class="flex items-center gap-2 text-sm font-bold text-slate-600">
                        <div class="w-8 h-8 rounded-full bg-sunny-lightBlue text-sunny-blue flex items-center justify-center"><i class="fa-solid fa-user-tie"></i></div>
                        <span class="hidden sm:inline">Admin SunnyLand</span>
                    </div>
                </div>
            </header>

            <div id="admin-content" class="p-4 sm:p-8 flex-1 overflow-y-auto"></div>
        </main>
    </div>

    
    <!-- MODAL 1: ĐẶT VÉ & DỊCH VỤ (PUBLIC)                         -->
    <div id="booking-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 modal-hidden transition-opacity duration-200">
        <div onclick="closeBookingModal()" class="absolute inset-0 bg-gray-900/60 backdrop-blur-sm"></div>
        <div class="modal-box relative bg-white rounded-[2rem] w-full max-w-lg max-h-[90vh] overflow-y-auto shadow-2xl p-6 sm:p-8 z-10">
            <button onclick="closeBookingModal()" class="absolute top-5 right-5 w-9 h-9 rounded-full bg-gray-100 hover:bg-sunny-lightCoral hover:text-sunny-coral flex items-center justify-center cursor-pointer"><i class="fa-solid fa-xmark"></i></button>

            <div id="booking-form-view">
                <div class="text-center mb-6">
                    <div class="w-12 h-12 mx-auto rounded-2xl bg-sunny-lightCoral text-sunny-coral flex items-center justify-center text-xl mb-2"><i class="fa-solid fa-ticket"></i></div>
                    <h3 class="text-2xl font-bold text-gray-800">Đặt Vé & Dịch Vụ</h3>
                    <p class="text-sm text-gray-500">Đơn hàng sẽ được đồng bộ thẳng vào trang Quản trị Admin!</p>
                </div>
                <form onsubmit="handlePublicBooking(event)" class="space-y-4">
                    <div>
                        <label class="block text-sm font-bold text-gray-700 mb-1">Gói vé / Dịch vụ</label>
                        <select id="bk-package" class="w-full px-4 py-2.5 rounded-xl border-2 border-gray-200 focus:border-sunny-blue outline-none font-medium bg-gray-50">
                            <option value="Vé Ngày Thường">Vé Ngày Thường (100.000đ/bé)</option>
                            <option value="Vé Cuối Tuần / Lễ">Vé Cuối Tuần / Lễ (150.000đ/bé)</option>
                            <option value="Gói Thành Viên Tháng">Gói Thành Viên Tháng (699.000đ/tháng)</option>
                            <option value="Tiệc Sinh Nhật - Cơ Bản">Tiệc Sinh Nhật - Cơ Bản (2.500.000đ)</option>
                            <option value="Tiệc Sinh Nhật - Vui Nhộn">Tiệc Sinh Nhật - Vui Nhộn (4.500.000đ)</option>
                            <option value="Tiệc Sinh Nhật - Hoàng Gia">Tiệc Sinh Nhật - Hoàng Gia (7.900.000đ)</option>
                            <option value="Vớ chống trượt cao cấp">Vớ chống trượt cao cấp (35.000đ/đôi)</option>
                            <option value="Combo ăn nhẹ & nước uống">Combo ăn nhẹ & nước uống (55.000đ/set)</option>
                            <option value="Thuê tủ khóa & gửi xe đẩy">Thuê tủ khóa & gửi xe đẩy (20.000đ/lượt)</option>
                            <option value="Workshop cuối tuần (STEM/Tô tượng)">Workshop cuối tuần (STEM/Tô tượng) (85.000đ/bé)</option>
                            <option value="Chụp ảnh kỷ niệm cho bé">Chụp ảnh kỷ niệm cho bé (150.000đ/bộ)</option>
                            <option value="Trông giữ bé theo giờ">Trông giữ bé theo giờ (70.000đ/giờ)</option>
                        </select>
                    </div>
                    <div class="grid grid-cols-2 gap-4">
                        <div>
                            <label class="block text-sm font-bold text-gray-700 mb-1">Ngày sử dụng</label>
                            <input type="date" id="bk-date" required class="w-full px-4 py-2.5 rounded-xl border-2 border-gray-200 outline-none font-medium bg-gray-50">
                        </div>
                        <div>
                            <label class="block text-sm font-bold text-gray-700 mb-1">Số lượng</label>
                            <input type="number" id="bk-count" min="1" max="50" value="1" required class="w-full px-4 py-2.5 rounded-xl border-2 border-gray-200 outline-none font-medium bg-gray-50">
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-bold text-gray-700 mb-1">Họ tên phụ huynh</label>
                        <input type="text" id="bk-name" placeholder="VD: Nguyễn Minh Anh" required class="w-full px-4 py-2.5 rounded-xl border-2 border-gray-200 outline-none font-medium bg-gray-50">
                    </div>
                    <div>
                        <label class="block text-sm font-bold text-gray-700 mb-1">Số điện thoại</label>
                        <input type="tel" id="bk-phone" placeholder="VD: 0912345678" required class="w-full px-4 py-2.5 rounded-xl border-2 border-gray-200 outline-none font-medium bg-gray-50">
                    </div>
                    <button type="submit" class="btn-bounce w-full py-3.5 rounded-2xl bg-gradient-to-r from-sunny-coral to-pink-500 text-white font-bold text-lg shadow-playful cursor-pointer">
                        Xác nhận đặt ngay
                    </button>
                </form>
            </div>

            <div id="booking-success-view" class="hidden text-center py-4">
                <div class="w-16 h-16 mx-auto rounded-full bg-sunny-lightGreen text-sunny-green flex items-center justify-center text-3xl mb-3"><i class="fa-solid fa-check"></i></div>
                <h3 class="text-2xl font-bold text-gray-800 mb-2">Đặt thành công! 🎉</h3>
                <p class="text-sm text-gray-600 mb-5">Đơn hàng đã được tự động ghi nhận vào hệ thống quản trị SunnyLand Admin.</p>
                <div id="bk-summary" class="bg-blue-50 rounded-2xl p-4 text-left text-sm space-y-1.5 mb-6"></div>
                <div class="flex flex-col sm:flex-row gap-3 justify-center">
                    <button onclick="closeBookingModal(); switchToAdmin('tickets');" class="btn-bounce px-5 py-2.5 rounded-full bg-sunny-blue text-white font-bold text-sm cursor-pointer">
                        <i class="fa-solid fa-arrow-right-to-bracket mr-1"></i> Xem trong Admin ngay
                    </button>
                    <button onclick="closeBookingModal()" class="btn-bounce px-5 py-2.5 rounded-full bg-gray-100 text-gray-700 font-bold text-sm cursor-pointer">Đóng</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================================== -->
    <!-- MODAL 2: ADMIN CRUD MODAL                                  -->
    <!-- ========================================================== -->
    <div id="admin-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 modal-hidden transition-opacity duration-200">
        <div onclick="closeAdminModal()" class="absolute inset-0 bg-slate-900/60 backdrop-blur-sm"></div>
        <div class="modal-box relative bg-white rounded-3xl w-full max-w-lg max-h-[90vh] overflow-y-auto shadow-2xl p-6 z-10">
            <div class="flex items-center justify-between mb-5 pb-3 border-b border-slate-100">
                <h3 id="admin-modal-title" class="text-xl font-bold text-slate-800">Thêm mới</h3>
                <button onclick="closeAdminModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-red-100 hover:text-red-500 flex items-center justify-center cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <div id="admin-modal-body"></div>
        </div>
    </div>

    <!-- PRINT RECEIPT MODAL -->
    <div id="receipt-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 modal-hidden transition-opacity duration-200">
        <div onclick="closeReceiptModal()" class="absolute inset-0 bg-slate-900/60 backdrop-blur-sm"></div>
        <div class="modal-box relative bg-white rounded-3xl w-full max-w-sm shadow-2xl p-6 z-10">
            <div id="print-receipt-area" class="text-center">
                <div class="text-2xl font-bold text-sunny-blue">Sunny<span class="text-sunny-coral">Land</span> Kids</div>
                <p class="text-xs text-slate-500 mb-4">Hóa đơn thanh toán dịch vụ</p>
                <div id="receipt-details" class="text-left text-sm space-y-2 border-y border-dashed border-slate-300 py-4 my-3"></div>
                <p class="text-xs text-slate-500 mt-3">Cảm ơn quý khách & chúc bé chơi vui vẻ!</p>
            </div>
            <div class="flex gap-2 mt-5 no-print">
                <button onclick="window.print()" class="flex-1 py-2.5 rounded-xl bg-sunny-blue text-white font-bold text-sm cursor-pointer"><i class="fa-solid fa-print mr-1"></i> In hóa đơn</button>
                <button onclick="closeReceiptModal()" class="flex-1 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-bold text-sm cursor-pointer">Đóng</button>
            </div>
        </div>
    </div>

    <!-- ========================================================== -->
    <!-- JAVASCRIPT: STATE, LOCALSTORAGE SYNC & ALL LOGIC           -->
    <!-- ========================================================== -->
    <script>
        const STORAGE_KEY = 'sunnyland_allinone_db_v3';

        const ITEM_PRICES = {
            'Vé Ngày Thường': 100000,
            'Vé Cuối Tuần / Lễ': 150000,
            'Gói Thành Viên Tháng': 699000,
            'Tiệc Sinh Nhật - Cơ Bản': 2500000,
            'Tiệc Sinh Nhật - Vui Nhộn': 4500000,
            'Tiệc Sinh Nhật - Hoàng Gia': 7900000,
            'Vớ chống trượt cao cấp': 35000,
            'Combo ăn nhẹ & nước uống': 55000,
            'Thuê tủ khóa & gửi xe đẩy': 20000,
            'Workshop cuối tuần (STEM/Tô tượng)': 85000,
            'Chụp ảnh kỷ niệm cho bé': 150000,
            'Trông giữ bé theo giờ': 70000
        };

        const DEFAULT_DB = {
            customers: [
                { id: 'KH001', name: 'Nguyễn Thị Lan', phone: '0901234567', email: 'lan.nguyen@gmail.com', type: 'VIP' },
                { id: 'KH002', name: 'Trần Văn Hùng', phone: '0918765432', email: 'hung.tran@gmail.com', type: 'Thường' },
                { id: 'KH003', name: 'Lê Minh Thư', phone: '0987112233', email: 'thu.le@gmail.com', type: 'Thành viên' }
            ],
            children: [
                { id: 'BE001', name: 'Bé Bắp (Nguyễn An)', age: 5, parentName: 'Nguyễn Thị Lan', zone: 'Nhà banh khổng lồ', status: 'Đang chơi' },
                { id: 'BE002', name: 'Bé Sóc (Trần Bảo)', age: 7, parentName: 'Trần Văn Hùng', zone: 'Khu vận động liên hoàn', status: 'Đang chơi' },
                { id: 'BE003', name: 'Bé Dâu (Lê Vy)', age: 2, parentName: 'Lê Minh Thư', zone: 'Toddler Zone', status: 'Đã về' }
            ],
            staff: [
                { id: 'NV001', name: 'Phạm Hoàng Nam', role: 'Quản lý khu chơi', shift: 'Ca sáng (08:00 - 15:00)', phone: '0933445566', status: 'Đang trực' },
                { id: 'NV002', name: 'Võ Thị Mai', role: 'Nhân viên bán vé', shift: 'Ca chiều (14:30 - 21:30)', phone: '0944556677', status: 'Đang trực' },
                { id: 'NV003', name: 'Đặng Quốc Khánh', role: 'Giám sát an toàn', shift: 'Cả ngày', phone: '0977889900', status: 'Nghỉ phép' }
            ],
            zones: [
                {
                    id: 'Z01',
                    name: 'Nhà banh khổng lồ',
                    icon: 'fa-basketball',
                    color: 'coral',
                    age: '2 - 12 tuổi',
                    capacity: 50,
                    current: 24,
                    status: 'Đang mở',
                    image: 'https://images.unsplash.com/photo-1566454544259-f4b94c3d758c?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x500/FFE3E3/E11D48?text=Nha+Banh+Khong+Lo',
                    desc: 'Đại dương với hơn 100.000 quả bóng pastel mềm mại kết hợp cầu trượt đôi.'
                },
                {
                    id: 'Z02',
                    name: 'Khu vận động liên hoàn',
                    icon: 'fa-person-running',
                    color: 'blue',
                    age: '4 - 12 tuổi',
                    capacity: 40,
                    current: 18,
                    status: 'Đang mở',
                    image: 'https://images.unsplash.com/photo-1540479859555-17af45c78602?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x500/E7F1FF/2563EB?text=Khu+Van+Dong+Lien+Hoan',
                    desc: 'Cầu khỉ, lưới leo dây, đường hầm bí mật và thảm nhún Trampoline.'
                },
                {
                    id: 'Z03',
                    name: 'Góc sáng tạo & Thủ công',
                    icon: 'fa-palette',
                    color: 'yellow',
                    age: '3 - 12 tuổi',
                    capacity: 30,
                    current: 12,
                    status: 'Đang mở',
                    image: 'https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x500/FFF9DB/D97706?text=Goc+Sang+Tao+%26+Thu+Cong',
                    desc: 'Tô tượng, vẽ tranh cát, xếp hình LEGO khổng lồ và workshop cuối tuần.'
                },
                {
                    id: 'Z04',
                    name: 'Thành phố hướng nghiệp',
                    icon: 'fa-stethoscope',
                    color: 'green',
                    age: '3 - 10 tuổi',
                    capacity: 35,
                    current: 15,
                    status: 'Đang khử khuẩn',
                    image: 'https://images.unsplash.com/photo-1503454537195-1dcabb73ffb9?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x500/E6F7E9/16A34A?text=Thanh+Pho+Huong+Nghiep',
                    desc: 'Hóa thân bác sĩ, lính cứu hỏa, đầu bếp nhí, nhân viên siêu thị.'
                },
                {
                    id: 'Z05',
                    name: 'Toddler Zone',
                    icon: 'fa-baby',
                    color: 'purple',
                    age: '0 - 3 tuổi',
                    capacity: 20,
                    current: 7,
                    status: 'Đang mở',
                    image: 'https://images.unsplash.com/photo-1587654780291-39c9404d746b?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x500/F3EBFA/7E22CE?text=Toddler+Zone+0-3+Tuoi',
                    desc: 'Không gian êm ái lót thảm xốp cao cấp và đồ chơi gỗ thông minh.'
                }
            ],
            tickets: [
                { id: 'HD1001', date: '2026-12-25', customerName: 'Nguyễn Thị Lan', phone: '0901234567', pkg: 'Vé Cuối Tuần / Lễ', qty: 2, total: 300000, status: 'Đã thanh toán' },
                { id: 'HD1002', date: '2026-12-25', customerName: 'Trần Văn Hùng', phone: '0918765432', pkg: 'Chụp ảnh kỷ niệm cho bé', qty: 1, total: 150000, status: 'Đã thanh toán' },
                { id: 'HD1003', date: '2026-12-25', customerName: 'Lê Minh Thư', phone: '0987112233', pkg: 'Vớ chống trượt cao cấp', qty: 2, total: 70000, status: 'Đã thanh toán' }
            ]
        };

        let db = loadDB();
        let currentAdminTab = 'dashboard';

        function loadDB() {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (!raw) {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(DEFAULT_DB));
                return JSON.parse(JSON.stringify(DEFAULT_DB));
            }
            return JSON.parse(raw);
        }

        function saveDB() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(db));
            renderPublicZones();
        }

      

        function formatMoney(num) {
            return Number(num).toLocaleString('vi-VN') + 'đ';
        }

        function showToast(msg, type = 'success') {
            const container = document.getElementById('toast-container');
            const colors = {
                success: 'bg-emerald-600 text-white',
                info: 'bg-sunny-blue text-white',
                warning: 'bg-amber-500 text-white',
                error: 'bg-red-500 text-white'
            };
            const el = document.createElement('div');
            el.className = `toast-enter ${colors[type]} px-5 py-3 rounded-2xl shadow-lg text-sm font-bold flex items-center gap-2 pointer-events-auto transition-all duration-300`;
            el.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${msg}</span>`;
            container.appendChild(el);
            setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 2800);
        }

        // ---------- VIEW SWITCHING ----------
        function switchToAdmin(tab = 'dashboard') {
            document.getElementById('public-view').classList.add('hidden');
            document.getElementById('admin-view').classList.remove('hidden');
            setAdminTab(tab);
            window.scrollTo(0, 0);
        }

        function switchToPublic() {
            document.getElementById('admin-view').classList.add('hidden');
            document.getElementById('public-view').classList.remove('hidden');
            renderPublicZones();
            window.scrollTo(0, 0);
        }

        // ---------- MOBILE MENU ----------
        const mobileMenu = document.getElementById('mobile-menu');
        function toggleMobileMenu() { mobileMenu.classList.toggle('hidden'); }
        document.getElementById('mobile-menu-btn').addEventListener('click', toggleMobileMenu);
        document.querySelectorAll('.mobile-link').forEach(l => l.addEventListener('click', () => mobileMenu.classList.add('hidden')));

        // ---------- PUBLIC ZONES RENDER ----------
        function renderPublicZones() {
            const grid = document.getElementById('public-zones-grid');
            const colorMap = {
                coral: { border: 'border-sunny-lightCoral', icon: 'bg-sunny-coral', text: 'text-sunny-coral', bar: 'bg-sunny-coral' },
                blue: { border: 'border-sunny-lightBlue', icon: 'bg-sunny-blue', text: 'text-sunny-blue', bar: 'bg-sunny-blue' },
                yellow: { border: 'border-yellow-200', icon: 'bg-amber-400', text: 'text-amber-600', bar: 'bg-amber-400' },
                green: { border: 'border-green-200', icon: 'bg-sunny-green', text: 'text-green-600', bar: 'bg-sunny-green' },
                purple: { border: 'border-purple-200', icon: 'bg-sunny-purple', text: 'text-sunny-purple', bar: 'bg-sunny-purple' }
            };
            const statusBadge = {
                'Đang mở': 'bg-emerald-100 text-emerald-700',
                'Đang khử khuẩn': 'bg-amber-100 text-amber-700',
                'Bảo trì': 'bg-red-100 text-red-700'
            };

            grid.innerHTML = db.zones.map(z => {
                const c = colorMap[z.color] || colorMap.blue;
                const pct = z.capacity > 0 ? Math.min(100, Math.round((z.current / z.capacity) * 100)) : 0;
                const fallbackUrl = z.fallback || `https://placehold.co/800x500/E7F1FF/2563EB?text=${encodeURIComponent(z.name)}`;
                const imgUrl = z.image || fallbackUrl;
                return `
                    <div class="group bg-white ${c.border} border-2 rounded-[2rem] overflow-hidden shadow-sm hover:shadow-card transition-all duration-300 flex flex-col">
                        <div class="relative h-56 overflow-hidden bg-slate-100">
                            <img src="${imgUrl}"
                                 alt="${z.name}"
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                                 onerror="this.onerror=null; this.src='${fallbackUrl}';">
                            <div class="absolute inset-0 bg-gradient-to-t from-black/35 via-transparent to-transparent"></div>
                            <div class="absolute top-4 left-4 w-11 h-11 rounded-2xl ${c.icon} text-white flex items-center justify-center text-lg shadow-md">
                                <i class="fa-solid ${z.icon}"></i>
                            </div>
                            <span class="absolute top-4 right-4 px-3 py-1 rounded-full text-xs font-bold shadow-sm ${statusBadge[z.status] || 'bg-white text-gray-700'}">${z.status}</span>
                            <span class="absolute bottom-3 left-4 px-3 py-1 rounded-full bg-white/95 ${c.text} text-xs font-bold shadow-sm">
                                <i class="fa-solid fa-child-reaching mr-1"></i>${z.age}
                            </span>
                        </div>
                        <div class="p-6 flex flex-col flex-grow">
                            <h3 class="text-2xl font-bold text-gray-800 mb-2">${z.name}</h3>
                            <p class="text-gray-600 text-sm font-medium mb-5 flex-grow">${z.desc}</p>
                            <div class="pt-4 border-t border-slate-100">
                                <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                                    <span class="text-slate-500"><i class="fa-solid fa-users mr-1"></i>Sức chứa hiện tại</span>
                                    <span class="${c.text}">${z.current} / ${z.capacity} bé (${pct}%)</span>
                                </div>
                                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                                    <div class="h-full ${c.bar} rounded-full transition-all duration-500" style="width:${pct}%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // ---------- PUBLIC BOOKING MODAL ----------
        function openBookingModal(pkg = null) {
            document.getElementById('booking-form-view').classList.remove('hidden');
            document.getElementById('booking-success-view').classList.add('hidden');
            document.getElementById('bk-date').value = new Date().toISOString().split('T')[0];
            if (pkg) document.getElementById('bk-package').value = pkg;
            document.getElementById('booking-modal').classList.remove('modal-hidden');
        }
        function closeBookingModal() {
            document.getElementById('booking-modal').classList.add('modal-hidden');
        }
        function handlePublicBooking(e) {
            e.preventDefault();
            const pkg = document.getElementById('bk-package').value;
            const date = document.getElementById('bk-date').value;
            const qty = parseInt(document.getElementById('bk-count').value) || 1;
            const name = document.getElementById('bk-name').value.trim();
            const phone = document.getElementById('bk-phone').value.trim();
            const price = ITEM_PRICES[pkg] || 100000;
            const total = pkg.includes('Tiệc Sinh Nhật') ? price : price * qty;

            if (!db.customers.some(c => c.phone === phone)) {
                db.customers.unshift({
                    id: 'KH' + String(Date.now()).slice(-4),
                    name, phone, email: 'Chưa cập nhật', type: 'Thường'
                });
            }
            const hdId = 'HD' + String(Date.now()).slice(-4);
            db.tickets.unshift({
                id: hdId, date, customerName: name, phone, pkg, qty, total, status: 'Chờ xác nhận'
            });
            saveDB();

            document.getElementById('bk-summary').innerHTML = `
                <div class="flex justify-between"><span class="text-gray-500">Mã đơn:</span><strong class="text-sunny-blue">${hdId}</strong></div>
                <div class="flex justify-between"><span class="text-gray-500">Phụ huynh:</span><strong>${name}</strong></div>
                <div class="flex justify-between"><span class="text-gray-500">Gói / Dịch vụ:</span><strong>${pkg}</strong></div>
                <div class="flex justify-between"><span class="text-gray-500">Số lượng:</span><strong>${qty}</strong></div>
                <div class="flex justify-between"><span class="text-gray-500">Tổng tạm tính:</span><strong class="text-sunny-coral">${formatMoney(total)}</strong></div>
            `;
            document.getElementById('booking-form-view').classList.add('hidden');
            document.getElementById('booking-success-view').classList.remove('hidden');
            showToast('Đặt thành công & đã đồng bộ sang Admin!', 'success');
        }

        // ---------- ADMIN TABS ----------
        function setAdminTab(tab) {
            currentAdminTab = tab;
            const titles = {
                dashboard: 'Tổng quan hệ thống',
                customers: 'Quản lý Khách hàng',
                children: 'Quản lý Trẻ em (Check-in / Check-out)',
                staff: 'Quản lý Nhân viên',
                zones: 'Quản lý Khu vui chơi',
                tickets: 'POS Bán vé, Dịch vụ & Hóa đơn'
            };
            document.getElementById('admin-page-title').textContent = titles[tab];
            document.querySelectorAll('.admin-nav-btn').forEach(btn => {
                if (btn.dataset.tab === tab) {
                    btn.className = 'admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap bg-sunny-blue text-white shadow-md cursor-pointer';
                } else {
                    btn.className = 'admin-nav-btn flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm whitespace-nowrap text-slate-300 hover:bg-slate-800 hover:text-white cursor-pointer';
                }
            });
            renderAdminTab();
        }

        function renderAdminTab() {
            const c = document.getElementById('admin-content');
            if (currentAdminTab === 'dashboard') renderDashboard(c);
            else if (currentAdminTab === 'customers') renderCustomers(c);
            else if (currentAdminTab === 'children') renderChildren(c);
            else if (currentAdminTab === 'staff') renderStaff(c);
            else if (currentAdminTab === 'zones') renderZones(c);
            else if (currentAdminTab === 'tickets') renderTickets(c);
        }

        function renderDashboard(el) {
            const revenue = db.tickets.filter(t => t.status !== 'Đã hủy').reduce((s, t) => s + t.total, 0);
            const activeKids = db.children.filter(ch => ch.status === 'Đang chơi').length;
            const activeStaff = db.staff.filter(st => st.status === 'Đang trực').length;

            el.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-5 mb-8">
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <div class="text-sm font-bold text-slate-500 mb-1">Tổng doanh thu</div>
                        <div class="text-2xl font-bold text-sunny-coral">${formatMoney(revenue)}</div>
                        <div class="text-xs text-emerald-600 font-bold mt-2"><i class="fa-solid fa-receipt mr-1"></i>${db.tickets.length} hóa đơn</div>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <div class="text-sm font-bold text-slate-500 mb-1">Tổng khách hàng</div>
                        <div class="text-2xl font-bold text-sunny-blue">${db.customers.length}</div>
                        <div class="text-xs text-slate-400 font-bold mt-2">Đã lưu trên hệ thống</div>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <div class="text-sm font-bold text-slate-500 mb-1">Bé đang vui chơi</div>
                        <div class="text-2xl font-bold text-sunny-green">${activeKids}</div>
                        <div class="text-xs text-slate-400 font-bold mt-2">Trên tổng ${db.children.length} hồ sơ</div>
                    </div>
                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <div class="text-sm font-bold text-slate-500 mb-1">Nhân sự đang trực</div>
                        <div class="text-2xl font-bold text-sunny-purple">${activeStaff} / ${db.staff.length}</div>
                        <div class="text-xs text-slate-400 font-bold mt-2">Sẵn sàng hỗ trợ</div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-2 bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <h3 class="font-bold text-lg mb-4">Giao dịch gần nhất</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-sm text-left">
                                <thead class="text-xs text-slate-400 uppercase border-b">
                                    <tr><th class="py-2">Mã</th><th>Khách hàng</th><th>Gói / Dịch vụ</th><th class="text-right">Tổng tiền</th><th class="text-center">Trạng thái</th></tr>
                                </thead>
                                <tbody class="divide-y">
                                    ${db.tickets.slice(0, 5).map(t => `
                                        <tr>
                                            <td class="py-3 font-bold text-sunny-blue">${t.id}</td>
                                            <td class="font-medium">${t.customerName}</td>
                                            <td class="text-slate-500">${t.pkg} (x${t.qty})</td>
                                            <td class="text-right font-bold">${formatMoney(t.total)}</td>
                                            <td class="text-center"><span class="px-2.5 py-1 rounded-full text-xs font-bold ${t.status === 'Đã thanh toán' ? 'bg-emerald-100 text-emerald-700' : t.status === 'Đã hủy' ? 'bg-red-100 text-red-600' : 'bg-amber-100 text-amber-700'}">${t.status}</span></td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <div class="bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
                        <h3 class="font-bold text-lg mb-4">Sức chứa khu vui chơi</h3>
                        <div class="space-y-4">
                            ${db.zones.map(z => {
                                const pct = Math.min(100, Math.round((z.current / z.capacity) * 100));
                                return `
                                    <div>
                                        <div class="flex justify-between text-xs font-bold mb-1">
                                            <span>${z.name}</span><span>${z.current}/${z.capacity}</span>
                                        </div>
                                        <div class="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden">
                                            <div class="h-full bg-sunny-blue rounded-full" style="width:${pct}%"></div>
                                        </div>
                                    </div>
                                `;
                            }).join('')}
                        </div>
                    </div>
                </div>
            `;
        }

        function renderCustomers(el) {
            el.innerHTML = `
                <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-6">
                    <div class="flex flex-wrap gap-3 justify-between items-center mb-5">
                        <input oninput="filterTableRows('cust-tbody', this.value)" placeholder="Tìm tên hoặc SĐT..." class="px-4 py-2 rounded-xl border border-slate-200 text-sm outline-none focus:border-sunny-blue w-full sm:w-72">
                        <button onclick="openCustomerModal()" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-blue text-white font-bold text-sm cursor-pointer"><i class="fa-solid fa-plus mr-1"></i> Thêm khách hàng</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs text-slate-400 uppercase border-b">
                                <tr><th class="py-3">Mã KH</th><th>Họ tên</th><th>Số điện thoại</th><th>Email</th><th>Hạng</th><th class="text-right">Thao tác</th></tr>
                            </thead>
                            <tbody id="cust-tbody" class="divide-y">
                                ${db.customers.map(c => `
                                    <tr>
                                        <td class="py-3 font-bold text-sunny-blue">${c.id}</td>
                                        <td class="font-bold">${c.name}</td>
                                        <td>${c.phone}</td>
                                        <td class="text-slate-500">${c.email}</td>
                                        <td><span class="px-2.5 py-1 rounded-full text-xs font-bold bg-blue-50 text-sunny-blue">${c.type}</span></td>
                                        <td class="text-right space-x-2">
                                            <button onclick="openCustomerModal('${c.id}')" class="text-sunny-blue hover:underline font-bold cursor-pointer">Sửa</button>
                                            <button onclick="deleteItem('customers', '${c.id}')" class="text-red-500 hover:underline font-bold cursor-pointer">Xóa</button>
                                        </td>
                                    </tr>
                                `).join('')}
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        function openCustomerModal(id = null) {
            const c = id ? db.customers.find(x => x.id === id) : { name: '', phone: '', email: '', type: 'Thường' };
            openAdminModal(id ? 'Sửa khách hàng' : 'Thêm khách hàng', `
                <form onsubmit="saveCustomer(event, '${id || ''}')" class="space-y-4">
                    <div><label class="text-xs font-bold">Họ tên</label><input id="f-c-name" value="${c.name}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Số điện thoại</label><input id="f-c-phone" value="${c.phone}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Email</label><input id="f-c-email" value="${c.email}" class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Hạng thành viên</label>
                        <select id="f-c-type" class="w-full mt-1 px-3 py-2 border rounded-xl">
                            <option ${c.type==='Thường'?'selected':''}>Thường</option>
                            <option ${c.type==='Thành viên'?'selected':''}>Thành viên</option>
                            <option ${c.type==='VIP'?'selected':''}>VIP</option>
                        </select>
                    </div>
                    <button type="submit" class="w-full py-2.5 rounded-xl bg-sunny-blue text-white font-bold cursor-pointer">Lưu thông tin</button>
                </form>
            `);
        }

        function saveCustomer(e, id) {
            e.preventDefault();
            const obj = {
                id: id || 'KH' + String(Date.now()).slice(-4),
                name: document.getElementById('f-c-name').value.trim(),
                phone: document.getElementById('f-c-phone').value.trim(),
                email: document.getElementById('f-c-email').value.trim() || 'Chưa cập nhật',
                type: document.getElementById('f-c-type').value
            };
            if (id) db.customers = db.customers.map(x => x.id === id ? obj : x);
            else db.customers.unshift(obj);
            saveDB(); closeAdminModal(); renderAdminTab();
            showToast('Đã lưu thông tin khách hàng!');
        }

        function renderChildren(el) {
            el.innerHTML = `
                <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-6">
                    <div class="flex flex-wrap gap-3 justify-between items-center mb-5">
                        <input oninput="filterTableRows('kid-tbody', this.value)" placeholder="Tìm tên bé hoặc phụ huynh..." class="px-4 py-2 rounded-xl border border-slate-200 text-sm outline-none w-full sm:w-72">
                        <button onclick="openChildModal()" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-green text-white font-bold text-sm cursor-pointer"><i class="fa-solid fa-plus mr-1"></i> Thêm hồ sơ bé</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs text-slate-400 uppercase border-b">
                                <tr><th class="py-3">Mã</th><th>Tên bé</th><th>Tuổi</th><th>Phụ huynh</th><th>Khu chơi</th><th>Trạng thái</th><th class="text-right">Thao tác</th></tr>
                            </thead>
                            <tbody id="kid-tbody" class="divide-y">
                                ${db.children.map(ch => `
                                    <tr>
                                        <td class="py-3 font-bold text-sunny-blue">${ch.id}</td>
                                        <td class="font-bold">${ch.name}</td>
                                        <td>${ch.age}</td>
                                        <td>${ch.parentName}</td>
                                        <td>${ch.zone}</td>
                                        <td>
                                            <button onclick="toggleChildStatus('${ch.id}')" class="px-3 py-1 rounded-full text-xs font-bold cursor-pointer ${ch.status === 'Đang chơi' ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-600'}">
                                                ${ch.status} <i class="fa-solid fa-repeat ml-1"></i>
                                            </button>
                                        </td>
                                        <td class="text-right space-x-2">
                                            <button onclick="openChildModal('${ch.id}')" class="text-sunny-blue font-bold cursor-pointer">Sửa</button>
                                            <button onclick="deleteItem('children', '${ch.id}')" class="text-red-500 font-bold cursor-pointer">Xóa</button>
                                        </td>
                                    </tr>
                                `).join('')}
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        function toggleChildStatus(id) {
            const ch = db.children.find(x => x.id === id);
            ch.status = ch.status === 'Đang chơi' ? 'Đã về' : 'Đang chơi';
            saveDB(); renderAdminTab();
            showToast(`Đã cập nhật ${ch.name}: ${ch.status}`, 'info');
        }

        function openChildModal(id = null) {
            const ch = id ? db.children.find(x => x.id === id) : { name: '', age: 4, parentName: '', zone: db.zones[0].name, status: 'Đang chơi' };
            openAdminModal(id ? 'Sửa hồ sơ bé' : 'Thêm hồ sơ bé', `
                <form onsubmit="saveChild(event, '${id || ''}')" class="space-y-4">
                    <div><label class="text-xs font-bold">Tên bé</label><input id="f-k-name" value="${ch.name}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div class="grid grid-cols-2 gap-3">
                        <div><label class="text-xs font-bold">Tuổi</label><input type="number" id="f-k-age" value="${ch.age}" min="0" max="15" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                        <div><label class="text-xs font-bold">Phụ huynh</label><input id="f-k-parent" value="${ch.parentName}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    </div>
                    <div><label class="text-xs font-bold">Khu vui chơi</label>
                        <select id="f-k-zone" class="w-full mt-1 px-3 py-2 border rounded-xl">
                            ${db.zones.map(z => `<option ${ch.zone===z.name?'selected':''}>${z.name}</option>`).join('')}
                        </select>
                    </div>
                    <button type="submit" class="w-full py-2.5 rounded-xl bg-sunny-green text-white font-bold cursor-pointer">Lưu hồ sơ</button>
                </form>
            `);
        }

        function saveChild(e, id) {
            e.preventDefault();
            const existing = id ? db.children.find(x => x.id === id) : null;
            const obj = {
                id: id || 'BE' + String(Date.now()).slice(-4),
                name: document.getElementById('f-k-name').value.trim(),
                age: Number(document.getElementById('f-k-age').value),
                parentName: document.getElementById('f-k-parent').value.trim(),
                zone: document.getElementById('f-k-zone').value,
                status: existing ? existing.status : 'Đang chơi'
            };
            if (id) db.children = db.children.map(x => x.id === id ? obj : x);
            else db.children.unshift(obj);
            saveDB(); closeAdminModal(); renderAdminTab();
            showToast('Đã lưu hồ sơ bé!');
        }

        function renderStaff(el) {
            el.innerHTML = `
                <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-6">
                    <div class="flex flex-wrap gap-3 justify-between items-center mb-5">
                        <input oninput="filterTableRows('staff-tbody', this.value)" placeholder="Tìm nhân viên..." class="px-4 py-2 rounded-xl border border-slate-200 text-sm outline-none w-full sm:w-72">
                        <button onclick="openStaffModal()" class="btn-bounce px-4 py-2.5 rounded-xl bg-sunny-purple text-white font-bold text-sm cursor-pointer"><i class="fa-solid fa-plus mr-1"></i> Thêm nhân viên</button>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs text-slate-400 uppercase border-b">
                                <tr><th class="py-3">Mã NV</th><th>Họ tên</th><th>Vị trí</th><th>Ca trực</th><th>SĐT</th><th>Trạng thái</th><th class="text-right">Thao tác</th></tr>
                            </thead>
                            <tbody id="staff-tbody" class="divide-y">
                                ${db.staff.map(s => `
                                    <tr>
                                        <td class="py-3 font-bold text-sunny-purple">${s.id}</td>
                                        <td class="font-bold">${s.name}</td>
                                        <td>${s.role}</td>
                                        <td class="text-slate-500">${s.shift}</td>
                                        <td>${s.phone}</td>
                                        <td><span class="px-2.5 py-1 rounded-full text-xs font-bold ${s.status==='Đang trực'?'bg-emerald-100 text-emerald-700':'bg-amber-100 text-amber-700'}">${s.status}</span></td>
                                        <td class="text-right space-x-2">
                                            <button onclick="openStaffModal('${s.id}')" class="text-sunny-blue font-bold cursor-pointer">Sửa</button>
                                            <button onclick="deleteItem('staff', '${s.id}')" class="text-red-500 font-bold cursor-pointer">Xóa</button>
                                        </td>
                                    </tr>
                                `).join('')}
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        function openStaffModal(id = null) {
            const s = id ? db.staff.find(x => x.id === id) : { name: '', role: 'Giám sát an toàn', shift: 'Ca sáng (08:00 - 15:00)', phone: '', status: 'Đang trực' };
            openAdminModal(id ? 'Sửa nhân viên' : 'Thêm nhân viên', `
                <form onsubmit="saveStaff(event, '${id || ''}')" class="space-y-4">
                    <div><label class="text-xs font-bold">Họ tên</label><input id="f-s-name" value="${s.name}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Vị trí</label><input id="f-s-role" value="${s.role}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Ca trực</label><input id="f-s-shift" value="${s.shift}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Số điện thoại</label><input id="f-s-phone" value="${s.phone}" required class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                    <div><label class="text-xs font-bold">Trạng thái</label>
                        <select id="f-s-status" class="w-full mt-1 px-3 py-2 border rounded-xl">
                            <option ${s.status==='Đang trực'?'selected':''}>Đang trực</option>
                            <option ${s.status==='Nghỉ phép'?'selected':''}>Nghỉ phép</option>
                        </select>
                    </div>
                    <button type="submit" class="w-full py-2.5 rounded-xl bg-sunny-purple text-white font-bold cursor-pointer">Lưu nhân viên</button>
                </form>
            `);
        }

        function saveStaff(e, id) {
            e.preventDefault();
            const obj = {
                id: id || 'NV' + String(Date.now()).slice(-4),
                name: document.getElementById('f-s-name').value.trim(),
                role: document.getElementById('f-s-role').value.trim(),
                shift: document.getElementById('f-s-shift').value.trim(),
                phone: document.getElementById('f-s-phone').value.trim(),
                status: document.getElementById('f-s-status').value
            };
            if (id) db.staff = db.staff.map(x => x.id === id ? obj : x);
            else db.staff.unshift(obj);
            saveDB(); closeAdminModal(); renderAdminTab();
            showToast('Đã lưu thông tin nhân viên!');
        }

        function renderZones(el) {
            el.innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    ${db.zones.map(z => {
                        const fallbackUrl = z.fallback || `https://placehold.co/800x500/E7F1FF/2563EB?text=${encodeURIComponent(z.name)}`;
                        const imgUrl = z.image || fallbackUrl;
                        return `
                        <div class="bg-white rounded-3xl overflow-hidden shadow-sm border border-slate-100 flex flex-col">
                            <div class="relative h-40 overflow-hidden bg-slate-100">
                                <img src="${imgUrl}"
                                     alt="${z.name}"
                                     class="w-full h-full object-cover"
                                     onerror="this.onerror=null; this.src='${fallbackUrl}';">
                                <div class="absolute top-3 left-3 w-10 h-10 rounded-xl bg-white/95 text-sunny-blue flex items-center justify-center text-lg shadow-sm">
                                    <i class="fa-solid ${z.icon}"></i>
                                </div>
                                <div class="absolute top-3 right-3">
                                    <select onchange="updateZoneStatus('${z.id}', this.value)" class="text-xs font-bold px-3 py-1.5 rounded-xl border border-slate-200 bg-white/95 shadow-sm cursor-pointer">
                                        <option ${z.status==='Đang mở'?'selected':''}>Đang mở</option>
                                        <option ${z.status==='Đang khử khuẩn'?'selected':''}>Đang khử khuẩn</option>
                                        <option ${z.status==='Bảo trì'?'selected':''}>Bảo trì</option>
                                    </select>
                                </div>
                            </div>
                            <div class="p-5 flex flex-col flex-grow">
                                <h3 class="text-lg font-bold mb-1">${z.name}</h3>
                                <p class="text-xs text-slate-500 mb-4 flex-grow">${z.desc}</p>
                                <div class="flex items-center justify-between text-xs font-bold text-slate-600 pt-3 border-t">
                                    <span>Độ tuổi: ${z.age}</span>
                                    <span>Sức chứa: ${z.current}/${z.capacity}</span>
                                </div>
                            </div>
                        </div>
                    `;
                    }).join('')}
                </div>
            `;
        }

        function updateZoneStatus(id, status) {
            const z = db.zones.find(x => x.id === id);
            z.status = status;
            saveDB();
            showToast(`Đã đổi trạng thái "${z.name}" → ${status}`, 'info');
        }

        function renderTickets(el) {
            el.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="bg-white rounded-3xl p-6 shadow-sm border border-slate-100 h-fit">
                        <h3 class="font-bold text-lg mb-4"><i class="fa-solid fa-cash-register text-sunny-coral mr-2"></i>Lập hóa đơn bán vé & dịch vụ</h3>
                        <form onsubmit="createTicket(event)" class="space-y-4">
                            <div><label class="text-xs font-bold">Tên khách hàng</label><input id="pos-name" required placeholder="Nhập tên phụ huynh" class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                            <div><label class="text-xs font-bold">Số điện thoại</label><input id="pos-phone" required placeholder="09xx xxx xxx" class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                            <div><label class="text-xs font-bold">Loại vé / Dịch vụ</label>
                                <select id="pos-pkg" onchange="updatePosTotal()" class="w-full mt-1 px-3 py-2 border rounded-xl">
                                    ${Object.entries(ITEM_PRICES).map(([k, v]) => `<option value="${k}">${k} (${formatMoney(v)})</option>`).join('')}
                                </select>
                            </div>
                            <div><label class="text-xs font-bold">Số lượng</label><input type="number" id="pos-qty" min="1" value="1" oninput="updatePosTotal()" class="w-full mt-1 px-3 py-2 border rounded-xl"></div>
                            <div class="p-3 bg-blue-50 rounded-xl flex justify-between items-center font-bold">
                                <span>Tổng tiền:</span><span id="pos-total" class="text-xl text-sunny-coral">100.000đ</span>
                            </div>
                            <button type="submit" class="btn-bounce w-full py-3 rounded-xl bg-sunny-coral text-white font-bold cursor-pointer">Xuất hóa đơn & Thanh toán</button>
                        </form>
                    </div>

                    <div class="lg:col-span-2 bg-white rounded-3xl p-6 shadow-sm border border-slate-100">
                        <h3 class="font-bold text-lg mb-4">Danh sách hóa đơn</h3>
                        <div class="overflow-x-auto">
                            <table class="w-full text-sm text-left">
                                <thead class="text-xs text-slate-400 uppercase border-b">
                                    <tr><th class="py-2">Mã</th><th>Khách hàng</th><th>Gói / Dịch vụ</th><th class="text-right">Tổng</th><th>Trạng thái</th><th class="text-right">Thao tác</th></tr>
                                </thead>
                                <tbody class="divide-y">
                                    ${db.tickets.map(t => `
                                        <tr>
                                            <td class="py-3 font-bold text-sunny-blue">${t.id}</td>
                                            <td><div class="font-bold">${t.customerName}</div><div class="text-xs text-slate-400">${t.phone}</div></td>
                                            <td class="text-xs">${t.pkg} x${t.qty}</td>
                                            <td class="text-right font-bold">${formatMoney(t.total)}</td>
                                            <td><span class="px-2.5 py-1 rounded-full text-xs font-bold ${t.status==='Đã thanh toán'?'bg-emerald-100 text-emerald-700':t.status==='Đã hủy'?'bg-red-100 text-red-600':'bg-amber-100 text-amber-700'}">${t.status}</span></td>
                                            <td class="text-right space-x-2 whitespace-nowrap">
                                                ${t.status==='Chờ xác nhận'?`<button onclick="confirmTicket('${t.id}')" class="text-emerald-600 font-bold text-xs cursor-pointer">Duyệt</button>`:''}
                                                <button onclick="viewReceipt('${t.id}')" class="text-sunny-blue font-bold text-xs cursor-pointer">In</button>
                                                ${t.status!=='Đã hủy'?`<button onclick="cancelTicket('${t.id}')" class="text-red-500 font-bold text-xs cursor-pointer">Hủy</button>`:''}
                                            </td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        function updatePosTotal() {
            const pkg = document.getElementById('pos-pkg').value;
            const qty = parseInt(document.getElementById('pos-qty').value) || 1;
            const total = pkg.includes('Tiệc Sinh Nhật') ? ITEM_PRICES[pkg] : ITEM_PRICES[pkg] * qty;
            document.getElementById('pos-total').textContent = formatMoney(total);
        }

        function createTicket(e) {
            e.preventDefault();
            const pkg = document.getElementById('pos-pkg').value;
            const qty = parseInt(document.getElementById('pos-qty').value) || 1;
            const total = pkg.includes('Tiệc Sinh Nhật') ? ITEM_PRICES[pkg] : ITEM_PRICES[pkg] * qty;
            const t = {
                id: 'HD' + String(Date.now()).slice(-4),
                date: new Date().toISOString().split('T')[0],
                customerName: document.getElementById('pos-name').value.trim(),
                phone: document.getElementById('pos-phone').value.trim(),
                pkg, qty, total, status: 'Đã thanh toán'
            };
            db.tickets.unshift(t);
            saveDB(); renderAdminTab();
            showToast(`Đã xuất hóa đơn ${t.id}!`);
            viewReceipt(t.id);
        }

        function confirmTicket(id) {
            db.tickets.find(x => x.id === id).status = 'Đã thanh toán';
            saveDB(); renderAdminTab();
            showToast(`Đã xác nhận thanh toán ${id}!`);
        }

        function cancelTicket(id) {
            db.tickets.find(x => x.id === id).status = 'Đã hủy';
            saveDB(); renderAdminTab();
            showToast(`Đã hủy hóa đơn ${id}`, 'warning');
        }

        function viewReceipt(id) {
            const t = db.tickets.find(x => x.id === id);
            document.getElementById('receipt-details').innerHTML = `
                <div class="flex justify-between"><span>Mã hóa đơn:</span><strong>${t.id}</strong></div>
                <div class="flex justify-between"><span>Ngày:</span><span>${t.date}</span></div>
                <div class="flex justify-between"><span>Khách hàng:</span><strong>${t.customerName}</strong></div>
                <div class="flex justify-between"><span>SĐT:</span><span>${t.phone}</span></div>
                <div class="flex justify-between"><span>Dịch vụ:</span><span>${t.pkg}</span></div>
                <div class="flex justify-between"><span>Số lượng:</span><span>${t.qty}</span></div>
                <div class="flex justify-between text-base pt-2 border-t font-bold text-sunny-coral"><span>TỔNG CỘNG:</span><span>${formatMoney(t.total)}</span></div>
            `;
            document.getElementById('receipt-modal').classList.remove('modal-hidden');
        }
        function closeReceiptModal() { document.getElementById('receipt-modal').classList.add('modal-hidden'); }

        function deleteItem(collection, id) {
            db[collection] = db[collection].filter(x => x.id !== id);
            saveDB(); renderAdminTab();
            showToast('Đã xóa dữ liệu!', 'info');
        }

        function filterTableRows(tbodyId, query) {
            const q = query.toLowerCase();
            document.querySelectorAll(`#${tbodyId} tr`).forEach(tr => {
                tr.style.display = tr.textContent.toLowerCase().includes(q) ? '' : 'none';
            });
        }

        function openAdminModal(title, html) {
            document.getElementById('admin-modal-title').textContent = title;
            document.getElementById('admin-modal-body').innerHTML = html;
            document.getElementById('admin-modal').classList.remove('modal-hidden');
        }
        function closeAdminModal() { document.getElementById('admin-modal').classList.add('modal-hidden'); }

        // Init
        renderPublicZones();
    </script>
<script id="dang-nhap-admin">
(()=>{
  // Đổi tài khoản và mật khẩu tại đây
  const TK='admin', MK='sunny123', KEY='sunny_admin';
  const vaoAdmin=window.switchToAdmin;
  const box=document.createElement('div');
  box.style.cssText='position:fixed;inset:0;z-index:90;display:none;align-items:center;justify-content:center;padding:16px;background:rgba(30,27,105,.75)';
  box.innerHTML=`<form style="background:#fff;border-radius:24px;padding:28px;width:100%;max-width:340px;display:grid;gap:12px">
    <h3 style="font-size:22px;font-weight:700;text-align:center">Đăng nhập Admin</h3>
    <input name="tk" placeholder="Tài khoản" autocomplete="username" required style="border:2px solid #ddd;border-radius:12px;padding:10px">
    <input name="mk" type="password" placeholder="Mật khẩu" autocomplete="current-password" required style="border:2px solid #ddd;border-radius:12px;padding:10px">
    <p role="alert" style="color:#dc2626;font-size:14px;min-height:20px"></p>
    <button style="background:#2563EB;color:#fff;font-weight:700;border-radius:12px;padding:12px">Đăng nhập</button>
    <button type="button" data-huy style="color:#64748b">Hủy</button></form>`;
  document.body.appendChild(box);
  const form=box.querySelector('form'), loi=box.querySelector('p');
  let tab;
  window.switchToAdmin=(t='dashboard')=>{
    if(sessionStorage.getItem(KEY)) return vaoAdmin(t);
    tab=t; form.reset(); loi.textContent=''; box.style.display='flex'; form.tk.focus();
  };
  form.onsubmit=e=>{
    e.preventDefault();
    if(form.tk.value.trim()!==TK||form.mk.value!==MK){loi.textContent='Sai tài khoản hoặc mật khẩu.';return;}
    sessionStorage.setItem(KEY,'1'); box.style.display='none'; vaoAdmin(tab);
  };
  box.querySelector('[data-huy]').onclick=()=>box.style.display='none';
  const out=document.createElement('button');
  out.textContent='Đăng xuất';
  out.style.cssText='margin-left:auto;margin-right:12px;color:#dc2626;font-weight:700;font-size:14px';
  out.onclick=()=>{sessionStorage.removeItem(KEY);switchToPublic();};
  const head=document.querySelector('#admin-view main > header');
  head.insertBefore(out,head.lastElementChild);
})();
</script>
</body>
</html>
