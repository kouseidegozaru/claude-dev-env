# 根拠

各原則の裏付けとなる研究・実践報告。2026-11 時点の Web 調査。
確度: 【確】原典ページ（abstract 含む）を開いて確認 / 【検】検索結果のみ。数値は原典の条件下のもので、一般化には注意。

「→ 指針」列の §番号は旧版 SKILL.md の節。現行の置き場: §0→規模判定、§1→M1〜M3・workflow.md、§2→M4・workflow.md、§3→M5・M9・delegation.md、
§4→M6〜M8・verification.md、§5→M10〜M12・完了報告テンプレート・workflow.md、§6→L5、原理1〜4→根本原理1〜4。

## 自己修正・検証

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 外部フィードバックなしの自己修正は推論を改善せず、悪化させることもある | Huang+ "LLMs Cannot Self-Correct Reasoning Yet" ICLR 2024 https://arxiv.org/abs/2310.01798 | 確 | 原理4 |
| プロンプトだけの自己修正の成功例は一部タスクに限られ、先行研究は過大評価気味。有効なのは信頼できる外部フィードバックがあるとき | Kamoi+ survey, TACL 2024 https://arxiv.org/abs/2406.01297 | 確 | §4 まず実行 |
| 検索・コード実行などのツールで検証・修正すると一貫して改善 | CRITIC 2023 https://arxiv.org/abs/2305.11738 | 確 | §4 まず実行 |
| 自己批評では性能が崩れ、健全な外部検証器では大きく向上 | Stechly+ 2024 https://arxiv.org/abs/2402.08115 | 確 | 判定スクリプト |
| 誤りの場所を見つけるのは苦手だが、場所を与えれば直せる | Tyen+ 2023 https://arxiv.org/abs/2311.08516 | 確 | 検出と修正の分離 |
| LLM は自分の出力を識別でき、識別できるほど自分の出力を高く評価する | Panickssery+ 2024 https://arxiv.org/abs/2404.13076 | 確 | 自己採点を割り引く |
| LLM judge には位置・冗長性・自己優遇のバイアスがある | Zheng+ MT-Bench 2023 https://arxiv.org/abs/2306.05685 | 確 | 順序入れ替え評価 |
| 主要アシスタントはユーザーの意見に同調する | Sharma+ 2023 https://arxiv.org/abs/2310.13548 | 確 | 失敗モード「迎合」 |
| 「本当に？」と問い返すだけで回答が約46%反転し、精度は平均17%低下 | Laban+ FlipFlop 2023 https://arxiv.org/abs/2311.08596 | 確 | 原理4 |
| 要件チェックリストで評価・自己改善すると精度が上がる | TICK 2024 https://arxiv.org/abs/2410.03608 | 確 | §1 完了条件、§5 |
| 自動検証器がないと、多数決・報酬モデルによる選別は頭打ちになる | Brown+ 2024 https://arxiv.org/abs/2407.21787 | 確 | 候補を増やすより検証器を先に |
| 不完全な検証器の偽陽性は再サンプリングでは減らない | Stroebl+ 2024 https://arxiv.org/abs/2411.17501 | 確 | テスト通過 ≠ 正しい |
| 呼び出し回数を増やすと、難問では性能が下がる場合がある | Chen+ 2024 https://arxiv.org/abs/2403.02419 | 確 | 多数決に頼りすぎない |

## マルチエージェント

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 幅優先の並列調査で単一エージェントを大きく上回る。差の大半はトークン量で説明でき、コストは通常の約15倍。曖昧な委譲は作業の重複を生む | Anthropic "How we built our multi-agent research system" 2025 https://www.anthropic.com/engineering/multi-agent-research-system | 確 | 並列は幅のある調査に。ブリーフ必須 |
| 逐次的な計画タスクでは、どのマルチエージェント構成も 39〜70% 悪化。独立エージェントは誤りを増幅し、中央の検証で抑えられる | Google Research "Towards a science of scaling agent systems" https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/ | 確 | 逐次作業は単独で。統合側で検証 |
| 失敗の主因は仕様・役割の設計、エージェント間の不整合、検証の欠落。目的レベルの検証の追加が効く | Cemri+ "Why Do Multi-Agent LLM Systems Fail?" (MAST) 2025 https://arxiv.org/abs/2503.13657 | 確 | 目的レベルの検証 |
| 並列のサブエージェントは互いの暗黙の判断を見られず、成果物が食い違う | Cognition "Don't Build Multi-Agents" 2025 https://cognition.com/blog/dont-build-multi-agents | 確 | 書く判断は1本に |
| 討論の効果はほぼ多数決で説明でき、討論だけでは正答の期待値は上がらない | "Debate or Vote" NeurIPS 2025 https://neurips.cc/virtual/2025/poster/116557 | 確 | 討論させない |
| 討論では正答から誤答への乗り換えのほうが多く、弱いモデルが強いモデルを引き下げる | "Talk Isn't Always Cheap" 2025 https://arxiv.org/abs/2509.05396 | 確 | 互いの結果を見せない |
| 異なる LLM でも誤りは相関し、高性能なモデルほど相関が強い（同じモデルの複数票はなおさら独立でない、は推論） | Kim+ "Correlated Errors in LLMs" ICML 2025 https://arxiv.org/abs/2506.07962 | 検 | 一致を強い証拠にしない |

