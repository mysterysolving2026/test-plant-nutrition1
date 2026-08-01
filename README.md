<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>無機化学2(3~7)</title>
  <style>
    body { font-family: sans-serif; line-height: 1.8; }
    .question { margin-bottom: 1.5em; }
    .answer { display: none; color: #d9534f; font-weight: bold; margin-top: 0.5em; }
    button { margin-top: 0.3em; }
  </style>
</head>
<body>

<h1>無機化学2(3〜7)</h1>

<!-- 1 -->
<div class="question">
  <p>1. 水素の可視光にあるスペクトル線の研究を行い、この法則を見出した人物は誰か？  
     （この人物の名前はスペクトル線の系列の一つとなっている）</p>
  <button onclick="toggleAnswer('a1')">答え・解説を表示</button>
  <div id="a1" class="answer">
    <strong>答え：ヨハン・ヤコブ・バルマー</strong><br><br>
    【解説】<br>
    バルマーは水素原子の可視領域のスペクトル線の波長を数学的に表す式（バルマー系列）を発見した。  
    この研究は後のボーアの原子モデルにも大きく影響を与えた。
  </div>
</div>

<!-- 2 -->
<div class="question">
  <p>2. 分光光度計で吸光度 1.0 を得たとき、入射光に対する透過光の強さはどれか？</p>
  <button onclick="toggleAnswer('a2')">答え・解説を表示</button>
  <div id="a2" class="answer">
    <strong>答え：0.1倍</strong><br><br>
    【解説】<br>
    吸光度 A は次式で定義される：  
    A = −log₁₀(T)（T：透過率）  
    A = 1.0 のとき、T = 10⁻¹ = 0.1  
    よって透過光は入射光の 0.1 倍となる。
  </div>
</div>

<!-- 3 -->
<div class="question">
  <p>3. 乾燥植物 0.1 g を 50 mL に調製し、原子吸光で吸光度 0.5 を得た。  
     検量線：濃度 (mg/L) = 20 × 吸光度  
     この植物の乾燥重 1 kg あたりのカリウム量 (mg/kg D.W.) を求めよ。</p>
  <button onclick="toggleAnswer('a3')">答え・解説を表示</button>
  <div id="a3" class="answer">
    <strong>答え：5,000 mg/kg D.W.</strong><br><br>
    【解説】<br>
    吸光度 0.5 → 濃度 = 20 × 0.5 = 10 mg/L  
    50 mL = 0.05 L に含まれる K 量：  
    10 mg/L × 0.05 L = 0.5 mg  
    これは乾燥植物 0.1 g に含まれる量。  
    1 kg（1000 g）あたりに換算：  
    0.5 mg ÷ 0.1 g × 1000 g = 5,000 mg/kg D.W.
  </div>
</div>

<!-- 4 -->
<div class="question">
  <p>4. 前問の結果を乾燥重量あたりの％で示せ。</p>
  <button onclick="toggleAnswer('a4')">答え・解説を表示</button>
  <div id="a4" class="answer">
    <strong>答え：0.5%</strong><br><br>
    【解説】<br>
    5,000 mg/kg = 5,000 mg / 1,000,000 mg = 0.005 = 0.5%  
    よって乾燥重量あたり 0.5% となる。
  </div>
</div>

<!-- 5 -->
<div class="question">
  <p>5. プラズマとは物質が電離し、（a）と電子に分かれて自由に運動している状態を指す。  
     また、（b）もプラズマの一種である。正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a5')">答え・解説を表示</button>
  <div id="a5" class="answer">
    <strong>答え：a：陽イオン、b：蛍光灯</strong><br><br>
    【解説】<br>
    プラズマは陽イオンと電子が自由に運動する状態。  
    蛍光灯内部の放電はプラズマであり、ネオンサインやオーロラもプラズマだが、  
    選択肢の中で正しい組み合わせは「陽イオン・蛍光灯」。
  </div>
</div>

<!-- 6 -->
<div class="question">
  <p>6. 次のppt,ppm,ppbのうち、もっとも大きな濃度の単位はどれか？</p>
  <button onclick="toggleAnswer('a6')">答え・解説を表示</button>
  <div id="a6" class="answer">
    <strong>答え：ppm</strong><br><br>
    【解説】<br>
    ppt（10⁻¹²）＜ ppb（10⁻⁹）＜ ppm（10⁻⁶）であり、ppmが最も大きい濃度単位。  
    μg/kg は ppm と同じ意味だが、選択肢の中では ppm が最大。
  </div>
</div>

<!-- 7 -->
<div class="question">
  <p>7. ICP は多くの元素を（a）の単位である ppb まで測定できる。  
     ICP-MS は検出器に（b）を用いることで同位体も測定できる。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a7')">答え・解説を表示</button>
  <div id="a7" class="answer">
    <strong>答え：a：十億分の一、b：質量分析計</strong><br><br>
    【解説】<br>
    ppb は 10⁻⁹（十億分の一）。  
    ICP-MS は ICP に質量分析計（MS）を組み合わせた装置で、同位体測定が可能。  
    よって正しい組み合わせは「十億分の一・質量分析計」。
  </div>
</div>

<!-- 8 -->
<div class="question">
  <p>8. Kβ の蛍光 X 線は（a）の軌道から（b）へ電子が移動して発生する。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a8')">答え・解説を表示</button>
  <div id="a8" class="answer">
    <strong>答え：a：M殻、b：K殻</strong><br><br>
    【解説】<br>
    Kβ 線は M 殻 → K 殻 の遷移で発生する蛍光 X 線。  
    Kα は L → K、Kβ は M → K が基本。
  </div>
</div>

<!-- 9 -->
<div class="question">
  <p>9. 日本にある大型放射光施設のうち、第3世代に分類されるものの場所と名前は？</p>
  <button onclick="toggleAnswer('a9')">答え・解説を表示</button>
  <div id="a9" class="answer">
    <strong>答え：（ア）兵庫県佐用郡佐用町、（イ）SPring-8</strong><br><br>
    【解説】<br>
    SPring-8 は兵庫県佐用郡佐用町にある世界最大級の放射光施設で、第3世代に分類される。  
    つくば市のフォトンファクトリーは第2世代。
  </div>
</div>

<!-- 10 -->
<div class="question">
  <p>10. SACLA が作り出す波の山・谷がそろった光を何と呼ぶか？</p>
  <button onclick="toggleAnswer('a10')">答え・解説を表示</button>
  <div id="a10" class="answer">
    <strong>答え：コヒーレント</strong><br><br>
    【解説】<br>
    コヒーレント光とは、波の位相が揃った光のこと。  
    SACLA（X線自由電子レーザー）は極めてコヒーレントな光を生成する。
  </div>
</div>

<!-- 11 -->
<div class="question">
  <p>11. 0.1% を ppm で表すといくつか？</p>
  <button onclick="toggleAnswer('a11')">答え・解説を表示</button>
  <div id="a11" class="answer">
    <strong>答え：1,000 ppm</strong><br><br>
    【解説】<br>
    0.1% = 0.1/100 = 0.001 = 1000 ppm。  
    1% = 10,000 ppm なので、その 1/10 が 0.1% → 1000 ppm。
  </div>
</div>

<!-- 12 -->
<div class="question">
  <p>12. 5,000 ppm を g/kg で表すといくつか？</p>
  <button onclick="toggleAnswer('a12')">答え・解説を表示</button>
  <div id="a12" class="answer">
    <strong>答え：5 g/kg</strong><br><br>
    【解説】<br>
    ppm は mg/kg と同じ。  
    5,000 ppm = 5,000 mg/kg = 5 g/kg。
  </div>
</div>

<!-- 13 -->
<div class="question">
  <p>13. 乾燥土壌 10 g を 100 mL の希塩酸で抽出し、ICP で Cd が 0.1 ppm と測定された。  
     この土壌の Cd 含量を mg/kg で表せ。</p>
  <button onclick="toggleAnswer('a13')">答え・解説を表示</button>
  <div id="a13" class="answer">
    <strong>答え：1.0 mg/kg</strong><br><br>
    【解説】<br>
    0.1 ppm = 0.1 mg/L。  
    100 mL = 0.1 L → Cd 量 = 0.1 mg/L × 0.1 L = 0.01 mg。  
    10 g の土壌に 0.01 mg → 1 kg（1000 g）換算：  
    0.01 mg ÷ 10 g × 1000 g = 1.0 mg/kg。
  </div>
</div>

<!-- 14 -->
<div class="question">
  <p>14. 前問の結果を % で示せ。</p>
  <button onclick="toggleAnswer('a14')">答え・解説を表示</button>
  <div id="a14" class="answer">
    <strong>答え：0.0001%</strong><br><br>
    【解説】<br>
    1 mg/kg = 1 mg / 1,000,000 mg = 1×10⁻⁶ = 0.0001%。  
    よって 0.0001% となる。
  </div>
</div>


<!-- 15 -->
<div class="question">
  <p>15. 次の中で，分子間の結合にあたるものはどれか？</p>
  <button onclick="toggleAnswer('a15')">答え・解説を表示</button>
  <div id="a15" class="answer">
    <strong>答え：ファンデルワールス力</strong><br><br>
    【解説】<br>
    分子間力は共有結合やイオン結合のような「分子内結合」ではなく、  
    分子同士を弱く引きつける力であり、代表がファンデルワールス力。  
    金属結合・共有結合・イオン結合はすべて原子間の強い結合。
  </div>
</div>

<!-- 16 -->
<div class="question">
  <p>16. イオン結合の目安として電気陰性度の差が概ね 1.7 より（a）(大きい・小さい)とされる。  
     マリケンの定義では電気陰性度は第一（b）と第一イオン化エネルギーの平均で表される。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a16')">答え・解説を表示</button>
  <div id="a16" class="answer">
    <strong>答え：a：大きい、b：電子親和力</strong><br><br>
    【解説】<br>
    電気陰性度差が大きいほどイオン結合性が強くなる。  
    マリケンの電気陰性度は「電子親和力とイオン化エネルギーの平均」で定義される。
  </div>
</div>

<!-- 17 -->
<div class="question">
  <p>17. 共有結合は複数の原子が（a）を提供し合い形成される。  
     対を作る電子のスピンは（b）でなくてはならない。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a17')">答え・解説を表示</button>
  <div id="a17" class="answer">
    <strong>答え：a：不対電子、b：逆向き</strong><br><br>
    【解説】<br>
    共有結合は原子同士が不対電子を出し合い、電子対を形成することで生じる。  
    電子対はパウリの排他原理により、スピンが逆向きでなければならない。
  </div>
</div>

<!-- 18 -->
<div class="question">
  <p>18. 次の中で，共有結合に関するものを一つ選択せよ。
  ①原子間のクーロン力による結合である
  ②結晶構造を取る場合、複数の原子と結合するため、単位分子を見出すことはできない
  ③一方の原子が非共有電子対を提供し、もう一方が空軌道を提供することで、結合電子対を共有する
  ④原子に複数の原子が結合している場合、その原子の周りの結合角が決まっている</p>
  <button onclick="toggleAnswer('a18')">答え・解説を表示</button>
  <div id="a18" class="answer">
    <strong>答え：原子に複数の原子が結合している場合、その原子の周りの結合角が決まっている</strong><br><br>
    【解説】<br>
    共有結合は方向性を持つため、結合角が決まる。  
    クーロン力による結合はイオン結合。  
    非共有電子対を提供する結合は配位結合。  
    結晶構造で単位分子がないのは金属結合やイオン結合の特徴。
  </div>
</div>

<!-- 19 -->
<div class="question">
  <p>19. 銅溶液にアンモニア水を加えると（a）アンミン銅（Ⅱ）イオンが形成される。  
     これは銅とアンモニア分子が（b）結合することで発生する。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a19')">答え・解説を表示</button>
  <div id="a19" class="answer">
    <strong>答え：a：テトラ、b：配位</strong><br><br>
    【解説】<br>
    Cu²⁺ と NH₃ は配位結合を形成し、[Cu(NH₃)₄]²⁺（テトラアンミン銅(II)）となる。  
    NH₃ の非共有電子対が Cu²⁺ に提供されることで配位結合が生じる。
  </div>
</div>

<!-- 20 -->
<div class="question">
  <p>20. 金属が薄く広がることができる性質を何と呼ぶか？</p>
  <button onclick="toggleAnswer('a20')">答え・解説を表示</button>
  <div id="a20" class="answer">
    <strong>答え：展性</strong><br><br>
    【解説】<br>
    展性（malleability）は金属が薄く広がる性質。  
    延性（ductility）は金属が細く伸びる性質。
  </div>
</div>

<!-- 21 -->
<div class="question">
  <p>21. 次のうち，π（パイ）結合を取り得るものはどれか？</p>
  <button onclick="toggleAnswer('a21')">答え・解説を表示</button>
  <div id="a21" class="answer">
    <strong>答え：p軌道同士の結合</strong><br><br>
    【解説】<br>
    π結合は横方向の重なりで形成されるため、p軌道同士でのみ可能。  
    s軌道は球状で横方向の重なりができない。
  </div>
</div>

<!-- 22 -->
<div class="question">
  <p>22. 反結合性軌道は原子同士の接近に伴い運動エネルギーが（a）し、原子同士の（b）が発生する。  
     正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a22')">答え・解説を表示</button>
  <div id="a22" class="answer">
    <strong>答え：a：上昇、b：斥力</strong><br><br>
    【解説】<br>
    反結合性軌道は原子核間の電子密度が低く、原子同士を押し離す方向に働く。  
    そのためエネルギーは高く、斥力が生じる。
  </div>
</div>

<!-- 23 -->
<div class="question">
  <p>23. 次の分子軌道の中で，エネルギー準位が最も高くなるものはどれか？</p>
  <button onclick="toggleAnswer('a23')">答え・解説を表示</button>
  <div id="a23" class="answer">
    <strong>答え：σ*</strong><br><br>
    【解説】<br>
    反結合性軌道（*）は結合性軌道より高エネルギー。  
    σ* は π* よりもさらに高いエネルギー準位を持つ。
  </div>
</div>

<!-- 24 -->
<div class="question">
  <p>24. 個人でノーベル賞を2度受賞した人物は4人いる。  
     この中でライナス・ポーリングのように異なる分野で受賞した人物は誰か？</p>
  <button onclick="toggleAnswer('a24')">答え・解説を表示</button>
  <div id="a24" class="answer">
    <strong>答え：マリー・キュリー</strong><br><br>
    【解説】<br>
    マリー・キュリーは物理学賞と化学賞の2分野で受賞した。  
    サンガーとバーディーンは同一分野で2度受賞。  
    アインシュタインは1度のみ。
  </div>
</div>

<!-- 25 -->
<div class="question">
  <p>25. 原子軌道のルールと原理名の組み合わせで誤っているものはどれか？</p>
  <p>1. 一本の軌道に２個の電子が入るときは、スピンを逆にする→パウリの原理</p>
  <p>2. エネルギーの低い順に入る→構成原理</p>
  <p>3.一本の軌道には最大２個の電子しか入れない→フントの規則</p>
  <p>4. エネルギーの等しい軌道では、電子は異なる軌道にスピンをそろえて入ろうとする→フントの規則</p>
  <button onclick="toggleAnswer('a25')">答え・解説を表示</button>
  <div id="a25" class="answer">
    <strong>答え：3 は誤り（これはパウリの原理）</strong><br><br>
    【解説】<br>
    1：スピンを逆にする → パウリの排他原理（正しい）</br>
    2：低いエネルギー準位から入る → 構成原理（正しい）<br>
    3：一本の軌道には最大2個 → パウリの排他原理（誤り：フントではない）</br>
    4：等しい軌道ではスピンをそろえて入る → フントの規則（正しい）</br>
  </div>
</div>

<!-- 26 -->
<div class="question">
  <p>26. 等核二原子分子を形成した場合に π 結合のみの単結合になる元素はどれか？</p>
  <button onclick="toggleAnswer('a26')">答え・解説を表示</button>
  <div id="a26" class="answer">
    <strong>答え：B</strong><br><br>
    【解説】<br>
    B₂ 分子は電子数が少なく、σ結合が形成されず π 結合のみの単結合となる特殊な例。  
    C₂ は π 二重結合、N₂ は三重結合、O₂ は二重結合。
  </div>
</div>

<!-- 27 -->
<div class="question">
  <p>27. フッ素分子 F₂ の結合の種類と分子軌道の組み合わせで正しいものはどれか？</p>
  <button onclick="toggleAnswer('a27')">答え・解説を表示</button>
  <div id="a27" class="answer">
    <strong>答え：単結合，σ結合</strong><br><br>
    【解説】<br>
    F₂ は σ 結合 1 本のみの単結合。  
    π 結合は形成されない。
  </div>
</div>

<!-- 28 -->
<div class="question">
  <p>28. フッ化水素 HF の共有結合で、フッ素が提供する結合電子の軌道はどれか？</p>
  <button onclick="toggleAnswer('a28')">答え・解説を表示</button>
  <div id="a28" class="answer">
    <strong>答え：2p</strong><br><br>
    【解説】<br>
    F の価電子は 2p 軌道にあり、H の 1s と重なって σ 結合を形成する。
  </div>
</div>

<!-- 29 -->
<div class="question">
  <p>29. 狭義の活性酸素であり、かつフリーラジカルであるものはどれか？</p>
  <button onclick="toggleAnswer('a29')">答え・解説を表示</button>
  <div id="a29" class="answer">
    <strong>答え：スーパーオキシド</strong><br><br>
    【解説】<br>
    フリーラジカル＝不対電子を持つ種。  
    スーパーオキシド（O₂⁻）は不対電子を持つ活性酸素。  
    オゾン・一重項酸素・過酸化水素はラジカルではない。
  </div>
</div>

<!-- 30 -->
<div class="question">
  <p>30. 過酸化水素を不均化し、酸素と水に変換する酵素はどれか？</p>
  <button onclick="toggleAnswer('a30')">答え・解説を表示</button>
  <div id="a30" class="answer">
    <strong>答え：カタラーゼ</strong><br><br>
    【解説】<br>
    カタラーゼは H₂O₂ → H₂O + O₂ の反応を触媒する。  
    ペルオキシダーゼは有機物の酸化、SOD はスーパーオキシドの分解。
  </div>
</div>

<!-- 31 -->
<div class="question">
  <p>31. ビタミンCはどれか？</p>
  <button onclick="toggleAnswer('a31')">答え・解説を表示</button>
  <div id="a31" class="answer">
    <strong>答え：アスコルビン酸</strong><br><br>
    【解説】<br>
    ビタミンCの化学名はアスコルビン酸。  
    クエン酸・シュウ酸・アスパラギン酸は別の有機酸。
  </div>
</div>

<!-- 32 -->
<div class="question">
  <p>32. 非共有電子対と空軌道を π* 軌道に持つ酸素を何と呼ぶか？</p>
  <button onclick="toggleAnswer('a32')">答え・解説を表示</button>
  <div id="a32" class="answer">
    <strong>答え：一重項酸素</strong><br><br>
    【解説】<br>
    一重項酸素は励起状態の酸素で、π* 軌道に電子が入り、反応性が高い。  
    基底状態は三重項酸素。
  </div>
</div>

<!-- 33 -->
<div class="question">
  <p>33. アンモニウムイオン NH₄⁺ の混成軌道の種類はどれか？</p>
  <button onclick="toggleAnswer('a33')">答え・解説を表示</button>
  <div id="a33" class="answer">
    <strong>答え：sp³軌道</strong><br><br>
    【解説】<br>
    NH₄⁺ は正四面体構造で、中心の N は sp³ 混成軌道を形成する。
  </div>
</div>

<!-- 34 -->
<div class="question">
  <p>34. アセチレンの混成軌道と、炭素間の結合の種類で正しいものはどれか？</p>
  <button onclick="toggleAnswer('a34')">答え・解説を表示</button>
  <div id="a34" class="answer">
    <strong>答え：sp，三重結合</strong><br><br>
    【解説】<br>
    アセチレン（C₂H₂）は炭素が sp 混成軌道を形成し、  
    C≡C の三重結合（σ1本＋π2本）を持つ。
  </div>
</div>

<!-- 35 -->
<div class="question">
  <p>35. O₂を酸素と命名し、酸は酸素を含むと考えた人物は誰か？</p>
  <button onclick="toggleAnswer('a35')">答え・解説を表示</button>
  <div id="a35" class="answer">
    <strong>答え：ラボアジエ</strong><br><br>
    【解説】<br>
    ラボアジエは酸素を「酸を生むもの」と考え、酸素を含む物質が酸であると誤って定義した。  
    これは後にアレニウスやブレンステッドらにより修正された。
  </div>
</div>

<!-- 36 -->
<div class="question">
  <p>36. 酸・塩基を電子対の提供・受け取りで定義した人物は誰か？</p>
  <button onclick="toggleAnswer('a36')">答え・解説を表示</button>
  <div id="a36" class="answer">
    <strong>答え：Gilbert N. Lewis</strong><br><br>
    【解説】<br>
    ルイスは酸を「電子対を受け取る物質」、塩基を「電子対を提供する物質」と定義した。  
    現代化学で最も広い酸・塩基の定義。
  </div>
</div>

<!-- 37 -->
<div class="question">
  <p>37. 次のうち、塩基ではあるがアルカリではないものはどれか？</p>
  <button onclick="toggleAnswer('a37')">答え・解説を表示</button>
  <div id="a37" class="answer">
    <strong>答え：NH₃</strong><br><br>
    【解説】<br>
    アルカリ＝水酸化物イオン（OH⁻）を生じる塩基。  
    NH₃ は水に溶けて NH₄⁺ と OH⁻ を生じるが、化学式自体に OH⁻ を含まないため「塩基だがアルカリではない」。
  </div>
</div>

<!-- 38 -->
<div class="question">
  <p>38. 0.0005 mol/L の硫酸（電離度1）の pH はいくつか？</p>
  <button onclick="toggleAnswer('a38')">答え・解説を表示</button>
  <div id="a38" class="answer">
    <strong>答え：3</strong><br><br>
    【解説】<br>
    H₂SO₄ は 2価の強酸なので、  
    [H⁺] = 0.0005 × 2 = 0.001 mol/L  
    pH = −log(0.001) = 3 
  </div>
</div>

<!-- 39 -->
<div class="question">
  <p>39. （ア）の定義では、（イ）は塩酸の共役塩基である。正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a39')">答え・解説を表示</button>
  <div id="a39" class="answer">
    <strong>答え：ア：ブレンステッド・ローリー　イ：塩化物イオン</strong><br><br>
    【解説】<br>
    ブレンステッド・ローリーの定義：  
    酸＝H⁺を与える物質、塩基＝H⁺を受け取る物質。  
    HCl が H⁺ を与えた後に残る Cl⁻ が「共役塩基」。
  </div>
</div>

<!-- 40 -->
<div class="question">
  <p>40. 植物を酸分解しイオウ濃度を測定する際、不適切な酸はどれか？</p>
  <button onclick="toggleAnswer('a40')">答え・解説を表示</button>
  <div id="a40" class="answer">
    <strong>答え：硫酸−過酸化水素による分解</strong><br><br>
    【解説】<br>
    硫酸を使うと試料中のイオウと区別できなくなるため不適切。  
    硝酸や過塩素酸はイオウを含まないため適切。
  </div>
</div>

<!-- 41 -->
<div class="question">
  <p>41. 次の中で最も強い酸はどれか？</p>
  <button onclick="toggleAnswer('a41')">答え・解説を表示</button>
  <div id="a41" class="answer">
    <strong>答え：硫酸</strong><br><br>
    【解説】<br>
    一般的な強酸の強さは  
    H₂SO₄ ＞HNO₃ ＞ H₃PO₄ ＞ CH₃COOH  
    よって硫酸が最も強い。
  </div>
</div>

<!-- 42 -->
<div class="question">
  <p>42. 次の中で最も強い酸はHF,HI,HCl,HBrのどれか？</p>
  <button onclick="toggleAnswer('a42')">答え・解説を表示</button>
  <div id="a42" class="answer">
    <strong>答え：ヨウ化水素（HI）</strong><br><br>
    【解説】<br>
    HX の酸強度は結合の弱さで決まる。  
    H–I が最も弱い結合 → 最も強い酸。  
    HF は最弱、HCl・HBr は中間。
  </div>
</div>

<!-- 43 -->
<div class="question">
  <p>43. 硫酸,塩酸,炭酸,硝酸のうちオキソ酸ではないものを選択せよ。</p>
  <button onclick="toggleAnswer('a43')">答え・解説を表示</button>
  <div id="a43" class="answer">
    <strong>答え：塩酸</strong><br><br>
    【解説】<br>
    オキソ酸＝中心元素＋O＋OH の構造を持つ酸。  
    HCl は酸素を含まないためオキソ酸ではない。
  </div>
</div>

<!-- 44 -->
<div class="question">
  <p>44. Ka = 4.3 × 10⁻⁷ の重炭酸イオン（HCO₃⁻）の pKa を求めよ。</p>
  <button onclick="toggleAnswer('a44')">答え・解説を表示</button>
  <div id="a44" class="answer">
    <strong>答え：6.37</strong><br><br>
    【解説】<br>
    pKa = −log(Ka)  
    = −log(4.3 × 10⁻⁷)  
    = 6.37（計算値）
  </div>
</div>

<!-- 45 -->
<div class="question">
  <p>45. HSAB理論の「HSAB」の中で、「B」が示す言葉は何か？</p>
  <button onclick="toggleAnswer('a45')">答え・解説を表示</button>
  <div id="a45" class="answer">
    <strong>答え：塩基（Base）</strong><br><br>
    【解説】<br>
    HSAB理論は Hard and Soft Acids and Bases の略。  
    A＝Acid（酸）、B＝Base（塩基）を意味する。
  </div>
</div>

<!-- 46 -->
<div class="question">
  <p>46. HSAB理論において、軟らかい酸が結合しやすいのは配位子は何か？</p>
  <button onclick="toggleAnswer('a46')">答え・解説を表示</button>
  <div id="a46" class="answer">
    <strong>答え：チオシアナド-κS</strong><br><br>
    【解説】<br>
    軟らかい酸は軟らかい塩基と結合しやすい。  
    S（硫黄）を含む配位子は軟らかい塩基の代表である。
  </div>
</div>

<!-- 47 -->
<div class="question">
  <p>47. HSAB理論において、硬い酸と硬い塩基が作りやすい結合はどれか？</p>
  <button onclick="toggleAnswer('a47')">答え・解説を表示</button>
  <div id="a47" class="answer">
    <strong>答え：イオン結合</strong><br><br>
    【解説】<br>
    硬い酸・硬い塩基は電荷が集中しており、静電的なイオン結合を形成しやすい。  
    軟らかい酸・塩基は共有結合的な結合を作りやすい。
  </div>
</div>

<!-- 48 -->
<div class="question">
  <p>48. 次の反応式で平衡は右か左か？<br>2NaCl + CuS ⇄ Na₂S + CuCl₂</p>
  <button onclick="toggleAnswer('a48')">答え・解説を表示</button>
  <div id="a48" class="answer">
    <strong>答え：左</strong><br><br>
    【解説】<br>
    HSAB理論より、硬い酸（Na⁺）は硬い塩基（Cl⁻）と結合しやすい。  
    Cu²⁺（軟らかい酸）は S²⁻（軟らかい塩基）と結合しやすい。  
    よって結合しやすい方に偏るので、生成物側（左）に平衡が進む。
  </div>
</div>

<!-- 49 -->
<div class="question">
  <p>49. 系統分析で第1属に属するものはどれか？</p>
  <button onclick="toggleAnswer('a49')">答え・解説を表示</button>
  <div id="a49" class="answer">
    <strong>答え：Ag⁺</strong><br><br>
    【解説】<br>
    第1属は塩酸で沈殿するイオン（Cl⁻と難溶な塩を作る）。  
    イオン化傾向が小さい原子、Ag⁺、Pb²⁺、Hg₂²⁺ は陽イオンになりにくく、電子を失いにくいため沈殿しやすい。。  
    一方、イオン化傾向が大きい原子Ca²⁺、Zn²⁺、Al³⁺は陽イオンになりやすく、電子を失いやすいため沈殿しにくい。よって第1属ではない。
  </div>
</div>

<!-- 50 -->
<div class="question">
  <p>50. 次の金属イオンの中で、硫化物イオンとの溶解度積が最も小さいものはどれか？Cu²⁺,Cd²⁺,Ni²⁺,Mn²⁺</p>
  <button onclick="toggleAnswer('a50')">答え・解説を表示</button>
  <div id="a50" class="answer">
    <strong>答え：Cu²⁺</strong><br><br>
    【解説】<br>
    溶解度積が小さいほどS^2-との親和性が高くなるので沈殿しやすい。  
    よってできにくさはMnS、NiS、CdS、CuSの順になる。
  </div>
</div>

<!-- 51 -->
<div class="question">
  <p>51. 光合成の反応式  
     6CO₂ + 6H₂O → C₆H₁₂O₆ + 6O₂  
     はCの(酸化・還元)のどれに相当するか？</p>
  <button onclick="toggleAnswer('a51')">答え・解説を表示</button>
  <div id="a51" class="answer">
    <strong>答え：炭素の還元</strong><br><br>
    【解説】<br>
    CO₂ 中の炭素（酸化状態 +4）が、糖（酸化状態 0）へ還元される反応。  
    光合成は「炭素の還元」が本質。
  </div>
</div>

<!-- 52 -->
<div class="question">
  <p>52. アンモニウムイオン NH₄⁺ の N の酸化数を答えよ。</p>
  <button onclick="toggleAnswer('a52')">答え・解説を表示</button>
  <div id="a52" class="answer">
    <strong>答え：-3</strong><br><br>
    【解説】<br>
    H の酸化数は +1。  
    NH₄⁺ 全体で +1 なので、  
    N + 4 = +1 → N = -3。
  </div>
</div>

<!-- 53 -->
<div class="question">
  <p>53. 次の中で最も陽イオンになりやすいものは「ストロンチウム・セシウム・鉛・カドミウム」のうちどれか？</p>
  <button onclick="toggleAnswer('a53')">答え・解説を表示</button>
  <div id="a53" class="answer">
    <strong>答え：セシウム（Cs）</strong><br><br>
    【解説】<br>
    Cs は最も電離しやすい金属の一つで、陽イオンになりやすい。  
    アルカリ金属は陽イオン化しやすい傾向が強い。
  </div>
</div>

<!-- 54 -->
<div class="question">
  <p>54. 次の中で、溶液中の金属が析出する反応はどれか？</p>
  <p>硫酸銅溶液に銀板を入れた場合</p>
  <p>塩化ニッケル溶液に亜鉛板を入れた場合</p>
  <p>塩化カドミウム溶液に鉛板を入れた場合</p>
  <p>どの条件でも析出しない</p>
  <button onclick="toggleAnswer('a54')">答え・解説を表示</button>
  <div id="a54" class="answer">
    <strong>答え：塩化ニッケル溶液に亜鉛板を入れた場合</strong><br><br>
    【解説】<br>
    Zn は Ni よりイオン化傾向が大きい。  
    よって Zn が溶け、Ni が析出する（置換反応）。  
    他の組み合わせでは置換が起こらない。
  </div>
</div>

<!-- 55 -->
<div class="question">
  <p>55. 次の（ア）と（イ）に入る言葉の組み合わせで，正しいものを選択せよ。<br>
  （ア）は金属の中で最もイオン化傾向が高く，標準酸化還元電位E⁰も -3.04 V と最も低い。そのためこの金属は電池の（イ）極に利用されることで，高い起電力を発生させることができる。</p>
  <button onclick="toggleAnswer('a55')">答え・解説を表示</button>
  <div id="a55" class="answer">
    <strong>答え：ア：リチウム，イ：負極</strong><br><br>
    【解説】<br>
    Li は金属中で最もイオン化傾向が高く，E⁰(Li⁺/Li) = -3.04 V と非常に低い。<br>
    電池では電子を放出する側＝負極として用いられ，高い起電力を得られる。
  </div>
</div>

<!-- 56 -->
<div class="question">
  <p>56. ネルンストの式で用いられないものはなにか？</p>
  <button onclick="toggleAnswer('a56')">答え・解説を表示</button>
  <div id="a56" class="answer">
    <strong>答え：アボガドロ定数</strong><br><br>
    【解説】<br>
    ネルンストの式 E = E⁰ − (RT / zF) lnQ には，気体定数 R，温度 T，イオンの価数 z，ファラデー定数 F が現れる。<br>
    アボガドロ定数は用いられない。
  </div>
</div>

<!-- 57 -->
<div class="question">
  <p>57. 標準条件で濃度の異なる二種類の希塩酸 A,B の起電力差が 118 mV であった。A,B 間の pH の差はいくつか？</p>
  <button onclick="toggleAnswer('a57')">答え・解説を表示</button>
  <div id="a57" class="answer">
    <strong>答え：2</strong><br><br>
    【解説】<br>
    25℃では pH 1 につき約 59 mV の電位差が生じる。<br>
    118 mV ≒ 2 × 59 mV なので，pH の差は 2 となる。
  </div>
</div>

<!-- 58 -->
<div class="question">
  <p>58. 上記問57において，A,B 間の水素イオン濃度差は何倍か？</p>
  <button onclick="toggleAnswer('a58')">答え・解説を表示</button>
  <div id="a58" class="answer">
    <strong>答え：100倍</strong><br><br>
    【解説】<br>
    pH 差 2 は [H⁺] の差 10² 倍に相当する。<br>
    よって濃度差は 100 倍となる。
  </div>
</div>

<!-- 59 -->
<div class="question">
  <p>59. 問57と同じ条件で，測定温度だけが 30℃になった場合，A,B 間の電位差は次のどれに最も近いか？</p>
  <button onclick="toggleAnswer('a59')">答え・解説を表示</button>
  <div id="a59" class="answer">
    <strong>答え：120 mV</strong><br><br>
    【解説】<br>
    ネルンスト式の係数 (2.303RT/F) は温度上昇でわずかに増加する。<br>
    30℃では pH 1 につき約 60 mV 程度となり，pH 差 2 なら約 120 mV となる。
  </div>
</div>

<!-- 60 -->
<div class="question">
  <p>60. ATPの加水分解反応，鉄が錆びる反応はいずれも①反応である。自由エネルギーを必要とする非自発的反応は②反応である。</p>
  <button onclick="toggleAnswer('a60')">答え・解説を表示</button>
  <div id="a60" class="answer">
    <strong>答え：①発エルゴン反応、②吸エルゴン反応</strong><br><br>
    【解説】<br>
    ATP の加水分解は自由エネルギーを放出する発エルゴン反応であり，鉄の酸化（錆びる）も自発的な発エルゴン反応である。<br>
    吸エルゴン反応は自由エネルギーを必要とする非自発的反応。
  </div>
</div>

<!-- 61 -->
<div class="question">
  <p>61. Cu²⁺ + e⁻ ⇄ Cu⁺ (E⁰₁ = 0.16 V)，Cu⁺ + e⁻ ⇄ Cu (E⁰₂ = 0.52 V) のとき，<br>
     Cu²⁺ + 2e⁻ ⇄ Cu の標準酸化還元電位 E⁰₃ を求めよ。</p>
  <button onclick="toggleAnswer('a61')">答え・解説を表示</button>
  <div id="a61" class="answer">
    <strong>答え：+0.34 V</strong><br><br>
    【解説】<br>
    ΔG⁰ = −nFE⁰ より，ΔG⁰₃ = ΔG⁰₁ + ΔG⁰₂ = −F·0.16 − F·0.52 = −F·0.68。<br>
    一方 ΔG⁰₃ = −2F·E⁰₃ なので，−2F·E⁰₃ = −F·0.68 → E⁰₃ = 0.34 V となる。
  </div>
</div>

<!-- 62 -->
<div class="question">
  <p>62. 「窒素ガス、アンモニア、硝酸、一酸化窒素」の窒素の化合物の中で，酸化剤としてのみ働きうるものはどれか？</p>
  <button onclick="toggleAnswer('a62')">答え・解説を表示</button>
  <div id="a62" class="answer">
    <strong>答え：硝酸</strong><br><br>
    【解説】<br>
    硝酸中の窒素は高い酸化状態（+5）にあり，還元される方向にしか反応しないため酸化剤として働く。<br>
    NH₃ は還元剤，NO や N₂ は条件により両方になり得る。
  </div>
</div>

<!-- 63 -->
<div class="question">
  <p>63. 次の物質(二価のマンガンイオン、三価の鉄イオン、酸素、過酸化水素)の中で，不安定であり不均化や分解を受けて別の物質へと変化していくものはどれか？</p>
  <button onclick="toggleAnswer('a63')">答え・解説を表示</button>
  <div id="a63" class="answer">
    <strong>答え：過酸化水素</strong><br><br>
    【解説】<br>
    H₂O₂ は熱や触媒により 2H₂O + O₂ へ分解・不均化しやすい不安定な物質。<br>
    他の選択肢は通常条件では比較的安定である。
  </div>
</div>

<!-- 64 -->
<div class="question">
  <p>64. 湛水状態の水田土壌に酢酸が存在した場合，還元され次のどの物質へと変化するか？</p>
  <button onclick="toggleAnswer('a64')">答え・解説を表示</button>
  <div id="a64" class="answer">
    <strong>答え：メタン</strong><br><br>
    【解説】<br>
    嫌気的な湛水土壌では，酢酸などの有機酸はメタン生成菌により還元され，CH₄（メタン）へと変換される。<br>
    これはメタン発酵の一過程である。
  </div>
</div>

<!-- 65 -->
<div class="question">
  <p>65. 次の(ステンレス鋼、真鍮、ジュラルミン、青銅)合金で，銅を含まないものはどれか？</p>
  <button onclick="toggleAnswer('a65')">答え・解説を表示</button>
  <div id="a65" class="answer">
    <strong>答え：ステンレス鋼</strong><br><br>
    【解説】<br>
    ステンレス鋼は鉄・クロム・ニッケルなどからなる合金で銅を含まない。<br>
    真鍮＝Cu＋Zn、ジュラルミン＝Al＋Cu、青銅＝Cu＋Sn。
  </div>
</div>

<!-- 66 -->
<div class="question">
  <p>66. 通常人体に有害である放射線も極微量であれば良い作用をもたらすという効能を何と呼ぶか？</p>
  <button onclick="toggleAnswer('a66')">答え・解説を表示</button>
  <div id="a66" class="answer">
    <strong>答え：ホルミシス効果</strong><br><br>
    【解説】<br>
    ホルミシス効果は「有害物質が微量なら逆に有益な作用を示す」現象。<br>
    放射線・毒物・ストレスなどで知られる。
  </div>
</div>

<!-- 67 -->
<div class="question">
  <p>67. ギリシャ神話の月の女神セレネを語源とする元素はどれか？</p>
  <button onclick="toggleAnswer('a67')">答え・解説を表示</button>
  <div id="a67" class="answer">
    <strong>答え：Se（セレン）</strong><br><br>
    【解説】<br>
    セレネ（Selene）に由来する元素はセレン（Selenium, Se）。<br>
    Kr＝クリプトン、Te＝テルル、He＝ヘリウム。
  </div>
</div>

<!-- 68 -->
<div class="question">
  <p>68. 次の中で最も多く人体に含まれる元素はどれか？</p>
  <button onclick="toggleAnswer('a68')">答え・解説を表示</button>
  <div id="a68" class="answer">
    <strong>答え：O（酸素）</strong><br><br>
    【解説】<br>
    人体の元素組成で最も多いのは酸素（約65%）。<br>
    水分や有機物に大量に含まれるため。
  </div>
</div>

<!-- 69 -->
<div class="question">
  <p>69. ルビーの赤色は、基本構造に含まれるアルミニウムの一部がどの元素に置き換わることで発生するか？</p>
  <button onclick="toggleAnswer('a69')">答え・解説を表示</button>
  <div id="a69" class="answer">
    <strong>答え：クロム</strong><br><br>
    【解説】<br>
    ルビーは Al₂O₃ の結晶に Cr³⁺ が置換することで赤色を示す。<br>
    クロムの d–d 遷移による発色。
  </div>
</div>

<!-- 70 -->
<div class="question">
  <p>70. 夜光塗料に使われている元素で，光のエネルギーを蓄える性質があるものはどれか？</p>
  <button onclick="toggleAnswer('a70')">答え・解説を表示</button>
  <div id="a70" class="answer">
    <strong>答え：ジスプロシウム</strong><br><br>
    【解説】<br>
    ジスプロシウム（Dy）は光を蓄えて発光する性質を持ち、夜光塗料に利用される。<br>
    希土類元素の中でも蓄光性が高い。
  </div>
</div>

<!-- 71 -->
<div class="question">
  <p>71. 酸化物の硬度が高いため，金属に変わる差し歯などに使われている元素はどれか？</p>
  <button onclick="toggleAnswer('a71')">答え・解説を表示</button>
  <div id="a71" class="answer">
    <strong>答え：ジルコニウム</strong><br><br>
    【解説】<br>
    ジルコニア（ZrO₂）は非常に硬く、耐久性が高いため差し歯やセラミック材料に使われる。<br>
    タングステン・タンタル・ニオブではない。
  </div>
</div>

<!-- 72 -->
<div class="question">
  <p>72. Humphry Davy が発見していない元素はどれか？</p>
  <button onclick="toggleAnswer('a72')">答え・解説を表示</button>
  <div id="a72" class="answer">
    <strong>答え：リン</strong><br><br>
    【解説】<br>
    Davy は K, Na, Ba, Sr など多くの金属を発見したが、リン（P）は既に発見されていた。<br>
    リンはブランドによる発見（1669年）。
  </div>
</div>

<!-- 73 -->
<div class="question">
  <p>73. 高い水素吸蔵能力を持ち，現在ランタンに代わり水素吸蔵合金タンクに使われている元素はどれか？</p>
  <button onclick="toggleAnswer('a73')">答え・解説を表示</button>
  <div id="a73" class="answer">
    <strong>答え：チタン</strong><br><br>
  </div>
</div>

<!-- 74 -->
<div class="question">
  <p>74. ビタミンB12と共に正常な赤血球の生合成に必要な物質はどれか？</p>
  <button onclick="toggleAnswer('a74')">答え・解説を表示</button>
  <div id="a74" class="answer">
    <strong>答え：葉酸</strong><br><br>
    【解説】<br>
    葉酸（ビタミンB9）は赤血球の生成に必須で、B12 と協働して造血を行う。<br>
    欠乏すると巨赤芽球性貧血を引き起こす。
  </div>
</div>

<!-- 75 -->
<div class="question">
  <p>75. 酒石酸カリウムナトリウムは単塩・複塩・錯塩のどれにあたるか？</p>
  <button onclick="toggleAnswer('a75')">答え・解説を表示</button>
  <div id="a75" class="answer">
    <strong>答え：複塩</strong><br><br>
    【解説】<br>
    複塩とは陽イオンと陰イオンの両方もしくは片方が二種類の塩をもつことをいう。酒石酸カリウムナトリウム（ロッシェル塩）は K⁺ と Na⁺ の2種類の陽イオンを含むため複塩に分類される。
  </div>
</div>

<!-- 76 -->
<div class="question">
  <p>76. ヘキサシアニド鉄（II）酸イオン [Fe(CN)₆]⁴⁻ について正しいものはどれか？CN⁻は①で電子②体</p>
  <button onclick="toggleAnswer('a76')">答え・解説を表示</button>
  <div id="a76" class="answer">
    <strong>答え：①配位子、②電子対供与体</strong><br><br>
    【解説】<br>
    CN⁻ はルイス塩基として電子対をFe²⁺ に与える配位子。  
    Fe²⁺ は電子対受容体の中心金属でルイス酸。
  </div>
</div>

<!-- 77 -->
<div class="question">
  <p>77. テトラアンミン銅(II)イオンが取る構造はどれか？</p>
  <button onclick="toggleAnswer('a77')">答え・解説を表示</button>
  <div id="a77" class="answer">
    <strong>答え：平面正方形</strong><br><br>
    【解説】<br>
    Cu²⁺ の d⁹ 配置によりヤーン・テラー効果が起こり、平面正方形構造をとる。
  </div>
</div>

<!-- 78 -->
<div class="question">
  <p>78. テトラシアニド亜鉛(II)酸イオンの中心金属の配位数はどれか？</p>
  <button onclick="toggleAnswer('a78')">答え・解説を表示</button>
  <div id="a78" class="answer">
    <strong>答え：4</strong><br><br>
    【解説】<br>
    [Zn(CN)₄]²⁻ は CN⁻ が 4つ配位するため配位数は 4。
  </div>
</div>

<!-- 79 -->
<div class="question">
  <p>79. 三価の鉄イオンと反応し血赤色の錯体を作る試薬はどれか？</p>
  <button onclick="toggleAnswer('a79')">答え・解説を表示</button>
  <div id="a79" class="answer">
    <strong>答え：チオシアン酸カリウム</strong><br><br>
    【解説】<br>
    Fe³⁺ と SCN⁻ は血赤色の錯体 [Fe(SCN)]²⁺ を形成する。  
    系統分析でも重要な呈色反応。
  </div>
</div>

<!-- 80 -->
<div class="question">
  <p>80. ビタミンB₁₂に含まれる金属はどれか？</p>
  <button onclick="toggleAnswer('a80')">答え・解説を表示</button>
  <div id="a80" class="answer">
    <strong>答え：コバルト</strong><br><br>
    【解説】<br>
    ビタミンB₁₂（コバラミン）は中心に Co を持つ特異な錯体構造をしている。
  </div>
</div>

<!-- 81 -->
<div class="question">
  <p>81. 日本で最初にプルシアンブルーを用いて絵画を描いたとされる人物は誰か？</p>
  <button onclick="toggleAnswer('a81')">答え・解説を表示</button>
  <div id="a81" class="answer">
    <strong>答え：伊藤若冲</strong><br><br>
    【解説】<br>
    若冲は「群鶏図」などでプルシアンブルーを使用した最初期の日本画家として知られる。
  </div>
</div>

<!-- 82 -->
<div class="question">
  <p>82. テトラピロール環類の配位座数はいくつか？</p>
  <button onclick="toggleAnswer('a82')">答え・解説を表示</button>
  <div id="a82" class="answer">
    <strong>答え：4</strong><br><br>
    【解説】<br>
    ポルフィリン環などのテトラピロール類は 4つの窒素が配位座となる。
  </div>
</div>

<!-- 83 -->
<div class="question">
  <p>83. 配位子としての Cl⁻ の呼び方はどれか？</p>
  <button onclick="toggleAnswer('a83')">答え・解説を表示</button>
  <div id="a83" class="answer">
    <strong>答え：クロリド</strong><br><br>
    【解説】<br>
    配位子名では Cl⁻ を「クロリド」と呼ぶ。  
  </div>
</div>

<!-- 84 -->
<div class="question">
  <p>84. 両座配位子の結合原子を示すギリシャ文字はどれか？</p>
  <button onclick="toggleAnswer('a84')">答え・解説を表示</button>
  <div id="a84" class="answer">
    <strong>答え：κ（カッパ）</strong><br><br>
    【解説】<br>
    κ（カッパ）は配位子がどの原子で金属に結合するかを示す記号。  
    両座配位子では κ² のように表記される。
  </div>
</div>

<!-- 85 -->
<div class="question">
  <p>85. 植物体内で鉄の輸送に重要な役割を持つキレート物質はどれか？</p>
  <button onclick="toggleAnswer('a85')">答え・解説を表示</button>
  <div id="a85" class="answer">
    <strong>答え：ニコチアナミン</strong><br><br>
    【解説】<br>
    ニコチアナミンは植物が鉄を可溶化し輸送するための重要な内生キレート。  
    クエン酸やグルタチオンもキレート能を持つが、鉄輸送の中心はニコチアナミン。
  </div>
</div>

<!-- 86 -->
<div class="question">
  <p>86. 次の中で最も安定な錯体は「[Cu(trien)]²+,[Cu(en)₂]²+,[Cu(NH₃)₄]²+」どれか？</p>
  <button onclick="toggleAnswer('a86')">答え・解説を表示</button>
  <div id="a86" class="answer">
    <strong>答え：[Cu(trien)]²+</strong><br><br>
    【解説】<br>
    多座配位子で錯形成が多い方が強く、安定度定数が高い。  
    enよりもさらに強いキレート効果を示す。
  </div>
</div>

<!-- 87 -->
<div class="question">
  <p>87. 数字の「4」を数詞で表すとどれか？</p>
  <button onclick="toggleAnswer('a87')">答え・解説を表示</button>
  <div id="a87" class="answer">
    <strong>答え：テトラ</strong><br><br>
    【解説】<br>
    3＝トリ、4＝テトラ、5＝ペンタ、6＝ヘキサ。  
    錯体命名でよく使う数詞。
  </div>
</div>

<!-- 88 -->
<div class="question">
  <p>88. ヘキサニトリト-κN-コバルト(III)酸ナトリウムの化学式はどれか？</p>
  <button onclick="toggleAnswer('a88')">答え・解説を表示</button>
  <div id="a88" class="answer">
    <strong>答え：Na₃[Co(NO₂)₆]</strong><br><br>
    【解説】<br>
    ニトリト（NO₂⁻）が 6 配位し、コバルト(III)の錯体は 3−の電荷を持つ。  
    それを中和するため Na⁺ が 3 個必要 → Na₃[Co(NO₂)₆]。
  </div>
</div>

<!-- 89 -->
<div class="question">
  <p>89. 次の錯体の日本語名はどれか？<br>
     [CoCl(NH₃)₂(NO₂)(OH₂)₂]Cl</p>
  <button onclick="toggleAnswer('a89')">答え・解説を表示</button>
  <div id="a89" class="answer">
    <strong>答え：ジアンミンジアクアクロリドニトリト-κN-コバルト(III)塩化物</strong><br><br>
    【解説】<br>
    NH₃＝アンミン、OH₂＝アクア、Cl＝クロリド、NO₂＝ニトリト。  
    ニトリトの配位点が N のため κN を付記する。
  </div>
</div>

<!-- 90 -->
<div class="question">
  <p>90. 図Aの錯体について、異性体の種類を含めた読み方を選択せよ</p>
  <img src="C:\Users\kaho owner\OneDrive - 三重大学\3年\html作り\無機化学12.1.jpg"  width="400">
  <button onclick="toggleAnswer('a90')">答え・解説を表示</button>
  <div id="a90" class="answer">
    <strong>答え：fac-トリアンミントリニトラト-κN-鉄(III)</strong><br><br>
    【解説】<br>
    fac（ファシアル）は 3つの同種配位子が八面体の同一面に位置する異性体。  
    NH₃ が 3、NO₃ が 3 の組み合わせで fac 型となる。
  </div>
</div>

<!-- 91 -->
<div class="question">
  <p>91. 図Bの錯体について、異性体の種類を含めた読み方を選択せよ</p>
  <img src="C:\Users\kaho owner\OneDrive - 三重大学\3年\html作り\無機化学12.1.jpg"  width="400">
  <button onclick="toggleAnswer('a91')">答え・解説を表示</button>
  <div id="a91" class="answer">
    <strong>答え：cis-テトラアンミンジニトラト-κN-鉄(III)イオン</strong><br><br>
    【解説】<br>
    cis は同種配位子が隣接する位置にある異性体。  
    NH₃ が 4、NO₃ が 2 の組み合わせで cis 型となる。
  </div>
</div>

<!-- 92 -->
<div class="question">
  <p>92. 図Cの錯体について、異性体の種類を含めた化学式を選択せよ</p>
  <img src="C:\Users\kaho owner\OneDrive - 三重大学\3年\html作り\無機化学12.1.jpg"  width="400">
  <button onclick="toggleAnswer('a92')">答え・解説を表示</button>
  <div id="a92" class="answer">
    <strong>答え：mer-[Fe(NH₃)₃(NO₃)₃]</strong><br><br>
    【解説】<br>
    mer（メリディオナル）は 3つの同種配位子が一直線上に並ぶ異性体。  
    NH₃ が 3、NO₃ が 3 の mer 型構造。
  </div>
</div>

<!-- 93 -->
<div class="question">
  <p>93. 図Dの錯体について、異性体の種類を含めた化学式を選択せよ</p>
  <img src="C:\Users\kaho owner\OneDrive - 三重大学\3年\html作り\無機化学12.1.jpg"  width="400">
  <button onclick="toggleAnswer('a93')">答え・解説を表示</button>
  <div id="a93" class="answer">
    <strong>答え：trans-[Fe(NH₃)₂(NO₃)₄]<sup>-</sup></strong><br><br>
    【解説】<br>
    trans は 2つの同種配位子が対向位置にある異性体。  
    NH₃ が 2、NO₃ が 4 の trans 型構造。
  </div>
</div>

<!-- 94 -->
<div class="question">
  <p>94. [Cr(NH₃)₃][CoCl₆] と [Co(NH₃)₃][CrCl₆] の関係はどれか？</p>
  <button onclick="toggleAnswer('a94')">答え・解説を表示</button>
  <div id="a94" class="answer">
    <strong>答え：配位異性</strong><br><br>
    【解説】<br>
    配位異性（coordination isomerism）は、錯体の陽イオン部と陰イオン部で  
    **どちらの金属にどの配位子が結合しているかが入れ替わる**ことで生じる異性体。<br><br>

    [Cr(NH₃)₃]³⁺ と [CoCl₆]³⁻ の組み合わせと、  
    [Co(NH₃)₃]³⁺ と [CrCl₆]³⁻ の組み合わせは、  
    **配位子の結合先が入れ替わっているため「配位異性」に分類される。**
  </div>
</div>

<!-- 95 -->
<div class="question">
  <p>95. 次の d 軌道の中で，X軸およびY軸上に高い確率で電子が分布する種類はどれか？<br>
  d<sub>xy</sub> / d<sub>yz</sub> / d<sub>x²−y²</sub> / d<sub>z²</sub></p>
  <button onclick="toggleAnswer('a95')">答え・解説を表示</button>
  <div id="a95" class="answer">
    <strong>答え：d<sub>x²−y²</sub></strong><br><br>
    【解説】<br>
    d<sub>x²−y²</sub> 軌道は X軸・Y軸方向に強く張り出しており、電子分布が最も大きい。  
    d<sub>xy</sub> は軸間、d<sub>z²</sub> は Z軸方向に伸びる。
  </div>
</div>

<!-- 96 -->
<div class="question">
  <p>96. 次の（ア）と（イ）に入る言葉の組み合わせで正しいものを選択せよ。<br>
  錯体の中心金属に陰イオンか負に帯電する原子を持つ配位子が接近する場合，中心金属の d 軌道の電子と配位子の間には（ア）が発生し，その際 d 軌道の全体のエネルギー準位が（イ）する。</p>
  <button onclick="toggleAnswer('a96')">答え・解説を表示</button>
  <div id="a96" class="answer">
    <strong>答え：ア：斥力　イ：上昇</strong><br><br>
    【解説】<br>
    配位子の負電荷と中心金属の d 電子が反発し（斥力）、  
    d 軌道のエネルギー準位は上昇する（配位子場分裂の基本）。
  </div>
</div>

<!-- 97 -->
<div class="question">
  <p>97. 次の（ア）と（イ）に入る言葉の組み合わせで正しいものを選択せよ。<br>
  正八面体錯体の中心金属において，d 軌道の分裂によりエネルギー準位が高くなるのは（ア）軌道であり，これらは x, y, z 軸上における存在確率が（イ）い。</p>
  <button onclick="toggleAnswer('a97')">答え・解説を表示</button>
  <div id="a97" class="answer">
    <strong>答え：ア：e<sub>g</sub>（d<sub>x²−y²</sub>, d<sub>z²</sub>）　イ：高い</strong><br><br>
    【解説】<br>
    正八面体錯体では、軸方向に伸びる d<sub>x²−y²</sub> と d<sub>z²</sub>（e<sub>g</sub> 軌道）が  
    配位子と正面衝突するためエネルギーが高くなる。  
    これらは軸方向の存在確率が高い。
  </div>
</div>

<!-- 98 -->
<div class="question">
  <p>98. 平面四角形型錯体で、エネルギー準位が最も高くなる中心金属の d 軌道はどれか？</p>
  <button onclick="toggleAnswer('a98')">答え・解説を表示</button>
  <div id="a98" class="answer">
    <strong>答え：d<sub>x²−y²</sub></strong><br><br>
    【解説】<br>
    平面四角形では X・Y 軸方向の配位子が非常に近く、  
    d<sub>x²−y²</sub> が最も強く反発を受けて最高エネルギーとなる。
  </div>
</div>

<!-- 99 -->
<div class="question">
  <p>99. 配位子場理論上、次の中で d 軌道の分裂幅が最も大きい錯体はどれか？</p>
  <button onclick="toggleAnswer('a99')">答え・解説を表示</button>
  <div id="a99" class="answer">
    <strong>答え：[Fe(CN)₆]⁴⁻</strong><br><br>
    【解説】<br>
    CN⁻ は非常に強い場の配位子であり、d 軌道の分裂幅 Δ が最大となる。  
    H₂O や NH₃、SCN⁻ は CN⁻ より弱い場の配位子。
  </div>
</div>

<!-- 100 -->
<div class="question">
  <p>100. ある物質が青紫色の光を吸収する場合、その物質は何色に見えるか？</p>
  <button onclick="toggleAnswer('a100')">答え・解説を表示</button>
  <div id="a100" class="answer">
    <strong>答え：黄</strong><br><br>
    【解説】<br>
    青紫（約400–450 nm）を吸収する物質は補色である黄色〜橙色に見える。
  </div>
</div>

<!-- 101 -->
<div class="question">
  <p>101. 次の（ア）と（イ）に入る言葉の組み合わせで正しいものを選択せよ。<br>
  錯体において d 軌道の分裂幅が小さい場合、電子はそれぞれの d 軌道にスピンを揃えて入ろうとする（ア）が優先される。このような錯体を（イ）型錯体という。</p>
  <button onclick="toggleAnswer('a101')">答え・解説を表示</button>
  <div id="a101" class="answer">
    <strong>答え：ア：フントの規則　イ：高スピン</strong><br><br>
    【解説】<br>
    分裂幅 Δ が小さいと、電子は対電子を作らずに各軌道へ単独で入りたがる（フントの規則）。  
    その結果、高スピン状態となる。
  </div>
</div>

<!-- 102 -->
<div class="question">
  <p>102. 正四面体を取る Ni(II)錯体の磁性の有無を答えよ（Ni²⁺：3d⁸、高スピン）。</p>
  <button onclick="toggleAnswer('a102')">答え・解説を表示</button>
  <div id="a102" class="answer">
    <strong>答え：磁性を有する（不対電子をもつ）</strong><br><br>
    【解説】<br>
    正四面体錯体は常に高スピンであり、Ni²⁺（d⁸）は不対電子を 2 個持つため常磁性を示す。
  </div>
</div>

<!-- 103 -->
<div class="question">
  <p>103. アーヴィング・ウィリアムズ系列で最も安定な錯体を形成するイオンはどれか？</p>
  <button onclick="toggleAnswer('a103')">答え・解説を表示</button>
  <div id="a103" class="answer">
    <strong>答え：Cu²⁺</strong><br><br>
    【解説】<br>
    Irving–Williams 系列：Mn²⁺ &lt; Fe²⁺ &lt; Co²⁺ &lt; Ni²⁺ &lt; Cu²⁺ &gt; Zn²⁺  
    Cu²⁺ が最も錯体安定度が高い。
  </div>
</div>

<!-- 104 -->
<div class="question">
  <p>104. 配位子の置換反応で、シス位よりもトランス位の配位子を置換しやすくする傾向を何と呼ぶか？</p>
  <button onclick="toggleAnswer('a104')">答え・解説を表示</button>
  <div id="a104" class="answer">
    <strong>答え：トランス効果</strong><br><br>
    【解説】<br>
    トランス効果は、ある配位子がトランス位置の配位子の置換を促進する現象。  
    Pt(II)錯体などで特に重要。
  </div>
</div>

<!-- 105 -->
<div class="question">
  <p>105. 次の(ア)と(イ)に入る言葉の組み合わせで正しいものを選択せよ。<br>
  キレート滴定で用いられる指示薬EBTは金属とキレートを形成すると(ア)色を呈する。<br>
  この溶液にEDTA溶液を滴下していくと（イ）点において溶液中の金属はほぼすべてEDTA錯体となる。</p>
  <button onclick="toggleAnswer('a105')">答え・解説を表示</button>
  <div id="a105" class="answer">
    <strong>答え：ア：赤　イ：当量点</strong><br><br>
    【解説】<br>
    EBT（エリオクロムブラックT）は金属と錯体を作ると赤色を示す。<br>
    EDTAを加えていき、金属がすべてEDTA錯体になる点は「当量点」。<br>
    中和点ではないので注意。
  </div>
</div>

<!-- 106 -->
<div class="question">
  <p>106. 次の(ア)と(イ)に入る言葉の組み合わせで正しいものを選択せよ。<br>
  EDTAを用いてキレート滴定を行うためには，反応溶液の(ア)を高くしておく必要がある。<br>
  これはEDTAが金属と六座配位するために，４つのカルボキシル基から(イ)が解離している必要があるためである。</p>
  <button onclick="toggleAnswer('a106')">答え・解説を表示</button>
  <div id="a106" class="answer">
    <strong>答え：ア：pH　イ：プロトン</strong><br><br>
    【解説】<br>
    EDTAはカルボキシル基が脱プロトン化して初めて金属と強く錯形成できる。<br>
    そのため pH を高くしておく必要がある。  
    水酸基イオンではなく「プロトン」が解離する点が重要。
  </div>
</div>

<!-- 107 -->
<div class="question">
  <p>107. 100.0 mL の試験水を 1.000×10⁻² mol L⁻¹ の EDTA 溶液（力価 f=0.9000）で滴定し、<br>
     当量点までの滴定量が 20.00 mL であった場合、この水の硬度を有効数字4桁で答えよ。</p>
  <button onclick="toggleAnswer('a107')">答え・解説を表示</button>
  <div id="a107" class="answer">
    <strong>答え：180.2</strong><br><br>
    【解説】<br>
    CaCO₃換算硬度 = C × V × f × 100.0 mL あたりの mg/L に換算。<br>
    計算すると 180.2 mg/L となる。
  </div>
</div>

<!-- 108 -->
<div class="question">
  <p>108. 次の中で，器具の目盛りが（指定温度での）器具内における溶液の体積を示しているものはどれか？</p>
  <button onclick="toggleAnswer('a108')">答え・解説を表示</button>
  <div id="a108" class="answer">
    <strong>答え：メスフラスコ,メスシリンダー</strong><br><br>
    【解説】<br>
    メスフラスコは「容れる量（TC）」の器具であり、目盛りは器具内の体積を示す。<br>
    ピペットやビュレットは「出す量（TD）」。
  </div>
</div>

<!-- 109 -->
<div class="question">
  <p>109. 次の中で，[TD 20℃] と記載されうる器具を選択せよ。</p>
  <button onclick="toggleAnswer('a109')">答え・解説を表示</button>
  <div id="a109" class="answer">
    <strong>答え：ビュレット</strong><br><br>
    【解説】<br>
    TD（To Deliver）は「出す量」を示す器具。  
    ビュレットやピペットが該当する。  
    メスフラスコは TC（To Contain）。
  </div>
</div>

<!-- 110 -->
<div class="question">
  <p>110. 次の数値について，有効数字の全桁数を答えよ：20030</p>
  <button onclick="toggleAnswer('a110')">答え・解説を表示</button>
  <div id="a110" class="answer">
    <strong>答え：4</strong><br><br>
    【解説】<br>
    20030 は 0 も有効数字として数える（挟まれた 0）。  
    よって 4 桁。
  </div>
</div>

<!-- 111 -->
<div class="question">
  <p>111. 次の数値について，有効数字の全桁数を答えよ：0.20030</p>
  <button onclick="toggleAnswer('a111')">答え・解説を表示</button>
  <div id="a111" class="answer">
    <strong>答え：5</strong><br><br>
    【解説】<br>
    先頭の 0 は数えないが、0.20030 の 20030 はすべて有効数字。  
    よって 5 桁。
  </div>
</div>

<!-- 112 -->
<div class="question">
  <p>112. 次の数字を小数第一位に丸めよ：7.3887</p>
  <button onclick="toggleAnswer('a112')">答え・解説を表示</button>
  <div id="a112" class="answer">
    <strong>答え：7.4</strong><br><br>
    【解説】<br>
    小数第二位が 8 なので四捨五入 → 7.4。  
    7.38 や 7.39 は「小数第二位」なので誤り。
  </div>
</div>

<!-- 113 -->
<div class="question">
  <p>113. 有効数字の桁数を考慮し、次の計算をせよ：11.11 cm + 2 cm + 50 cm</p>
  <button onclick="toggleAnswer('a113')">答え・解説を表示</button>
  <div id="a113" class="answer">
    <strong>答え：60 cm</strong><br><br>
    【解説】<br>
    足し算は「最も桁の高い値」に合わせる。  
    2 cm と 50 cm は 1 の位まで → 結果も 1 の位まで。  
    11.11 + 2 + 50 = 63.11 → 有効数字処理で 60 cm。
  </div>
</div>

<!-- 114 -->
<div class="question">
  <p>114. 有効数字の桁数を考慮し、次の計算をせよ。<br>
     縦 11.11 cm、横 2 cm、高さ 50 cm の立方体の体積は？</p>
  <button onclick="toggleAnswer('a114')">答え・解説を表示</button>
  <div id="a114" class="answer">
    <strong>答え：1100 cm³</strong><br><br>
    【解説】<br>
    掛け算は「最も有効数字の少ない値」に合わせる。  
    2 cm と 50 cm は有効数字 1 桁。  
    よって答えも 1 桁 → 1000 cm³。
  </div>
</div>

<!-- 115 -->
<div class="question">
  <p>115. 次の中で，ヒトの必須元素だが植物の必須元素ではないものを選択せよ</p>
  <button onclick="toggleAnswer('a115')">答え・解説を表示</button>
  <div id="a115" class="answer">
    <strong>答え：ヨウ素</strong><br><br>
    【解説】<br>
    ヨウ素は甲状腺ホルモンの構成元素としてヒトに必須。  
    一方、植物では必須元素ではない。
  </div>
</div>

<!-- 116 -->
<div class="question">
  <p>116. 次の中で，植物の必須元素だがヒトの必須元素ではないものを選択せよ</p>
  <button onclick="toggleAnswer('a116')">答え・解説を表示</button>
  <div id="a116" class="answer">
    <strong>答え：ホウ素</strong><br><br>
    【解説】<br>
    ホウ素は植物の細胞壁形成や成長に必須。  
    ヒトでは必須元素ではない。
  </div>
</div>

<!-- 117 -->
<div class="question">
  <p>117. 次の説明文の中で誤っているものはどれか？</p>
  <p>K/Na 比は動物よりも植物で高い</p>
  <p>イネ科の植物はSiが多い</p>
  <p>Caは植物細胞のペクチンを固めるのに必要</p>
  <p>C/N比は動物や菌類で高く，植物で低い</p>
  <button onclick="toggleAnswer('a117')">答え・解説を表示</button>
  <div id="a117" class="answer">
    <strong>答え：C/N比は動物や菌類で高く，植物で低い</strong><br><br>
    【解説】<br>
    植物は炭素が多く含まれるため **C/N比は高い**。  
    動物や菌類は窒素が多く、C/N比は低い。  
    よってこの記述は誤り。
  </div>
</div>

<!-- 118 -->
<div class="question">
  <p>118. 次の（ア）と（イ）の組み合わせで正しいものを選択せよ。<br>
     ビタミンB12は（ア）を含む金属錯体であり，メチオニン合成酵素の（イ）として働く。</p>
  <button onclick="toggleAnswer('a118')">答え・解説を表示</button>
  <div id="a118" class="answer">
    <strong>答え：ア：Co　イ：補酵素</strong><br><br>
    【解説】<br>
    ビタミンB12（コバラミン）は中心に Co を持つ錯体。  
    メチオニン合成酵素の補酵素として働く。
  </div>
</div>

<!-- 119 -->
<div class="question">
  <p>119. リボソームの立体構造を保持するために利用される金属はどれか？</p>
  <button onclick="toggleAnswer('a119')">答え・解説を表示</button>
  <div id="a119" class="answer">
    <strong>答え：Mg</strong><br><br>
    【解説】<br>
    Mg²⁺ は rRNA の立体構造を安定化し、リボソームの構造保持に必須。
  </div>
</div>

<!-- 120 -->
<div class="question">
  <p>120. 次の（ア）と（イ）の組み合わせで正しいものを選択せよ。<br>
     光化学系（ア）において水が還元されることで H⁺ イオンが発生し、  
     ルーメンとストロマで濃度勾配が生じる。  
     そのためルーメン側がストロマ側より pH が（イ）くなる。</p>
  <button onclick="toggleAnswer('a120')">答え・解説を表示</button>
  <div id="a120" class="answer">
    <strong>答え：ア：II　イ：低</strong><br><br>
    【解説】<br>
    光化学系 II で水が酸化され H⁺ がルーメン側に蓄積 → pH が低くなる。  
    ストロマ側は相対的に pH が高い。
  </div>
</div>

<!-- 121 -->
<div class="question">
  <p>121. Mn-SOD：ア，Fe-SOD：イ，Cu/Zn-SOD：ウ の存在場所を答えよ。</p>
  <button onclick="toggleAnswer('a121')">答え・解説を表示</button>
  <div id="a121" class="answer">
    <strong>答え：Mn-SOD：ミトコンドリア，Fe-SOD：葉緑体，Cu/Zn-SOD：細胞質</strong><br><br>
    【解説】<br>
    Mn-SOD はミトコンドリア、Fe-SOD は葉緑体、  
    Cu/Zn-SOD は細胞質に存在する。
  </div>
</div>

<!-- 122 -->
<div class="question">
  <p>122. 次の説明に相当するミネラルを選択せよ。<br>
     DNA・RNA 合成や転写酵素に必要で、欠乏すると細胞分裂が抑制される。</p>
  <button onclick="toggleAnswer('a122')">答え・解説を表示</button>
  <div id="a122" class="answer">
    <strong>答え：Zn</strong><br><br>
    【解説】<br>
    Zn は多くの転写因子や DNA 合成酵素に必須。  
    欠乏すると味覚異常や成長障害が起こる。
  </div>
</div>

<!-- 123 -->
<div class="question">
  <p>123. 次の説明に相当する有害金属を選択せよ。<br>
     ベーキングパウダーや漬物の発色剤に利用されてきたが、  
     腎臓・膀胱への影響が確認され、摂取注意が呼びかけられている。</p>
  <button onclick="toggleAnswer('a123')">答え・解説を表示</button>
  <div id="a123" class="answer">
    <strong>答え：Al</strong><br><br>
    【解説】<br>
    アルミニウムは食品添加物として利用されてきたが、  
    健康影響が指摘され摂取注意が求められている。
  </div>
</div>

<!-- 124 -->
<div class="question">
  <p>124. 次の説明に相当する金属を選択せよ。<br>
     動物の皮の防腐処理「なめし」に利用されるが、  
     皮革産業が盛んな地域で環境汚染が問題となっている。</p>
  <button onclick="toggleAnswer('a124')">答え・解説を表示</button>
  <div id="a124" class="answer">
    <strong>答え：クロム</strong><br><br>
    【解説】<br>
    クロム(III)は皮のなめしに利用されるが、  
    廃液中で Cr(VI) に変化すると強い毒性を示すため問題となる。
  </div>
</div>

<!-- 125 -->
<div class="question">
  <p>125. 根粒菌が固定することができる大気中の成分は何か？</p>
  <button onclick="toggleAnswer('a1')">答え・解説を表示</button>
  <div id="a1" class="answer">
    <strong>答え：窒素</strong><br><br>
    【解説】<br>
    根粒菌は空気中の窒素（N₂）をアンモニアに変換する「窒素固定」を行う。  
    酸素や二酸化炭素は固定しない。
  </div>
</div>

<!-- 126 -->
<div class="question">
  <p>126. 水田土壌で酸化還元電位が下がると、二酸化炭素や酢酸から生成される物質は何か？</p>
  <button onclick="toggleAnswer('a2')">答え・解説を表示</button>
  <div id="a2" class="answer">
    <strong>答え：メタン</strong><br><br>
    【解説】<br>
    還元状態の水田土壌ではメタン生成菌が働き、CO₂ や酢酸からメタンが生成される。
  </div>
</div>

<!-- 127 -->
<div class="question">
  <p>127. プラズマ発光分光分析装置の略号は何か？</p>
  <button onclick="toggleAnswer('a3')">答え・解説を表示</button>
  <div id="a3" class="answer">
    <strong>答え：ICP</strong><br><br>
    【解説】<br>
    ICP（誘導結合プラズマ）は高温プラズマを用いて元素を発光させ、濃度を測定する装置。
  </div>
</div>

<!-- 128 -->
<div class="question">
  <p>128. スーパーオキシドジスムターゼによる反応で、酸素とともに生成する物質は何か？</p>
  <button onclick="toggleAnswer('a4')">答え・解説を表示</button>
  <div id="a4" class="answer">
    <strong>答え：過酸化水素</strong><br><br>
    【解説】<br>
    SOD はスーパーオキシド（O₂⁻）を酸素と過酸化水素（H₂O₂）に変換する酵素。
  </div>
</div>

<!-- 129 -->
<div class="question">
  <p>129. メチオニン・システインに含まれる元素（a）と、ビタミンB12の活性中心（b）の正しい組み合わせは？</p>
  <button onclick="toggleAnswer('a5')">答え・解説を表示</button>
  <div id="a5" class="answer">
    <strong>答え：a：イオウ、b：コバルト</strong><br><br>
    【解説】<br>
    メチオニンとシステインは含硫アミノ酸。  
    ビタミンB12 の中心金属はコバルト（Co）。
  </div>
</div>

<!-- 130 -->
<div class="question">
  <p>130. 元素ごとに1種類しか存在しないものはどれか？</p>
  <button onclick="toggleAnswer('a6')">答え・解説を表示</button>
  <div id="a6" class="answer">
    <strong>答え：陽子の数</strong><br><br>
    【解説】<br>
    陽子数（原子番号）は元素を決定する唯一の値。  
    中性子数や質量数は同位体により変化する。
  </div>
</div>

<!-- 131 -->
<div class="question">
  <p>131. リン（原子番号15）の放射性同位体 32P の中性子数と電子数は？</p>
  <button onclick="toggleAnswer('a7')">答え・解説を表示</button>
  <div id="a7" class="answer">
    <strong>答え：中性子数17、電子数15</strong><br><br>
    【解説】<br>
    質量数 32 − 陽子数 15 = 中性子数 17。  
    中性原子なので電子数は 15。
  </div>
</div>

<!-- 132 -->
<div class="question">
  <p>132. 1922年にノーベル物理学賞を受賞した人物は誰か？</p>
  <button onclick="toggleAnswer('a8')">答え・解説を表示</button>
  <div id="a8" class="answer">
    <strong>答え：ニールス・ボーア</strong><br><br>
    【解説】<br>
    ボーアは原子モデル（ボーア模型）を提案し、原子構造研究で受賞した。
  </div>
</div>

<!-- 133 -->
<div class="question">
  <p>9. ウランが核分裂した際、セシウムと同時に生成する元素は何か？</p>
  <button onclick="toggleAnswer('a9')">答え・解説を表示</button>
  <div id="a9" class="answer">
    <strong>答え：ルビジウム</strong><br><br>
    【解説】<br>
    核分裂では質量数の組み合わせが決まっており、Cs と Rb が対になることが多い。
  </div>
</div>

<!-- 134 -->
<div class="question">
  <p>10. 電子殻の M 殻に相当する主量子数はどれか？</p>
  <button onclick="toggleAnswer('a10')">答え・解説を表示</button>
  <div id="a10" class="answer">
    <strong>答え：3</strong><br><br>
    【解説】<br>
    K＝1、L＝2、M＝3 と主量子数が対応する。
  </div>
</div>

<!-- 135 -->
<div class="question">
  <p>135. 次の電子配置の元素は何か？<br>1s² 2s² 2p⁶ 3s² 3p⁶ 3d¹⁰ 4s² 4p¹</p>
  <button onclick="toggleAnswer('a11')">答え・解説を表示</button>
  <div id="a11" class="answer">
    <strong>答え：ガリウム（Ga）</strong><br><br>
    【解説】<br>
    4p¹ で終わる電子配置は第13族の Ga。  
    3d¹⁰ の充填後に 4s² 4p¹ となる。
  </div>
</div>

<!-- 136 -->
<div class="question">
  <p>136. 電子が低いエネルギー準位から順に軌道を埋めるという原理は何か？</p>
  <button onclick="toggleAnswer('a12')">答え・解説を表示</button>
  <div id="a12" class="answer">
    <strong>答え：構成原理</strong><br><br>
    【解説】<br>
    構成原理は電子が低いエネルギー準位から順に入るという量子力学の基本原理。
  </div>
</div>

<!-- 137 -->
<div class="question">
  <p>137. 最も融点が低い金属はCd,Cu,Zn,Agのうちどれか？</p>
  <button onclick="toggleAnswer('a13')">答え・解説を表示</button>
  <div id="a13" class="answer">
    <strong>答え：カドミウム（Cd）</strong><br><br>
    【解説】<br>
    Cd（321℃）は Cu、Zn、Ag より融点が低い。
  </div>
</div>

<!-- 138 -->
<div class="question">
  <p>138. 電子が高い準位に移る現象（ア）と、戻る際に光を（イ）する現象の正しい組み合わせは？</p>
  <button onclick="toggleAnswer('a14')">答え・解説を表示</button>
  <div id="a14" class="answer">
    <strong>答え：ア：励起　イ：放出</strong><br><br>
    【解説】<br>
    励起：電子がエネルギーを受けて高い準位へ移る。  
    放出：戻る際に光を放つ。
  </div>
</div>

<!-- 139 -->
<div class="question">
  <p>139. アルゴンと同じ電子配置となるイオンはCa²⁺,Ar,Cl⁻,Na<sup>+</sup>,S²⁻,Mg²⁺,F⁻どれか？</p>
  <button onclick="toggleAnswer('a15')">答え・解説を表示</button>
  <div id="a15" class="answer">
    <strong>答え：Ca²⁺ と Cl⁻</strong><br><br>
    【解説】<br>
    Ar は電子数 18。  
    Ca²⁺（20→18）、Cl⁻（17→18）となり同じ電子配置になる。
  </div>
</div>

<!-- 140 -->
<div class="question">
  <p>140. 元素の周期律を提案したロシアの科学者は誰か？</p>
  <button onclick="toggleAnswer('a16')">答え・解説を表示</button>
  <div id="a16" class="answer">
    <strong>答え：メンデレーエフ</strong><br><br>
    【解説】<br>
    原子量に基づく周期表を作成し、未知元素の存在まで予言した。
  </div>
</div>

<!-- 141 -->
<div class="question">
  <p>141. フッ素（1s² 2s² 2p⁵）の最外殻に存在する非共有電子対と不対電子の数は？</p>
  <button onclick="toggleAnswer('a17')">答え・解説を表示</button>
  <div id="a17" class="answer">
    <strong>答え：非共有電子対＝3、不対電子＝1</strong><br><br>
    【解説】<br>
    2p 軌道は 3つの軌道に 6電子入る構造。  
    F は 5電子 → 3軌道が 2電子で満たされ、残り 1軌道に 1電子。
  </div>
</div>

<!-- 142 -->
<div class="question">
  <p>142. 次のCr²⁺Cr³⁺Cr⁶⁺イオンをイオン半径の小さい順に並べた正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a18')">答え・解説を表示</button>
  <div id="a18" class="answer">
    <strong>答え：Cr⁶⁺ ＜ Cr³⁺ ＜ Cr²⁺</strong><br><br>
    【解説】<br>
    正電荷が大きいほど電子が強く引き寄せられ半径が小さくなる。  
    よって Cr⁶⁺ が最小、Cr²⁺ が最大。
  </div>
</div>

<!-- 143 -->
<div class="question">
  <p>143. 次のCa²⁺Cl⁻K⁺S²⁻のイオンをイオン半径の小さい順に並べた正しい組み合わせはどれか？</p>
  <button onclick="toggleAnswer('a19')">答え・解説を表示</button>
  <div id="a19" class="answer">
    <strong>答え：Ca²⁺ ＜ K⁺ ＜ Cl⁻ ＜ S²⁻</strong><br><br>
    【解説】<br>
    同じ電子数（18）を持つイオンでは、  
    正電荷が大きいほど半径が小さく、負電荷が大きいほど半径が大きい。
  </div>
</div>

<!-- 144 -->
<div class="question">
  <p>144. 電子親和力について正しい説明はどれか？何反応であり、同じ元素では何エネルギーよりエネルギーが小さい</p>
  <button onclick="toggleAnswer('a20')">答え・解説を表示</button>
  <div id="a20" class="answer">
    <strong>答え：発熱反応であり，同じ元素ではイオン化エネルギーよりエネルギーが小さい</strong><br><br>
    【解説】<br>
    電子親和力は電子を受け取るときに放出されるエネルギーで発熱反応。  
    イオン化エネルギーより一般に小さい。
  </div>
</div>

<!-- 145 -->
<div class="question">
  <p>145. 水素のスペクトル線のうち，可視光領域にある赤，青，藍，紫の色のスペクトル線は，それぞれ①656.2nm, ②486.1nm, ③434.0nm, ④410.1nmの波長を有する。これらの波長は図の上段にあるような比を持つ。</p>
  <p>分子の数列（9, 16, A, 36)と分母の数列（B, 12, 21,32)から，AとBに相当する数字を予想し，その組み合わせとして正しいものを選択せよ。</p>
  <img src="C:\Users\kaho owner\OneDrive - 三重大学\3年\html作り\無機化学3.1.png" height="300">
  <button onclick="toggleAnswer('a45')">答え・解説を表示</button>
  <div id="a45" class="answer">
    <strong>答え：A=25, B=5</strong><br><br>
    【解説】<br>
    分子：数字^2乗、分母：1×5,2×6,3×7,4×8
  </div>
</div>

<script>
  function toggleAnswer(id) {
    const el = document.getElementById(id);
    el.style.display = (el.style.display === 'block') ? 'none' : 'block';
  }
</script>

</body>
</html>


