# <!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>আমার নিজস্ব এআই</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .chat-container {
            width: 400px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        .chat-header {
            background: #4CAF50;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 1.2em;
            font-weight: bold;
        }
        .chat-box {
            height: 400px;
            padding: 15px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .message {
            padding: 10px 15px;
            border-radius: 20px;
            max-width: 80%;
        }
        .user-message {
            background: #E3F2FD;
            align-self: flex-end;
            border-bottom-right-radius: 0;
        }
        .ai-message {
            background: #F1F8E9;
            align-self: flex-start;
            border-bottom-left-radius: 0;
            border: 1px solid #C5E1A5;
        }
        .input-area {
            display: flex;
            padding: 10px;
            background: #eee;
        }
        input[type="text"] {
            flex: 1;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            outline: none;
        }
        button {
            padding: 10px 15px;
            margin-left: 10px;
            background: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #45a049;
        }
    </style>
</head>
<body>

    <div class="chat-container">
        <div class="chat-header">আমার এআই সহকারী</div>
        <div class="chat-box" id="chatBox">
            <div class="message ai-message">হ্যালো! আমি আপনার এআই। আমাকে কিছু জিজ্ঞেস করুন বা ছবি বানাতে বলুন।</div>
        </div>
        <div class="input-area">
            <input type="text" id="userInput" placeholder="আপনার প্রশ্ন লিখুন...">
            <button onclick="sendMessage()">পাঠান</button>
        </div>
    </div>

    <script>
        function sendMessage() {
            const inputField = document.getElementById("userInput");
            const userText = inputField.value.trim();
            if (userText === "") return;

            // ইউজারের মেসেজ স্ক্রিনে দেখানো
            appendMessage(userText, "user-message");
            inputField.value = "";

            // এআই টাইপ করছে বোঝানোর জন্য একটু সময় নেওয়া
            setTimeout(() => {
                getAIResponse(userText);
            }, 1000);
        }

        function appendMessage(text, className) {
            const chatBox = document.getElementById("chatBox");
            const messageDiv = document.createElement("div");
            messageDiv.className = `message ${className}`;
            messageDiv.textContent = text;
            chatBox.appendChild(messageDiv);
            chatBox.scrollTop = chatBox.scrollHeight;
        }

        function getAIResponse(userText) {
            // সতর্কতা: এটি শুধু একটি ডেমো। 
            // আসল এআইয়ের জন্য এখানে Google Gemini বা OpenAI এর API কল করতে হবে।
            
            let aiReply = "দুঃখিত, আমি এখনো ইন্টারনেটের আসল এআই API-এর সাথে যুক্ত নই। আমাকে কাজ করাতে হলে ব্যাকএন্ডে API যোগ করতে হবে!";
            
            if(userText.includes("ছবি")) {
                aiReply = "আমি ছবি বানাতে পারি, তবে তার জন্য DALL-E বা অন্য কোনো Image Generation API যুক্ত করতে হবে।";
            }

            appendMessage(aiReply, "ai-message");
        }
    </script>

</body>
</html>
