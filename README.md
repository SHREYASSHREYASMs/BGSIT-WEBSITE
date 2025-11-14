<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Adichunchanagiri University - Excellence in Education</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow-x: hidden;
            background: #f8f9fa;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #1a237e 0%, #283593 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            display: flex;
            align-item:center;
            gap: 0.5rem;
        }

        .logo-icon {
            width: 100px;
            height: 0px;

            border-radius: 50%;
            display: flex;
            align-items:left;
            justify-content:left;
            color:white;
            font-weight: bold;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            transition: all 0.3s;
            padding: 0.5rem 1rem;
            border-radius: 5px;
        }

        nav a:hover {
            background: rgba(255,255,255,0.1);
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            height: 90vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: moveGrid 20s linear infinite;
        }

        @keyframes moveGrid {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            padding: 2rem;
            animation: fadeInUp 1s ease;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }-
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.95;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary {
            background: white;
            color: #667eea;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }

        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
        }

        .btn-secondary:hover {
            background: white;
            color: #667eea;
        }

        /* Features Section */
        .features {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #1a237e;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.3s;
            cursor: pointer;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
            color: white;
        }

        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #1a237e;
        }

        .feature-card p {
            color: #666;
            line-height: 1.6;
        }

        /* Programs Section */
        .programs {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            padding: 5rem 2rem;
            color: white;
        }

        .programs-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .programs-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .program-card {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid rgba(255,255,255,0.2);
            transition: all 0.3s;
        }

        .program-card:hover {
            background: rgba(255,255,255,0.25);
            transform: scale(1.05);
        }

        .program-card h3 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
        }

        /* Gallery Section */
.gallery {
  padding: 60px 20px;
  background-color: #f5f7fa;
  text-align: center;
}

