# みぎわメモ

水辺に名言や残しておきたい記憶を浮かべるメモアプリ。

- `index.html` をブラウザで開けば動作します（メモは端末の localStorage に保存）。水音を使う場合は、下記の `assets/` フォルダを `index.html` と同じ場所に置いてください
- 水面は波動方程式による丸い波紋シミュレーション。タップで波紋、ダブルクリック（0.6秒以内）か「大波」ボタンで大波
- 雨の鑑賞モード（カードが1枚ずつランダムに交代表示、雨量と入れ替わり時間の調整つき）
- 今日の一枚＋記念日浮上、自動テーマ（朝・昼・夕・夜）、タグの渦、水音
- 汀リストで検索・絞り込み、JSON／テキストの書き出し・読み込み対応

## 水音（実録音）

水音は合成ではなく実録音を使います。MP3は `index.html` には埋め込まず、`assets/` に別ファイルとして置き、相対パスで読み込みます（読み込めない環境では合成音にフォールバックします）。

| ファイル | 役割 | 出典 |
|---|---|---|
| `assets/freesound_community-water-drop-85731.mp3` | 水滴・タップ音 | freesound_community「water drop」 |
| `assets/universfield-water-splash-02-352021.mp3` | 水しぶき・大波 | universfield「water splash」 |
| `assets/soul_serenity_sounds-water-noises-241049.mp3` | 水の環境音（通常時のベッド） | soul_serenity_sounds「water noises」 |
| `assets/dragon-studio-water-dripping-364450.mp3` | 水の滴り・雨の鑑賞 | dragon-studio「water dripping」 |
