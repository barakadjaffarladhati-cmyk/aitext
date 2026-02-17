<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Text Detector & Humanizer - Free Tool</title>
    <link href="https://fonts.googleapis.com/css2?family=Darker+Grotesque:wght@400;600;800&family=Crimson+Pro:wght@400;600&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #1a1a2e;
            --secondary: #16213e;
            --accent: #0f3460;
            --highlight: #e94560;
            --text: #eaeaea;
            --text-dim: #a8a8a8;
            --success: #2ecc71;
            --warning: #f39c12;
        }

        body {
            font-family: 'Crimson Pro', serif;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 50%, var(--accent) 100%);
            color: var(--text);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 50%, rgba(233, 69, 96, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(15, 52, 96, 0.2) 0%, transparent 50%);
            pointer-events: none;
            z-index: 0;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 1;
        }

        header {
            text-align: center;
            margin-bottom: 60px;
            animation: fadeInDown 0.8s ease;
        }

        h1 {
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 4.5rem;
            font-weight: 800;
            margin-bottom: 10px;
            background: linear-gradient(135deg, var(--text) 0%, var(--highlight) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -2px;
        }

        .subtitle {
            font-size: 1.3rem;
            color: var(--text-dim);
            font-weight: 400;
        }

        .main-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .tool-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 30px;
            animation: fadeInUp 0.8s ease;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .tool-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 60px rgba(233, 69, 96, 0.2);
        }

        .tool-header {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 25px;
        }

        .tool-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--highlight) 0%, #c23350 100%);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }

        .tool-title {
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 2rem;
            font-weight: 600;
            color: var(--text);
        }

        textarea {
            width: 100%;
            min-height: 300px;
            background: rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 20px;
            color: var(--text);
            font-family: 'Crimson Pro', serif;
            font-size: 1.1rem;
            line-height: 1.6;
            resize: vertical;
            transition: border-color 0.3s ease;
        }

        textarea:focus {
            outline: none;
            border-color: var(--highlight);
        }

        textarea::placeholder {
            color: var(--text-dim);
            opacity: 0.6;
        }

        .button-group {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        button {
            flex: 1;
            padding: 15px 30px;
            background: linear-gradient(135deg, var(--highlight) 0%, #c23350 100%);
            border: none;
            border-radius: 10px;
            color: var(--text);
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        button:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(233, 69, 96, 0.4);
        }

        button:active {
            transform: scale(0.98);
        }

        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .clear-btn {
            background: rgba(255, 255, 255, 0.1);
            flex: 0.5;
        }

        .clear-btn:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        .result-container {
            margin-top: 25px;
            padding: 20px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 12px;
            border-left: 4px solid var(--highlight);
            display: none;
            animation: slideIn 0.5s ease;
        }

        .result-container.show {
            display: block;
        }

        .result-label {
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--text-dim);
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .result-content {
            font-size: 1.1rem;
            line-height: 1.6;
            color: var(--text);
        }

        .score-display {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-top: 15px;
        }

        .score-meter {
            flex: 1;
            height: 30px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 15px;
            overflow: hidden;
            position: relative;
        }

        .score-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--success) 0%, var(--warning) 50%, var(--highlight) 100%);
            transition: width 1s ease;
            border-radius: 15px;
        }

        .score-text {
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 2rem;
            font-weight: 800;
            min-width: 80px;
            text-align: right;
        }

        .ad-container {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 20px;
            margin: 30px 0;
            min-height: 250px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-dim);
            font-size: 0.9rem;
            animation: fadeIn 1s ease;
        }

        .info-section {
            background: rgba(255, 255, 255, 0.02);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 20px;
            padding: 40px;
            margin-top: 40px;
            animation: fadeInUp 1s ease;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        .info-card {
            padding: 25px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 15px;
            border-left: 3px solid var(--highlight);
        }

        .info-card h3 {
            font-family: 'Darker Grotesque', sans-serif;
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 15px;
            color: var(--highlight);
        }

        .info-card p {
            line-height: 1.6;
            color: var(--text-dim);
        }

        .word-count {
            font-size: 0.9rem;
            color: var(--text-dim);
            margin-top: 10px;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        footer {
            text-align: center;
            padding: 40px 20px;
            color: var(--text-dim);
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            margin-top: 60px;
        }

        @media (max-width: 968px) {
            .main-grid {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 3rem;
            }

            .tool-card {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>AI Text Detector & Humanizer</h1>
            <p class="subtitle">Free tool to detect AI-generated content and humanize your text</p>
        </header>

        <!-- Google Ads - Top Banner (728x90 or responsive) -->
        <div class="ad-container">
            <!-- Replace this comment with your Google AdSense code -->
            <div style="text-align: center;">
                <p>📢 Advertisement Space</p>
                <p style="font-size: 0.8rem; margin-top: 5px;">Insert your Google AdSense code here</p>
            </div>
        </div>

        <div class="main-grid">
            <!-- AI Detector -->
            <div class="tool-card">
                <div class="tool-header">
                    <div class="tool-icon">🔍</div>
                    <h2 class="tool-title">AI Detector</h2>
                </div>
                <textarea 
                    id="detectorInput" 
                    placeholder="Paste your text here to analyze if it was written by AI...
                    
Example: This comprehensive analysis demonstrates the multifaceted nature of the subject matter, encompassing various perspectives and considerations that warrant careful examination."
                ></textarea>
                <div class="word-count" id="detectorWordCount">0 words</div>
                <div class="button-group">
                    <button onclick="detectAI()">Analyze Text</button>
                    <button class="clear-btn" onclick="clearDetector()">Clear</button>
                </div>
                <div class="result-container" id="detectorResult">
                    <div class="result-label">Analysis Result</div>
                    <div class="score-display">
                        <div class="score-meter">
                            <div class="score-fill" id="scoreFill"></div>
                        </div>
                        <div class="score-text" id="scoreText">0%</div>
                    </div>
                    <div class="result-content" id="detectorResultText" style="margin-top: 15px;"></div>
                </div>
            </div>

            <!-- Text Humanizer -->
            <div class="tool-card">
                <div class="tool-header">
                    <div class="tool-icon">✨</div>
                    <h2 class="tool-title">Text Humanizer</h2>
                </div>
                <textarea 
                    id="humanizerInput" 
                    placeholder="Paste AI-generated text here to make it sound more natural and human...
                    
Example: Furthermore, it is imperative to acknowledge that the implementation of such methodologies necessitates comprehensive evaluation."
                ></textarea>
                <div class="word-count" id="humanizerWordCount">0 words</div>
                <div class="button-group">
                    <button onclick="humanizeText()">Humanize Text</button>
                    <button class="clear-btn" onclick="clearHumanizer()">Clear</button>
                </div>
                <div class="result-container" id="humanizerResult">
                    <div class="result-label">Humanized Text</div>
                    <div class="result-content" id="humanizerResultText"></div>
                    <button onclick="copyHumanized()" style="margin-top: 15px; background: rgba(46, 204, 113, 0.8);">
                        📋 Copy to Clipboard
                    </button>
                </div>
            </div>
        </div>

        <!-- Google Ads - Middle Section (336x280 or responsive) -->
        <div class="ad-container" style="min-height: 280px;">
            <div style="text-align: center;">
                <p>📢 Advertisement Space</p>
                <p style="font-size: 0.8rem; margin-top: 5px;">Insert your Google AdSense code here</p>
            </div>
        </div>

        <!-- Information Section -->
        <div class="info-section">
            <h2 style="font-family: 'Darker Grotesque', sans-serif; font-size: 2.5rem; text-align: center; margin-bottom: 20px;">
                How It Works
            </h2>
            <div class="info-grid">
                <div class="info-card">
                    <h3>🔍 AI Detection</h3>
                    <p>Our detector analyzes text patterns, vocabulary usage, sentence structure, and linguistic markers commonly found in AI-generated content. It provides a probability score indicating how likely the text was written by AI.</p>
                </div>
                <div class="info-card">
                    <h3>✨ Text Humanization</h3>
                    <p>The humanizer transforms robotic, formal AI text into natural, conversational language. It simplifies complex sentences, adds variety, and makes the content sound genuinely human-written.</p>
                </div>
                <div class="info-card">
                    <h3>🎯 Use Cases</h3>
                    <p>Perfect for content creators, students, marketers, and writers who want to verify content authenticity or improve the natural flow of their writing. Use it to check essays, articles, emails, and more.</p>
                </div>
            </div>
        </div>

        <!-- Google Ads - Bottom Section (728x90 or responsive) -->
        <div class="ad-container">
            <div style="text-align: center;">
                <p>📢 Advertisement Space</p>
                <p style="font-size: 0.8rem; margin-top: 5px;">Insert your Google AdSense code here</p>
            </div>
        </div>
    </div>

    <footer>
        <p>Free AI Text Detector & Humanizer Tool | © 2026 | Made for content creators worldwide</p>
        <p style="margin-top: 10px; font-size: 0.8rem;">
            This tool provides estimates and should be used as guidance. Results may vary.
        </p>
    </footer>

    <script>
        // Word count functionality
        document.getElementById('detectorInput').addEventListener('input', function(e) {
            updateWordCount(e.target.value, 'detectorWordCount');
        });

        document.getElementById('humanizerInput').addEventListener('input', function(e) {
            updateWordCount(e.target.value, 'humanizerWordCount');
        });

        function updateWordCount(text, elementId) {
            const words = text.trim().split(/\s+/).filter(word => word.length > 0).length;
            document.getElementById(elementId).textContent = `${words} word${words !== 1 ? 's' : ''}`;
        }

        // AI Detection Algorithm
        function detectAI() {
            const text = document.getElementById('detectorInput').value.trim();
            
            if (!text) {
                alert('Please enter some text to analyze.');
                return;
            }

            // Show loading state
            const button = event.target;
            const originalText = button.textContent;
            button.textContent = 'Analyzing...';
            button.disabled = true;

            // Simulate processing time
            setTimeout(() => {
                const score = calculateAIScore(text);
                displayDetectionResult(score, text);
                button.textContent = originalText;
                button.disabled = false;
            }, 1500);
        }

        function calculateAIScore(text) {
            let score = 0;
            const sentences = text.split(/[.!?]+/).filter(s => s.trim().length > 0);
            
            // AI indicators
            const aiPhrases = [
                'furthermore', 'moreover', 'however', 'nevertheless', 'comprehensive',
                'multifaceted', 'imperative', 'necessitates', 'utilize', 'implement',
                'facilitate', 'demonstrates', 'encompasses', 'considerations', 'warrant',
                'delve into', 'it is important to note', 'in conclusion', 'in summary',
                'various perspectives', 'careful examination', 'significant impact',
                'crucial role', 'plays a vital role', 'paramount importance'
            ];

            const aiPatterns = [
                /it is (important|crucial|essential|imperative|necessary) to/gi,
                /one must (consider|acknowledge|recognize|understand)/gi,
                /this (demonstrates|illustrates|exemplifies|highlights)/gi,
                /(furthermore|moreover|additionally|consequently), /gi,
                /in (order|terms|light) of/gi,
                /the (implementation|utilization|application) of/gi
            ];

            // Check for AI phrases
            const lowerText = text.toLowerCase();
            aiPhrases.forEach(phrase => {
                if (lowerText.includes(phrase)) {
                    score += 3;
                }
            });

            // Check for AI patterns
            aiPatterns.forEach(pattern => {
                const matches = text.match(pattern);
                if (matches) {
                    score += matches.length * 5;
                }
            });

            // Sentence length analysis (AI tends to use longer, complex sentences)
            const avgSentenceLength = text.split(/\s+/).length / sentences.length;
            if (avgSentenceLength > 25) score += 15;
            else if (avgSentenceLength > 20) score += 10;

            // Vocabulary complexity (AI uses more formal vocabulary)
            const complexWords = text.match(/\b\w{10,}\b/g);
            if (complexWords) {
                score += Math.min(complexWords.length * 2, 20);
            }

            // Paragraph uniformity (AI tends to create uniform paragraphs)
            const paragraphs = text.split(/\n\n+/);
            if (paragraphs.length > 1) {
                const lengths = paragraphs.map(p => p.length);
                const avgLength = lengths.reduce((a, b) => a + b, 0) / lengths.length;
                const variance = lengths.reduce((sum, len) => sum + Math.pow(len - avgLength, 2), 0) / lengths.length;
                if (variance < 1000) score += 10;
            }

            // Normalize score to 0-100
            return Math.min(Math.round(score), 100);
        }

        function displayDetectionResult(score, text) {
            const resultContainer = document.getElementById('detectorResult');
            const scoreFill = document.getElementById('scoreFill');
            const scoreText = document.getElementById('scoreText');
            const resultText = document.getElementById('detectorResultText');

            resultContainer.classList.add('show');

            // Animate score
            scoreFill.style.width = score + '%';
            scoreText.textContent = score + '%';

            // Determine verdict
            let verdict, color;
            if (score < 30) {
                verdict = '✅ Likely Human-Written';
                color = '#2ecc71';
            } else if (score < 60) {
                verdict = '⚠️ Possibly AI-Assisted';
                color = '#f39c12';
            } else {
                verdict = '🤖 Likely AI-Generated';
                color = '#e94560';
            }

            resultText.innerHTML = `
                <div style="font-size: 1.3rem; font-weight: 600; color: ${color}; margin-bottom: 10px;">
                    ${verdict}
                </div>
                <p style="color: var(--text-dim);">
                    AI Probability Score: <strong style="color: ${color};">${score}%</strong><br>
                    Word Count: ${text.trim().split(/\s+/).length} words
                </p>
            `;
        }

        // Text Humanization
        function humanizeText() {
            const text = document.getElementById('humanizerInput').value.trim();
            
            if (!text) {
                alert('Please enter some text to humanize.');
                return;
            }

            const button = event.target;
            const originalText = button.textContent;
            button.textContent = 'Processing...';
            button.disabled = true;

            setTimeout(() => {
                const humanized = performHumanization(text);
                displayHumanizedResult(humanized);
                button.textContent = originalText;
                button.disabled = false;
            }, 1500);
        }

        function performHumanization(text) {
            let humanized = text;

            // Simplify formal transitions
            const formalToSimple = {
                'furthermore': 'plus',
                'moreover': 'also',
                'however': 'but',
                'nevertheless': 'still',
                'therefore': 'so',
                'consequently': 'as a result',
                'subsequently': 'then',
                'accordingly': 'so',
                'thus': 'so',
                'hence': 'that\'s why'
            };

            Object.keys(formalToSimple).forEach(formal => {
                const regex = new RegExp('\\b' + formal + '\\b', 'gi');
                humanized = humanized.replace(regex, formalToSimple[formal]);
            });

            // Simplify complex phrases
            const complexToSimple = {
                'it is imperative to': 'you need to',
                'it is important to note that': 'note that',
                'in order to': 'to',
                'due to the fact that': 'because',
                'in the event that': 'if',
                'for the purpose of': 'to',
                'with regard to': 'about',
                'in relation to': 'about',
                'necessitates': 'needs',
                'utilize': 'use',
                'implement': 'use',
                'facilitate': 'help',
                'demonstrates': 'shows',
                'encompasses': 'includes',
                'multifaceted': 'complex',
                'comprehensive': 'complete',
                'significant': 'important',
                'substantial': 'large',
                'numerous': 'many',
                'optimal': 'best',
                'endeavor': 'try',
                'ascertain': 'find out',
                'commence': 'start',
                'terminate': 'end'
            };

            Object.keys(complexToSimple).forEach(complex => {
                const regex = new RegExp(complex, 'gi');
                humanized = humanized.replace(regex, complexToSimple[complex]);
            });

            // Add some conversational elements randomly
            humanized = humanized.replace(/\. /g, (match, offset) => {
                if (Math.random() > 0.7) {
                    return '. And ';
                }
                return match;
            });

            // Break up very long sentences occasionally
            humanized = humanized.replace(/,\s+and\s+/gi, (match, offset, string) => {
                const sentenceStart = string.lastIndexOf('.', offset);
                const sentenceLength = offset - sentenceStart;
                if (sentenceLength > 100 && Math.random() > 0.6) {
                    return '. Also, ';
                }
                return match;
            });

            // Add contractions for more natural feel
            const contractions = {
                'it is': 'it\'s',
                'that is': 'that\'s',
                'there is': 'there\'s',
                'they are': 'they\'re',
                'we are': 'we\'re',
                'you are': 'you\'re',
                'do not': 'don\'t',
                'does not': 'doesn\'t',
                'did not': 'didn\'t',
                'cannot': 'can\'t',
                'will not': 'won\'t',
                'would not': 'wouldn\'t',
                'should not': 'shouldn\'t'
            };

            Object.keys(contractions).forEach(full => {
                const regex = new RegExp('\\b' + full + '\\b', 'gi');
                humanized = humanized.replace(regex, contractions[full]);
            });

            return humanized;
        }

        function displayHumanizedResult(text) {
            const resultContainer = document.getElementById('humanizerResult');
            const resultText = document.getElementById('humanizerResultText');

            resultContainer.classList.add('show');
            resultText.textContent = text;
        }

        function copyHumanized() {
            const text = document.getElementById('humanizerResultText').textContent;
            navigator.clipboard.writeText(text).then(() => {
                const button = event.target;
                const originalText = button.textContent;
                button.textContent = '✅ Copied!';
                setTimeout(() => {
                    button.textContent = originalText;
                }, 2000);
            });
        }

        function clearDetector() {
            document.getElementById('detectorInput').value = '';
            document.getElementById('detectorResult').classList.remove('show');
            document.getElementById('detectorWordCount').textContent = '0 words';
        }

        function clearHumanizer() {
            document.getElementById('humanizerInput').value = '';
            document.getElementById('humanizerResult').classList.remove('show');
            document.getElementById('humanizerWordCount').textContent = '0 words';
        }
    </script>
</body>
</html>
