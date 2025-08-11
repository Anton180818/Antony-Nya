<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Antony Nya - Work Health & Safety Professional</title>

    <style>

        * {

            margin: 0;

            padding: 0;

            box-sizing: border-box;

        }

        body {

            font-family: 'Arial', sans-serif;

            line-height: 1.6;

            color: #333;

            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

            min-height: 100vh;

        }

        .container {

            max-width: 1200px;

            margin: 0 auto;

            padding: 0 20px;

        }

        header {

            background: rgba(255, 255, 255, 0.95);

            backdrop-filter: blur(10px);

            padding: 2rem 0;

            box-shadow: 0 4px 20px rgba(0,0,0,0.1);

            position: sticky;

            top: 0;

            z-index: 100;

        }

        .header-content {

            display: flex;

            align-items: center;

            gap: 2rem;

            flex-wrap: wrap;

        }

        .profile-img {

            width: 120px;

            height: 120px;

            border-radius: 50%;

            background: linear-gradient(45deg, #667eea, #764ba2);

            display: flex;

            align-items: center;

            justify-content: center;

            color: white;

            font-size: 2rem;

            font-weight: bold;

            box-shadow: 0 8px 25px rgba(0,0,0,0.2);

        }

        .header-text {

            flex: 1;

        }

        .header-text h1 {

            font-size: 2.5rem;

            margin-bottom: 0.5rem;

            background: linear-gradient(45deg, #667eea, #764ba2);

            -webkit-background-clip: text;

            -webkit-text-fill-color: transparent;

            background-clip: text;

        }

        .tagline {

            font-size: 1.2rem;

            color: #666;

            margin-bottom: 1rem;

        }

        .contact-info {

            display: flex;

            gap: 2rem;

            flex-wrap: wrap;

        }

        .contact-info span {

            color: #555;

            font-weight: 500;

        }

        nav {

            background: rgba(255, 255, 255, 0.9);

            padding: 1rem 0;

            margin-bottom: 2rem;

            border-radius: 10px;

            box-shadow: 0 4px 15px rgba(0,0,0,0.1);

        }

        .nav-links {

            display: flex;

            justify-content: center;

            gap: 2rem;

            flex-wrap: wrap;

        }

        .nav-links a {

            text-decoration: none;

            color: #555;

            padding: 0.5rem 1.5rem;

            border-radius: 25px;

            transition: all 0.3s ease;

            font-weight: 500;

        }

        .nav-links a:hover, .nav-links a.active {

            background: linear-gradient(45deg, #667eea, #764ba2);

            color: white;

            transform: translateY(-2px);

        }

        .section {

            background: rgba(255, 255, 255, 0.95);

            margin: 2rem 0;

            padding: 2rem;

            border-radius: 15px;

            box-shadow: 0 8px 30px rgba(0,0,0,0.1);

            backdrop-filter: blur(10px);

            display: none;

        }

        .section.active {

            display: block;

            animation: fadeInUp 0.6s ease-out;

        }

        @keyframes fadeInUp {

            from {

                opacity: 0;

                transform: translateY(30px);

            }

            to {

                opacity: 1;

                transform: translateY(0);

            }

        }

        .section h2 {

            font-size: 2rem;

            margin-bottom: 1.5rem;

            color: #333;

            border-bottom: 3px solid;

            border-image: linear-gradient(45deg, #667eea, #764ba2) 1;

            padding-bottom: 0.5rem;

        }

        .skills-grid {

            display: grid;

            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));

            gap: 1.5rem;

            margin-top: 2rem;

        }

        .skill-category {

            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);

            padding: 1.5rem;

            border-radius: 10px;

            box-shadow: 0 4px 15px rgba(0,0,0,0.1);

        }

        .skill-category h3 {

            color: #333;

            margin-bottom: 1rem;

            font-size: 1.2rem;

        }

        .skill-tags {

            display: flex;

            flex-wrap: wrap;

            gap: 0.5rem;

        }

        .skill-tag {

            background: linear-gradient(45deg, #667eea, #764ba2);

            color: white;

            padding: 0.3rem 0.8rem;

            border-radius: 15px;

            font-size: 0.9rem;

            font-weight: 500;

        }

        .project-card {

            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);

            padding: 2rem;

            margin: 1.5rem 0;

            border-radius: 15px;

            box-shadow: 0 8px 25px rgba(0,0,0,0.1);

            transition: transform 0.3s ease, box-shadow 0.3s ease;

        }

        .project-card:hover {

            transform: translateY(-5px);

            box-shadow: 0 15px 40px rgba(0,0,0,0.2);

        }

        .project-title {

            font-size: 1.5rem;

            font-weight: bold;

            color: #333;

            margin-bottom: 1rem;

        }

        .project-meta {

            display: grid;

            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));

            gap: 1rem;

            margin-bottom: 1rem;

            font-size: 0.9rem;

        }

        .project-meta span {

            background: rgba(255,255,255,0.8);

            padding: 0.3rem 0.8rem;

            border-radius: 8px;

            font-weight: 500;

        }

        .achievements {

            display: grid;

            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));

            gap: 1.5rem;

        }

        .achievement-card {

            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);

            padding: 1.5rem;

            border-radius: 15px;

            box-shadow: 0 6px 20px rgba(0,0,0,0.1);

        }

        .achievement-icon {

            font-size: 2rem;

            margin-bottom: 1rem;

        }

        .certifications-grid {

            display: grid;

            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));

            gap: 1rem;

        }

        .cert-item {

            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);

            padding: 1rem;

            border-radius: 10px;

            box-shadow: 0 4px 15px rgba(0,0,0,0.08);

            font-weight: 500;

        }

        .profile-summary {

            font-size: 1.1rem;

            line-height: 1.8;

            color: #555;

            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);

            padding: 2rem;

            border-radius: 15px;

            margin-bottom: 2rem;

        }

        .cta-button {

            background: linear-gradient(45deg, #667eea, #764ba2);

            color: white;

            padding: 1rem 2rem;

            border: none;

            border-radius: 25px;

            font-size: 1.1rem;

            font-weight: 600;

            cursor: pointer;

            transition: all 0.3s ease;

            text-decoration: none;

            display: inline-block;

            margin-top: 1rem;

        }

        .cta-button:hover {

            transform: translateY(-2px);

            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);

        }

        @media (max-width: 768px) {

            .header-content {

                text-align: center;

            }

            .header-text h1 {

                font-size: 2rem;

            }

            .nav-links {

                gap: 1rem;

            }

            .contact-info {

                justify-content: center;

            }

        }

    </style>

