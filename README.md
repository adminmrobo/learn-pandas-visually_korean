**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 보면서 배우는 pandas

**카페·편의점·쇼핑몰 장부로 보는 명령어 72장**

카페 Koi · 동네 편의점 · 의류 쇼핑몰의 장부로 pandas 명령어 72개를 **표가 움직이는 그림**으로 보는 한 페이지 책입니다.
명령어마다 동작 그림, Colab에 그대로 붙여 넣는 코드, 실제 실행 결과가 함께 있습니다.

- 0장 한눈에 보는 groupby · 1장 불러오기와 살펴보기 · 2장 청소하기 · 3장 고르고 거르기 · 4장 새 열 만들기
- 5장 합치고 모양 바꾸기 · 6장 묶어서 집계하기 · 7장 numpy 계산 · 8장 차트 그리기 · 9장 저장하기
- 카드마다 주소가 있습니다: `.../#merge`, `.../#yf_download`

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages 로 열기
1. 이 폴더 내용을 repo 맨 위에 올립니다 (`index.html` 이 루트에 있어야 합니다).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## 캐릭터 그림
`assets/chars/` 에 PNG 를 넣으면 말풍선 옆에 자동으로 나타납니다. 파일 이름은 그 폴더의 README 를 보세요. 그림이 없어도 글자 배지로 완성된 페이지입니다.

## 고치고 다시 만들기
카드 하나는 `build/cards/NNN_<id>.py` 파일 하나입니다(설명, 코드, 동작 그림 단계, 대사).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
코드를 실제로 실행해 출력과 그림을 만들기 때문에, 페이지의 숫자는 항상 코드 결과와 같습니다.
pandas 2.2 기준(Colab 과 같은 출력)입니다. 예제 속 가게, 환율, 숫자는 모두 연습용으로 지어낸 값입니다.

---
제작 안상선 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
주판봇은 연구실 캐릭터이며, 극 중 대사는 비유일 뿐 투자 권유가 아닙니다.

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<repo>/` 에서 열립니다.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.

---

<a id="en"></a>

# Learn Pandas Visually

**72 pandas commands told through café, convenience store, and webshop ledgers**

A one-page book that shows 72 pandas commands as **animated tables**, using ledgers from Café Koi, a neighborhood convenience store, and a clothing webshop.
Each command comes with an animation, code you can paste straight into Colab, and the real output.

- Chapter 0 groupby at a glance · Chapter 1 Loading and inspecting · Chapter 2 Cleaning · Chapter 3 Selecting and filtering · Chapter 4 Creating new columns
- Chapter 5 Combining and reshaping · Chapter 6 Grouping and aggregating · Chapter 7 numpy calculations · Chapter 8 Drawing charts · Chapter 9 Saving
- Each card has an address: `.../#merge`, `.../#yf_download`

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered in the browser.
- Automatic switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address opens it as-is.
- Append something like `?lang=en` to the address to open it in that language directly.
- Language edition files are named in the form `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open directly |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Open with GitHub Pages
1. Upload the contents of this folder to the top of the repo (`index.html` must be at the root).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Character images
Put PNG files in `assets/chars/` and they appear automatically next to the speech bubbles. See the README in that folder for file names. Even without images, the page is complete with text badges.

## Editing and rebuilding
Each card is one file, `build/cards/NNN_<id>.py` (explanation, code, animation steps, dialogue).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Because the code is actually run to produce the output and figures, the numbers on the page always match the code's results.
Based on pandas 2.2 (same output as Colab). The shops, exchange rates, and numbers in the examples are all invented values for practice.

---
Made by Ahn, Sang-Sun · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot is a lab character, and the lines it speaks are metaphors, not investment advice.

---

<a id="zh"></a>

# 边看边学 pandas

**用咖啡店、便利店、服装商城的账本学习 72 个命令**

这是一本单页图书，用咖啡店 Koi、附近便利店和服装商城的账本，通过**表格移动的图**介绍 72 个 pandas 命令。
每个命令都配有动作示意图、可直接粘贴到 Colab 的代码以及实际运行结果。

- 第 0 章 一览 groupby · 第 1 章 读取与查看 · 第 2 章 清理 · 第 3 章 选择与筛选 · 第 4 章 创建新列
- 第 5 章 合并与改变形状 · 第 6 章 分组汇总 · 第 7 章 numpy 计算 · 第 8 章 绘制图表 · 第 9 章 保存
- 每张卡片都有地址：`.../#merge`、`.../#yf_download`

## 语言

本系列提供韩文原版和 6 个外文版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言是受支持的语言，会切换到对应语言版。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## 用 GitHub Pages 打开
1. 将此文件夹的内容上传到仓库最顶层（`index.html` 必须位于根目录）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 约 1~2 分钟后可在 `https://<계정>.github.io/<repo>/` 打开。

