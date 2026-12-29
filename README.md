![E-M1X AF Simulator](cover.svg)

# E-M1X AF Simulator

**한국어**　|　**[English version ↗](README.en.md)**　|　[English below ↓](#english)

**추적 표시가 피사체 위에 있어도 초점은 벗어날 수 있을까요?**

Olympus OM-D E-M1X의 순정 AF 추적 동작을 연구한 결과입니다. 브라우저에서 합성 장면 **135개, 총 9,720프레임**을 재생하며 AF 영역의 중심과 렌즈 위치를 따로 살펴볼 수 있습니다.

> **V5.5 · 순정 기준 결과 재생기**  
> 순정 MN 프로세서의 추적 코드 일부를 실행하고 영상 비교, 위상차 신호, 렌즈 움직임을 모델로 계산했습니다. 이 공개본에는 계산이 끝난 데이터와 재생기만 들어 있습니다. 펌웨어, 실행 엔진, 변경 알고리즘은 포함하지 않습니다.

## 바로 실행하기

1. [저장소 ZIP 다운로드](https://github.com/diesiraeq-lab/em1x-af-simulator/archive/refs/heads/main.zip) 후 압축을 풉니다.
2. 같은 폴더에 data.js를 둔 채 **index.html**을 브라우저에서 엽니다. 별도 설치나 카메라 연결은 필요 없습니다.
3. 재생을 누르거나 슬라이더를 움직여 흰 사각형과 AF 중심을 비교합니다. 아래 그래프의 흰 선은 피사체 깊이, 주황 선은 렌즈 위치입니다.

## 첫 실험 · 추적과 초점의 차이

기본 설정에서 **위상차 유효점**만 바꿔 보세요. 피사체 폭은 58 px, 이동 속도는 2배, 중간 영상 폭은 640 px입니다.

| 위상차 유효점 | AF 중심이 피사체 안 | 렌즈와 피사체의 깊이 차이 ≤ 0.05 | 두 조건 동시 충족 |
| --- | ---: | ---: | ---: |
| 94–109개 | 72/72 | 41/72 | 41/72 |
| 28개 | 72/72 | 11/72 | 11/72 |
| 없음 | 72/72 | 0/72 | 0/72 |

세 조건 모두 AF 중심은 72프레임 내내 피사체 안에 있었습니다. 그러나 모델에서 유효한 위상차 신호가 없으면 이전 렌즈 명령을 유지합니다. 이때 렌즈 위치는 한 번도 피사체 깊이에 충분히 가까워지지 않았습니다.

**이 수치는 합성 장면의 프레임 수입니다.** 실제 촬영 성공률이나 카메라 성능 개선 폭으로 해석할 수 없습니다.

## 실험 설계

- 균일한 배경 위에서 정사각형이 좌우로 움직입니다. 50 Hz로 72프레임을 계산하며 0부터 센 프레임 번호 28과 52에서 상대 깊이가 0.38 → 0.65 → 0.42로 바뀝니다.
- 피사체 폭 5종 × 이동 속도 3종 × 중간 영상 폭 3종 × 위상차 조건 3종을 조합했습니다. 이전 프레임의 추적 결과와 렌즈 위치가 다음 계산에 반영됩니다.
- 렌즈 응답은 시정수 41 ms인 1차 지연 모델입니다. 상대 깊이 오차 0.05는 비교용 기준이며 실제 거리 단위가 아닙니다. 화면은 좌표를 그린 도식입니다.

## 데이터 다시 확인하기

[전체 집계 CSV](summary.csv) · [프레임 데이터](data.js) · [재생기 소스](index.html)

CSV의 ratio는 피사체 크기 배율, speed는 이동 속도 배율, input_width는 중간 영상 폭, phase는 위상차 조건입니다. inside와 near는 각각 위치와 깊이 조건을 충족한 프레임 수이며 both는 두 조건의 교집합입니다. mean_x_error_px는 AF 중심과 표적 중심 사이의 평균 가로 절대 오차입니다.

data.js에서 각 실험의 키는 ratio/speed/input_width/phase 순서입니다. 프레임 배열에는 표적 중심 X, 표적 폭, AF 중심 X와 Y, 표적 깊이, 렌즈 위치, 유효점 수, 위치 판정, 깊이 판정이 차례로 들어 있습니다. 표적 중심 Y는 240으로 고정됩니다.

---

Olympus 및 OM SYSTEM과 독립적으로 진행하는 개인 연구입니다.

---

## English

**Can the camera keep the tracking marker on a subject while the subject is out of focus?**

Explore how the Olympus OM-D E-M1X tracks a moving subject with its stock firmware. Replay **135 synthetic scenarios covering 9,720 frames** in your browser and compare the center of the autofocus (AF) area with the lens position.

> **V5.5 · Stock AF simulation viewer**  
> We ran part of the stock tracking code for the MN processor and modeled image matching, phase detection, and lens motion. This release includes the viewer and precomputed results. It excludes the firmware, simulation engine, and modified algorithms.

### Run the viewer

1. [Download the ZIP](https://github.com/diesiraeq-lab/em1x-af-simulator/archive/refs/heads/main.zip) and extract it.
2. Keep `data.js` in the same folder as **index.html** and open **index.html** in your browser. No installation or camera connection is required.
3. Press **재생** (Play) or drag the slider. The white square represents the subject, and the cross marks the center of the AF area. The graph below shows subject depth in white and lens position in orange.

The viewer controls are in Korean. From top to bottom, the menus set subject width (피사체 폭), motion speed (이동 속도), intermediate image width (중간 영상 폭), and valid phase-detection points (위상차 유효점).

### First experiment · Tracking and focus

Start with the default settings and change only **위상차 유효점** (valid phase-detection points). Keep the subject width at 58 px, motion speed at 2×, and intermediate image width at 640 px.

| Valid phase-detection points | AF center inside subject | Absolute depth error ≤ 0.05 | Both conditions met |
| --- | ---: | ---: | ---: |
| 94–109 | 72/72 | 41/72 | 41/72 |
| 28 | 72/72 | 11/72 | 11/72 |
| None (없음) | 72/72 | 0/72 | 0/72 |

The AF center stayed inside the subject for all 72 frames in each run. When no valid phase-detection signal was available, the model retained the previous lens command. The lens position never came within 0.05 of the subject depth in that run.

**These counts describe frames in a synthetic scene.** They cannot establish real-world focus accuracy or demonstrate a performance gain on the camera.

### Experiment design

- A square moves horizontally against a uniform background. Each run covers 72 frames at 50 Hz. Counting from frame 0, relative subject depth starts at 0.38, changes to 0.65 at frame 28, and returns to 0.42 at frame 52.
- Five subject widths, three motion speeds, three intermediate image widths, and three phase-detection conditions yield 135 combinations. The tracking result and lens position from each frame feed into the next calculation.
- A first-order lag model with a 41 ms time constant represents lens response. The 0.05 threshold is a tolerance on a relative depth scale with no physical distance units. The viewer draws a schematic from recorded coordinates.

### Explore the data

[Summary CSV](summary.csv) · [Frame data](data.js) · [Viewer source](index.html)

In the CSV, `ratio` is the subject size multiplier, `speed` is the motion speed multiplier, `input_width` is the intermediate image width, and `phase` identifies the phase-detection condition. The columns `inside`, `near`, and `both` count frames that meet the position criterion, the depth criterion, or both, respectively. The column `mean_x_error_px` gives the mean absolute horizontal distance in pixels between the AF center and the subject center.

In `data.js`, each run uses a key in the form `ratio/speed/input_width/phase`. Each frame stores the following values in order.

`[subject center X, subject width, AF center X, AF center Y, subject depth, lens position, valid point count, inside, near]`

The subject center stays at Y = 240.

This is an independent research project with no affiliation with Olympus or OM SYSTEM.

---

## 연구 후원 · Support this research

이 연구가 도움이 되었다면 [Buy Me a Coffee에서 후원하기](https://buymeacoffee.com/builtforwild)를 누르거나 아래 QR 코드를 스캔해 주세요.

If you found this research useful, [buy me a coffee](https://buymeacoffee.com/builtforwild) or scan the QR code below.

[![Buy Me a Coffee · builtforwild](support.svg)](https://buymeacoffee.com/builtforwild)
