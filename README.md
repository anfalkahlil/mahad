<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Luxury Living | Premium Furniture Collections</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Raleway:wght@300;400;600&display=swap">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        :root {
            --primary: #3a3845;
            --secondary: #c69b7b;
            --light: #f7f7f7;
            --dark: #1a1a1a;
            --text: #333333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Raleway', sans-serif;
            color: var(--text);
            line-height: 1.6;
        }
        
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
        }
        
        .container {
            width: 90%;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        /* WhatsApp Floating Buttons */
        .whatsapp-float {
            position: fixed;
            width: 60px;
            height: 60px;
            bottom: 40px;
            right: 40px;
            background-color: #25d366;
            color: #FFF;
            border-radius: 50px;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 3px #999;
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .whatsapp-float:hover {
            background-color: #128C7E;
            color: white;
        }
        
        .whatsapp-popup {
            position: fixed;
            bottom: 120px;
            right: 40px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            padding: 20px;
            width: 300px;
            z-index: 101;
            display: none;
        }
        
        .whatsapp-popup.show {
            display: block;
            animation: fadeIn 0.3s;
        }
        
        .whatsapp-option {
            display: flex;
            align-items: center;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .whatsapp-option:hover {
            background: #f5f5f5;
        }
        
        .whatsapp-option i {
            margin-right: 10px;
            color: #25d366;
            font-size: 24px;
        }
        
        .whatsapp-option span {
            font-weight: 600;
        }
        
        .close-popup {
            position: absolute;
            top: 10px;
            right: 10px;
            cursor: pointer;
            color: #888;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* Header Styles */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            z-index: 1000;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }
        
        .logo {
            font-size: 28px;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
            font-family: 'Playfair Display', serif;
        }
        
        .logo span {
            color: var(--secondary);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 30px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--primary);
            font-weight: 600;
            transition: color 0.3s;
        }
        
        nav ul li a:hover {
            color: var(--secondary);
        }
        
        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1555041469-a586c61ea9bc?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            color: white;
            padding-top: 80px;
        }
        
        .hero-content {
            max-width: 600px;
        }
        
        .hero h1 {
            font-size: 64px;
            margin-bottom: 20px;
            line-height: 1.2;
        }
        
        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--secondary);
            color: white;
            padding: 12px 30px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: 2px solid var(--secondary);
        }
        
        .btn:hover {
            background-color: transparent;
            color: var(--secondary);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
            margin-left: 15px;
        }
        
        .btn-outline:hover {
            background-color: white;
            color: var(--primary);
        }
        
        /* Collections Section */
        .section {
            padding: 100px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }
        
        .section-title h2 {
            font-size: 36px;
            color: var(--primary);
            margin-bottom: 15px;
        }
        
        .section-title p {
            max-width: 700px;
            margin: 0 auto;
            color: #666;
        }
        
        .collections {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .collection-card {
            position: relative;
            height: 400px;
            overflow: hidden;
            border-radius: 8px;
        }
        
        .collection-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .collection-card:hover img {
            transform: scale(1.05);
        }
        
        .collection-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 30px;
            color: white;
        }
        
        .collection-overlay h3 {
            font-size: 24px;
            margin-bottom: 10px;
        }
        
        /* Featured Products */
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }
        
        .product-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.15);
        }
        
        .product-image {
            height: 250px;
            overflow: hidden;
        }
        
        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .product-card:hover .product-image img {
            transform: scale(1.1);
        }
        
        .product-info {
            padding: 20px;
        }
        
        .product-info h3 {
            font-size: 20px;
            margin-bottom: 10px;
        }
        
        .product-info .price {
            font-size: 18px;
            font-weight: 600;
            color: var(--secondary);
            margin-bottom: 15px;
            display: block;
        }
        
        /* About Section */
        .about {
            background-color: var(--light);
        }
        
        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }
        
        .about-image {
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .about-image img {
            width: 100%;
            height: auto;
            display: block;
        }
        
        .about-text h2 {
            font-size: 36px;
            margin-bottom: 20px;
            color: var(--primary);
        }
        
        .about-text p {
            margin-bottom: 20px;
        }
        
        /* Testimonials */
        .testimonials {
            background-color: var(--primary);
            color: white;
            text-align: center;
        }
        
        .testimonials .section-title h2 {
            color: white;
        }
        
        .testimonial-card {
            background-color: rgba(255,255,255,0.1);
            padding: 40px;
            border-radius: 8px;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .testimonial-text {
            font-size: 20px;
            font-style: italic;
            margin-bottom: 30px;
            line-height: 1.8;
        }
        
        .testimonial-author {
            font-weight: 600;
            font-size: 18px;
        }
        
        /* Newsletter */
        .newsletter {
            background-color: var(--secondary);
            color: white;
            text-align: center;
            padding: 80px 0;
        }
        
        .newsletter h2 {
            font-size: 36px;
            margin-bottom: 20px;
        }
        
        .newsletter p {
            max-width: 600px;
            margin: 0 auto 30px;
        }
        
        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }
        
        .newsletter-form input {
            flex: 1;
            padding: 15px;
            border: none;
            border-radius: 4px 0 0 4px;
            font-size: 16px;
        }
        
        .newsletter-form button {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 0 30px;
            border-radius: 0 4px 4px 0;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        
        .newsletter-form button:hover {
            background-color: #2a2835;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 80px 0 30px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 60px;
        }
        
        .footer-column h3 {
            font-size: 20px;
            margin-bottom: 20px;
            color: var(--secondary);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column ul li a:hover {
            color: white;
        }
        
        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #999;
            font-size: 14px;
        }
        
        /* Contact Info */
        .contact-info {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .contact-item i {
            color: var(--secondary);
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 48px;
            }
            
            .about-content {
                grid-template-columns: 1fr;
            }
            
            .about-image {
                order: -1;
            }
        }
        
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
            }
            
            nav ul {
                margin-top: 20px;
            }
            
            nav ul li {
                margin: 0 10px;
            }
            
            .hero h1 {
                font-size: 36px;
            }
            
            .hero p {
                font-size: 18px;
            }
            
            .btn {
                display: block;
                margin-bottom: 15px;
                width: 100%;
                text-align: center;
            }
            
            .btn-outline {
                margin-left: 0;
            }
            
            .newsletter-form {
                flex-direction: column;
            }
            
            .newsletter-form input {
                border-radius: 4px;
                margin-bottom: 10px;
            }
            
            .newsletter-form button {
                border-radius: 4px;
                padding: 15px;
            }
            
            .whatsapp-float {
                width: 50px;
                height: 50px;
                bottom: 20px;
                right: 20px;
                font-size: 24px;
            }
            
            .whatsapp-popup {
                bottom: 80px;
                right: 20px;
                width: 260px;
            }
            
            .contact-info {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <!-- WhatsApp Buttons -->
    <div class="whatsapp-float" id="whatsappButton">
        <i class="fab fa-whatsapp"></i>
    </div>
    
    <div class="whatsapp-popup" id="whatsappPopup">
        <span class="close-popup" id="closePopup">&times;</span>
        <h3>Contact Us on WhatsApp</h3>
        <div class="whatsapp-option" onclick="window.open('https://wa.me/923355950359', '_blank')">
            <i class="fab fa-whatsapp"></i>
            <span>0335 5950359</span>
        </div>
        <div class="whatsapp-option" onclick="window.open('https://wa.me/923139385250', '_blank')">
            <i class="fab fa-whatsapp"></i>
            <span>0313 9385250</span>
        </div>
    </div>

    <!-- Header -->
    <header>
        <div class="container header-container">
            <a href="#" class="logo">Luxury<span>Living</span></a>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Collections</a></li>
                    <li><a href="#">Shop</a></li>
                    <li><a href="#">About</a></li>
                    <li><a href="#">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Elevate Your Living Space</h1>
                <p>Discover handcrafted furniture that blends timeless elegance with modern comfort.</p>
                <a href="#" class="btn">View Collections</a>
                <a href="#contact" class="btn btn-outline">Contact Us</a>
            </div>
        </div>
    </section>

    <!-- Collections Section -->
    <section class="section">
        <div class="container">
            <div class="section-title">
                <h2>Our Signature Collections</h2>
                <p>Each piece is crafted with precision using the finest materials for lasting beauty and comfort.</p>
            </div>
            <div class="collections">
                <div class="collection-card">
                    <img src="https://images.unsplash.com/photo-1583847268964-b28dc8f51f92?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Living Room Collection">
                    <div class="collection-overlay">
                        <h3>Living Spaces</h3>
                        <p>Sofas, sectionals, and accent pieces</p>
                    </div>
                </div>
                <div class="collection-card">
                    <img src="https://images.unsplash.com/photo-1556911220-bff31c812dba?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Dining Collection">
                    <div class="collection-overlay">
                        <h3>Dining Elegance</h3>
                        <p>Tables, chairs, and buffets</p>
                    </div>
                </div>
                <div class="collection-card">
                    <img src="https://images.unsplash.com/photo-1565538810643-b5bdb714032a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Bedroom Collection">
                    <div class="collection-overlay">
                        <h3>Bedroom Retreats</h3>
                        <p>Beds, nightstands, and dressers</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Products -->
    <section class="section" style="background-color: #f9f9f9;">
        <div class="container">
            <div class="section-title">
                <h2>Customer Favorites</h2>
                <p>Our most loved pieces, hand-selected by interior designers and homeowners.</p>
            </div>
            <div class="products">
                <div class="product-card">
                    <div class="product-image">
                        <img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Modern Sofa">
                    </div>
                    <div class="product-info">
                        <h3>Manhattan Sofa</h3>
                        <span class="price">$1,450</span>
                        <p>Premium fabric with down-filled cushions</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">
                        <img src="https://images.unsplash.com/photo-1567538096630-e0c55bd6374c?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Dining Table">
                    </div>
                    <div class="product-info">
                        <h3>Farmhouse Table</h3>
                        <span class="price">$2,200</span>
                        <p>Reclaimed wood with steel base</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">
                        <img src="https://images.unsplash.com/photo-1592078615290-033ee584e267?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Bed Frame">
                    </div>
                    <div class="product-info">
                        <h3>Canopy Bed</h3>
                        <span class="price">$1,950</span>
                        <p>Solid walnut with linen drapes</p>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">
                        <img src="https://images.unsplash.com/photo-1598300042247-d088f8ab3a91?ixlib=rb-1.2.1&auto=format&fit=crop&w=634&q=80" alt="Accent Chair">
                    </div>
                    <div class="product-info">
                        <h3>Velvet Armchair</h3>
                        <span class="price">$750</span>
                        <p>Hand-turned legs with brass details</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="section about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>Artisan Craftsmanship</h2>
                    <p>Since 2010, Luxury Living has been creating furniture that stands the test of time. Our master craftsmen combine traditional techniques with contemporary design to create pieces that become family heirlooms.</p>
                    <p>We source only the finest materials - solid hardwoods, premium upholstery fabrics, and hand-forged metalwork. Each piece undergoes rigorous quality control before leaving our workshop.</p>
                    <p>Our furniture is designed for real life - beautiful enough for special occasions, durable enough for everyday use.</p>
                    <a href="#" class="btn">Meet Our Artisans</a>
                </div>
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1602872030490-4a484a7b3ba6?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Craftsman at work">
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="section testimonials">
        <div class="container">
            <div class="section-title">
                <h2>Client Testimonials</h2>
                <p>Hear from homeowners who have transformed their spaces with our furniture.</p>
            </div>
            <div class="testimonial-card">
                <p class="testimonial-text">"Our Luxury Living dining table has been the centerpiece of countless family gatherings. After five years, it still looks as beautiful as the day it arrived. The craftsmanship is truly exceptional."</p>
                <p class="testimonial-author">— Ayesha Khan, Lahore</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="section" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Contact Us</h2>
                <p>Have questions about our products or custom orders? We're here to help.</p>
            </div>
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-phone-alt"></i>
                    <span>0335 5950359</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone-alt"></i>
                    <span>0313 9385250</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <span>info@luxuryliving.com</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
        <div class="container">
            <h2>Join Our Design Community</h2>
            <p>Subscribe for exclusive offers, design tips, and first access to new collections.</p>
            <form class="newsletter-form">
                <input type="email" placeholder="Your email address">
                <button type="submit">Subscribe</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Luxury Living</h3>
                    <p>Crafting heirloom-quality furniture in Pakistan since 2010.</p>
                </div>
                <div class="footer-column">
                    <h3>Shop</h3>
                    <ul>
                        <li><a href="#">Living Room</a></li>
                        <li><a href="#">Dining Room</a></li>
                        <li><a href="#">Bedroom</a></li>
                        <li><a href="#">Home Office</a></li>
                        <li><a href="#">Outdoor</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Company</h3>
                    <ul>
                        <li><a href="#">Our Story</a></li>
                        <li><a href="#">Craftsmanship</a></li>
                        <li><a href="#">Sustainability</a></li>
                        <li><a href="#">Press</a></li>
                        <li><a href="#">Careers</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Support</h3>
                    <ul>
                        <li><a href="#">Contact Us</a></li>
                        <li><a href="#">FAQs</a></li>
                        <li><a href="#">Shipping</a></li>
                        <li><a href="#">Returns</a></li>
                        <li><a href="#">Care Guide</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2023 Luxury Living. All rights reserved. | Privacy Policy | Terms of Service</p>
            </div>
        </div>
    </footer>

    <script>
        // WhatsApp Button Functionality
        const whatsappButton = document.getElementById('whatsappButton');
        const whatsappPopup = document.getElementById('whatsappPopup');
        const closePopup = document.getElementById('closePopup');
        
        whatsappButton.addEventListener('click', function() {
            whatsappPopup.classList.toggle('show');
        });
        
        closePopup.addEventListener('click', function() {
            whatsappPopup.classList.remove('show');
        });
        
        // Close popup when clicking outside
        document.addEventListener('click', function(event) {
            if (!whatsappButton.contains(event.target) {
                whatsappPopup.classList.remove('show');
            }
        });
    </script>
</body>
</html># mahad
