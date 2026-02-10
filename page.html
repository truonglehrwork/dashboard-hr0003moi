<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HR0003 - Enterprise Learning System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #F8FAFC; }
        .nav-item.active { background-color: #EFF6FF; color: #2563EB; border-right: 3px solid #2563EB; }
        .nav-item { color: #64748B; border-right: 3px solid transparent; }
        .fade-in { animation: fadeIn 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Custom Scrollbar */
        .custom-scroll::-webkit-scrollbar { width: 6px; }
        .custom-scroll::-webkit-scrollbar-track { background: transparent; }
        .custom-scroll::-webkit-scrollbar-thumb { background: #CBD5E1; border-radius: 10px; }
        .custom-scroll::-webkit-scrollbar-thumb:hover { background: #94A3B8; }

        /* Modal Transition */
        .modal { transition: opacity 0.25s ease; }
        body.modal-active { overflow: hidden; }
    </style>
</head>
<body class="text-slate-800 h-screen flex overflow-hidden bg-slate-50">

    <aside class="w-72 bg-white border-r border-slate-200 flex flex-col z-30 shadow-xl transition-all">
        <div class="h-20 flex items-center px-8 border-b border-slate-100">
            <div class="w-10 h-10 bg-blue-600 rounded-xl flex items-center justify-center text-white text-xl shadow-lg shadow-blue-200 mr-3">
                <i class="fa-brands fa-hubspot"></i>
            </div>
            <div>
                <h1 class="font-bold text-xl text-slate-900 tracking-tight">HR0003</h1>
                <p class="text-[10px] uppercase font-bold text-slate-400 tracking-wider">Enterprise Edition</p>
            </div>
        </div>

        <div class="flex-1 overflow-y-auto custom-scroll py-6 px-4 space-y-1">
            <p class="px-4 text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Core Modules</p>
            <a href="#" onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-item flex items-center px-4 py-3 rounded-xl transition-all duration-200 hover:bg-slate-50 group">
                <i class="fa-solid fa-chart-pie w-6 mr-3 text-lg group-hover:text-blue-600 transition"></i> <span class="font-medium">Dashboard</span>
            </a>
            <a href="#" onclick="switchTab('courses')" id="nav-courses" class="nav-item flex items-center px-4 py-3 rounded-xl transition-all duration-200 hover:bg-slate-50 group">
                <i class="fa-solid fa-graduation-cap w-6 mr-3 text-lg group-hover:text-blue-600 transition"></i> <span class="font-medium">LMS & Khoá học</span>
            </a>
            <a href="#" onclick="switchTab('employees')" id="nav-employees" class="nav-item flex items-center px-4 py-3 rounded-xl transition-all duration-200 hover:bg-slate-50 group">
                <i class="fa-solid fa-users-viewfinder w-6 mr-3 text-lg group-hover:text-blue-600 transition"></i> <span class="font-medium">Hồ sơ nhân sự</span>
            </a>

            <p class="px-4 text-xs font-bold text-slate-400 uppercase tracking-wider mb-2 mt-8">System</p>
            <a href="#" onclick="switchTab('settings')" id="nav-settings" class="nav-item flex items-center px-4 py-3 rounded-xl transition-all duration-200 hover:bg-slate-50 group">
                <i class="fa-solid fa-sliders w-6 mr-3 text-lg group-hover:text-blue-600 transition"></i> <span class="font-medium">Cấu hình</span>
            </a>
            <a href="#" onclick="logout()" class="nav-item flex items-center px-4 py-3 rounded-xl transition-all duration-200 hover:bg-red-50 hover:text-red-600 group text-slate-500">
                <i class="fa-solid fa-arrow-right-from-bracket w-6 mr-3 text-lg"></i> <span class="font-medium">Đăng xuất</span>
            </a>
        </div>

        <div class="p-4 border-t border-slate-100 bg-slate-50/50">
            <div class="flex items-center cursor-pointer hover:bg-white p-2 rounded-lg transition shadow-sm border border-transparent hover:border-slate-200">
                <img src="https://ui-avatars.com/api/?name=Truong+Le&background=0D8ABC&color=fff" class="w-10 h-10 rounded-full border-2 border-white shadow-sm">
                <div class="ml-3">
                    <p class="text-sm font-bold text-slate-800">Trường Lê</p>
                    <p class="text-xs text-blue-600 font-semibold bg-blue-50 px-2 py-0.5 rounded-full inline-block">Admin</p>
                </div>
            </div>
        </div>
    </aside>

    <main class="flex-1 flex flex-col h-full overflow-hidden relative">
        <header class="h-20 bg-white/80 backdrop-blur-md border-b border-slate-200 flex justify-between items-center px-8 z-20 sticky top-0">
            <div>
                <h2 id="page-title" class="text-2xl font-bold text-slate-800">Tổng quan hệ thống</h2>
                <p class="text-sm text-slate-500" id="current-date"></p>
            </div>
            <div class="flex items-center space-x-4">
                <div class="relative">
                    <input type="text" placeholder="Tìm kiếm nhanh..." class="pl-10 pr-4 py-2 bg-slate-100 border-none rounded-full text-sm focus:ring-2 focus:ring-blue-500 focus:bg-white transition w-64">
                    <i class="fa-solid fa-magnifying-glass absolute left-4 top-2.5 text-slate-400"></i>
                </div>
                <button class="w-10 h-10 rounded-full bg-slate-100 hover:bg-blue-50 hover:text-blue-600 transition flex items-center justify-center relative">
                    <i class="fa-regular fa-bell text-lg"></i>
                    <span class="absolute top-2 right-2.5 w-2 h-2 bg-red-500 rounded-full border-2 border-white"></span>
                </button>
                <button onclick="openAddCourseModal()" class="bg-blue-600 hover:bg-blue-700 text-white px-5 py-2.5 rounded-full text-sm font-semibold shadow-lg shadow-blue-200 transition transform hover:-translate-y-0.5 flex items-center">
                    <i class="fa-solid fa-plus mr-2"></i> Tạo mới
                </button>
            </div>
        </header>

        <div class="flex-1 overflow-y-auto custom-scroll p-8" id="main-content">
            
            <div id="view-dashboard" class="fade-in">
                <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition group">
                        <div class="flex justify-between items-center mb-4">
                            <div class="w-12 h-12 rounded-xl bg-blue-50 flex items-center justify-center text-blue-600 text-xl group-hover:scale-110 transition">
                                <i class="fa-solid fa-graduation-cap"></i>
                            </div>
                            <span class="text-xs font-bold px-2 py-1 bg-green-100 text-green-700 rounded-lg">+12%</span>
                        </div>
                        <h3 class="text-3xl font-bold text-slate-800">2,450</h3>
                        <p class="text-sm text-slate-500 font-medium mt-1">Giờ đào tạo tích luỹ</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition group">
                        <div class="flex justify-between items-center mb-4">
                            <div class="w-12 h-12 rounded-xl bg-purple-50 flex items-center justify-center text-purple-600 text-xl group-hover:scale-110 transition">
                                <i class="fa-solid fa-users"></i>
                            </div>
                            <span class="text-xs font-bold px-2 py-1 bg-green-100 text-green-700 rounded-lg">+5</span>
                        </div>
                        <h3 class="text-3xl font-bold text-slate-800">98.2%</h3>
                        <p class="text-sm text-slate-500 font-medium mt-1">Tỷ lệ tham gia</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition group">
                        <div class="flex justify-between items-center mb-4">
                            <div class="w-12 h-12 rounded-xl bg-orange-50 flex items-center justify-center text-orange-600 text-xl group-hover:scale-110 transition">
                                <i class="fa-solid fa-star"></i>
                            </div>
                            <span class="text-xs font-bold px-2 py-1 bg-slate-100 text-slate-600 rounded-lg">Avg</span>
                        </div>
                        <h3 class="text-3xl font-bold text-slate-800">4.8/5</h3>
                        <p class="text-sm text-slate-500 font-medium mt-1">Đánh giá chất lượng</p>
                    </div>

                    <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition group">
                        <div class="flex justify-between items-center mb-4">
                            <div class="w-12 h-12 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 text-xl group-hover:scale-110 transition">
                                <i class="fa-solid fa-wallet"></i>
                            </div>
                            <span class="text-xs font-bold px-2 py-1 bg-yellow-100 text-yellow-700 rounded-lg">Warning</span>
                        </div>
                        <h3 class="text-3xl font-bold text-slate-800">75%</h3>
                        <p class="text-sm text-slate-500 font-medium mt-1">Ngân sách đã dùng</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <div class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm lg:col-span-2">
                        <div class="flex justify-between items-center mb-6">
                            <h3 class="font-bold text-lg text-slate-800">Biểu đồ năng lực (Skill Gap Analysis)</h3>
                            <select class="bg-slate-50 border-none text-sm rounded-lg px-3 py-1 text-slate-600 font-medium focus:ring-0 cursor-pointer">
                                <option>Toàn công ty</option>
                                <option>Phòng Kinh doanh</option>
                                <option>Phòng Kỹ thuật</option>
                            </select>
                        </div>
                        <div class="h-80 w-full">
                            <canvas id="skillChart"></canvas>
                        </div>
                    </div>

                    <div class="bg-gradient-to-br from-indigo-600 to-blue-700 rounded-2xl p-6 text-white shadow-lg shadow-blue-200 relative overflow-hidden">
                        <div class="absolute top-0 right-0 -mr-16 -mt-16 w-64 h-64 rounded-full bg-white opacity-10 blur-2xl"></div>
                        <div class="relative z-10">
                            <h3 class="font-bold text-lg mb-1">Khoá học nổi bật</h3>
                            <p class="text-blue-100 text-sm mb-6">Được đăng ký nhiều nhất tháng này</p>
                            
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 mb-4 border border-white/10 flex items-center">
                                <img src="https://ui-avatars.com/api/?name=AI&background=random" class="w-10 h-10 rounded-lg mr-3">
                                <div>
                                    <p class="font-bold text-sm">AI for HR Professionals</p>
                                    <p class="text-xs text-blue-200">120 người đang học</p>
                                </div>
                            </div>
                            <div class="bg-white/10 backdrop-blur-sm rounded-xl p-4 border border-white/10 flex items-center">
                                <img src="https://ui-avatars.com/api/?name=L&background=random" class="w-10 h-10 rounded-lg mr-3">
                                <div>
                                    <p class="font-bold text-sm">Leadership 101</p>
                                    <p class="text-xs text-blue-200">85 người đang học</p>
                                </div>
                            </div>

                            <button onclick="switchTab('courses')" class="w-full mt-6 bg-white text-blue-700 font-bold py-3 rounded-xl hover:bg-blue-50 transition shadow-lg">Xem tất cả khoá học</button>
                        </div>
                    </div>
                </div>
            </div>

            <div id="view-courses" class="hidden fade-in">
                <div class="flex justify-between items-center mb-6">
                    <div class="flex space-x-2">
                        <button class="px-4 py-2 bg-white border border-slate-200 rounded-lg text-sm font-medium hover:border-blue-500 hover:text-blue-600 transition active">Tất cả</button>
                        <button class="px-4 py-2 bg-white border border-slate-200 rounded-lg text-sm font-medium hover:border-blue-500 hover:text-blue-600 transition">Bắt buộc</button>
                        <button class="px-4 py-2 bg-white border border-slate-200 rounded-lg text-sm font-medium hover:border-blue-500 hover:text-blue-600 transition">Kỹ năng mềm</button>
                    </div>
                    <div class="text-sm text-slate-500">Hiển thị <span class="font-bold text-slate-800" id="course-count">0</span> khoá học</div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="course-grid">
                    </div>
            </div>

            <div id="view-employees" class="hidden fade-in">
                 <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                    <div class="p-5 border-b border-slate-100 flex justify-between items-center bg-slate-50/50">
                        <h3 class="font-bold text-slate-700">Danh sách nhân sự</h3>
                        <div class="flex space-x-2">
                             <button class="px-3 py-2 bg-white border border-slate-300 rounded-lg text-sm text-slate-600 hover:bg-slate-50 shadow-sm"><i class="fa-solid fa-file-export mr-2"></i>Export CSV</button>
                        </div>
                    </div>
                    <table class="w-full text-left border-collapse">
                        <thead class="bg-slate-50 text-slate-500 text-xs uppercase font-bold tracking-wider">
                            <tr>
                                <th class="px-6 py-4">Nhân viên</th>
                                <th class="px-6 py-4">Vị trí & Phòng ban</th>
                                <th class="px-6 py-4">Trạng thái</th>
                                <th class="px-6 py-4">Tiến độ đào tạo</th>
                                <th class="px-6 py-4 text-center">Thao tác</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-100 text-sm" id="employee-list">
                            </tbody>
                    </table>
                </div>
            </div>

             <div id="view-settings" class="hidden fade-in">
                <div class="max-w-4xl mx-auto space-y-6">
                    <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                        <h3 class="text-xl font-bold text-slate-800 mb-6 border-b pb-4">Cấu hình chung</h3>
                        
                        <div class="space-y-6">
                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="font-semibold text-slate-800">Tên hệ thống</p>
                                    <p class="text-sm text-slate-500">Tên hiển thị trên thanh tiêu đề</p>
                                </div>
                                <input type="text" value="HR0003 System" class="bg-slate-50 border border-slate-300 rounded-lg px-4 py-2 w-64 text-sm focus:ring-2 focus:ring-blue-500 outline-none">
                            </div>

                            <div class="flex items-center justify-between">
                                <div>
                                    <p class="font-semibold text-slate-800">Chế độ bảo trì</p>
                                    <p class="text-sm text-slate-500">Tạm ngưng truy cập để nâng cấp</p>
                                </div>
                                <label class="relative inline-flex items-center cursor-pointer">
                                    <input type="checkbox" value="" class="sr-only peer">
                                    <div class="w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-blue-600"></div>
                                </label>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                        <h3 class="text-xl font-bold text-slate-800 mb-6 border-b pb-4">Thông báo & Email</h3>
                         <div class="space-y-4">
                            <div class="flex items-center">
                                <input type="checkbox" checked class="w-4 h-4 text-blue-600 rounded border-gray-300 focus:ring-blue-500">
                                <span class="ml-3 text-sm font-medium text-slate-700">Gửi email nhắc nhở khoá học tự động</span>
                            </div>
                            <div class="flex items-center">
                                <input type="checkbox" class="w-4 h-4 text-blue-600 rounded border-gray-300 focus:ring-blue-500">
                                <span class="ml-3 text-sm font-medium text-slate-700">Thông báo khi có nhân viên hoàn thành khoá học</span>
                            </div>
                        </div>
                         <div class="mt-6 flex justify-end">
                            <button onclick="Swal.fire('Thành công', 'Đã lưu cấu hình hệ thống!', 'success')" class="bg-blue-600 text-white px-6 py-2 rounded-lg font-medium hover:bg-blue-700 transition">Lưu thay đổi</button>
                        </div>
                    </div>
                </div>
            </div>

        </div>
    </main>

    <div id="add-course-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden flex items-center justify-center fade-in">
        <div class="bg-white w-full max-w-lg rounded-2xl shadow-2xl p-8 transform transition-all scale-100">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold text-slate-800">Thêm khoá học mới</h3>
                <button onclick="closeAddCourseModal()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-times text-xl"></i></button>
            </div>
            <form id="addCourseForm" onsubmit="handleCourseSubmit(event)" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-slate-700 mb-1">Tên khoá học</label>
                    <input type="text" id="courseName" required class="w-full border border-slate-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="Ví dụ: Kỹ năng đàm phán...">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-1">Phân loại</label>
                        <select id="courseType" class="w-full border border-slate-300 rounded-lg px-4 py-2 outline-none bg-white">
                            <option>Chuyên môn</option>
                            <option>Kỹ năng mềm</option>
                            <option>Bắt buộc</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-1">Thời lượng</label>
                        <input type="text" id="courseDuration" placeholder="VD: 4h" class="w-full border border-slate-300 rounded-lg px-4 py-2 outline-none">
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-medium text-slate-700 mb-1">Mô tả ngắn</label>
                    <textarea class="w-full border border-slate-300 rounded-lg px-4 py-2 outline-none h-24 resize-none"></textarea>
                </div>
                <div class="pt-4 flex justify-end space-x-3">
                    <button type="button" onclick="closeAddCourseModal()" class="px-5 py-2 text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-lg font-medium transition">Hủy</button>
                    <button type="submit" class="px-5 py-2 bg-blue-600 text-white rounded-lg font-bold hover:bg-blue-700 transition shadow-lg shadow-blue-200">Lưu khoá học</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // --- 1. DỮ LIỆU MẪU (DATABASE) ---
        let courses = [
            { id: 1, title: "Onboarding: Văn hoá & Con người", type: "Bắt buộc", duration: "4h", students: 150, img: "https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=500&q=80" },
            { id: 2, title: "Kỹ năng Giao tiếp Hiệu quả", type: "Kỹ năng mềm", duration: "8h", students: 89, img: "https://images.unsplash.com/photo-1551836022-d5d88e9218df?w=500&q=80" },
            { id: 3, title: "Phân tích Dữ liệu HR cơ bản", type: "Chuyên môn", duration: "12h", students: 45, img: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=500&q=80" },
            { id: 4, title: "Leadership Series: Quản lý GenZ", type: "Lãnh đạo", duration: "6h", students: 32, img: "https://images.unsplash.com/photo-1542744173-8e7e53415bb0?w=500&q=80" },
            { id: 5, title: "An toàn lao động & PCCC", type: "Bắt buộc", duration: "2h", students: 200, img: "https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=500&q=80" }
        ];

        const employees = [
            { id: 1, name: "Nguyễn Văn An", role: "Sales Executive", dept: "Kinh doanh", status: "Active", progress: 90, avatar: "https://ui-avatars.com/api/?name=NV+A&background=0D8ABC&color=fff" },
            { id: 2, name: "Trần Thị Bích", role: "Marketing Lead", dept: "Marketing", status: "Warning", progress: 45, avatar: "https://ui-avatars.com/api/?name=TT+B&background=F59E0B&color=fff" },
            { id: 3, name: "Lê Hoàng Cường", role: "HR Officer", dept: "Nhân sự", status: "Active", progress: 88, avatar: "https://ui-avatars.com/api/?name=LH+C&background=10B981&color=fff" },
            { id: 4, name: "Phạm Minh Duy", role: "Developer", dept: "Kỹ thuật", status: "Inactive", progress: 12, avatar: "https://ui-avatars.com/api/?name=PM+D&background=64748B&color=fff" },
            { id: 5, name: "Hoàng Thuỳ Linh", role: "Accountant", dept: "Tài chính", status: "Active", progress: 75, avatar: "https://ui-avatars.com/api/?name=HT+L&background=EC4899&color=fff" },
             { id: 6, name: "Vũ Đức Đam", role: "Senior Dev", dept: "Kỹ thuật", status: "Active", progress: 100, avatar: "https://ui-avatars.com/api/?name=VD+D&background=random" },
        ];

        // --- 2. HÀM ĐIỀU HƯỚNG & UI ---
        
        // Hiển thị ngày tháng
        const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
        document.getElementById('current-date').innerText = new Date().toLocaleDateString('vi-VN', options);

        function switchTab(tabName) {
            // Ẩn tất cả view
            ['dashboard', 'courses', 'employees', 'settings'].forEach(v => {
                document.getElementById(`view-${v}`).classList.add('hidden');
            });
            
            // Bỏ active nav
            document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));

            // Hiện view được chọn
            document.getElementById(`view-${tabName}`).classList.remove('hidden');
            document.getElementById(`nav-${tabName}`).classList.add('active');
            
            // Đổi tiêu đề header
            const titles = {
                'dashboard': 'Tổng quan hệ thống',
                'courses': 'Thư viện & Quản lý Khoá học',
                'employees': 'Hồ sơ năng lực nhân viên',
                'settings': 'Cấu hình hệ thống'
            };
            document.getElementById('page-title').innerText = titles[tabName];
        }

        // --- 3. RENDER DỮ LIỆU ---

        function renderCourses() {
            const grid = document.getElementById('course-grid');
            grid.innerHTML = '';
            document.getElementById('course-count').innerText = courses.length;

            courses.forEach(c => {
                grid.innerHTML += `
                <div class="bg-white rounded-2xl border border-slate-100 overflow-hidden hover:shadow-xl transition-all duration-300 group cursor-pointer flex flex-col h-full">
                    <div class="h-40 relative overflow-hidden">
                        <img src="${c.img}" class="w-full h-full object-cover transform group-hover:scale-110 transition duration-700">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
                        <span class="absolute top-3 right-3 bg-white/90 backdrop-blur text-xs font-bold px-3 py-1 rounded-full shadow-sm">${c.type}</span>
                    </div>
                    <div class="p-5 flex-1 flex flex-col">
                        <h4 class="font-bold text-slate-800 text-lg mb-2 line-clamp-2">${c.title}</h4>
                        <div class="mt-auto space-y-3">
                            <div class="flex items-center justify-between text-sm text-slate-500">
                                <span class="flex items-center"><i class="fa-regular fa-clock mr-2"></i> ${c.duration}</span>
                                <span class="flex items-center"><i class="fa-solid fa-user-group mr-2"></i> ${c.students}</span>
                            </div>
                            <button onclick="viewCourseDetail('${c.title}')" class="w-full py-2.5 rounded-xl bg-slate-50 text-slate-600 font-semibold hover:bg-blue-600 hover:text-white transition group-hover:shadow-md">Xem chi tiết</button>
                        </div>
                    </div>
                </div>`;
            });
            // Thẻ "Thêm nhanh" ở cuối
            grid.innerHTML += `
                 <div onclick="openAddCourseModal()" class="border-2 border-dashed border-slate-300 rounded-2xl flex flex-col items-center justify-center p-6 cursor-pointer hover:border-blue-500 hover:bg-blue-50 transition group h-full min-h-[300px]">
                    <div class="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center text-slate-400 group-hover:bg-blue-200 group-hover:text-blue-600 transition mb-4">
                        <i class="fa-solid fa-plus text-2xl"></i>
                    </div>
                    <p class="font-bold text-slate-600 group-hover:text-blue-700">Tạo khoá học mới</p>
                </div>
            `;
        }

        function renderEmployees() {
            const tbody = document.getElementById('employee-list');
            tbody.innerHTML = '';
            employees.forEach(e => {
                let statusColor = e.status === 'Active' ? 'bg-green-100 text-green-700' : (e.status === 'Warning' ? 'bg-yellow-100 text-yellow-700' : 'bg-slate-100 text-slate-600');
                
                tbody.innerHTML += `
                <tr class="hover:bg-slate-50 transition border-b border-slate-50 last:border-none">
                    <td class="px-6 py-4">
                        <div class="flex items-center">
                            <img src="${e.avatar}" class="w-10 h-10 rounded-full mr-4 border border-slate-200">
                            <div>
                                <p class="font-bold text-slate-800">${e.name}</p>
                                <p class="text-xs text-slate-500">ID: HR00${e.id}</p>
                            </div>
                        </div>
                    </td>
                    <td class="px-6 py-4">
                        <p class="font-medium text-slate-700 text-sm">${e.role}</p>
                        <p class="text-xs text-slate-500">${e.dept}</p>
                    </td>
                    <td class="px-6 py-4">
                        <span class="px-3 py-1 rounded-full text-xs font-bold ${statusColor}">${e.status}</span>
                    </td>
                    <td class="px-6 py-4 w-1/4">
                        <div class="flex items-center justify-between mb-1">
                            <span class="text-xs font-bold text-slate-600">${e.progress}%</span>
                        </div>
                        <div class="w-full bg-slate-200 rounded-full h-2">
                            <div class="bg-blue-600 h-2 rounded-full transition-all duration-1000" style="width: ${e.progress}%"></div>
                        </div>
                    </td>
                    <td class="px-6 py-4 text-center">
                        <button onclick="showEmployeeProfile('${e.name}')" class="text-slate-400 hover:text-blue-600 p-2 rounded-full hover:bg-blue-50 transition" title="Xem hồ sơ">
                            <i class="fa-solid fa-address-card text-lg"></i>
                        </button>
                    </td>
                </tr>`;
            });
        }

        // --- 4. TƯƠNG TÁC NGƯỜI DÙNG (INTERACTIONS) ---

        function handleCourseSubmit(e) {
            e.preventDefault();
            // Lấy dữ liệu từ form
            const name = document.getElementById('courseName').value;
            const type = document.getElementById('courseType').value;
            const duration = document.getElementById('courseDuration').value;

            // Thêm vào mảng
            courses.unshift({
                id: Date.now(),
                title: name,
                type: type,
                duration: duration || 'TBD',
                students: 0,
                img: `https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?w=500&q=80` // Ảnh ngẫu nhiên
            });

            // Refresh giao diện
            renderCourses();
            closeAddCourseModal();
            
            // SweetAlert Thông báo đẹp
            Swal.fire({
                icon: 'success',
                title: 'Thành công!',
                text: `Đã thêm khoá học "${name}" vào hệ thống.`,
                confirmButtonColor: '#2563EB'
            });

            // Reset form
            document.getElementById('addCourseForm').reset();
        }

        function openAddCourseModal() {
            document.getElementById('add-course-modal').classList.remove('hidden');
        }
        function closeAddCourseModal() {
            document.getElementById('add-course-modal').classList.add('hidden');
        }

        function showEmployeeProfile(name) {
            Swal.fire({
                title: `<span class="text-xl font-bold">${name}</span>`,
                html: `
                    <div class="text-left mt-4">
                        <div class="flex space-x-4 border-b pb-2 mb-4">
                            <button class="text-blue-600 font-bold border-b-2 border-blue-600 pb-1">Tổng quan</button>
                            <button class="text-slate-400 hover:text-slate-600 font-medium">Lịch sử đào tạo</button>
                            <button class="text-slate-400 hover:text-slate-600 font-medium">Chứng chỉ</button>
                        </div>
                        <div class="space-y-3 text-sm">
                            <div class="flex justify-between"><span class="text-slate-500">Ngày gia nhập:</span> <span class="font-medium">12/01/2024</span></div>
                            <div class="flex justify-between"><span class="text-slate-500">Quản lý trực tiếp:</span> <span class="font-medium">Trần Văn Quản Lý</span></div>
                            <div class="flex justify-between"><span class="text-slate-500">Email:</span> <span class="font-medium text-blue-600 cursor-pointer">email.congty@hr0003.vn</span></div>
                            <div class="mt-4 p-3 bg-slate-50 rounded-lg">
                                <p class="font-bold text-slate-700 mb-2">Đánh giá kỹ năng:</p>
                                <div class="flex flex-wrap gap-2">
                                    <span class="px-2 py-1 bg-blue-100 text-blue-700 text-xs rounded">Communication</span>
                                    <span class="px-2 py-1 bg-green-100 text-green-700 text-xs rounded">Leadership</span>
                                    <span class="px-2 py-1 bg-purple-100 text-purple-700 text-xs rounded">English C1</span>
                                </div>
                            </div>
                        </div>
                    </div>
                `,
                showCloseButton: true,
                showConfirmButton: false,
                width: '600px',
                customClass: {
                    popup: 'rounded-2xl'
                }
            });
        }

        function logout() {
            Swal.fire({
                title: 'Đăng xuất?',
                text: "Bạn có chắc chắn muốn thoát khỏi hệ thống?",
                icon: 'warning',
                showCancelButton: true,
                confirmButtonColor: '#d33',
                cancelButtonColor: '#3085d6',
                confirmButtonText: 'Đăng xuất',
                cancelButtonText: 'Ở lại'
            }).then((result) => {
                if (result.isConfirmed) {
                    Swal.fire('Đã đăng xuất', 'Hẹn gặp lại bạn!', 'success');
                }
            });
        }

        function viewCourseDetail(title) {
            Swal.fire({
                title: title,
                text: 'Chức năng xem chi tiết bài học đang được phát triển trong giai đoạn 2.',
                icon: 'info',
                confirmButtonColor: '#2563EB'
            });
        }

        // --- 5. BIỂU ĐỒ CHART.JS (ADVANCED) ---
        const ctx = document.getElementById('skillChart').getContext('2d');
        new Chart(ctx, {
            type: 'radar',
            data: {
                labels: ['Lãnh đạo', 'Giao tiếp', 'Kỹ thuật', 'Ngoại ngữ', 'Giải quyết vấn đề', 'Sáng tạo'],
                datasets: [{
                    label: 'Năng lực Hiện tại',
                    data: [65, 59, 90, 81, 56, 55],
                    fill: true,
                    backgroundColor: 'rgba(59, 130, 246, 0.2)',
                    borderColor: 'rgb(59, 130, 246)',
                    pointBackgroundColor: 'rgb(59, 130, 246)',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: 'rgb(59, 130, 246)'
                }, {
                    label: 'Mục tiêu Q2',
                    data: [80, 75, 95, 85, 80, 70],
                    fill: true,
                    backgroundColor: 'rgba(245, 158, 11, 0.2)',
                    borderColor: 'rgb(245, 158, 11)',
                    pointBackgroundColor: 'rgb(245, 158, 11)',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: 'rgb(245, 158, 11)'
                }]
            },
            options: {
                elements: { line: { borderWidth: 3 } },
                scales: {
                    r: {
                        angleLines: { display: true },
                        suggestedMin: 0,
                        suggestedMax: 100,
                        grid: { color: '#E2E8F0' },
                        pointLabels: {
                            font: { size: 12, family: "'Inter', sans-serif", weight: 'bold' },
                            color: '#64748B'
                        }
                    }
                },
                plugins: {
                    legend: { position: 'bottom', labels: { font: { family: "'Inter', sans-serif" } } }
                }
            }
        });

        // --- 6. INIT ---
        renderCourses();
        renderEmployees();
        // Mặc định vào Dashboard
        switchTab('dashboard');

    </script>
</body>
</html>
