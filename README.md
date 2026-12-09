# Do you want some ___? 🍕 (초등 4학년 음식 영어 웹 앱)

3학년용 [What color is it?](https://github.com/z2x3c4v5/3rd_What_Color_Is_It) 앱을 바탕으로 만든 4학년용 앱입니다.

- **대상**: 초등학교 4학년
- **표현**: `Do you want some ____?` – `Yes, please.` / `No, thanks.`
- **주소(GitHub Pages)**: https://z2x3c4v5.github.io/4th_Do_You_Want_Some/

## 음식 23가지
| 구분 | 단어 |
|---|---|
| 📘 교과서 (7) | milk, snack, beef, hamburger, spaghetti, pizza, chicken |
| ✨ 새 단어 (16) | cake, cookies, ice cream, juice, bread, popcorn, French fries, donuts, grapes, strawberries, chocolate, sandwiches, hot dogs, pancakes, watermelon, cheese |

## 화면 구성
1. **음식 보고 듣고 고르기**
   - 음식 사진을 누르면 단어 → "Do you want some pizza?" → 친구가 랜덤으로 "Yes, please." / "No, thanks." (말풍선 표시), 단어를 누르면 단어만 읽어 줍니다.
   - 💖 먹고 싶어요! 로 5가지를 고르면 자동으로 말하기 화면으로 넘어가 첫 질문을 읽어 줍니다.
   - 전체 / 교과서 단어 / 새로운 단어 보기 버튼
2. **Do you want some ~? 말하기**
   - 질문 말풍선 + 대답 고르기(🙆 Yes, please. / 🙅 No, thanks.)
   - 🎤 질문 말해 보기, 🎤 대답 말해 보기 (크롬 음성 인식) → 음식마다 별 2개, 모두 모으면 축하 화면
   - ▶ 자동 연습: 음식마다 앱이 **내가 물어볼 차례 / 내가 대답할 차례**를 정해 주고, 7초 동안 말할 시간을 줍니다. 친구(앱) 대답은 Yes, please. / No, thanks. 중 랜덤

3. **✏️ 공책에 적어보기**
   - 고른 음식 5개로 만든 단어와 문장(`Do you want some pizza?`)을 **영어 공책 4줄** 위에 보여 줍니다. 학습지 1번 표와 같은 순서(음식 1~5 / 단어 / 물어보는 문장)라 그대로 보고 적을 수 있어요.
   - 아래에 `Do you want some ______ ?` / `Yes, please.` / `No, thanks.` 줄도 있어요.
   - 공책 줄을 누르면 읽어 줍니다.
   - 글꼴: 호주 초등 필기체 교육용 글꼴 [Edu NSW ACT Foundation](https://fonts.google.com/specimen/Edu+NSW+ACT+Foundation) (바른 인쇄체, SIL OFL 1.1 – `fonts/OFL.txt`). 소문자 몸통 : 키 큰 글자 : 꼬리 비율이 약 1 : 2 : 1이라 영어 공책 4줄에 맞게 써집니다.

## 저장 (쿠키)
- 학생이 고른 음식, 들어 본 음식, 별, 바꾼 사진 번호는 **쿠키**(1년 유지, 경로 `/4th_Do_You_Want_Some/`)에 저장되어 다시 열어도 그대로 남습니다. localStorage에도 함께 저장합니다.
- 사진 주소 목록은 크기가 커서 localStorage에만 저장합니다.

## 사진
- 실행할 때 **위키백과(Wikipedia) 문서의 대표 사진**을 불러옵니다. (영어 위키 → 한국어 위키 순서)
- 사진 오른쪽 아래 🔁 를 누르면 같은 문서의 다른 사진으로 바꿀 수 있고, 고른 사진은 브라우저에 저장됩니다.
- 인터넷이 안 되거나 사진을 못 찾으면 이모지가 대신 보입니다.
- 사진 문서를 바꾸려면 `index.html` 의 `FOODS` 목록에서 `wiki`(영어 위키 문서 이름), `kowiki` 값을 고치면 됩니다.

## 학습지
`worksheets/4학년_음식단원_Survey_Do_you_want_some.hwpx`
- 3학년 색깔 학습지를 4학년 음식 단원용으로 바꾼 것 (QR 코드는 위 GitHub Pages 주소로 연결)

## 배포 (GitHub Pages)
저장소 **Settings → Pages → Branch** 에서 `main` / `(root)` 를 고르고 저장하면 위 주소로 열립니다.
