<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>خريطة الخدمات الأساسية</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-blue: #1a3a5f;
            --secondary-blue: #2c5282;
            --light-blue: #4299e1;
            --accent-red: #e53e3e;
            --light-red: #fc8181;
            --accent-green: #38a169;
            --light-green: #9ae6b4;
            --accent-orange: #ed8936;
            --light-orange: #fbd38d;
            --light-gray: #f7fafc;
            --medium-gray: #e2e8f0;
            --dark-gray: #4a5568;
            --white: #ffffff;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-gray);
            color: var(--dark-gray);
            line-height: 1.6;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* الهيدر */
        header {
            background: linear-gradient(135deg, var(--primary-blue) 0%, var(--secondary-blue) 100%);
            color: var(--white);
            padding: 1rem 0;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo i {
            font-size: 2rem;
            color: var(--light-red);
        }
        
        .logo h1 {
            font-size: 1.8rem;
        }
        
        .logo span {
            color: var(--light-orange);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-right: 1.5rem;
        }
        
        nav ul li:last-child {
            margin-right: 0;
        }
        
        nav ul li a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            padding: 0.5rem 1rem;
            border-radius: 4px;
        }
        
        nav ul li a:hover, nav ul li a.active {
            background-color: rgba(255, 255, 255, 0.1);
            color: var(--light-orange);
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* القسم الرئيسي */
        .hero {
            background: linear-gradient(rgba(26, 58, 95, 0.85), rgba(26, 58, 95, 0.9)), url('https://images.unsplash.com/photo-1589829545856-d10d557cf95f?ixlib=rb-4.0.3&auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
            color: var(--white);
            padding: 4rem 0;
            text-align: center;
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--accent-red);
            color: var(--white);
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }
        
        .btn:hover {
            background-color: var(--light-red);
            color: var(--primary-blue);
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }
        
        /* قسم تصفية البحث */
        .search-section {
            background-color: var(--white);
            padding: 2rem 0;
            box-shadow: var(--shadow);
            margin-top: -2rem;
            border-radius: 10px;
            position: relative;
            z-index: 100;
        }
        
        .search-container {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            align-items: center;
            justify-content: center;
        }
        
        .search-box {
            flex: 1;
            min-width: 300px;
            position: relative;
        }
        
        .search-box input {
            width: 100%;
            padding: 0.8rem 1rem 0.8rem 3rem;
            border: 1px solid var(--medium-gray);
            border-radius: 50px;
            font-size: 1rem;
        }
        
        .search-box i {
            position: absolute;
            right: 1rem;
            top: 50%;
            transform: translateY(-50%);
            color: var(--dark-gray);
        }
        
        .filter-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .filter-btn {
            background-color: var(--medium-gray);
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .filter-btn:hover {
            background-color: var(--light-blue);
            color: var(--white);
        }
        
        .filter-btn.active {
            background-color: var(--secondary-blue);
            color: var(--white);
        }
        
        /* قسم الخدمات */
        .services-section {
            padding: 4rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary-blue);
            position: relative;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            width: 100px;
            height: 4px;
            background-color: var(--accent-red);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .services-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
        }
        
        .service-card {
            background-color: var(--white);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            position: relative;
        }
        
        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
        }
        
        .service-header {
            padding: 1.5rem;
            display: flex;
            align-items: center;
            gap: 15px;
            border-bottom: 1px solid var(--medium-gray);
        }
        
        .service-icon {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--white);
        }
        
        .hospital .service-icon {
            background-color: var(--accent-red);
        }
        
        .relief .service-icon {
            background-color: var(--accent-green);
        }
        
        .water .service-icon {
            background-color: var(--accent-blue);
        }
        
        .service-info {
            flex: 1;
        }
        
        .service-info h3 {
            color: var(--primary-blue);
            margin-bottom: 0.3rem;
        }
        
        .service-info p {
            color: var(--dark-gray);
            font-size: 0.9rem;
        }
        
        .service-details {
            padding: 1.5rem;
        }
        
        .detail-item {
            display: flex;
            margin-bottom: 1rem;
            align-items: center;
        }
        
        .detail-item i {
            color: var(--secondary-blue);
            margin-left: 1rem;
            width: 20px;
        }
        
        .service-actions {
            padding: 0 1.5rem 1.5rem;
            display: flex;
            gap: 10px;
        }
        
        .action-btn {
            flex: 1;
            padding: 0.5rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            font-weight: 600;
        }
        
        .direction-btn {
            background-color: var(--light-blue);
            color: var(--white);
        }
        
        .direction-btn:hover {
            background-color: var(--secondary-blue);
        }
        
        .save-btn {
            background-color: var(--medium-gray);
            color: var(--dark-gray);
        }
        
        .save-btn:hover {
            background-color: var(--dark-gray);
            color: var(--white);
        }
        
        /* خريطة تفاعلية */
        .map-section {
            padding: 4rem 0;
            background-color: var(--white);
        }
        
        .map-container {
            position: relative;
            height: 500px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            margin-top: 2rem;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }
        
        .map-overlay {
            position: absolute;
            top: 20px;
            right: 20px;
            background-color: rgba(255, 255, 255, 0.9);
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            max-width: 300px;
            z-index: 10;
        }
        
        .map-overlay h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
        }
        
        .map-legend {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .legend-color {
            width: 15px;
            height: 15px;
            border-radius: 50%;
        }
        
        .legend-hospital {
            background-color: var(--accent-red);
        }
        
        .legend-relief {
            background-color: var(--accent-green);
        }
        
        .legend-water {
            background-color: var(--light-blue);
        }
        
        .map-points {
            position: absolute;
            width: 100%;
            height: 100%;
        }
        
        .map-point {
            position: absolute;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            cursor: pointer;
            transition: var(--transition);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.8rem;
        }
        
        .map-point:hover {
            transform: scale(1.5);
            z-index: 5;
        }
        
        .point-hospital {
            background-color: var(--accent-red);
        }
        
        .point-relief {
            background-color: var(--accent-green);
        }
        
        .point-water {
            background-color: var(--light-blue);
        }
        
        .point-tooltip {
            position: absolute;
            bottom: 25px;
            right: 50%;
            transform: translateX(50%);
            background-color: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            font-size: 0.8rem;
            white-space: nowrap;
            display: none;
        }
        
        .map-point:hover .point-tooltip {
            display: block;
        }
        
        /* قسم الإحصائيات */
        .stats-section {
            padding: 4rem 0;
            background-color: var(--primary-blue);
            color: var(--white);
        }
        
        .stats-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            text-align: center;
        }
        
        .stat-card {
            padding: 2rem;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            transition: var(--transition);
        }
        
        .stat-card:hover {
            transform: translateY(-5px);
            background-color: rgba(255, 255, 255, 0.15);
        }
        
        .stat-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--light-orange);
        }
        
        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        
        .stat-text {
            font-size: 1.1rem;
        }
        
        /* الفوتر */
        footer {
            background-color: var(--primary-blue);
            color: var(--white);
            padding: 3rem 0 1.5rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            color: var(--light-orange);
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 0.8rem;
        }
        
        .footer-column ul li a {
            color: var(--light-gray);
            text-decoration: none;
            transition: var(--transition);
        }
        
        .footer-column ul li a:hover {
            color: var(--accent-red);
            padding-right: 5px;
        }
        
        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--medium-gray);
            font-size: 0.9rem;
        }
        
        /* التجاوب مع الشاشات الصغيرة */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2rem;
            }
            
            .services-container {
                grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            }
            
            .map-overlay {
                position: relative;
                top: 0;
                right: 0;
                max-width: 100%;
                margin-bottom: 1rem;
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                right: 0;
                background-color: var(--primary-blue);
                width: 100%;
                flex-direction: column;
                padding: 1rem 0;
                box-shadow: var(--shadow);
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0;
                text-align: center;
            }
            
            nav ul li a {
                display: block;
                padding: 1rem;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .header-content {
                flex-wrap: wrap;
            }
            
            .search-container {
                flex-direction: column;
            }
            
            .search-box {
                min-width: 100%;
            }
            
            .map-container {
                height: 400px;
            }
        }
        
        @media (max-width: 480px) {
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .services-container {
                grid-template-columns: 1fr;
            }
            
            .stats-container {
                grid-template-columns: 1fr;
            }
            
            .service-actions {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- الهيدر -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-map-marked-alt"></i>
                    <h1>خريطة <span>الخدمات الأساسية</span></h1>
                </div>
                
                <button class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </button>
                
                <nav>
                    <ul id="mainNav">
                        <li><a href="#" class="active">الرئيسية</a></li>
                        <li><a href="#services">الخدمات</a></li>
                        <li><a href="#map">الخريطة</a></li>
                        <li><a href="#stats">الإحصائيات</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- القسم الرئيسي -->
    <section class="hero">
        <div class="container">
            <h2>دليل الخدمات الأساسية في المناطق المتضررة</h2>
            <p>منصة تفاعلية تهدف إلى تسهيل الوصول إلى الخدمات الأساسية مثل المستشفيات، مراكز الإغاثة، ونقاط المياه في المناطق المتأثرة بالأزمات والصراعات.</p>
            <a href="#map" class="btn">استعرض الخريطة التفاعلية</a>
        </div>
    </section>

    <!-- قسم تصفية البحث -->
    <section class="search-section">
        <div class="container">
            <div class="search-container">
                <div class="search-box">
                    <input type="text" id="searchInput" placeholder="ابحث عن خدمة أو موقع...">
                    <i class="fas fa-search"></i>
                </div>
                
                <div class="filter-buttons">
                    <button class="filter-btn active" data-filter="all">
                        <i class="fas fa-layer-group"></i> الكل
                    </button>
                    <button class="filter-btn" data-filter="hospital">
                        <i class="fas fa-hospital"></i> المستشفيات
                    </button>
                    <button class="filter-btn" data-filter="relief">
                        <i class="fas fa-hands-helping"></i> مراكز الإغاثة
                    </button>
                    <button class="filter-btn" data-filter="water">
                        <i class="fas fa-tint"></i> نقاط المياه
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم الخدمات -->
    <section id="services" class="services-section">
        <div class="container">
            <h2 class="section-title">الخدمات المتاحة</h2>
            
            <div class="services-container" id="servicesContainer">
                <!-- سيتم ملئ هذا القسم بالبيانات من JavaScript -->
            </div>
        </div>
    </section>

    <!-- قسم الخريطة التفاعلية -->
    <section id="map" class="map-section">
        <div class="container">
            <h2 class="section-title">الخريطة التفاعلية للخدمات</h2>
            
            <div class="map-container">
                <div class="map-overlay">
                    <h3>مفتاح الخريطة</h3>
                    <div class="map-legend">
                        <div class="legend-item">
                            <div class="legend-color legend-hospital"></div>
                            <span>المستشفيات والعيادات</span>
                        </div>
                        <div class="legend-item">
                            <div class="legend-color legend-relief"></div>
                            <span>مراكز الإغاثة والمساعدات</span>
                        </div>
                        <div class="legend-item">
                            <div class="legend-color legend-water"></div>
                            <span>نقاط توزيع المياه</span>
                        </div>
                    </div>
                </div>
                
                <div class="map-points" id="mapPoints">
                    <!-- سيتم إضافة نقاط الخدمات هنا بواسطة JavaScript -->
                </div>
            </div>
        </div>
    </section>

    <!-- قسم الإحصائيات -->
    <section id="stats" class="stats-section">
        <div class="container">
            <h2 class="section-title" style="color: var(--white);">إحصائيات الخدمات</h2>
            
            <div class="stats-container">
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-hospital"></i>
                    </div>
                    <div class="stat-number" id="hospitalCount">24</div>
                    <div class="stat-text">مستشفى وعيادة طبية</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-hands-helping"></i>
                    </div>
                    <div class="stat-number" id="reliefCount">18</div>
                    <div class="stat-text">مركز إغاثة ومساعدات</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-tint"></i>
                    </div>
                    <div class="stat-number" id="waterCount">42</div>
                    <div class="stat-text">نقطة توزيع مياه صالحة للشرب</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <div class="stat-number">10,000+</div>
                    <div class="stat-text">شخص يستفيدون من الخدمات أسبوعياً</div>
                </div>
            </div>
        </div>
    </section>

    <!-- الفوتر -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>خريطة الخدمات الأساسية</h3>
                    <p>منصة تفاعلية تهدف إلى تسهيل الوصول إلى الخدمات الأساسية في المناطق المتأثرة بالأزمات. نؤمن بأن الوصول إلى الخدمات الأساسية هو حق للجميع، بغض النظر عن الظروف.</p>
                </div>
                
                <div class="footer-column">
                    <h3>روابط سريعة</h3>
                    <ul>
                        <li><a href="#">الرئيسية</a></li>
                        <li><a href="#services">الخدمات</a></li>
                        <li><a href="#map">الخريطة</a></li>
                        <li><a href="#stats">الإحصائيات</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>أنواع الخدمات</h3>
                    <ul>
                        <li><a href="#" data-filter="hospital">المستشفيات والعيادات</a></li>
                        <li><a href="#" data-filter="relief">مراكز الإغاثة</a></li>
                        <li><a href="#" data-filter="water">نقاط توزيع المياه</a></li>
                        <li><a href="#" data-filter="all">جميع الخدمات</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>تابعنا</h3>
                    <div style="display: flex; gap: 15px; margin-top: 1rem;">
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-facebook"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-twitter"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-telegram"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-whatsapp"></i></a>
                    </div>
                    <p style="margin-top: 1rem; font-size: 0.9rem;">للتطوع أو الإبلاغ عن خدمة جديدة: volunteer@servicesmap.org</p>
                </div>
            </div>
            
            <div class="copyright">
                <p>© 2023 خريطة الخدمات الأساسية. جميع الحقوق محفوظة. | صمم لخدمة المجتمعات المتضررة</p>
            </div>
        </div>
    </footer>

    <script>
        // بيانات الخدمات
        const servicesData = [
            {
                id: 1,
                name: "مستشفى المدينة الطبي",
                type: "hospital",
                description: "مستشفى عام يقدم خدمات الطوارئ والعيادات الخارجية",
                address: "شارع السلام، منطقة وسط المدينة",
                phone: "+123 456 7890",
                hours: "مفتوح 24/7",
                capacity: "120 سرير",
                coordinates: {x: 70, y: 40}
            },
            {
                id: 2,
                name: "مركز الإغاثة الإنساني",
                type: "relief",
                description: "توزيع المواد الغذائية والمساعدات العينية للأسر المتضررة",
                address: "حي النهضة، مقابل مدرسة الأمل",
                phone: "+123 456 7891",
                hours: "9 صباحًا - 5 مساءً",
                capacity: "يخدم 500 أسرة أسبوعياً",
                coordinates: {x: 30, y: 60}
            },
            {
                id: 3,
                name: "نقطة مياه حي الأمل",
                type: "water",
                description: "خزان مياه مركزي يوفر مياه شرب نظيفة",
                address: "ميدان الثورة، حي الأمل",
                phone: "+123 456 7892",
                hours: "6 صباحًا - 10 مساءً",
                capacity: "10,000 لتر يومياً",
                coordinates: {x: 60, y: 70}
            },
            {
                id: 4,
                name: "عيادة الشفاء المجانية",
                type: "hospital",
                description: "عيادة تقدم خدمات طبية مجانية للمحتاجين",
                address: "شارع الطب، منطقة الصناعة",
                phone: "+123 456 7893",
                hours: "8 صباحًا - 8 مساءً",
                capacity: "10 أطباء متطوعين",
                coordinates: {x: 80, y: 30}
            },
            {
                id: 5,
                name: "مركز توزيع المساعدات",
                type: "relief",
                description: "توزيع البطانيات والملابس والمستلزمات المنزلية",
                address: "مخيم النازحين، المنطقة الشمالية",
                phone: "+123 456 7894",
                hours: "10 صباحًا - 4 مساءً",
                capacity: "يخدم 300 أسرة يومياً",
                coordinates: {x: 40, y: 20}
            },
            {
                id: 6,
                name: "محطة تنقية المياه",
                type: "water",
                description: "محطة لتنقية وتعبئة المياه الصالحة للشرب",
                address: "طريق المطار، المنطقة الجنوبية",
                phone: "+123 456 7895",
                hours: "مفتوح 24/7",
                capacity: "50,000 لتر يومياً",
                coordinates: {x: 20, y: 80}
            }
        ];

        document.addEventListener('DOMContentLoaded', function() {
            // القائمة المتنقلة للهواتف
            const mobileMenuBtn = document.getElementById('mobileMenuBtn');
            const mainNav = document.getElementById('mainNav');
            
            mobileMenuBtn.addEventListener('click', function() {
                mainNav.classList.toggle('show');
            });
            
            // إغلاق القائمة عند النقر على رابط
            const navLinks = document.querySelectorAll('#mainNav a');
            navLinks.forEach(link => {
                link.addEventListener('click', function() {
                    mainNav.classList.remove('show');
                });
            });
            
            // تصفية الخدمات
            const filterButtons = document.querySelectorAll('.filter-btn');
            const servicesContainer = document.getElementById('servicesContainer');
            const mapPointsContainer = document.getElementById('mapPoints');
            const searchInput = document.getElementById('searchInput');
            
            // تهيئة عداد الخدمات
            const hospitalCount = document.getElementById('hospitalCount');
            const reliefCount = document.getElementById('reliefCount');
            const waterCount = document.getElementById('waterCount');
            
            // تحديث العدادات
            function updateCounters() {
                const hospitals = servicesData.filter(service => service.type === 'hospital').length;
                const reliefs = servicesData.filter(service => service.type === 'relief').length;
                const waters = servicesData.filter(service => service.type === 'water').length;
                
                hospitalCount.textContent = hospitals;
                reliefCount.textContent = reliefs;
                waterCount.textContent = waters;
            }
            
            // عرض الخدمات
            function renderServices(filter = 'all', searchTerm = '') {
                servicesContainer.innerHTML = '';
                mapPointsContainer.innerHTML = '';
                
                let filteredServices = servicesData;
                
                // تطبيق التصفية حسب النوع
                if (filter !== 'all') {
                    filteredServices = servicesData.filter(service => service.type === filter);
                }
                
                // تطبيق البحث
                if (searchTerm.trim() !== '') {
                    const term = searchTerm.toLowerCase();
                    filteredServices = filteredServices.filter(service => 
                        service.name.toLowerCase().includes(term) || 
                        service.description.toLowerCase().includes(term) ||
                        service.address.toLowerCase().includes(term)
                    );
                }
                
                // عرض الخدمات في القسم
                filteredServices.forEach(service => {
                    // إنشاء بطاقة الخدمة
                    const serviceCard = document.createElement('div');
                    serviceCard.className = `service-card ${service.type}`;
                    
                    let iconClass, typeText;
                    if (service.type === 'hospital') {
                        iconClass = 'fas fa-hospital';
                        typeText = 'مستشفى / عيادة';
                    } else if (service.type === 'relief') {
                        iconClass = 'fas fa-hands-helping';
                        typeText = 'مركز إغاثة';
                    } else {
                        iconClass = 'fas fa-tint';
                        typeText = 'نقطة مياه';
                    }
                    
                    serviceCard.innerHTML = `
                        <div class="service-header">
                            <div class="service-icon">
                                <i class="${iconClass}"></i>
                            </div>
                            <div class="service-info">
                                <h3>${service.name}</h3>
                                <p>${typeText}</p>
                            </div>
                        </div>
                        <div class="service-details">
                            <p style="margin-bottom: 1rem;">${service.description}</p>
                            <div class="detail-item">
                                <i class="fas fa-map-marker-alt"></i>
                                <span>${service.address}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-phone-alt"></i>
                                <span>${service.phone}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-clock"></i>
                                <span>${service.hours}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-users"></i>
                                <span>${service.capacity}</span>
                            </div>
                        </div>
                        <div class="service-actions">
                            <button class="action-btn direction-btn" data-id="${service.id}">
                                <i class="fas fa-directions"></i> الاتجاهات
                            </button>
                            <button class="action-btn save-btn" data-id="${service.id}">
                                <i class="fas fa-bookmark"></i> حفظ
                            </button>
                        </div>
                    `;
                    
                    servicesContainer.appendChild(serviceCard);
                    
                    // إضافة نقطة على الخريطة
                    const mapPoint = document.createElement('div');
                    mapPoint.className = `map-point point-${service.type}`;
                    mapPoint.style.left = `${service.coordinates.x}%`;
                    mapPoint.style.top = `${service.coordinates.y}%`;
                    mapPoint.setAttribute('data-id', service.id);
                    
                    mapPoint.innerHTML = `
                        <i class="${iconClass}"></i>
                        <div class="point-tooltip">${service.name}</div>
                    `;
                    
                    mapPointsContainer.appendChild(mapPoint);
                    
                    // إضافة تأثير Hover للنقاط على الخريطة
                    mapPoint.addEventListener('mouseenter', function() {
                        const card = document.querySelector(`.service-card[data-id="${service.id}"]`);
                        if (card) {
                            card.style.transform = 'translateY(-10px)';
                            card.style.boxShadow = '0 15px 30px rgba(0, 0, 0, 0.2)';
                        }
                    });
                    
                    mapPoint.addEventListener('mouseleave', function() {
                        const card = document.querySelector(`.service-card[data-id="${service.id}"]`);
                        if (card) {
                            card.style.transform = 'translateY(-5px)';
                            card.style.boxShadow = '0 10px 20px rgba(0, 0, 0, 0.15)';
                        }
                    });
                    
                    // إضافة بيانات ID لبطاقة الخدمة
                    serviceCard.setAttribute('data-id', service.id);
                });
                
                // تحديث العدادات
                updateCounters();
                
                // إضافة أحداث لأزرار الاتجاهات والحفظ
                document.querySelectorAll('.direction-btn').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const serviceId = this.getAttribute('data-id');
                        const service = servicesData.find(s => s.id == serviceId);
                        alert(`عرض الاتجاهات إلى: ${service.name}\n${service.address}`);
                    });
                });
                
                document.querySelectorAll('.save-btn').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const serviceId = this.getAttribute('data-id');
                        const service = servicesData.find(s => s.id == serviceId);
                        this.innerHTML = '<i class="fas fa-check"></i> تم الحفظ';
                        this.style.backgroundColor = 'var(--accent-green)';
                        this.style.color = 'var(--white)';
                        alert(`تم حفظ "${service.name}" في قائمة الخدمات المفضلة.`);
                    });
                });
            }
            
            // تطبيق التصفية عند النقر على الأزرار
            filterButtons.forEach(button => {
                button.addEventListener('click', function() {
                    // إزالة النشاط من جميع الأزرار
                    filterButtons.forEach(btn => btn.classList.remove('active'));
                    
                    // إضافة النشاط للزر المحدد
                    this.classList.add('active');
                    
                    // تطبيق التصفية
                    const filter = this.getAttribute('data-filter');
                    renderServices(filter, searchInput.value);
                });
            });
            
            // البحث أثناء الكتابة
            searchInput.addEventListener('input', function() {
                const activeFilter = document.querySelector('.filter-btn.active');
                const filter = activeFilter ? activeFilter.getAttribute('data-filter') : 'all';
                renderServices(filter, this.value);
            });
            
            // التنقل السلس
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // تصفية الخدمات من الفوتر
            document.querySelectorAll('.footer-column a[data-filter]').forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const filter = this.getAttribute('data-filter');
                    
                    // تحديث أزرار التصفية النشطة
                    filterButtons.forEach(btn => btn.classList.remove('active'));
                    document.querySelector(`.filter-btn[data-filter="${filter}"]`).classList.add('active');
                    
                    // تطبيق التصفية
                    renderServices(filter, searchInput.value);
                    
                    // التمرير إلى قسم الخدمات
                    document.querySelector('#services').scrollIntoView({behavior: 'smooth'});
                });
            });
            
            // تأثير التمرير على الهيدر
            window.addEventListener('scroll', function() {
                const header = document.querySelector('header');
                if (window.scrollY > 50) {
                    header.style.boxShadow = '0 6px 12px rgba(0, 0, 0, 0.15)';
                } else {
                    header.style.boxShadow = '0 4px 6px rgba(0, 0, 0, 0.1)';
                }
            });
            
            // التهيئة الأولية
            renderServices();
        });
    </script>
</body>
</html>
