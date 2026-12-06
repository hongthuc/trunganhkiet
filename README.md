<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Garage Ô Tô Trung Anh Kiệt | Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng - trunganhkiet.com</title>
    <meta name="description" content="Garage Ô Tô Trung Anh Kiệt - 281-283 Mai Chí Thọ, Phường Hoà Xuân, TP Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện - điện lạnh ô tô, cứu hộ 24/7. Hotline: 0971.770.550.">
    <meta name="keywords" content="Garage Ô Tô Trung Anh Kiệt, trunganhkiet.com, sửa chữa ô tô Đà Nẵng, bảo dưỡng ô tô Hòa Xuân, cứu hộ ô tô 24/7 Đà Nẵng">

    <!-- Thumbnail logo khi chia sẻ liên kết trang web (Open Graph & Zalo/Facebook) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://trunganhkiet.com/">
    <meta property="og:title" content="Garage Ô Tô Trung Anh Kiệt - trunganhkiet.com">
    <meta property="og:description" content="Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô & cứu hộ 24/7 tại 281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng. Hotline: 0971.770.550.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf">
    <meta property="og:image:alt" content="Logo Garage Ô Tô Trung Anh Kiệt">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình Tailwind & màu sắc đồng bộ theo nhận diện Garage Trung Anh Kiệt -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            red: '#C8102E',
                            redDark: '#9E0B22',
                            navy: '#0F1C2E',
                            navyLight: '#1B2D45',
                            gold: '#E5A00D',
                            bg: '#F4F6F9',
                            border: '#E2E8F0'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Khóa tràn viền ngang tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100vw;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Khung chuẩn Flatsome rộng 95% trên máy tính, gọn gàng trên điện thoại */
        .fl-container {
            width: 94%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .fl-container {
                width: 95%;
                max-width: 1840px;
            }
        }

        /* Banner 2 slide tự trượt chuẩn tỷ lệ 300x250 trên điện thoại và 1920x1000 trên máy tính */
        .hero-banner-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #0F1C2E;
        }
        .hero-banner-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250; /* Chuẩn tỷ lệ 300 x 250 px trên điện thoại */
        }
        @media (min-width: 768px) {
            .hero-banner-stage {
                aspect-ratio: 1920 / 1000; /* Chuẩn tỷ lệ 1920 x 1000 px trên máy tính */
            }
        }
        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
        }
        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Dropdown menu Flatsome mượt mà */
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
        }
        .nav-item-has-children:hover .nav-dropdown,
        .nav-item-has-children:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Ẩn thanh cuộn nhưng vẫn cho phép vuốt mượt nếu cần */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 16, 46, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }
        .btn-hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Tiêu đề mục Flatsome */
        .fl-section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .fl-section-title::after {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            bottom: 0;
            width: 56px;
            height: 3px;
            border-radius: 999px;
            background-color: #C8102E;
        }
        .fl-section-title-left::after {
            left: 0;
            transform: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER FLATSOME (KHÔNG CÓ THANH UXBUILDER, KHÔNG CÓ NÚT GỌI NGAY) ==================== -->
    <header id="top-header" class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
        <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm -->
        <div class="border-b border-slate-100">
            <div class="fl-container py-2.5 flex items-center justify-between gap-3">
                <!-- Logo chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                        data-drive-id="1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                        alt="Logo Garage Ô Tô Trung Anh Kiệt"
                        class="h-10 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded-lg"
                        onerror="handleDriveImgError(this, 'LOGO TAK')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight">TRUNG ANH KIỆT</span>
                        <span class="text-[11px] font-medium text-brand-red">Garage Ô Tô Đà Nẵng</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở hàng trên -->
                <form id="header-search-form" class="flex-1 max-w-md lg:max-w-lg mx-1 sm:mx-4" onsubmit="handleSearchSubmit(event)">
                    <div class="relative flex items-center w-full">
                        <input
                            id="header-search-input"
                            type="text"
                            placeholder="Tìm dịch vụ bảo dưỡng, động cơ, phanh, điện lạnh..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-11 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-red focus:bg-white transition"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm dịch vụ"
                            class="absolute right-1 top-1/2 -translate-y-1/2 h-7 sm:h-8 w-8 sm:w-9 rounded-full bg-brand-red hover:bg-brand-redDark text-white flex items-center justify-center transition"
                        >
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút mở menu trên điện thoại (không hiển thị trên máy tính) -->
                <button
                    id="mobile-menu-toggle"
                    type="button"
                    aria-label="Mở danh mục trang web"
                    onclick="toggleMobileMenu()"
                    class="lg:hidden h-9 w-9 rounded-lg border border-slate-300 text-brand-navy flex items-center justify-center hover:bg-slate-100 shrink-0"
                >
                    <i class="fa-solid fa-bars text-base"></i>
                </button>
            </div>
        </div>

        <!-- Hàng danh mục trên máy tính: Chữ gọn nhỏ, viết liền 1 hàng không xuống dòng từng tên danh mục -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-navy text-white">
            <div class="fl-container">
                <ul class="flex flex-wrap items-center justify-center gap-x-5 xl:gap-x-7 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition flex items-center gap-1.5">
                            <span>Trang chủ</span>
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition">
                            Giới thiệu
                        </a>
                    </li>
                    <li class="relative shrink-0 nav-item-has-children">
                        <a href="#dich-vu" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition flex items-center gap-1">
                            <span>Dịch vụ sửa chữa</span>
                            <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
                        </a>
                        <!-- Menu xổ xuống 5 hạng mục dịch vụ -->
                        <div class="nav-dropdown absolute left-0 top-full pt-2.5 w-72 z-50">
                            <ul class="bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 py-2 normal-case font-medium text-[13px]">
                                <li>
                                    <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-brand-red transition">
                                        Bảo dưỡng định kỳ
                                    </a>
                                </li>
                                <li>
                                    <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-brand-red transition">
                                        Sửa chữa Động cơ – Hộp số
                                    </a>
                                </li>
                                <li>
                                    <a href="#dich-vu" onclick="filterServices('gam-lai-phanh')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-brand-red transition">
                                        Sửa chữa Hệ thống Gầm – Lái – Phanh
                                    </a>
                                </li>
                                <li>
                                    <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-brand-red transition">
                                        Điện – Điện lạnh ô tô
                                    </a>
                                </li>
                                <li>
                                    <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-brand-red transition">
                                        Cứu hộ ô tô 24/7
                                    </a>
                                </li>
                            </ul>
                        </div>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition">
                            Bảng giá
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition">
                            Tin tức
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="whitespace-nowrap py-1.5 hover:text-brand-gold transition">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh gọn trên điện thoại (trượt ngang, không tràn viền) -->
        <div class="lg:hidden bg-brand-navy text-white border-t border-slate-700/40">
            <div class="flex items-center gap-3 overflow-x-auto no-scrollbar px-3 py-2 text-[11px] font-semibold uppercase tracking-wide">
                <a href="#trang-chu" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Trang chủ</a>
                <a href="#gioi-thieu" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Giới thiệu</a>
                <a href="#dich-vu" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Dịch vụ sửa chữa</a>
                <a href="#bang-gia" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap shrink-0 px-2 py-1 rounded-md hover:bg-white/10">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- Menu trượt đầy đủ trên điện thoại (khi bấm nút 3 gạch) -->
    <div id="mobile-drawer-overlay" onclick="toggleMobileMenu()" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-72 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="p-4 border-b border-slate-200 flex items-center justify-between bg-brand-navy text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục trang web</span>
            <button type="button" onclick="toggleMobileMenu()" aria-label="Đóng menu" class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="p-4 overflow-y-auto flex-1">
            <ul class="space-y-1 text-sm font-semibold text-slate-800">
                <li><a href="#trang-chu" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100">Trang chủ</a></li>
                <li><a href="#gioi-thieu" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100">Giới thiệu</a></li>
                <li>
                    <a href="#dich-vu" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100 text-brand-red">Dịch vụ sửa chữa</a>
                    <ul class="pl-4 mt-1 space-y-1 text-xs font-medium text-slate-600 border-l-2 border-slate-200 ml-3">
                        <li><a href="#dich-vu" onclick="filterServices('bao-duong'); toggleMobileMenu();" class="block py-1.5 hover:text-brand-red">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dong-co'); toggleMobileMenu();" class="block py-1.5 hover:text-brand-red">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('gam-lai-phanh'); toggleMobileMenu();" class="block py-1.5 hover:text-brand-red">Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dien-lanh'); toggleMobileMenu();" class="block py-1.5 hover:text-brand-red">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cuu-ho'); toggleMobileMenu();" class="block py-1.5 hover:text-brand-red">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </li>
                <li><a href="#bang-gia" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100">Bảng giá</a></li>
                <li><a href="#tin-tuc" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100">Tin tức</a></li>
                <li><a href="#lien-he" onclick="toggleMobileMenu()" class="block px-3 py-2.5 rounded-lg hover:bg-slate-100">Liên hệ</a></li>
            </ul>
            <div class="mt-6 pt-4 border-t border-slate-200 text-xs text-slate-600 space-y-2">
                <p><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>281-283 Mai Chí Thọ, Hoà Xuân, TP Đà Nẵng</p>
                <p><i class="fa-solid fa-phone text-brand-red mr-1.5"></i>Hotline: 0971.770.550</p>
                <p><i class="fa-solid fa-globe text-brand-red mr-1.5"></i>trunganhkiet.com</p>
            </div>
        </div>
    </aside>

    <!-- ==================== 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (1920x1000 DESKTOP / 300x250 MOBILE) ==================== -->
    <section id="trang-chu" class="w-full bg-brand-navy">
        <div class="hero-banner-wrapper" onmouseenter="pauseHeroAuto()" onmouseleave="resumeHeroAuto()">
            <div class="hero-banner-stage">

                <!-- Banner Slide 1 -->
                <div class="hero-slide active" data-slide="0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1KlZFKwZw2WydFIYR5Tr8pKOQeV8Nzgkw"
                        data-drive-id="1KlZFKwZw2WydFIYR5Tr8pKOQeV8Nzgkw"
                        alt="Garage Ô Tô Trung Anh Kiệt Đà Nẵng"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'GARAGE O TO TRUNG ANH KIET')"
                    >
                    <!-- Lớp phủ tối đảm bảo chữ luôn nổi bật và rõ nét -->
                    <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/90 via-brand-navy/70 to-brand-navy/40"></div>

                    <!-- Khung nội dung cách xa viền ảnh banner tuyệt đối, không bị thiếu chữ -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                        <div class="w-full px-9 sm:px-14 md:px-20 lg:px-28 py-7 sm:py-10 md:py-14">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl text-center md:text-left">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                                    TRUNGANHKIET.COM • ĐÀ NẴNG
                                </p>
                                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight mb-2 md:mb-4">
                                    GARAGE Ô TÔ TRUNG ANH KIỆT
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug md:leading-relaxed mb-3.5 md:mb-7 max-w-xl mx-auto md:mx-0">
                                    Chuyên bảo dưỡng định kỳ, đại tu động cơ – hộp số, gầm – lái – phanh, điện – điện lạnh ô tô chuẩn kỹ thuật tại 281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2.5 md:gap-4">
                                    <a href="#bao-gia" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-semibold text-[11px] sm:text-sm md:text-base transition shadow-lg">
                                        Nhận báo giá ngay
                                    </a>
                                    <a href="#dich-vu" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-sm md:text-base transition">
                                        Xem dịch vụ
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Banner Slide 2 -->
                <div class="hero-slide" data-slide="1">
                    <img
                        src="https://lh3.googleusercontent.com/d/1kauAD8qXCUmUl97EoyednPLYT1PjFN7l"
                        data-drive-id="1kauAD8qXCUmUl97EoyednPLYT1PjFN7l"
                        alt="Cứu hộ ô tô 24/7 và sửa chữa chuyên sâu Trung Anh Kiệt"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'SUA CHUA & CUU HO 24/7')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-brand-navy/90 via-brand-navy/70 to-brand-navy/40"></div>

                    <!-- Khung nội dung cách xa viền ảnh banner tuyệt đối, không bị thiếu chữ -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                        <div class="w-full px-9 sm:px-14 md:px-20 lg:px-28 py-7 sm:py-10 md:py-14">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl text-center md:text-left">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold mb-1.5 md:mb-3">
                                    CHẨN ĐOÁN CHUYÊN SÂU • CỨU HỘ 24/7
                                </p>
                                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight mb-2 md:mb-4">
                                    CHĂM SÓC XẾ YÊU TOÀN DIỆN & MINH BẠCH
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug md:leading-relaxed mb-3.5 md:mb-7 max-w-xl mx-auto md:mx-0">
                                    Đội ngũ kỹ thuật viên giàu kinh nghiệm, thiết bị đọc lỗi hiện đại, phụ tùng chính hãng và cứu hộ tận nơi nhanh chóng qua Hotline 0971.770.550.
                                </p>
                                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2.5 md:gap-4">
                                    <a href="tel:0971770550" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-semibold text-[11px] sm:text-sm md:text-base transition shadow-lg">
                                        Hotline: 0971.770.550
                                    </a>
                                    <a href="#bang-gia" class="px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-sm md:text-base transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút chuyển slide trái / phải nằm gọn ở mép ngoài, không che chữ -->
                <button
                    type="button"
                    onclick="prevHeroSlide()"
                    aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-3 md:left-5 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
                >
                    <i class="fa-solid fa-chevron-left text-xs md:text-base"></i>
                </button>
                <button
                    type="button"
                    onclick="nextHeroSlide()"
                    aria-label="Banner tiếp theo"
                    class="absolute right-1.5 sm:right-3 md:right-5 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
                >
                    <i class="fa-solid fa-chevron-right text-xs md:text-base"></i>
                </button>

                <!-- Chấm chỉ báo 2 banner -->
                <div class="absolute bottom-2 sm:bottom-3 md:bottom-5 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                    <button type="button" onclick="goHeroSlide(0)" aria-label="Slide 1" class="hero-dot w-6 h-2 rounded-full bg-brand-red transition-all"></button>
                    <button type="button" onclick="goHeroSlide(1)" aria-label="Slide 2" class="hero-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== 4 CAM KẾT CỐT LÕI (PHONG CÁCH FLATSOME ICON BOX) ==================== -->
    <section class="py-6 sm:py-8 bg-brand-bg border-b border-slate-200">
        <div class="fl-container">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5">
                <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3 shadow-sm">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-red-50 text-brand-red flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-truck-medical text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ 24/7</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh tại Đà Nẵng</p>
                    </div>
                </div>
                <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3 shadow-sm">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-red-50 text-brand-red flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-shield-halved text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Phụ tùng chính hãng</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Nguồn gốc rõ ràng, bảo hành chuẩn</p>
                    </div>
                </div>
                <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3 shadow-sm">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-red-50 text-brand-red flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-screwdriver-wrench text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên giỏi</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Bắt đúng bệnh, xử lý dứt điểm</p>
                    </div>
                </div>
                <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-3 shadow-sm">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-red-50 text-brand-red flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-file-invoice-dollar text-lg"></i>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Báo giá minh bạch</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Duyệt chi phí rõ ràng trước khi làm</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== GIỚI THIỆU GARAGE Ô TÔ TRUNG ANH KIỆT ==================== -->
    <section id="gioi-thieu" class="py-10 sm:py-14 bg-white">
        <div class="fl-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-7 lg:gap-10 items-center">
                <div class="lg:col-span-6">
                    <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100">
                        <img
                            src="https://lh3.googleusercontent.com/d/1IgpPj5vsNz9-5igYYGTyj4A7PeYCcR80"
                            data-drive-id="1IgpPj5vsNz9-5igYYGTyj4A7PeYCcR80"
                            alt="Xưởng sửa chữa Garage Ô Tô Trung Anh Kiệt tại 281-283 Mai Chí Thọ Đà Nẵng"
                            class="w-full aspect-[16/10] object-cover"
                            onerror="handleDriveImgError(this, 'GARAGE O TO TRUNG ANH KIET')"
                        >
                    </div>
                </div>
                <div class="lg:col-span-6">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">Về chúng tôi</p>
                    <h2 class="fl-section-title fl-section-title-left text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mb-4">
                        Garage Ô Tô Trung Anh Kiệt – Địa Chỉ Tin Cậy Tại Đà Nẵng
                    </h2>
                    <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-4">
                        Tọa lạc tại vị trí mặt tiền rộng rãi <strong>281-283 Mai Chí Thọ, Phường Hoà Xuân, TP Đà Nẵng</strong>, <strong>Garage Ô Tô Trung Anh Kiệt</strong> là đơn vị chuyên sửa chữa, bảo dưỡng tổng thể và thay thế phụ tùng cho các dòng xe du lịch từ phổ thông đến cao cấp (Toyota, Hyundai, Kia, Mazda, Ford, Honda, Mitsubishi, Mercedes-Benz, BMW...).
                    </p>
                    <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-5">
                        Với trang bị hệ thống cầu nâng hiện đại, máy chẩn đoán lỗi chuyên hãng OBD-II / ECU cùng đội ngũ kỹ thuật viên tận tâm, Trung Anh Kiệt cam kết kiểm tra kỹ lưỡng, báo giá trung thực trước khi thực hiện và bảo hành chu đáo cho từng hạng mục.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6 text-sm text-slate-700">
                        <div class="flex items-center gap-2.5 bg-slate-50 rounded-xl p-3 border border-slate-200">
                            <i class="fa-solid fa-check-circle text-brand-red"></i>
                            <span>Kiểm tra tổng quát miễn phí</span>
                        </div>
                        <div class="flex items-center gap-2.5 bg-slate-50 rounded-xl p-3 border border-slate-200">
                            <i class="fa-solid fa-check-circle text-brand-red"></i>
                            <span>Máy đọc lỗi chẩn đoán chuyên dụng</span>
                        </div>
                        <div class="flex items-center gap-2.5 bg-slate-50 rounded-xl p-3 border border-slate-200">
                            <i class="fa-solid fa-check-circle text-brand-red"></i>
                            <span>Phụ tùng & dầu nhớt chính hãng</span>
                        </div>
                        <div class="flex items-center gap-2.5 bg-slate-50 rounded-xl p-3 border border-slate-200">
                            <i class="fa-solid fa-check-circle text-brand-red"></i>
                            <span>Giao xe đúng hẹn, đúng cam kết</span>
                        </div>
                    </div>
                    <div class="flex flex-wrap items-center gap-3">
                        <a href="#bao-gia" class="px-5 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redDark text-white text-sm font-semibold transition">
                            Đặt lịch bảo dưỡng
                        </a>
                        <a href="#hinh-anh-gara" class="px-5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-brand-navy text-sm font-semibold transition">
                            Xem hình ảnh xưởng
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== DỊCH VỤ SỬA CHỮA & GÓI SẢN PHẨM (2 CỘT TRÊN ĐIỆN THOẠI, KHÔNG NHÃN DÁN) ==================== -->
    <section id="dich-vu" class="py-10 sm:py-14 bg-brand-bg">
        <div class="fl-container">
            <div class="text-center max-w-2xl mx-auto mb-6 sm:mb-8">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Dịch vụ sửa chữa</p>
                <h2 class="fl-section-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy">
                    Danh Mục Dịch Vụ & Gói Bảo Dưỡng
                </h2>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Chọn nhóm dịch vụ bên dưới để xem chi tiết các hạng mục bảo dưỡng, sửa chữa và cứu hộ tại Garage Ô Tô Trung Anh Kiệt.
                </p>
            </div>

            <!-- Thanh lọc danh mục trang chủ chữ nhỏ gọn, viết liền không vỡ dòng trong tên danh mục -->
            <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                <button type="button" onclick="filterServices('all')" data-cat="all" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-brand-red text-white border border-brand-red transition">
                    Tất cả dịch vụ
                </button>
                <button type="button" onclick="filterServices('bao-duong')" data-cat="bao-duong" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition">
                    Bảo dưỡng định kỳ
                </button>
                <button type="button" onclick="filterServices('dong-co')" data-cat="dong-co" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition">
                    Động cơ – Hộp số
                </button>
                <button type="button" onclick="filterServices('gam-lai-phanh')" data-cat="gam-lai-phanh" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition">
                    Gầm – Lái – Phanh
                </button>
                <button type="button" onclick="filterServices('dien-lanh')" data-cat="dien-lanh" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition">
                    Điện – Điện lạnh ô tô
                </button>
                <button type="button" onclick="filterServices('cuu-ho')" data-cat="cuu-ho" class="service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition">
                    Cứu hộ ô tô 24/7
                </button>
            </div>

            <!-- Thông báo kết quả tìm kiếm (nếu người dùng tìm từ khóa) -->
            <div id="search-feedback" class="hidden mb-5 bg-white border border-slate-200 rounded-xl px-4 py-3 flex items-center justify-between gap-3 text-xs sm:text-sm">
                <span id="search-feedback-text" class="text-slate-700 font-medium"></span>
                <button type="button" onclick="resetSearch()" class="text-brand-red font-semibold hover:underline shrink-0">Xem tất cả</button>
            </div>

            <!-- Lưới sản phẩm / dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 4-5 cột trên máy tính -->
            <div id="services-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 sm:gap-4 md:gap-5">
                <!-- Render tự động bằng JS từ dữ liệu thật -->
            </div>
        </div>
    </section>

    <!-- ==================== BẢNG GIÁ DỊCH VỤ THAM KHẢO ==================== -->
    <section id="bang-gia" class="py-10 sm:py-14 bg-white">
        <div class="fl-container">
            <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Minh bạch chi phí</p>
                <h2 class="fl-section-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy">
                    Bảng Giá Dịch Vụ Tham Khảo
                </h2>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Chi phí thực tế phụ thuộc vào dòng xe và vật tư thay thế. Trung Anh Kiệt luôn kiểm tra và gửi báo giá chi tiết để khách hàng duyệt trước khi tiến hành.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
                <!-- Gói 1 -->
                <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-5 flex flex-col justify-between">
                    <div>
                        <h3 class="text-base font-bold text-brand-navy pb-3 border-b border-slate-200">
                            1. Bảo dưỡng định kỳ theo cấp
                        </h3>
                        <ul class="mt-3.5 space-y-2.5 text-xs sm:text-sm text-slate-700">
                            <li class="flex justify-between gap-2">
                                <span>Bảo dưỡng cấp nhỏ (5.000 km)</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 650.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Bảo dưỡng cấp trung (10.000 km)</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 1.150.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Bảo dưỡng cấp lớn (40.000 km)</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 2.800.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Thay lọc nhớt, lọc gió động cơ/điều hòa</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Theo dòng xe</span>
                            </li>
                        </ul>
                    </div>
                    <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="mt-5 w-full py-2.5 rounded-xl bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-semibold transition">
                        Yêu cầu báo giá chi tiết
                    </button>
                </div>

                <!-- Gói 2 -->
                <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-5 flex flex-col justify-between">
                    <div>
                        <h3 class="text-base font-bold text-brand-navy pb-3 border-b border-slate-200">
                            2. Động cơ – Hộp số & Gầm – Lái – Phanh
                        </h3>
                        <ul class="mt-3.5 space-y-2.5 text-xs sm:text-sm text-slate-700">
                            <li class="flex justify-between gap-2">
                                <span>Bảo dưỡng & vệ sinh phanh 4 bánh</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Cân chỉnh thước lái, kiểm tra rô-tuyn</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 400.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Thay phuộc giảm xóc, cao su chân máy</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Liên hệ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Đại tu động cơ, hộp số tự động/số sàn</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</span>
                            </li>
                        </ul>
                    </div>
                    <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="mt-5 w-full py-2.5 rounded-xl bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-semibold transition">
                        Yêu cầu báo giá chi tiết
                    </button>
                </div>

                <!-- Gói 3 -->
                <div class="rounded-2xl border border-slate-200 bg-slate-50/70 p-5 flex flex-col justify-between md:col-span-2 lg:col-span-1">
                    <div>
                        <h3 class="text-base font-bold text-brand-navy pb-3 border-b border-slate-200">
                            3. Điện – Điện lạnh & Cứu hộ 24/7
                        </h3>
                        <ul class="mt-3.5 space-y-2.5 text-xs sm:text-sm text-slate-700">
                            <li class="flex justify-between gap-2">
                                <span>Đọc lỗi ECU bằng máy chuyên dụng</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Miễn phí khi sửa</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Vệ sinh dàn lạnh & bơm gas điều hòa</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Sửa củ đề, máy phát điện, hệ thống điện</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</span>
                            </li>
                            <li class="flex justify-between gap-2">
                                <span>Cứu hộ kích bình, thay lốp, cẩu kéo 24/7</span>
                                <span class="font-bold text-brand-red whitespace-nowrap">Từ 200.000đ</span>
                            </li>
                        </ul>
                    </div>
                    <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="mt-5 w-full py-2.5 rounded-xl bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-semibold transition">
                        Yêu cầu báo giá chi tiết
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== HÌNH ẢNH THỰC TẾ TẠI GARA ==================== -->
    <section id="hinh-anh-gara" class="py-10 sm:py-14 bg-brand-bg">
        <div class="fl-container">
            <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Hoạt động hàng ngày</p>
                <h2 class="fl-section-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy">
                    Hình Ảnh Thực Tế Tại Garage Ô Tô Trung Anh Kiệt
                </h2>
                <p class="text-xs sm:text-sm text-slate-600 mt-3">
                    Không gian xưởng rộng rãi, quy trình sửa chữa chuyên nghiệp được ghi lại trực tiếp tại 281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng.
                </p>
            </div>

            <!-- Lưới ảnh thực tế 2 cột điện thoại / 3 cột máy tính -->
            <div id="gallery-grid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4">
                <!-- Render 9 ảnh thực tế tại gara -->
            </div>
        </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="py-10 sm:py-14 bg-white">
        <div class="fl-container">
            <div class="text-center max-w-2xl mx-auto mb-6 sm:mb-8">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Kiến thức ô tô</p>
                <h2 class="fl-section-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy">
                    Tin Tức & Cẩm Nang Chăm Sóc Xe
                </h2>
            </div>

            <!-- Danh mục bài viết trang chủ chữ nhỏ gọn -->
            <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                <button type="button" onclick="filterPosts('all')" data-post-cat="all" class="post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-brand-navy text-white border border-brand-navy transition">
                    Tất cả bài viết
                </button>
                <button type="button" onclick="filterPosts('bao-duong')" data-post-cat="bao-duong" class="post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy transition">
                    Kinh nghiệm bảo dưỡng
                </button>
                <button type="button" onclick="filterPosts('ky-thuat')" data-post-cat="ky-thuat" class="post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy transition">
                    Kỹ thuật động cơ – gầm
                </button>
                <button type="button" onclick="filterPosts('an-toan')" data-post-cat="an-toan" class="post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy transition">
                    Điện lạnh & An toàn lái xe
                </button>
            </div>

            <!-- Lưới bài viết: 1 cột nhỏ hoặc 3 cột máy tính, đầy đủ nội dung không cắt mất chữ -->
            <div id="news-grid" class="grid grid-cols-1 md:grid-cols-3 gap-5">
                <!-- Render bài viết từ JS -->
            </div>
        </div>
    </section>

    <!-- ==================== FORM YÊU CẦU BÁO GIÁ & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ==================== -->
    <section id="bao-gia" class="py-10 sm:py-14 bg-brand-bg border-t border-slate-200">
        <div class="fl-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-start">

                <!-- Form Yêu Cầu & Báo Giá Trang Chủ -->
                <div class="lg:col-span-7 bg-white rounded-2xl p-5 sm:p-7 border border-slate-200 shadow-sm">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Tư vấn nhanh 24/7</p>
                    <h2 class="fl-section-title fl-section-title-left text-xl sm:text-2xl font-extrabold text-brand-navy mb-4">
                        Gửi Yêu Cầu Sửa Chữa & Nhận Báo Giá
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mb-5">
                        Điền thông tin dòng xe và tình trạng gặp phải, kỹ thuật viên Garage Ô Tô Trung Anh Kiệt sẽ liên hệ tư vấn và báo giá nhanh nhất trong 15 phút.
                    </p>

                    <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Họ và tên *</label>
                                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-brand-red">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1.5">Số điện thoại / Zalo *</label>
                                <input id="q-phone" type="tel" required placeholder="VD: 0971 770 550" class="w-full h-10 px-3.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-brand-red">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label for="q-car" class="block text-xs font-semibold text-slate-700 mb-1.5">Dòng xe & Đời xe</label>
                                <input id="q-car" type="text" placeholder="VD: Mazda CX-5 2021, Toyota Vios..." class="w-full h-10 px-3.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-brand-red">
                            </div>
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1.5">Dịch vụ cần hỗ trợ *</label>
                                <select id="q-service" required class="w-full h-10 px-3 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:border-brand-red">
                                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                    <option value="Tư vấn dịch vụ khác">Tư vấn dịch vụ khác</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1.5">Mô tả tình trạng xe hoặc yêu cầu thêm</label>
                            <textarea id="q-note" rows="3" placeholder="VD: Xe đến mốc 10.000km cần thay nhớt, kiểm tra điều hòa kém mát hoặc kêu gầm..." class="w-full p-3.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:border-brand-red"></textarea>
                        </div>

                        <div class="flex flex-wrap items-center gap-3 pt-1">
                            <button type="submit" class="px-6 py-3 rounded-xl bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition shadow-sm">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                            </button>
                            <a href="https://zalo.me/0971770550" target="_blank" rel="noopener noreferrer" class="px-5 py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold transition">
                                Nhắn trực tiếp qua Zalo
                            </a>
                        </div>
                    </form>
                </div>

                <!-- Fanpage Facebook nhúng trực tiếp ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-2xl p-5 sm:p-7 border border-slate-200 shadow-sm">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Kết nối mạng xã hội</p>
                    <h2 class="fl-section-title fl-section-title-left text-xl sm:text-2xl font-extrabold text-brand-navy mb-4">
                        Fanpage Garage Ô Tô Trung Anh Kiệt
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-600 mb-4">
                        Theo dõi Fanpage chính thức để cập nhật hình ảnh sửa chữa thực tế hàng ngày và các chương trình ưu đãi bảo dưỡng mới nhất.
                    </p>

                    <!-- Thẻ Fanpage trực quan luôn đẹp trên mọi trình duyệt + iframe Facebook Page Plugin -->
                    <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
                        <div class="relative h-32 w-full bg-brand-navy overflow-hidden">
                            <img
                                src="https://lh3.googleusercontent.com/d/1KlZFKwZw2WydFIYR5Tr8pKOQeV8Nzgkw"
                                data-drive-id="1KlZFKwZw2WydFIYR5Tr8pKOQeV8Nzgkw"
                                alt="Ảnh bìa Fanpage Garage Ô Tô Trung Anh Kiệt"
                                class="w-full h-full object-cover opacity-55"
                                onerror="handleDriveImgError(this, 'FANPAGE TRUNG ANH KIET')"
                            >
                            <div class="absolute inset-0 bg-gradient-to-t from-black/75 to-transparent p-3.5 flex items-end gap-3">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                                    data-drive-id="1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                                    alt="Avatar Fanpage Trung Anh Kiệt"
                                    class="w-12 h-12 rounded-lg bg-white p-1 object-contain border border-white/80 shrink-0"
                                    onerror="handleDriveImgError(this, 'TAK')"
                                >
                                <div class="min-w-0">
                                    <h3 class="text-white font-bold text-sm leading-tight truncate">Garage Ô Tô Trung Anh Kiệt</h3>
                                    <p class="text-slate-200 text-xs mt-0.5">281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng</p>
                                </div>
                            </div>
                        </div>

                        <!-- Nhúng Facebook Page Plugin chuẩn -->
                        <div class="w-full bg-white flex justify-center overflow-hidden">
                            <iframe
                                title="Fanpage Facebook Garage Ô Tô Trung Anh Kiệt"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100063707483572&tabs=timeline&width=360&height=260&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[260px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                            ></iframe>
                        </div>

                        <div class="p-3.5 bg-slate-50 border-t border-slate-200 flex items-center justify-between gap-2">
                            <span class="text-xs text-slate-600 font-medium">Cập nhật liên tục tại Facebook</span>
                            <a
                                href="https://www.facebook.com/profile.php?id=100063707483572"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition shrink-0"
                            >
                                <i class="fa-brands fa-facebook"></i>
                                <span>Truy cập Fanpage</span>
                            </a>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- ==================== BẢN ĐỒ GOOGLE MAPS NGOÀI TRANG CHỦ & THÔNG TIN LIÊN HỆ ==================== -->
    <section id="lien-he" class="py-10 sm:py-14 bg-white">
        <div class="fl-container">
            <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">Chỉ đường đến xưởng</p>
                <h2 class="fl-section-title text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy">
                    Vị Trí Google Maps & Liên Hệ
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Thông tin liên hệ -->
                <div class="lg:col-span-5 bg-brand-navy text-white rounded-2xl p-6 sm:p-7 flex flex-col justify-between">
                    <div>
                        <h3 class="text-lg sm:text-xl font-bold mb-4 text-white">Garage Ô Tô Trung Anh Kiệt</h3>
                        <ul class="space-y-4 text-sm text-slate-200">
                            <li class="flex items-start gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-location-dot"></i>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Địa chỉ xưởng</p>
                                    <p class="font-semibold text-white">281-283 Mai Chí Thọ, Phường Hoà Xuân, TP Đà Nẵng</p>
                                </div>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-phone-volume"></i>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Hotline & Cứu hộ 24/7</p>
                                    <a href="tel:0971770550" class="font-bold text-base text-white hover:text-brand-gold transition">0971.770.550</a>
                                </div>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-clock"></i>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Giờ mở cửa</p>
                                    <p class="font-semibold text-white">07:30 – 18:00 (Thứ 2 – Chủ Nhật)</p>
                                </div>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="w-9 h-9 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                                    <i class="fa-solid fa-globe"></i>
                                </span>
                                <div>
                                    <p class="text-xs text-slate-400">Website chính thức</p>
                                    <p class="font-semibold text-white">trunganhkiet.com</p>
                                </div>
                            </li>
                        </ul>
                    </div>

                    <div class="mt-6 pt-5 border-t border-white/15 flex flex-wrap gap-2.5">
                        <a
                            href="https://www.google.com/maps/search/?api=1&query=Garage+%C3%94+T%C3%B4+Trung+Anh+Ki%E1%BB%87t+281-283+Mai+Ch%C3%AD+Th%E1%BB%8D+H%C3%B2a+Xu%C3%A2n+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="flex-1 text-center px-4 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-semibold transition"
                        >
                            <i class="fa-solid fa-diamond-turn-right mr-1.5"></i>Mở chỉ đường Maps
                        </a>
                        <a
                            href="tel:0971770550"
                            class="flex-1 text-center px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs sm:text-sm font-semibold transition"
                        >
                            <i class="fa-solid fa-phone mr-1.5"></i>Gọi 0971.770.550
                        </a>
                    </div>
                </div>

                <!-- Ảnh / Bản đồ Google Maps nhúng trực tiếp ngoài trang chủ -->
                <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-sm min-h-[300px] sm:min-h-[360px] bg-slate-100">
                    <iframe
                        title="Bản đồ Google Maps Garage Ô Tô Trung Anh Kiệt - 281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng"
                        src="https://maps.google.com/maps?q=281-283%20Mai%20Ch%C3%AD%20Th%E1%BB%8D,%20H%C3%B2a%20Xu%C3%A2n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                        class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0"
                        loading="lazy"
                        referrerpolicy="no-referrer-when-downgrade"
                    ></iframe>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== FOOTER FLATSOME ==================== -->
    <footer class="bg-brand-navy text-slate-300 border-t border-slate-800">
        <div class="fl-container py-10 sm:py-12">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Cột 1: Logo & Giới thiệu -->
                <div>
                    <div class="flex items-center gap-2.5 mb-3.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                            data-drive-id="1oHlRBqDLJ-I-HF8kgiQlTAitmDRPGXQf"
                            alt="Logo Garage Ô Tô Trung Anh Kiệt"
                            class="h-10 w-auto max-w-[120px] object-contain bg-white rounded-lg p-1"
                            onerror="handleDriveImgError(this, 'TAK')"
                        >
                        <div>
                            <p class="text-sm font-extrabold text-white leading-tight">TRUNG ANH KIỆT</p>
                            <p class="text-[11px] text-brand-gold">trunganhkiet.com</p>
                        </div>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-400 leading-relaxed">
                        Trung tâm sửa chữa, bảo dưỡng và cứu hộ ô tô chuyên nghiệp tại Hoà Xuân, TP Đà Nẵng. Cam kết chất lượng, phụ tùng chính hãng và giá cả minh bạch.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ sửa chữa -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">Dịch vụ sửa chữa</h4>
                    <ul class="space-y-2 text-xs sm:text-sm">
                        <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-brand-gold transition">Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-brand-gold transition">Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('gam-lai-phanh')" class="hover:text-brand-gold transition">Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-brand-gold transition">Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-brand-gold transition">Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục trang web -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">Danh mục</h4>
                    <ul class="space-y-2 text-xs sm:text-sm">
                        <li><a href="#trang-chu" class="hover:text-brand-gold transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-brand-gold transition">Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-brand-gold transition">Tin tức & Cẩm nang</a></li>
                        <li><a href="#lien-he" class="hover:text-brand-gold transition">Liên hệ & Chỉ đường</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs sm:text-sm">
                        <li class="flex items-start gap-2">
                            <i class="fa-solid fa-location-dot text-brand-red mt-1"></i>
                            <span>281-283 Mai Chí Thọ, Phường Hoà Xuân, TP Đà Nẵng</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-phone text-brand-red"></i>
                            <a href="tel:0971770550" class="font-semibold text-white hover:text-brand-gold">0971.770.550</a>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-solid fa-globe text-brand-red"></i>
                            <span>trunganhkiet.com</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-brand-red"></i>
                            <a href="https://www.facebook.com/profile.php?id=100063707483572" target="_blank" rel="noopener noreferrer" class="hover:text-brand-gold">Fanpage Garage Ô Tô Trung Anh Kiệt</a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="border-t border-slate-800 bg-slate-950/50">
            <div class="fl-container py-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
                <p>© 2026 Garage Ô Tô Trung Anh Kiệt (trunganhkiet.com). Bảo lưu mọi quyền.</p>
                <p>281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng • Hotline: 0971.770.550</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MOBILE & DESKTOP) ==================== -->
    <div class="fixed right-3 sm:right-5 bottom-4 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo nổi -->
        <a
            href="https://zalo.me/0971770550"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo Garage Trung Anh Kiệt"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden md:inline text-xs font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook nổi -->
        <a
            href="https://www.facebook.com/profile.php?id=100063707483572"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Fanpage Facebook Garage Trung Anh Kiệt"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
        >
            <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white text-[#1877F2] text-xs flex items-center justify-center shrink-0"></i>
            <span class="hidden md:inline text-xs font-bold pr-1 whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline nổi -->
        <a
            href="tel:0971770550"
            aria-label="Gọi Hotline 0971.770.550"
            class="btn-hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition"
        >
            <i class="fa-solid fa-phone-volume w-6 h-6 rounded-full bg-white text-brand-red text-xs flex items-center justify-center shrink-0"></i>
            <span class="hidden md:inline text-xs font-extrabold pr-1 whitespace-nowrap">0971.770.550</span>
        </a>
    </div>

    <!-- ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / ẢNH THỰC TẾ / THÔNG BÁO ==================== -->
    <div id="info-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/65 p-4" onclick="if(event.target === this) closeModal()">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
            <div class="sticky top-0 bg-white border-b border-slate-200 px-5 py-3.5 flex items-center justify-between gap-3 z-10">
                <h3 id="modal-title" class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug"></h3>
                <button type="button" onclick="closeModal()" aria-label="Đóng hộp thoại" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modal-body" class="p-5"></div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT QUẢN LÝ DỮ LIỆU, BANNER, LỌC DANH MỤC, FORM BÁO GIÁ ==================== -->
    <script>
        /**
         * Hàm xử lý lỗi ảnh Google Drive đa tầng:
         * 1) Thử tải qua lh3.googleusercontent.com
         * 2) Nếu lỗi thử chuyển sang drive.google.com/thumbnail
         * 3) Cuối cùng hiển thị ảnh giữ chỗ thẩm mỹ không bao giờ bị vỡ khung
         */
        function handleDriveImgError(img, fallbackLabel) {
            const step = Number(img.dataset.fallbackStep || '0');
            const driveId = img.dataset.driveId;
            if (step === 0 && driveId) {
                img.dataset.fallbackStep = '1';
                img.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
                return;
            }
            if (step === 1) {
                img.dataset.fallbackStep = '2';
                const safeText = encodeURIComponent(fallbackLabel || 'TRUNG ANH KIET');
                img.src = 'https://placehold.co/800x520/0F1C2E/FFFFFF?text=' + safeText;
            }
        }

        function driveUrl(id) {
            return 'https://lh3.googleusercontent.com/d/' + id;
        }

        /* ================= DỮ LIỆU 5 NHÓM DỊCH VỤ CHÍNH & CÁC GÓI SẢN PHẨM DỊCH VỤ THỰC TẾ ================= */
        const SERVICES_DATA = [
            {
                id: 'svc-1',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                title: 'Bảo dưỡng định kỳ theo cấp (5.000km – 10.000km – 40.000km)',
                price: 'Từ 650.000đ',
                driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                shortDesc: 'Thay nhớt động cơ, lọc nhớt, lọc gió, kiểm tra tổng thể xe theo tiêu chuẩn hãng.',
                details: [
                    'Thay dầu nhớt động cơ chính hãng phù hợp thông số từng dòng xe.',
                    'Thay lọc nhớt, vệ sinh/thay thế lọc gió động cơ và lọc gió điều hòa.',
                    'Kiểm tra nước làm mát, dầu phanh, dầu trợ lực lái và áp suất lốp.',
                    'Bảo dưỡng chuẩn theo các mốc 5.000km, 10.000km, 20.000km, 40.000km.'
                ]
            },
            {
                id: 'svc-2',
                category: 'dong-co',
                categoryLabel: 'Động cơ – Hộp số',
                title: 'Sửa chữa Động cơ – Hộp số tự động & số sàn',
                price: 'Kiểm tra báo giá',
                driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
                details: [
                    'Đại tu động cơ, thay phớt làm kín xử lý triệt để tình trạng chảy nhớt.',
                    'Sửa chữa, bảo dưỡng và thay dầu hộp số tự động (AT/CVT) & hộp số sàn.',
                    'Khắc phục hiện tượng xe rung giật, máy yếu, quá nhiệt, hao nhiên liệu.',
                    'Bảo hành dài hạn sau sửa chữa với linh kiện đạt chuẩn.'
                ]
            },
            {
                id: 'svc-3',
                category: 'gam-lai-phanh',
                categoryLabel: 'Gầm – Lái – Phanh',
                title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh ô tô',
                price: 'Từ 350.000đ',
                driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh, thay rô-tuyn.',
                details: [
                    'Cân chỉnh thước lái, khắc phục lệch vô lăng, nhao lái và mòn lốp không đều.',
                    'Kiểm tra, thay phuộc giảm xóc, cao su càng A, rô-tuyn lái và rô-tuyn cân bằng.',
                    'Bảo dưỡng hệ thống phanh (thắng): vệ sinh bố thắng, láng đĩa phanh, thay má phanh.',
                    'Xử lý triệt để tiếng kêu lục cục dưới gầm khi đi qua ổ gà.'
                ]
            },
            {
                id: 'svc-4',
                category: 'dien-lanh',
                categoryLabel: 'Điện – Điện lạnh ô tô',
                title: 'Điện – Điện lạnh ô tô & Chẩn đoán lỗi ECU',
                price: 'Từ 450.000đ',
                driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                shortDesc: 'Sửa điều hòa (bơm gas, vệ sinh dàn lạnh), đọc lỗi máy chuyên dụng, củ đề/máy phát.',
                details: [
                    'Sửa chữa hệ thống điều hòa ô tô: bơm gas lạnh chuẩn, vệ sinh dàn lạnh khử mùi.',
                    'Chẩn đoán lỗi hệ thống điện và hộp đen ECU bằng máy đọc lỗi chuyên dụng.',
                    'Sửa chữa củ đề (hệ thống khởi động), máy phát điện, quạt làm mát và đèn xe.',
                    'Kiểm tra tình trạng ắc quy và xử lý lỗi báo đèn check engine.'
                ]
            },
            {
                id: 'svc-5',
                category: 'cuu-ho',
                categoryLabel: 'Cứu hộ ô tô 24/7',
                title: 'Cứu hộ ô tô 24/7 Đà Nẵng (Kích bình, thay lốp, cẩu kéo)',
                price: 'Từ 200.000đ',
                driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                shortDesc: 'Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng 24/7.',
                details: [
                    'Có mặt nhanh chóng tại nội thành Đà Nẵng và khu vực lân cận khi xe gặp sự cố.',
                    'Hỗ trợ kích bình ắc quy, thay bình ắc quy mới chính hãng tận nơi.',
                    'Vá lốp lưu động, thay lốp dự phòng an toàn ngay trên đường.',
                    'Cẩu kéo xe chết máy, tai nạn về Garage Ô Tô Trung Anh Kiệt kiểm tra sửa chữa.'
                ]
            },
            {
                id: 'svc-6',
                category: 'bao-duong',
                categoryLabel: 'Bảo dưỡng định kỳ',
                title: 'Gói thay nhớt động cơ, lọc nhớt & lọc gió chính hãng',
                price: 'Từ 650.000đ',
                driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy',
                shortDesc: 'Dầu nhớt tổng hợp toàn phần giúp bôi trơn tối ưu, bảo vệ và tăng tuổi thọ động cơ.',
                details: [
                    'Tư vấn đúng cấp độ nhớt (5W-30, 0W-20, 5W-40...) theo khuyến nghị nhà sản xuất.',
                    'Thay mới lọc nhớt chuẩn mã phụ tùng từng hãng xe.',
                    'Vệ sinh hoặc thay thế lọc gió động cơ và lọc gió điều hòa giúp xe bốc và mát sâu.'
                ]
            },
            {
                id: 'svc-7',
                category: 'dong-co',
                categoryLabel: 'Động cơ – Hộp số',
                title: 'Xử lý chảy nhớt máy, vệ sinh kim phun & buồng đốt',
                price: 'Từ 500.000đ',
                driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu',
                shortDesc: 'Khắc phục máy rung yếu, hao xăng, rò rỉ dầu nhớt gioăng nắp giàn cò và phớt trục cơ.',
                details: [
                    'Thay gioăng nắp giàn cò, phớt đầu trục cơ, phớt đuôi hộp số chấm dứt rò dầu.',
                    'Vệ sinh họng ga, kim phun, bugi giúp động cơ nổ êm và tiết kiệm nhiên liệu.',
                    'Kiểm tra áp suất buồng đốt và cảm biến khí nạp chính xác.'
                ]
            },
            {
                id: 'svc-8',
                category: 'gam-lai-phanh',
                categoryLabel: 'Gầm – Lái – Phanh',
                title: 'Bảo dưỡng phanh 4 bánh, thay má phanh & phuộc giảm xóc',
                price: 'Từ 350.000đ',
                driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby',
                shortDesc: 'Đảm bảo phanh ăn êm không kêu rít, hệ thống treo vững chắc trên mọi cung đường.',
                details: [
                    'Tháo vệ sinh cụm phanh 4 bánh, tra mỡ chuyên dụng ắc phanh.',
                    'Kiểm tra độ dày má phanh, đĩa phanh và thay thế dầu phanh định kỳ.',
                    'Thay phuộc giảm xóc, bát bèo, rô-tuyn khi phát hiện chảy dầu hoặc rơ lỏng.'
                ]
            },
            {
                id: 'svc-9',
                category: 'dien-lanh',
                categoryLabel: 'Điện – Điện lạnh ô tô',
                title: 'Vệ sinh dàn lạnh điều hòa, nạp gas lạnh & thay lốc lạnh',
                price: 'Từ 450.000đ',
                driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB',
                shortDesc: 'Khắc phục điều hòa mát yếu, có mùi hôi ẩm mốc, kiểm tra rò rỉ gas lạnh chuyên nghiệp.',
                details: [
                    'Vệ sinh dàn lạnh, dàn nóng giúp luồng gió sạch khuẩn và làm mát nhanh hơn.',
                    'Kiểm tra rò rỉ hệ thống ống dẫn, van tiết lưu và phin lọc gas.',
                    'Nạp gas lạnh R134a / R1234yf đúng định lượng tiêu chuẩn.'
                ]
            },
            {
                id: 'svc-10',
                category: 'cuu-ho',
                categoryLabel: 'Cứu hộ ô tô 24/7',
                title: 'Thay ắc quy ô tô tận nơi & hỗ trợ sự cố dọc đường',
                price: 'Liên hệ 24/7',
                driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r',
                shortDesc: 'Kiểm tra dòng sạc máy phát, cứu hộ thay ắc quy chính hãng bảo hành chu đáo.',
                details: [
                    'Cứu hộ kích bình tận nhà, cơ quan hoặc trên đường phố Đà Nẵng.',
                    'Cung cấp bình ắc quy GS, Varta, Delkor, Amaron đúng dung lượng xe.',
                    'Đo kiểm hệ thống sạc máy phát đảm bảo bình mới hoạt động bền bỉ.'
                ]
            }
        ];

        /* ================= DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARA ================= */
        const GALLERY_DATA = [
            { driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và bảo dưỡng định kỳ tại Garage Trung Anh Kiệt' },
            { driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Kỹ thuật viên kiểm tra khoang động cơ và hệ thống truyền động' },
            { driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kiểm tra hệ thống gầm, lái và phanh trên cầu nâng chuyên dụng' },
            { driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Quy trình bảo dưỡng, sửa chữa chuẩn xác cho từng dòng xe' },
            { driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Kiểm tra điện – điện lạnh và chẩn đoán lỗi bằng thiết bị hiện đại' },
            { driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Không gian xưởng dịch vụ rộng rãi tại 281-283 Mai Chí Thọ' },
            { driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Thay thế phụ tùng chính hãng, kiểm tra kỹ lưỡng trước khi bàn giao' },
            { driveId: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Đội ngũ kỹ thuật viên giàu kinh nghiệm làm việc tận tâm' },
            { driveId: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Hoàn thiện kiểm tra tổng thể đảm bảo xe vận hành êm ái và an toàn' }
        ];

        /* ================= DỮ LIỆU 3 BÀI VIẾT TIN TỨC & CẨM NANG ================= */
        const NEWS_DATA = [
            {
                id: 'post-1',
                category: 'bao-duong',
                categoryLabel: 'Kinh nghiệm bảo dưỡng',
                date: '02/12/2026',
                driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                title: 'Lịch bảo dưỡng ô tô định kỳ theo các mốc 5.000km, 10.000km và 40.000km chủ xe cần nhớ',
                excerpt: 'Tuân thủ đúng lịch bảo dưỡng giúp động cơ bền bỉ, tiết kiệm nhiên liệu và phát hiện sớm hư hỏng tiềm ẩn trước những chuyến đi xa.',
                content: [
                    'Bảo dưỡng định kỳ là cách hiệu quả và tiết kiệm nhất để giữ cho chiếc xe luôn hoạt động ổn định, an toàn và giữ giá trị lâu dài.',
                    'Ở mốc 5.000km: Cần thay dầu nhớt động cơ, vệ sinh lọc gió động cơ, lọc gió điều hòa và kiểm tra tổng thể mực nước làm mát, dầu phanh, áp suất lốp.',
                    'Ở mốc 10.000km: Thay dầu nhớt cùng lọc nhớt mới, đảo lốp định kỳ để lốp mòn đều, vệ sinh và kiểm tra bố thắng 4 bánh.',
                    'Ở mốc 40.000km (cấp bảo dưỡng lớn): Cần kiểm tra và thay thế lọc nhiên liệu, dầu hộp số, dầu phanh, nước làm mát, bugi và kiểm tra kỹ dây curoa cùng hệ thống gầm lái tại Garage Ô Tô Trung Anh Kiệt.'
                ]
            },
            {
                id: 'post-2',
                category: 'ky-thuat',
                categoryLabel: 'Kỹ thuật động cơ – gầm',
                date: '25/11/2026',
                driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                title: '5 dấu hiệu cảnh báo hệ thống gầm, lái và phanh ô tô cần đưa đi kiểm tra ngay',
                excerpt: 'Tiếng kêu lục cục dưới gầm, vô lăng rung lệch hay phanh có tiếng rít đều là tín hiệu cảnh báo an toàn không nên bỏ qua.',
                content: [
                    'Hệ thống gầm, thước lái và phanh chịu tải trọng trực tiếp mỗi khi xe vận hành, đặc biệt khi di chuyển qua đường xấu hoặc ngập nước.',
                    '1. Vô lăng bị lệch hoặc xe tự nhao sang một bên khi đi thẳng: Cần cân chỉnh lại thước lái và kiểm tra độ chụm bánh xe.',
                    '2. Có tiếng kêu lạch cạch, lục cục dưới gầm khi qua gờ giảm tốc: Thường do rô-tuyn, cao su càng A hoặc phuộc giảm xóc đã xuống cấp.',
                    '3. Đạp phanh bị rung chân, quãng đường phanh dài hoặc có tiếng kêu két két: Dấu hiệu má phanh đã mòn sát hoặc đĩa phanh bị cong vênh.',
                    'Nếu xe có bất kỳ dấu hiệu nào trên, hãy ghé ngay 281-283 Mai Chí Thọ, Hoà Xuân, Đà Nẵng để kỹ thuật viên kiểm tra gầm miễn phí.'
                ]
            },
            {
                id: 'post-3',
                category: 'an-toan',
                categoryLabel: 'Điện lạnh & An toàn lái xe',
                date: '18/11/2026',
                driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                title: 'Nguyên nhân điều hòa ô tô mát kém và cách xử lý dứt điểm mùi hôi dàn lạnh',
                excerpt: 'Điều hòa không mát sâu hoặc thổi ra gió ẩm mốc gây khó chịu khi lái xe. Cùng tìm hiểu nguyên nhân và quy trình bảo dưỡng chuẩn.',
                content: [
                    'Thời tiết nắng nóng miền Trung khiến hệ thống điều hòa ô tô phải hoạt động với cường độ cao, dễ phát sinh tình trạng kém lạnh sau 1–2 năm sử dụng.',
                    'Các nguyên nhân phổ biến gồm: lọc gió điều hòa bám quá nhiều bụi bẩn, dàn lạnh bị đóng cặn ẩm mốc, thiếu gas lạnh do rò rỉ hoặc lốc lạnh hoạt động yếu.',
                    'Giải pháp hiệu quả là vệ sinh định kỳ dàn lạnh và dàn nóng, thay lọc gió điều hòa mỗi 10.000–20.000km và kiểm tra áp suất gas lạnh bằng đồng hồ chuyên dụng.',
                    'Liên hệ Hotline 0971.770.550 của Garage Ô Tô Trung Anh Kiệt để được kiểm tra điện – điện lạnh và đọc lỗi chuyên sâu nhanh chóng.'
                ]
            }
        ];

        /* ================= LOGIC BANNER 2 SLIDE TỰ TRƯỢT ================= */
        let currentHeroSlide = 0;
        let heroInterval = null;

        function renderHeroSlide(index) {
            const slides = document.querySelectorAll('.hero-slide');
            const dots = document.querySelectorAll('.hero-dot');
            currentHeroSlide = (index + slides.length) % slides.length;
            slides.forEach((slide, i) => {
                slide.classList.toggle('active', i === currentHeroSlide);
            });
            dots.forEach((dot, i) => {
                if (i === currentHeroSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-brand-red');
                } else {
                    dot.classList.remove('w-6', 'bg-brand-red');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function nextHeroSlide() {
            renderHeroSlide(currentHeroSlide + 1);
        }

        function prevHeroSlide() {
            renderHeroSlide(currentHeroSlide - 1);
        }

        function goHeroSlide(idx) {
            renderHeroSlide(idx);
        }

        function startHeroAuto() {
            stopHeroAuto();
            heroInterval = setInterval(nextHeroSlide, 5000);
        }

        function stopHeroAuto() {
            if (heroInterval) clearInterval(heroInterval);
        }

        function pauseHeroAuto() {
            stopHeroAuto();
        }

        function resumeHeroAuto() {
            startHeroAuto();
        }

        /* ================= RENDER DANH SÁCH DỊCH VỤ (2 CỘT TRÊN ĐIỆN THOẠI, KHÔNG NHÃN DÁN, KHÔNG CẮT TÊN) ================= */
        let activeServiceCategory = 'all';
        let activeSearchQuery = '';

        function renderServices() {
            const grid = document.getElementById('services-grid');
            const feedback = document.getElementById('search-feedback');
            const feedbackText = document.getElementById('search-feedback-text');

            const filtered = SERVICES_DATA.filter(item => {
                const matchCat = activeServiceCategory === 'all' || item.category === activeServiceCategory;
                const q = activeSearchQuery.trim().toLowerCase();
                const matchSearch = !q ||
                    item.title.toLowerCase().includes(q) ||
                    item.shortDesc.toLowerCase().includes(q) ||
                    item.categoryLabel.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            if (activeSearchQuery.trim()) {
                feedback.classList.remove('hidden');
                feedbackText.textContent = 'Tìm thấy ' + filtered.length + ' dịch vụ phù hợp với từ khóa "' + activeSearchQuery.trim() + '"';
            } else {
                feedback.classList.add('hidden');
            }

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full bg-white rounded-2xl p-8 text-center border border-slate-200">
                        <p class="text-sm font-semibold text-slate-700 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="resetSearch()" class="px-4 py-2 rounded-lg bg-brand-red text-white text-xs font-semibold">Xem tất cả dịch vụ</button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <button type="button" onclick="openServiceModal('${item.id}')" class="block w-full text-left overflow-hidden bg-slate-100">
                        <img
                            src="${driveUrl(item.driveId)}"
                            data-drive-id="${item.driveId}"
                            alt="${item.title}"
                            class="w-full aspect-[4/3] object-cover hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, 'TRUNG ANH KIET')"
                        >
                    </button>
                    <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] font-semibold text-brand-red mb-1">${item.categoryLabel}</p>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words mb-1.5">
                                <button type="button" onclick="openServiceModal('${item.id}')" class="text-left hover:text-brand-red transition">
                                    ${item.title}
                                </button>
                            </h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 leading-relaxed mb-3">
                                ${item.shortDesc}
                            </p>
                        </div>
                        <div class="pt-2.5 border-t border-slate-100 flex flex-col gap-2">
                            <span class="text-xs sm:text-sm font-extrabold text-brand-red">${item.price}</span>
                            <button
                                type="button"
                                onclick="openServiceModal('${item.id}')"
                                class="w-full py-1.5 sm:py-2 rounded-lg bg-slate-100 hover:bg-brand-navy hover:text-white text-brand-navy text-[11px] sm:text-xs font-semibold transition"
                            >
                                Xem chi tiết
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterServices(cat) {
            activeServiceCategory = cat;
            document.querySelectorAll('.service-cat-btn').forEach(btn => {
                const isSelected = btn.dataset.cat === cat;
                btn.className = isSelected
                    ? 'service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-brand-red text-white border border-brand-red transition'
                    : 'service-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-red hover:text-brand-red transition';
            });
            renderServices();
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            activeSearchQuery = document.getElementById('header-search-input').value || '';
            activeServiceCategory = 'all';
            filterServices('all');
            const target = document.getElementById('dich-vu');
            if (target) target.scrollIntoView({ behavior: 'smooth' });
        }

        function resetSearch() {
            activeSearchQuery = '';
            document.getElementById('header-search-input').value = '';
            filterServices('all');
        }

        /* ================= RENDER 9 ẢNH THỰC TẾ TẠI GARA ================= */
        function renderGallery() {
            const container = document.getElementById('gallery-grid');
            container.innerHTML = GALLERY_DATA.map((img, idx) => `
                <button
                    type="button"
                    onclick="openGalleryModal(${idx})"
                    class="group rounded-xl overflow-hidden bg-white border border-slate-200 shadow-sm text-left block w-full"
                >
                    <div class="overflow-hidden bg-slate-100">
                        <img
                            src="${driveUrl(img.driveId)}"
                            data-drive-id="${img.driveId}"
                            alt="${img.caption}"
                            class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, 'GARAGE TRUNG ANH KIET')"
                        >
                    </div>
                </button>
            `).join('');
        }

        /* ================= RENDER DANH MỤC BÀI VIẾT TIN TỨC TRANG CHỦ ================= */
        let activePostCategory = 'all';

        function renderNews() {
            const container = document.getElementById('news-grid');
            const filtered = NEWS_DATA.filter(post => activePostCategory === 'all' || post.category === activePostCategory);
            container.innerHTML = filtered.map(post => `
                <article class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <button type="button" onclick="openPostModal('${post.id}')" class="block w-full overflow-hidden bg-slate-100">
                        <img
                            src="${driveUrl(post.driveId)}"
                            data-drive-id="${post.driveId}"
                            alt="${post.title}"
                            class="w-full aspect-[16/10] object-cover hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, 'TIN TUC O TO')"
                        >
                    </button>
                    <div class="p-4 sm:p-5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="flex items-center justify-between gap-2 text-[11px] text-slate-500 mb-2">
                                <span class="font-semibold text-brand-red">${post.categoryLabel}</span>
                                <span><i class="fa-regular fa-calendar mr-1"></i>${post.date}</span>
                            </div>
                            <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2">
                                <button type="button" onclick="openPostModal('${post.id}')" class="text-left hover:text-brand-red transition">
                                    ${post.title}
                                </button>
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-4">
                                ${post.excerpt}
                            </p>
                        </div>
                        <div>
                            <button type="button" onclick="openPostModal('${post.id}')" class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition">
                                <span>Đọc bài viết</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function filterPosts(cat) {
            activePostCategory = cat;
            document.querySelectorAll('.post-cat-btn').forEach(btn => {
                const isSelected = btn.dataset.postCat === cat;
                btn.className = isSelected
                    ? 'post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-brand-navy text-white border border-brand-navy transition'
                    : 'post-cat-btn whitespace-nowrap px-3 py-1.5 rounded-full text-[11px] sm:text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy transition';
            });
            renderNews();
        }

        /* ================= MODAL HIỂN THỊ CHI TIẾT ================= */
        function showModal(title, htmlContent) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-body').innerHTML = htmlContent;
            const modal = document.getElementById('info-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            const modal = document.getElementById('info-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        function openServiceModal(id) {
            const svc = SERVICES_DATA.find(item => item.id === id);
            if (!svc) return;
            const listItems = svc.details.map(line => `<li class="flex items-start gap-2"><i class="fa-solid fa-check text-brand-red mt-1 shrink-0"></i><span>${line}</span></li>`).join('');
            showModal(svc.title, `
                <img src="${driveUrl(svc.driveId)}" data-drive-id="${svc.driveId}" alt="${svc.title}" class="w-full aspect-[16/10] object-cover rounded-xl mb-4 bg-slate-100" onerror="handleDriveImgError(this, 'DICH VU TRUNG ANH KIET')">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-3 border-b border-slate-200">
                    <span class="text-xs font-bold uppercase text-brand-red">${svc.categoryLabel}</span>
                    <span class="text-base font-extrabold text-brand-navy">Chi phí tham khảo: <span class="text-brand-red">${svc.price}</span></span>
                </div>
                <p class="text-sm text-slate-700 mb-3 font-medium">${svc.shortDesc}</p>
                <ul class="space-y-2 text-sm text-slate-600 mb-6">${listItems}</ul>
                <div class="flex flex-wrap gap-3">
                    <button type="button" onclick="closeModal(); selectQuoteService('${svc.categoryLabel}')" class="flex-1 px-4 py-2.5 rounded-xl bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
                        Đăng ký báo giá dịch vụ này
                    </button>
                    <a href="tel:0971770550" class="flex-1 text-center px-4 py-2.5 rounded-xl bg-brand-navy hover:bg-slate-800 text-white text-sm font-bold transition">
                        Gọi Hotline: 0971.770.550
                    </a>
                </div>
            `);
        }

        function openGalleryModal(idx) {
            const img = GALLERY_DATA[idx];
            if (!img) return;
            showModal('Hình ảnh thực tế tại Garage Ô Tô Trung Anh Kiệt', `
                <img src="${driveUrl(img.driveId)}" data-drive-id="${img.driveId}" alt="${img.caption}" class="w-full max-h-[65vh] object-contain rounded-xl bg-slate-900 mb-3" onerror="handleDriveImgError(this, 'GARAGE TRUNG ANH KIET')">
                <p class="text-sm text-slate-700 text-center font-medium">${img.caption}</p>
            `);
        }

        function openPostModal(id) {
            const post = NEWS_DATA.find(item => item.id === id);
            if (!post) return;
            const paragraphs = post.content.map(p => `<p class="text-sm text-slate-700 leading-relaxed mb-3">${p}</p>`).join('');
            showModal(post.title, `
                <img src="${driveUrl(post.driveId)}" data-drive-id="${post.driveId}" alt="${post.title}" class="w-full aspect-[16/10] object-cover rounded-xl mb-4 bg-slate-100" onerror="handleDriveImgError(this, 'TIN TUC O TO')">
                <div class="flex items-center gap-3 text-xs text-slate-500 mb-4 pb-3 border-b border-slate-200">
                    <span class="font-bold text-brand-red">${post.categoryLabel}</span>
                    <span>•</span>
                    <span>${post.date}</span>
                </div>
                ${paragraphs}
                <div class="mt-5 pt-4 border-t border-slate-200 flex flex-wrap gap-3">
                    <button type="button" onclick="closeModal(); document.getElementById('bao-gia').scrollIntoView({behavior:'smooth'});" class="px-5 py-2.5 rounded-xl bg-brand-red text-white text-sm font-semibold">
                        Đặt lịch kiểm tra xe
                    </button>
                    <a href="tel:0971770550" class="px-5 py-2.5 rounded-xl bg-slate-100 text-brand-navy text-sm font-semibold">
                        Tư vấn: 0971.770.550
                    </a>
                </div>
            `);
        }

        /* ================= FORM YÊU CẦU & BÁO GIÁ ================= */
        function selectQuoteService(serviceName) {
            const select = document.getElementById('q-service');
            if (select) {
                for (let i = 0; i < select.options.length; i++) {
                    if (select.options[i].value.toLowerCase().includes(serviceName.toLowerCase()) ||
                        serviceName.toLowerCase().includes(select.options[i].value.toLowerCase())) {
                        select.selectedIndex = i;
                        break;
                    }
                }
            }
            const section = document.getElementById('bao-gia');
            if (section) section.scrollIntoView({ behavior: 'smooth' });
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const car = document.getElementById('q-car').value.trim() || 'Chưa ghi rõ dòng xe';
            const service = document.getElementById('q-service').value;
            const note = document.getElementById('q-note').value.trim();

            document.getElementById('quote-form').reset();

            showModal('Đã gửi yêu cầu báo giá thành công!', `
                <div class="text-center py-2">
                    <div class="w-14 h-14 rounded-full bg-green-100 text-green-600 flex items-center justify-center mx-auto mb-3 text-2xl">
                        <i class="fa-solid fa-circle-check"></i>
                    </div>
                    <p class="text-sm text-slate-700 leading-relaxed mb-4">
                        Cảm ơn anh/chị <strong>${name}</strong> đã tin tưởng <strong>Garage Ô Tô Trung Anh Kiệt</strong>.<br>
                        Kỹ thuật viên sẽ liên hệ qua số <strong>${phone}</strong> trong vòng 15 phút để báo giá dịch vụ <strong>${service}</strong> (${car}).
                    </p>
                    ${note ? `<p class="text-xs text-slate-500 bg-slate-50 rounded-xl p-3 mb-4 text-left">Ghi chú: ${note}</p>` : ''}
                    <div class="flex flex-wrap justify-center gap-3">
                        <a href="https://zalo.me/0971770550" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-xl bg-[#0068FF] text-white text-sm font-semibold">
                            Nhắn thêm qua Zalo
                        </a>
                        <button type="button" onclick="closeModal()" class="px-5 py-2.5 rounded-xl bg-brand-navy text-white text-sm font-semibold">
                            Đóng lại
                        </button>
                    </div>
                </div>
            `);
        }

        /* ================= MENU ĐIỆN THOẠI ================= */
        function toggleMobileMenu() {
            const drawer = document.getElementById('mobile-drawer');
            const overlay = document.getElementById('mobile-drawer-overlay');
            const isClosed = drawer.classList.contains('-translate-x-full');
            if (isClosed) {
                drawer.classList.remove('-translate-x-full');
                overlay.classList.remove('hidden');
            } else {
                drawer.classList.add('-translate-x-full');
                overlay.classList.add('hidden');
            }
        }

        /* ================= KHỞI TẠO TRANG ================= */
        window.addEventListener('DOMContentLoaded', function () {
            renderServices();
            renderGallery();
            renderNews();
            renderHeroSlide(0);
            startHeroAuto();
        });
    </script>
</body>
</html>
