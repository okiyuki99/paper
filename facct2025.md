# FAccT 2025 論文メモ：データ × 公平性 × コミュニケーション

FAccT 2025（2025年6月23〜26日、アテネ）の論文から、次の関心に近い22本を選んで概要をまとめました。[FAccT 2026版](facct2026.md)、[CHI 2025版](chi2025.md)と同じ形式です。

- データやAIの情報を正確に伝え、理解や行動につなげるには、どう開示・説明すればよいか
- 公開したデータや指標が、特定の地域や人に害を与えないか。それをどう評価し、デザインや対話でどう減らせるか
- データが「役立つ・行動が変わる・考えさせられる」に至るまでの距離を、どう縮めるか

FAccTは公平性・説明責任・透明性を扱う会議です。CHI 2025版と比べると可視化そのものの研究は少なく、「誰にとって有害か」を扱う論文が多くなっています。

## 会議の概要

| 項目 | FAccT 2025 | 参考：前年 |
|---|---|---|
| 論文の投稿数 | 812本 | 725本 |
| 採択数 | 218本 | |
| 採択率 | 26.8% | 24.1% |
| 書類の不備などによる査読前の不採択 | 48本 | |
| 受賞 | 🏆 Best Paper 3本、🏅 Honorable Mention 3本 | |
| 論文セッション | 36 | |

- 投稿は前年から12%増えた。
- 採択218本のうち、論文集に本文が載ったのは206本、要旨だけが載ったのは11本で、1本は取り下げられた。公式プログラムの掲載は217本。
- 査読者の意見がまとまらなかった150本は、プログラム委員長が査読や議論を詳しく確認した。

