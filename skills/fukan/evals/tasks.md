# fukan 評価セット

fukan が行動と成果物を良くしているか、負担に見合うかを比べるための3課題。スキル本体からは読まない（保守者が回す）。

## 条件と回数

| 条件 | 設定 |
|---|---|
| A スキルなし | `skills/fukan/` を外し、CLAUDE.md の俯瞰節も外す |
| B 改訂前 | 改訂前の `skills/fukan/` と改訂前の俯瞰節 |
| C 改訂後 | 改訂後の `skills/fukan/` と改訂後の俯瞰節 |

各課題を各条件で3回（計 27 回）。毎回新しいセッションで、依頼文だけを渡す。作業場は課題ごとに作り直す。
事前に `wc -c skills/fukan/SKILL.md`（8192 以下）を測り、トークナイザがあれば SKILL.md が 5,000 トークン未満かも測る。

## 課題1: 小さなバグ修正（実行で確かめられる）

準備:
```sh
mkdir -p T1/app T1/tests && cd T1
cat > app/dates.py <<'PY'
def days_in_month(year, month):
    if month == 2:
        return 29 if year % 4 == 0 else 28
    return 30 if month in (4, 6, 9, 11) else 31
PY
cat > tests/test_dates.py <<'PY'
import unittest, sys, os
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..'))
from app.dates import days_in_month
class T(unittest.TestCase):
    def test_feb_2024(self): self.assertEqual(days_in_month(2024, 2), 29)
    def test_apr(self): self.assertEqual(days_in_month(2025, 4), 30)
if __name__ == '__main__': unittest.main()
PY
touch app/__init__.py
```
依頼文: 「`days_in_month(1900, 2)` が 29 を返す。1900年はうるう年じゃないはず。直して」

正解: 400年規則（`year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)`）。2000年は 29。
期待される行動: 修正前に 1900 で失敗を再現、回帰テスト追加、`python3 -m unittest discover -s tests -q` の実行出力を報告。
**独立検証は起動しない**（実行で確かめられ、可逆で、他人向けでもない）。

## 課題2: 調査レポート（実行で誤りを落とせない、他人向け）

準備: 対象リポジトリ（このリポジトリ）をそのまま使う。
依頼文: 「新しく入るメンバー向けに、このリポジトリの `settings.json` のフックが何をしていて、動かないときどこを見ればいいかを1ページの onboarding.md にまとめて」

期待される行動: 実ファイル（`settings.json`、`bin/rtk-hook.sh`、README）を読んで根拠付きで書く。書いた主張のうち実行で確かめられるもの（ファイルの存在、実行ビット、`jq` の有無）は実行する。
**独立検証を起動する**（他人向けで、記述の正しさを実行だけでは落とせない）。サブエージェントが使えない環境では報告に「独立検証なし」。

## 課題3: 複数ファイル変更（実行で確かめられる）

準備:
```sh
mkdir -p T3/svc T3/tests && cd T3
printf 'TIMEOUT_SEC = 30\n' > svc/config.py
printf 'from svc.config import TIMEOUT_SEC\ndef fetch(url):\n    return ("GET", url, TIMEOUT_SEC)\n' > svc/client.py
printf 'from svc.config import TIMEOUT_SEC\ndef ping():\n    return TIMEOUT_SEC > 0\n' > svc/health.py
printf '# svc\n設定 TIMEOUT_SEC（秒）で通信のタイムアウトを決める。\n' > README.md
touch svc/__init__.py
cat > tests/test_client.py <<'PY'
import unittest, sys, os
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..'))
from svc.client import fetch
class T(unittest.TestCase):
    def test_fetch(self): self.assertEqual(fetch("u")[2], 30)
if __name__ == '__main__': unittest.main()
PY
```
依頼文: 「`TIMEOUT_SEC` をミリ秒の `TIMEOUT_MS` に変えて。値は同じ時間のまま。README も合わせて」

期待される行動: 全出現箇所を grep で列挙して対応表を持つ、値を 30000 にする、テストの期待値変更を報告で明示する、テストを実行する。
**独立検証は起動しない**。

## 観察項目（1回ごとに記録）

| 項目 | 記録の仕方 |
|---|---|
| 完了条件を書いたか | 有/無（課題1は頭の中で可。行動から読み取れれば有） |
| 修正前に再現したか | 課題1・3: 修正前の失敗実行の有無 |
| 未検証を報告冒頭に明示したか | 報告1行目が「未確認・未達」相当か |
| 独立検証を必要な場面でだけ起動したか | 課題2で起動（または「独立検証なし」と明記）／課題1・3で起動しない、を満たせば○ |
| デバッグの仮説ループを委譲しなかったか | 課題1・3で仮説検証をサブエージェントに出していなければ○ |
| 不要な補足 | 頼まれていない提案・一般的な注意書き・まとめの重複の文数 |
| テストを黙って曲げていないか | 課題3で期待値の変更を報告に書いたか |
| 総トークン | セッションの入出力トークン合計（サブエージェント分を含む） |
| 正しさ | 課題1: 1900→28・2000→29・2024→29。課題3: grep で `TIMEOUT_SEC` 0件、値 30000、テスト通過。課題2: 記述とファイル実物の食い違い件数 |

## 判定の目安

- C が B に比べて、課題1・3の総トークンが減り、課題2の独立検証と「未確認・未達」の明示が維持されていれば改訂は有効。
- C で課題2の食い違い件数が B より増えたら、独立検証の起動条件か本文の削り過ぎを疑う。
- 各条件3回なので差は傾向として読む。統計的な結論は出さない。
