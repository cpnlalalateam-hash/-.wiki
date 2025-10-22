<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>秋風の恋占い - タロット診断</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Interフォントを全体に適用 */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f3e8; /* 非常に薄いベージュ */
        }
        /* カードの視覚的な演出 */
        .tarot-card {
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
            cursor: pointer;
        }
        .tarot-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
    </style>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'autumn-gold': '#B8860B',
                        'deep-brown': '#654321',
                        'rust-orange': '#B7410E',
                        'soft-cream': '#fffbf0',
                        'muted-red': '#A42A2A',
                    }
                }
            }
        }
    </script>
</head>
<body class="min-h-screen p-4 sm:p-8 flex flex-col items-center">

    <div class="w-full max-w-4xl bg-soft-cream shadow-2xl rounded-xl p-6 md:p-10 border-t-8 border-rust-orange">
        
        <!-- ヘッダーとタイトル -->
        <header class="text-center mb-8">
            <h1 class="text-3xl sm:text-4xl font-extrabold text-deep-brown tracking-tight mb-2">
                🍂 秋風の恋占い 🔮
            </h1>
            <p class="text-lg text-rust-orange font-medium">
                切ない恋の行方を占うタロット診断
            </p>
        </header>

        <!-- 占うボタン -->
        <div id="button-area" class="text-center mb-8">
            <button id="draw-button" 
                    class="px-8 py-3 bg-rust-orange hover:bg-muted-red text-white font-bold rounded-full shadow-lg transform transition duration-300 ease-in-out hover:scale-105">
                カードを引く (占う)
            </button>
        </div>

        <!-- 結果表示エリア -->
        <div id="result-area" class="hidden">
            <h2 class="text-2xl font-bold text-deep-brown mb-6 text-center border-b-2 border-rust-orange pb-2">
                🌟 診断結果 🌟
            </h2>
            
            <div id="cards-container" class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- カード結果がここに表示されます -->
            </div>

            <div id="message-box" class="mt-8 bg-white border border-rust-orange/50 rounded-xl p-5 shadow-inner">
                <h3 class="text-xl font-bold text-deep-brown mb-3">🔮 全体のメッセージ 🔮</h3>
                <p id="combined-message" class="text-gray-700 leading-relaxed">
                    3枚のカードから導き出された、あなたの恋の行方と、今必要とされている行動についての総合的なメッセージが表示されます。
                </p>
            </div>

            <!-- やり直すボタン -->
            <div class="text-center mt-8">
                <button id="reset-button" 
                        class="px-6 py-2 bg-gray-300 hover:bg-gray-400 text-deep-brown font-semibold rounded-full shadow-md transition duration-300">
                    もう一度占う
                </button>
            </div>
        </div>
    </div>

    <!-- JavaScript ロジック -->
    <script>
        const cardsData = [
            { name: "隠者", keyword: "内省", emoji: "🌟", message: "過去の恋で、あなたは深く考えすぎて行動をためらいました。孤独な内省は必要でしたが、行動を恐れたことが停滞を招いたのかもしれません。", action: "孤独を恐れず、一人の時間が必要です。自問自答の先に道が見えるでしょう。" },
            { name: "恋人", keyword: "選択", emoji: "💖", message: "今、あなたは決断を迫られています。関係を続けるか、手放すか。感情論だけでなく、自分自身の価値観と向き合い、結論を出す時です。", action: "大きな選択に迫られています。あなたの決断が未来を形作ります。" },
            { name: "吊るされた男", keyword: "視点の変化", emoji: "⚖️", message: "過去の状況に対して、あなたは一つの見方に固執していませんでしたか？立ち止まることで、初めて違った角度から物事を見つめ直せるのです。", action: "状況を保留し、見方を変えましょう。諦めるのではなく、視点を変えれば開ける道があります。" },
            { name: "愚者", keyword: "新しい始まり", emoji: "🚀", message: "過去の恋の失敗や、未来への不安にとらわれず、自由な心で軽やかに一歩を踏み出す準備ができています。", action: "新しい始まりの準備ができています。自由な気持ちで冒険を始めましょう。" },
            { name: "節制", keyword: "バランス", emoji: "💧", message: "過去の恋では、感情が暴走するか、あるいは逆に理性が強すぎたかもしれません。感情の波を穏やかにし、物事の中庸を探る必要があります。", action: "感情と理性のバランスを取りましょう。穏やかで持続可能な関係へと進めます。" },
            { name: "塔", keyword: "崩壊と解放", emoji: "💥", message: "過去の突然の別れやショックは、避けることのできない必然的な変化でした。古い土台を壊し、あなたを真の自由へと導くための解放です。", action: "古い関係を壊す時です。解放の先に、真の自由が待っています。" },
            { name: "太陽", keyword: "成功", emoji: "☀️", message: "過去の努力が実を結び、全てがクリアになる喜びの時が訪れます。あなたの行動は正しい方向へ導かれます。", action: "喜びと成功に満ちています。輝かしい未来が約束されています。" },
            { name: "死神", keyword: "終焉と再生", emoji: "💀", message: "過去の関係や感情に終止符を打ち、完全に生まれ変わる時です。終わりを受け入れることで、より大きな再生が始まります。", action: "手放すことで再生が始まります。完全な終わりが、新しい始まりを呼ぶでしょう。" }
        ];

        const positions = [
            { name: "過去", title: "あなたが過去の恋で向き合えなかったこと", color: "text-muted-red", bg: "bg-muted-red/10", emoji: "⏳" },
            { name: "現在", title: "現在のあなたが最も必要としている行動", color: "text-deep-brown", bg: "bg-deep-brown/10", emoji: "🎁" },
            { name: "未来", title: "あなたの恋の行方に訪れる必然的な未来", color: "text-autumn-gold", bg: "bg-autumn-gold/10", emoji: "✨" }
        ];

        document.getElementById('draw-button').addEventListener('click', drawCards);
        document.getElementById('reset-button').addEventListener('click', resetApp);

        function shuffle(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        function drawCards() {
            // シャッフルして、最初の3枚を抽出（重複なし）
            const shuffledCards = shuffle([...cardsData]);
            const drawnCards = [
                shuffledCards[0], // 過去
                shuffledCards[1], // 現在
                shuffledCards[2]  // 未来
            ];

            const container = document.getElementById('cards-container');
            container.innerHTML = '';
            
            let combinedMessageText = "【総合診断】\n\n";

            drawnCards.forEach((card, index) => {
                const position = positions[index];
                
                // カード結果のHTML生成
                const cardHtml = `
                    <div class="tarot-card p-4 rounded-lg shadow-md ${position.bg}">
                        <div class="text-xl font-bold ${position.color} mb-2 flex items-center">
                            ${position.emoji} ${position.name}：${card.emoji} ${card.name}
                        </div>
                        <p class="text-sm font-semibold text-gray-600 mb-2">${position.title}</p>
                        <p class="text-base text-gray-800 italic">
                            ${card.message}
                        </p>
                    </div>
                `;
                container.innerHTML += cardHtml;

                // 総合メッセージの構築
                combinedMessageText += `【${position.name} - ${card.name}】\n`;
                combinedMessageText += `${card.action}\n\n`;
            });

            // 総合メッセージ表示
            document.getElementById('combined-message').innerText = combinedMessageText.trim();


            // UIの切り替え
            document.getElementById('button-area').classList.add('hidden');
            document.getElementById('result-area').classList.remove('hidden');
        }

        function resetApp() {
            document.getElementById('button-area').classList.remove('hidden');
            document.getElementById('result-area').classList.add('hidden');
            document.getElementById('cards-container').innerHTML = '';
            document.getElementById('combined-message').innerText = '3枚のカードから導き出された、あなたの恋の行方と、今必要とされている行動についての総合的なメッセージが表示されます。';
        }
        
        // ページロード時にリセット状態を保証
        window.onload = resetApp;
    </script>
</body>
</html>
