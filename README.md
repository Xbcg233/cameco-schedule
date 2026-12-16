# cameco-schedule

CAMECO LAB の「スケジュール」ウィジェットが読む公開データです。非公式。各グループ・所属事務所・forTUNE music とは関係ありません。

- `schedule.json`：=LOVE・≠ME・≒JOY の今後の予定。毎日 0:00（日本時間）に各公式サイトの公開情報から更新します。
- 出典：https://equal-love.jp/schedule ・ /news、https://not-equal-me.jp/schedule ・ /news、https://nearly-equal-joy.jp/schedule ・ /news、https://www.fortunemusic.jp/
- 最新・正確な情報は必ず公式サイトで確認してください。

## 形式

```
{"at": "更新時刻（UTC, ISO 8601）",
 "events": [{"d": "YYYY-MM-DD 初日", "end": "複数日の最終日、なければ空",
             "g": "eq ne jo（空白区切り）", "live": "グループ自身のライブの会場略称、なければ空",
             "name": "タイトル", "place": "局・会場・開始時刻・締切", "url": "公式ページ",
             "k": "event | tv | meet | release | sale"}]}
```
