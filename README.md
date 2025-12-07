# Hand Gesture Poker 🎰

## Gemini 3 Pro で Vibe Coding してみた

最近出た **Gemini 3 Pro** で「ポーカーゲーム作って」ってお願いしたら、なんかすごいの出来上がっちゃいました。

[hand-gesture-poker](https://sinjorjob.github.io/Hand-Gesture-Poker/)

<img width="1354" height="613" alt="image" src="https://github.com/user-attachments/assets/1d8c607b-6d64-4ba7-8ce7-8ff7d96ab410" />


### できたもの

- ハンドジェスチャーでカード選択できるポーカーゲーム
- MediaPipe使って手の認識
- 手をかざすと魔法陣みたいなエフェクト出る
- ジャズラウンジ風のBGM（Web Audio APIで生成）
- カード選択音とか勝敗の効果音もあり
- カイジ風テーマに切り替え可能（エスポワール号っぽいやつ）
- 戦績も保存される


### 遊び方

1. カメラへのアクセスを許可
2. 手をかざしてカードを選択（0.75秒ホバーでクリック判定）
3. 交換するカードを選んで「交換」ボタン
4. 「勝負」で結果発表

### 技術スタック

- HTML / CSS / JavaScript（バニラ）
- MediaPipe Hands（手認識）
- Web Audio API（BGM・効果音）
- Deck of Cards API（カード画像）

### デモ

GitHub Pages: [こちら](https://your-username.github.io/hand-poker-game/)

---


