<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <link rel="shortcut icon" href="ChatGPT Image Nov 20, 2025, 03_02_33 PM.png">
    <title>پیکسل‌میت | هوش مصنوعی برای طراحی سایت اختصاصی</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset و Variables */
        :root {
            --primary: #6C63FF;
            --primary-light: #8B85FF;
            --primary-dark: #564FD8;
            --secondary: #4A44C6;
            --accent: #FF6584;
            --accent-light: #FF8DA3;
            --accent-dark: #E54A6D;
            --light: #FFFFFF;
            --light-gray: #F8F9FA;
            --gray: #6C757D;
            --gray-light: #ADB5BD;
            --dark: #343A40;
            --darker: #212529;
            --success: #4CAF50;
            --shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            --shadow-hover: 0 10px 25px rgba(0, 0, 0, 0.12);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Vazirmatn', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: var(--light);
            color: var(--dark);
            overflow-x: hidden;
            line-height: 1.6;
        }

        .container {
            width: 100%;
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 100px 0;
            position: relative;
        }

        h1, h2, h3, h4, h5 {
            font-weight: 700;
            line-height: 1.3;
            margin-bottom: 1rem;
        }

        h1 {
            font-size: 3.5rem;
        }

        h2 {
            font-size: 2.8rem;
            text-align: center;
            margin-bottom: 3rem;
        }

        h3 {
            font-size: 1.8rem;
        }

        p {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
            color: var(--gray);
        }

        .btn {
            display: inline-block;
            padding: 15px 35px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            text-align: center;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
            box-shadow: var(--shadow);
        }

        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-3px);
            box-shadow: var(--shadow-hover);
        }

        .btn-accent {
            background: var(--accent);
            color: white;
            box-shadow: var(--shadow);
        }

        .btn-accent:hover {
            background: var(--accent-dark);
            transform: translateY(-3px);
            box-shadow: var(--shadow-hover);
        }

        .btn-outline {
            background: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
            transform: translateY(-3px);
        }

        .section-title {
            position: relative;
            margin-bottom: 4rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            right: 50%;
            transform: translateX(50%);
            width: 80px;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }

        .pixel-grid-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(108, 99, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(108, 99, 255, 0.03) 1px, transparent 1px);
            background-size: 30px 30px;
            z-index: -1;
        }

        /* نوار ناوبری */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 0;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        nav.scrolled {
            padding: 1rem 0;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--darker);
            text-decoration: none;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--primary);
            border-radius: 8px;
            margin-left: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .logo-icon::before {
            content: '';
            position: absolute;
            width: 15px;
            height: 15px;
            background: var(--light);
            border-radius: 2px;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin: 0 1rem;
        }

        .nav-links a {
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-actions {
            display: flex;
            align-items: center;
        }

        .nav-actions .btn {
            margin-right: 15px;
        }

        /* بخش هیرو */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
            padding-top: 80px;
            background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
        }

        .hero-content {
            width: 50%;
            z-index: 2;
        }

        .hero-badge {
            display: inline-block;
            background: rgba(108, 99, 255, 0.1);
            color: var(--primary);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            border: 1px solid rgba(108, 99, 255, 0.2);
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
            color: var(--darker);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            max-width: 90%;
        }

        .hero-actions {
            display: flex;
            gap: 20px;
            margin-bottom: 3rem;
        }

        .hero-stats {
            display: flex;
            gap: 40px;
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--primary);
            display: block;
        }

        .stat-label {
            font-size: 1rem;
            color: var(--gray);
        }

        .hero-visual {
            width: 50%;
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .ai-orb {
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, var(--primary-light) 0%, transparent 70%);
            border-radius: 50%;
            filter: blur(40px);
            opacity: 0.4;
            position: absolute;
            animation: float 6s ease-in-out infinite;
        }

        .ai-orb:nth-child(2) {
            background: radial-gradient(circle, var(--accent-light) 0%, transparent 70%);
            width: 400px;
            height: 400px;
            animation-delay: 2s;
            top: 50px;
            right: 100px;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-20px) scale(1.05); }
        }

        .floating-elements {
            position: absolute;
            width: 100%;
            height: 100%;
        }

        .floating-element {
            position: absolute;
            width: 80px;
            height: 80px;
            background: rgba(255, 255, 255, 0.8);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            animation: floatElement 10s infinite ease-in-out;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 255, 255, 0.9);
            box-shadow: var(--shadow);
            color: var(--primary);
        }

        .floating-element:nth-child(1) {
            top: 10%;
            right: 20%;
            animation-delay: 0s;
        }

        .floating-element:nth-child(2) {
            top: 60%;
            right: 10%;
            animation-delay: 1.5s;
            width: 60px;
            height: 60px;
        }

        .floating-element:nth-child(3) {
            bottom: 20%;
            left: 15%;
            animation-delay: 3s;
            width: 70px;
            height: 70px;
        }

        .floating-element:nth-child(4) {
            top: 30%;
            left: 5%;
            animation-delay: 4.5s;
            width: 50px;
            height: 50px;
        }

        @keyframes floatElement {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            33% { transform: translateY(-20px) rotate(5deg); }
            66% { transform: translateY(10px) rotate(-5deg); }
        }

        /* بخش خدمات */
        .services {
            background: var(--light);
            position: relative;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--light);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
            z-index: 1;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--primary) 0%, transparent 70%);
            opacity: 0;
            transition: opacity 0.3s ease;
            z-index: -1;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .service-card:hover::before {
            opacity: 0.05;
        }

        .service-icon {
            width: 80px;
            height: 80px;
            background: var(--primary);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
            font-size: 2rem;
            color: white;
            position: relative;
            box-shadow: var(--shadow);
        }

        .service-icon.pixel-icon::before {
            content: '';
            position: absolute;
            width: 25px;
            height: 25px;
            background: white;
            border-radius: 5px;
            top: 15px;
            right: 15px;
        }

        /* بخش هوش مصنوعی */
        .ai-section {
            background: var(--light-gray);
        }

        .ai-container {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .ai-content {
            flex: 1;
        }

        .ai-visual {
            flex: 1;
            position: relative;
            height: 500px;
        }

        .ai-brain {
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, var(--primary-light) 0%, transparent 70%);
            border-radius: 50%;
            filter: blur(30px);
            opacity: 0.3;
            position: absolute;
            top: 0;
            right: 0;
            animation: pulse 4s infinite ease-in-out;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.3; transform: scale(1); }
            50% { opacity: 0.4; transform: scale(1.05); }
        }

        .ai-features {
            margin-top: 30px;
        }

        .ai-feature {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
        }

        .ai-feature-icon {
            width: 50px;
            height: 50px;
            background: rgba(108, 99, 255, 0.1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 15px;
            color: var(--primary);
            font-size: 1.2rem;
        }

        /* بخش نمونه کارها */
        .portfolio {
            background: var(--light);
        }

        .portfolio-filters {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 10px 25px;
            background: transparent;
            color: var(--gray);
            border: 1px solid var(--gray-light);
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .filter-btn.active, .filter-btn:hover {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
        }

        .portfolio-item {
            border-radius: 15px;
            overflow: hidden;
            position: relative;
            height: 300px;
            background: var(--light);
            transition: all 0.3s ease;
            box-shadow: var(--shadow);
        }

        .portfolio-item:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .portfolio-img {
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            font-weight: 700;
        }

        .portfolio-overlay {
            position: absolute;
            bottom: 0;
            right: 0;
            width: 100%;
            padding: 25px;
            background: linear-gradient(transparent, rgba(255, 255, 255, 0.9));
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }

        .portfolio-item:hover .portfolio-overlay {
            transform: translateY(0);
        }

        /* بخش فرآیند کار */
        .process {
            background: var(--light-gray);
        }

        .process-steps {
            display: flex;
            justify-content: space-between;
            position: relative;
            margin-top: 50px;
        }

        .process-steps::before {
            content: '';
            position: absolute;
            top: 40px;
            right: 0;
            width: 100%;
            height: 2px;
            background: var(--primary);
            z-index: 1;
        }

        .process-step {
            text-align: center;
            position: relative;
            z-index: 2;
            flex: 1;
            padding: 0 20px;
        }

        .step-number {
            width: 80px;
            height: 80px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            font-weight: 700;
            margin: 0 auto 25px;
            color: white;
            border: 5px solid var(--light-gray);
            box-shadow: var(--shadow);
        }

        /* بخش تیم */
        .team {
            background: var(--light);
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
        }

        .team-member {
            background: var(--light);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: var(--shadow);
        }

        .team-member:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .member-avatar {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: white;
            box-shadow: var(--shadow);
        }

        .member-role {
            color: var(--primary);
            font-weight: 600;
            margin-bottom: 15px;
        }

        .member-social {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icon {
            width: 40px;
            height: 40px;
            background: rgba(108, 99, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            transition: all 0.3s ease;
        }

        .social-icon:hover {
            background: var(--primary);
            color: white;
            transform: translateY(-3px);
        }

        /* بخش قیمت‌گذاری */
        .pricing {
            background: var(--light-gray);
        }

        .pricing-plans {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .pricing-plan {
            background: var(--light);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: var(--shadow);
            position: relative;
        }

        .pricing-plan.featured {
            border-color: var(--primary);
            transform: scale(1.05);
            box-shadow: var(--shadow-hover);
        }

        .pricing-plan:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .pricing-plan.featured:hover {
            transform: scale(1.05) translateY(-10px);
        }

        .plan-badge {
            position: absolute;
            top: -10px;
            right: 50%;
            transform: translateX(50%);
            background: var(--accent);
            color: white;
            padding: 5px 20px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .plan-name {
            font-size: 1.5rem;
            margin-bottom: 15px;
        }

        .plan-price {
            font-size: 3rem;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 10px;
        }

        .plan-period {
            color: var(--gray);
            margin-bottom: 30px;
        }

        .plan-features {
            list-style: none;
            margin-bottom: 30px;
            text-align: right;
        }

        .plan-features li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }

        .plan-features li:last-child {
            border-bottom: none;
        }

        .plan-features li i {
            color: var(--success);
            margin-left: 10px;
        }

        /* بخش نظرات مشتریان */
        .testimonials {
            background: var(--light);
        }

        .testimonials-slider {
            max-width: 1000px;
            margin: 0 auto;
            position: relative;
        }

        .testimonial {
            background: var(--light);
            border-radius: 20px;
            padding: 40px;
            text-align: center;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: var(--shadow);
        }

        .client-avatar {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
            box-shadow: var(--shadow);
        }

        .client-name {
            font-size: 1.3rem;
            margin-bottom: 5px;
        }

        .client-role {
            color: var(--primary);
            margin-bottom: 20px;
        }

        .testimonial-text {
            font-style: italic;
            line-height: 1.8;
        }

        .rating {
            color: #FFC107;
            margin-top: 20px;
        }

        /* بخش بلاگ */
        .blog {
            background: var(--light-gray);
        }

        .blog-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
        }

        .blog-card {
            background: var(--light);
            border-radius: 15px;
            overflow: hidden;
            transition: all 0.3s ease;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: var(--shadow);
        }

        .blog-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
        }

        .blog-img {
            height: 200px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
        }

        .blog-content {
            padding: 25px;
        }

        .blog-meta {
            display: flex;
            gap: 15px;
            margin-bottom: 15px;
            font-size: 0.9rem;
            color: var(--gray);
        }

        .blog-title {
            font-size: 1.3rem;
            margin-bottom: 15px;
        }

        .blog-excerpt {
            margin-bottom: 20px;
        }

        .blog-link {
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .blog-link i {
            transition: transform 0.3s ease;
        }

        .blog-link:hover i {
            transform: translateX(-5px);
        }

        /* بخش تماس */
        .contact {
            background: var(--light);
        }

        .contact-container {
            display: flex;
            gap: 50px;
        }

        .contact-info {
            flex: 1;
        }

        .contact-form {
            flex: 1;
        }

        .info-item {
            display: flex;
            align-items: center;
            margin-bottom: 30px;
        }

        .info-icon {
            width: 60px;
            height: 60px;
            background: rgba(108, 99, 255, 0.1);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 20px;
            color: var(--primary);
            font-size: 1.5rem;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-control {
            width: 100%;
            padding: 15px 20px;
            background: var(--light-gray);
            border: 1px solid rgba(0, 0, 0, 0.1);
            border-radius: 10px;
            color: var(--dark);
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
            background: var(--light);
        }

        textarea.form-control {
            min-height: 150px;
            resize: vertical;
        }

        /* پاورقی */
        footer {
            background: var(--darker);
            padding: 80px 0 30px;
            color: var(--light);
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 50px;
        }

        .footer-column h3 {
            font-size: 1.3rem;
            margin-bottom: 25px;
            position: relative;
            padding-bottom: 15px;
            color: var(--light);
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 0;
            width: 40px;
            height: 3px;
            background: var(--primary);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
        }

        .footer-links a {
            color: var(--gray-light);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--primary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--gray-light);
        }

        /* دستیار هوش مصنوعی */
        .ai-assistant {
            position: fixed;
            bottom: 30px;
            left: 30px;
            width: 60px;
            height: 60px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 1000;
            animation: float 3s ease-in-out infinite;
            box-shadow: 0 10px 30px rgba(108, 99, 255, 0.4);
        }

        .ai-assistant::before {
            content: '🤖';
            font-size: 24px;
        }

        .ai-chat {
            position: fixed;
            bottom: 100px;
            left: 30px;
            width: 400px;
            height: 500px;
            background: var(--light);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
            z-index: 1001;
            display: none;
            flex-direction: column;
            border: 2px solid var(--primary);
        }

        .chat-header {
            padding: 20px;
            background: var(--primary);
            border-radius: 18px 18px 0 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: white;
        }

        .chat-messages {
            flex: 1;
            padding: 20px;
            overflow-y: auto;
        }

        .chat-input {
            padding: 20px;
            border-top: 1px solid var(--gray-light);
        }

        /* رسپانسیو */
        @media (max-width: 1200px) {
            .hero-content, .hero-visual {
                width: 100%;
            }
            
            .hero {
                flex-direction: column;
                text-align: center;
                padding-top: 120px;
            }
            
            .hero p {
                max-width: 100%;
            }
            
            .hero-actions {
                justify-content: center;
            }
            
            .ai-container {
                flex-direction: column;
            }
            
            .contact-container {
                flex-direction: column;
            }
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2.5rem;
            }
            
            h2 {
                font-size: 2rem;
            }
            
            .nav-links {
                display: none;
            }
            
            .process-steps {
                flex-direction: column;
                gap: 40px;
            }
            
            .process-steps::before {
                display: none;
            }
            
            .ai-chat {
                width: 90vw;
                left: 5vw;
            }
        }
    </style>
</head>
<body>
    <!-- نوار ناوبری -->
    <nav id="navbar">
        <div class="container nav-container">
            <a href="#" class="logo">
                <div class="logo-icon"></div>
                پیکسل‌میت
            </a>
            
            <ul class="nav-links">
                <li><a href="#home">خانه</a></li>
                <li><a href="#services">خدمات</a></li>
                <li><a href="#ai">هوش مصنوعی</a></li>
                <li><a href="#portfolio">نمونه کارها</a></li>
                <li><a href="#process">فرآیند کار</a></li>
                <li><a href="#pricing">قیمت‌ها</a></li>
                <li><a href="#contact">تماس</a></li>
            </ul>
            
            <div class="nav-actions">
                <a href="#contact" class="btn btn-outline">درخواست مشاوره</a>
            </div>
        </div>
    </nav>

    <!-- بخش هیرو -->
    <section id="home" class="hero">
        <div class="pixel-grid-bg"></div>
        <div class="container" style="display: flex; align-items: center;">
            <div class="hero-content">
                <span class="hero-badge">طراحی سایت با هوش مصنوعی نسل جدید</span>
                <h1>سایت خود را با <span style="color: var(--accent);">هوش مصنوعی</span> اختصاصی طراحی کنید</h1>
                <p>پیکسل‌میت با استفاده از پیشرفته‌ترین الگوریتم‌های هوش مصنوعی، وبسایت شما را براساس شخصیت برند و نیازهای کسب‌وکارتان طراحی می‌کند.</p>
                
                <div class="hero-actions">
                    <a href="#ai" class="btn btn-primary">شروع طراحی هوشمند</a>
                    <a href="#portfolio" class="btn btn-outline">مشاهده نمونه کارها</a>
                </div>
                
                <div class="hero-stats">
                    <div class="stat">
                        <span class="stat-number">۱۵۰+</span>
                        <span class="stat-label">پروژه موفق</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">۹۸%</span>
                        <span class="stat-label">رضایت مشتری</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">۴۵</span>
                        <span class="stat-label">روز تحویل متوسط</span>
                    </div>
                </div>
            </div>
            
            <div class="hero-visual">
                <div class="ai-orb"></div>
                <div class="ai-orb"></div>
                
                <div class="floating-elements">
                    <div class="floating-element">
                        <i class="fas fa-code"></i>
                    </div>
                    <div class="floating-element">
                        <i class="fas fa-palette"></i>
                    </div>
                    <div class="floating-element">
                        <i class="fas fa-robot"></i>
                    </div>
                    <div class="floating-element">
                        <i class="fas fa-magic"></i>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش خدمات -->
    <section id="services" class="services">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">خدمات <span style="color: var(--primary);">پیکسل‌میت</span></h2>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon pixel-icon"></div>
                    <h3>طراحی سایت اختصاصی</h3>
                    <p>طراحی کاملاً سفارشی با توجه به هویت برند و نیازهای خاص کسب‌وکار شما</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-shopping-cart"></i>
                    </div>
                    <h3>فروشگاه اینترنتی</h3>
                    <p>طراحی و توسعه فروشگاه‌های آنلاین با امکانات پیشرفته و درگاه پرداخت امن</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3>اپلیکیشن موبایل</h3>
                    <p>توسعه اپلیکیشن‌های موبایل برای iOS و Android با طراحی کاربرپسند</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <h3>سئو و بهینه‌سازی</h3>
                    <p>بهینه‌سازی سایت برای موتورهای جستجو و افزایش رتبه در گوگل</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-pencil-alt"></i>
                    </div>
                    <h3>طراحی UI/UX</h3>
                    <p>طراحی تجربه کاربری منحصر به فرد و رابط کاربری جذاب برای وبسایت شما</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-headset"></i>
                    </div>
                    <h3>پشتیبانی و نگهداری</h3>
                    <p>پشتیبانی فنی، به‌روزرسانی و نگهداری دائمی وبسایت پس از تحویل</p>
                    <a href="#" class="btn btn-outline">جزئیات بیشتر</a>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش هوش مصنوعی -->
    <section id="ai" class="ai-section">
        <div class="pixel-grid-bg"></div>
        <div class="container ai-container">
            <div class="ai-content">
                <h2 class="section-title">هوش مصنوعی <span style="color: var(--accent);">پیکسل‌میت</span></h2>
                <p>سیستم هوش مصنوعی ما با تحلیل هزاران وبسایت موفق، بهترین طراحی را برای کسب‌وکار شما پیشنهاد می‌دهد. این سیستم قادر است براساس صنعت، مخاطبان هدف و اهداف تجاری شما، یک طراحی کاملاً بهینه ارائه دهد.</p>
                
                <div class="ai-features">
                    <div class="ai-feature">
                        <div class="ai-feature-icon">
                            <i class="fas fa-brain"></i>
                        </div>
                        <div>
                            <h3>طراحی پیشبینانه</h3>
                            <p>هوش مصنوعی براساس ترندهای روز طراحی، بهترین استایل را برای سایت شما پیشنهاد می‌دهد</p>
                        </div>
                    </div>
                    
                    <div class="ai-feature">
                        <div class="ai-feature-icon">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <div>
                            <h3>بهینه‌سازی تبدیل</h3>
                            <p>تحلیل رفتار کاربران و بهینه‌سازی طراحی برای افزایش نرخ تبدیل و فروش</p>
                        </div>
                    </div>
                    
                    <div class="ai-feature">
                        <div class="ai-feature-icon">
                            <i class="fas fa-bolt"></i>
                        </div>
                        <div>
                            <h3>تولید کد خودکار</h3>
                            <p>تولید کدهای بهینه و تمیز براساس طراحی انتخاب شده، با سرعت و دقت بالا</p>
                        </div>
                    </div>
                </div>
                
                <a href="#contact" class="btn btn-accent">درخواست دموی رایگان</a>
            </div>
            
            <div class="ai-visual">
                <div class="ai-brain"></div>
            </div>
        </div>
    </section>

    <!-- بخش نمونه کارها -->
    <section id="portfolio" class="portfolio">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">نمونه <span style="color: var(--primary);">کارهای ما</span></h2>
            
            <div class="portfolio-filters">
                <button class="filter-btn active" data-filter="all">همه</button>
                <button class="filter-btn" data-filter="corporate">شرکتی</button>
                <button class="filter-btn" data-filter="ecommerce">فروشگاهی</button>
                <button class="filter-btn" data-filter="startup">استارتاپ</button>
                <button class="filter-btn" data-filter="portfolio">نمونه کار</button>
            </div>
            
            <div class="portfolio-grid">
                <div class="portfolio-item" data-category="corporate">
                    <div class="portfolio-img">شرکت فناوری رسا</div>
                    <div class="portfolio-overlay">
                        <h3>شرکت فناوری رسا</h3>
                        <p>طراحی سایت شرکتی با قابلیت‌های پیشرفته نمایش محصولات و خدمات</p>
                        <a href="#" class="btn btn-outline">مشاهده جزئیات</a>
                    </div>
                </div>
                
                <div class="portfolio-item" data-category="ecommerce">
                    <div class="portfolio-img">فروشگاه اینترنتی مدا</div>
                    <div class="portfolio-overlay">
                        <h3>فروشگاه اینترنتی مدا</h3>
                        <p>طراحی فروشگاه آنلاین پوشاک با سیستم مدیریت موجودی پیشرفته</p>
                        <a href="#" class="btn btn-outline">مشاهده جزئیات</a>
                    </div>
                </div>
                
                <div class="portfolio-item" data-category="startup">
                    <div class="portfolio-img">اپلیکیشن رستوران‌یاب</div>
                    <div class="portfolio-overlay">
                        <h3>اپلیکیشن رستوران‌یاب</h3>
                        <p>طراحی پلتفرم پیدا کردن و رزرو رستوران با قابلیت نقد و بررسی</p>
                        <a href="#" class="btn btn-outline">مشاهده جزئیات</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش فرآیند کار -->
    <section id="process" class="process">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">فرآیند <span style="color: var(--accent);">کاری ما</span></h2>
            
            <div class="process-steps">
                <div class="process-step">
                    <div class="step-number">۱</div>
                    <h3>تحلیل و مشاوره</h3>
                    <p>در این مرحله نیازهای شما را به دقت تحلیل کرده و بهترین راهکار را ارائه می‌دهیم.</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">۲</div>
                    <h3>طراحی و نمونه‌سازی</h3>
                    <p>طرح اولیه سایت براساس نیازهای شما طراحی و برای تایید ارائه می‌شود.</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">۳</div>
                    <h3>توسعه و برنامه‌نویسی</h3>
                    <p>پس از تایید طرح، مرحله کدنویسی و توسعه سایت آغاز می‌شود.</p>
                </div>
                
                <div class="process-step">
                    <div class="step-number">۴</div>
                    <h3>تست و تحویل</h3>
                    <p>سایت نهایی تست شده و پس از رفع ایرادات، به شما تحویل داده می‌شود.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش تیم -->
    <section id="team" class="team">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">تیم <span style="color: var(--primary);">متخصصین ما</span></h2>
            
            <div class="team-grid">
                <div class="team-member">
                    <div class="member-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <h3>کیارش بهلگردی</h3>
                    <div class="member-role">طراح UX/UI و متخصص تجربه کاربری</div>
                    <p>متخصص در طراحی رابط کاربری و تجربه کاربری با تمرکز بر روانشناسی طراحی</p>
                    <div class="member-social">
                        <a href="#" class="social-icon"><i class="fab fa-linkedin"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-dribbble"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-behance"></i></a>
                    </div>
                </div>

                <div class="team-member">
                    <div class="member-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <h3>محمد رضایی</h3>
                    <div class="member-role">مدیر فنی و توسعه‌دهنده ارشد</div>
                    <p>با بیش از ۱۰ سال تجربه در توسعه وب و مدیریت پروژه‌های نرم‌افزاری</p>
                    <div class="member-social">
                        <a href="#" class="social-icon"><i class="fab fa-linkedin"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-avatar">
                        <i class="fas fa-user"></i>
                    </div>
                    <h3>فاطمه محمدی</h3>
                    <div class="member-role">طراح UX/UI و متخصص تجربه کاربری</div>
                    <p>متخصص در طراحی رابط کاربری و تجربه کاربری با تمرکز بر روانشناسی طراحی</p>
                    <div class="member-social">
                        <a href="#" class="social-icon"><i class="fab fa-linkedin"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-dribbble"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-behance"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش قیمت‌گذاری -->
    <section id="pricing" class="pricing">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">پکیج‌های <span style="color: var(--accent);">قیمتی</span></h2>
            
            <div class="pricing-plans">
                <div class="pricing-plan">
                    <div class="plan-name">پکیج پایه</div>
                    <div class="plan-price">۵,۹۰۰,۰۰۰<span>تومان</span></div>
                    <div class="plan-period">یک‌بار پرداخت</div>
                    
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> طراحی ۵ صفحه اصلی</li>
                        <li><i class="fas fa-check"></i> طراحی واکنش‌گرا</li>
                        <li><i class="fas fa-check"></i> پنل مدیریت محتوا</li>
                        <li><i class="fas fa-times"></i> طراحی اختصاصی</li>
                        <li><i class="fas fa-times"></i> تحلیل هوش مصنوعی</li>
                        <li><i class="fas fa-times"></i> پشتیبانی ۶ ماهه</li>
                    </ul>
                    
                    <a href="#contact" class="btn btn-outline">انتخاب پکیج</a>
                </div>
                
                <div class="pricing-plan featured">
                    <div class="plan-badge">پرفروش</div>
                    <div class="plan-name">پکیج حرفه‌ای</div>
                    <div class="plan-price">۱۲,۹۰۰,۰۰۰<span>تومان</span></div>
                    <div class="plan-period">یک‌بار پرداخت</div>
                    
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> طراحی ۱۰ صفحه اصلی</li>
                        <li><i class="fas fa-check"></i> طراحی واکنش‌گرا</li>
                        <li><i class="fas fa-check"></i> پنل مدیریت پیشرفته</li>
                        <li><i class="fas fa-check"></i> طراحی اختصاصی</li>
                        <li><i class="fas fa-check"></i> تحلیل هوش مصنوعی</li>
                        <li><i class="fas fa-times"></i> پشتیبانی ۱۲ ماهه</li>
                    </ul>
                    
                    <a href="#contact" class="btn btn-primary">انتخاب پکیج</a>
                </div>
                
                <div class="pricing-plan">
                    <div class="plan-name">پکیج سازمانی</div>
                    <div class="plan-price">۲۴,۹۰۰,۰۰۰<span>تومان</span></div>
                    <div class="plan-period">یک‌بار پرداخت</div>
                    
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> طراحی صفحات نامحدود</li>
                        <li><i class="fas fa-check"></i> طراحی واکنش‌گرا</li>
                        <li><i class="fas fa-check"></i> پنل مدیریت سفارشی</li>
                        <li><i class="fas fa-check"></i> طراحی اختصاصی</li>
                        <li><i class="fas fa-check"></i> تحلیل هوش مصنوعی پیشرفته</li>
                        <li><i class="fas fa-check"></i> پشتیبانی ۲۴ ماهه</li>
                    </ul>
                    
                    <a href="#contact" class="btn btn-outline">انتخاب پکیج</a>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش تماس -->
    <section id="contact" class="contact">
        <div class="pixel-grid-bg"></div>
        <div class="container">
            <h2 class="section-title">تماس با <span style="color: var(--primary);">ما</span></h2>
            
            <div class="contact-container">
                <div class="contact-info">
                    <h3>آماده همکاری با شما هستیم</h3>
                    <p>برای دریافت مشاوره رایگان و شروع پروژه طراحی سایت خود، با ما در تماس باشید.</p>
                    
                    <div class="info-item">
                        <div class="info-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <h4>آدرس</h4>
                            <p>تهران، سعادت‌آباد، بلوار دریا</p>
                        </div>
                    </div>
                    
                    <div class="info-item">
                        <div class="info-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div>
                            <h4>تلفن</h4>
                            <p>۰۲۱-۸۸۵۶۱۲۳۴</p>
                        </div>
                    </div>
                    
                    <div class="info-item">
                        <div class="info-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div>
                            <h4>ایمیل</h4>
                            <p>info@pixelmit.com</p>
                        </div>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form>
                        <div class="form-group">
                            <input type="text" class="form-control" placeholder="نام و نام خانوادگی" required>
                        </div>
                        
                        <div class="form-group">
                            <input type="email" class="form-control" placeholder="آدرس ایمیل" required>
                        </div>
                        
                        <div class="form-group">
                            <input type="tel" class="form-control" placeholder="شماره تماس">
                        </div>
                        
                        <div class="form-group">
                            <select class="form-control" required>
                                <option value="" disabled selected>نوع خدمات درخواستی</option>
                                <option value="website">طراحی سایت</option>
                                <option value="ecommerce">فروشگاه اینترنتی</option>
                                <option value="seo">سئو و بهینه‌سازی</option>
                                <option value="uiux">طراحی UI/UX</option>
                                <option value="other">سایر</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <textarea class="form-control" placeholder="توضیحات پروژه" required></textarea>
                        </div>
                        
                        <button type="submit" class="btn btn-primary" style="width: 100%;">ارسال درخواست</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- پاورقی -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>پیکسل‌میت</h3>
                    <p>ما با بهره‌گیری از تکنولوژی‌های روز و تیمی متخصص، وبسایت‌هایی طراحی می‌کنیم که نه تنها زیبا هستند، بلکه نتایج ملموسی برای کسب‌وکار شما به ارمغان می‌آورند.</p>
                    <div class="member-social">
                        <a href="#" class="social-icon"><i class="fab fa-linkedin"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-telegram"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>لینک‌های سریع</h3>
                    <ul class="footer-links">
                        <li><a href="#home">خانه</a></li>
                        <li><a href="#services">خدمات</a></li>
                        <li><a href="#ai">هوش مصنوعی</a></li>
                        <li><a href="#portfolio">نمونه کارها</a></li>
                        <li><a href="#pricing">قیمت‌ها</a></li>
                        <li><a href="#contact">تماس</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>© ۲۰۲۳ پیکسل‌میت. تمامی حقوق محفوظ است.</p>
            </div>
        </div>
    </footer>

    <!-- دستیار هوش مصنوعی -->
    <div class="ai-assistant" onclick="toggleChat()"></div>
    
    <div class="ai-chat" id="chatInterface">
        <div class="chat-header">
            <h3>دستیار طراحی پیکسل‌میت</h3>
            <span onclick="toggleChat()" style="cursor: pointer;">✕</span>
        </div>
        <div class="chat-messages" id="chatMessages">
            <div class="message ai-message">
                سلام! من دستیار هوش مصنوعی پیکسل‌میت هستم. چه نوع سایتی می‌خواهید طراحی کنید؟
            </div>
        </div>
        <div class="chat-input">
            <input type="text" id="userInput" placeholder="سوال یا ایده خود را بنویسید..." 
                   onkeypress="handleChatInput(event)" style="width: 100%; padding: 10px;">
        </div>
    </div>

    <script>
        // مدیریت نوار ناوبری هنگام اسکرول
        window.addEventListener('scroll', function() {
            const nav = document.getElementById('navbar');
            if (window.scrollY > 50) {
                nav.classList.add('scrolled');
            } else {
                nav.classList.remove('scrolled');
            }
        });

        // مدیریت فیلتر نمونه کارها
        document.querySelectorAll('.filter-btn').forEach(button => {
            button.addEventListener('click', function() {
                // حذف کلاس active از همه دکمه‌ها
                document.querySelectorAll('.filter-btn').forEach(btn => {
                    btn.classList.remove('active');
                });
                
                // اضافه کردن کلاس active به دکمه کلیک شده
                this.classList.add('active');
                
                const filter = this.getAttribute('data-filter');
                const portfolioItems = document.querySelectorAll('.portfolio-item');
                
                portfolioItems.forEach(item => {
                    if (filter === 'all' || item.getAttribute('data-category') === filter) {
                        item.style.display = 'block';
                    } else {
                        item.style.display = 'none';
                    }
                });
            });
        });

        // مدیریت چت هوش مصنوعی
        function toggleChat() {
            const chat = document.getElementById('chatInterface');
            chat.style.display = chat.style.display === 'flex' ? 'none' : 'flex';
        }

        function handleChatInput(event) {
            if (event.key === 'Enter') {
                const input = document.getElementById('userInput');
                const message = input.value.trim();
                
                if (message) {
                    addUserMessage(message);
                    // شبیه‌سازی پاسخ هوش مصنوعی
                    setTimeout(() => {
                        generateAIResponse(message);
                    }, 1000);
                    
                    input.value = '';
                }
            }
        }

        function addUserMessage(message) {
            const chatMessages = document.getElementById('chatMessages');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message user-message';
            messageDiv.style.textAlign = 'left';
            messageDiv.style.margin = '10px 0';
            messageDiv.style.padding = '10px';
            messageDiv.style.background = 'var(--primary)';
            messageDiv.style.borderRadius = '10px';
            messageDiv.style.color = 'white';
            messageDiv.textContent = message;
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function generateAIResponse(userMessage) {
            const chatMessages = document.getElementById('chatMessages');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message ai-message';
            messageDiv.style.margin = '10px 0';
            messageDiv.style.padding = '10px';
            messageDiv.style.background = 'var(--light-gray)';
            messageDiv.style.borderRadius = '10px';
            
            // پاسخ‌های از پیش تعریف شده هوش مصنوعی
            const responses = {
                'سلام': 'سلام! چطور می‌تونم کمک کنم سایت رویایی‌تون رو طراحی کنیم؟',
                'قیمت': 'پکیج‌های ما از ۵,۹۰۰,۰۰۰ تومان شروع می‌شه. چه نوع سایتی مد نظرتون هست؟',
                'نمونه کار': 'حتماً! لطفاً industry مورد نظرتون رو بگید تا نمونه کارهای مرتبط رو نمایش بدم.',
                'هوش مصنوعی': 'سیستم هوش مصنوعی ما می‌تونه براساس صنعت و نیازهای شما بهترین طراحی رو پیشنهاد بده.'
            };
            
            const response = responses[userMessage] || 
                `برای "${userMessage}" می‌تونیم راه‌حل‌های مختلفی ارائه بدیم. لطفاً کمی بیشتر توضیح بدید.`;
            
            messageDiv.textContent = response;
            chatMessages.appendChild(messageDiv);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        // انیمیشن‌های پیشرفته
        function createFloatingPixels() {
            const container = document.querySelector('.hero');
            for (let i = 0; i < 20; i++) {
                const pixel = document.createElement('div');
                pixel.style.position = 'absolute';
                pixel.style.width = '6px';
                pixel.style.height = '6px';
                pixel.style.background = 'var(--primary)';
                pixel.style.borderRadius = '1px';
                pixel.style.left = Math.random() * 100 + '%';
                pixel.style.top = Math.random() * 100 + '%';
                pixel.style.opacity = '0.7';
                pixel.style.animation = `pixelFloat ${Math.random() * 5 + 3}s infinite ease-in-out`;
                pixel.style.animationDelay = Math.random() * 2 + 's';
                container.appendChild(pixel);
            }
        }

        // راه‌اندازی اولیه
        document.addEventListener('DOMContentLoaded', function() {
            createFloatingPixels();
        });
    </script>
</body>
</html>
