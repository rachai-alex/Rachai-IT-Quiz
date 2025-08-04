<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rachai IT Quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Kanit', sans-serif;
            -webkit-user-select: none; /* Safari */
            -ms-user-select: none; /* IE 10+ and Edge */
            user-select: none; /* Standard syntax */
        }
        .quiz-container {
            background-color: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
        }
        .btn {
            transition: all 0.3s ease;
        }
        .btn-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(236, 72, 153, 0.2);
        }
        .btn-selected {
            background-color: #ec4899 !important; /* Pink-500 */
            color: white !important;
            border-color: #ec4899 !important;
        }
        /* Allow text selection on input fields */
        input[type="text"] {
            -webkit-user-select: auto;
            -ms-user-select: auto;
            user-select: auto;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-pink-200 via-pink-300 to-purple-300 min-h-screen flex items-center justify-center p-4">

    <div id="start-screen" class="w-full max-w-md mx-auto text-center p-8 rounded-2xl shadow-2xl quiz-container">
        <h1 class="text-4xl font-bold text-pink-600 mb-2">Rachai IT Quiz</h1>
        <p class="text-gray-600 mb-6">แบบทดสอบความรู้ด้านไอที 50 ข้อ (มีจับเวลา)</p>
        <div class="space-y-4">
            <input type="text" id="name-input" placeholder="กรอกชื่อ-สกุล" class="w-full px-4 py-3 border-2 border-pink-200 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-pink-500 outline-none">
            <input type="text" id="id-input" placeholder="กรอกเลขที่" class="w-full px-4 py-3 border-2 border-pink-200 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-pink-500 outline-none">
        </div>
        <button id="start-btn" class="mt-8 w-full bg-pink-500 text-white font-bold py-3 px-6 rounded-lg hover:bg-pink-600 focus:outline-none focus:ring-4 focus:ring-pink-300 transform hover:scale-105 transition-transform duration-300 text-lg">
            เริ่มทำแบบทดสอบ
        </button>
    </div>

    <div id="quiz-screen" class="hidden w-full max-w-3xl mx-auto p-6 sm:p-8 rounded-2xl shadow-2xl quiz-container">
        <!-- Header -->
        <div class="flex flex-wrap justify-between items-center border-b-2 border-pink-200 pb-4 mb-2">
            <h2 class="text-xl sm:text-2xl font-bold text-pink-600 w-full sm:w-auto mb-2 sm:mb-0">Rachai IT Quiz</h2>
            <div class="flex items-center space-x-3 sm:space-x-4">
                 <div class="flex items-center space-x-2 bg-red-100 px-3 py-1 rounded-full">
                    <svg class="w-5 h-5 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                    <span id="timer" class="text-red-500 font-bold text-lg w-6 text-center">20</span>
                </div>
                <span id="question-counter" class="text-gray-700 font-semibold text-sm sm:text-base">ข้อที่: 1/50</span>
                <span id="score-counter" class="text-pink-500 font-bold text-sm sm:text-base">คะแนน: 0</span>
                <span id="bonus-counter" class="text-amber-500 font-bold text-sm sm:text-base">Bonus: 0</span>
            </div>
        </div>
        
        <!-- User Info Display -->
        <div id="user-info-display" class="text-right text-sm text-gray-600 font-semibold mb-6"></div>

        <!-- Question -->
        <div class="mb-8">
            <p id="question-text" class="text-lg sm:text-xl text-gray-800 font-semibold leading-relaxed min-h-[100px]"></p>
        </div>

        <!-- Options -->
        <div id="options-container" class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-8">
            <!-- Options will be generated here by JS -->
        </div>

        <!-- Next Button -->
        <div class="text-center">
            <button id="next-btn" class="bg-pink-500 text-white font-bold py-3 px-12 rounded-lg hover:bg-pink-600 focus:outline-none focus:ring-4 focus:ring-pink-300 transform hover:scale-105 transition-transform duration-300 text-lg">
                ถัดไป
            </button>
        </div>
    </div>

    <div id="result-screen" class="hidden w-full max-w-md mx-auto text-center p-8 rounded-2xl shadow-2xl quiz-container">
        <h1 id="congrats-message" class="text-3xl font-bold text-pink-600 mb-4">� ยินดีด้วย! 🎉</h1>
        <p class="text-gray-600 mb-6">คุณทำแบบทดสอบเสร็จสิ้นแล้ว</p>
        
        <div class="bg-pink-50 p-6 rounded-lg text-left space-y-3 mb-6">
            <p class="text-gray-800"><span class="font-semibold">ชื่อ:</span> <span id="result-name"></span></p>
            <p class="text-gray-800"><span class="font-semibold">เลขที่:</span> <span id="result-id"></span></p>
            <p class="text-gray-800"><span class="font-semibold">คะแนนที่ได้:</span> <span id="result-score" class="text-pink-500 font-bold text-xl"></span></p>
            <p class="text-gray-800"><span class="font-semibold">Bonus:</span> <span id="result-bonus" class="text-amber-600 font-bold"></span></p>
        </div>
        
        <p id="final-message" class="text-lg font-semibold text-gray-700 mb-8"></p>

        <button id="restart-btn" class="w-full bg-pink-500 text-white font-bold py-3 px-6 rounded-lg hover:bg-pink-600 focus:outline-none focus:ring-4 focus:ring-pink-300 transform hover:scale-105 transition-transform duration-300 text-lg">
            เล่นอีกครั้ง
        </button>
    </div>

<script>
    // --- DOM Elements ---
    const startScreen = document.getElementById('start-screen');
    const quizScreen = document.getElementById('quiz-screen');
    const resultScreen = document.getElementById('result-screen');

    const nameInput = document.getElementById('name-input');
    const idInput = document.getElementById('id-input');
    const startBtn = document.getElementById('start-btn');

    const timerDisplay = document.getElementById('timer');
    const questionCounter = document.getElementById('question-counter');
    const scoreCounter = document.getElementById('score-counter');
    const bonusCounter = document.getElementById('bonus-counter');
    const questionText = document.getElementById('question-text');
    const optionsContainer = document.getElementById('options-container');
    const nextBtn = document.getElementById('next-btn');
    const userInfoDisplay = document.getElementById('user-info-display');

    const congratsMessage = document.getElementById('congrats-message');
    const resultName = document.getElementById('result-name');
    const resultId = document.getElementById('result-id');
    const resultScore = document.getElementById('result-score');
    const resultBonus = document.getElementById('result-bonus');
    const finalMessage = document.getElementById('final-message');
    const restartBtn = document.getElementById('restart-btn');

    // --- Quiz Data (same as before) ---
    const questions = [
        // กลุ่ม 1: ความรู้ทั่วไปและข่าวสารด้านไอที (10 ข้อ)
        { question: 'ข้อใดคือชื่อบริษัทแม่ของ Facebook, Instagram และ WhatsApp?', options: ['Alphabet', 'Meta', 'Microsoft', 'Apple'], answer: 'Meta' },
        { question: 'เทคโนโลยี "5G" หมายถึงอะไร?', options: ['เครือข่ายไร้สายรุ่นที่ 5', 'ความเร็ว 5 Gigabytes', 'โปรโตคอลความปลอดภัย', 'ชื่อของดาวเทียม'], answer: 'เครือข่ายไร้สายรุ่นที่ 5' },
        { question: 'สกุลเงินดิจิทัล (Cryptocurrency) ที่มีชื่อเสียงที่สุดคือข้อใด?', options: ['Ethereum', 'Dogecoin', 'Bitcoin', 'Solana'], answer: 'Bitcoin' },
        { question: 'AI ย่อมาจากคำว่าอะไร?', options: ['Automated Intelligence', 'Artificial Intelligence', 'Advanced Internet', 'Algorithmic Interface'], answer: 'Artificial Intelligence' },
        { question: '"Cloud Computing" คือบริการในลักษณะใด?', options: ['การเก็บข้อมูลบนท้องฟ้า', 'การใช้ทรัพยากรคอมพิวเตอร์ผ่านอินเทอร์เน็ต', 'การพยากรณ์อากาศด้วยคอมพิวเตอร์', 'เครือข่ายคอมพิวเตอร์ความเร็วสูง'], answer: 'การใช้ทรัพยากรคอมพิวเตอร์ผ่านอินเทอร์เน็ต' },
        { question: 'บริษัทใดเป็นผู้พัฒนาระบบปฏิบัติการ Android?', options: ['Apple', 'Microsoft', 'Samsung', 'Google'], answer: 'Google' },
        { question: '"IoT" เป็นตัวย่อของคำว่าอะไร?', options: ['Internet of Things', 'Internet of Technology', 'International Online Trade', 'Input on Time'], answer: 'Internet of Things' },
        { question: 'แพลตฟอร์มวิดีโอสั้นที่ได้รับความนิยมอย่างสูงในปัจจุบันคือข้อใด?', options: ['Vimeo', 'YouTube Shorts', 'TikTok', 'IGTV'], answer: 'TikTok' },
        { question: 'ใครคือผู้ก่อตั้งบริษัท Microsoft?', options: ['Steve Jobs', 'Jeff Bezos', 'Bill Gates', 'Mark Zuckerberg'], answer: 'Bill Gates' },
        { question: 'โดรน (Drone) คืออุปกรณ์ประเภทใด?', options: ['ยานพาหนะใต้น้ำไร้คนขับ', 'อากาศยานไร้คนขับ', 'หุ่นยนต์ดูดฝุ่น', 'รถยนต์ไร้คนขับ'], answer: 'อากาศยานไร้คนขับ' },

        // กลุ่ม 2: เทคโนโลยีเครือข่าย, OS, และโปรแกรมประยุกต์ (10 ข้อ)
        { question: 'LAN ย่อมาจากอะไร?', options: ['Local Area Network', 'Long Area Network', 'Logical Access Node', 'Land Access Number'], answer: 'Local Area Network' },
        { question: 'ข้อใดคือหน้าที่หลักของระบบปฏิบัติการ (Operating System)?', options: ['เล่นเกม', 'พิมพ์เอกสาร', 'จัดการทรัพยากรฮาร์ดแวร์และซอฟต์แวร์', 'เชื่อมต่ออินเทอร์เน็ต'], answer: 'จัดการทรัพยากรฮาร์ดแวร์และซอฟต์แวร์' },
        { question: 'เครือข่ายที่ครอบคลุมพื้นที่ขนาดใหญ่ เช่น ระหว่างเมืองหรือประเทศ คือเครือข่ายประเภทใด?', options: ['LAN', 'PAN', 'MAN', 'WAN'], answer: 'WAN' },
        { question: 'IP Address ทำหน้าที่อะไรในระบบเครือข่าย?', options: ['เป็นชื่อของคอมพิวเตอร์', 'เป็นรหัสผ่านเข้าเครื่อง', 'เป็นที่อยู่ของอุปกรณ์บนเครือข่าย', 'เป็นความเร็วของอินเทอร์เน็ต'], answer: 'เป็นที่อยู่ของอุปกรณ์บนเครือข่าย' },
        { question: 'การกระทำใดคือการ "Backup" ข้อมูล?', options: ['การลบข้อมูลที่ไม่ใช้', 'การจัดเรียงข้อมูล', 'การสำรองข้อมูล', 'การบีบอัดข้อมูล'], answer: 'การสำรองข้อมูล' },
        { question: 'ข้อใดไม่ใช่เว็บเบราว์เซอร์ (Web Browser)?', options: ['Google Chrome', 'Microsoft Word', 'Mozilla Firefox', 'Safari'], answer: 'Microsoft Word' },
        { question: 'Router มีหน้าที่หลักคืออะไร?', options: ['เชื่อมต่อคอมพิวเตอร์กับเมาส์', 'เพิ่มความเร็วคอมพิวเตอร์', 'เชื่อมต่อเครือข่ายและกำหนดเส้นทางข้อมูล', 'เก็บข้อมูลเว็บไซต์'], answer: 'เชื่อมต่อเครือข่ายและกำหนดเส้นทางข้อมูล' },
        { question: 'การสร้างโฟลเดอร์ใหม่ใน Windows ทำเพื่อวัตถุประสงค์ใดเป็นหลัก?', options: ['เพื่อเพิ่มพื้นที่ว่าง', 'เพื่อจัดเก็บไฟล์ให้เป็นหมวดหมู่', 'เพื่อเพิ่มความเร็วในการเปิดไฟล์', 'เพื่อเปลี่ยนไอคอนของไฟล์'], answer: 'เพื่อจัดเก็บไฟล์ให้เป็นหมวดหมู่' },
        { question: 'Firewall ในระบบเครือข่ายคอมพิวเตอร์ทำหน้าที่อะไร?', options: ['ป้องกันความร้อนของ CPU', 'ป้องกันไวรัส', 'ป้องกันการเข้าถึงที่ไม่ได้รับอนุญาต', 'เพิ่มความเร็วอินเทอร์เน็ต'], answer: 'ป้องกันการเข้าถึงที่ไม่ได้รับอนุญาต' },
        { question: 'นามสกุลไฟล์ (File Extension) เช่น .jpg, .png บอกถึงอะไร?', options: ['ขนาดของไฟล์', 'ชื่อผู้สร้างไฟล์', 'วันที่สร้างไฟล์', 'ประเภทของไฟล์'], answer: 'ประเภทของไฟล์' },

        // กลุ่ม 3: การใช้งาน Microsoft Office (10 ข้อ)
        { question: 'ใน Microsoft Word หากต้องการสร้างสารบัญอัตโนมัติ ต้องใช้เครื่องมือใด?', options: ['Header & Footer', 'Styles', 'Page Number', 'WordArt'], answer: 'Styles' },
        { question: 'สูตร =SUM(A1:A10) ใน Microsoft Excel ทำหน้าที่อะไร?', options: ['หาค่าเฉลี่ยของ A1 ถึง A10', 'นับจำนวนช่องใน A1 ถึง A10', 'หาผลรวมของ A1 ถึง A10', 'หาค่าที่มากที่สุดใน A1 ถึง A10'], answer: 'หาผลรวมของ A1 ถึง A10' },
        { question: 'การนำเสนอใน Microsoft PowerPoint จะแสดงผลเต็มจอเมื่อกดปุ่มใดบนคีย์บอร์ด?', options: ['F1', 'F5', 'F7', 'F12'], answer: 'F5' },
        { question: 'หากต้องการขึ้นหน้าใหม่ทันทีใน Microsoft Word ควรใช้คำสั่งใด?', options: ['Enter หลายๆ ครั้ง', 'Page Break', 'Section Break', 'Column Break'], answer: 'Page Break' },
        { question: 'ใน Microsoft Excel, การตรึงแนว (Freeze Panes) มีประโยชน์อย่างไร?', options: ['ทำให้เซลล์ไม่สามารถแก้ไขได้', 'ซ่อนแถวหรือคอลัมน์ที่ไม่ต้องการ', 'คงหัวตารางไว้ขณะเลื่อนดูข้อมูล', 'รวมหลายเซลล์เป็นเซลล์เดียว'], answer: 'คงหัวตารางไว้ขณะเลื่อนดูข้อมูล' },
        { question: 'Animation ใน Microsoft PowerPoint คืออะไร?', options: ['การเปลี่ยนสไลด์', 'การเคลื่อนไหวของวัตถุในสไลด์', 'เสียงประกอบสไลด์', 'พื้นหลังของสไลด์'], answer: 'การเคลื่อนไหวของวัตถุในสไลด์' },
        { question: 'นามสกุลไฟล์ของ Microsoft Word คือข้อใด?', options: ['.xlsx', '.pptx', '.docx', '.txt'], answer: '.docx' },
        { question: 'เครื่องมือ "Mail Merge" หรือ "จดหมายเวียน" ใน Word ใช้ทำอะไร?', options: ['ส่งอีเมลจำนวนมาก', 'สร้างเอกสารที่มีข้อมูลต่างกันจากแหล่งข้อมูลเดียว', 'แปลภาษาในเอกสาร', 'ตรวจสอบการสะกด'], answer: 'สร้างเอกสารที่มีข้อมูลต่างกันจากแหล่งข้อมูลเดียว' },
        { question: 'ใน Excel ถ้าต้องการอ้างอิงเซลล์ A1 แบบถาวร ไม่ให้เปลี่ยนเมื่อคัดลอกสูตร ต้องใช้สัญลักษณ์ใด?', options: ['#A#1', '!A!1', '&A&1', '$A$1'], answer: '$A$1' },
        { question: '"Slide Master" ใน PowerPoint มีไว้เพื่ออะไร?', options: ['เป็นสไลด์แรกของงานนำเสนอ', 'กำหนดรูปแบบหลักให้กับทุกสไลด์', 'เป็นสไลด์สรุปเนื้อหา', 'ซ่อนสไลด์ที่ไม่ต้องการแสดง'], answer: 'กำหนดรูปแบบหลักให้กับทุกสไลด์' },

        // กลุ่ม 4: การเขียนโปรแกรมและอัลกอริทึม (10 ข้อ)
        { question: 'สัญลักษณ์รูปสี่เหลี่ยมขนมเปียกปูน (Diamond) ในผังงาน (Flowchart) หมายถึงอะไร?', options: ['การเริ่มต้น/สิ้นสุด', 'การประมวลผล', 'การตัดสินใจ (เงื่อนไข)', 'การรับ/แสดงผลข้อมูล'], answer: 'การตัดสินใจ (เงื่อนไข)' },
        { question: 'ข้อใดคือโครงสร้างการทำงานแบบ "ทำซ้ำ" (Repetition/Loop)?', options: ['If-Then-Else', 'For / While', 'Sequence', 'Switch-Case'], answer: 'For / While' },
        { question: 'ผลลัพธ์ของโค้ด Python `print(5 * 2)` คืออะไร?', options: ['5*2', '7', '10', 'Error'], answer: '10' },
        { question: 'ตัวแปรชนิดใดในภาษาโปรแกรมที่ใช้เก็บข้อความ?', options: ['Integer', 'Float', 'Boolean', 'String'], answer: 'String' },
        { question: 'Pseudo code (รหัสเทียม) คืออะไร?', options: ['ภาษาโปรแกรมที่คอมพิวเตอร์เข้าใจ', 'คำอธิบายขั้นตอนการทำงานของโปรแกรมคล้ายภาษามนุษย์', 'ผังงานรูปแบบหนึ่ง', 'โค้ดที่ถูกเข้ารหัสไว้'], answer: 'คำอธิบายขั้นตอนการทำงานของโปรแกรมคล้ายภาษามนุษย์' },
        { question: 'ใน Python, คำสั่งใดใช้ในการรับข้อมูลจากผู้ใช้ผ่านคีย์บอร์ด?', options: ['print()', 'input()', 'get()', 'read()'], answer: 'input()' },
        { question: 'โครงสร้างข้อมูลแบบแถวลำดับ (Array) มีลักษณะเด่นอย่างไร?', options: ['เก็บข้อมูลต่างชนิดกันได้', 'เข้าถึงข้อมูลได้ด้วยชื่อ', 'เก็บข้อมูลชนิดเดียวกันเรียงต่อกันและมี index', 'ข้อมูลไม่สามารถเปลี่ยนแปลงได้'], answer: 'เก็บข้อมูลชนิดเดียวกันเรียงต่อกันและมี index' },
        { question: 'ผลลัพธ์ของ `10 % 3` ในภาษาโปรแกรมส่วนใหญ่คืออะไร?', options: ['3.33', '3', '1', '0'], answer: '1' },
        { question: 'โครงสร้างแบบมีทางเลือก (Selection) ที่ง่ายที่สุดคือโครงสร้างใด?', options: ['If-Then', 'If-Then-Else', 'Nested If', 'Switch-Case'], answer: 'If-Then' },
        { question: '`# This is a comment` ในภาษา Python หมายถึงอะไร?', options: ['คำสั่งให้แสดงผล', 'คำสั่งประกาศตัวแปร', 'ส่วนของโค้ดที่จะไม่ถูกประมวลผล', 'คำสั่งหยุดการทำงาน'], answer: 'ส่วนของโค้ดที่จะไม่ถูกประมวลผล' },

        // กลุ่ม 5: คอมพิวเตอร์เบื้องต้นและเทคโนโลยีฮาร์ดแวร์ (10 ข้อ)
        { question: 'CPU ย่อมาจากอะไร และทำหน้าที่อะไร?', options: ['Central Processing Unit, ประมวลผล', 'Computer Power Unit, จ่ายไฟ', 'Control Panel Utility, ควบคุม', 'Core Programming Unit, เขียนโปรแกรม'], answer: 'Central Processing Unit, ประมวลผล' },
        { question: 'อุปกรณ์ใดทำหน้าที่เก็บข้อมูลแบบถาวร แม้ปิดเครื่องไปแล้ว?', options: ['RAM', 'CPU', 'Hard Disk / SSD', 'Cache'], answer: 'Hard Disk / SSD' },
        { question: 'ข้อใดคือหน่วยความจำหลักที่ข้อมูลจะหายไปเมื่อไม่มีไฟเลี้ยง (Volatile Memory)?', options: ['SSD', 'Hard Disk', 'Flash Drive', 'RAM'], answer: 'RAM' },
        { question: 'อุปกรณ์ใดจัดเป็น "อุปกรณ์นำเข้า" (Input Device)?', options: ['Monitor (จอภาพ)', 'Printer (เครื่องพิมพ์)', 'Mouse (เมาส์)', 'Speaker (ลำโพง)'], answer: 'Mouse (เมาส์)' },
        { question: 'ข้อใดคือ "ซอฟต์แวร์" (Software)?', options: ['CPU', 'RAM', 'Microsoft Windows', 'Keyboard'], answer: 'Microsoft Windows' },
        { question: 'Mainboard หรือ Motherboard ทำหน้าที่อะไร?', options: ['ประมวลผลข้อมูล', 'แสดงผลภาพ', 'เป็นแผงวงจรหลักที่เชื่อมต่ออุปกรณ์ทั้งหมด', 'เก็บข้อมูลชั่วคราว'], answer: 'เป็นแผงวงจรหลักที่เชื่อมต่ออุปกรณ์ทั้งหมด' },
        { question: 'หน่วยวัดความเร็วของ CPU คือข้อใด?', options: ['GB (Gigabyte)', 'DPI (Dots Per Inch)', 'GHz (Gigahertz)', 'Mbps (Megabits per second)'], answer: 'GHz (Gigahertz)' },
        { question: 'ข้อใดคือคอมพิวเตอร์ประเภท "คอมพิวเตอร์ส่วนบุคคล" (Personal Computer)?', options: ['Supercomputer', 'Mainframe', 'Desktop Computer', 'Server'], answer: 'Desktop Computer' },
        { question: 'องค์ประกอบของคอมพิวเตอร์แบ่งออกเป็นกี่ส่วนหลักๆ อะไรบ้าง?', options: ['2 ส่วน: Hardware, Software', '3 ส่วน: Input, Process, Output', '4 ส่วน: Hardware, Software, Peopleware, Data', '1 ส่วน: System Unit'], answer: '4 ส่วน: Hardware, Software, Peopleware, Data' },
        { question: 'GPU (Graphics Processing Unit) มีความสำคัญต่องานประเภทใดมากที่สุด?', options: ['การพิมพ์เอกสาร', 'การเล่นเกมและงานกราฟิก', 'การฟังเพลง', 'การท่องอินเทอร์เน็ต'], answer: 'การเล่นเกมและงานกราฟิก' },
    ];

    // --- Game State ---
    let currentQuestionIndex = 0;
    let score = 0;
    let bonusScore = 0;
    let selectedAnswer = null;
    let shuffledQuestions = [];
    let userName = '';
    let userID = '';
    let timer;
    let timeLeft = 20;

    // --- Functions ---
    function shuffleArray(array) {
        for (let i = array.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [array[i], array[j]] = [array[j], array[i]];
        }
        return array;
    }

    function startGame() {
        userName = nameInput.value.trim();
        userID = idInput.value.trim();

        if (userName === '' || userID === '') {
            alert('กรุณากรอกชื่อและเลขที่ให้ครบถ้วน');
            return;
        }

        currentQuestionIndex = 0;
        score = 0;
        bonusScore = 0;
        selectedAnswer = null;
        shuffledQuestions = shuffleArray([...questions]);

        // Set user info on quiz screen
        userInfoDisplay.innerHTML = `ผู้ทดสอบ: <span class="text-pink-700">${userName}</span> | เลขที่: <span class="text-pink-700">${userID}</span>`;

        startScreen.classList.add('hidden');
        resultScreen.classList.add('hidden');
        quizScreen.classList.remove('hidden');

        loadQuestion();
    }

    function loadQuestion() {
        selectedAnswer = null;
        const currentQuestion = shuffledQuestions[currentQuestionIndex];

        questionCounter.textContent = `ข้อที่: ${currentQuestionIndex + 1} / ${shuffledQuestions.length}`;
        scoreCounter.textContent = `คะแนน: ${score}`;
        bonusCounter.textContent = `Bonus: ${bonusScore}`;
        questionText.textContent = `Q: ${currentQuestion.question}`;

        optionsContainer.innerHTML = '';
        const shuffledOptions = shuffleArray([...currentQuestion.options]);

        shuffledOptions.forEach(option => {
            const button = document.createElement('button');
            button.className = 'btn btn-option w-full text-left p-4 border-2 border-pink-300 rounded-lg bg-white text-gray-700 hover:bg-pink-100';
            button.textContent = option;
            button.addEventListener('click', () => selectAnswer(button, option));
            optionsContainer.appendChild(button);
        });

        // Reset and start timer
        timeLeft = 20;
        timerDisplay.textContent = timeLeft;
        clearInterval(timer);
        timer = setInterval(() => {
            timeLeft--;
            timerDisplay.textContent = timeLeft;
            if (timeLeft <= 0) {
                clearInterval(timer);
                handleNextQuestion(); // Timeout, move to next question automatically
            }
        }, 1000);
    }

    function selectAnswer(button, option) {
        Array.from(optionsContainer.children).forEach(btn => {
            btn.classList.remove('btn-selected');
        });
        button.classList.add('btn-selected');
        selectedAnswer = option;
    }

    function handleNextQuestion() {
        clearInterval(timer); // Stop the timer for the current question

        if (selectedAnswer !== null) {
            const currentQuestion = shuffledQuestions[currentQuestionIndex];
            if (selectedAnswer === currentQuestion.answer) {
                score++;
                bonusScore += timeLeft; // Add remaining time to bonus
            }
        }

        currentQuestionIndex++;

        if (currentQuestionIndex < shuffledQuestions.length) {
            loadQuestion();
        } else {
            showResults();
        }
    }

    function showResults() {
        quizScreen.classList.add('hidden');
        resultScreen.classList.remove('hidden');

        resultName.textContent = userName;
        resultId.textContent = userID;
        resultScore.textContent = `${score} / ${shuffledQuestions.length}`;
        resultBonus.textContent = `${bonusScore} วินาที`;
        
        let message = '';
        const percentage = (score / shuffledQuestions.length) * 100;
        if (percentage >= 90) {
            message = 'สุดยอดอัจฉริยะด้านไอที!';
            congratsMessage.textContent = '🏆 สุดยอดมาก! 🏆';
        } else if (percentage >= 70) {
            message = 'เก่งมาก! ความรู้แน่นปึ้ก';
            congratsMessage.textContent = '🎉 ยินดีด้วย! 🎉';
        } else if (percentage >= 50) {
            message = 'เยี่ยมเลย! พัฒนาอีกนิดก็เป็นเทพได้แล้ว';
            congratsMessage.textContent = '👍 ทำได้ดี! 👍';
        } else {
            message = 'สู้ๆ นะ! ลองทบทวนแล้วกลับมาทดสอบอีกครั้ง';
            congratsMessage.textContent = '✌️ สู้ๆ นะ ✌️';
        }
        finalMessage.textContent = message;
    }

    function restartGame() {
        resultScreen.classList.add('hidden');
        startScreen.classList.remove('hidden');
        nameInput.value = '';
        idInput.value = '';
        // Clear user info display
        userInfoDisplay.textContent = '';
    }

    // --- Event Listeners ---
    startBtn.addEventListener('click', startGame);
    nextBtn.addEventListener('click', () => {
        if (selectedAnswer === null) {
            alert('กรุณาเลือกคำตอบก่อนกดปุ่มถัดไป');
            return;
        }
        handleNextQuestion();
    });
    restartBtn.addEventListener('click', restartGame);

    // Disable right-click context menu for the entire page
    document.addEventListener('contextmenu', event => event.preventDefault());

</script>
</body>
</html>
�














