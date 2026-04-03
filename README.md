[index.html](https://github.com/user-attachments/files/26457962/index.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rafif - Personal System v2.0</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        :root {
            --body-bg-image: url('https://wallpaperaccess.com/full/8808075.png'); 
            --main-bg: rgba(10, 15, 25, 0.94); 
            --sidebar-bg: rgba(5, 10, 20, 0.98);
            --accent-color: #00d4ff; 
            --accent-glow: rgba(0, 212, 255, 0.6);
            --text-on-accent: #050a14; 
            --text-main: #ffffff; 
            --text-dim: #cbd5e1; 
            --border-color: rgba(0, 212, 255, 0.3);
            --glass-bg: rgba(255, 255, 255, 0.05);
        }

        * {
            margin: 0; padding: 0; box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        html, body {
            height: 100%; width: 100%; overflow-x: hidden;
        }

        body {
            background-image: var(--body-bg-image);
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            flex-direction: column;
            color: var(--text-main);
        }

        /* macOS Header */
        .header-bar {
            height: 50px;
            background: rgba(0, 0, 0, 0.8);
            display: flex; align-items: center; justify-content: space-between;
            padding: 0 20px;
            border-bottom: 1px solid var(--border-color);
            z-index: 1000;
            position: sticky; top: 0;
        }

        .dots { display: flex; gap: 8px; }
        .dot { width: 12px; height: 12px; border-radius: 50%; }
        .close { background: #ff5f56; }
        .min { background: #ffbd2e; }
        .max { background: #27c93f; }

        .app-name {
            font-size: 11px; font-weight: 600;
            color: var(--text-dim); text-transform: uppercase; letter-spacing: 1px;
            margin-left: 10px;
        }

        .menu-toggle {
            display: none; color: var(--accent-color); cursor: pointer;
        }

        /* Main Layout */
        .app-container {
            display: flex; flex: 1; background: var(--main-bg); position: relative;
        }

        /* Sidebar Responsive */
        .sidebar {
            width: 260px; background: var(--sidebar-bg); padding: 30px 15px;
            border-right: 1px solid var(--border-color); display: flex;
            flex-direction: column; gap: 8px; transition: all 0.4s ease;
            z-index: 999;
        }

        .nav-link {
            display: flex; align-items: center; padding: 12px 18px;
            border-radius: 12px; color: var(--text-dim); text-decoration: none;
            font-size: 14px; cursor: pointer; transition: all 0.3s ease;
        }

        .nav-link i { margin-right: 12px; width: 18px; color: var(--accent-color); }
        .nav-link:hover { background: rgba(255, 255, 255, 0.05); color: var(--text-main); }

        .nav-link.active {
            background: var(--accent-color); color: var(--text-on-accent);
            font-weight: 700; box-shadow: 0 0 25px var(--accent-glow);
        }
        .nav-link.active i { color: var(--text-on-accent); }

        /* View Area */
        .view-area { 
            flex: 1; padding: 40px; overflow-y: auto; height: calc(100vh - 50px);
        }

        .page { display: none; max-width: 900px; margin: 0 auto; }
        .page.active { display: block; animation: fadeIn 0.6s ease; }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }

        /* HOME PAGE */
        .home-center {
            display: flex; flex-direction: column; align-items: center;
            justify-content: center; min-height: 70vh; text-align: center;
        }

        .pic-frame { position: relative; margin-bottom: 30px; }
        .pic-frame::after {
            content: ''; position: absolute; top: -10px; left: -10px; right: -10px; bottom: -10px;
            border-radius: 50%; border: 2px dashed var(--accent-color); animation: rotate 15s linear infinite;
        }

        @keyframes rotate { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

        .profile-pic {
            width: 180px; height: 180px; border-radius: 50%;
            object-fit: cover; border: 4px solid var(--accent-color);
            box-shadow: 0 0 40px var(--accent-glow); position: relative; z-index: 2;
        }

        .name-big { 
            font-size: 42px; font-weight: 800; margin-bottom: 10px; 
            background: linear-gradient(to right, #fff, var(--accent-color));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }

        .tagline-blue { color: var(--accent-color); font-size: 16px; letter-spacing: 2px; margin-bottom: 25px; text-transform: uppercase; }
        
        .typing-box {
            background: rgba(0, 0, 0, 0.6); border: 1px solid var(--border-color);
            padding: 12px 25px; border-radius: 40px; min-height: 45px;
        }

        #type-text { font-family: 'Courier New', monospace; font-size: 14px; color: var(--accent-color); }

        /* CARDS & GRID */
        .section-title { font-size: 28px; font-weight: 700; margin-bottom: 30px; color: var(--accent-color); display: flex; align-items: center; gap: 10px; }
        .card { background: var(--glass-bg); border: 1px solid var(--border-color); border-radius: 20px; padding: 25px; margin-bottom: 20px; }
        .card h3 { color: var(--accent-color); margin-bottom: 10px; font-size: 20px; }
        .card p { line-height: 1.7; color: var(--text-main); font-size: 15px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
        .highlight-text { color: var(--accent-color); font-weight: 600; }

        /* FORM STYLING */
        .contact-form { display: flex; flex-direction: column; gap: 15px; margin-top: 20px; }
        .contact-form input, .contact-form textarea {
            width: 100%; padding: 12px; background: rgba(0,0,0,0.4); border: 1px solid var(--border-color);
            color: white; border-radius: 10px; outline: none; transition: 0.3s;
        }
        .contact-form input:focus, .contact-form textarea:focus { border-color: var(--accent-color); box-shadow: 0 0 10px var(--accent-glow); }
        .btn-send {
            background: var(--accent-color); color: var(--text-on-accent); padding: 12px;
            border: none; border-radius: 10px; font-weight: 700; cursor: pointer; transition: 0.3s;
        }
        .btn-send:hover { transform: scale(1.02); box-shadow: 0 0 20px var(--accent-glow); }

        /* MOBILE RESPONSIVE */
        @media (max-width: 768px) {
            .menu-toggle { display: block; }
            .sidebar { position: fixed; left: -260px; top: 50px; height: calc(100vh - 50px); }
            .sidebar.open { left: 0; }
            .view-area { padding: 30px 20px; }
            .name-big { font-size: 32px; }
            .profile-pic { width: 150px; height: 150px; }
        }
    </style>
</head>
<body>

    <header class="header-bar">
        <div style="display: flex; align-items: center;">
            <div class="dots">
                <div class="dot close"></div>
                <div class="dot min"></div>
                <div class="dot max"></div>
            </div>
            <span class="app-name">Rafif OS v2.0</span>
        </div>
        <div class="menu-toggle" onclick="toggleMenu()">
            <i data-lucide="menu"></i>
        </div>
    </header>

    <div class="app-container">
        <nav class="sidebar" id="sidebar">
            <div class="nav-link active" onclick="openTab('home', this)"><i data-lucide="home"></i> Home</div>
            <div class="nav-link" onclick="openTab('about', this)"><i data-lucide="user"></i> Tentang Saya</div>
            <div class="nav-link" onclick="openTab('projects', this)"><i data-lucide="folder-code"></i> Proyek</div>
            <div class="nav-link" onclick="openTab('skills', this)"><i data-lucide="cpu"></i> Skill & Tools</div>
            <div class="nav-link" onclick="openTab('hobbies', this)"><i data-lucide="star"></i> Hobi</div>
            <div class="nav-link" onclick="openTab('contact', this)"><i data-lucide="mail"></i> Kontak</div>
        </nav>

        <main class="view-area" onclick="closeMenu()">
            
            <div id="home" class="page active">
                <div class="home-center">
                    <div class="pic-frame">
                        <img src="https://i.ibb.co.com/YFDLLncY/profil.jpg" class="profile-pic" alt="Rafif">
                    </div>
                    <h1 class="name-big">RAFIF</h1> 
                    <p class="tagline-blue">Calon IT Profesional di Masa Depan</p>
                    <div class="typing-box">
                        <span id="type-text"></span>
                    </div>
                </div>
            </div>

            <div id="about" class="page">
                <h2 class="section-title"><i data-lucide="user"></i> Tentang Saya</h2>
                <div class="card">
                    <p>Halo! Saya adalah <span class="highlight-text">Rafif</span>, mahasiswa <span class="highlight-text">Sistem Informasi di UBSI</span> yang berdedikasi tinggi dalam mengeksplorasi sinergi antara teknologi dan manajemen data.</p>
                    <br>
                    <p>Fokus saya saat ini adalah mengembangkan sistem cerdas berbasis <span class="highlight-text">Python</span> dan menciptakan desain UI/UX yang menarik.</p>
                </div>
                <div class="card">
                    <h3>Pendidikan</h3>
                    <p><span class="highlight-text">Universitas Bina Sarana Informatika (UBSI)</span><br>S1 Sistem Informasi — Semester Aktif</p>
                </div>
            </div>

            <div id="projects" class="page">
                <h2 class="section-title"><i data-lucide="code"></i> Proyek Saya</h2>
                <div class="grid">
                    <div class="card">
                        <h3>Bookstore Cashier</h3>
                        <p>Program kasir berbasis Python menggunakan library <span class="highlight-text">Pandas</span> untuk kalkulasi belanja otomatis.</p>
                    </div>
                    <div class="card">
                        <h3>Barbershop Management</h3>
                        <p>Sistem antrian dan CRUD data layanan barbershop menggunakan Python logic.</p>
                    </div>
                    <div class="card">
                        <h3>Snack Branding</h3>
                        <p>Digitalisasi bisnis catering melalui desain logo dan konten visual di Canva.</p>
                    </div>
                </div>
            </div>

            <div id="skills" class="page">
                <h2 class="section-title"><i data-lucide="terminal"></i> Technical Stack</h2>
                <div class="grid">
                    <div class="card"><h3>🌐 Frontend</h3><p>HTML5, CSS3 modern, dan JavaScript.</p></div>
                    <div class="card"><h3>🎨 Design</h3><p>Figma, Adobe XD, dan Canva.</p></div>
                    <div class="card"><h3>📊 Data</h3><p>Excel & Python (Pandas).</p></div>
                    <div class="card"><h3>🛠️ Tools</h3><p>VS Code, Git, AutoCAD.</p></div>
                </div>
            </div>

            <div id="hobbies" class="page">
                <h2 class="section-title"><i data-lucide="heart"></i> Hobi & Minat</h2>
                <div class="grid" style="text-align: center;">
                    <div class="card"><h1>🎣</h1><p>Memancing</p></div>
                    <div class="card"><h1>⚽</h1><p>Sepak Bola</p></div>
                    <div class="card"><h1>💻</h1><p>Ngoding</p></div>
                    <div class="card"><h1>🎮</h1><p>Gaming</p></div>
                </div>
            </div>

            <div id="contact" class="page">
                <h2 class="section-title"><i data-lucide="mail"></i> Hubungi Saya</h2>
                <div class="grid">
                    <div class="card">
                        <h3>Kirim Pesan</h3>
                        <p style="font-size: 13px; opacity: 0.7; margin-bottom: 15px;">Pesan akan langsung masuk ke email saya.</p>
                        <form action="https://formspree.io/f/mqakpnvb" method="POST" class="contact-form">
                            <input type="text" name="name" placeholder="Nama Kamu" required>
                            <input type="email" name="email" placeholder="Email Kamu (opsional)">
                            <textarea name="message" rows="4" placeholder="Tulis pesanmu di sini..." required></textarea>
                            <button type="submit" class="btn-send">Kirim Pesan <i data-lucide="send" style="width:14px; vertical-align:middle;"></i></button>
                        </form>
                    </div>
                    <div class="card">
                        <h3>Kontak Lainnya</h3>
                        <p style="margin-bottom: 10px;">📱 WA: <span class="highlight-text">085879423563</span></p>
                        <p style="margin-bottom: 10px;">📧 Email: <span class="highlight-text">fadurrahmanzufarr@gmail.com</span></p>
                        <p>📸 Instagram: <span class="highlight-text">@rafif_0_0</span></p>
                    </div>
                </div>
            </div>

        </main>
    </div>

    <script>
        lucide.createIcons();

        // Responsive Menu Functions
        function toggleMenu() {
            document.getElementById('sidebar').classList.toggle('open');
        }
        function closeMenu() {
            document.getElementById('sidebar').classList.remove('open');
        }

        // Tab Navigation
        function openTab(id, el) {
            document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            el.classList.add('active');
            document.getElementById(id).classList.add('active');
            
            closeMenu(); // Tutup sidebar di HP setelah pilih menu
            document.querySelector('.view-area').scrollTop = 0;
        }

        // Typing Effect
        const text = "Transforming complex data into elegant digital solutions...";
        let i = 0;
        function typing() {
            if (i < text.length) {
                document.getElementById("type-text").innerHTML += text.charAt(i);
                i++;
                setTimeout(typing, 50);
            }
        }

        window.onload = typing;
    </script>
</body>
</html>
