# HTML 図解スタイルガイド

## 概要

HTML図解・インフォグラフィック生成時のデザイン基準。
**パターンA（ウォームベージュ・ライト）** がデフォルト標準。

---

## パターンA: ウォームベージュ・ライト【デフォルト標準】

### カラーパレット
```
ボディ背景:   #f6f5f2（温かみのある薄いベージュグレー）
ヒーロー背景: linear-gradient(160deg, #c9b99a 0%, #d4c5a8 40%, #c9b99a 100%)
ヒーロー文字: #3a2e1a（ダークウォームブラウン）/ #2d2420（強調）
カード背景:   #fff
カードボーダー: #e5e2db
ラベル:       #8a8070（くすんだウォームグレー）
サブ文字:     #9e9588
ハイライト:   #7a6c3a（ウォームゴールドブラウン）
アクセント:   #c5b98a（タンゴールド — ボーダー・デバイダー）
ノートカード:  bg #fdfcf8 / 左ボーダー #c5b98a
```

### タイポグラフィ
```css
/* 全テキスト共通 — Playfair Display は使用しない */
font-family: 'Noto Sans JP', 'Hiragino Kaku Gothic ProN', 'Segoe UI', sans-serif;
```

```html
<!-- Google Fonts 読み込み -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;600;700&display=swap" rel="stylesheet">
```

- h1: Noto Sans JP, 700, clamp(1.8rem, 5.5vw, 3rem)
- セクションタイトル: Noto Sans JP, 700, clamp(1.15rem, 3vw, 1.4rem), color #2d2a26
- ラベル: Noto Sans JP, 700, 0.7rem, letter-spacing 0.1em, color #8a8070
- 本文: Noto Sans JP, 400〜500, 0.93rem, line-height 2, color #4a4540

### ヒーローセクション
- **min-height: 70vh**（フルスクリーンにしない）
- hero-content: max-width 720px, text-align: center

### カードデザイン
```css
.card {
    background: #fff;
    border: 1px solid #e5e2db;
    border-radius: 16px;
    padding: 28px;
    transition: transform 0.3s, box-shadow 0.3s;
}
.card:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}
```

### ノートカード
```css
.note-card {
    background: #fdfcf8;
    border-left: 3px solid #c5b98a;
    border-radius: 0 14px 14px 0;
    padding: 22px 24px;
}
```

### ボタン
```css
.btn {
    background: #f0ece0; border: 1px solid #d8d2c0;
    color: #6b5f35; border-radius: 50px; padding: 7px 18px;
}
.btn:hover { background: #e8e2d2; transform: translateY(-1px); }
```

### フロー図ノード
```css
.flow-node { background: #fff; border: 1px solid #e5e2db; border-radius: 12px; }
.flow-node.highlight { background: #eae7e0; border-color: #c5b98a; }
.flow-node.problem { background: rgba(180,50,50,0.05); border-color: rgba(200,70,70,0.22); color: #8b3030; }
.flow-arrow { color: #c5b98a; }
```

### リストマーカー
```
✓ (良い)  → color: #3a6b3a（グリーン）
△ (注意)  → color: #7a6020（アンバー）
! (警告)  → color: #8b3030（レッド）
─ (中立)  → color: #c5b98a（タンゴールド）
```

---

## 共通ルール

### メタタグ（必須）
```html
<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex">
<meta name="googlebot" content="noindex, nofollow">
```

### 技術スタック
- **単一HTMLファイル**（外部CSS/JSファイル不要）
- Google Fonts CDN のみ外部依存OK
- CSS はすべて `<style>` タグ内にインライン
- JS はすべて `<script>` タグ内にインライン

### アニメーション
```css
.fade-in {
    opacity: 0; transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade-in.visible { opacity: 1; transform: translateY(0); }
```

```javascript
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) entry.target.classList.add('visible');
    });
}, { threshold: 0.08, rootMargin: '0px 0px -30px 0px' });
document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
```

### レスポンシブ
- モバイルファースト設計
- 640px 以下: パディング縮小、グリッド列数調整
- 400px 以下: 最小レイアウト
- clamp() で文字サイズをスムーズに変化

### 避けるべきスタイル
- backdrop-filter: blur() の多用
- 派手なアニメーション（bounce, pulse 等は最小限に）
- CDN への過度な依存（Tailwind CDN 等は避ける）
- Playfair Display の使用（禁止）