.gallery h2 {
  font-size: 32px;
  color: #004080;
  margin-bottom: 30px;
  text-transform: uppercase;
  letter-spacing: 1px;
}


        /* Stats Section */
        .stats {
            padding: 5rem 2rem;
            background: #1a237e;
            color: white;
        }

        .stats-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 3rem;
            text-align: center;
        }

        .stat-item h2 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
            color: #f093fb;
        }

        .stat-item p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        /* Contact Section */
        .contact {
            padding: 5rem 2rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .contact-form {
            background: white;
            padding: 3rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #1a237e;
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #667eea;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }

        /* Footer */
        footer {
            background: #1a237e;
            color: white;
            padding: 3rem 2rem;
            text-align: center;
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
            flex-wrap: wrap;
        }

        .footer-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: #f093fb;
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: #1a237e;
                flex-direction: column;
                padding: 1rem;
            }

            nav ul.active {
                display: flex;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .cta-buttons {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">
                <div class="logo-icon"><img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.36809.rartemp\images.png"width="120" height="125"></div>
                <span><h4>ADHICHUNCHANAGIRI UNIVERSITY<br>
		      FACULTY OF ENGINEERING,MANAGEMENT AND TECHNOLOGY<br></h4>
		     <h6>BG Nagar-571448,Nagamangala(T)Mandya(D),Karnataka</h6></span>
            </div>
            <button class="mobile-menu-btn" onclick="toggleMenu()">☰</button>
            <ul id="nav-menu">
                <li><a href="#home">Home</a></li>
                <li><a href="#features">About</a></li>
                <li><a href="#programs">Programs</a></li>
	        	<li><a href="#gallery">gallery</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero" id="home">
        <div class="hero-content">
            <h2>Welcome to Adichunchanagiri University</h2>
            <p>Empowering minds, shaping futures through excellence in education and research</p>
            <div class="cta-buttons">
	    <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.20682.rartemp\mcv23461_585fc1dd042ca7cc1c4499c17c0a5d33.jpg"width="800" length="800">
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <h2 class="section-title">Why Choose Us</h2>
        <div class="features-grid">
            <div class="feature-card">
                <div class="feature-icon">🎓</div>
                <h3>Academic Excellence</h3>
                <p>High-class faculty and comprehensive curriculum designed to foster critical thinking and innovation.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🔬</div>
                <h3>Research Facilities</h3>
                <p>State-of-the-art laboratories and research centers equipped with modern technology.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🌍</div>
                <h3>Global Exposure</h3>
                <p> collaborations and exchange programs with leading universities worldwide.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">💼</div>
                <h3>Career Support</h3>
                <p>Dedicated placement cell with strong industry connections ensuring excellent career opportunities.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🏆</div>
                <h3>Accreditation</h3>
                <p>Recognized by UGC and accredited by NAAC with high academic standards.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🎯</div>
                <h3>Holistic Development</h3>
                <p>Focus on overall personality development through sports, cultural activities, and leadership programs.</p>
            </div>
        </div>
    </section>

    <section class="programs" id="programs">
        <div class="programs-container">
            <h2 class="section-title">Our Programs</h2>
            <div class="programs-grid">
                <div class="program-card">
                    <h3>Engineering & Technology</h3>
                    <h3>M.Tech programs</h3><p> in various specializations like
		       >Computer science&Engineering<br>
		       >Electronics&Communication<br>
		       >Civil&Engineering<br>
		       >Mechanical&Engineering<br> </p>
                </div>
                <div class="program-card">
                    <h3>Medical Sciences</h3>
                    <p>MBBS, MD, MS, and allied health programs</p>
                </div>
                <div class="program-card">
                    <h3>Management Studies</h3>
                    <p>MBA,MCOM, PGDM with specialized tracks</p>
                </div>
                <div class="program-card">
                    <h3>Arts & Sciences</h3>
                    <p>BA, BSc, MA, MSc in diverse disciplines</p>
                </div>
                <div class="program-card">
                    <h3>Pharmacy</h3>
                    <p>B.Pharm, D-Pharm, M.Pharm, and doctoral programs</p>
                </div>
                <div class="program-card">
                    <h3>Research Programs</h3>
                    <p>Ph.D. programs across multiple disciplines</p>
                </div>
            </div>
        </div>
    </section>
     
    
    	<section class="gallery section" id="gallery">
            <div class="Gallery">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.43569.rartemp\download (1).jpg">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.49874.rartemp\download (2).jpg">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.2353.rartemp\download (3).jpg">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.4864.rartemp\download (4).jpg">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.8071.rartemp\download (5).jpg">
                <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.11226.rartemp\download.jpg">
		        <img src="C:\Users\Dell\AppData\Local\Temp\Rar$DIa10504.13720.rartemp\images.jpg" width="200" height="200">
		        <img src="">
	    </div>
	</section>
         

    <section class="stats">
        <div class="stats-container">
            <div class="stat-item">
                <h2>15000+</h2>
                <p>Students</p>
            </div>
            <div class="stat-item">
                <h2>500+</h2>
                <p>Faculty Members</p>
            </div>
            <div class="stat-item">
                <h2>50+</h2>
                <p>Departments</p>
            </div>
            <div class="stat-item">
                <h2>95%</h2>
                <p>Placement Rate</p>
            </div>
        </div>
    </section>
    
    <section class="contact"id="contact">
        <table>
            <tr>
                <td>
                 <h3>Find Us on Google Maps</h3>
    	<div class="map-container">
     	 <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3888.117874577794!2d76.72757560000001!3d12.964308399999997!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bafeed69801ae53%3A0xa9dd86aab57869ad!2sBGS%20INSTITUTE%20OF%20TECHNOLOGY%20(%20BGSIT%20)!5e0!3m2!1sen!2sin!4v1760417494609!5m2!1sen!2sin" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
      	</iframe>    
                </td><td><h2 class="section title">Contact Information</h2>
	    <p><strong>Address:</stong>Adhichunchanagiri University,BG Nagar,nagamangala(T),Mandya(D),Karnataka</P>
	    <p><strong>Email:</strong>adhichunchanagiriuniversity@gmail.com</p>
    	    <p><strong>Phone:</strong>+91 9886108095</p>
            </tr>
            </td>
        </div>
        </table>
    </section>

    
	  
	  

    <footer>
        <div class="footer-content">
            <div class="footer-links">
                <a href="#home">Home</a>
                <a href="#features">About</a>
                <a href="#programs">Programs</a>
                <a href="#contact">Contact</a>
                <a href="#">Admissions</a>
                <a href="#">Campus Life</a>
            </div>
            <p>&copy; 2025 Adichunchanagiri University. All rights reserved.</p>
            <p>Empowering Education, Inspiring Excellence</p>
        </div>
    </footer>

    <script>
        function toggleMenu() {
            const menu = document.getElementById('nav-menu');
            menu.classList.toggle('active');
        }

        function handleSubmit(e) {
            e.preventDefault();
            alert('Thank you for your interest! We will get back to you soon.');
            e.target.reset();
        }

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                    // Close mobile menu if open
                    document.getElementById('nav-menu').classList.remove('active');
                }
            });
        });

        // Animate stats on scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    animateStats();
                    observer.unobserve(entry.target);
                }
            });
        });

        const statsSection = document.querySelector('.stats');
        if (statsSection) {
            observer.observe(statsSection);
        }

        function animateStats() {
            const stats = document.querySelectorAll('.stat-item h2');
            stats.forEach(stat => {
                const target = parseInt(stat.textContent);
                let count = 0;
                const increment = target / 50;
                const timer = setInterval(() => {
                    count += increment;
                    if (count >= target) {
                        stat.textContent = stat.textContent;
                        clearInterval(timer);
                    } else {
                        stat.textContent = Math.floor(count) + (stat.textContent.includes('+') ? '+' : '%');
                    }
                }, 30);
            });
        }
    </script>
</body>
</html>