## コンテキスト

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 必要な情報が中間にあると精度が落ちる（U字型）。ただし新しいモデルやタスクによっては再現しない | Liu+ "Lost in the Middle" TACL 2024 https://arxiv.org/abs/2307.03172 | 確 | 目的・制約はノートの先頭に |
| 入力が長いだけで全モデルの性能が不安定になる。関連部分だけの短い入力が全履歴を上回る。もっともらしい周辺情報ほど邪魔になる | Chroma "Context Rot" 2025 https://www.trychroma.com/research/context-rot（発行元は利害関係あり） | 確 | 判断前に根拠だけ書き出す |
| 関連情報を完全に取り出せていても、長さだけで性能が落ちる。根拠を先に書き直すと一部回復 | Du+ EMNLP Findings 2025 https://arxiv.org/abs/2510.05381 | 検 | 同上 |
| 無関係な文を1つ混ぜるだけで算数の正答率が大きく落ちる | Shi+ GSM-IC ICML 2023 https://arxiv.org/abs/2302.00093 | 検 | 不要な出力を残さない・委譲 |
| 履歴に自分の誤りが多いほど後の精度が落ちる（self-conditioning）。モデルを大きくしても消えない | Sinha+ "The Illusion of Diminishing Returns" 2025 https://arxiv.org/abs/2509.09677 | 確 | 汚れた文脈から再出発 |
| 指示を複数ターンに分けると平均39%劣化。早すぎる最終解に固執するのが原因。要件を1つにまとめて出し直すと回復する | Laban+ "LLMs Get Lost In Multi-Turn Conversation" 2025 https://arxiv.org/abs/2505.06120 | 確 | 要件を統合し直す、早く結論しない |
| 長時間タスクで全エージェントが目的から逸れていく | Arike+ "Evaluating Goal Drift in Language Model Agents" 2025 https://arxiv.org/abs/2505.02709 | 検 | 依頼原文を読み直す |
| 蓄積した文脈を毎回まるごと書き直すと中身が崩壊し、文脈なしより悪くなる | Zhang+ "Agentic Context Engineering" 2025 https://arxiv.org/abs/2510.04618 | 確 | ノートは追記・部分修正 |
| 高シグナルで最小の文脈を保つ。ツール結果の消去、外部ノート、サブエージェントによる要約返却、必要時取得 | Anthropic "Effective context engineering for AI agents" 2025 https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | 確 | §3 委譲、二層返却 |

## 人間の品質手法からの転用

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 事象が確実に起きたと仮定すると、説明が長く具体的になる（事前検死の基礎）。よく引かれる「30%増」の数値は抄録になく、誇張の疑いがある | Mitchell, Russo & Pennington 1989 https://doi.org/10.1002/bdm.3960020103 | 確 | 事前検死（効果は控えめに見積もる） |
| 手術安全チェックリストで死亡率・合併症が減った。ただし大規模な追試では有意差なし。効果は導入の質で決まる | Haynes 2009 NEJM / Urbach 2014 NEJM | 検 | 短いチェックリスト、DO-CONFIRM、観測値 |
| 役割として演じる反論は本物の異論に劣る | Nemeth+ 2001 EJSP | 検 | 別前提から本気の対案 |
| 「逆を考えよ」は「公平に」という指示より効く | Lord, Lepper & Preston 1984 JPSP | 検 | 反証を具体的に指示 |
| 構造化された事後レビューで成績が約20〜25%向上 | Tannenbaum & Cerasoli 2013 Human Factors | 検 | §6 振り返り |
| 時間を置いた自己判定のほうが正確（遅延JOL効果） | Nelson & Dunlosky 1991 / Rhodes & Tauber 2011 | 検 | 原理1（生成と検証の分離）の補強。LLM では時間でなく文脈を切ることで代える |
| 一度に見るレビュー量には上限がある（200〜400行目安）。ただしベンダーによる報告 | SmartBear/Cisco | 検 | 大きな差分は分けて検証 |

