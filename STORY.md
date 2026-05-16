# Day083 Story — Errand Carry Loop

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day083専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: errand_carry_loop_route
- Mechanic: route_trace
- Input/Output: listing_cards -> path_graph
- Audience Promise: 出る前に忘れ物と順番を同時に減らせる。
- Publish Hook: 寄り道先と持ち物を入れると、先に持つ物と途中で手放す物がループで見える。
- Complexity Tier: medium
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day083｜寄り道手荷物ループ
寄り道と持ち物をまとめるツールです。
