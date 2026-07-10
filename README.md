<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Khemraj Bhattarai | Personal Portfolio</title>
    <style>
        :root {
            --primary-color: #00adb5;
            --bg-color: #222831;
            --card-bg: #393e46;
            --text-color: #eeeeee;
            --text-muted: #aaaaaa;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        header {
            text-align: center;
            padding: 5rem 1rem;
            background-color: var(--card-bg);
            border-bottom: 4px solid var(--primary-color);
        }

        header h1 {
            margin: 0;
            font-size: 3rem;
            color: var(--primary-color);
            letter-spacing: 2px;
        }

        .subtitle {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-top: 10px;
            font-weight: 500;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 2rem;
        }

        section {
            margin-bottom: 4rem;
        }

        h2 {
            color: var(--primary-color);
            font-size: 2rem;
            border-bottom: 2px solid var(--primary-color);
            display: inline-block;
            padding-bottom: 8px;
            margin-bottom: 1.5rem;
        }

        p {
            font-size: 1.1rem;
            color: var(--text-muted);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background-color: var(--card-bg);
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            margin-top: 0;
            color: var(--primary-color);
        }

        .card ul {
            padding-left: 1.2rem;
            color: var(--text-muted);
        }

        .skills-container {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .skill-tag {
            background-color: var(--primary-color);
            color: #ffffff;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 1rem;
            font-weight: bold;
        }

        .contact-info {
            background-color: var(--card-bg);
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
        }

        .contact-info p {
            margin: 10px 0;
            font-size: 1.1rem;
        }

        a {
            color: var(--primary-color);
            text-decoration: none;
            font-weight: bold;
        }

        a:hover {
            text-decoration: underline;
        }

        footer {
            text-align: center;
            padding: 2rem;
            background-color: var(--card-bg);
            margin-top: 2rem;
            color: var(--text-muted);
            border-top: 1px solid #444;
        }

        /* Responsive */
        @media (max-width: 768px) {
            header h1 {
                font-size: 2.2rem;
            }
            .subtitle {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Khemraj Bhattarai</h1>
        <div class="subtitle">Video Maker | Video Editor | AI Content Creator | Website Creator | Electrician</div>
    </header>

    <div class="container">
        
        <section id="about">
            <h2>About Me & My Journey</h2>
            <p>Hello, I am Khemraj Bhattarai from Okhaldhunga, Nepal. I started my journey with practical experience and self-learning, studying up to Class 11 and continuously developing my skills through real-world work, technology, and creativity.</p>
            <p>Currently, I am working in Qatar as an Electrician. Along with my professional work, I am deeply passionate about digital media, animation, video production, and AI-based content creation. I combine my electrical profession with my passion for digital creativity, creating engaging animation videos (especially bird animation content), editing videos, developing websites, and managing content on platforms like Facebook and Google.</p>
        </section>

        <section id="experience">
            <h2>Work Experience & Projects</h2>
            <div class="grid">
                <div class="card">
                    <h3>Electrician (Qatar)</h3>
                    <p>Current primary profession, balancing technical day-to-day work with a passion for digital creativity.</p>
                </div>
                <div class="card">
                    <h3>Digital Content Creator</h3>
                    <p>Part-time role managing animation video creation, video editing, website creation, and social media content.</p>
                </div>
                <div class="card">
                    <h3>Current Projects</h3>
                    <ul>
                        <li><strong>YouTube Channel:</strong> Nepali Cartoon</li>
                        <li><strong>Facebook Project:</strong> AR Creation</li>
                    </ul>
                </div>
            </div>
        </section>

        <section id="services">
            <h2>My Services</h2>
            <div class="grid">
                <div class="card">
                    <h3>🎬 Video Creation & Editing</h3>
                    <ul>
                        <li>YouTube video production</li>
                        <li>Animation video creation (Bird animation)</li>
                        <li>Professional video editing and improvement</li>
                    </ul>
                </div>
                <div class="card">
                    <h3>🤖 AI Content Creation</h3>
                    <ul>
                        <li>AI-generated images and videos</li>
                        <li>AI voice and creative content</li>
                        <li>Story-based digital content</li>
                    </ul>
                </div>
                <div class="card">
                    <h3>🌐 Website Creation</h3>
                    <ul>
                        <li>Personal portfolio websites</li>
                        <li>Website design and management</li>
                        <li>Digital profile development</li>
                    </ul>
                </div>
                <div class="card">
                    <h3>📱 Social Media Management</h3>
                    <ul>
                        <li>Facebook & Google content posting</li>
                        <li>Online content management</li>
                        <li>Audience engagement strategies</li>
                    </ul>
                </div>
            </div>
        </section>

        <section id="skills">
            <h2>Skills & Expertise</h2>
            <div class="skills-container">
                <div class="skill-tag">Video Editing</div>
                <div class="skill-tag">Animation Creation</div>
                <div class="skill-tag">AI Content Creation</div>
                <div class="skill-tag">Website Development</div>
                <div class="skill-tag">Graphic Design</div>
                <div class="skill-tag">Audio Editing</div>
                <div class="skill-tag">Digital Marketing</div>
                <div class="skill-tag">Creative Storytelling</div>
            </div>
        </section>

        <section id="contact">
            <h2>Contact Information</h2>
            <div class="contact-info">
                <p>📍 <strong>Location:</strong> Qatar / Okhaldhunga, Nepal</p>
                <p>📞 <strong>Phone:</strong> +974 9842582606</p>
                <p>✉️ <strong>Email:</strong> <a href="mailto:Khemr945@gmail.com">Khemr945@gmail.com</a></p>
                <p>🌐 <strong>Website:</strong> <a href="http://khemrajbhattrai.com.np" target="_blank">khemrajbhattrai.com.np</a></p>
                <p>📘 <strong>Facebook:</strong> <a href="https://www.facebook.com/share/194mqvoHeW/?mibextid=wwXIfr" target="_blank">Let's Connect on Facebook</a></p>
            </div>
        </section>

    </div>

    <footer>
        <p>&copy; 2026 Khemraj Bhattarai. All Rights Reserved.</p>
    </footer>

</body>
</html>