## 角色插图
将 PNG 放入 `assets/chars/`，即可自动显示在对话框旁。文件名请参考该文件夹的 README。即使没有图片，文字标签也能让页面完整显示。

## 修改并重新生成
每张卡片对应一个 `build/cards/NNN_<id>.py` 文件（说明、代码、动作示意图步骤、台词）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
因为会真正运行代码来生成输出和图表，页面中的数字始终与代码结果一致。
基于 pandas 2.2（与 Colab 输出一致）。示例中的店铺、汇率和数字均为练习用的虚构值。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 保留所有权利。
算盘宝是实验室角色，剧中台词只是比喻，并非投资建议。

---

<a id="ja"></a>

# パンダで学ぶpandas

**カフェ・コンビニ・ショッピングモールの帳簿で見る命令72種**

カフェKoi・近所のコンビニ・衣料品ショッピングモールの帳簿で、pandasの命令72個を**表が動く図**で見る1ページの本です。
命令ごとに動きの図、Colabにそのまま貼れるコード、実際の実行結果が揃っています。

- 0章 一目でわかるgroupby · 1章 読み込みと確認 · 2章 掃除 · 3章 選んでふるう · 4章 新しい列を作る
- 5章 結合と形の変更 · 6章 まとめて集計 · 7章 numpyの計算 · 8章 グラフを描く · 9章 保存する
- カードごとにアドレスがあります：`.../#merge`、`.../#yf_download`

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルの名前は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pagesで開く
1. このフォルダの中身をrepoの一番上にアップロードします（`index.html` がルートにある必要があります）。
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## キャラクターの絵
`assets/chars/` にPNGを入れると、吹き出しの横に自動で表示されます。ファイル名はそのフォルダのREADMEを見てください。絵がなくても文字のバッジで完成したページです。

## 直して作り直す
カード1つは `build/cards/NNN_<id>.py` ファイル1つです（説明、コード、動きの図の段階、せりふ）。
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
コードを実際に実行して出力と図を作るため、ページの数字は必ずコードの結果と一致します。
pandas 2.2基準（Colabと同じ出力）です。例に出てくる店、為替、数字はすべて練習用に作った値です。

