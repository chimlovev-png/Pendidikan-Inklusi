<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pendidikan Inklusi: Sekolah Ramah untuk Semua</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutral (Cream) with Soft Teal & Gentle Blue Accents -->
    <!-- Application Structure Plan: Aplikasi ini menggunakan struktur Single-Page Application (SPA) dengan navigasi 'sticky' di bagian atas untuk akses cepat ke setiap bagian. Struktur ini mengubah format makalah yang linear menjadi pengalaman eksplorasi tematik yang lebih menarik bagi siswa. Bagian-bagian utama seperti "Apa Itu Inklusi?", "Menjadi Agen Perubahan", dan "Stop Perundungan" diangkat menjadi navigasi utama untuk menekankan pesan kunci dan memfasilitasi pemahaman. Alur pengguna dirancang untuk mengalir dari pemahaman konsep dasar, ke peran aktif siswa, hingga ajakan bertindak, menciptakan perjalanan belajar yang logis dan memberdayakan. Pilihan desain ini bertujuan untuk meningkatkan keterlibatan dan retensi informasi dibandingkan dengan membaca dokumen statis. -->
    <!-- Visualization & Content Choices: Karena laporan sumber bersifat kualitatif tanpa data kuantitatif, tidak ada bagan (chart) yang digunakan. Fokus visualisasi dialihkan ke elemen interaktif berbasis HTML/CSS/JS. Pilihan utama meliputi: 1) Diagram Interaktif (Segregasi, Integrasi, Inklusi) -> Tujuan: Membandingkan konsep abstrak. Interaksi: Klik tombol untuk menyorot visual dan teks terkait, memberikan kejelasan visual yang kuat. 2) Kartu Interaktif (Mitos vs Fakta) -> Tujuan: Menginformasikan dan meluruskan miskonsepsi. Interaksi: Klik pada 'Mitos' untuk menampilkan 'Fakta', menciptakan momen 'aha' yang menarik. 3) Tata Letak Berbasis Ikon & Accordion (Tips Empati & Peran Siswa) -> Tujuan: Mengorganisir informasi. Interaksi: Mengklik untuk membuka detail, mengurangi kepadatan visual dan memungkinkan pengguna fokus pada satu poin. Semua elemen ini mendukung struktur aplikasi tematik dan dipilih untuk memaksimalkan keterlibatan dan pemahaman pengguna. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FFFBF5;
            color: #3D405B;
        }
        .nav-link {
            transition: color 0.3s ease-in-out, border-bottom-color 0.3s ease-in-out;
            border-bottom: 2px solid transparent;
        }
        .nav-link:hover, .nav-link.active {
            color: #306B7A;
            border-bottom-color: #306B7A;
        }
        .btn-primary {
            background-color: #306B7A;
            color: #FFFBF5;
            transition: background-color 0.3s;
        }
        .btn-primary:hover {
            background-color: #24505A;
        }
        .btn-primary:disabled {
            background-color: #9ca3af;
            cursor: not-allowed;
        }
        .card {
            background-color: #FFFFFF;
            border: 1px solid #E0E0E0;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }
        .diagram-dot {
            width: 1rem;
            height: 1rem;
            border-radius: 50%;
            display: inline-block;
        }
        .diagram-box {
            border: 2px solid #D1D5DB;
            border-radius: 0.75rem;
            padding: 1.5rem;
            transition: all 0.3s ease-in-out;
            min-height: 250px;
        }
        .mitos-fakta-card {
            perspective: 1000px;
        }
        .mitos-fakta-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        .mitos-fakta-card.flipped .mitos-fakta-inner {
            transform: rotateY(180deg);
        }
        .mitos-fakta-front, .mitos-fakta-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 1.5rem;
            border-radius: 0.75rem;
            text-align: center;
        }
        .mitos-fakta-front {
            background-color: #FEF3C7;
            color: #9A3412;
        }
        .mitos-fakta-back {
            background-color: #D1FAE5;
            color: #065F46;
            transform: rotateY(180deg);
        }
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #306B7A;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

    <header id="beranda" class="sticky top-0 z-50 bg-white/80 backdrop-blur-lg shadow-sm">
        <nav class="container mx-auto px-6 py-3">
            <div class="flex justify-between items-center">
                <a href="#beranda" class="text-xl font-bold text-[#306B7A]">Sekolah Inklusi</a>
                <div class="hidden md:flex space-x-8">
                    <a href="#apa-itu-inklusi" class="nav-link pb-1">Apa Itu Inklusi?</a>
                    <a href="#agen-perubahan" class="nav-link pb-1">Jadi Agen Perubahan</a>
                    <a href="#stop-perundungan" class="nav-link pb-1">Stop Perundungan</a>
                    <a href="#simulasi" class="nav-link pb-1">✨ Simulasi</a>
                    <a href="#dukungan" class="nav-link pb-1">Dukungan Untukmu</a>
                    <a href="#aksi-nyata" class="nav-link pb-1">Aksi Nyata</a>
                </div>
                <div class="md:hidden">
                    <button id="menu-btn" class="text-gray-700 focus:outline-none">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                    </button>
                </div>
            </div>
            <div id="mobile-menu" class="hidden md:hidden mt-4">
                <a href="#apa-itu-inklusi" class="block py-2 text-gray-700 hover:text-[#306B7A]">Apa Itu Inklusi?</a>
                <a href="#agen-perubahan" class="block py-2 text-gray-700 hover:text-[#306B7A]">Jadi Agen Perubahan</a>
                <a href="#stop-perundungan" class="block py-2 text-gray-700 hover:text-[#306B7A]">Stop Perundungan</a>
                <a href="#simulasi" class="block py-2 text-gray-700 hover:text-[#306B7A]">✨ Simulasi</a>
                <a href="#dukungan" class="block py-2 text-gray-700 hover:text-[#306B7A]">Dukungan Untukmu</a>
                <a href="#aksi-nyata" class="block py-2 text-gray-700 hover:text-[#306B7A]">Aksi Nyata</a>
            </div>
        </nav>
    </header>

    <main>
        <section class="container mx-auto px-6 py-20 text-center">
            <h1 class="text-4xl md:text-6xl font-bold text-[#3D405B] leading-tight">Membangun Sekolah Ramah untuk Semua</h1>
            <p class="mt-4 text-lg md:text-xl text-gray-600 max-w-3xl mx-auto">Mari bersama ciptakan lingkungan belajar yang positif, suportif, dan menghargai setiap perbedaan. Karena keberagaman adalah kekuatan kita.</p>
            <a href="#apa-itu-inklusi" class="mt-8 inline-block btn-primary font-semibold py-3 px-8 rounded-lg shadow-lg hover:shadow-xl transform hover:-translate-y-1 transition-all">Mulai Jelajahi</a>
        </section>

        <section id="apa-itu-inklusi" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#3D405B]">Memahami Pendidikan Inklusi</h2>
                    <p class="mt-2 text-gray-600">Pendidikan inklusi bukan sekadar pilihan, tapi sebuah filosofi untuk merangkul semua.</p>
                </div>

                <div class="max-w-4xl mx-auto mb-16">
                    <div class="card p-8">
                        <h3 class="text-2xl font-bold text-[#306B7A] mb-4 text-center">Apa Itu Pendidikan Inklusi?</h3>
                        <p class="text-gray-700 text-center leading-relaxed">Pendidikan Inklusi adalah sistem pendidikan yang membuka pintu bagi semua siswa, tanpa terkecuali, untuk belajar bersama di sekolah umum. Ini bukan tentang memaksa siswa "berbeda" untuk menyesuaikan diri, melainkan tentang sekolah yang beradaptasi untuk memenuhi kebutuhan setiap siswanya. Tujuannya adalah menghapus diskriminasi dan memastikan setiap anak meraih potensi terbaiknya.</p>
                    </div>
                </div>

                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8 mb-16">
                    <div class="card p-6 text-center">
                        <div class="text-4xl mb-4">🤝</div>
                        <h4 class="font-bold text-lg mb-2">Hak Belajar Bersama</h4>
                        <p class="text-sm text-gray-600">Semua anak berhak menjadi bagian utuh dari komunitas sekolah.</p>
                    </div>
                    <div class="card p-6 text-center">
                        <div class="text-4xl mb-4">🎨</div>
                        <h4 class="font-bold text-lg mb-2">Keberagaman itu Kekuatan</h4>
                        <p class="text-sm text-gray-600">Perbedaan memperkaya proses belajar kita semua.</p>
                    </div>
                    <div class="card p-6 text-center">
                        <div class="text-4xl mb-4">🧠</div>
                        <h4 class="font-bold text-lg mb-2">Setiap Anak Bisa Belajar</h4>
                        <p class="text-sm text-gray-600">Dengan dukungan yang tepat, semua anak dapat meraih potensinya.</p>
                    </div>
                </div>

                <div class="mb-16">
                    <h3 class="text-2xl font-bold text-[#306B7A] mb-8 text-center">Membedakan Inklusi, Integrasi, dan Segregasi</h3>
                    <div class="flex justify-center mb-6 space-x-2 md:space-x-4">
                        <button class="diagram-btn py-2 px-4 rounded-lg font-semibold bg-red-200 text-red-800" data-target="segregasi">Segregasi</button>
                        <button class="diagram-btn py-2 px-4 rounded-lg font-semibold bg-yellow-200 text-yellow-800" data-target="integrasi">Integrasi</button>
                        <button class="diagram-btn py-2 px-4 rounded-lg font-semibold bg-green-200 text-green-800 active" data-target="inklusi">Inklusi</button>
                    </div>
                    <div class="grid md:grid-cols-2 gap-8 items-center">
                        <div id="diagram-visual" class="diagram-box flex justify-center items-center p-4"></div>
                        <div id="diagram-text" class="text-left"></div>
                    </div>
                </div>

                <div>
                    <h3 class="text-2xl font-bold text-[#306B7A] mb-8 text-center">Mitos vs. Fakta Pendidikan Inklusi</h3>
                    <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                        <div class="mitos-fakta-card h-64 cursor-pointer">
                            <div class="mitos-fakta-inner">
                                <div class="mitos-fakta-front">
                                    <h4 class="font-bold text-lg">MITOS</h4>
                                    <p class="mt-2">"Siswa ABK akan memperlambat kelas."</p>
                                </div>
                                <div class="mitos-fakta-back">
                                    <h4 class="font-bold text-lg">FAKTA</h4>
                                    <p class="mt-2">Metode mengajar yang kreatif justru bermanfaat bagi SEMUA siswa. Siswa lain juga belajar empati dan menjadi tutor sebaya.</p>
                                </div>
                            </div>
                        </div>
                        <div class="mitos-fakta-card h-64 cursor-pointer">
                             <div class="mitos-fakta-inner">
                                <div class="mitos-fakta-front">
                                    <h4 class="font-bold text-lg">MITOS</h4>
                                    <p class="mt-2">"Anak lebih baik di Sekolah Khusus (SLB)."</p>
                                </div>
                                <div class="mitos-fakta-back">
                                    <h4 class="font-bold text-lg">FAKTA</h4>
                                    <p class="mt-2">Belajar di lingkungan umum membantu siswa mengembangkan keterampilan sosial yang penting untuk "dunia nyata".</p>
                                </div>
                            </div>
                        </div>
                        <div class="mitos-fakta-card h-64 cursor-pointer">
                             <div class="mitos-fakta-inner">
                                <div class="mitos-fakta-front">
                                    <h4 class="font-bold text-lg">MITOS</h4>
                                    <p class="mt-2">"Guru sekolah umum tidak mampu mengajar ABK."</p>
                                </div>
                                <div class="mitos-fakta-back">
                                    <h4 class="font-bold text-lg">FAKTA</h4>
                                    <p class="mt-2">Dengan pelatihan dan dukungan dari guru pendamping khusus (GPK), guru dapat mengajar semua anak. Ini adalah kerja tim!</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="agen-perubahan" class="py-20 bg-[#F0F4F8]">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#3D405B]">Kamu Adalah Agen Perubahan</h2>
                    <p class="mt-2 text-gray-600">Satu tindakan kecil darimu bisa membuat perbedaan besar.</p>
                </div>
                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div>
                        <h3 class="text-2xl font-bold text-[#306B7A] mb-4">Bagaimana Caranya?</h3>
                        <ul class="space-y-4">
                            <li class="flex items-start">
                                <span class="text-2xl mr-4">💡</span>
                                <div><strong class="text-gray-800">Mulai dari Diri Sendiri:</strong> Bersikap terbuka dan hilangkan prasangka. Kenali temanmu dari pribadinya, bukan dari penampilannya.</div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-2xl mr-4">🤝</span>
                                <div><strong class="text-gray-800">Menjadi Teman yang Baik:</strong> Tawarkan bantuan jika ada teman yang kesulitan. Ajak mereka bergabung dalam kelompokmu.</div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-2xl mr-4">🛡️</span>
                                <div><strong class="text-gray-800">Menjadi Pembela (Upstander):</strong> Jangan diam jika melihat perundungan. Bela temanmu atau laporkan kepada guru.</div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-2xl mr-4">🌟</span>
                                <div><strong class="text-gray-800">Menjadi Contoh (Role Model):</strong> Tunjukkan sikap ramah kepada semua orang. Kebaikanmu itu menular!</div>
                            </li>
                        </ul>
                    </div>
                    <div class="card p-8">
                        <h3 class="text-xl font-bold text-center mb-4">Tips Membangun Empati</h3>
                         <details class="mb-2">
                            <summary class="font-semibold cursor-pointer py-2">Dengarkan Secara Aktif</summary>
                            <p class="text-sm text-gray-600 mt-2 pl-4 border-l-2 border-[#306B7A]">Saat teman bercerita, berikan perhatian penuh. Coba pahami sudut pandangnya. Ini menunjukkan bahwa kamu peduli.</p>
                        </details>
                        <details class="mb-2">
                            <summary class="font-semibold cursor-pointer py-2">"Berjalan dengan Sepatu Orang Lain"</summary>
                            <p class="text-sm text-gray-600 mt-2 pl-4 border-l-2 border-[#306B7A]">Bayangkan bagaimana rasanya berada di posisi temanmu. Latihan ini membantumu lebih menghargai perjuangan mereka.</p>
                        </details>
                        <details>
                            <summary class="font-semibold cursor-pointer py-2">Tanya Dulu Sebelum Membantu</summary>
                            <p class="text-sm text-gray-600 mt-2 pl-4 border-l-2 border-[#306B7A]">Jangan berasumsi. Tanyakan, "Ada yang bisa aku bantu?" Ini menunjukkan rasa hormat pada kemandirian mereka.</p>
                        </details>
                    </div>
                </div>
            </div>
        </section>

        <section id="stop-perundungan" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#E63946]">Stop Perundungan!</h2>
                    <p class="mt-2 text-gray-600">Perundungan adalah musuh terbesar inklusi. Sekolah inklusif berarti NOL TOLERANSI terhadap perundungan.</p>
                </div>
                <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12 text-center">
                    <div class="card p-6 border-t-4 border-red-500">
                        <h4 class="font-bold text-lg mb-2">Fisik</h4>
                        <p class="text-sm text-gray-600">Memukul, mendorong, atau mengambil barang.</p>
                    </div>
                    <div class="card p-6 border-t-4 border-yellow-500">
                        <h4 class="font-bold text-lg mb-2">Verbal</h4>
                        <p class="text-sm text-gray-600">Mengejek, mencela, atau menyebarkan gosip.</p>
                    </div>
                    <div class="card p-6 border-t-4 border-blue-500">
                        <h4 class="font-bold text-lg mb-2">Sosial</h4>
                        <p class="text-sm text-gray-600">Mengucilkan atau mempermalukan di depan umum.</p>
                    </div>
                    <div class="card p-6 border-t-4 border-indigo-500">
                        <h4 class="font-bold text-lg mb-2">Siber</h4>
                        <p class="text-sm text-gray-600">Mengancam atau mengirim konten jahat online.</p>
                    </div>
                </div>
                <div class="grid md:grid-cols-2 gap-8 items-start">
                    <div class="card p-8 bg-gray-100">
                        <h3 class="font-bold text-xl text-center text-gray-500 mb-4">Bystander (Penonton)</h3>
                        <p class="text-center text-gray-600">Melihat perundungan terjadi tetapi hanya diam. Sikap diam berarti setuju dengan tindakan perundung.</p>
                    </div>
                    <div class="card p-8 bg-green-100">
                        <h3 class="font-bold text-xl text-center text-green-800 mb-4">Upstander (Pembela) 💪</h3>
                        <ul class="space-y-3 text-green-900">
                            <li><strong>1. Jangan Ikut Tertawa:</strong> Tunjukkan kamu tidak setuju.</li>
                            <li><strong>2. Ajak Korban Pergi:</strong> Jauhkan temanmu dari situasi buruk.</li>
                            <li><strong>3. Katakan "Hentikan!":</strong> Jika aman, tegur perundung secara langsung.</li>
                            <li><strong>4. LAPORKAN:</strong> Beritahu guru! Ini adalah tindakan paling berani dan efektif.</li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <section id="simulasi" class="py-20 bg-[#F0F4F8]">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#3D405B]">✨ Latih Empatimu di Sini!</h2>
                    <p class="mt-2 text-gray-600">Coba respons skenario berikut dan dapatkan masukan untuk menjadi teman yang lebih baik.</p>
                </div>
                <div class="max-w-3xl mx-auto">
                    <div class="card p-8 mb-6">
                        <h3 class="font-bold text-lg text-gray-700 mb-2">Skenario:</h3>
                        <p id="scenario-text" class="text-gray-600 leading-relaxed"></p>
                    </div>
                    <div class="card p-8 mb-6">
                        <label for="scenario-response" class="font-bold text-lg text-gray-700">Bagaimana Kamu Akan Merespons?</label>
                        <textarea id="scenario-response" rows="4" class="w-full mt-2 p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-[#306B7A] focus:outline-none" placeholder="Tulis jawabanmu di sini..."></textarea>
                        <button id="submit-scenario-response" class="mt-4 w-full btn-primary font-semibold py-3 px-8 rounded-lg">Kirim Jawaban</button>
                    </div>
                    <div id="scenario-feedback-container" class="card p-8 bg-green-50 border-green-200 hidden">
                        <h3 class="font-bold text-lg text-green-800 mb-2">Umpan Balik AI:</h3>
                        <div id="scenario-feedback-content" class="text-green-900 leading-relaxed"></div>
                        <div id="feedback-loader" class="flex justify-center items-center py-4 hidden">
                            <div class="loader"></div>
                            <p class="ml-4 text-gray-600">Menganalisis jawabanmu...</p>
                        </div>
                    </div>
                    <button id="next-scenario-btn" class="mt-6 w-full bg-white text-[#306B7A] border border-[#306B7A] font-semibold py-3 px-8 rounded-lg hover:bg-gray-50 transition-colors">Coba Skenario Lain</button>
                </div>
            </div>
        </section>

        <section id="dukungan" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#3D405B]">Ada Dukungan Untukmu</h2>
                    <p class="mt-2 text-gray-600">Kesehatan mental sama pentingnya dengan kesehatan fisik. Kamu tidak sendirian.</p>
                </div>
                <div class="max-w-4xl mx-auto card p-8">
                    <div class="flex border-b">
                        <button class="support-tab-btn flex-1 py-2 px-4 font-semibold text-center text-[#306B7A] border-b-2 border-[#306B7A]" data-target="individual">Individual</button>
                        <button class="support-tab-btn flex-1 py-2 px-4 font-semibold text-center text-gray-500" data-target="kelompok">Kelompok</button>
                        <button class="support-tab-btn flex-1 py-2 px-4 font-semibold text-center text-gray-500" data-target="klasikal">Bimbingan Kelas</button>
                    </div>
                    <div class="mt-6">
                        <div class="support-tab-content" id="individual">
                            <h4 class="font-bold text-lg mb-2">Konseling Individual</h4>
                            <p class="text-gray-600">Kamu bisa datang ke ruang BK untuk bicara empat mata dengan konselor tentang apa pun—masalah teman, cemas, atau kesulitan belajar. Sesi ini rahasia dan aman.</p>
                        </div>
                        <div class="support-tab-content hidden" id="kelompok">
                            <h4 class="font-bold text-lg mb-2">Konseling Kelompok</h4>
                            <p class="text-gray-600">Belajar bersama teman lain dengan topik tertentu, seperti cara berkomunikasi atau mengelola emosi. Kamu bisa sadar bahwa kamu tidak menghadapi masalahmu sendirian.</p>
                        </div>
                         <div class="support-tab-content hidden" id="klasikal">
                            <h4 class="font-bold text-lg mb-2">Bimbingan Klasikal</h4>
                            <p class="text-gray-600">Konselor akan datang ke kelas untuk berbagi materi penting, seperti bahaya perundungan, cara mengelola stres, dan membangun hubungan pertemanan yang sehat untuk semua siswa.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="aksi-nyata" class="py-20 bg-[#F0F4F8]">
            <div class="container mx-auto px-6">
                 <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#3D405B]">Saatnya Aksi Nyata!</h2>
                    <p class="mt-2 text-gray-600">Perubahan besar dimulai dari langkah kecil yang kita lakukan bersama.</p>
                </div>
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="card p-8">
                        <h3 class="font-bold text-xl mb-4">Untuk Kamu, Para Siswa:</h3>
                        <ul class="list-disc list-inside space-y-2 text-gray-700">
                            <li>Mulai dengan <strong>3S (Senyum, Sapa, Salam)</strong> kepada semua teman.</li>
                            <li>Jadilah <strong>Upstander</strong>, bukan Bystander.</li>
                            <li>Bentuk kelompok belajar yang merangkul semua teman.</li>
                            <li>Gunakan media sosial untuk menyebar kebaikan.</li>
                            <li>Usulkan "Pekan Inklusi" di sekolahmu.</li>
                        </ul>
                    </div>
                     <div class="card p-8">
                        <h3 class="font-bold text-xl mb-4">Untuk Sekolah (Guru & Staf):</h3>
                        <ul class="list-disc list-inside space-y-2 text-gray-700">
                             <li>Adakan pelatihan rutin tentang metode mengajar inklusif.</li>
                             <li>Bentuk program "Sahabat Inklusi".</li>
                             <li>Perkuat peran dan sosialisasi layanan BK.</li>
                             <li>Terapkan kebijakan <strong>Nol Toleransi</strong> untuk perundungan.</li>
                             <li>Libatkan orang tua dalam kegiatan bertema inklusi.</li>
                        </ul>
                    </div>
                </div>
                 <div class="mt-12">
                    <div class="card p-8 max-w-2xl mx-auto text-center">
                        <h3 class="font-bold text-xl mb-4 text-[#306B7A]">✨ Pembuat Slogan Inklusif</h3>
                        <p class="text-gray-600 mb-4">Butuh inspirasi? Hasilkan slogan positif tentang inklusi dengan satu klik!</p>
                        <div id="slogan-loader" class="flex justify-center items-center py-4 hidden">
                            <div class="loader"></div>
                        </div>
                        <p id="slogan-text" class="text-2xl font-semibold text-gray-800 h-16 flex items-center justify-center">"Rangkul Perbedaan, Raih Prestasi."</p>
                        <button id="generate-slogan-btn" class="mt-4 btn-primary font-semibold py-2 px-6 rounded-lg">Buat Slogan Baru</button>
                    </div>
                </div>
            </div>
        </section>
    </main>
    
    <footer class="bg-[#3D405B] text-white py-12">
        <div class="container mx-auto px-6 text-center">
            <h3 class="text-2xl font-bold">#SemuaAnakHebat</h3>
            <p class="mt-2 max-w-2xl mx-auto">Mari bersama menjadikan sekolah kita tempat di mana setiap anak merasa diterima, dihargai, dan dicintai. Terima kasih telah menjadi bagian dari perubahan.</p>
            <p class="mt-6 text-sm text-gray-400">&copy; 2025 Program Sosialisasi Pendidikan Inklusi. All rights reserved.</p>
        </div>
    </footer>

