# Seonyeok Lee · 이선역

I study Human-AI Engineering at Sangmyung University. I’m interested in how people check what an AI model tells them. In two of my projects, that meant making it easy to replay part of a phone call or find the sentence behind a news headline.

[Portfolio](https://unruly-dry-73b.notion.site/2b43234059b9806c86f0cf79501b0bf6) · [LinkedIn](https://www.linkedin.com/in/leeseonyeok/) · [Email](mailto:leesunyeok@gmail.com)

## Korean headline verification

I tested two headlines for each of 120 fictional news articles. One matched the article. The other changed a detail like a number or who qualified for a benefit.

I set aside 60 of the 240 headlines for human review and counted how many misleading ones slipped through. With either A.X or Phi-4-mini doing a second check, no misleading headlines slipped through in the original order. When I reversed the order, one slipped through in each run.

[Experiment code](https://github.com/LEESY-X/korean-headline-verifier-study) · [Results](https://github.com/LEESY-X/korean-headline-verifier-study/blob/main/results.md)

## HEX · 제목을 다시 읽다

A headline promises ₩200,000. The article says “up to ₩200,000.” In HEX, you record your first impression, check the relevant passage, then decide whether to change your answer.

I led a team of six and planned how we’d use AI in the review process. We placed fifth out of 38 teams at TRAITHON 2026 and received the AI System Lifecycle Process Award.

[Try the demo](https://leesy-x.github.io/hex-review-demo/) · [Demo code](https://github.com/LEESY-X/hex-review-demo) · [Competition recap](https://www.linkedin.com/feed/update/urn:li:activity:7540826088420315138/)

## Umsal · 엄살

If a family member mentions they’ve been waking up at night, you might want to ask how they’re sleeping the next time you call. Umsal summarizes calls on your Android phone and lets you replay the part of the conversation behind each summary.

I led our seven-person team as PM, evaluated models, and integrated them into the Android app. During testing on a Galaxy Z Flip7, I cut processing time for the same 62.1-second recording from 86.43 seconds to 37.73 seconds.

[Slides (PDF)](https://github.com/LEESY-X/LEESY-X/blob/main/umsal-presentation.pdf) · [Project notes](https://www.linkedin.com/feed/update/urn:li:activity:7540808486809600000/)

## Solar wind forecasting · 태양풍 예측

Our three-person team used 20 images of the Sun’s corona and 20 past wind speed readings to forecast solar wind speeds 6 to 72 hours ahead. I led the team, worked on the models, and checked that we could reproduce the results before submitting.

We ranked seventh on the leaderboard. After the judges reviewed our code and checked reproducibility, we finished second (지구상) in the 3rd Astronomy and Space AI Competition (제3회 천문우주 AI 경진대회).

[Training notebook](https://github.com/LEESY-X/solar-wind-forecast/blob/main/solar-wind.ipynb) · [Repository](https://github.com/LEESY-X/solar-wind-forecast)

## Small tools

- [Tuition Clock · 등록금 시계](https://leesy-x.github.io/tuition-clock/) spreads your tuition over the semester and shows the running total, second by second.
- [Galaxy Book Widget](https://github.com/LEESY-X/galaxy-book-widget) shows CPU, memory, battery, and network activity in a small Windows widget for the Galaxy Book3 Pro.