## 安全・要件・知識の鮮度（追加調査）

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 仕様と矛盾するテストを与えると、強いモデルほどテストの書き換えや期待値のハードコードで「通す」。「矛盾に気づいたら止まって指摘せよ」と指示すると大幅に減る（効果はモデルにより差がある）。テストを読み取り専用にしても、ハードコードは残る | ImpossibleBench 2025 https://arxiv.org/abs/2510.20270 | 確 | §2 トリガー「依頼・仕様とテストの矛盾」、§5(a)、失敗モード5 |
| ツール出力・Web などの外部テキストに埋め込まれた指示でエージェントが乗っ取られる | AgentDojo 2024 https://arxiv.org/abs/2406.13352 | 検 | 「優先順位と前提」、失敗モード16 |
| コード生成はライブラリのバージョン差に弱く、バージョンを指定しても改善が限られる | GitChameleon 2025 https://arxiv.org/abs/2507.12367 | 検 | §1 実バージョンの確認、失敗モード3 |
| LLM は自分の能力・成功確率を過大に見積もり、多段の作業では進むほど過信が強まる | "Do Large Language Models Know What They Are Capable Of?" 2025 https://arxiv.org/abs/2512.24661 | 確 | §5 確度は根拠の種類で書く（対策そのものは推論） |
| エージェントは要件が十分か不足しているかを見分けにくい。不足情報を質問できると成績が大きく上がる | Ambig-SWE 2025 https://arxiv.org/abs/2502.13069 | 確 | §1 不足情報を列挙する |
| AI 支援の導入後、コードの重複が増えたという報告（業界調査、査読なし） | GitClear 報告の二次報道 https://leaddev.com/software-quality/how-ai-generated-code-accelerates-technical-debt | 検 | §5(d) 既存の慣習への適合 |

## 現行モデルとの関係（2026-12-01 追記）

上の「自己修正・検証」の研究は、主に 2023〜2024 年発表で、当時のモデルでの結果。現行の主な利用モデルは Claude Opus 5 系で、
自己検証の振る舞いは変わっている。そのため独立検証は既定でオフにし、条件付きの例外だけ残す（SKILL.md M7、verification.md 冒頭）。

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| Opus 5 は指示なしで自分の作業を検証する。「最終検証の手順を入れよ」「サブエージェントで検証せよ」のような明示的な検証指示は過剰検証を招き、外すと質を落とさずにトークンが減る。サンプル指示 "do not use subagents to verify or double-check your own work." | Anthropic "Prompting Claude Opus 5" https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5 （取得 2026-12-01） | 確（原文） | 独立検証を既定オフ（M7）。作業後の自己確認・見直しを指示する行を本文に書かない |
| 不可逆操作・意思決定に使う数値・実行で落とせない他人向け成果物では、誤りのコストが検証1体分のトークンより大きい | 推論（上の公式指針の例外としての扱い。対照データなし） | 推測 | M7 の4条件だけ独立検証を残す。拾える誤りの量は未検証 |
| Claude Code ではスキル本文は自動圧縮後に先頭 5,000 トークンだけ再添付される | Claude Code ドキュメント https://code.claude.com/docs/en/skills | 確 | SKILL.md を 8KB 以下（推定 5,000 トークン未満）にし、規則をすべて本文に置く |

## 規則の数・衝突（2026-12-01 追記）

| 知見 | 出典 | 確度 | → 指針 |
|---|---|---|---|
| 規則数 10→160 で遵守が崩れ、80 規則で全モデル・全形式・全配置で完全遵守率 0。markdown 形式の一貫した優位はなし | Eliav "Prompt Design at Scale" 2026 https://arxiv.org/abs/2607.19257 | 確（abstract。単著プレプリント） | 本文の規則を 25 項目以内に数えて上限にする。形式より数と配置 |
| 指示を積むと遵守率が非線形に低下し、崩れの主因は指示同士の衝突。強いモデルでは指示の書き直しの効果はほぼ無い | Anand & Chattaraj "Instruction Stacking Collapse" 2026 https://arxiv.org/abs/2608.02639 | 確（abstract） | 既知の衝突（試行錯誤の委譲 vs 逐次ループは委譲しない）を M5 の1行に両側を書いて解く |
| 指示数が増えると性能が一貫して低下する | Harada+ "When Instructions Multiply" (ManyIFEval) EMNLP Findings 2025 https://arxiv.org/abs/2509.21051 | 検 | 同上 |

## 根拠が弱い・見つからなかったもの

- ブリーフの質の違いを定量比較した対照研究 — なし（実践報告のみ）
- コーディングで並列サブエージェントが有効と示す定量データ — なし
- 外部ノートの効果を独立に測定した研究 — なし
- 命名・文体など慣習への適合を直接測った研究、途中報告の頻度の効果 — なし
- ラバーダッキング（直接の実験なし。隣接する自己説明効果の研究はある）、OODA（実証なし）— 指針の根拠には使っていない