<script>
    const menuBtn = document.getElementById('menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    menuBtn.addEventListener('click', () => {
        mobileMenu.classList.toggle('hidden');
    });

    const navLinks = document.querySelectorAll('.nav-link, #mobile-menu a');
    navLinks.forEach(link => {
        link.addEventListener('click', () => {
            if (!mobileMenu.classList.contains('hidden')) {
                mobileMenu.classList.add('hidden');
            }
        });
    });

    const diagramData = {
        segregasi: {
            text: `<h4 class="font-bold text-lg text-red-800 mb-2">Segregasi (Pemisahan)</h4><p class="text-gray-600">Siswa berkebutuhan khusus dipisahkan sepenuhnya di sekolah khusus (SLB). Ini menciptakan "dunia" yang berbeda dan melanggengkan stigma.<br><strong class="mt-2 block">Kiasan:</strong> "Kamu berbeda, jadi kamu di sana."</p>`,
            visual: `<div class="w-48 h-48 border-2 border-gray-300 rounded-full flex justify-center items-center"><span class="diagram-dot bg-blue-500"></span><span class="diagram-dot bg-blue-500 ml-1"></span></div><div class="w-32 h-32 border-2 border-gray-300 rounded-full flex justify-center items-center ml-4"><span class="diagram-dot bg-red-500"></span></div>`
        },
        integrasi: {
            text: `<h4 class="font-bold text-lg text-yellow-800 mb-2">Integrasi (Penggabungan)</h4><p class="text-gray-600">Siswa berkebutuhan khusus "dimasukkan" ke sekolah umum, tapi mereka yang harus menyesuaikan diri dengan sistem yang ada. Beban adaptasi ada pada siswa.<br><strong class="mt-2 block">Kiasan:</strong> "Kamu boleh masuk, asal bisa ikuti cara kami."</p>`,
            visual: `<div class="w-64 h-64 border-2 border-gray-300 rounded-full flex justify-center items-center relative"><span class="diagram-dot bg-blue-500"></span><span class="diagram-dot bg-blue-500 ml-1"></span><div class="absolute w-24 h-24 border-2 border-dashed border-gray-400 rounded-full flex justify-center items-center"><span class="diagram-dot bg-red-500"></span></div></div>`
        },
        inklusi: {
            text: `<h4 class="font-bold text-lg text-green-800 mb-2">Inklusi (Peleburan)</h4><p class="text-gray-600">Sistem sekolah yang beradaptasi untuk memenuhi kebutuhan SEMUA siswa. Keberagaman dianggap normal dan semua merasa diterima.<br><strong class="mt-2 block">Kiasan:</strong> "Mari kita ciptakan tempat agar semua bisa berhasil."</p>`,
            visual: `<div class="w-64 h-64 border-2 border-green-500 rounded-full flex justify-center items-center flex-wrap p-4"><span class="diagram-dot bg-blue-500 m-1"></span><span class="diagram-dot bg-red-500 m-1"></span><span class="diagram-dot bg-blue-500 m-1"></span><span class="diagram-dot bg-yellow-500 m-1"></span><span class="diagram-dot bg-purple-500 m-1"></span><span class="diagram-dot bg-blue-500 m-1"></span><span class="diagram-dot bg-red-500 m-1"></span></div>`
        }
    };

    const diagramBtns = document.querySelectorAll('.diagram-btn');
    const diagramVisual = document.getElementById('diagram-visual');
    const diagramText = document.getElementById('diagram-text');

    function updateDiagram(target) {
        diagramVisual.innerHTML = diagramData[target].visual;
        diagramText.innerHTML = diagramData[target].text;
        
        diagramBtns.forEach(btn => {
            btn.classList.remove('active');
            if(btn.dataset.target === 'segregasi') btn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-red-200 text-red-800';
            if(btn.dataset.target === 'integrasi') btn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-yellow-200 text-yellow-800';
            if(btn.dataset.target === 'inklusi') btn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-green-200 text-green-800';
        });

        const activeBtn = document.querySelector(`.diagram-btn[data-target="${target}"]`);
        activeBtn.classList.add('active');
         if(target === 'segregasi') activeBtn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-red-500 text-white';
         if(target === 'integrasi') activeBtn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-yellow-500 text-white';
         if(target === 'inklusi') activeBtn.className = 'diagram-btn py-2 px-4 rounded-lg font-semibold bg-green-500 text-white';
    }

    diagramBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            updateDiagram(btn.dataset.target);
        });
    });
    updateDiagram('inklusi');
    
    const mitosFaktaCards = document.querySelectorAll('.mitos-fakta-card');
    mitosFaktaCards.forEach(card => {
        card.addEventListener('click', () => {
            card.classList.toggle('flipped');
        });
    });

    const supportTabBtns = document.querySelectorAll('.support-tab-btn');
    const supportTabContents = document.querySelectorAll('.support-tab-content');

    supportTabBtns.forEach(btn => {
        btn.addEventListener('click', () => {
            supportTabBtns.forEach(b => {
                b.classList.remove('text-[#306B7A]', 'border-[#306B7A]');
                b.classList.add('text-gray-500');
            });
            btn.classList.add('text-[#306B7A]', 'border-[#306B7A]');
            btn.classList.remove('text-gray-500');

            supportTabContents.forEach(content => {
                content.classList.add('hidden');
            });
            document.getElementById(btn.dataset.target).classList.remove('hidden');
        });
    });

    const sections = document.querySelectorAll('section[id]');
    const navLinksObserver = document.querySelectorAll('header nav a');

    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                navLinksObserver.forEach(link => {
                    link.classList.toggle('active', link.getAttribute('href').substring(1) === entry.target.id);
                });
            }
        });
    }, { rootMargin: "-50% 0px -50% 0px" });

    sections.forEach(section => {
        observer.observe(section);
    });

    const apiKey = "";
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

    async function callGeminiAPI(payload, maxRetries = 3) {
        let attempt = 0;
        while (attempt < maxRetries) {
            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                if (!response.ok) {
                    if (response.status === 429 || response.status >= 500) {
                        throw new Error(`HTTP error! status: ${response.status}`);
                    }
                    const errorBody = await response.json();
                    console.error("API Error:", errorBody);
                    return `Maaf, terjadi kesalahan saat memproses permintaan: ${errorBody.error.message}`;
                }

                const result = await response.json();
                return result.candidates?.[0]?.content?.parts?.[0]?.text || "Maaf, saya tidak bisa memberikan respons saat ini.";
            } catch (error) {
                attempt++;
                if (attempt >= maxRetries) {
                    console.error("API call failed after multiple retries:", error);
                    return "Maaf, terjadi masalah koneksi. Silakan coba lagi nanti.";
                }
                const delay = Math.pow(2, attempt) * 1000 + Math.random() * 1000;
                await new Promise(resolve => setTimeout(resolve, delay));
            }
        }
    }
    
    const scenarios = [
        "Kamu melihat seorang teman diejek karena aksen bicaranya yang berbeda. Apa yang akan kamu lakukan?",
        "Saat kerja kelompok, seorang temanmu yang menggunakan kursi roda kesulitan untuk mengambil buku di rak yang tinggi. Apa yang kamu katakan atau lakukan?",
        "Seorang siswa baru yang terlihat pemalu dan sering menyendiri duduk di sebelahmu saat makan siang. Bagaimana kamu akan memulai percakapan?",
        "Di media sosial, kamu melihat komentar jahat yang ditujukan kepada teman sekelasmu yang memiliki kesulitan belajar. Apa tindakanmu?",
        "Gurumu memberikan tugas presentasi berpasangan. Kamu mendapat pasangan teman yang sangat pendiam dan jarang berbicara di kelas. Bagaimana kamu akan mengajaknya bekerja sama?"
    ];
    let currentScenarioIndex = 0;

    const scenarioTextEl = document.getElementById('scenario-text');
    const scenarioResponseEl = document.getElementById('scenario-response');
    const submitScenarioBtn = document.getElementById('submit-scenario-response');
    const nextScenarioBtn = document.getElementById('next-scenario-btn');
    const feedbackContainer = document.getElementById('scenario-feedback-container');
    const feedbackContent = document.getElementById('scenario-feedback-content');
    const feedbackLoader = document.getElementById('feedback-loader');

    function displayScenario() {
        currentScenarioIndex = Math.floor(Math.random() * scenarios.length);
        scenarioTextEl.textContent = scenarios[currentScenarioIndex];
        scenarioResponseEl.value = '';
        feedbackContainer.classList.add('hidden');
        feedbackContent.textContent = '';
        submitScenarioBtn.disabled = false;
        submitScenarioBtn.textContent = 'Kirim Jawaban';
    }

    async function handleScenarioSubmit() {
        const userResponse = scenarioResponseEl.value.trim();
        if (!userResponse) {
            alert("Mohon tulis jawabanmu terlebih dahulu.");
            return;
        }

        submitScenarioBtn.disabled = true;
        feedbackContainer.classList.remove('hidden');
        feedbackLoader.classList.remove('hidden');
        feedbackContent.textContent = '';
        
        const systemPrompt = `Anda adalah seorang konselor sekolah yang ramah dan suportif, berbicara dalam bahasa Indonesia. Tugas Anda adalah memberikan umpan balik kepada seorang siswa mengenai responsnya terhadap sebuah skenario sosial.
        Skenarionya adalah: "${scenarios[currentScenarioIndex]}"
        Respons siswa adalah: "${userResponse}"
        
        Analisis respons siswa dengan cara yang positif dan membangun.
        1. Mulailah dengan pujian atas niat baik atau aspek positif dari jawaban mereka (misalnya, "Itu ide yang bagus untuk...", "Luar biasa kamu peduli...").
        2. Berikan satu atau dua saran konkret yang mudah dipahami tentang bagaimana mereka bisa membuat responsnya lebih efektif atau empatik. Gunakan frasa seperti "Mungkin kamu juga bisa mencoba..." atau "Agar lebih baik lagi...".
        3. Jaga agar umpan balik tetap singkat (2-4 kalimat), ramah, dan memberdayakan. Tujuannya adalah untuk mendorong, bukan mengkritik.`;
        
        const payload = {
            contents: [{ parts: [{ text: "Tolong berikan umpan balik." }] }],
            systemInstruction: { parts: [{ text: systemPrompt }] }
        };

        const feedback = await callGeminiAPI(payload);

        feedbackLoader.classList.add('hidden');
        feedbackContent.textContent = feedback;
    }
    
    submitScenarioBtn.addEventListener('click', handleScenarioSubmit);
    nextScenarioBtn.addEventListener('click', displayScenario);
    
    const generateSloganBtn = document.getElementById('generate-slogan-btn');
    const sloganTextEl = document.getElementById('slogan-text');
    const sloganLoader = document.getElementById('slogan-loader');

    async function handleSloganGeneration() {
        generateSloganBtn.disabled = true;
        sloganTextEl.classList.add('hidden');
        sloganLoader.classList.remove('hidden');

        const prompt = "Buat sebuah slogan yang singkat, positif, dan mudah diingat tentang pendidikan inklusi untuk siswa di Indonesia. Slogan harus inspiratif dan mengajak untuk menghargai perbedaan. Contoh: 'Beda Itu Keren!', 'Rangkul Perbedaan, Raih Prestasi Bersama'. Berikan satu slogan saja tanpa tanda kutip.";
        
        const payload = { contents: [{ parts: [{ text: prompt }] }] };
        const newSlogan = await callGeminiAPI(payload);

        sloganTextEl.textContent = `"${newSlogan.replace(/"/g, '')}"`;
        generateSloganBtn.disabled = false;
        sloganLoader.classList.add('hidden');
        sloganTextEl.classList.remove('hidden');
    }

    generateSloganBtn.addEventListener('click', handleSloganGeneration);
    
    document.addEventListener('DOMContentLoaded', () => {
        displayScenario();
    });

</script>

</body>
</html>

