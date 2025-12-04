<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>incrit | Sustainable Digital Infrastructure</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .hero-bg {
            /* Background adjustment: Darker overlay for better contrast on green text */
            background-image: linear-gradient(rgba(6, 78, 59, 0.2), rgba(15, 23, 42, 0.9)), url('https://images.unsplash.com/photo-1473341304170-971dccb5ac1e?q=80&w=2070&auto=format&fit=crop');
            background-size: cover;
            background-position: center;
        }
        /* Adding a subtle green glow effect for the main headline */
        .glow-text {
            text-shadow: 0 0 20px rgba(16, 185, 129, 0.5);
        }
        .tech-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .tech-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(16, 185, 129, 0.2);
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Navigation Bar -->
    <nav class="fixed w-full z-50 bg-white/95 backdrop-blur-md shadow-sm transition-all duration-300 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex-shrink-0 flex items-center">
                    <a href="#" class="text-3xl font-extrabold tracking-tighter text-slate-900">
                        incrit<span class="text-emerald-500">.</span>
                    </a>
                </div>
                <!-- Desktop Navigation Links -->
                <div class="hidden md:flex space-x-8 items-center">
                    <a href="#solutions" class="text-gray-600 hover:text-emerald-600 font-medium transition">Solutions</a>
                    <a href="#technology" class="text-gray-600 hover:text-emerald-600 font-medium transition">Technology</a>
                    <a href="#sustainability" class="text-gray-600 hover:text-emerald-600 font-medium transition">Sustainability</a>
                    <!-- CTA Button -->
                    <a href="#contact" class="px-6 py-2.5 rounded-full bg-slate-900 text-white font-semibold hover:bg-emerald-600 transition shadow-lg ring-2 ring-transparent hover:ring-emerald-200">Contact Us</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-bg h-screen flex items-center justify-center text-center px-4 relative">
        <!-- Overlay to ensure text readability -->
        <div class="absolute inset-0 bg-gradient-to-b from-transparent to-slate-900/90 pointer-events-none"></div>
        
        <div class="max-w-5xl mx-auto relative z-10">
            <!-- Subheading Tag -->
            <div class="inline-block px-4 py-1 mb-6 border border-emerald-400/30 rounded-full bg-emerald-900/30 backdrop-blur-sm">
                <span class="text-emerald-300 text-sm font-semibold tracking-wide uppercase">Powering the Green Transition</span>
            </div>
            <!-- Main Headline -->
            <h1 class="text-5xl md:text-7xl font-bold text-white mb-6 leading-tight tracking-tight">
                Decarbonizing the <br/>
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 via-green-400 to-teal-500 glow-text">Energy Ecosystem</span>
            </h1>
            <!-- Description -->
            <p class="text-xl md:text-2xl text-gray-300 mb-10 font-light max-w-2xl mx-auto">
                incrit 将可持续发展与边缘智能相结合，打造适应未来的低碳、弹性数字电网。
            </p>
            <!-- Call to Actions -->
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#solutions" class="px-8 py-4 bg-emerald-600 text-white font-bold rounded hover:bg-emerald-500 transition text-lg shadow-[0_0_20px_rgba(16,185,129,0.4)]">
                    Explore Solutions
                </a>
                <a href="#contact" class="px-8 py-4 border border-gray-400 text-white font-bold rounded hover:bg-white hover:text-emerald-700 hover:border-white transition text-lg">
                    See Our Impact
                </a>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <div class="bg-slate-900 py-16 border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8 text-center text-white">
            <div class="p-4">
                <div class="text-5xl font-bold text-emerald-400">40%</div>
                <div class="text-xs font-semibold uppercase tracking-widest mt-3 text-gray-400">Efficiency Increase</div>
            </div>
            <div class="p-4">
                <div class="text-5xl font-bold text-emerald-400">1.2M</div>
                <div class="text-xs font-semibold uppercase tracking-widest mt-3 text-gray-400">Smart Nodes</div>
            </div>
            <div class="p-4">
                <div class="text-5xl font-bold text-emerald-400">CO<sub class="text-3xl">2</sub></div>
                <div class="text-xs font-semibold uppercase tracking-widest mt-3 text-gray-400">Emission Reduced</div>
            </div>
            <div class="p-4">
                <div class="text-5xl font-bold text-emerald-400">24/7</div>
                <div class="text-xs font-semibold uppercase tracking-widest mt-3 text-gray-400">Grid Stability</div>
            </div>
        </div>
    </div>

    <!-- Solutions Section -->
    <section id="solutions" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-emerald-600 font-bold tracking-wide uppercase text-sm">Our Focus Areas</h2>
                <p class="mt-2 text-4xl leading-8 font-extrabold tracking-tight text-slate-900 sm:text-5xl">
                    Sustainable Grid Innovation
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Card 1: Smart Metering -->
                <div class="group relative bg-white rounded-2xl overflow-hidden hover:shadow-2xl hover:shadow-emerald-900/10 transition duration-300 border border-gray-100">
                    <div class="h-56 bg-gray-200 overflow-hidden relative">
                        <!-- Placeholder Image URL -->
                        <img src="https://images.unsplash.com/photo-1544724569-5f546fd6dd2d?q=80&w=800&auto=format&fit=crop" alt="Green Energy" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                    </div>
                    <div class="p-8">
                        <div class="w-12 h-12 bg-emerald-100 rounded-lg flex items-center justify-center mb-6">
                            <!-- Icon: Lightning bolt -->
                            <svg class="w-6 h-6 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-bold text-slate-900 mb-3 group-hover:text-emerald-600 transition">Smart Metering</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">下一代智能计量，支持双向能源流动，为光伏与储能并网提供数据支撑。</p>
                        <a href="#" class="inline-flex items-center text-emerald-600 font-bold hover:text-emerald-700">
                            Learn more 
                            <svg class="ml-2 w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
                        </a>
                    </div>
                </div>

                <!-- Card 2: Grid Edge Intelligence -->
                <div class="group relative bg-white rounded-2xl overflow-hidden hover:shadow-2xl hover:shadow-emerald-900/10 transition duration-300 border border-gray-100">
                    <div class="h-56 bg-gray-200 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1497435334941-8c8de8d48663?q=80&w=800&auto=format&fit=crop" alt="Grid Tech" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                    </div>
                    <div class="p-8">
                        <div class="w-12 h-12 bg-emerald-100 rounded-lg flex items-center justify-center mb-6">
                            <!-- Icon: Computer screen -->
                            <svg class="w-6 h-6 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-bold text-slate-900 mb-3 group-hover:text-emerald-600 transition">Grid Edge Intelligence</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">边缘计算模块，在源头实时处理数据，优化配电效率并降低延迟。</p>
                        <a href="#" class="inline-flex items-center text-emerald-600 font-bold hover:text-emerald-700">
                            Learn more 
                            <svg class="ml-2 w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
                        </a>
                    </div>
                </div>

                <!-- Card 3: Sustainability Analytics -->
                <div class="group relative bg-white rounded-2xl overflow-hidden hover:shadow-2xl hover:shadow-emerald-900/10 transition duration-300 border border-gray-100">
                    <div class="h-56 bg-gray-200 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=800&auto=format&fit=crop" alt="Dashboard" class="w-full h-full object-cover group-hover:scale-105 transition duration-700">
                    </div>
                    <div class="p-8">
                        <div class="w-12 h-12 bg-emerald-100 rounded-lg flex items-center justify-center mb-6">
                            <!-- Icon: Globe with charts -->
                            <svg class="w-6 h-6 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                        </div>
                        <h3 class="text-2xl font-bold text-slate-900 mb-3 group-hover:text-emerald-600 transition">Sustainability Analytics</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">通过 AI 分析碳足迹，帮助企业和电网运营商实现精准的 ESG 目标管理。</p>
                        <a href="#" class="inline-flex items-center text-emerald-600 font-bold hover:text-emerald-700">
                            Learn more 
                            <svg class="ml-2 w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- New Section: Technology Stack & Architecture -->
    <section id="technology" class="py-24 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-emerald-600 font-bold tracking-wide uppercase text-sm">incrit core platform</h2>
                <p class="mt-2 text-4xl leading-8 font-extrabold tracking-tight text-slate-900 sm:text-5xl">
                    Grid Architecture: The Core of incrit
                </p>
                <p class="mt-4 text-xl text-gray-500 max-w-3xl mx-auto">
                    Our platform is built on four core, resilient layers that ensure maximum efficiency, security, and real-time performance in decentralized energy environments.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Tech Card 1: Sensor & Data Ingestion -->
                <div class="tech-card p-8 bg-white border-b-4 border-emerald-500 rounded-xl shadow-lg">
                    <div class="w-10 h-10 mb-4 text-emerald-600">
                        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10m0 0h16m0 0V7m0 10l-4 4m0-4l-4 4m8-8l-4 4m0-4l-4 4M4 7l4-4m0 0l4 4m-4-4l-4 4m8 8h4m-4 0h-4"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3">IoT Sensor Fabric</h3>
                    <p class="text-gray-600 text-sm">High-density mesh network for real-time data streaming from distributed energy resources (DERs) and smart meters.</p>
                </div>

                <!-- Tech Card 2: Edge Processing -->
                <div class="tech-card p-8 bg-white border-b-4 border-slate-500 rounded-xl shadow-lg">
                    <div class="w-10 h-10 mb-4 text-slate-600">
                        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9.25 21H16.75L16.25 17H9.75ZM6 7H21M6 7V17M6 7L10.5 3M21 7V17M21 7L16.5 3M10 17H17M10 17L13.5 21M17 17L13.5 21M10 17V7M17 17V7"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 17H17M10 17L13.5 21M17 17L13.5 21M10 17V7M17 17V7"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 17H17M10 17L13.5 21M17 17L13.5 21M10 17V7M17 17V7M14 17V21M14 17V7M14 7V3"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 7V3M12 7V17M12 17L13.5 21M12 17L10.5 21M12 17L12 21"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3">Edge AI Optimization</h3>
                    <p class="text-gray-600 text-sm">On-device machine learning models for immediate load balancing, predictive maintenance, and fault isolation, dramatically cutting latency.</p>
                </div>

                <!-- Tech Card 3: Decentralized Ledger -->
                <div class="tech-card p-8 bg-white border-b-4 border-emerald-500 rounded-xl shadow-lg">
                    <div class="w-10 h-10 mb-4 text-emerald-600">
                        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c1.657 0 3 .895 3 2s-1.343 2-3 2h-1v1h-1V9h1c.367 0 .667-.282.667-.625 0-.343-.3-.625-.667-.625H9v-1h1c1.657 0 3-.895 3-2s-1.343-2-3-2z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3">DLT for Trading</h3>
                    <p class="text-gray-600 text-sm">Decentralized Ledger Technology for secure, transparent, and instantaneous peer-to-peer energy transactions on the local grid.</p>
                </div>

                <!-- Tech Card 4: Cloud Integration -->
                <div class="tech-card p-8 bg-white border-b-4 border-slate-500 rounded-xl shadow-lg">
                    <div class="w-10 h-10 mb-4 text-slate-600">
                        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"></path></svg>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3">Enterprise Cloud Hub</h3>
                    <p class="text-gray-600 text-sm">Secure and compliant cloud platform for long-term historical analysis, reporting, and integration with existing utility systems (ERP/SCADA).</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer Section (unchanged) -->
    <footer class="bg-slate-900 text-white py-16 border-t border-emerald-900">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-12">
            <div class="col-span-1 md:col-span-1">
                <span class="text-3xl font-extrabold tracking-tighter text-white">
                    incrit<span class="text-emerald-500">.</span>
                </span>
                <p class="text-gray-400 text-sm mt-4 leading-relaxed">
                    Pioneering the digitalization of grids for a sustainable, net-zero future.
                </p>
            </div>
            <div>
                <h4 class="text-white font-bold uppercase tracking-wider mb-4">Solutions</h4>
                <ul class="space-y-2 text-gray-400 text-sm">
                    <li><a href="#solutions" class="hover:text-emerald-400 transition">Smart Metering</a></li>
                    <li><a href="#solutions" class="hover:text-emerald-400 transition">Grid Automation</a></li>
                    <li><a href="#solutions" class="hover:text-emerald-400 transition">Field Operations</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold uppercase tracking-wider mb-4">Company</h4>
                <ul class="space-y-2 text-gray-400 text-sm">
                    <li><a href="#" class="hover:text-emerald-400 transition">About Us</a></li>
                    <li><a href="#sustainability" class="hover:text-emerald-400 transition">Sustainability</a></li>
                    <li><a href="#" class="hover:text-emerald-400 transition">Careers</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold uppercase tracking-wider mb-4">Stay Connected</h4>
                <div class="flex space-x-4">
                   <!-- Twitter Icon (Placeholder) -->
                   <a href="#" class="w-10 h-10 bg-slate-800 rounded-full flex items-center justify-center hover:bg-emerald-600 transition">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
                   </a>
                   <!-- Add other social icons here if needed -->
                </div>
            </div>
        </div>
        <div class="mt-12 border-t border-slate-800 pt-8 text-center text-gray-500 text-sm">
            &copy; 2024 incrit Technologies. All rights reserved.
        </div>
    </footer>

</body>
</html>