---
制作 安相善 (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
アバボットは研究室のキャラクターで、劇中のせりふは例えであり投資の勧めではありません。

---

<a id="uz"></a>

# Pandas bilan oʻrganing

**Kafe, mahalla do‘koni va kiyim-kechak do‘koni daftarlarida 72 ta buyruq**

Koi kafesi · mahalla do‘koni · kiyim do‘koni daftarlari orqali pandas buyruqlarining 72 tasini **jadval harakatlanadigan rasmlar** bilan ko‘rsatadigan bir sahifali kitob.
Har bir buyruqda harakat rasmi, Colab’ga nusxalab qoʻyiladigan kod va haqiqiy ijro natijasi bor.

- 0-bob groupby’ning qisqacha koʻrinishi · 1-bob yuklash va koʻrib chiqish · 2-bob tozalash · 3-bob tanlash va filtrlash · 4-bob yangi ustun yaratish
- 5-bob birlashtirish va shaklni oʻzgartirish · 6-bob guruhlab yigʻish · 7-bob numpy hisoblari · 8-bob grafik chizish · 9-bob saqlash
- Har bir kartochkaning manzili bor: `.../#merge`, `.../#yf_download`

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada koʻriladi.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha sahifa ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilga oid fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## GitHub Pages orqali ochish
1. Bu papka mazmunini repo’ning eng yuqori qismiga yuklang (`index.html` ildizda boʻlishi kerak).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 1–2 daqiqadan soʻng `https://<계정>.github.io/<repo>/` manzilida ochiladi.

## Qahramon rasmlari
`assets/chars/` papkasiga PNG qoʻyilsa, nutq pufakchasi yonida avtomatik chiqadi. Fayl nomlari oʻsha papkadagi README’da. Rasm boʻlmasa ham harfli belgilar bilan sahifa toʻliq ishlaydi.

## Tahrirlash va qayta yaratish
Har bir kartochka bitta `build/cards/NNN_<id>.py` fayl (tavsif, kod, harakat bosqichlari, replikalar).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Kod haqiqatda ishga tushirilib chiqish va rasmlar yaratiladi, shuning uchun sahifadagi raqamlar har doim kod natijasi bilan bir xil.
pandas 2.2 asosida (Colab bilan bir xil chiqish). Misoldagi doʻkon, kurs va raqamlar hammasi mashq uchun oʻylab topilgan qiymatlar.

---
Muallif Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 Barcha huquqlar himoyalangan.
Hisob robot — laboratoriya qahramoni, sahna replikalari faqat tasvir, investitsiya tavsiyasi emas.

---

<a id="ru"></a>

# Учимся на примерах: pandas

**72 команды на примерах кафе, магазина у дома и магазина одежды**

Одностраничная книга о 72 командах pandas на примере документов кафе Koi, магазина у дома и магазина одежды, с **картинками, где таблица движется**.
У каждой команды есть картинка действия, код, который вставляется в Colab без изменений, и реальный результат.

- Глава 0 — groupby в общих чертах · Глава 1 — загрузка и первый взгляд · Глава 2 — очистка · Глава 3 — выбор и фильтрация · Глава 4 — новые столбцы
- Глава 5 — объединение и смена формы · Глава 6 — группировка и агрегация · Глава 7 — вычисления numpy · Глава 8 — графики · Глава 9 — сохранение
- У каждой карточки есть адрес: `.../#merge`, `.../#yf_download`

## Язык

Эта серия доступна на корейском (исходная версия) и на шести иностранных языках.

- Выбор: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница переходит на версию для этого языка. Если открыт адрес перевода, он открывается сразу.
- Чтобы открыть сразу нужный язык, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Открыть через GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (`index.html` должен лежать в корне).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Через 1–2 минуты страница откроется по адресу `https://<계정>.github.io/<repo>/`.

## Картинки персонажей
Положите PNG в `assets/chars/`, и они появятся рядом с репликами. Названия файлов — в README этой папки. Даже без картинок страница полностью работает с текстовыми значками.

## Изменение и пересборка
Каждая карточка — это один файл `build/cards/NNN_<id>.py` (описание, код, шаги картинки действия, реплики).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Код реально запускается, и вывод и картинки создаются заново, поэтому цифры на странице всегда совпадают с результатом кода.
Основано на pandas 2.2 (тот же вывод, что в Colab). Магазины, курсы валют и цифры в примерах придуманы для учебных целей.

---
Автор Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
Робот-счётчик — персонаж лаборатории, и его реплики — лишь образ, а не инвестиционная рекомендация.

---

<a id="vi"></a>

# Học pandas qua hình ảnh

**72 lệnh pandas qua sổ sách quán cà phê, cửa hàng tiện lợi và trung tâm thương mại**

Đây là cuốn sách một trang, dùng sổ của quán cà phê Koi · cửa hàng tiện lợi gần nhà · shop thời trang để học 72 lệnh pandas bằng **hình bảng chuyển động**.
Mỗi lệnh có hình minh họa động, mã dán thẳng vào Colab và kết quả chạy thực tế.

- Chương 0 groupby tổng quan · Chương 1 đọc dữ liệu và xem qua · Chương 2 làm sạch · Chương 3 chọn và lọc · Chương 4 tạo cột mới
- Chương 5 gộp và đổi hình dạng · Chương 6 gom nhóm và tổng hợp · Chương 7 tính toán numpy · Chương 8 vẽ biểu đồ · Chương 9 lưu file
- Mỗi thẻ có địa chỉ riêng: `.../#merge`, `.../#yf_download`

## Ngôn ngữ

Loạt sách này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: Dùng hộp 🌐 Chọn ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/learn-pandas-visually_korean/index.vi.html) |
<!-- /i18n:langtable -->

## Mở bằng GitHub Pages
1. Đưa nội dung thư mục này lên đầu repo (`index.html` phải nằm ở thư mục gốc).
2. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. Sau 1~2 phút, trang sẽ mở được tại `https://<계정>.github.io/<repo>/`.

## Hình nhân vật
Đặt PNG vào `assets/chars/` sẽ tự xuất hiện cạnh bong bóng thoại. Tên file xem README trong thư mục đó. Dù không có hình, trang vẫn hoàn chỉnh với huy hiệu chữ.

## Chỉnh sửa và tạo lại
Mỗi thẻ là một file `build/cards/NNN_<id>.py` (mô tả, mã, các bước hình động, lời thoại).
```bash
pip install -r build/requirements.txt
python build/build.py            # 모든 카드 실행 → index.html, assets/img/*.png 다시 생성
python build/build.py merge      # 카드 하나만 시험 (build/_preview/merge.json)
```
Vì mã được chạy thật để tạo đầu ra và hình, các con số trên trang luôn khớp với kết quả mã.
Theo pandas 2.2 (cho đầu ra giống Colab). Cửa hàng, tỷ giá và con số trong ví dụ đều là giá trị hư cấu để luyện tập.

---
Thực hiện Ahn Sangsun (Ahn, Sang-Sun) · sangsun.ahn@gmail.com · © 2026 All rights reserved.
AbaBot là nhân vật của phòng thí nghiệm, lời thoại chỉ là ví von, không phải khuyến nghị đầu tư.
