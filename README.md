# surprise
just click the link
[Open.html](https://github.com/user-attachments/files/25086710/Open.html)
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Marile Roque eyes only 💘</title>

    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            font-family: 'Comic Sans MS', cursive;
            overflow: hidden;
        }
        
        .container {
            text-align: center;
            padding: 20px;
        }
        
        h1 {
            color: white;
            font-size: 2rem;
            margin-bottom: 30px;
        }
        
        button {
            padding: 14px 24px;
            font-size: 18px;
            border-radius: 12px;
            border: none;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        #yesBtn {
            background: #ff003c;
            color: white;
        }
        
        #noBtn {
            background: #555;
            color: white;
            position: absolute;
        }
        
        .popup {
            position: fixed;
            inset: 0;
            display: none;
            justify-content: center;
            align-items: center;
            background: rgba(0, 0, 0, .6);
        }
        
        .popup-box {
            background: white;
            padding: 25px;
            border-radius: 15px;
            width: 80%;
            max-width: 300px;
            text-align: center;
            animation: pop .3s ease;
        }
        
        @keyframes pop {
            from {
                transform: scale(0);
            }
            to {
                transform: scale(1);
            }
        }
    </style>
</head>

<body>

    <div class="container">
        <h1>Will you be my Valentine, Marile? 💕</h1>
        <button id="yesBtn">YES 😍</button>
        <button id="noBtn">NO 😒</button>
    </div>

    <div class="popup" id="popup">
        <div class="popup-box">
            <p id="popupText"></p>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById("yesBtn");
        const noBtn = document.getElementById("noBtn");
        const popup = document.getElementById("popup");
        const popupText = document.getElementById("popupText");

        const noMessages = [
            "Are you sure? 🤨",
            "Think again 😏",
            "Wait… really? 😳",
            "That hurts 💔",
            "Just say YES already 😭",
            "You’re running out of choices 😈"
        ];

        let noClicks = 0;
        let yesSize = 18;

        // YES = ONE CLICK WIN
        yesBtn.addEventListener("click", () => {
            document.body.innerHTML = `
      <div style="text-align:center;color:white;padding:20px;">
        <h1>YAAAY 💖</h1>
        <p>Date Tayo sa Valentines 😘</p>
      </div>
    `;
        });


        // NO = popup + move + YES grows
        noBtn.addEventListener("click", () => {
            // popup text
            popupText.textContent = noMessages[noClicks % noMessages.length];
            popup.style.display = "flex";

            if (navigator.vibrate) {
                navigator.vibrate(100); // vibrate 0.1 seconds
            }


            // grow YES button
            yesSize += 8;
            yesBtn.style.fontSize = yesSize + "px";
            yesBtn.style.padding = (14 + noClicks * 1) + "px " + (24 + noClicks * 2) + "px";

            setTimeout(() => {
                popup.style.display = "none";

                // move NO button
                const x = Math.random() * (window.innerWidth - 120);
                const y = Math.random() * (window.innerHeight - 160);

                noBtn.style.left = x + "px";
                noBtn.style.top = y + "px";
            }, 800);

            noClicks++;
        });
    </script>

</body>

</html>