</head>

<body>

    <header>

        <div class="container">

            <div class="header-content">

                <div class="profile-img">AN</div>

                <div class="header-text">

                    <h1>Antony Nya</h1>

                    <p class="tagline">Work Health & Safety Professional | ISO Lead Auditor | Safety Management Systems</p>

                    <div class="contact-info">

                        <span>📧 <a href="mailto:Anton.nya46@gmail.com">Anton.nya46@gmail.com</a></span>

                        <span>📍 Singapore</span>

                        <span>🔗 <a href="https://www.linkedin.com/in/anton-nya/" target="_blank">LinkedIn Profile</a></span>

                    </div>

                </div>

            </div>

        </div>

    </header>

    <div class="container">

        <nav>

            <div class="nav-links">

                <a href="javascript:void(0)" class="nav-link active" onclick="showSection('profile', this)">Profile</a>

                <a href="javascript:void(0)" class="nav-link" onclick="showSection('skills', this)">Skills</a>

                <a href="javascript:void(0)" class="nav-link" onclick="showSection('projects', this)">Major Projects</a>

                <a href="javascript:void(0)" class="nav-link" onclick="showSection('achievements', this)">Key Achievements</a>

                <a href="javascript:void(0)" class="nav-link" onclick="showSection('certifications', this)">Certifications</a>

            </div>

        </nav>

        <section id="profile" class="section active">

            <h2>Professional Profile</h2>

            <div class="profile-summary">

                <p><strong>Enthusiastic and experienced Safety and Quality Management Professional</strong> with two decades of expertise in navigating organizations through zero harm environments. Proven track record in maintaining a "zero-harm-culture" and skilled in incident/accident investigation, reporting & facilitation of root cause analysis to prevent recurrence.</p>

                <p>Strong focus in all aspects of safety, quality and environmental aspects, fostering teams towards offering safety excellence and driving a 'risk aware' culture. Detail oriented, forward thinking and focused individual with a can-do approach.</p>

                <p><strong>Recent Achievement:</strong> Successfully achieved certification under ISO9001, ISO45001, ISO14001 in October 2024 for Energy Bay across three Australian states, managing and maintaining the integrated management system through March 2025.</p>

            </div>

            <a href="mailto:Anton.nya46@gmail.com" class="cta-button">Get In Touch</a>

        </section>

        <section id="skills" class="section">

            <h2>Core Competencies</h2>

            <div class="skills-grid">

                <div class="skill-category">

                    <h3>🛡️ Safety Management</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">Work Health & Safety</span>

                        <span class="skill-tag">Safety Management Systems</span>

                        <span class="skill-tag">Risk Management</span>

                        <span class="skill-tag">Root Cause Analysis</span>

                        <span class="skill-tag">Incident Investigation</span>

                        <span class="skill-tag">Safety Assurance</span>

                    </div>

                </div>

                <div class="skill-category">

                    <h3>🔍 Auditing & Compliance</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">ISO45001 Lead Auditor</span>

                        <span class="skill-tag">ISO9001 Lead Auditor</span>

                        <span class="skill-tag">Regulatory Compliance</span>

                        <span class="skill-tag">Inspections/Audits</span>

                        <span class="skill-tag">ICAM Investigations</span>

                    </div>

                </div>

                <div class="skill-category">

                    <h3>⚙️ Technical Engineering</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">Mechanical Engineering</span>

                        <span class="skill-tag">Power Plant Operations</span>

                        <span class="skill-tag">Pressure Vessels</span>

                        <span class="skill-tag">Non-destructive Testing</span>

                        <span class="skill-tag">Fabrication & Welding</span>

                    </div>

                </div>

                <div class="skill-category">

                    <h3>📊 Quality Management</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">Quality Assurance</span>

                        <span class="skill-tag">Quality Control</span>

                        <span class="skill-tag">QMS Implementation</span>

                        <span class="skill-tag">Process Improvement</span>

                        <span class="skill-tag">Quality Surveillance</span>

                    </div>

                </div>

                <div class="skill-category">

                    <h3>👥 Leadership & Management</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">Team Leadership</span>

                        <span class="skill-tag">Mentoring & Coaching</span>

                        <span class="skill-tag">Strategic Planning</span>

                        <span class="skill-tag">Project Management</span>

                        <span class="skill-tag">Training Delivery</span>

                    </div>

                </div>

                <div class="skill-category">

                    <h3>🌍 International Experience</h3>

                    <div class="skill-tags">

                        <span class="skill-tag">Multi-jurisdictional</span>

                        <span class="skill-tag">Cross-cultural Teams</span>

                        <span class="skill-tag">Global Standards</span>

                        <span class="skill-tag">International Projects</span>

                        <span class="skill-tag">AI Technology Applications</span>

                    </div>

                </div>

            </div>

        </section>

        <section id="projects" class="section">

            <h2>Major Projects & Engagements</h2>

            <div class="project-card">

                <div class="project-title">Energy Bay - Integrated Management System Implementation</div>

                <div class="project-meta">

                    <span><strong>Role:</strong> Safety Manager/Consultant</span>

                    <span><strong>Duration:</strong> Multi-year engagement</span>

                    <span><strong>Location:</strong> Australia (3 States)</span>

                    <span><strong>Outcome:</strong> ISO9001/45001/14001 Certification</span>

                </div>

                <p><strong>Key Responsibilities:</strong> Led the design and development of an integrated management system across Victoria, Queensland, and NSW. Performed gap analysis, developed compliance frameworks, conducted internal audits, and achieved full ISO certification in October 2024.</p>

            </div>

            <div class="project-card">

                <div class="project-title">Whitegate Village Power Station - 450MW Construction</div>

                <div class="project-meta">

                    <span><strong>Role:</strong> Balance of Plant Engineer</span>

                    <span><strong>Duration:</strong> 18 months</span>

                    <span><strong>Client:</strong> Bord Gais, Ireland</span>

                    <span><strong>Capacity:</strong> 450MW CCGT</span>

                </div>

                <p><strong>Achievement:</strong> Responsible for system engineering, quality, and safety compliance for all pressure systems. Led commissioning activities and implemented comprehensive WHS/QMS requirements site-wide.</p>

            </div>

            <div class="project-card">

                <div class="project-title">Vasillikos Power Stations - Twin 220MW Plants</div>

                <div class="project-meta">

                    <span><strong>Role:</strong> Senior Quality Surveillance Engineer</span>

                    <span><strong>Duration:</strong> 4.5 years</span>

                    <span><strong>Client:</strong> Electricity Authority of Cyprus</span>

                    <span><strong>Team Size:</strong> 540+ contractors</span>

                </div>

                <p><strong>Scope:</strong> Ensured compliance with international standards and contract specifications for construction and commissioning of two 220MW power stations. Managed quality surveillance and welding engineering activities.</p>

            </div>

            <div class="project-card">

                <div class="project-title">Alstom Setubal Quality Audit - Portugal</div>

                <div class="project-meta">

                    <span><strong>Role:</strong> Senior Quality Surveillance Engineer</span>

                    <span><strong>Duration:</strong> 12 months</span>

                    <span><strong>Standards:</strong> International & ASME</span>

                    <span><strong>Recognition:</strong> ASME Commendation</span>

                </div>

                <p><strong>Recognition:</strong> Personally thanked by ASME AI for due diligence and providing extensive data for solving transverse cracking issues in P91/P92 alloy materials. Conducted comprehensive QMS and fabrication audit.</p>

            </div>

        </section>

        <section id="achievements" class="section">

            <h2>Key Achievements & Value Delivered</h2>

            <div class="achievements">

                <div class="achievement-card">

                    <div class="achievement-icon">🏆</div>

                    <h3>ISO Certification Success</h3>

                    <p>Successfully achieved triple ISO certification (ISO9001, ISO45001, ISO14001) for Energy Bay in October 2024, implementing integrated management systems across three Australian states.</p>

                </div>

                <div class="achievement-card">

                    <div class="achievement-icon">💰</div>

                    <h3>Cost Savings Achievement</h3>

                    <p>Saved client $500K+ annually by spearheading complex engineering compliance projects and implementing strategic safety improvements.</p>

                </div>

                <div class="achievement-card">

                    <div class="achievement-icon">🎯</div>

                    <h3>Zero Harm Culture</h3>

                    <p>Successfully fostered zero-harm safety cultures across multiple organizations, with proven track record in incident prevention and risk mitigation.</p>

                </div>

                <div class="achievement-card">

                    <div class="achievement-icon">🔧</div>

                    <h3>Asset Management Excellence</h3>

                    <p>Developed and implemented asset management framework for 4K+ pressure equipment items and 1.2K classified plant items, ensuring regulatory compliance.</p>

                </div>

                <div class="achievement-card">

                    <div class="achievement-icon">🌍</div>

                    <h3>International Recognition</h3>

                    <p>Received John Barnes Award for integrity and Employee Award for teamwork. Commended by ASME for technical contributions to P91/P92 material research.</p>

                </div>

                <div class="achievement-card">

                    <div class="achievement-icon">📊</div>

                    <h3>Regulatory Expertise</h3>

                    <p>Managed portfolio of railway operators ensuring compliance with Rail Safety National Law, conducted regulatory auditing, and streamlined workflows across multi-state operations.</p>

                </div>

            </div>

        </section>

        <section id="certifications" class="section">

            <h2>Professional Certifications & Education</h2>

            <div class="certifications-grid">

                <div class="cert-item">🎓 Higher National Diploma in Engineering - University of Dundee, UK</div>

                <div class="cert-item">🛡️ Advanced Certificate in Workplace Safety and Health - Singapore</div>

                <div class="cert-item">🏗️ Workplace Safety and Health Management in Construction Industry</div>

                <div class="cert-item">⚙️ Supervise Workplace Safety and Health in Process Plant</div>

                <div class="cert-item">📋 ISO45001 Lead Auditor Safety Management Systems</div>

                <div class="cert-item">✅ ISO9001 Lead Auditor Quality Management Systems</div>

                <div class="cert-item">🔍 ICAM Lead Investigator</div>

                <div class="cert-item">🎯 WSQ - Manage Work at Height</div>

                <div class="cert-item">🏗️ WSQ - Confined Space Management</div>

                <div class="cert-item">⬆️ Supervise Safe Lifting Operations</div>

                <div class="cert-item">🏭 Diploma Work Health and Safety</div>

                <div class="cert-item">⚡ Diploma in Quality Assurance</div>

                <div class="cert-item">🔧 Diploma of Engineering, Perform Inspection (Basic & Advanced)</div>

                <div class="cert-item">📊 Certificate Integrated Risk & Compliance</div>

                <div class="cert-item">🎯 Certificate Risk-Based Inspection</div>

                <div class="cert-item">🤖 AI Generalist Course - Outskill</div>

                <div class="cert-item">👨‍🏫 Diploma - Teach English as a Foreign Language</div>

                <div class="cert-item">👥 Member Engineers Australia</div>

            </div>

        </section>

    </div>

    <script>

        function showSection(sectionId, clickedLink) {

            const sections = document.querySelectorAll('.section');

            sections.forEach(section => {

                section.classList.remove('active');

            });

            const navLinks = document.querySelectorAll('.nav-link');

            navLinks.forEach(link => {

                link.classList.remove('active');

            });

            document.getElementById(sectionId).classList.add('active');

            clickedLink.classList.add('active');

        }

        document.addEventListener('DOMContentLoaded', function() {

            const projectCards = document.querySelectorAll('.project-card');

            projectCards.forEach(card => {

                card.addEventListener('mouseenter', function() {

                    this.style.transform = 'translateY(-8px) scale(1.02)';

                });

                card.addEventListener('mouseleave', function() {

                    this.style.transform = 'translateY(0) scale(1)';

                });

            });

            const skillTags = document.querySelectorAll('.skill-tag');

            skillTags.forEach(tag => {

                tag.addEventListener('click', function() {

                    this.style.transform = 'scale(1.1)';

                    setTimeout(() => {

                        this.style.transform = 'scale(1)';

                    }, 200);

                });

            });

        });

    </script>

</body>

</html>
