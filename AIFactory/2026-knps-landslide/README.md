# KNPS Satellite Monitoring AI Challenge 2026 · Landslide

2026 국립공원 위성 모니터링 AI 챌린지 · 주제 2: 산사태 붕괴지 탐지 및 위험도 분석

**Team 나무를심읍시다** · **2nd / 81** · Top Excellence Award (최우수상)

[Competition](https://aifactory.space/ko/competitions/9305) · [Leaderboard](https://aifactory.space/ko/competitions/9305/leaderboard) · [Award notice](https://aifactory.space/ko/competitions/9305/posts/notice/253) · [Solution video](https://www.youtube.com/watch?v=b0QvfcnZS34&t=130s)

## Task

Hosted by the Korea National Park Service (국립공원공단) and run on AIFactory, Aug 31 – Sep 21, 2026. Each site comes with multi-date Sentinel-2 images (10 m, RGB and NIR) and a prior polygon that marks a recorded landslide. For every date, the model decides whether the scar is still visible and, if it is, draws its boundary. Nearly half of the answers are *not visible*, because vegetation grows back over the scars.

**Score** = 0.6 × presence macro-F1 + 0.4 × shape mIoU

## Results

| Leaderboard | Rank | Score |
| :--- | ---: | ---: |
| Public | 14th | 0.74144 |
| **Private** | **2nd / 81** | **0.72092** |

The final ranking used the private score (1st place: 0.72244).

## Approach

As summarized in AIFactory's [solution video](https://www.youtube.com/watch?v=b0QvfcnZS34&t=130s) (from 2:10):

- Presence and boundary are handled by separate parts.
- Presence: an image model, a time-series model and a tabular classifier decide together, using cues from every date of the same site.
- Boundary: several candidate masks are built for each scar, the best one is selected, and its edges are refined. Boundary accuracy on detected scars was the highest of the three winning teams.

## Code

Not released. Under the award terms, the rights to the winning model, including its weights and derived outputs, were transferred to the organizer.