出典：[査読の振り返り](https://facct-blog.github.io/2025-06-26/review-process)（公式ブログ）、[受賞論文](https://facctconference.org/2025/awards.html)、[公式プログラム](https://programs.sigchi.org/facct/2025)

### 公式の投稿トラック

FAccTにも「リサーチトラック」「アプリケーショントラック」という分け方はありません。公式の募集は発表の形式ごとに分かれています。

| トラック | 内容 | 採択 |
|---|---|---:|
| Papers | 論文 | 218 |
| CRAFT | 批評や実験を重視する参加型の企画 | 18 |
| Tutorials | 講習 | 20 |
| Socials | 関心や立場を共有する人の交流会 | 19 |
| Doctoral Colloquium | 博士課程の学生向けの集まり | 未確認 |

採択数は、論文が公式発表、ほかは公式プログラムの掲載数です。論文以外の投稿数と採択率については、公式の発表を見つけられませんでした。

論文の著者は、本文を論文集に載せるArchivalと、要旨だけを載せるNon-archivalのどちらかを選びます。

出典：[論文の募集要項](https://facctconference.org/2025/cfp.html)、[公式プログラム](https://programs.sigchi.org/facct/2025)

### 論文の公式分野（focus area）

論文は、投稿時に著者が6つの分野から1つ以上を選びます。

| 分野 | 日本語の参考訳 |
|---|---|
| Evaluations and evaluation practices | 評価とその実践 |
| Experiences and interactions | 体験とやりとり |
| Power and practice | 権力と実践 |
| System development and deployment | システムの開発と導入 |
| Law and policy | 法と政策 |
| Normative foundations and implications | 規範的な基礎と含意 |

投稿の半数以上がEvaluations and evaluation practicesを選んでいました。分野ごとの投稿数と採択数、各論文が選んだ分野は公開情報で確認できなかったため、分野ごとの採択率と、このメモの22本の分野はわかりません。

出典：[分野の説明](https://facctconference.org/2025/focusareas.html)、[査読の振り返り](https://facct-blog.github.io/2025-06-26/review-process)

### 論文セッション

<details>
<summary>公式プログラムの36セッションを開く（アルファベット順）</summary>

かっこ内はこのメモで紹介した論文です。

- AI Regulation
- Audit and Evaluation Approaches（[2](#p2)）
- Audits 1（[14](#p14)、[15](#p15)、[21](#p21)）
- Audits 2（[7](#p7)、[13](#p13)）
- Bias Across Languages
- Considerations in AI Alignment and AI Safety
- Considerations in AI Design and Development
- Ethics, Design, and AI
- Evaluating Data（[8](#p8)、[9](#p9)、[10](#p10)）
- Evaluating Explainable AI（[4](#p4)）
- Evaluating Generative AI 1
- Evaluating Generative AI 2
- Evaluating Generative AI 3
- FAccT in the Law
- Fair Pricing, Fair Routing, and Games（[16](#p16)）
- Fairness Metrics and Technical Approaches 1
- Fairness Metrics and Technical Approaches 2
- Fairness Metrics and Technical Approaches 3
- Group Behaviors and User Experiences（[18](#p18)）
- Human-AI Collaboration
- Human-Centered Evaluations of AI
- Images and Faces
- Meta Research and Critiques（[11](#p11)）
- Normative Challenges to AI
- Normative Questions in Fair ML
- Participatory AI（[12](#p12)、[17](#p17)）
- Participatory and Co-Design
- Platforms and Content Moderation（[3](#p3)）
- Public AI / Open AI（[1](#p1)）
- Public Perceptions of AI
- Responsible AI in Practice 1（[22](#p22)）
- Responsible AI in Practice 2
- Responsible System Development（[20](#p20)）
- Surveillance, Emotion, and Conversational Technology
- Trust and Technology（[5](#p5)、[6](#p6)、[19](#p19)）
- What People Need from AI

</details>

## 22本を通して見えること

1. **数字の変化は現実の変化とは限らない。** 分類の変更だけで排出が減ったように見え（[1](#p1)）、人種の記録の遅れで格差が違って見える（[7](#p7)）。値と一緒に、定義がいつ変わったか、どこまで記録されているかを伝えたい。
2. **「見えていない」と「問題がない」は違う。** 衛星画像は被害を少なく見積もり（[8](#p8)）、街並み画像のカバー率は空白の偏りを隠す（[9](#p9)）。監査研究も英語と欧米に集中している（[11](#p11)）。
3. **基準を満たしても、人にとって良くなるとは限らない。** 広告の偏りの指標は改善したが、届く人は減った（[13](#p13)）。採用AIの監査は公表されても、判断に必要な情報が欠けていた（[2](#p2)）。
4. **開示や説明だけでは、人は確かめられない。** 出典付きのAI回答では、出典を見る範囲が狭まった（[3](#p3)）。AIの説明を見ても差別は見抜きにくく（[4](#p4)）、説明が受け手に確かめる負担を移すこともある（[19](#p19)）。
5. **正しい予測と良い結果の間には、人と制度の仕事がある。** 正確な中退予測でも、卒業が増えたとは言えなかった（[15](#p15)）。一方、当事者が問いを決めた分析（[16](#p16)）や、両側の同意を条件にした対話（[20](#p20)）では、データが交渉や要求の言葉になった。

## 最初に読むなら

- **公開データやダッシュボードの数字を正しく伝えたいとき**：[1. 分類の変更で減って見える数字](#p1) → [7. 人種の記録の遅れ](#p7)
- **地図や地域データの害に関心があるとき**：[9. 街並み画像の偏り](#p9) → [10. 街の画像と集団のプライバシー](#p10)
- **データを行動や対話につなげたいとき**：[16. 運転手によるUberの分析](#p16) → [18. 話し合いと投票をつなぐ仕組み](#p18)

## 一覧

| # | 分類 | 内容 | 受賞 |
|---|---|---|---|
| [1](#p1) | A | 数字が減って見えるのは、分類が変わっただけかもしれない |  |
| [2](#p2) | A | 採用AIの監査は公表されたが、読んでも判断しにくい | 🏅 Honorable Mention |
| [3](#p3) | A | 出典付きのAI回答は、確かめる行動を減らしうる |  |
| [4](#p4) | A | AIの説明を見ても、差別に気づけるとは限らない |  |
| [5](#p5) | A | 予測は「幅」で見せると信頼につながりやすい |  |
| [6](#p6) | A | 同じ間違いでも、いつ起きたかで信頼が変わる |  |
| [7](#p7) | B | 人種の記録が遅れると、今の医療格差を見誤る |  |
| [8](#p8) | B | 衛星画像だけでは、災害の被害を少なく見積もる |  |
| [9](#p9) | B | 街並み画像の「カバー率」は、偏りを隠す |  |
| [10](#p10) | B | 顔を隠しても、街の画像は弱い立場の集団を危険にさらす |  |
| [11](#p11) | B | AIの監査そのものが、欧米と英語に偏っている | 🏅 Honorable Mention |
| [12](#p12) | B | 地域の人と作った料理データで、AIの文化の偏りを見る | 🏅 Honorable Mention |
| [13](#p13) | B | 公平さの指標を満たしても、機会が届く人は減りうる | 🏆 Best Paper |
| [14](#p14) | B | 蔵書の多様性を数えると、何が抜け落ちるか |  |
| [15](#p15) | C | 正確な中退予測でも、卒業を増やしたとは言えなかった |  |
| [16](#p16) | C | 運転手が自分のデータを集め、報酬の変化を確かめる |  |
| [17](#p17) | C | 知られていないだけで、住民はAIについて議論できる |  |
| [18](#p18) | C | 話し合いと投票をつなぐ、3つの仕組み |  |
| [19](#p19) | C | 給付の判断をAIが説明すると、負担は減るが新しい負担も生まれる |  |
| [20](#p20) | C | 対立する人々の声から、両者が同意できる文をつくる |  |
| [21](#p21) | C | 選挙区の地図が偏っていそうな場所を、計算で探す |  |
| [22](#p22) | C | 自治体のAIの害は、買い方の時点で見落とされる |  |

分類（このメモでの整理で、会議の公式分類ではない）：A＝データやAIをどう伝えるか：開示と説明、B＝データは誰にとって有害か：指標・記録・公開、C＝データから行動・改善へ：届いた先で何が起きるか

## A. データやAIをどう伝えるか：開示と説明

公開や説明が、受け手の理解や信頼にどうつながり、どこでずれるかを扱う研究です。

<a id="p1"></a>
### 1. 数字が減って見えるのは、分類が変わっただけかもしれない

**What Remains Opaque in Transparency Initiatives: Visualizing Phantom Reductions through Devious Data Analysis**<br>
Lindsay Poirier, Juniper Huang, Casey MacGibbon<br>
[DOI](https://doi.org/10.1145/3715275.3732114) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final667-acmpaginated.pdf)

- **問い**：政府の公開データで見える「改善」は、現実の変化なのか、報告する側の分類の変更なのか。
- **方法**：米国の3つの公開データ（工場の有害物質排出、製薬企業から医師への支払い、ニューヨーク市警の職務質問）を分析。ある区分が急に減り、別の区分が同じだけ増えた箇所を探し、報告した企業にも問い合わせた。
- **わかったこと**
  - 工場の排出データには、ある区分がゼロになった翌年に別の区分が増える例があった。30施設に問い合わせると83%は返答がなく、業務手順の変更が原因だと答えた施設もあった。
  - 職務質問の理由は、2013年まで44%の管区で毎年同じ2つが上位を占めた。その後は「特徴が一致」と「その他」が増え、2016年にはこの2つが93%の管区で上位になった。
  - 透明性のためのデータには、報告する側の裁量と判断が残る。論文は、それを探すこと自体をデータを読む技術として提案している。
- **関心とのつながり**：ダッシュボードで減少を見せるとき、分類や定義が変わった年を並べて示す必要があるとわかる。公開データを読み解く教材にもなる。
- **注意点**：分類の変更が見つかっても、意図的なごまかしとは限らない。米国の3つのデータの事例研究。

<a id="p2"></a>
### 2. 採用AIの監査は公表されたが、読んでも判断しにくい

**Auditing the Audits: Lessons for Algorithmic Accountability from Local Law 144's Bias Audits**<br>
Marissa Gerchick, Ro Encarnacion, Cole Tanigawa-Lau ほか3名<br>
[DOI](https://doi.org/10.1145/3715275.3732004) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final14-acmpaginated.pdf) ・ 🏅 Honorable Mention

- **問い**：採用に使うAIの偏り監査を義務づけたニューヨーク市の条例は、公表された監査から何を読み取れるようにしたか。
- **方法**：2024年11月初めまでに見つけた公表文書44件、116件の監査を収集し、内容と数値を分析。
- **わかったこと**
  - 監査の53%に、選ばれる割合の比が0.8を下回る集団が1つ以上あった。0.8は米国で差別の目安に使われる値。
  - 属性が不明な応募者の扱いで結果は大きく変わる。不明分の内訳によっては、比の70%が0.8を下回りうる。
  - 使い始めた日は86%、対象の職種は62%の監査で読み取れなかった。監査が見つかったのはFortune 500企業の約2%だけだった。
- **関心とのつながり**：公開を義務づけても、比べられる形式と欠けた値の説明がなければ評価に使えない。論文には10項目の改善案と、監査を集めた公開データがある。
- **注意点**：公表された監査だけの分析で、条例の対象なのに公表していない企業の数はわからない。期間も2年に満たない。

<a id="p3"></a>
### 3. 出典付きのAI回答は、確かめる行動を減らしうる

**Search Engines in the AI Era: A Qualitative Understanding to the False Promise of Factual and Verifiable Source-Cited Responses in LLM-based Search**<br>
Pranav Narayanan Venkit, Philippe Laban, Yilun Zhou ほか2名<br>
[DOI](https://doi.org/10.1145/3715275.3732089) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final493-acmpaginated.pdf)

- **問い**：出典を付けて文章で答えるAI検索を、専門知識のある人が使うと何が問題になるか。
- **方法**：21人が自分の専門分野などの質問をPerplexity、Bing Copilot、YouChatと従来の検索で試し、声に出しながら評価。
- **わかったこと**
  - 16種類の問題が見つかった。全体像の不足、都合のよい部分だけの引用、出典の少なさは、それぞれ21人中19人が挙げた。
  - 表示された出典は平均4.31件で、本文が実際に引用したのは3.00件だった。
  - 出典を見る範囲が狭まった。従来の検索では平均12件にカーソルを合わせたが、AI検索では平均2件だった。
- **関心とのつながり**：出典を付けるだけでは、確かめる行動につながらない。どの文がどの出典に基づくか、反対の見方があるかまで見せる設計が必要になる。論文には16項目の設計案がある。
- **注意点**：2024年10月時点のサービスの評価。参加者は少なく、専門知識のある人に偏る。

<a id="p4"></a>
### 4. AIの説明を見ても、差別に気づけるとは限らない

**Discrimination Exposed? On the Reliability of Explanations for Discrimination Detection**<br>
Julian Skirzynski, David Danks, Berk Ustun<br>
[DOI](https://doi.org/10.1145/3715275.3732167) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1398-acmpaginated.pdf)

- **問い**：AIが判断の理由を説明すれば、人は差別的な判断を見抜けるか。
- **方法**：126人の実験。差別の有無が正確にわかるよう作った、架空のロボットの良否を判定する課題を使った。
- **わかったこと**
  - 差別と関わる特徴が最も目立つ条件でも、参加者が「差別だ」と指摘した判断のうち正しかったのは48%だった。
  - 人が仕組みを完全に正しく理解していると仮定して計算しても、77%までしか上がらなかった。
  - 差別でない判断を差別とみなす誤りも約3割あり、属性の情報を加えても大きくは改善しなかった。
- **関心とのつながり**：理由を見せることと、公平さを評価できることは別だとわかる。説明の公開だけを、差別を防ぐ仕組みとして頼るのは危うい。
- **注意点**：架空の課題なので、人を対象にした判断では思い込みの働き方が変わりうる。

<a id="p5"></a>
### 5. 予測は「幅」で見せると信頼につながりやすい

**Missing Pieces: How Do Designs that Expose Uncertainty Longitudinally Impact Trust in AI Decision Aids? An In Situ Study of Gig Drivers**<br>
Rex Chen, Ruiyi Wang, Norman Sadeh, Fei Fang<br>
[DOI](https://doi.org/10.1145/3715275.3732050) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final261-acmpaginated.pdf)

- **問い**：配達や配車で働く人にAIが稼ぎやすい時間帯を勧めるとき、予測の不確かさをどう見せると信頼されるか。
- **方法**：米国のドライバー51人が実際の仕事で最長7日間使用。1日の見込み額、金額の幅、幅に加えて「かもしれない」といった控えめな文の付いた画面などを比べた。
- **わかったこと**
  - 金額を幅で示すと、信頼と利用が日を追って伸びる傾向があった。ただし統計的にはわずかに有意に届かなかった。
  - 控えめな文を足すと、信頼への効果は弱まった。一方、7日間続けた人の割合はこの条件が最も高かった（12人中11人）。
  - 最初に「正確そうだ」と感じたかどうかが、その後の信頼を左右した。
- **関心とのつながり**：不確かさは言葉でぼかすより、仕事の計画に使える形で示すほうがよい可能性がある。予測を伝えるダッシュボードの設計に近い。
- **注意点**：7日間を終えたのは51人中34人で、条件ごとの人数は少ない。効果の大きさは断定できない。

<a id="p6"></a>
### 6. 同じ間違いでも、いつ起きたかで信頼が変わる

**How Misclassification Severity and Timing Influence User Trust in AI Image Classification: User Perceptions of High- and Low-Stakes Contexts**<br>
Alicia Freel, Sabid Bin Habib Pias, Selma Sabanovic, Apu Kapadia<br>
[DOI](https://doi.org/10.1145/3715275.3732187) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1755-acmpaginated.pdf)

- **問い**：AIの間違いが起きる時期と深刻さは、利用者の信頼にどう影響するか。
- **方法**：364人の実験。軍事とSNSの画像を分類するAIを想定し、間違いの時期（最初、最後、ばらばら、なし）と深刻さを変えて比べた。
- **わかったこと**
  - 信頼は正確さだけでは決まらず、間違いの時期と深刻さで変わった。
  - 終わり近くの深刻な間違いが、最も信頼を下げた。早い段階の間違いや軽い間違いは許されやすかった。
  - 良い結果で終わるように並べれば、性能を変えずに信頼を高められる。著者はこれを、信頼を不当に膨らませる設計として警告している。
- **関心とのつながり**：結果を見せる順番も伝え方の一部だとわかる。信頼された度合いだけで、伝え方の良し悪しを測るのは危うい。
- **注意点**：想定場面への回答で、実際にAIに従ったかは測っていない。効果は大きくない。

## B. データは誰にとって有害か：指標・記録・公開

記録の遅れ、画像の偏り、指標の決め方が、誰を見えなくし、誰を危険にさらすのかを扱う研究です。

<a id="p7"></a>
### 7. 人種の記録が遅れると、今の医療格差を見誤る

**Bias Delayed is Bias Denied? Assessing the Effect of Reporting Delays on Disparity Assessments**<br>
Jennah Gosciak, Aparna Balagopalan, Derek Ouyang ほか3名<br>
[DOI](https://doi.org/10.1145/3715275.3732123) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final825-acmpaginated.pdf)

- **問い**：患者の人種が後から記録されると、その時点での格差の評価はどれほどずれるか。
- **方法**：米国50州の一次医療の患者500万人以上の記録を分析。人種がいつ記録されたかをたどり、当時のデータと後から補われたデータで結果を比べた。
- **わかったこと**
  - 73%を超える患者で、人種の記録に遅れがあった。半数以上は60日以上遅れていた。
  - 診療所の単位で見ると、病気の割合が10ポイント以上ずれることも珍しくなかった。
  - 名前と住所から人種を推定する一般的な方法では、このずれを十分に直せなかった。
- **関心とのつながり**：後から埋まったデータで評価すると、当時は見えなかった問題に気づけない。ダッシュボードには、値だけでなく「今の時点でどこまで記録されているか」も必要になる。
- **注意点**：参加している診療所の記録に限られる。人種が最後まで記録されない患者の影響は別に考える必要がある。

<a id="p8"></a>
### 8. 衛星画像だけでは、災害の被害を少なく見積もる

**Now you see it, Now you don't: Damage Label Agreement in Drone & Satellite Post-Disaster Imagery**<br>
Thomas Manzini, Priyankari Perali, Jayesh Tripathi, Robin Murphy<br>
[DOI](https://doi.org/10.1145/3715275.3732135) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final963-acmpaginated.pdf)

- **問い**：同じ建物の被害を衛星画像とドローン画像で判定すると、結果は一致するか。
- **方法**：米国の3つのハリケーンで被災した建物15,814棟について、両方の画像から付けられた被害の判定を比較。
- **わかったこと**
  - 29.02%の建物で判定が食い違った。
  - 衛星画像からの判定はドローン画像に比べて被害を少なくとも20.43%少なく見積もっていた。
  - 片方の判定だけで学習したAIは実際と違う被害の分布を示し、支援の判断を誤らせる恐れがある。
- **関心とのつながり**：被災地図が示す「被害が少ない地域」は、見えていないだけかもしれない。論文には、信頼性と意思決定者への透明性を高める4つの提案がある。
- **注意点**：現地で確かめた正解はなく、ドローンの判定が正しいとも言い切れない。米国のハリケーンに限られる。

<a id="p9"></a>
### 9. 街並み画像の「カバー率」は、偏りを隠す

**Artifacts of Idiosyncracy in Global Street View Data**<br>
Tim Alpherts, Sennay Ghebreab, Nanne van Noord<br>
[DOI](https://doi.org/10.1145/3715275.3732029) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final141-acmpaginated.pdf)

- **問い**：街並み画像のデータは都市の中のどこを写し、どこを写していないか。
- **方法**：28都市で、Google Street Viewと市民投稿型のMapillaryの分布を分析。アムステルダムでは、撮影に関わる6人にも聞き取りをした。
- **わかったこと**
  - 道路の何%を写しているかと、画像が都市の中で均等に散らばっているかには、相関がなかった。
  - 偏りは都市ごとに違い、人口や面積など1つの基準では説明できなかった。
  - 撮影の順番には渋滞や天気、運転する人の判断、市の方針が影響していた。
- **関心とのつながり**：カバー率だけを示すと、写っていない地域が見えなくなる。地域データを公開するとき、集め方と空白の場所を地図で伝える根拠になる。
- **注意点**：聞き取りは1都市の6人で、運転する本人は含まない。偏りが下流のAIに与える害は直接測っていない。

<a id="p10"></a>
### 10. 顔を隠しても、街の画像は弱い立場の集団を危険にさらす

**Privacy of Groups in Dense Street Imagery**<br>
Matt Franchi, Hauke Sandhaus, Madiha Zahrah Choksi ほか3名<br>
[DOI](https://doi.org/10.1145/3715275.3732185) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1678-acmpaginated.pdf)

- **問い**：車載カメラで街を大量に撮影した画像は、顔やナンバープレートを隠せば安全か。
- **方法**：プライバシーの理論で画像の流れを整理し、ニューヨークの車載カメラ画像から屋台の場所を推定できるかを実際に試した。
- **わかったこと**
  - 公開されているAIで画像から屋台を探すと、過去の違反の記録から最も近い検出までの距離は、中央値で127フィート（約39m）だった。
  - 屋台で働く人の多くは移民で、許可のない人も多い。個人が特定されなくても、集団として監視や取り締まりの対象になりうる。
  - 著者は、集団を推測できる手がかりへの対策と、画像を誰に何の目的で渡すかの制限を求めている。
- **関心とのつながり**：個人を匿名にすれば公開してよい、とは言えない例。公開前に「どの集団の居場所がわかるか」を点検する必要がある。
- **注意点**：危険を示すための試行で、精度の高い検出を目指したものではない。実際に取り締まりに使われた事例の調査ではない。

<a id="p11"></a>
### 11. AIの監査そのものが、欧米と英語に偏っている

**WEIRD Audits? Research Trends, Linguistic and Geographical Disparities in the Algorithm Audits of Online Platforms - A Systematic Literature Review**<br>
Aleksandra Urman, Mykola Makhortykh, Aniko Hannak<br>
[DOI](https://doi.org/10.1145/3715275.3732026) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final138-acmpaginated.pdf) ・ 🏅 Honorable Mention

- **問い**：検索や推薦などのAIを外から調べる監査研究は、どの国、言語、集団を対象にしてきたか。
- **方法**：監査研究176件を集め、対象のサービス、国、言語、集団の属性などを分類。
- **わかったこと**
  - 132件（75%）が英語のデータを扱っていた。著者の所属は米国が最も多く、96件（55%）だった。
  - 欧米以外のサービスとして対象になったのは、Baidu、Douyin、Alibaba、Yandexだけだった。
  - 人種を扱った17件のうち11件は米国だけを対象にしていた。性別も男女の2つに分けるなど単純な扱いが多かった。
- **関心とのつながり**：問題が報告されていない地域は、安全なのではなく、調べられていないだけかもしれない。評価の空白も示す必要がある。
- **注意点**：英語の検索語と論文データベース1つを使っており、英語以外で発表された監査は漏れやすい。

<a id="p12"></a>
### 12. 地域の人と作った料理データで、AIの文化の偏りを見る

**The World Wide recipe: A community-centred framework for fine-grained data collection and regional bias operationalisation**<br>
Jabez Magomere, Shu Ishida, Tejumade Afonja ほか11名<br>
[DOI](https://doi.org/10.1145/3715275.3732019) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final100-acmpaginated.pdf) ・ 🏅 Honorable Mention

- **問い**：画像を作るAIは世界の料理をその土地の人が納得できるように描けるか。
- **方法**：地域の人に呼びかけ、765の料理を131の現地語の名前とともに収集。アフリカ5か国と米国の料理をAIに描かせ、各地の人が評価した。
- **わかったこと**
  - 米国の料理では、多くのモデルでほぼすべての画像が食べ物として認められた。アルジェリアの料理では、DALL-E 2で73%、Stable Diffusionで42%にとどまった。
  - アフリカの料理では、違う料理になる、別々の料理が同じに見える、見た人が不快に感じるといった問題があった。
  - 通信の遅い携帯電話でも参加できる仕組みにし、約62%が携帯電話から参加した。
- **関心とのつながり**：データにない文化は存在しないか、ゆがんで見える。当事者を情報の提供者ではなく専門家として迎える集め方の参考になる。
- **注意点**：料理の数は少なく、世界を代表しない。画像の作成には英語の決まった指示文を使った。

<a id="p13"></a>
### 13. 公平さの指標を満たしても、機会が届く人は減りうる

**External Evaluation of Discrimination Mitigation Efforts in Meta's Ad Delivery**<br>
Basileal Imana, Zeyu Shen, John Heidemann, Aleksandra Korolova<br>
[DOI](https://doi.org/10.1145/3715275.3732170) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1433-acmpaginated.pdf) ・ 🏆 Best Paper

- **問い**：Metaが米国司法省との和解で導入した、広告配信の偏りを減らす仕組みは、目的どおり働いているか。
- **方法**：和解で決められた指標の弱点を分析し、広告主として実際の広告を出して、仕組みの有無で配信を比べた。
- **わかったこと**
  - 仕組みを使うと、人種による配信の偏りは18回の実験すべてで基準の10%未満になった。
  - 一方で広告が届く人数は平均9.82%減り、1人に届ける費用は平均12.02%増えた。指標は届いた人数ではなく表示回数を数えるため、この変化が表れない。
  - 予算を集団ごとに等分する単純な方法のほうが、どの集団にも多く届き、費用も下がった。
- **関心とのつながり**：指標の合格と、人にとっての改善は別だとわかる。公平性の指標には「全体が悪くなって差が縮んだだけではないか」を確かめる値も並べたい。
- **注意点**：外部から見える範囲の実験で、広告の種類や地域は限られる。予算を等分する方法がどんな場合も配信を均等にするわけではない。

<a id="p14"></a>
### 14. 蔵書の多様性を数えると、何が抜け落ちるか

**Algorithms in the Stacks: Investigating automated, for-profit diversity audits in public libraries**<br>
Melanie Walsh, Connor Rey, Chang Ge ほか2名<br>
[DOI](https://doi.org/10.1145/3715275.3732140) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1009-acmpaginated.pdf)

- **問い**：図書館の蔵書の多様性を自動で数える業者の監査は、司書にどう使われ、何を変えているか。
- **方法**：米国の図書館員99人へのアンケート、14人への聞き取り、購入記録の分析。
- **わかったこと**
  - 時間や人手が足りない中で、業者の監査は便利な手段として受け入れられていた。
  - 複雑なアイデンティティは決まった分類に単純化され、その根拠となるデータも見えにくかった。
  - 地域が必要とする本を反映しにくく、図書館の業者への依存も強めていた。
- **関心とのつながり**：善意の指標でも、数えやすいものだけが「多様性」になる危険がある。数値を、地域の人との対話の出発点として使う設計が考えられる。
- **注意点**：米国の図書館が対象。監査の後、蔵書や利用者がどう変わったかは測っていない。

## C. データから行動・改善へ：届いた先で何が起きるか

予測や公開データが、支援、交渉、対話、政策の点検につながるまでを扱う研究です。

<a id="p15"></a>
### 15. 正確な中退予測でも、卒業を増やしたとは言えなかった

**Difficult Lessons on Social Prediction from Wisconsin Public Schools**<br>
Juan Perdomo, Tolani Britton, Moritz Hardt, Rediet Abebe<br>
[DOI](https://doi.org/10.1145/3715275.3732175) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1537-acmpaginated.pdf)

- **問い**：中退しそうな生徒を予測して学校に知らせる仕組みは、生徒の卒業を増やすか。
- **方法**：米ウィスコンシン州で約10年使われた仕組みを、20万人以上の生徒の記録で評価。危険度の区分の境目にいる生徒どうしを比べた。
- **わかったこと**
  - 予測はよく当たっていた。低リスクの生徒は約97%、高リスクの生徒は70%弱が予定どおり卒業した。
  - 高リスクと知らせた効果は、卒業率5ポイントの上昇と推定された。ただし95%信頼区間は−2から12ポイントで、効果がない可能性も残る。
  - 学校や学区の情報だけの予測も、個人の情報を使う予測とほぼ同じ精度だった。著者は、環境への支援のほうが有望だと論じている。
- **関心とのつながり**：正しい予測を届けることと、結果が良くなることの距離を示す。個人に危険度を付けずに、支援が足りない学校を示す設計も考えられる。
- **注意点**：効果の推定は区分の境目にいる生徒のもの。学校が通知を受けて何をしたかは、データから十分にはわからない。

<a id="p16"></a>
### 16. 運転手が自分のデータを集め、報酬の変化を確かめる

**Not Even Nice Work If You Can Get It; A Longitudinal Study of Uber's Algorithmic Pay and Pricing**<br>
Reuben Binns, Jake Stein, Siddhartha Datta ほか2名<br>
[DOI](https://doi.org/10.1145/3715275.3732099) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final563-acmpaginated.pdf)

- **問い**：Uberが料金と報酬の決め方を変えた後、英国の運転手の収入と働き方はどう変わったか。
- **方法**：258人の運転手が法律上の権利を使って取り寄せた、150万回分の乗車記録を分析。何を調べるかは運転手や支援団体と決めた。
- **わかったこと**
  - 会社の取り分の中央値は25%から29%に増え、一部の乗車では50%を超えた。
  - 比較できた114人のうち93人は、1時間あたりの収入が減った。平均は£18.52から£17.07になった。
  - 仕事を待つ時間が増え、報酬の予測も難しくなった。
- **関心とのつながり**：データが当事者の「おかしい」を検証できる証拠に変わる例。誰が問いを決め、誰がデータを持つかで、分析の役立ち方が変わる。
- **注意点**：参加者は支援団体を通じて集まった人で、英国の約10万人の運転手の代表ではない。導入の前後の比較であり、変化のすべてが新しい仕組みのせいとは限らない。

<a id="p17"></a>
### 17. 知られていないだけで、住民はAIについて議論できる

**From Margins to the Table: Charting the Potential for Public Participatory Governance of Algorithmic Decision Making**<br>
Motahhare Eslami, Sarah Fox, Hong Shen ほか4名<br>
[DOI](https://doi.org/10.1145/3715275.3732173) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final1508-acmpaginated.pdf)

- **問い**：住民は、自治体が使うアルゴリズムをどれほど知り、どのように議論に参加できるか。
- **方法**：米ピッツバーグ周辺の住民1,566人へのアンケートと、地域でのワークショップ。
- **わかったこと**
  - 自治体が使うアルゴリズムを聞いたことがある人は8%だけだった。
  - 行政の窓口などと直接関わった経験のある人は、知っている割合が2.8倍だった。
  - 身近な例で説明を受けると、住民は短い時間で仕組みを理解し、影響を具体的に批判できた。不利な立場の人ほど参加への意欲が高かった。
- **関心とのつながり**：「市民には難しい」のではなく、伝える機会がないことが壁になっている。影響を受けやすい人から先に知らせる理由にもなる。
- **注意点**：1つの地域の調査。回答者の85%は白人、半数は65歳以上で、集計では人口に合わせて補正している。

<a id="p18"></a>
### 18. 話し合いと投票をつなぐ、3つの仕組み

**Bridging Voting and Deliberation with Algorithms: Field Insights from vTaiwan and Kultur Komitee**<br>
Joshua Yang, Fynn Bachmann<br>
[DOI](https://doi.org/10.1145/3715275.3732205) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final2213-acmpaginated.pdf)

- **問い**：少人数の深い話し合いと、多くの人が参加できる投票を、どう組み合わせられるか。
- **方法**：意見に基づく班分け、参加者が調整できる予算配分、意見の地図を使う話し合いの3つを設計。スイスの市民による文化予算の配分（35人）と、台湾のvTaiwanで試した。
- **わかったこと**
  - 似た意見の班では83%が決めやすいと答え、違う意見の班では65%だった。
  - 予算の配分方法は62%が「とても公平」、23%が「やや公平」と評価した。81%が、投票と話し合いの重みを半分ずつにすることを支持した。
  - vTaiwanでは話し合いの前後で、論点ごとに30〜53%の人が立場を変えた。
- **関心とのつながり**：意見の可視化を、眺める図から、誰と話すか、何を決めるかの道具に変えている。計算の結果を参加者が動かせる点も参考になる。
- **注意点**：参加者は少なく、比較の実験ではない。立場の変化がその後も続くかは調べていない。

<a id="p19"></a>
### 19. 給付の判断をAIが説明すると、負担は減るが新しい負担も生まれる

**AI Trust Reshaping Administrative Burdens: Understanding Trust-Burden Dynamics in LLM-Assisted Benefits Systems**<br>
Jeongwon Jo, He "Albert" Zhang, Jie Cai, Nitesh Goyal<br>
[DOI](https://doi.org/10.1145/3715275.3732077) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final406-acmpaginated.pdf)

- **問い**：食料支援の判断をAIが対話で説明すると、申請する人の負担はどう変わるか。
- **方法**：米国の食料支援制度SNAPの申請経験者10人が、大規模言語モデル（LLM）の試作品を使い、聞き取りに答えた。
- **わかったこと**
  - 制度を学ぶ手間や、職員に評価される心理的な負担は、軽くなる可能性があった。
  - 一方で、質問のしかたを工夫し、答えが正しいかを確かめる新しい負担が生まれた。
  - 能力、誠実さ、思いやりへの信頼が負担の感じ方を左右した。信頼しすぎて誤った答えを受け入れる危険もある。
- **関心とのつながり**：説明を増やすことが、受け手の仕事を増やす場合もある。根拠となる規則に直接たどれるようにするなど、確かめる手間まで設計したい。
- **注意点**：オンラインの掲示板で集めた10人の探索的な研究。実際の給付の窓口で使った結果ではない。

<a id="p20"></a>
### 20. 対立する人々の声から、両者が同意できる文をつくる

**Using collective dialogues and AI to find common ground between Israeli and Palestinian peacebuilders**<br>
Andrew Konya, Luke Thorburn, Wasim Almasri ほか4名<br>
[DOI](https://doi.org/10.1145/3715275.3732022) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final117-acmpaginated.pdf)

- **問い**：AIを使った対話で、紛争のさなかにあるイスラエル人とパレスチナ人の平和活動家は、共通の要求を見つけられるか。
- **方法**：2024年4〜7月に、集団ごとの対話と合同の対話をオンラインで実施。合同の対話には約138人が参加した。AIが意見をまとめて文の案を作り、両側から支持される案を選んだ。
- **わかったこと**
  - 世界の指導者への要求などの共同声明ができ、どの文にも両側の84%以上が同意した。
  - 1位の要求は即時停戦とすべての人質の解放だった。
  - AIは大量の意見を速くまとめるのに役立ったが、翻訳の誤りや、進行が速すぎるという課題もあった。
- **関心とのつながり**：データを分断の可視化で終わらせず、両側が使える言葉に変えている。全体の平均でなく「両側から支持されるか」で選ぶ点が特徴的。
- **注意点**：参加者は平和活動に関わる人だけで、両社会の世論ではない。比較の実験でもなく、停戦などの結果につながったかは示していない。

<a id="p21"></a>
### 21. 選挙区の地図が偏っていそうな場所を、計算で探す

**Estimating the Electoral Consequences of Legislative Redistricting in France**<br>
Evripidis Bampis, Thomas Ehrhard, Bruno Escoffier ほか3名<br>
[DOI](https://doi.org/10.1145/3715275.3732111) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final633-acmpaginated.pdf)

- **問い**：フランスの選挙区の区割りは特定の政党に有利になっている可能性があるか。
- **方法**：法律の条件を満たす区割りを県ごとに多数作り、2022年の下院選挙の票を当てはめて、実際の区割りの結果と比べた。
- **わかったこと**
  - 44%の県で、実際の区割りは少なくとも1つの政党について外れ値だった。
  - 有利な県と不利な県の差は、左派連合で−11%、極右政党で+11%だった。
  - 著者はこれを不正の証拠とはせず、詳しく調べるべき県を示すものとしている。
- **関心とのつながり**：「怪しい」と決めつけず、ありえた他の地図と比べて点検の順番を決める。地域ごとの公平性を伝える方法として応用できる。
- **注意点**：区割りが変わっても投票は変わらないと仮定する。2回の投票のうち、1回目の結果だけを使っている。

<a id="p22"></a>
### 22. 自治体のAIの害は、買い方の時点で見落とされる

**Legacy Procurement Practices Shape How U.S. Cities Govern AI: Understanding Government Employees' Practices, Challenges, and Needs**<br>
Nari Johnson, Elise Silva, Harrison Leon ほか4名<br>
[DOI](https://doi.org/10.1145/3715275.3732049) / [公開版](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final258-acmpaginated.pdf)

- **問い**：米国の市はどのような手続きでAIを購入し、害をどこで点検しているか。
- **方法**：7つの市で、AIの購入に関わる職員19人に聞き取り。購入の規則や書類も確認した。
- **わかったこと**
  - 昔からの購入手続きが、どのAIを買い、誰が点検するかを左右していた。
  - 無料や安価なAIは競争入札を通らないことが多く、審査から漏れやすかった。
  - 業者が基本的な情報や導入後の性能評価を出さず、市には従わせる力が足りない場合があった。
- **関心とのつながり**：公平性の点検を、完成後の監査ではなく買う前の質問と契約に組み込む必要がある。市民への公開に何を含めるかを考える材料にもなる。
- **注意点**：紹介をたどって集めたため、参加した市は大都市に偏る。業者や住民への聞き取りは含まない。

## 次に読みたい論文（本文は未確認）

関心に近いものの、本文を読んでいない論文です。説明は公式プログラムの要旨だけに基づきます。

- ["You Cannot Sound Like GPT": Signs of language discrimination and resistance in computer science publishing](https://doi.org/10.1145/3715275.3732202) 🏆 Best Paper<br>国際会議ICLRの約8万件の査読を分析し、英語があまり話されない国の著者の文章が、より厳しく批判される偏りを示した研究。ChatGPTの登場後も変化は小さかった。
- [A Framework for Auditing Chatbots for Dialect-Based Quality-of-Service Harms](https://doi.org/10.1145/3715275.3732137) 🏆 Best Paper<br>チャットボットが方言の話し手に同じ質のサービスを返すかを、外部からでも調べられる監査の枠組み。
- [Location matching on shaky grounds: Re-evaluating algorithms for refugee allocation](https://doi.org/10.1145/3715275.3732149)<br>難民を受け入れ先の地域に割り当てる4つのツールを、公平性の面から整理した研究。経済面と社会面のどちらの統合を重視するかで、得られる効果が大きく変わった。
- [Rights Out of Sight: Data Practices and Transparency Gaps in Smart Consumer IoT Ecosystems](https://doi.org/10.1145/3715275.3732154)<br>スマート家電など43製品の通信を調べ、法律上の権利を使ってメーカーにデータの扱いを問い合わせた研究。回答は不十分なことが多かった。
- [Our Collective Voices: The Social and Technical Values of a Grassroots Chinese Stuttered Speech Dataset](https://doi.org/10.1145/3715275.3732179)<br>吃音のある中国語話者の当事者団体が、72人の声を集めて作ったデータセットの研究。音声認識の改善と、当事者の声を伝えることの両方を目指す。
- [Perils of Label Indeterminacy: A Case Study on Prediction of Neurological Recovery After Cardiac Arrest](https://doi.org/10.1145/3715275.3732070)<br>正解がわからない患者のデータをどう扱うかで、精度が同じくらいのAIでも予測が大きく変わることを、心停止後の回復予測で示した研究。
- [If Deceptive Patterns are the problem, are Fair Patterns the solution?](https://doi.org/10.1145/3715275.3732199)<br>人をだますデザインの反対は「公平なデザイン」なのかを問う論考。何が公平かは文脈で変わり、デザインだけでは解決できない問題もあると論じる。

## 選び方と確認の範囲

- [FAccT 2025公式プログラム](https://programs.sigchi.org/facct/2025)に登録された論文217本の題名と要旨をすべて読んで選んだ（プログラムに要旨がなかった1本は、公開版の本文で確認した）。関心に近いかどうかは要旨からの判断なので、本文だけに書かれた関連する内容は見落としている可能性がある。受賞は[公式サイト](https://facctconference.org/2025/awards.html)で確認した。
- 各論文は公開版の要旨、方法と結果の主要部分、考察、限界を中心に確認した。全文の精読ではないため、引用するときは原文に当たること。
- 公開版は、[公式の採択論文リスト](https://facctconference.org/2025/acceptedpapers.html)からリンクされているPDF。
- 「関心とのつながり」と「22本を通して見えること」は、このメモでの解釈であり、論文の主張そのものではない。
- 「会議の概要」の分類とセッション名は公式サイトと公式プログラムのもの。
- 作成：2026年12月29日
