<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Majdane's Farm - Rural Escape in Morocco</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
        }

        /* Navigation */
        .navbar {
            background: linear-gradient(135deg, #2d5016, #4a7c29);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            color: white;
            font-size: 1.8rem;
            font-weight: bold;
            text-decoration: none;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-menu a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-menu a:hover,
        .nav-menu a.active {
            color: #90c695;
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
            padding: 5px;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background: white;
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(45, 80, 22, 0.4), rgba(45, 80, 22, 0.4)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%234a7c29" width="1200" height="600"/><polygon fill="%235a8c39" points="0,300 400,200 800,350 1200,250 1200,600 0,600"/><polygon fill="%236a9c49" points="200,400 600,300 1000,450 1200,350 1200,600 0,600"/></svg>') center/cover;
            height: 70vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            max-width: 600px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
        }

        .cta-button {
            background: #e67e22;
            color: white;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            transition: all 0.3s ease;
            display: inline-block;
        }

        .cta-button:hover {
            background: #d35400;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        /* Main Content */
        .main-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem 1rem;
        }

        .page {
            display: none;
        }

        .page.active {
            display: block;
        }

        /* Gallery Styles */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .gallery-item {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover {
            transform: translateY(-5px);
        }

        .gallery-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .gallery-item-content {
            padding: 1.5rem;
        }

        .gallery-item h3 {
            color: #2d5016;
            margin-bottom: 1rem;
        }

        /* Pricing Styles */
        .pricing-card {
            background: white;
            border-radius: 20px;
            padding: 3rem;
            text-align: center;
            max-width: 500px;
            margin: 2rem auto;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .price {
            font-size: 3rem;
            font-weight: bold;
            color: #e67e22;
            margin: 1rem 0;
        }

        .price-features {
            list-style: none;
            margin: 2rem 0;
        }

        .price-features li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #eee;
        }

        .price-features li:last-child {
            border-bottom: none;
        }

        /* Contact Form Styles */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            margin-top: 2rem;
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: #2d5016;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: #4a7c29;
        }

        .submit-btn {
            background: #4a7c29;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            cursor: pointer;
            width: 100%;
            transition: background 0.3s ease;
        }

        .submit-btn:hover {
            background: #2d5016;
        }

        .contact-info {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .contact-item i {
            width: 50px;
            height: 50px;
            background: #4a7c29;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            margin-right: 1rem;
            font-size: 1.2rem;
        }

        /* Footer */
        .footer {
            background: #2d5016;
            color: white;
            text-align: center;
            padding: 3rem 1rem 1rem;
            margin-top: 4rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .footer-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-links a {
            color: #90c695;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: white;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-menu {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: #2d5016;
                padding: 1rem 0;
            }

            .nav-menu.active {
                display: flex;
            }

            .hamburger {
                display: flex;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-content p {
                font-size: 1.1rem;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .footer-links {
                flex-direction: column;
                gap: 1rem;
            }
        }

        /* Section Headers */
        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: #2d5016;
            margin-bottom: 1rem;
        }

        .section-header p {
            font-size: 1.2rem;
            color: #666;
            max-width: 600px;
            margin: 0 auto;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="navbar">
        <div class="nav-container">
            <a href="#" class="logo" onclick="showPage('home')">🌾 Majdane's Farm</a>
            <ul class="nav-menu" id="navMenu">
                <li><a href="#" onclick="showPage('home')" class="nav-link active">Home</a></li>
                <li><a href="#" onclick="showPage('gallery')" class="nav-link">Gallery</a></li>
                <li><a href="#" onclick="showPage('prices')" class="nav-link">Prices</a></li>
                <li><a href="#" onclick="showPage('contact')" class="nav-link">Contact</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h1>Welcome to Majdane's Farm</h1>
            <p>Experience authentic Moroccan rural life surrounded by nature's beauty. A peaceful retreat away from city life.</p>
            <a href="#" class="cta-button" onclick="showPage('contact')">Book Your Stay</a>
        </div>
    </section>

    <!-- Main Content -->
    <main class="main-content">
        <!-- Home Page -->
        <div id="home" class="page active">
            <div class="section-header">
                <h2>Your Rural Escape Awaits</h2>
                <p>Discover the tranquility of farm life in Morocco with comfortable accommodations and authentic experiences.</p>
            </div>
            
            <div class="gallery-grid">
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(45deg, #4a7c29, #90c695); display: flex; align-items: center; justify-content: center; color: white; font-size: 3rem;">🏡</div>
                    <div class="gallery-item-content">
                        <h3>Comfortable Accommodation</h3>
                        <p>Cozy rooms with traditional Moroccan touches, modern amenities, and stunning farm views.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(45deg, #5a8c39, #a0d6a5); display: flex; align-items: center; justify-content: center; color: white; font-size: 3rem;">🌱</div>
                    <div class="gallery-item-content">
                        <h3>Organic Farm Experience</h3>
                        <p>Participate in daily farm activities and enjoy fresh, organic produce straight from our gardens.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(45deg, #6a9c49, #b0e6b5); display: flex; align-items: center; justify-content: center; color: white; font-size: 3rem;">🌄</div>
                    <div class="gallery-item-content">
                        <h3>Natural Beauty</h3>
                        <p>Surrounded by rolling hills and green landscapes, perfect for hiking and peaceful moments.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Gallery Page -->
        <div id="gallery" class="page">
            <div class="section-header">
                <h2>Farm Gallery</h2>
                <p>Take a visual tour of our beautiful farm and the experiences that await you.</p>
            </div>
            
            <div class="gallery-grid">
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #4a7c29, #e67e22); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🏠</div>
                    <div class="gallery-item-content">
                        <h3>Main Farmhouse</h3>
                        <p>Our traditional Moroccan farmhouse offers authentic architecture with modern comfort. The perfect blend of old and new for your stay.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #27ae60, #f39c12); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🥕</div>
                    <div class="gallery-item-content">
                        <h3>Vegetable Gardens</h3>
                        <p>Lush vegetable gardens where guests can harvest fresh produce. Experience farm-to-table dining at its finest.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #2980b9, #27ae60); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🐑</div>
                    <div class="gallery-item-content">
                        <h3>Farm Animals</h3>
                        <p>Meet our friendly farm animals including sheep, goats, and chickens. Perfect for families with children.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #8e44ad, #3498db); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🌾</div>
                    <div class="gallery-item-content">
                        <h3>Wheat Fields</h3>
                        <p>Golden wheat fields stretching to the horizon. Take peaceful walks through our grain crops during harvest season.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #e74c3c, #f39c12); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🌅</div>
                    <div class="gallery-item-content">
                        <h3>Sunrise Views</h3>
                        <p>Wake up to breathtaking sunrises over the countryside. The perfect start to your day in nature.</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <div style="height: 250px; background: linear-gradient(135deg, #9b59b6, #e67e22); display: flex; align-items: center; justify-content: center; color: white; font-size: 4rem;">🍇</div>
                    <div class="gallery-item-content">
                        <h3>Fruit Orchards</h3>
                        <p>Seasonal fruit trees including oranges, figs, and grapes. Enjoy fresh fruit picked directly from the tree.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Prices Page -->
        <div id="prices" class="page">
            <div class="section-header">
                <h2>Accommodation Rates</h2>
                <p>Simple, transparent pricing for your farm stay experience.</p>
            </div>
            
            <div class="pricing-card">
                <h3>Farm Stay Package</h3>
                <div class="price">1500 MAD<span style="font-size: 1rem; color: #666;"> / night</span></div>
                <ul class="price-features">
                    <li>✅ Comfortable accommodation in traditional farmhouse</li>
                    <li>✅ Fresh organic breakfast included</li>
                    <li>✅ Access to all farm activities</li>
                    <li>✅ Guided farm tour</li>
                    <li>✅ Free Wi-Fi and parking</li>
                    <li>✅ Traditional Moroccan dinner (upon request)</li>
                    <li>✅ Hiking trails and nature walks</li>
                    <li>✅ Children under 12 stay free</li>
                </ul>
                <a href="#" class="cta-button" onclick="showPage('contact')">Book Now</a>
                <p style="margin-top: 1rem; color: #666; font-size: 0.9rem;">
                    Special rates available for extended stays (7+ nights)<br>
                    Group discounts for 10+ guests
                </p>
            </div>
        </div>

        <!-- Contact Page -->
        <div id="contact" class="page">
            <div class="section-header">
                <h2>Book Your Stay</h2>
                <p>Ready to experience farm life? Contact us to make your reservation.</p>
            </div>
            
            <div class="contact-container">
                <div class="contact-form">
                    <h3>Reservation Form</h3>
                    <form id="reservationForm" onsubmit="submitForm(event)">
                        <div class="form-group">
                            <label for="name">Full Name *</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email Address *</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone Number *</label>
                            <input type="tel" id="phone" name="phone" required>
                        </div>
                        <div class="form-group">
                            <label for="checkin">Check-in Date *</label>
                            <input type="date" id="checkin" name="checkin" required>
                        </div>
                        <div class="form-group">
                            <label for="checkout">Check-out Date *</label>
                            <input type="date" id="checkout" name="checkout" required>
                        </div>
                        <div class="form-group">
                            <label for="guests">Number of Guests *</label>
                            <select id="guests" name="guests" required>
                                <option value="">Select number of guests</option>
                                <option value="1">1 Guest</option>
                                <option value="2">2 Guests</option>
                                <option value="3">3 Guests</option>
                                <option value="4">4 Guests</option>
                                <option value="5+">5+ Guests</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="message">Special Requests</label>
                            <textarea id="message" name="message" rows="4" placeholder="Any special requests or dietary requirements..."></textarea>
                        </div>
                        <button type="submit" class="submit-btn">Send Reservation Request</button>
                    </form>
                </div>
                
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    
                    <div class="contact-item">
                        <div class="contact-item i">📞</div>
                        <div>
                            <h4>Phone</h4>
                            <p>+212 XXX-XXX-XXX</p>
                            <small>Call or WhatsApp for immediate booking</small>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-item i">📧</div>
                        <div>
                            <h4>Email</h4>
                            <p>info@majdanesfarm.com</p>
                            <small>We reply within 24 hours</small>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-item i">📍</div>
                        <div>
                            <h4>Location</h4>
                            <p>Rural Morocco</p>
                            <small>Exact location provided upon booking</small>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-item i">🕒</div>
                        <div>
                            <h4>Response Time</h4>
                            <p>24 hours or less</p>
                            <small>Usually much faster!</small>
                        </div>
                    </div>
                    
                    <div style="margin-top: 2rem; padding: 1rem; background: #f8f9fa; border-radius: 8px;">
                        <h4 style="color: #2d5016; margin-bottom: 0.5rem;">Booking Tips:</h4>
                        <ul style="color: #666; font-size: 0.9rem;">
                            <li>Book at least 7 days in advance</li>
                            <li>Let us know about dietary restrictions</li>
                            <li>Ask about seasonal activities</li>
                            <li>Transportation can be arranged</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-content">
            <div class="footer-links">
                <a href="#" onclick="showPage('home')">Home</a>
                <a href="#" onclick="showPage('gallery')">Gallery</a>
                <a href="#" onclick="showPage('prices')">Prices</a>
                <a href="#" onclick="showPage('contact')">Contact</a>
            </div>
            <p>&copy; 2025 Majdane's Farm. All rights reserved. | Experience authentic Moroccan farm life</p>
        </div>
    </footer>

    <script>
        // Navigation functionality
        function showPage(pageId) {
            // Hide all pages
            const pages = document.querySelectorAll('.page');
            pages.forEach(page => page.classList.remove('active'));
            
            // Show selected page
            document.getElementById(pageId).classList.add('active');
            
            // Update active nav link
            const navLinks = document.querySelectorAll('.nav-link');
            navLinks.forEach(link => link.classList.remove('active'));
            
            // Find and activate corresponding nav link
            const activeLink = document.querySelector(`[onclick="showPage('${pageId}')"].nav-link`);
            if (activeLink) {
                activeLink.classList.add('active');
            }
            
            // Close mobile menu if open
            document.getElementById('navMenu').classList.remove('active');
        }

        // Mobile menu toggle
        function toggleMenu() {
            document.getElementById('navMenu').classList.toggle('active');
        }

        // Form submission
        function submitForm(event) {
            event.preventDefault();
            
            const formData = new FormData(event.target);
            const data = Object.fromEntries(formData);
            
            // Simple validation
            if (!data.name || !data.email || !data.phone || !data.checkin || !data.checkout || !data.guests) {
                alert('Please fill in all required fields.');
                return;
            }
            
            // Check dates
            const checkinDate = new Date(data.checkin);
            const checkoutDate = new Date(data.checkout);
            const today = new Date();
            
            if (checkinDate < today) {
                alert('Check-in date must be in the future.');
                return;
            }
            
            if (checkoutDate <= checkinDate) {
                alert('Check-out date must be after check-in date.');
                return;
            }
            
            // Calculate total nights and cost
            const nights = Math.ceil((checkoutDate - checkinDate) / (1000 * 60 * 60 * 24));
            const totalCost = nights * 1500;
            
            // Show confirmation
            alert(`Thank you ${data.name}! Your reservation request has been received.\n\nDetails:\n• ${nights} night(s)\n• Total: ${totalCost} MAD\n• Guests: ${data.guests}\n\nWe will contact you at ${data.phone} within 24 hours to confirm your booking.`);
            
            // Reset form
            event.target.reset();
        }

        // Set minimum date for check-in to today
        document.addEventListener('DOMContentLoaded', function() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('checkin').min = today;
            
            // Update checkout min date when checkin changes
            document.getElementById('checkin').addEventListener('change', function() {
                const checkinDate = new Date(this.value);
                checkinDate.setDate(checkinDate.getDate() + 1);
                document.getElementById('checkout').min = checkinDate.toISOString().split('T')[0];
            });
        });

        // Smooth scrolling for better UX
        document.addEventListener('click', function(e) {
            if (e.target.classList.contains('cta-button')) {
                e.preventDefault();
                const href = e.target.getAttribute('onclick');
                if (href && href.includes('contact')) {
                    showPage('contact');
                }
            }
        });
    </script>
</body>
</html>
