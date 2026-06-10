<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Countdown to Dave Matthews at The Gorge</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Roboto:wght@300;400&display=swap');
        
        :root {
            --primary: #1a3c34;
            --accent: #c9a227;
        }
        
        body {
            margin: 0;
            padding: 0;
            font-family: 'Roboto', sans-serif;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.7)), url('https://picsum.photos/id/1015/1920/1080') no-repeat center center fixed;
            background-size: cover;
            color: #f0f0f0;
            text-align: center;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }
        
        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
            flex: 1;
        }
        
        header {
            margin-bottom: 30px;
        }
        
        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            margin: 10px 0;
            color: var(--accent);
            text-shadow: 0 2px 10px rgba(0,0,0,0.8);
        }
        
        .subtitle {
            font-size: 1.3rem;
            margin: 0;
            opacity: 0.9;
        }
        
        .countdown {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin: 40px 0;
        }
        
        .time-block {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 20px 15px;
            min-width: 120px;
            border: 1px solid rgba(201, 162, 39, 0.3);
        }
        
        .time-value {
            font-size: 2.8rem;
            font-weight: bold;
            color: var(--accent);
            display: block;
            line-height: 1;
        }
        
        .time-label {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            opacity: 0.8;
        }
        
        .distance {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 25px;
            margin: 30px auto;
            max-width: 500px;
            border: 1px solid rgba(201, 162, 39, 0.3);
        }
        
        .miles {
            font-size: 2.5rem;
            font-weight: bold;
            color: #fff;
        }
        
        .distance-link {
            color: var(--accent);
            text-decoration: underline;
            font-size: 1rem;
            margin-top: 8px;
            display: inline-block;
        }
        
        .distance-link:hover {
            color: #e6c75e;
        }
        
        .progress {
            height: 12px;
            background: #333;
            border-radius: 10px;
            margin: 15px 0;
            overflow: hidden;
        }
        
        .progress-bar {
            height: 100%;
            background: linear-gradient(to right, var(--accent), #e6c75e);
            width: 0%;
            transition: width 1s ease;
        }
        
        .footer {
            margin-top: auto;
            padding: 20px;
            font-size: 1rem;
            opacity: 0.85;
        }
        
        .quote {
            font-style: italic;
            max-width: 700px;
            margin: 30px auto;
            font-size: 1.1rem;
        }
        
        button {
            background: var(--accent);
            color: #1a3c34;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s;
        }
        
        button:hover {
            transform: scale(1.05);
            background: #e6c75e;
        }
        
        @media (max-width: 600px) {
            .countdown {
                gap: 10px;
            }
            .time-block {
                min-width: 80px;
                padding: 15px 10px;
            }
            .time-value {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>We're Heading to The Gorge!</h1>
            <p class="subtitle">Dave Matthews Band • September 4, 2026 • George, WA</p>
        </header>
        
        <div class="countdown" id="countdown">
            <!-- JS will populate -->
        </div>
        
        <div class="distance">
            <p style="margin: 0 0 10px 0; font-size: 1.1rem;">Approximate driving distance from Spotsylvania, VA</p>
            <div class="miles" id="miles">~2,650 miles</div>
            <a href="https://www.google.com/maps/dir/Spotsylvania,+VA/The+Gorge+Amphitheatre,+754+Silica+Road+NW,+George,+WA+98848" 
               target="_blank" 
               class="distance-link">View Full Driving Route on Google Maps →</a>
            <div class="progress">
                <div class="progress-bar" id="progress"></div>
            </div>
            <p id="journey-text" style="margin: 5px 0 0 0; font-size: 0.95rem;">Every mile brings us closer to making treasured memories</p>
        </div>
        
        <div class="quote">
            "The journey itself is part of the adventure. Stay present, embrace the road, and let each day be a masterpiece." 
            <br><small>— Inspired by your growth mindset and family RV dreams</small>
        </div>
        
        <button onclick="shareCountdown()">Share This Countdown</button>
        
        <div class="footer">
            <p>Built with excitement for the Johnston family's epic cross-country journey</p>
            <p>Shield & Shepherd spirit • Making treasured memories one day (and mile) at a time</p>
        </div>
    </div>

    <script>
        // Target date: September 4, 2026, 5:00 PM PDT (Pacific Time)
        // PDT is UTC-7 in September
        const targetDate = new Date(Date.UTC(2026, 8, 4, 24, 0, 0)); // 5 PM PDT = 00:00 UTC next day
        
        function updateCountdown() {
            const now = new Date();
            const diff = targetDate - now;
            
            if (diff <= 0) {
                document.getElementById('countdown').innerHTML = `
                    <div style="font-size: 2.5rem; color: #c9a227;">The day is here! Enjoy the show! 🎸</div>
                `;
                return;
            }
            
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);
            
            document.getElementById('countdown').innerHTML = `
                <div class="time-block">
                    <span class="time-value">${days}</span>
                    <span class="time-label">Days</span>
                </div>
                <div class="time-block">
                    <span class="time-value">${hours}</span>
                    <span class="time-label">Hours</span>
                </div>
                <div class="time-block">
                    <span class="time-value">${minutes}</span>
                    <span class="time-label">Minutes</span>
                </div>
                <div class="time-block">
                    <span class="time-value">${seconds}</span>
                    <span class="time-label">Seconds</span>
                </div>
            `;
        }
        
        // Update every second
        setInterval(updateCountdown, 1000);
        updateCountdown();
        
        // Progress bar (illustrative journey progress)
        function updateProgress() {
            const startDate = new Date(2026, 5, 10); // Approx today
            const endDate = targetDate;
            const now = new Date();
            
            const totalTime = endDate - startDate;
            const elapsed = now - startDate;
            let progressPercent = Math.min(100, Math.max(0, (elapsed / totalTime) * 100));
            
            document.getElementById('progress').style.width = `${progressPercent}%`;
        }
        
        setInterval(updateProgress, 60000); // Update progress every minute
        updateProgress();
        
        function shareCountdown() {
            if (navigator.share) {
                navigator.share({
                    title: 'Countdown to Dave Matthews at The Gorge',
                    text: 'Join our family countdown to an unforgettable night! Making treasured memories 🚐🎸',
                    url: window.location.href
                });
            } else {
                alert('Copy the page URL and share it on social media, X, or with family!');
            }
        }
        
        // Keyboard shortcut hint (optional)
        console.log('%c🎸 Countdown ready! Share the excitement and keep building those treasured memories.', 'color: #c9a227; font-size: 14px;');
    </script>
</body>
</html>
