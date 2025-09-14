<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tâm Lý Học Sinh - Giảm Áp Lực</title>
    <link rel="manifest" href="manifest.json">
    <link rel="icon" href="icon.png">
    <meta name="theme-color" content="#f0f8ff">
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 20px;
            text-align: center;
            transition: background-color 0.5s;
        }
        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            max-width: 1200px;
            margin: 0 auto;
        }
        .button {
            width: 150px;
            height: 150px;
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            font-size: 18px;
            border-radius: 10px;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.3s;
            margin: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        .button:hover {
            transform: scale(1.05);
        }
        .left { background-color: #2196F3; }
        .middle { background-color: #3b5998; }
        .right { background-color: #FF5722; }
        .section {
            display: none;
            margin-top: 30px;
            padding: 15px;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            margin: 30px auto;
        }
        .active { display: block; }
        input, button { margin: 8px; padding: 8px; font-size: 14px; transition: all 0.3s; }
        button:hover { background-color: #ddd; }
        #posts { margin-top: 15px; }
        #chat-messages { border: 1px solid #ccc; height: 150px; overflow-y: scroll; padding: 8px; }
        /* Memory Game Styles */
        #memory-game {
            display: grid;
            grid-template-columns: repeat(4, 80px);
            grid-gap: 8px;
            justify-content: center;
        }
        .memory-card {
            width: 80px;
            height: 80px;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.5s;
            cursor: pointer;
        }
        .memory-card.flip {
            transform: rotateY(180deg);
        }
        .front-face, .back-face {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 5px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }
        .back-face { background: #2196F3; color: white; }
        .front-face { background: #fff; transform: rotateY(180deg); border: 1px solid #ccc; }
    </style>
</head>
<body>
    <h1>Tâm Lý Học Sinh - Giảm Áp Lực</h1>
    <div class="container">
        <div class="button left" onclick="showSection('game')">Game<br>(Giải Trí)</div>
        <div class="button middle" onclick="showSection('social')">Mạng Xã Hội<br>(Kết Nối)</div>
        <div class="button right" onclick="showSection('consult')">Tư Vấn<br>(Khảo Sát)</div>
    </div>

    <!-- Phần Game: Memory Card Game -->
    <div id="game" class="section">
        <h2>Game Ghép Đôi Thẻ</h2>
        <p>Ghép đôi thẻ giống nhau để thắng, giảm stress!</p>
        <button onclick="startMemoryGame()">Bắt Đầu</button>
        <button onclick="resetMemoryGame()">Reset</button>
        <div id="memory-game"></div>
        <div id="game-result"></div>
    </div>

    <!-- Phần Mạng Xã Hội -->
    <div id="social" class="section">
        <h2>Mạng Xã Hội</h2>
        <p>Kết nối, chia sẻ và trò chuyện với bạn bè!</p>
        <button onclick="fakeLogin()">Đăng Nhập</button>
        <div id="social-content" style="display:none;">
            <h3>Đăng Bài</h3>
            <input id="post-text" placeholder="Chia sẻ suy nghĩ...">
            <button onclick="postArticle()">Đăng</button>
            <div id="posts"></div>
            <h3>Chat Nhóm</h3>
            <div id="chat-messages"></div>
            <input id="chat-input" placeholder="Nhắn tin...">
            <button onclick="sendChat()">Gửi</button>
            <h3>Tạo Group</h3>
            <input id="group-name" placeholder="Tên group">
            <button onclick="createGroup()">Tạo</button>
            <div id="groups"></div>
        </div>
    </div>

    <!-- Phần Tư Vấn: AI Giả Lập -->
    <div id="consult" class="section">
        <h2>Tư Vấn Tâm Lý</h2>
        <p>Trả lời khảo sát để nhận lời khuyên giảm stress!</p>
        <button onclick="startSurvey()">Bắt Đầu Khảo Sát</button>
        <div id="survey-questions"></div>
        <div id="survey-result"></div>
    </div>

    <script>
        // Hiển thị section
        function showSection(id) {
            document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
            document.getElementById(id).classList.add('active');
        }

        // Memory Game
        const memoryGame = document.getElementById('memory-game');
        const gameResult = document.getElementById('game-result');
        let hasFlippedCard = false;
        let lockBoard = false;
        let firstCard, secondCard;
        let matches = 0;

        const cardsData = ['🍎', '🍎', '🍌', '🍌', '🍇', '🍇', '🍉', '🍉'];

        function createCard(symbol) {
            const card = document.createElement('div');
            card.classList.add('memory-card');
            card.dataset.symbol = symbol;
            const front = document.createElement('div');
            front.classList.add('front-face');
            front.innerText = symbol;
            const back = document.createElement('div');
            back.classList.add('back-face');
            back.innerText = '?';
            card.appendChild(front);
            card.appendChild(back);
            card.addEventListener('click', flipCard);
            return card;
        }

        function startMemoryGame() {
            memoryGame.innerHTML = '';
            gameResult.innerHTML = '';
            matches = 0;
            const shuffled = cardsData.sort(() => 0.5 - Math.random());
            shuffled.forEach(symbol => memoryGame.appendChild(createCard(symbol)));
        }

        function flipCard() {
            if (lockBoard) return;
            if (this === firstCard) return;
            this.classList.add('flip');
            if (!hasFlippedCard) {
                hasFlippedCard = true;
                firstCard = this;
                return;
            }
            secondCard = this;
            checkForMatch();
        }

        function checkForMatch() {
            let isMatch = firstCard.dataset.symbol === secondCard.dataset.symbol;
            isMatch ? disableCards() : unflipCards();
        }

        function disableCards() {
            firstCard.removeEventListener('click', flipCard);
            secondCard.removeEventListener('click', flipCard);
            matches++;
            if (matches === 4) gameResult.innerHTML = 'Bạn Thắng! Stress Giảm 100%! 🎉';
            resetBoard();
        }

        function unflipCards() {
            lockBoard = true;
            setTimeout(() => {
                firstCard.classList.remove('flip');
                secondCard.classList.remove('flip');
                resetBoard();
            }, 1000);
        }

        function resetBoard() {
            [hasFlippedCard, lockBoard] = [false, false];
            [firstCard, secondCard] = [null, null];
        }

        function resetMemoryGame() {
            startMemoryGame();
        }

        // Mạng Xã Hội
        function fakeLogin() {
            alert('Đăng nhập thành công!');
            document.getElementById('social-content').style.display = 'block';
        }
        function postArticle() {
            const text = document.getElementById('post-text').value;
            if (text) {
                const posts = document.getElementById('posts');
                posts.innerHTML += `<p>${text}</p>`;
                localStorage.setItem('posts', posts.innerHTML);
                document.getElementById('post-text').value = '';
            }
        }
        function sendChat() {
            const msg = document.getElementById('chat-input').value;
            if (msg) {
                document.getElementById('chat-messages').innerHTML += `<p>You: ${msg}</p>`;
                document.getElementById('chat-input').value = '';
            }
        }
        function createGroup() {
            const name = document.getElementById('group-name').value;
            if (name) {
                document.getElementById('groups').innerHTML += `<p>Group: ${name}</p>`;
                document.getElementById('group-name').value = '';
            }
        }
        if (localStorage.getItem('posts')) {
            document.getElementById('posts').innerHTML = localStorage.getItem('posts');
        }

        // Tư Vấn: AI Giả Lập
        const surveyQuestions = [
            "Áp lực học tập hôm nay (1-5)?",
            "Áp lực từ gia đình (1-5)?",
            "Bạn ngủ đủ giấc không (1-5)?",
            "Bạn cảm thấy mệt mỏi (1-5)?",
            "Bạn có thời gian thư giãn (1-5)?",
        ];
        function startSurvey() {
            let html = '';
            const randomQs = surveyQuestions.sort(() => 0.5 - Math.random()).slice(0, 5);
            randomQs.forEach((q, i) => {
                html += `<p>${q}</p><input type="number" id="ans${i}" min="1" max="5"><br>`;
            });
            html += '<button onclick="submitSurvey()">Nộp</button>';
            document.getElementById('survey-questions').innerHTML = html;
        }
        function submitSurvey() {
            let total = 0;
            for (let i = 0; i < 5; i++) {
                total += parseInt(document.getElementById(`ans${i}`).value) || 0;
            }
            let advice = '';
            if (total > 15) advice = 'Stress cao: Thử hít thở sâu 10 phút hoặc đi bộ nhẹ.';
            else if (total > 10) advice = 'Stress trung bình: Nghe nhạc nhẹ và sắp xếp thời gian học.';
            else advice = 'Stress thấp: Tiếp tục duy trì lối sống tích cực!';
            document.getElementById('survey-result').innerHTML = `Mức stress: ${total}/25. Lời khuyên: ${advice}`;
        }

        // PWA Service Worker
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('service-worker.js');
        }
    </script>
</body>
</html>
