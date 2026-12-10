<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Hưng Auto - Nội Thất & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng | hungauto.com</title>
  <meta name="description" content="Hưng Auto Đà Nẵng (102 Đường 3/2, Hải Châu) - Chuyên lắp đặt Màn hình Android Zestech, Teyes, OledPro, Gotech, Camera 360, Độ đèn Bi Laser, Bọc ghế da Nappa, Phim cách nhiệt 3M chính hãng. Hotline: 0934.999.760.">

  <!-- Ảnh thumbnail chia sẻ link trang web (Open Graph / Zalo / Facebook) lấy từ logo Hưng Auto -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="Hưng Auto - hungauto.com">
  <meta property="og:title" content="Hưng Auto - Nội Thất & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng">
  <meta property="og:description" content="Nâng tầm đẳng cấp xe hơi tại 102 Đường 3/2, Hải Châu, Đà Nẵng. Hotline: 0934.999.760">
  <meta property="og:url" content="https://hungauto.com">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w1000">
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w1000">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Hưng Auto - Nội Thất & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng">
  <meta name="twitter:description" content="102 Đường 3/2, Hải Châu, Đà Nẵng - Hotline: 0934.999.760">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w1000">
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w200">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Inter chuẩn hiện đại & dễ đọc chuẩn Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#c4121a',
              redDark: '#990d14',
              dark: '#141619',
              charcoal: '#22252a',
              gold: '#d49b1a',
              flatsomeTitle: '#334862',
              lightBg: '#f6f7f9',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Đảm bảo giao diện tuyệt đối không tràn viền, không lệch sang phải trên mọi thiết bị */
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
      background-color: #ffffff;
      color: #22252a;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình máy tính */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Tối ưu thanh danh mục máy tính: viết liền trên 1 hàng, không bao giờ gãy xuống dòng trong tên danh mục */
    .desktop-nav-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 2px 4px;
      list-style: none;
      margin: 0;
      padding: 0;
    }

    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
      font-size: clamp(10.8px, 0.78vw, 12.5px);
      font-weight: 600;
      letter-spacing: -0.01em;
      color: #ffffff;
      padding: 9px 7px;
      transition: background-color 0.2s ease, color 0.2s ease;
      text-decoration: none;
      border-radius: 4px;
    }

    @media (min-width: 1400px) {
      .desktop-nav-link {
        font-size: 12.5px;
        padding: 10px 10px;
      }
    }

    .desktop-nav-link:hover,
    .desktop-nav-item:hover > .desktop-nav-link {
      background-color: #c4121a;
      color: #ffffff;
    }

    /* Dropdown menu chuẩn Flatsome */
    .desktop-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 2px solid #c4121a;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .desktop-nav-item:hover > .desktop-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .desktop-dropdown-right {
      left: auto;
      right: 0;
    }

    /* Mega dropdown cho mục SẢN PHẨM */
    .mega-dropdown {
      position: absolute;
      top: 100%;
      left: -140px;
      width: min(92vw, 960px);
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 2px solid #c4121a;
      border-radius: 0 0 10px 10px;
      box-shadow: 0 16px 36px rgba(0, 0, 0, 0.16);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 18px 20px;
    }

    .desktop-nav-item:hover > .mega-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* =====================================================================
       BANNER SLIDER CHUẨN TỶ LỆ:
       - Điện thoại: 300 × 250 px (tỷ lệ 6:5, gọn trong khung màn hình)
       - Máy tính: 1920 × 1000 px (tỷ lệ 1920/1000)
       - Hình ảnh và chữ luôn nằm hoàn toàn bên trong, cách xa viền ảnh
       ===================================================================== */
    .hero-banner-shell {
      width: 100%;
      display: flex;
      justify-content: center;
      background-color: #111316;
    }

    .hero-slider-frame {
      position: relative;
      width: 300px;
      height: 250px;
      max-width: 100%;
      overflow: hidden;
      border-radius: 8px;
      margin: 10px auto;
      background-color: #141619;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
    }

    /* Trên màn hình điện thoại rộng hơn 340px vẫn giữ chuẩn tỷ lệ 300x250 nhưng co giãn vừa khít */
    @media (min-width: 360px) and (max-width: 767px) {
      .hero-slider-frame {
        width: calc(100% - 20px);
        max-width: 360px;
        height: auto;
        aspect-ratio: 300 / 250;
      }
    }

    /* Trên máy tính bảng & máy tính: chuẩn tỷ lệ 1920 × 1000 px */
    @media (min-width: 768px) {
      .hero-slider-frame {
        width: 100%;
        max-width: 1920px;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
        margin: 0 auto;
        border-radius: 0;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .hero-slide-item {
      position: relative;
      min-width: 100%;
      width: 100%;
      height: 100%;
      flex-shrink: 0;
      overflow: hidden;
    }

    /* Vùng an toàn chữ trong banner - cách xa viền để không bao giờ bị cắt chữ */
    .banner-safe-content {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 20px 26px;
    }

    @media (min-width: 768px) {
      .banner-safe-content {
        padding: 48px 72px;
      }
    }

    @media (min-width: 1280px) {
      .banner-safe-content {
        padding: 72px 110px;
      }
    }

    /* Tiêu đề chuyên mục kiểu Flatsome UX Builder (Section Title Center/Normal with Line) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 18px;
      padding-bottom: 8px;
      gap: 10px;
    }

    .flatsome-section-heading {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: #141619;
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid #c4121a;
      letter-spacing: 0.01em;
    }

    @media (min-width: 768px) {
      .flatsome-section-heading {
        font-size: 17px;
      }
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #ffffff;
      border: 1px solid #eceef2;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }

    .flatsome-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(20, 22, 25, 0.09);
      border-color: #d6dae2;
    }

    /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #c4121a;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(196, 18, 26, 0.35);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ không mất chữ, không tràn viền */
    .flatsome-product-name {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 500;
      color: #334862;
      word-break: break-word;
      overflow-wrap: break-word;
      white-space: normal;
    }

    @media (min-width: 768px) {
      .flatsome-product-name {
        font-size: 13px;
      }
    }

    .flatsome-product-card:hover .flatsome-product-name {
      color: #c4121a;
    }

    /* Hiệu ứng nhịp đập cho cụm nút liên hệ nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.65; }
      100% { transform: scale(1.45); opacity: 0; }
    }

    .floating-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 1.8s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
    }

    /* Thanh cuộn ngang ẩn cho menu nhanh mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-brand-charcoal">

  <!-- =======================================================================
       HEADER 2 HÀNG CHUẨN FLATSOME:
       - Hàng trên: Logo (nhỏ gọn) + Ô tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Thanh danh mục (1 hàng chuẩn trên desktop, chữ nhỏ gọn)
       ======================================================================= -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">

    <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="border-b border-gray-100 bg-white">
      <div class="flatsome-container py-2.5 flex items-center justify-between gap-2.5 md:gap-6">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand-dark hover:bg-gray-50 flex-shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo Hưng Auto chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="flex items-center gap-2 flex-shrink-0 group">
          <img
            src="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w400"
            alt="Logo Hưng Auto"
            onerror="handleImgError(this, '1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm', 'HUNG+AUTO')"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] object-contain rounded"
          >
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-dark group-hover:text-brand-red transition-colors">HƯNG AUTO</span>
            <span class="text-[10.5px] text-gray-500 font-medium">hungauto.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở giữa -->
        <form id="headerSearchForm" class="flex-1 max-w-xl relative">
          <input
            id="searchInput"
            type="text"
            placeholder="Tìm màn hình Android, camera 360, độ đèn, bọc ghế da..."
            autocomplete="off"
            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-red transition-all"
          >
          <button type="submit" aria-label="Tìm kiếm"
            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-red text-white flex items-center justify-center hover:bg-brand-redDark transition-colors">
            <i class="fa-solid fa-magnifying-glass text-xs"></i>
          </button>

          <!-- Gợi ý kết quả tìm kiếm trực tiếp -->
          <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </form>

        <!-- Nút Giỏ hàng bên phải -->
        <button id="cartOpenBtn" type="button" aria-label="Giỏ hàng"
          class="flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-gray-200 hover:border-brand-red hover:text-brand-red transition-colors flex-shrink-0 bg-white">
          <div class="relative flex items-center justify-center">
            <i class="fa-solid fa-cart-shopping text-sm md:text-base text-brand-dark"></i>
            <span id="cartCountBadge"
              class="absolute -top-2 -right-2.5 min-w-[17px] h-[17px] px-1 rounded-full bg-brand-red text-white text-[10px] font-bold flex items-center justify-center">0</span>
          </div>
          <span class="hidden md:inline text-xs font-semibold text-brand-dark">Giỏ hàng</span>
        </button>

      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh danh mục máy tính (Chữ nhỏ gọn, viết liền không gãy chữ trong tên danh mục) -->
    <nav class="hidden lg:block bg-brand-dark border-b-2 border-brand-red w-full">
      <div class="flatsome-container py-0.5">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="desktop-nav-link">TRANG CHỦ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
          </li>

          <!-- SẢN PHẨM (Mega Menu toàn bộ nhóm & danh mục con) -->
          <li class="desktop-nav-item">
            <a href="#san-pham-all" onclick="filterByCategory('all')" class="desktop-nav-link">
              SẢN PHẨM <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="mega-dropdown">
              <div class="grid grid-cols-4 gap-5 text-left">
                <div>
                  <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="block text-xs font-bold uppercase text-brand-red pb-1.5 mb-2 border-b border-gray-100 hover:underline">Màn hình & Âm thanh</a>
                  <ul class="space-y-1.5 text-xs text-gray-700">
                    <li><a href="#cat-man-hinh" onclick="filterBySubCategory('man-hinh-android')" class="hover:text-brand-red block py-0.5">Màn hình Android ô tô</a></li>
                    <li><a href="#cat-man-hinh" onclick="filterBySubCategory('android-box')" class="hover:text-brand-red block py-0.5">Android Box ô tô</a></li>
                    <li><a href="#cat-man-hinh" onclick="filterBySubCategory('do-loa-am-thanh')" class="hover:text-brand-red block py-0.5">Độ loa & Âm thanh</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="block text-xs font-bold uppercase text-brand-red pb-1.5 mb-2 border-b border-gray-100 hover:underline">Camera & Thiết bị an toàn</a>
                  <ul class="space-y-1.5 text-xs text-gray-700">
                    <li><a href="#cat-camera" onclick="filterBySubCategory('camera-hanh-trinh')" class="hover:text-brand-red block py-0.5">Camera hành trình</a></li>
                    <li><a href="#cat-camera" onclick="filterBySubCategory('camera-360')" class="hover:text-brand-red block py-0.5">Camera 360 độ ô tô</a></li>
                    <li><a href="#cat-camera" onclick="filterBySubCategory('cam-bien-ap-suat-lop')" class="hover:text-brand-red block py-0.5">Cảm biến áp suất lốp (TPMS)</a></li>
                    <li><a href="#cat-camera" onclick="filterBySubCategory('cam-bien-va-cham')" class="hover:text-brand-red block py-0.5">Cảm biến va chạm / Điểm mù</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="block text-xs font-bold uppercase text-brand-red pb-1.5 mb-2 border-b border-gray-100 hover:underline">Nội thất & Tiện nghi</a>
                  <ul class="space-y-1.5 text-xs text-gray-700">
                    <li><a href="#cat-noi-that" onclick="filterBySubCategory('boc-ghe-da')" class="hover:text-brand-red block py-0.5">Bọc ghế da ô tô</a></li>
                    <li><a href="#cat-noi-that" onclick="filterBySubCategory('tham-lot-san')" class="hover:text-brand-red block py-0.5">Thảm lót sàn ô tô</a></li>
                    <li><a href="#cat-noi-that" onclick="filterBySubCategory('do-tran-sao')" class="hover:text-brand-red block py-0.5">Độ trần sao / Bọc trần da lộn</a></li>
                    <li><a href="#cat-noi-that" onclick="filterBySubCategory('cua-hit-cop-dien')" class="hover:text-brand-red block py-0.5">Cửa hít / Cốp điện tự động</a></li>
                    <li><a href="#cat-noi-that" onclick="filterBySubCategory('smartkey')" class="hover:text-brand-red block py-0.5">Đề nổ từ xa Smartkey</a></li>
                  </ul>
                </div>
                <div>
                  <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="block text-xs font-bold uppercase text-brand-red pb-1.5 mb-2 border-b border-gray-100 hover:underline">Độ đèn & Ngoại thất</a>
                  <ul class="space-y-1.5 text-xs text-gray-700">
                    <li><a href="#cat-do-den" onclick="filterBySubCategory('do-den-tang-sang')" class="hover:text-brand-red block py-0.5">Độ đèn tăng sáng (Bi Laser, LED)</a></li>
                    <li><a href="#cat-do-den" onclick="filterBySubCategory('den-led-noi-that')" class="hover:text-brand-red block py-0.5">Đèn LED nội thất Ambient Light</a></li>
                    <li><a href="#cat-do-den" onclick="filterBySubCategory('phim-cach-nhiet')" class="hover:text-brand-red block py-0.5">Dán phim cách nhiệt (3M, CeraMAX)</a></li>
                    <li><a href="#cat-do-den" onclick="filterBySubCategory('phu-kien-trang-tri')" class="hover:text-brand-red block py-0.5">Phụ kiện trang trí ngoại thất</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Màn hình & Âm thanh -->
          <li class="desktop-nav-item">
            <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="desktop-nav-link">
              Màn hình & Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-man-hinh" onclick="filterBySubCategory('man-hinh-android')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
              <a href="#cat-man-hinh" onclick="filterBySubCategory('android-box')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Android Box ô tô</a>
              <a href="#cat-man-hinh" onclick="filterBySubCategory('do-loa-am-thanh')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Độ loa & Âm thanh (Loa Sub, loa cánh, amply...)</a>
            </div>
          </li>

          <!-- Camera & Thiết bị an toàn -->
          <li class="desktop-nav-item">
            <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="desktop-nav-link">
              Camera & Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-camera" onclick="filterBySubCategory('camera-hanh-trinh')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Camera hành trình (Vietmap, 70mai...)</a>
              <a href="#cat-camera" onclick="filterBySubCategory('camera-360')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Camera 360 độ ô tô</a>
              <a href="#cat-camera" onclick="filterBySubCategory('cam-bien-ap-suat-lop')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Cảm biến áp suất lốp (TPMS)</a>
              <a href="#cat-camera" onclick="filterBySubCategory('cam-bien-va-cham')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Cảm biến va chạm / Cảnh báo điểm mù</a>
            </div>
          </li>

          <!-- Nội thất & Tiện nghi trong xe -->
          <li class="desktop-nav-item">
            <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="desktop-nav-link">
              Nội thất & Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
            </a>
            <div class="desktop-dropdown">
              <a href="#cat-noi-that" onclick="filterBySubCategory('boc-ghe-da')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
              <a href="#cat-noi-that" onclick="filterBySubCategory('tham-lot-san')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Thảm lót sàn (Thảm 360, thảm đúc TPE, 5D/6D)</a>
              <a href="#cat-noi-that" onclick="filterBySubCategory('do-tran-sao')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Độ trần sao / Bọc trần da lộn</a>
              <a href="#cat-noi-that" onclick="filterBySubCategory('cua-hit-cop-dien')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Cửa hít tự động / Cốp điện tự động</a>
              <a href="#cat-noi-that" onclick="filterBySubCategory('smartkey')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Đề nổ từ xa Smartkey</a>
            </div>
          </li>

          <!-- Độ đèn & Ngoại thất -->
          <li class="desktop-nav-item">
            <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="desktop-nav-link">
              Độ đèn & Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-75"></i>
            </a>
            <div class="desktop-dropdown desktop-dropdown-right">
              <a href="#cat-do-den" onclick="filterBySubCategory('do-den-tang-sang')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
              <a href="#cat-do-den" onclick="filterBySubCategory('den-led-noi-that')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Đèn LED nội thất (Ambient Light)</a>
              <a href="#cat-do-den" onclick="filterBySubCategory('phim-cach-nhiet')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
              <a href="#cat-do-den" onclick="filterBySubCategory('phu-kien-trang-tri')" class="block px-4 py-2 text-xs text-gray-700 hover:bg-gray-50 hover:text-brand-red font-medium">Phụ kiện trang trí (Vè che mưa, bệ bước chân...)</a>
            </div>
          </li>

          <li class="desktop-nav-item">
            <a href="#dich-vu" class="desktop-nav-link">Dịch vụ lắp đặt & Độ xe</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục vuốt ngang gọn đẹp trên điện thoại -->
    <div class="lg:hidden bg-brand-dark border-b-2 border-brand-red w-full">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
        <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold text-white bg-brand-red flex-shrink-0">Trang chủ</a>
        <a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Màn hình & Âm thanh</a>
        <a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Camera & An toàn</a>
        <a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Nội thất & Tiện nghi</a>
        <a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Độ đèn & Ngoại thất</a>
        <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Dịch vụ</a>
        <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Tin tức</a>
        <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-medium text-gray-100 hover:bg-brand-charcoal flex-shrink-0">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =======================================================================
       MENU TRƯỢT TRÊN ĐIỆN THOẠI (OFF-CANVAS ACCORDION)
       ======================================================================= -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/55 z-[70] hidden transition-opacity"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-[80] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white border-b-2 border-brand-red">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w300"
          alt="Hưng Auto"
          onerror="handleImgError(this, '1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm', 'HUNG+AUTO')"
          class="h-8 w-auto object-contain rounded bg-white/95 px-1"
        >
        <span class="text-sm font-bold tracking-wide">DANH MỤC</span>
      </div>
      <button id="mobileDrawerClose" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu(); resetFilterAndScroll('trang-chu')" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-red">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-red">GIỚI THIỆU</a>

      <!-- Accordion 1: Màn hình & Âm thanh -->
      <div>
        <div class="flex items-center justify-between px-4 py-3">
          <a href="#cat-man-hinh" onclick="closeMobileMenu(); filterByCategory('man-hinh-am-thanh')" class="font-semibold text-brand-dark hover:text-brand-red">Màn hình & Âm thanh</a>
          <button type="button" onclick="toggleAccordion('acc-1', this)" class="w-7 h-7 flex items-center justify-center rounded bg-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="acc-1" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
          <a href="#cat-man-hinh" onclick="closeMobileMenu(); filterBySubCategory('man-hinh-android')" class="block py-1 hover:text-brand-red">• Màn hình Android ô tô</a>
          <a href="#cat-man-hinh" onclick="closeMobileMenu(); filterBySubCategory('android-box')" class="block py-1 hover:text-brand-red">• Android Box ô tô</a>
          <a href="#cat-man-hinh" onclick="closeMobileMenu(); filterBySubCategory('do-loa-am-thanh')" class="block py-1 hover:text-brand-red">• Độ loa & Âm thanh</a>
        </div>
      </div>

      <!-- Accordion 2: Camera & Thiết bị an toàn -->
      <div>
        <div class="flex items-center justify-between px-4 py-3">
          <a href="#cat-camera" onclick="closeMobileMenu(); filterByCategory('camera-an-toan')" class="font-semibold text-brand-dark hover:text-brand-red">Camera & Thiết bị an toàn</a>
          <button type="button" onclick="toggleAccordion('acc-2', this)" class="w-7 h-7 flex items-center justify-center rounded bg-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="acc-2" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
          <a href="#cat-camera" onclick="closeMobileMenu(); filterBySubCategory('camera-hanh-trinh')" class="block py-1 hover:text-brand-red">• Camera hành trình (Vietmap, 70mai...)</a>
          <a href="#cat-camera" onclick="closeMobileMenu(); filterBySubCategory('camera-360')" class="block py-1 hover:text-brand-red">• Camera 360 độ ô tô</a>
          <a href="#cat-camera" onclick="closeMobileMenu(); filterBySubCategory('cam-bien-ap-suat-lop')" class="block py-1 hover:text-brand-red">• Cảm biến áp suất lốp (TPMS)</a>
          <a href="#cat-camera" onclick="closeMobileMenu(); filterBySubCategory('cam-bien-va-cham')" class="block py-1 hover:text-brand-red">• Cảm biến va chạm / Điểm mù</a>
        </div>
      </div>

      <!-- Accordion 3: Nội thất & Tiện nghi trong xe -->
      <div>
        <div class="flex items-center justify-between px-4 py-3">
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterByCategory('noi-that-tien-nghi')" class="font-semibold text-brand-dark hover:text-brand-red">Nội thất & Tiện nghi trong xe</a>
          <button type="button" onclick="toggleAccordion('acc-3', this)" class="w-7 h-7 flex items-center justify-center rounded bg-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="acc-3" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterBySubCategory('boc-ghe-da')" class="block py-1 hover:text-brand-red">• Bọc ghế da ô tô (Nappa, công nghiệp)</a>
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterBySubCategory('tham-lot-san')" class="block py-1 hover:text-brand-red">• Thảm lót sàn (Kata, Kardo...)</a>
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterBySubCategory('do-tran-sao')" class="block py-1 hover:text-brand-red">• Độ trần sao / Bọc trần da lộn</a>
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterBySubCategory('cua-hit-cop-dien')" class="block py-1 hover:text-brand-red">• Cửa hít tự động / Cốp điện</a>
          <a href="#cat-noi-that" onclick="closeMobileMenu(); filterBySubCategory('smartkey')" class="block py-1 hover:text-brand-red">• Đề nổ từ xa Smartkey</a>
        </div>
      </div>

      <!-- Accordion 4: Độ đèn & Ngoại thất -->
      <div>
        <div class="flex items-center justify-between px-4 py-3">
          <a href="#cat-do-den" onclick="closeMobileMenu(); filterByCategory('do-den-ngoai-that')" class="font-semibold text-brand-dark hover:text-brand-red">Độ đèn & Ngoại thất</a>
          <button type="button" onclick="toggleAccordion('acc-4', this)" class="w-7 h-7 flex items-center justify-center rounded bg-gray-100 text-gray-600">
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
        </div>
        <div id="acc-4" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-xs text-gray-700">
          <a href="#cat-do-den" onclick="closeMobileMenu(); filterBySubCategory('do-den-tang-sang')" class="block py-1 hover:text-brand-red">• Độ đèn tăng sáng (Bi Laser, Bi LED)</a>
          <a href="#cat-do-den" onclick="closeMobileMenu(); filterBySubCategory('den-led-noi-that')" class="block py-1 hover:text-brand-red">• Đèn LED nội thất Ambient Light</a>
          <a href="#cat-do-den" onclick="closeMobileMenu(); filterBySubCategory('phim-cach-nhiet')" class="block py-1 hover:text-brand-red">• Dán phim cách nhiệt (3M, CeraMAX)</a>
          <a href="#cat-do-den" onclick="closeMobileMenu(); filterBySubCategory('phu-kien-trang-tri')" class="block py-1 hover:text-brand-red">• Phụ kiện trang trí ngoại thất</a>
        </div>
      </div>

      <a href="#dich-vu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-red">Dịch vụ lắp đặt & Độ xe</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-red">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-brand-dark hover:text-brand-red">Liên hệ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-semibold text-brand-dark"><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>102 Đường 3/2, Hải Châu, Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-brand-red mr-1.5"></i>Hotline: <a href="tel:0934999760" class="font-bold text-brand-red">0934.999.760</a></p>
    </div>
  </aside>

  <!-- =======================================================================
       MAIN CONTENT
       ======================================================================= -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- =====================================================================
         SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Máy tính: 1920 × 1000 px | Điện thoại: 300 × 250 px
         - Toàn bộ chữ và hình ảnh nằm trọn trong khung, cách xa viền
         ===================================================================== -->
    <section class="hero-banner-shell" aria-label="Banner khuyến mãi Hưng Auto">
      <div id="heroSliderFrame" class="hero-slider-frame">
        <div id="heroSlidesTrack" class="hero-slides-track">

          <!-- BANNER 1 -->
          <div class="hero-slide-item">
            <!-- Ảnh nền thi công thực tế của Hưng Auto -->
            <img
              src="https://lh3.googleusercontent.com/d/1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F=w1920"
              alt="Hưng Auto Đà Nẵng - Nâng cấp nội thất ô tô chuyên nghiệp"
              onerror="handleImgError(this, '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', 'HUNG+AUTO+DA+NANG')"
              class="absolute inset-0 w-full h-full object-cover object-center"
            >
            <!-- Lớp phủ tối tương phản cao giúp chữ rõ nét mọi góc nhìn -->
            <div class="absolute inset-0 bg-gradient-to-r from-[#0e1014]/95 via-[#141619]/80 to-[#141619]/45"></div>
            <!-- Viền khung trang trí tinh tế nằm lùi vào trong -->
            <div class="absolute inset-2.5 md:inset-6 border border-white/15 rounded-md pointer-events-none"></div>

            <!-- Vùng chữ an toàn cách xa viền -->
            <div class="banner-safe-content">
              <div class="max-w-[92%] md:max-w-[60%] text-left">
                <p class="text-[10px] md:text-sm font-bold tracking-[0.14em] uppercase text-brand-gold mb-1 md:mb-3">
                  HƯNG AUTO ĐÀ NẴNG • HUNGAUTO.COM
                </p>
                <h1 class="text-[16px] sm:text-[18px] md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-[1.2] md:leading-[1.15] mb-1.5 md:mb-4">
                  NÂNG TẦM ĐẲNG CẤP<br>
                  <span class="text-[#ff3b43]">NỘI THẤT & ĐỒ CHƠI Ô TÔ</span>
                </h1>
                <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-snug md:leading-relaxed mb-3 md:mb-7">
                  Màn hình Android, Camera 360, Độ đèn Bi Laser, Phim cách nhiệt 3M chính hãng. Lắp đặt chuẩn zin tại 102 Đường 3/2, Hải Châu, Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="#san-pham-all" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold transition-colors shadow-md">
                    Xem sản phẩm <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                  </a>
                  <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/35 text-white text-[11px] md:text-sm font-semibold transition-colors">
                    Nhận báo giá
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2 -->
          <div class="hero-slide-item">
            <img
              src="https://lh3.googleusercontent.com/d/1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3=w1920"
              alt="Combo nâng cấp xe sang tại Hưng Auto Đà Nẵng"
              onerror="handleImgError(this, '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', 'NANG+CAP+XE+HOI')"
              class="absolute inset-0 w-full h-full object-cover object-center"
            >
            <div class="absolute inset-0 bg-gradient-to-r from-[#180c0d]/95 via-[#141619]/82 to-[#141619]/45"></div>
            <div class="absolute inset-2.5 md:inset-6 border border-white/15 rounded-md pointer-events-none"></div>

            <div class="banner-safe-content">
              <div class="max-w-[92%] md:max-w-[60%] text-left">
                <p class="text-[10px] md:text-sm font-bold tracking-[0.14em] uppercase text-brand-gold mb-1 md:mb-3">
                  ƯU ĐÃI LẮP ĐẶT TRỌN GÓI • BẢO HÀNH ĐIỆN TỬ
                </p>
                <h2 class="text-[16px] sm:text-[18px] md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-[1.2] md:leading-[1.15] mb-1.5 md:mb-4">
                  COMBO ĐỘ XE CHUẨN ZIN<br>
                  <span class="text-[#ff3b43]">GIẢM ĐẾN 34% HÔM NAY</span>
                </h2>
                <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-snug md:leading-relaxed mb-3 md:mb-7">
                  Bọc ghế da Nappa, Thảm sàn Kata, Loa Sub Audison, Cửa hít Master Door. Đội ngũ kỹ thuật viên giàu kinh nghiệm — Hotline: 0934.999.760.
                </p>
                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold transition-colors shadow-md">
                    Đăng ký tư vấn <i class="fa-solid fa-paper-plane text-[10px] md:text-xs"></i>
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-6 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/35 text-white text-[11px] md:text-sm font-semibold transition-colors">
                    Dịch vụ độ xe
                  </a>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển trái / phải (hiện rõ trên desktop, gọn trên mobile) -->
        <button id="bannerPrevBtn" type="button" aria-label="Banner trước"
          class="hidden md:flex absolute left-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/45 hover:bg-brand-red text-white items-center justify-center transition-colors">
          <i class="fa-solid fa-chevron-left text-sm"></i>
        </button>
        <button id="bannerNextBtn" type="button" aria-label="Banner tiếp theo"
          class="hidden md:flex absolute right-4 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/45 hover:bg-brand-red text-white items-center justify-center transition-colors">
          <i class="fa-solid fa-chevron-right text-sm"></i>
        </button>

        <!-- Chấm điều hướng slide -->
        <div class="absolute bottom-2 md:bottom-5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToBanner(0)" aria-label="Slide 1" class="banner-dot w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-brand-red transition-all"></button>
          <button type="button" onclick="goToBanner(1)" aria-label="Slide 2" class="banner-dot w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         THANH THÔNG BÁO TRẠNG THÁI LỌC DANH MỤC (Chỉ hiện khi người dùng bấm lọc)
         ===================================================================== -->
    <div id="activeFilterBar" class="hidden bg-gray-100 border-b border-gray-200">
      <div class="flatsome-container py-2.5 flex flex-wrap items-center justify-between gap-2">
        <p class="text-xs md:text-sm text-brand-dark">
          Đang hiển thị danh mục: <strong id="activeFilterLabel" class="text-brand-red"></strong>
        </p>
        <button type="button" onclick="resetFilterAndScroll('san-pham-all')"
          class="text-xs font-semibold px-3 py-1.5 rounded bg-brand-dark text-white hover:bg-brand-red transition-colors">
          Xem tất cả sản phẩm
        </button>
      </div>
    </div>

    <!-- =====================================================================
         SECTION 2: DANH MỤC SẢN PHẨM TRANG CHỦ (CHUẨN FLATSOME)
         - Điện thoại: 2 cột
         - Máy tính: 4-5 cột
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ
         - % giảm giá góc trái bên trên
         ===================================================================== -->
    <div id="san-pham-all" class="flatsome-container py-6 md:py-10 space-y-9 md:space-y-12">

      <!-- KHU VỰC KẾT QUẢ LỌC RIÊNG (Khi chọn danh mục con hoặc tìm kiếm) -->
      <section id="filteredResultsSection" class="hidden">
        <div class="flatsome-section-title">
          <h2 id="filteredResultsTitle" class="flatsome-section-heading">KẾT QUẢ SẢN PHẨM</h2>
          <button type="button" onclick="resetFilterAndScroll('san-pham-all')" class="text-xs font-semibold text-brand-red hover:underline whitespace-nowrap">
            Xem tất cả <i class="fa-solid fa-rotate-left ml-1"></i>
          </button>
        </div>
        <div id="filteredResultsGrid" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-3.5 md:gap-4"></div>
      </section>

      <!-- NHÓM 1: Màn hình & Âm thanh -->
      <section id="cat-man-hinh" class="category-section">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">MÀN HÌNH & ÂM THANH</h2>
          <div class="hidden sm:flex items-center gap-3 text-xs text-gray-600">
            <button type="button" onclick="filterBySubCategory('man-hinh-android')" class="hover:text-brand-red font-medium">Màn hình Android</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('android-box')" class="hover:text-brand-red font-medium">Android Box</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('do-loa-am-thanh')" class="hover:text-brand-red font-medium">Độ loa & Âm thanh</button>
          </div>
        </div>
        <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-3.5 md:gap-4"></div>
      </section>

      <!-- NHÓM 2: Camera & Thiết bị an toàn -->
      <section id="cat-camera" class="category-section">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">CAMERA & THIẾT BỊ AN TOÀN</h2>
          <div class="hidden sm:flex items-center gap-3 text-xs text-gray-600">
            <button type="button" onclick="filterBySubCategory('camera-hanh-trinh')" class="hover:text-brand-red font-medium">Camera hành trình</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('camera-360')" class="hover:text-brand-red font-medium">Camera 360</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('cam-bien-ap-suat-lop')" class="hover:text-brand-red font-medium">Áp suất lốp</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('cam-bien-va-cham')" class="hover:text-brand-red font-medium">Cảm biến lùi</button>
          </div>
        </div>
        <div id="grid-camera-an-toan" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-3.5 md:gap-4"></div>
      </section>

      <!-- NHÓM 3: Nội thất & Tiện nghi trong xe -->
      <section id="cat-noi-that" class="category-section">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">NỘI THẤT & TIỆN NGHI TRONG XE</h2>
          <div class="hidden md:flex items-center gap-3 text-xs text-gray-600">
            <button type="button" onclick="filterBySubCategory('boc-ghe-da')" class="hover:text-brand-red font-medium">Bọc ghế da</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('tham-lot-san')" class="hover:text-brand-red font-medium">Thảm lót sàn</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('do-tran-sao')" class="hover:text-brand-red font-medium">Trần sao</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('cua-hit-cop-dien')" class="hover:text-brand-red font-medium">Cửa hít / Cốp điện</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('smartkey')" class="hover:text-brand-red font-medium">Smartkey</button>
          </div>
        </div>
        <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-3.5 md:gap-4"></div>
      </section>

      <!-- NHÓM 4: Độ đèn & Ngoại thất -->
      <section id="cat-do-den" class="category-section">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">ĐỘ ĐÈN & NGOẠI THẤT</h2>
          <div class="hidden sm:flex items-center gap-3 text-xs text-gray-600">
            <button type="button" onclick="filterBySubCategory('do-den-tang-sang')" class="hover:text-brand-red font-medium">Độ đèn tăng sáng</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('den-led-noi-that')" class="hover:text-brand-red font-medium">LED Ambient Light</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('phim-cach-nhiet')" class="hover:text-brand-red font-medium">Phim cách nhiệt</button>
            <span class="text-gray-300">|</span>
            <button type="button" onclick="filterBySubCategory('phu-kien-trang-tri')" class="hover:text-brand-red font-medium">Phụ kiện trang trí</button>
          </div>
        </div>
        <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-2.5 sm:gap-3.5 md:gap-4"></div>
      </section>

    </div>

    <!-- =====================================================================
         SECTION 3: DỊCH VỤ LẮP ĐẶT & ĐỘ XE (UX BUILDER 2 CỘT ĐƠN GIẢN)
         ===================================================================== -->
    <section id="dich-vu" class="bg-brand-lightBg py-8 md:py-12 border-y border-gray-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">DỊCH VỤ LẮP ĐẶT & ĐỘ XE CHUYÊN NGHIỆP</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5">
            <div class="rounded-lg overflow-hidden shadow-md border border-gray-200 bg-white">
              <img
                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1000"
                alt="Dịch vụ lắp đặt và độ xe tại Hưng Auto Đà Nẵng"
                onerror="handleImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'DICH+VU+HUNG+AUTO')"
                class="w-full h-64 sm:h-80 object-cover"
              >
            </div>
          </div>

          <div class="lg:col-span-7 space-y-4">
            <h3 class="text-lg md:text-2xl font-bold text-brand-dark">
              Quy Trình Lắp Đặt Chuẩn Zin — Không Cắt Trích Dây Điện Xe
            </h3>
            <p class="text-sm text-gray-600 leading-relaxed">
              Tại <strong>Hưng Auto (102 Đường 3/2, Hải Châu, Đà Nẵng)</strong>, mọi hạng mục nâng cấp từ màn hình Android, camera 360, độ đèn Bi Laser, dán phim cách nhiệt 3M đến bọc ghế da Nappa và độ âm thanh đều được thực hiện bởi đội ngũ kỹ thuật viên tay nghề cao, sử dụng giắc cắm zin 100% theo từng dòng xe.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
              <div class="bg-white p-3.5 rounded-lg border border-gray-200 flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center flex-shrink-0">
                  <i class="fa-solid fa-screwdriver-wrench text-sm"></i>
                </div>
                <div>
                  <h4 class="text-xs md:text-sm font-bold text-brand-dark">Lắp đặt an toàn tuyệt đối</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Giữ nguyên kết cấu điện zin, không ảnh hưởng bảo hành hãng.</p>
                </div>
              </div>
              <div class="bg-white p-3.5 rounded-lg border border-gray-200 flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center flex-shrink-0">
                  <i class="fa-solid fa-shield-halved text-sm"></i>
                </div>
                <div>
                  <h4 class="text-xs md:text-sm font-bold text-brand-dark">Bảo hành điện tử chính hãng</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Đại lý phân phối chính thức Zestech, Vietmap, 3M, CeraMAX, Aozoom.</p>
                </div>
              </div>
              <div class="bg-white p-3.5 rounded-lg border border-gray-200 flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center flex-shrink-0">
                  <i class="fa-solid fa-car-side text-sm"></i>
                </div>
                <div>
                  <h4 class="text-xs md:text-sm font-bold text-brand-dark">Trải nghiệm trực tiếp tại xưởng</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Thử ánh sáng đèn, kiểm tra mẫu da Nappa và chất âm loa trước khi lắp.</p>
                </div>
              </div>
              <div class="bg-white p-3.5 rounded-lg border border-gray-200 flex items-start gap-3">
                <div class="w-9 h-9 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center flex-shrink-0">
                  <i class="fa-solid fa-hand-holding-dollar text-sm"></i>
                </div>
                <div>
                  <h4 class="text-xs md:text-sm font-bold text-brand-dark">Báo giá minh bạch, tối ưu chi phí</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Niêm yết rõ ràng, miễn phí công lắp đặt hoàn thiện tại cửa hàng.</p>
                </div>
              </div>
            </div>

            <div class="pt-2">
              <a href="#form-bao-gia" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs md:text-sm font-bold transition-colors">
                Đặt lịch lắp đặt ngay <i class="fa-solid fa-calendar-check"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 4: HÌNH ẢNH THI CÔNG THỰC TẾ TẠI HƯNG AUTO (10 ẢNH THỰC TẾ)
         ===================================================================== -->
    <section id="anh-thuc-te" class="py-8 md:py-12 bg-white">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">HÌNH ẢNH THI CÔNG THỰC TẾ TẠI HƯNG AUTO</h2>
        </div>
        <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 5: GIỚI THIỆU HƯNG AUTO
         ===================================================================== -->
    <section id="gioi-thieu" class="py-8 md:py-12 bg-brand-lightBg border-t border-gray-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">GIỚI THIỆU VỀ HƯNG AUTO ĐÀ NẴNG</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3 text-sm text-gray-700 leading-relaxed">
            <p>
              <strong>Nội Thất Ô Tô Đà Nẵng — Hưng Auto</strong> tọa lạc tại <strong>102 Đường 3/2, Phường Thuận Phước, Quận Hải Châu, TP. Đà Nẵng</strong>, là trung tâm chuyên cung cấp, lắp đặt phụ kiện, đồ chơi và nâng cấp nội ngoại thất ô tô uy tín hàng đầu khu vực miền Trung.
            </p>
            <p>
              Với phương châm <em>“Hài lòng khách hàng là thành công của chúng tôi”</em>, Hưng Auto không ngừng cập nhật các công nghệ ô tô tiên tiến nhất: hệ thống giải trí đa phương tiện Zestech, Teyes, Gotech, OledPro; thiết bị an toàn Vietmap, 70mai, TexPad; giải pháp tăng sáng Bi Laser Xlight, Aozoom; phim cách nhiệt chính hãng 3M, CeraMAX; cùng dịch vụ may bọc ghế da Nappa, độ âm thanh Audison, Rainbow chuyên nghiệp.
            </p>
            <div class="grid grid-cols-3 gap-3 pt-2">
              <div class="bg-white rounded-lg p-3 text-center border border-gray-200">
                <div class="text-lg md:text-2xl font-extrabold text-brand-red">100%</div>
                <div class="text-[11px] md:text-xs text-gray-600 mt-0.5">Hàng chính hãng</div>
              </div>
              <div class="bg-white rounded-lg p-3 text-center border border-gray-200">
                <div class="text-lg md:text-2xl font-extrabold text-brand-red">5.0 ★</div>
                <div class="text-[11px] md:text-xs text-gray-600 mt-0.5">Đánh giá Google</div>
              </div>
              <div class="bg-white rounded-lg p-3 text-center border border-gray-200">
                <div class="text-lg md:text-2xl font-extrabold text-brand-red">08:00-19:30</div>
                <div class="text-[11px] md:text-xs text-gray-600 mt-0.5">Mở cửa cả tuần</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="grid grid-cols-2 gap-2.5">
              <img
                src="https://lh3.googleusercontent.com/d/1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8=w600"
                alt="Thi công nội thất tại Hưng Auto"
                onerror="handleImgError(this, '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', 'HUNG+AUTO')"
                class="w-full h-40 md:h-48 object-cover rounded-lg border border-gray-200 shadow-sm"
              >
              <img
                src="https://lh3.googleusercontent.com/d/1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ=w600"
                alt="Xưởng nâng cấp xe Hưng Auto"
                onerror="handleImgError(this, '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', 'HUNG+AUTO')"
                class="w-full h-40 md:h-48 object-cover rounded-lg border border-gray-200 shadow-sm"
              >
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM)
         ===================================================================== -->
    <section id="tin-tuc" class="py-8 md:py-12 bg-white border-t border-gray-100">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="flatsome-section-heading">TIN TỨC & KINH NGHIỆM ĐỘ XE</h2>
        </div>

        <div id="blogPostsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION 7: FORM YÊU CẦU & BÁO GIÁ + FANPAGE + GOOGLE MAP NGOÀI TRANG CHỦ
         ===================================================================== -->
    <section id="lien-he" class="py-8 md:py-12 bg-brand-lightBg border-t border-gray-200">
      <div class="flatsome-container space-y-8">

        <!-- Hàng 1: Form Yêu Cầu & Báo Giá + Fanpage Hưng Auto -->
        <div id="form-bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">

          <!-- Cột trái: Form Yêu Cầu & Báo Giá -->
          <div class="lg:col-span-7 bg-white rounded-lg border border-gray-200 shadow-sm p-5 md:p-6 flex flex-col justify-between">
            <div>
              <div class="flatsome-section-title">
                <h2 class="flatsome-section-heading">YÊU CẦU TƯ VẤN & BÁO GIÁ NHANH</h2>
              </div>
              <p class="text-xs md:text-sm text-gray-600 mb-4">
                Để lại thông tin dòng xe và hạng mục cần nâng cấp, kỹ thuật viên Hưng Auto sẽ gọi lại báo giá chi tiết và ưu đãi tốt nhất trong 5 phút.
              </p>

              <form id="quoteForm" class="space-y-3.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                      class="w-full px-3 py-2 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                  </div>
                  <div>
                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0934.999.760"
                      class="w-full px-3 py-2 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe & Đời xe</label>
                    <input id="qCar" type="text" placeholder="VD: Mazda CX-5 2024, VF5, Xpander..."
                      class="w-full px-3 py-2 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                  </div>
                  <div>
                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục quan tâm</label>
                    <select id="qService"
                      class="w-full px-3 py-2 text-sm border border-gray-300 rounded-md bg-white focus:outline-none focus:border-brand-red">
                      <option value="Màn hình Android / Android Box">Màn hình Android / Android Box</option>
                      <option value="Camera hành trình / Camera 360">Camera hành trình / Camera 360</option>
                      <option value="Độ loa & Âm thanh ô tô">Độ loa & Âm thanh ô tô</option>
                      <option value="Bọc ghế da Nappa / Thảm sàn">Bọc ghế da Nappa / Thảm sàn</option>
                      <option value="Độ đèn Bi Laser / LED nội thất">Độ đèn Bi Laser / LED nội thất</option>
                      <option value="Dán phim cách nhiệt 3M / CeraMAX">Dán phim cách nhiệt 3M / CeraMAX</option>
                      <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít / Cốp điện / Smartkey</option>
                      <option value="Tư vấn combo trọn gói">Tư vấn combo độ xe trọn gói</option>
                    </select>
                  </div>
                </div>

                <div>
                  <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu cụ thể</label>
                  <textarea id="qNote" rows="3" placeholder="Ghi chú thêm về sản phẩm, thời gian dự kiến ghé cửa hàng..."
                    class="w-full px-3 py-2 text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red"></textarea>
                </div>

                <button type="submit"
                  class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition-colors shadow-sm">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
                </button>
              </form>
            </div>
          </div>

          <!-- Cột phải: Fanpage Facebook Hưng Auto đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-lg border border-gray-200 shadow-sm p-5 md:p-6 flex flex-col">
            <div class="flatsome-section-title">
              <h2 class="flatsome-section-heading">FANPAGE HƯNG AUTO</h2>
            </div>

            <!-- Thẻ nhận diện Fanpage hiển thị rõ ràng -->
            <div class="flex items-center gap-3 p-3 rounded-lg bg-gray-50 border border-gray-200 mb-3">
              <img
                src="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w300"
                alt="Fanpage Hưng Auto"
                onerror="handleImgError(this, '1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm', 'HUNG+AUTO')"
                class="w-12 h-12 rounded-full object-contain bg-white border border-gray-200 p-1 flex-shrink-0"
              >
              <div class="min-w-0 flex-1">
                <a href="https://www.facebook.com/profile.php?id=100063613346691" target="_blank" rel="noopener noreferrer"
                  class="text-sm font-bold text-brand-dark hover:text-[#1877f2] block truncate">
                  Hưng Auto - Nội Thất Ô Tô Đà Nẵng
                </a>
                <p class="text-xs text-gray-500">102 Đường 3/2, Hải Châu, Đà Nẵng</p>
              </div>
              <a href="https://www.facebook.com/profile.php?id=100063613346691" target="_blank" rel="noopener noreferrer"
                class="px-3 py-1.5 rounded bg-[#1877f2] hover:bg-[#1465d1] text-white text-xs font-semibold flex-shrink-0">
                <i class="fa-brands fa-facebook-f mr-1"></i>Theo dõi
              </a>
            </div>

            <!-- Nhúng Facebook Page Plugin trực tiếp -->
            <div class="flex-1 w-full rounded-lg overflow-hidden border border-gray-200 bg-gray-50 min-h-[290px] flex flex-col">
              <iframe
                title="Fanpage Facebook Hưng Auto Đà Nẵng"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100063613346691&tabs=timeline&width=500&height=310&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full flex-1 min-h-[300px] border-0"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
              </iframe>
            </div>
          </div>

        </div>

        <!-- Hàng 2: Bản đồ Google Maps Hưng Auto 102 Đường 3/2, Hải Châu, Đà Nẵng ngoài trang chủ -->
        <div class="bg-white rounded-lg border border-gray-200 shadow-sm p-5 md:p-6">
          <div class="flatsome-section-title">
            <h2 class="flatsome-section-heading">BẢN ĐỒ CHỈ ĐƯỜNG — 102 ĐƯỜNG 3/2, HẢI CHÂU, ĐÀ NẴNG</h2>
            <a href="https://www.google.com/maps/search/?api=1&query=H%C6%B0ng+Auto+102+%C4%90%C6%B0%E1%BB%9Dng+3%2F2+H%E1%BA%A3i+Ch%C3%A2u+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank" rel="noopener noreferrer"
              class="text-xs font-bold text-brand-red hover:underline whitespace-nowrap">
              Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-1"></i>
            </a>
          </div>

          <div class="w-full h-[300px] md:h-[380px] rounded-lg overflow-hidden border border-gray-200">
            <iframe
              title="Bản đồ Google Map Hưng Auto 102 Đường 3/2 Hải Châu Đà Nẵng"
              src="https://maps.google.com/maps?q=H%C6%B0ng%20Auto%2C%20102%20%C4%90%C6%B0%E1%BB%9Dng%203%2F2%2C%20H%E1%BA%A3i%20Ch%C3%A2u%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- =======================================================================
       FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG, ĐỒNG BỘ MÀU LOGO)
       ======================================================================= -->
  <footer class="bg-brand-dark text-gray-300 border-t-4 border-brand-red">
    <div class="flatsome-container py-9 md:py-11">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7">

        <!-- Cột 1: Thông tin cửa hàng -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm=w300"
              alt="Logo Hưng Auto"
              onerror="handleImgError(this, '1LmTLVIc-Ji71Bn5OI6oSdbpCfouY5frm', 'HUNG+AUTO')"
              class="h-10 w-auto object-contain rounded bg-white px-1.5 py-0.5"
            >
            <div>
              <h3 class="text-base font-extrabold text-white">HƯNG AUTO</h3>
              <p class="text-[11px] text-brand-gold font-medium">hungauto.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-gray-400">
            Trung tâm nội thất, đồ chơi và nâng cấp phụ kiện ô tô chính hãng tại Đà Nẵng. Cam kết lắp đặt chuẩn zin, bảo hành uy tín.
          </p>
          <ul class="space-y-2 text-xs">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-brand-red mt-0.5"></i>
              <span>102 Đường 3/2, Phường Thuận Phước, Quận Hải Châu, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-brand-red"></i>
              <a href="tel:0934999760" class="font-bold text-white hover:text-brand-gold">0934.999.760</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-brand-red"></i>
              <span>hungauto.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-regular fa-clock text-brand-red"></i>
              <span>08:00 - 19:30 (Thứ 2 - Chủ Nhật)</span>
            </li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục chính -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-gray-700">DANH MỤC SẢN PHẨM</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-man-hinh" onclick="filterByCategory('man-hinh-am-thanh')" class="hover:text-white transition-colors">• Màn hình & Âm thanh</a></li>
            <li><a href="#cat-camera" onclick="filterByCategory('camera-an-toan')" class="hover:text-white transition-colors">• Camera & Thiết bị an toàn</a></li>
            <li><a href="#cat-noi-that" onclick="filterByCategory('noi-that-tien-nghi')" class="hover:text-white transition-colors">• Nội thất & Tiện nghi trong xe</a></li>
            <li><a href="#cat-do-den" onclick="filterByCategory('do-den-ngoai-that')" class="hover:text-white transition-colors">• Độ đèn & Ngoại thất</a></li>
            <li><a href="#dich-vu" class="hover:text-white transition-colors">• Dịch vụ lắp đặt & Độ xe</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-gray-700">HỖ TRỢ KHÁCH HÀNG</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">• Giới thiệu Hưng Auto</a></li>
            <li><a href="#anh-thuc-te" class="hover:text-white transition-colors">• Hình ảnh thi công thực tế</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">• Tin tức & Kinh nghiệm độ xe</a></li>
            <li><a href="#form-bao-gia" class="hover:text-white transition-colors">• Yêu cầu tư vấn & Báo giá</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">• Bản đồ chỉ đường cửa hàng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối trực tuyến -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-gray-700">KẾT NỐI VỚI HƯNG AUTO</h4>
          <p class="text-xs text-gray-400 mb-3">
            Nhắn tin trực tiếp qua Zalo hoặc Fanpage Facebook để xem hình ảnh lắp đặt thực tế trên đúng dòng xe của bạn.
          </p>
          <div class="flex flex-wrap gap-2">
            <a href="https://www.facebook.com/profile.php?id=100063613346691" target="_blank" rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 px-3 py-2 rounded bg-[#1877f2] hover:bg-[#1465d1] text-white text-xs font-semibold">
              <i class="fa-brands fa-facebook-f"></i> Facebook
            </a>
            <a href="https://zalo.me/0934999760" target="_blank" rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 px-3 py-2 rounded bg-[#0068ff] hover:bg-[#0055d4] text-white text-xs font-semibold">
              <i class="fa-solid fa-comment-dots"></i> Zalo
            </a>
            <a href="tel:0934999760"
              class="inline-flex items-center gap-1.5 px-3 py-2 rounded bg-brand-red hover:bg-brand-redDark text-white text-xs font-semibold">
              <i class="fa-solid fa-phone"></i> 0934.999.760
            </a>
          </div>
        </div>

      </div>
    </div>

    <div class="bg-[#0d0f11] py-3.5 border-t border-gray-800">
      <div class="flatsome-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
        <p>© 2026 <strong class="text-white">Hưng Auto (hungauto.com)</strong>. Bản quyền thuộc về Nội Thất Ô Tô Hưng Auto Đà Nẵng.</p>
        <p>Địa chỉ: 102 Đường 3/2, Hải Châu, Đà Nẵng • Hotline: 0934.999.760</p>
      </div>
    </div>
  </footer>

  <!-- =======================================================================
       CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (Tương thích Mobile & PC)
       ======================================================================= -->
  <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">

    <!-- Nút Lên đầu trang -->
    <button id="scrollTopBtn" type="button" aria-label="Lên đầu trang" onclick="window.scrollTo({top: 0, behavior: 'smooth'})"
      class="hidden w-10 h-10 md:w-11 md:h-11 rounded-full bg-brand-dark/90 hover:bg-brand-red text-white shadow-lg flex items-center justify-center transition-all">
      <i class="fa-solid fa-arrow-up text-sm"></i>
    </button>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/profile.php?id=100063613346691" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Hưng Auto"
      class="group flex items-center gap-2">
      <span class="hidden md:inline-block px-2.5 py-1 rounded-full bg-white text-[#1877f2] text-xs font-bold shadow-md border border-gray-100 opacity-0 group-hover:opacity-100 transition-opacity">
        Facebook Hưng Auto
      </span>
      <span class="relative w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#1877f2] hover:bg-[#1465d1] text-white shadow-lg flex items-center justify-center transition-transform hover:scale-105">
        <i class="fa-brands fa-facebook-f text-lg md:text-xl"></i>
      </span>
    </a>

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0934999760" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo Hưng Auto"
      class="group flex items-center gap-2">
      <span class="hidden md:inline-block px-2.5 py-1 rounded-full bg-white text-[#0068ff] text-xs font-bold shadow-md border border-gray-100 opacity-0 group-hover:opacity-100 transition-opacity">
        Chat Zalo 0934.999.760
      </span>
      <span class="relative w-11 h-11 md:w-12 md:h-12 rounded-full bg-[#0068ff] hover:bg-[#0055d4] text-white shadow-lg flex items-center justify-center font-extrabold text-xs md:text-[13px] tracking-tight transition-transform hover:scale-105">
        Zalo
      </span>
    </a>

    <!-- Nút Hotline nổi bật có vòng tỏa sáng -->
    <a href="tel:0934999760" aria-label="Gọi Hotline 0934.999.760"
      class="group flex items-center gap-2">
      <span class="hidden md:inline-block px-3 py-1.5 rounded-full bg-brand-red text-white text-xs font-extrabold shadow-lg">
        0934.999.760
      </span>
      <span class="relative floating-pulse w-11 h-11 md:w-12 md:h-12 rounded-full bg-brand-red hover:bg-brand-redDark text-white shadow-xl flex items-center justify-center transition-transform hover:scale-105">
        <i class="fa-solid fa-phone-volume text-base md:text-lg"></i>
      </span>
    </a>

  </div>

  <!-- =======================================================================
       MODAL XEM NHANH CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW)
       ======================================================================= -->
  <div id="productModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/65 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-3xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeProductModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white text-gray-700 flex items-center justify-center transition-colors">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="productModalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =======================================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ======================================================================= -->
  <div id="blogModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/65 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeBlogModal()" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white text-gray-700 flex items-center justify-center transition-colors">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="blogModalBody" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- =======================================================================
       LIGHTBOX XEM ẢNH THI CÔNG THỰC TẾ PHÓNG TO
       ======================================================================= -->
  <div id="lightboxModal" class="fixed inset-0 z-[95] hidden items-center justify-center bg-black/85 p-3" onclick="closeLightbox()">
    <button type="button" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-brand-red text-white flex items-center justify-center">
      <i class="fa-solid fa-xmark text-lg"></i>
    </button>
    <img id="lightboxImg" src="" alt="Ảnh thực tế Hưng Auto" class="max-w-[95vw] max-h-[88vh] rounded-lg object-contain shadow-2xl" onclick="event.stopPropagation()">
  </div>

  <!-- =======================================================================
       NGĂN KÉO GIỎ HÀNG (FLATSOME CART DRAWER)
       ======================================================================= -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/55 z-[85] hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[90] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-dark text-white border-b-2 border-brand-red">
      <h3 class="text-sm font-bold uppercase tracking-wide"><i class="fa-solid fa-cart-shopping mr-2 text-brand-gold"></i>Giỏ hàng của bạn</h3>
      <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-600">Tạm tính:</span>
        <span id="cartTotalPrice" class="text-base font-extrabold text-brand-red">0₫</span>
      </div>
      <button type="button" onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition-colors">
        GỬI ĐƠN ĐẶT LỊCH LẮP ĐẶT
      </button>
    </div>
  </aside>

  <!-- =======================================================================
       HỘP THÔNG BÁO TOAST (KHÔNG DÙNG alert())
       ======================================================================= -->
  <div id="toastNotification" class="fixed top-4 right-4 z-[100] hidden max-w-xs sm:max-w-sm bg-brand-dark text-white px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-red text-xs sm:text-sm">
    <div class="flex items-start gap-2.5">
      <i class="fa-solid fa-circle-check text-green-400 mt-0.5 text-base"></i>
      <span id="toastMessage"></span>
    </div>
  </div>

  <!-- =======================================================================
       JAVASCRIPT LOGIC: DỮ LIỆU SẢN PHẨM, BANNER 3S, LỌC, TÌM KIẾM, GIỎ HÀNG
       ======================================================================= -->
  <script>
    /* -----------------------------------------------------------------------
       HÀM HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH + FALLBACK TỰ ĐỘNG
       ----------------------------------------------------------------------- */
    function getDriveUrl(id, size = 'w800') {
      return `https://lh3.googleusercontent.com/d/${id}=${size}`;
    }

    function handleImgError(imgEl, driveId, fallbackText) {
      try {
        const step = Number(imgEl.dataset.errStep || '0');
        if (step === 0) {
          imgEl.dataset.errStep = '1';
          imgEl.src = `https://drive.google.com/thumbnail?id=${driveId}&sz=w800`;
        } else if (step === 1) {
          imgEl.dataset.errStep = '2';
          const safeText = encodeURIComponent(fallbackText || 'HUNG AUTO');
          imgEl.src = `https://placehold.co/600x600/f3f4f6/22252a?text=${safeText}`;
        }
      } catch (e) {
        imgEl.onerror = null;
      }
    }

    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    function calcDiscountPercent(oldPrice, salePrice) {
      if (!oldPrice || oldPrice <= salePrice) return 0;
      return Math.round(((oldPrice - salePrice) / oldPrice) * 100);
    }

    /* -----------------------------------------------------------------------
       DANH SÁCH ĐẦY ĐỦ 23 SẢN PHẨM CHÍNH XÁC THEO YÊU CẦU
       ----------------------------------------------------------------------- */
    const PRODUCTS = [
      // 1. Màn hình & Âm thanh
      {
        id: 'p1',
        name: 'Màn Hình Z100 Zestech',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        oldPrice: 8400000,
        price: 7400000,
        warranty: 'Bảo hành điện tử chính hãng 24 tháng (Lỗi 1 đổi 1 trong 12 tháng)',
        desc: 'Màn hình Android Zestech Z100 chính hãng trang bị ra lệnh giọng nói Kiki thông minh, tích hợp bản đồ dẫn đường cảnh báo tốc độ, chạy đa nhiệm mượt mà và tặng kèm sim 4G, camera hành trình khi lắp đặt tại Hưng Auto.'
      },
      {
        id: 'p2',
        name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
        oldPrice: 4500000,
        price: 2990000,
        warranty: 'Bảo hành chính hãng 18 tháng',
        desc: 'Màn hình quốc dân OledPro A3 Platinum sử dụng tấm nền QLED HD sắc nét, kết nối 4G, Apple CarPlay, hỗ trợ chia đôi màn hình và tương thích lắp đặt chuẩn giắc zin cho đa số dòng xe phổ thông.'
      },
      {
        id: 'p3',
        name: 'Màn hình ô tô thông minh Gotech G3',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
        oldPrice: 6500000,
        price: 5800000,
        warranty: 'Bảo hành chính hãng 24 tháng 1 đổi 1',
        desc: 'Gotech G3 sở hữu CPU 8 nhân mạnh mẽ, hỗ trợ trợ lý ảo Gotech Assistant & Kiki, định vị quản lý xe qua điện thoại, âm thanh DSP sống động và giao diện sang trọng dễ thao tác.'
      },
      {
        id: 'p4',
        name: 'Màn Hình Teyes CC4 Pro',
        category: 'man-hinh-am-thanh',
        subCategory: 'man-hinh-android',
        subLabel: 'Màn hình Android ô tô',
        driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
        oldPrice: 26990000,
        price: 23990000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Siêu phẩm màn hình cao cấp Teyes CC4 Pro với cấu hình RAM 8GB/12GB siêu mượt, màn hình độ phân giải siêu nét, hệ thống âm thanh DSP chuẩn phòng thu và mô phỏng 3D trực quan theo thời gian thực.'
      },
      {
        id: 'p5',
        name: 'Android Box Texpad TP650 Plus',
        category: 'man-hinh-am-thanh',
        subCategory: 'android-box',
        subLabel: 'Android Box ô tô',
        driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
        oldPrice: 7800000,
        price: 6500000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ bằng 1 thao tác cắm cổng USB. Giữ nguyên 100% màn hình và âm thanh nguyên bản của xe.'
      },
      {
        id: 'p6',
        name: 'Loa Sub ô tô Audison APBX 10DS',
        category: 'man-hinh-am-thanh',
        subCategory: 'do-loa-am-thanh',
        subLabel: 'Độ loa & Âm thanh',
        driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
        oldPrice: 10000000,
        price: 8500000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Loa siêu trầm thương hiệu Ý Audison APBX 10DS thiết kế thùng kín nhỏ gọn đặt cốp gọn gàng, mang đến dải âm trầm sâu, chắc lực và cực kỳ chi tiết cho khoang nội thất ô tô.'
      },
      {
        id: 'p7',
        name: 'Loa cánh Rainbow SL C6.2',
        category: 'man-hinh-am-thanh',
        subCategory: 'do-loa-am-thanh',
        subLabel: 'Độ loa & Âm thanh',
        driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
        oldPrice: 8200000,
        price: 7050000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Bộ loa cánh phân tần 2 đường tiếng Rainbow SL C6.2 công nghệ Đức giúp nâng cấp chất âm trong trẻo, vocal tách bạch, lắp đặt vừa khít vị trí loa zin trên cánh cửa xe.'
      },

      // 2. Camera & Thiết bị an toàn
      {
        id: 'p8',
        name: 'Camera hành trình Vietmap S720',
        category: 'camera-an-toan',
        subCategory: 'camera-hanh-trinh',
        subLabel: 'Camera hành trình',
        driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
        oldPrice: 3990000,
        price: 3590000,
        warranty: 'Bảo hành chính hãng 12 tháng',
        desc: 'Ghi hình kép toàn cảnh trước 4K Ultra HD 2160p và sau Full HD, kết nối Wi-Fi 6 truyền tải video siêu nhanh, cảnh báo biển báo giao thông và camera phạt nguội chính xác.'
      },
      {
        id: 'p9',
        name: 'Camera hành trình 70mai A800SE SpeedEye',
        category: 'camera-an-toan',
        subCategory: 'camera-hanh-trinh',
        subLabel: 'Camera hành trình',
        driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
        oldPrice: 3690000,
        price: 3190000,
        warranty: 'Bảo hành chính hãng 12 tháng',
        desc: 'Camera hành trình 70mai A800SE SpeedEye độ phân giải 4K thực sắc nét cả ngày lẫn đêm, hỗ trợ cảnh báo lệch làn ADAS, ghi hình đỗ xe 24/7 và tích hợp GPS hiển thị tốc độ.'
      },
      {
        id: 'p10',
        name: 'Camera 360 ô tô TexPad Zone 4 Plus',
        category: 'camera-an-toan',
        subCategory: 'camera-360',
        subLabel: 'Camera 360 độ ô tô',
        driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
        oldPrice: 12800000,
        price: 10800000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Hệ thống 4 mắt camera Sony góc rộng hiển thị toàn cảnh xung quanh xe, xóa hoàn toàn điểm mù khi vào hẻm nhỏ hoặc lùi chuồng, kiêm chức năng ghi hành trình 4 phía.'
      },
      {
        id: 'p11',
        name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
        category: 'camera-an-toan',
        subCategory: 'cam-bien-ap-suat-lop',
        subLabel: 'Cảm biến áp suất lốp (TPMS)',
        driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
        oldPrice: 3000000,
        price: 2700000,
        warranty: 'Bảo hành chính hãng 36 tháng',
        desc: 'Van cảm biến gắn trong siêu bền, đo áp suất và nhiệt độ 4 bánh liên tục theo thời gian thực, cảnh báo tức thì khi lốp non hơi hoặc quá nhiệt, đa dạng tùy chọn màn hình hiển thị.'
      },
      {
        id: 'p12',
        name: 'Cảm biến lùi TexPad Zone 3 Sensor',
        category: 'camera-an-toan',
        subCategory: 'cam-bien-va-cham',
        subLabel: 'Cảm biến va chạm / Điểm mù',
        driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
        oldPrice: 4800000,
        price: 4200000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Cảm biến va chạm độ nhạy cao phát hiện vật cản chính xác từ sớm bằng âm thanh và vạch khoảng cách, hỗ trợ lái xe lùi đỗ an toàn tuyệt đối trong không gian hẹp.'
      },

      // 3. Nội thất & Tiện nghi trong xe
      {
        id: 'p13',
        name: 'Bọc Ghế Da Ô Tô Nappa',
        category: 'noi-that-tien-nghi',
        subCategory: 'boc-ghe-da',
        subLabel: 'Bọc ghế da ô tô',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        oldPrice: 9500000,
        price: 8200000,
        warranty: 'Bảo hành bong tróc, đường may 36 tháng',
        desc: 'Da Nappa cao cấp bề mặt mịn màng, thoáng khí, không mùi và êm ái như xe sang. May đo chuẩn phom theo từng dòng xe, đa dạng phối màu thể thao hoặc sang trọng tại Hưng Auto.'
      },
      {
        id: 'p14',
        name: 'Bọc ghế da công nghiệp cho ô tô',
        category: 'noi-that-tien-nghi',
        subCategory: 'boc-ghe-da',
        subLabel: 'Bọc ghế da ô tô',
        driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
        oldPrice: 6500000,
        price: 5500000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Chất liệu da công nghiệp loại 1 bền bỉ, chống thấm nước, dễ dàng vệ sinh, khắc phục hoàn toàn tình trạng bám bụi và ám mùi của ghế nỉ nguyên bản với chi phí hợp lý.'
      },
      {
        id: 'p15',
        name: 'Thảm Lót Sàn ô tô Kata',
        category: 'noi-that-tien-nghi',
        subCategory: 'tham-lot-san',
        subLabel: 'Thảm lót sàn ô tô',
        driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
        oldPrice: 2490000,
        price: 1990000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Thảm lót sàn PVC nguyên sinh cao cấp Kata không mùi, không thấm nước, cắt CNC vừa khít sàn từng dòng xe 4-5-7 chỗ, chống trượt an toàn và độ bền lên đến 10 năm.'
      },
      {
        id: 'p16',
        name: 'Thảm lót sàn ô tô Kardo',
        category: 'noi-that-tien-nghi',
        subCategory: 'tham-lot-san',
        subLabel: 'Thảm lót sàn ô tô',
        driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
        oldPrice: 2400000,
        price: 2000000,
        warranty: 'Bảo hành chính hãng 18 tháng',
        desc: 'Thảm nhựa đúc khuôn 3D TPE Kardo thiết kế tràn viền giữ bụi bẩn và nước cực tốt, thân thiện môi trường, không gây mùi khó chịu dưới thời tiết nắng nóng Đà Nẵng.'
      },
      {
        id: 'p17',
        name: 'Led trần sao rơi (360 bóng)',
        category: 'noi-that-tien-nghi',
        subCategory: 'do-tran-sao',
        subLabel: 'Độ trần sao / Bọc trần da lộn',
        driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
        oldPrice: 7500000,
        price: 6200000,
        warranty: 'Bảo hành 24 tháng',
        desc: 'Độ trần sao rơi 360 điểm sợi quang kết hợp hiệu ứng sao băng lung linh phong cách Rolls-Royce, điều chỉnh hàng triệu màu sắc và nhịp nháy theo nhạc qua điện thoại.'
      },
      {
        id: 'p18',
        name: 'Cửa hít ô tô tự động Master Door',
        category: 'noi-that-tien-nghi',
        subCategory: 'cua-hit-cop-dien',
        subLabel: 'Cửa hít / Cốp điện tự động',
        driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
        oldPrice: 16000000,
        price: 14000000,
        warranty: 'Bảo hành chính hãng 36 tháng',
        desc: 'Cơ cấu cửa hít tự động Master Door đóng cửa êm ái không tiếng ồn (<10dB), tích hợp cảm biến chống kẹt thông minh, lắp đặt Plug & Play 100% zin cho 4 cánh cửa.'
      },
      {
        id: 'p19',
        name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
        category: 'noi-that-tien-nghi',
        subCategory: 'smartkey',
        subLabel: 'Đề nổ từ xa Smartkey',
        driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
        oldPrice: 5500000,
        price: 4600000,
        warranty: 'Bảo hành chính hãng 24 tháng',
        desc: 'Nâng cấp nút bấm Start/Stop, đề nổ làm mát xe từ xa trước khi lên xe, tự động khóa/mở cửa khi lại gần hoặc rời xa, tích hợp điều khiển tiện lợi qua ứng dụng điện thoại.'
      },

      // 4. Độ đèn & Ngoại thất
      {
        id: 'p20',
        name: 'Đèn bi Laser Mini Xlight F+ Ultra',
        category: 'do-den-ngoai-that',
        subCategory: 'do-den-tang-sang',
        subLabel: 'Độ đèn tăng sáng',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        oldPrice: 11500000,
        price: 9800000,
        warranty: 'Bảo hành điện tử chính hãng 36 tháng',
        desc: 'Bi Laser Mini 1.8 inch Xlight F+ Ultra chuyên trị các dòng xe chóa hẹp, ánh sáng cos rộng mịn đường cắt sắc nét không chói xe đối diện và pha Laser chiếu xa vượt trội.'
      },
      {
        id: 'p21',
        name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
        category: 'do-den-ngoai-that',
        subCategory: 'den-led-noi-that',
        subLabel: 'Đèn LED nội thất Ambient Light',
        driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
        oldPrice: 4200000,
        price: 3500000,
        warranty: 'Bảo hành 18 tháng',
        desc: 'Bộ LED viền nội thất Ambient Light V3 với thanh dẫn sáng cực mịn (không bị lộ hạt LED), 64 màu tùy biến chạy hiệu ứng chào mừng và đồng bộ theo điệu nhạc.'
      },
      {
        id: 'p22',
        name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
        category: 'do-den-ngoai-that',
        subCategory: 'phim-cach-nhiet',
        subLabel: 'Dán phim cách nhiệt',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        oldPrice: 3800000,
        price: 3200000,
        warranty: 'Bảo hành điện tử 3M chính hãng 10 năm',
        desc: 'Phim quang học 200 lớp 3M Crystalline CR20 loại bỏ đến 99.9% tia UV và ngăn nhiệt hồng ngoại vượt trội, tạo không gian riêng tư mát mẻ mà vẫn đảm bảo tầm nhìn rõ nét từ bên trong.'
      },
      {
        id: 'p23',
        name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
        category: 'do-den-ngoai-that',
        subCategory: 'phu-kien-trang-tri',
        subLabel: 'Phụ kiện trang trí',
        driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
        oldPrice: 650000,
        price: 490000,
        warranty: 'Bảo hành keo dán & chất liệu 12 tháng',
        desc: 'Bộ vè che mưa nhựa ABS đúc nguyên khối bền dẻo, viền chỉ Inox sáng bóng tạo điểm nhấn sang trọng, giúp hé kính thông gió khi trời mưa không bị tạt nước vào khoang xe.'
      }
    ];

    /* -----------------------------------------------------------------------
       10 HÌNH ẢNH THI CÔNG THỰC TẾ TẠI HƯNG AUTO
       ----------------------------------------------------------------------- */
    const REAL_GALLERY = [
      { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', caption: 'Thi công thực tế tại Hưng Auto 102 Đường 3/2' },
      { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', caption: 'Nâng cấp nội thất & phụ kiện ô tô Đà Nẵng' },
      { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', caption: 'Lắp đặt màn hình & thiết bị công nghệ chuẩn zin' },
      { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', caption: 'Chăm sóc & hoàn thiện nội thất xe tại xưởng' },
      { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', caption: 'Kỹ thuật viên Hưng Auto thi công tỉ mỉ' },
      { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', caption: 'Nâng cấp ánh sáng & phụ kiện ngoại thất' },
      { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', caption: 'Kiểm tra chất lượng bàn giao xe cho khách' },
      { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', caption: 'Lắp đặt hoàn thiện đồ chơi xe hơi cao cấp' },
      { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', caption: 'Không gian thi công chuyên nghiệp tại Hưng Auto' },
      { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', caption: 'Bàn giao xe nâng cấp tại 102 Đường 3/2, Đà Nẵng' }
    ];

    /* -----------------------------------------------------------------------
       DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ
       ----------------------------------------------------------------------- */
    const BLOG_POSTS = [
      {
        id: 'b1',
        title: 'Kinh nghiệm chọn màn hình Android ô tô chuẩn zin năm 2026',
        date: '10/12/2026',
        driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
        excerpt: 'So sánh chi tiết Zestech Z100, OledPro A3 Platinum, Gotech G3 và Teyes CC4 Pro giúp chủ xe chọn đúng tầm giá và nhu cầu sử dụng.',
        content: 'Khi nâng cấp màn hình Android ô tô tại Đà Nẵng, chủ xe nên quan tâm 4 yếu tố chính: cấu hình RAM/ROM, độ phân giải QLED/2K, khả năng tích hợp camera 360 và chế độ bảo hành điện tử. Tại Hưng Auto (102 Đường 3/2), toàn bộ sản phẩm Zestech, Gotech, OledPro và Teyes đều lắp đặt hoàn toàn bằng giắc zin theo xe, không đấu nối trích dây.'
      },
      {
        id: 'b2',
        title: 'Dán phim cách nhiệt 3M Crystalline tại Đà Nẵng: Có đáng đầu tư?',
        date: '04/12/2026',
        driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
        excerpt: 'Thời tiết nắng gắt miền Trung khiến khoang xe nhanh hầm nóng. Tìm hiểu khả năng cản tia UV 99.9% của phim 3M CR20 chính hãng.',
        content: 'Phim cách nhiệt 3M Crystalline sử dụng công nghệ quang học 200 lớp phi kim loại, hoàn toàn không cản sóng GPS hay thẻ thu phí không dừng ePass/VETC. Hưng Auto là đại lý phân phối chính hãng giúp khách hàng kiểm tra trực tiếp thông số cản nhiệt bằng máy đo chuyên dụng trước khi thi công trong phòng kín tiêu chuẩn.'
      },
      {
        id: 'b3',
        title: 'Độ đèn Bi Laser Mini Xlight F+ Ultra có đăng kiểm được không?',
        date: '28/11/2026',
        driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
        excerpt: 'Giải đáp chi tiết quy chuẩn ánh sáng, đường cắt chống chói và kỹ thuật căn chỉnh đèn tăng sáng an toàn khi di chuyển ban đêm.',
        content: 'Bi Laser Mini Xlight F+ Ultra được thiết kế nhỏ gọn lắp đặt vừa khít cho các xe chóa đèn hẹp mà không cần đục khoét chóa nguyên bản. Khi được căn chỉnh chuẩn tiêu cự bằng bảng canh chuyên dụng tại Hưng Auto, ánh sáng có mặt cắt sắc nét, không gây chói mắt xe ngược chiều và đảm bảo an toàn tối đa trên đường trường.'
      },
      {
        id: 'b4',
        title: 'Bọc ghế da Nappa & Lót sàn Kata: Bí quyết giữ nội thất xe luôn mới',
        date: '19/11/2026',
        driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
        excerpt: 'Lợi ích khi kết hợp bọc ghế da Nappa cao cấp cùng thảm sàn PVC nguyên sinh Kata giúp khoang cabin sang trọng và sạch mùi.',
        content: 'Ghế nỉ nguyên bản rất dễ bám mồ hôi và ẩm mốc vào mùa mưa Đà Nẵng. Nâng cấp bọc ghế da Nappa kết hợp thảm sàn Kata hoặc Kardo không chỉ giúp vệ sinh dễ dàng trong 5 phút mà còn nâng tầm thẩm mỹ khoang lái êm ái, đẳng cấp hơn hẳn.'
      }
    ];

    /* -----------------------------------------------------------------------
       TẠO HTML CARD SẢN PHẨM CHUẨN THEME FLATSOME
       - Ảnh vuông gọn gàng, % giảm giá ở góc trái bên trên
       - Tên sản phẩm chữ nhỏ, hiển thị đầy đủ không mất chữ
       - Giá gốc gạch ngang + giá khuyến mãi nổi bật kiểu Flatsome
       ----------------------------------------------------------------------- */
    function createProductCardHTML(product) {
      const discount = calcDiscountPercent(product.oldPrice, product.price);
      return `
        <article class="flatsome-product-card">
          <div class="relative aspect-square bg-gray-50 overflow-hidden cursor-pointer group" onclick="openProductModal('${product.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${getDriveUrl(product.driveId, 'w600')}"
              alt="${product.name}"
              loading="lazy"
              onerror="handleImgError(this, '${product.driveId}', 'HUNG+AUTO')"
              class="w-full h-full object-contain p-2 sm:p-2.5 transition-transform duration-300 group-hover:scale-105 bg-white"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
            <div>
              <p class="text-[10px] uppercase tracking-wide text-gray-400 mb-0.5">${product.subLabel}</p>
              <h3 class="flatsome-product-name cursor-pointer" onclick="openProductModal('${product.id}')">
                ${product.name}
              </h3>
            </div>
            <div class="pt-1 border-t border-gray-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                ${product.oldPrice > product.price ? `<span class="text-[11px] text-gray-400 line-through">${formatVND(product.oldPrice)}</span>` : ''}
                <span class="text-[13px] sm:text-[14px] font-bold text-brand-red">${formatVND(product.price)}</span>
              </div>
              <button type="button" onclick="addToCart('${product.id}')"
                class="w-full py-1.5 px-2 rounded border border-brand-red text-brand-red hover:bg-brand-red hover:text-white text-[11px] sm:text-xs font-semibold transition-colors flex items-center justify-center gap-1">
                <i class="fa-solid fa-cart-plus text-[10px]"></i> Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /* -----------------------------------------------------------------------
       RENDER TẤT CẢ CÁC KHU VỰC TRANG CHỦ
       ----------------------------------------------------------------------- */
    function renderAllCategories() {
      const catIds = ['man-hinh-am-thanh', 'camera-an-toan', 'noi-that-tien-nghi', 'do-den-ngoai-that'];
      catIds.forEach(cat => {
        const container = document.getElementById(`grid-${cat}`);
        if (!container) return;
        const items = PRODUCTS.filter(p => p.category === cat);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });
    }

    function renderRealGallery() {
      const container = document.getElementById('realGalleryGrid');
      if (!container) return;
      container.innerHTML = REAL_GALLERY.map(img => `
        <div class="group relative aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer shadow-sm"
             onclick="openLightbox('${getDriveUrl(img.id, 'w1200')}', '${img.caption}')">
          <img
            src="${getDriveUrl(img.id, 'w600')}"
            alt="${img.caption}"
            loading="lazy"
            onerror="handleImgError(this, '${img.id}', 'ANH+THUC+TE')"
            class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
          >
          <div class="absolute inset-0 bg-black/0 group-hover:bg-black/25 transition-colors flex items-center justify-center">
            <span class="w-8 h-8 rounded-full bg-white/90 text-brand-dark flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity">
              <i class="fa-solid fa-magnifying-glass-plus text-xs"></i>
            </span>
          </div>
        </div>
      `).join('');
    }

    function renderBlogPosts() {
      const container = document.getElementById('blogPostsGrid');
      if (!container) return;
      container.innerHTML = BLOG_POSTS.map(post => `
        <article class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col cursor-pointer"
                 onclick="openBlogModal('${post.id}')">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
            <img
              src="${getDriveUrl(post.driveId, 'w600')}"
              alt="${post.title}"
              loading="lazy"
              onerror="handleImgError(this, '${post.driveId}', 'TIN+TUC')"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            >
          </div>
          <div class="p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
              <h3 class="text-sm font-bold text-brand-flatsomeTitle hover:text-brand-red leading-snug mb-1.5">
                ${post.title}
              </h3>
              <p class="text-xs text-gray-600 leading-relaxed">${post.excerpt}</p>
            </div>
            <div class="pt-3 mt-2 border-t border-gray-100 text-xs font-semibold text-brand-red">
              Đọc chi tiết <i class="fa-solid fa-angle-right ml-1"></i>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* -----------------------------------------------------------------------
       LỌC THEO DANH MỤC / DANH MỤC CON
       ----------------------------------------------------------------------- */
    const SUB_LABELS = {
      'man-hinh-android': 'Màn hình Android ô tô',
      'android-box': 'Android Box ô tô',
      'do-loa-am-thanh': 'Độ loa & Âm thanh',
      'camera-hanh-trinh': 'Camera hành trình',
      'camera-360': 'Camera 360 độ ô tô',
      'cam-bien-ap-suat-lop': 'Cảm biến áp suất lốp (TPMS)',
      'cam-bien-va-cham': 'Cảm biến va chạm / Điểm mù',
      'boc-ghe-da': 'Bọc ghế da ô tô',
      'tham-lot-san': 'Thảm lót sàn ô tô',
      'do-tran-sao': 'Độ trần sao / Bọc trần da lộn',
      'cua-hit-cop-dien': 'Cửa hít / Cốp điện tự động',
      'smartkey': 'Đề nổ từ xa Smartkey',
      'do-den-tang-sang': 'Độ đèn tăng sáng',
      'den-led-noi-that': 'Đèn LED nội thất Ambient Light',
      'phim-cach-nhiet': 'Dán phim cách nhiệt',
      'phu-kien-trang-tri': 'Phụ kiện trang trí ngoại thất'
    };

    const CAT_LABELS = {
      'man-hinh-am-thanh': 'Màn hình & Âm thanh',
      'camera-an-toan': 'Camera & Thiết bị an toàn',
      'noi-that-tien-nghi': 'Nội thất & Tiện nghi trong xe',
      'do-den-ngoai-that': 'Độ đèn & Ngoại thất'
    };

    function showFilteredProducts(list, label) {
      const filterBar = document.getElementById('activeFilterBar');
      const filterLabel = document.getElementById('activeFilterLabel');
      const filteredSection = document.getElementById('filteredResultsSection');
      const filteredTitle = document.getElementById('filteredResultsTitle');
      const filteredGrid = document.getElementById('filteredResultsGrid');

      document.querySelectorAll('.category-section').forEach(sec => sec.classList.add('hidden'));
      filterBar.classList.remove('hidden');
      filteredSection.classList.remove('hidden');

      filterLabel.textContent = label;
      filteredTitle.textContent = `${label} (${list.length} sản phẩm)`;

      if (list.length === 0) {
        filteredGrid.innerHTML = `<div class="col-span-full py-10 text-center text-sm text-gray-500">Chưa tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc liên hệ Hotline 0934.999.760.</div>`;
      } else {
        filteredGrid.innerHTML = list.map(createProductCardHTML).join('');
      }

      document.getElementById('san-pham-all').scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function filterByCategory(catKey) {
      if (catKey === 'all') {
        resetFilterAndScroll('san-pham-all');
        return;
      }
      const list = PRODUCTS.filter(p => p.category === catKey);
      showFilteredProducts(list, CAT_LABELS[catKey] || 'Sản phẩm');
    }

    function filterBySubCategory(subKey) {
      const list = PRODUCTS.filter(p => p.subCategory === subKey);
      showFilteredProducts(list, SUB_LABELS[subKey] || 'Sản phẩm');
    }

    function resetFilterAndScroll(targetId) {
      document.getElementById('activeFilterBar').classList.add('hidden');
      document.getElementById('filteredResultsSection').classList.add('hidden');
      document.querySelectorAll('.category-section').forEach(sec => sec.classList.remove('hidden'));
      const target = document.getElementById(targetId);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    /* -----------------------------------------------------------------------
       BANNER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT CẢM ỨNG MOBILE)
       ----------------------------------------------------------------------- */
    let currentBannerIndex = 0;
    const totalBanners = 2;
    let bannerTimer = null;

    function updateBannerUI() {
      const track = document.getElementById('heroSlidesTrack');
      if (track) {
        track.style.transform = `translateX(-${currentBannerIndex * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentBannerIndex) {
          dot.classList.add('bg-brand-red', 'w-5', 'md:w-7');
          dot.classList.remove('bg-white/50', 'w-2', 'md:w-2.5');
        } else {
          dot.classList.remove('bg-brand-red', 'w-5', 'md:w-7');
          dot.classList.add('bg-white/50', 'w-2', 'md:w-2.5');
        }
      });
    }

    function goToBanner(index) {
      currentBannerIndex = (index + totalBanners) % totalBanners;
      updateBannerUI();
      restartBannerAutoSlide();
    }

    function restartBannerAutoSlide() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
        updateBannerUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    /* -----------------------------------------------------------------------
       TÌM KIẾM SẢN PHẨM TRỰC TIẾP
       ----------------------------------------------------------------------- */
    const searchInput = document.getElementById('searchInput');
    const searchDropdown = document.getElementById('searchDropdown');

    function normalizeVN(str) {
      return str.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '');
    }

    searchInput.addEventListener('input', function () {
      const q = normalizeVN(this.value.trim());
      if (!q) {
        searchDropdown.classList.add('hidden');
        return;
      }
      const matches = PRODUCTS.filter(p =>
        normalizeVN(p.name).includes(q) || normalizeVN(p.subLabel).includes(q)
      ).slice(0, 6);

      if (matches.length === 0) {
        searchDropdown.innerHTML = `<div class="p-3 text-xs text-gray-500">Không tìm thấy sản phẩm cho "${this.value}"</div>`;
      } else {
        searchDropdown.innerHTML = matches.map(p => `
          <div class="flex items-center gap-2.5 p-2.5 hover:bg-gray-50 cursor-pointer border-b border-gray-100 last:border-0"
               onclick="openProductModal('${p.id}'); document.getElementById('searchDropdown').classList.add('hidden');">
            <img src="${getDriveUrl(p.driveId, 'w200')}" alt="${p.name}"
                 onerror="handleImgError(this, '${p.driveId}', 'SP')"
                 class="w-11 h-11 rounded object-contain bg-white border border-gray-100 flex-shrink-0">
            <div class="min-w-0 flex-1">
              <p class="text-xs font-medium text-brand-flatsomeTitle leading-snug">${p.name}</p>
              <p class="text-xs font-bold text-brand-red mt-0.5">${formatVND(p.price)}</p>
            </div>
          </div>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    });

    document.getElementById('headerSearchForm').addEventListener('submit', function (e) {
      e.preventDefault();
      const raw = searchInput.value.trim();
      searchDropdown.classList.add('hidden');
      if (!raw) {
        resetFilterAndScroll('san-pham-all');
        return;
      }
      const q = normalizeVN(raw);
      const matches = PRODUCTS.filter(p =>
        normalizeVN(p.name).includes(q) || normalizeVN(p.subLabel).includes(q) || normalizeVN(p.desc).includes(q)
      );
      showFilteredProducts(matches, `Tìm kiếm: "${raw}"`);
    });

    document.addEventListener('click', function (e) {
      if (!e.target.closest('#headerSearchForm')) {
        searchDropdown.classList.add('hidden');
      }
    });

    /* -----------------------------------------------------------------------
       GIỎ HÀNG (CART)
       ----------------------------------------------------------------------- */
    let cart = [];

    function saveCart() {
      try {
        localStorage.setItem('hungauto_cart', JSON.stringify(cart));
      } catch (e) {}
    }

    function loadCart() {
      try {
        const raw = localStorage.getItem('hungauto_cart');
        if (raw) cart = JSON.parse(raw);
      } catch (e) {
        cart = [];
      }
      renderCart();
    }

    function addToCart(productId, qty = 1) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(i => i.id === productId);
      if (existing) {
        existing.qty += qty;
      } else {
        cart.push({ id: product.id, qty });
      }
      saveCart();
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng!`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      saveCart();
      renderCart();
    }

    function removeFromCart(productId) {
      cart = cart.filter(i => i.id !== productId);
      saveCart();
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const container = document.getElementById('cartItemsContainer');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      badge.textContent = totalQty;

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="py-12 text-center space-y-2 text-gray-500">
            <i class="fa-solid fa-cart-shopping text-3xl text-gray-300"></i>
            <p class="text-xs sm:text-sm">Chưa có sản phẩm trong giỏ hàng.</p>
          </div>
        `;
        totalEl.textContent = '0₫';
        return;
      }

      let totalAmount = 0;
      container.innerHTML = cart.map(item => {
        const p = PRODUCTS.find(prod => prod.id === item.id);
        if (!p) return '';
        totalAmount += p.price * item.qty;
        return `
          <div class="flex gap-2.5 p-2.5 rounded-lg border border-gray-200 bg-white">
            <img src="${getDriveUrl(p.driveId, 'w200')}" alt="${p.name}"
                 onerror="handleImgError(this, '${p.driveId}', 'SP')"
                 class="w-16 h-16 rounded object-contain border border-gray-100 flex-shrink-0">
            <div class="flex-1 min-w-0">
              <h4 class="text-xs font-semibold text-brand-flatsomeTitle leading-snug">${p.name}</h4>
              <p class="text-xs font-bold text-brand-red mt-1">${formatVND(p.price)}</p>
              <div class="flex items-center justify-between mt-2">
                <div class="inline-flex items-center border border-gray-200 rounded">
                  <button type="button" onclick="updateCartQty('${p.id}', -1)" class="w-6 h-6 text-xs hover:bg-gray-100">-</button>
                  <span class="px-2 text-xs font-semibold">${item.qty}</span>
                  <button type="button" onclick="updateCartQty('${p.id}', 1)" class="w-6 h-6 text-xs hover:bg-gray-100">+</button>
                </div>
                <button type="button" onclick="removeFromCart('${p.id}')" class="text-[11px] text-gray-400 hover:text-brand-red">
                  <i class="fa-solid fa-trash"></i>
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');

      totalEl.textContent = formatVND(totalAmount);
    }

    function openCartDrawer() {
      document.getElementById('cartBackdrop').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartBackdrop').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước!');
        return;
      }
      const names = cart.map(item => {
        const p = PRODUCTS.find(prod => prod.id === item.id);
        return p ? `${p.name} (x${item.qty})` : '';
      }).filter(Boolean).join(', ');

      closeCartDrawer();
      const noteEl = document.getElementById('qNote');
      if (noteEl) {
        noteEl.value = `Đặt lịch lắp đặt các sản phẩm: ${names}`;
      }
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách sản phẩm vào form đặt lịch bên dưới!');
    }

    /* -----------------------------------------------------------------------
       MODALS: CHI TIẾT SẢN PHẨM, BÀI VIẾT, LIGHTBOX ẢNH THỰC TẾ
       ----------------------------------------------------------------------- */
    function openProductModal(productId) {
      const p = PRODUCTS.find(item => item.id === productId);
      if (!p) return;
      const discount = calcDiscountPercent(p.oldPrice, p.price);
      const modal = document.getElementById('productModal');
      const body = document.getElementById('productModalBody');

      body.innerHTML = `
        <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square bg-gray-50 rounded-lg border border-gray-200 overflow-hidden">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img src="${getDriveUrl(p.driveId, 'w800')}" alt="${p.name}"
                 onerror="handleImgError(this, '${p.driveId}', 'HUNG+AUTO')"
                 class="w-full h-full object-contain p-3 bg-white">
          </div>
          <div class="space-y-3">
            <span class="inline-block text-[11px] font-semibold uppercase tracking-wide text-brand-red">${p.subLabel}</span>
            <h3 class="text-base sm:text-lg font-bold text-brand-dark leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5 pb-2 border-b border-gray-100">
              <span class="text-xl font-extrabold text-brand-red">${formatVND(p.price)}</span>
              ${p.oldPrice > p.price ? `<span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="bg-gray-50 rounded-lg p-3 text-xs text-gray-700 space-y-1.5 border border-gray-200">
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i><strong>Bảo hành:</strong> ${p.warranty}</p>
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i><strong>Lắp đặt:</strong> Miễn phí công lắp đặt hoàn thiện tại 102 Đường 3/2, Đà Nẵng</p>
              <p><i class="fa-solid fa-check text-green-600 mr-1.5"></i><strong>Tư vấn kỹ thuật:</strong> 0934.999.760 (Zalo / Hotline)</p>
            </div>
            <div class="grid grid-cols-2 gap-2.5 pt-2">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                class="py-2.5 px-3 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition-colors">
                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ
              </button>
              <a href="tel:0934999760"
                class="py-2.5 px-3 rounded-md bg-brand-dark hover:bg-black text-white text-xs sm:text-sm font-bold text-center transition-colors">
                <i class="fa-solid fa-phone mr-1"></i> Gọi tư vấn
              </a>
            </div>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openBlogModal(postId) {
      const post = BLOG_POSTS.find(b => b.id === postId);
      if (!post) return;
      const modal = document.getElementById('blogModal');
      const body = document.getElementById('blogModalBody');

      body.innerHTML = `
        <p class="text-xs text-gray-400 mb-1.5"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Hưng Auto Đà Nẵng</p>
        <h3 class="text-lg sm:text-xl font-bold text-brand-dark leading-snug mb-3">${post.title}</h3>
        <img src="${getDriveUrl(post.driveId, 'w800')}" alt="${post.title}"
             onerror="handleImgError(this, '${post.driveId}', 'HUNG+AUTO')"
             class="w-full h-56 sm:h-64 object-cover rounded-lg mb-4 border border-gray-200">
        <p class="text-sm text-gray-700 leading-relaxed mb-3 font-medium">${post.excerpt}</p>
        <p class="text-sm text-gray-600 leading-relaxed mb-4">${post.content}</p>
        <div class="p-3.5 bg-gray-50 rounded-lg border border-gray-200 text-xs text-gray-700">
          <strong>Liên hệ lắp đặt chính hãng tại Hưng Auto:</strong> 102 Đường 3/2, Hải Châu, Đà Nẵng — Hotline/Zalo: <a href="tel:0934999760" class="text-brand-red font-bold">0934.999.760</a>.
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeBlogModal() {
      const modal = document.getElementById('blogModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openLightbox(src, altText) {
      const modal = document.getElementById('lightboxModal');
      const img = document.getElementById('lightboxImg');
      img.src = src;
      img.alt = altText || 'Hưng Auto';
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightboxModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* -----------------------------------------------------------------------
       MENU DI ĐỘNG & ACCORDION
       ----------------------------------------------------------------------- */
    function openMobileMenu() {
      document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    function toggleAccordion(id, btn) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.toggle('hidden');
      const icon = btn.querySelector('i');
      if (icon) icon.classList.toggle('rotate-180');
    }

    /* -----------------------------------------------------------------------
       THÔNG BÁO TOAST & FORM BÁO GIÁ
       ----------------------------------------------------------------------- */
    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toastNotification');
      const text = document.getElementById('toastMessage');
      text.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    document.getElementById('quoteForm').addEventListener('submit', function (e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại!');
        return;
      }
      showToast(`Cảm ơn ${name}! Hưng Auto đã nhận yêu cầu và sẽ gọi lại số ${phone} trong ít phút.`);
      this.reset();
    });

    /* -----------------------------------------------------------------------
       KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
       ----------------------------------------------------------------------- */
    window.addEventListener('DOMContentLoaded', function () {
      renderAllCategories();
      renderRealGallery();
      renderBlogPosts();
      loadCart();

      // Sự kiện Mobile Menu & Cart Drawer
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('mobileDrawerClose').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeMobileMenu);

      document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
      document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
      document.getElementById('cartBackdrop').addEventListener('click', closeCartDrawer);

      // Đóng modal khi click nền tối
      document.getElementById('productModal').addEventListener('click', function (e) {
        if (e.target === this) closeProductModal();
      });
      document.getElementById('blogModal').addEventListener('click', function (e) {
        if (e.target === this) closeBlogModal();
      });

      // Banner Slider 3 giây + điều khiển mũi tên + vuốt cảm ứng trên điện thoại
      document.getElementById('bannerPrevBtn').addEventListener('click', () => goToBanner(currentBannerIndex - 1));
      document.getElementById('bannerNextBtn').addEventListener('click', () => goToBanner(currentBannerIndex + 1));

      const sliderFrame = document.getElementById('heroSliderFrame');
      let touchStartX = 0;
      sliderFrame.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderFrame.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 35) {
          goToBanner(diff < 0 ? currentBannerIndex + 1 : currentBannerIndex - 1);
        }
      }, { passive: true });

      restartBannerAutoSlide();

      // Hiện nút lên đầu trang khi cuộn xuống
      const scrollTopBtn = document.getElementById('scrollTopBtn');
      window.addEventListener('scroll', () => {
        if (window.scrollY > 380) {
          scrollTopBtn.classList.remove('hidden');
        } else {
          scrollTopBtn.classList.add('hidden');
        }
      }, { passive: true });
    });
  </script>

</body>
</html>
