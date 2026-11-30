# experiments — 견과류 OBB 검출 모델 학습 실험

[← 메인 README](../README.md) · [프로덕트 보고서](../docs/report/README.md)

> 로봇이 쓰는 YOLOv8-OBB 가중치를 만든 학습 실험 두 건(nano, small)의 스크립트·라벨·학습 로그·최종 가중치를 보관한다.
> ROS 패키지가 아니며(각 하위 디렉토리에 `COLCON_IGNORE`), 운영 코드와의 접점은 **`cobot_OD_obb_nano/train_phase2_20260504_173049/weights/best.pt` 한 파일**이다.

---

## 1. 한눈에 보기

| 항목 | 내용 |
|---|---|
| 과제 | 4종 견과류(almond, cashew, pistachio, walnut)의 회전 사각형(OBB) 검출 |
| 데이터 | 446장(640×480), 3,559 인스턴스, 24개 촬영 소스 |
| 실험 | exp_03 = YOLOv8n-OBB(`cobot_OD_obb_nano`), exp_04 = YOLOv8s-OBB(`cobot_OD_obb_small`) |
| 학습 방식 | 2단계: 640 px 일반 학습 → 800 px 미세 조정 |
| 운영 모델 | **nano Phase 2 `best.pt`** (test mAP@0.5 = 0.992, mAP@0.5:0.95 = 0.872) |
| 학습 환경 | Windows 11, RTX 5060 Laptop 8 GB, Python 3.12.10, PyTorch 2.12.0+cu128, Ultralytics 8.4.43 (실험 리포트 기재) |
| 상세 리포트 | [experiment_03.md](cobot_OD_obb_nano/experiment_03.md), [experiment_04.md](cobot_OD_obb_small/experiment_04.md) (실행 직후 작성된 원본) |

본 문서의 성능 수치는 모두 위 두 리포트와 리포지토리에 남아 있는 `results.csv`, `args.yaml`, `dataset_stats.json` 에서 옮긴 것이다. 새로 측정한 값은 없다. 예외는 [부록 A](#부록-a-obb-이전-단계--축-정렬aabb-실험-기록)의 축 정렬(AABB) 실험 수치로, 리포지토리에 산출물이 없어 팀원의 기술 정리 문서에서 옮겼다.

```mermaid
flowchart LR
    A["촬영 소스 24개<br/>OBB 라벨"] --> B["merge_datasets.py<br/>통합, 클래스 ID 표준화"]
    B --> C["analyze_dataset.py<br/>분포 점검"]
    C --> D["split_dataset.py<br/>소스별 층화 8:1:1"]
    D --> E["yolo_train.py Phase 1<br/>640 px, 강한 증강"]
    E --> F["yolo_train.py Phase 2<br/>800 px, 미세 조정"]
    F --> G["val, test 평가"]
    G --> H["inference_tune.py<br/>conf, iou 스윕"]
    G --> I["visualize_results.py"]
    F --> J["best.pt"]
    J --> K["cobot_object_detection<br/>리졸버, setup.py, Dockerfile"]
```

---

## 2. 디렉토리 구성

```
experiments/
├── cobot_OD_obb_nano/                       # exp_03 — YOLOv8n-OBB (운영 모델)
│   ├── experiment_03.md                     # 실행 리포트
│   ├── merge_datasets.py  analyze_dataset.py  split_dataset.py
│   ├── yolo_train.py  inference_tune.py  visualize_results.py
│   ├── data.yaml  dataset_stats.json
│   ├── train/labels (351)  valid/labels (40)  test/labels (55)
│   ├── train_phase1_20260504_173049/        # args.yaml, results.csv
│   └── train_phase2_20260504_173049/        # args.yaml, results.csv, weights/best.pt (6.6 MB)
└── cobot_OD_obb_small/                      # exp_04 — YOLOv8s-OBB (대안, 미사용)
    ├── experiment_04.md
    ├── (동일한 스크립트 6종)
    ├── data.yaml  data_extra.yaml  dataset_stats.json
    ├── train/labels (351)  valid/labels (40)  test/labels (40)  test_extra/labels (15)
    ├── train_phase1_20260505_203819/
    └── train_phase2_20260505_203819/        # weights/best.pt (23.3 MB)
```

### 리포지토리에 있는 것과 없는 것

`.gitignore` 가 이 디렉토리의 `*.jpg`, `*.png`, `*.cache`, 그리고 최종 `best.pt` 두 개를 제외한 모든 `*.pt` 를 배제한다.

| 구분 | 보관 여부 |
|---|---|
| 라벨(`*.txt`, 892개), 스크립트 12개, `args.yaml`, `results.csv`, `dataset_stats.json`, 최종 `best.pt` 2개 | **있음** |
| 학습 이미지, 시각화 PNG, Phase 1 가중치, `last.pt` | 없음(gitignore) |
| `val_*/`, `test_*/`, `conf_sweep_*.csv`, `visualizations/`, 학습 로그 | 없음(2026-05-08 정리 때 제거 — [docs/cleanup_deletion_proposal.md](../docs/cleanup_deletion_proposal.md)) |

따라서 실험 리포트 §8 "산출물" 트리에 나오는 항목 중 일부는 현재 리포지토리에 없다. 또한 **이미지가 없으므로 이 리포지토리만으로는 학습을 재현할 수 없다**(§7).

---

## 3. 데이터셋

### 3.1 구성 (`dataset_stats.json`)

| 항목 | 값 |
|---|---|
| 이미지 | 446장, 전부 640×480 |
| 인스턴스 | 3,559개 (이미지당 평균 7.98, 최소 1, 최대 16) |
| 빈 라벨 / 형식 오류 | 0 / 0 |
| 라벨 형식 | `class x1 y1 x2 y2 x3 y3 x4 y4` (정규화 좌표, 꼭짓점 4개) |

| 소스 그룹 | 장수 | 의도 |
|---|---:|---|
| 단일 클래스 `almond` / `cashew` / `pistachio` / `walnut` | 50 / 49 / 51 / 50 | 클래스별 기본 외형 |
| `*_major` 4종 | 각 9 | 한 클래스가 다수인 혼합 장면 |
| `rb_*` 3종 균등(4조합) | 60 | 혼합 장면 |
| `rb_*` 2종 균등(6조합) | 60 | 혼합 장면 |
| `rd_dense_*` (5조합) | 40 | **밀집 장면**(붙어 있는 견과류) |
| `extra_cashew` | 50 | 다른 날 촬영한 별도 세션(2026-05-04) — 일반화 평가용 |

| 클래스 | 인스턴스 | 포함 이미지 | 크기 분포 (small / medium / large) |
|---|---:|---:|---|
| almond | 745 | 182 | 52 / 677 / 16 |
| cashew | 1,150 | 235 | 9 / 1,086 / 55 |
| pistachio | 900 | 236 | 42 / 830 / 28 |
| walnut | 764 | 207 | 9 / 636 / 119 |

크기 구간은 640×480 기준 외접 박스 한 변이 32 px 미만 / 32–96 px / 96 px 이상이다. 전체의 약 91% 가 medium 이다.

이미지 파일명은 `<소스>__<YYYYMMDD_HHMMSS>_<x>_<y>_<z>_jpg.rf.<해시>` 형태다. 타임스탬프와 TCP 좌표가 붙는 앞부분은 [nuts_data_recording](../nuts_data_recording/README.md) 의 저장 규칙과 같고, `.rf.<해시>` 접미사와 소스 폴더명의 `.yolov8-obb` 는 라벨링 도구의 내보내기 규칙으로 보인다(파일명에서 추정한 것이며 도구명은 문서에 남아 있지 않다).

### 3.2 분할

일반 23개 소스는 소스별 층화 8:1:1, `extra_cashew` 는 7:0:3 으로 나눈다(seed 42).

| split | exp_03 (nano) | exp_04 (small) |
|---|---:|---:|
| train | 351 | 351 |
| valid | 40 | 40 |
| test | **55** (일반 40 + extra 15 혼합) | **40** (일반만) |
| test_extra | — | **15** (extra_cashew 단독) |

exp_03 은 "처음 보는 촬영 세션"을 test 에 섞어 넣었고, exp_04 는 이를 별도 split 으로 떼어 도메인 차이를 따로 쟀다. **두 실험의 test 집합이 다르므로 test 수치를 그대로 맞비교하면 안 된다.**

### 3.3 exp_04 에서 추가된 데이터 정제

통합 단계에서 `[0, 1]` 범위를 미세하게 벗어난 좌표(부동소수 경계 오차) 16줄을 클리핑했다. exp_03 에서는 이 줄들이 학습기에서 무효 라벨로 처리될 수 있었다.

### 3.4 라벨링 과정

라벨링은 Roboflow 에서 했다. 처음에는 축 정렬 박스(AABB)로 라벨을 달았으나, 길쭉하거나 휘어진 견과류가 기울어 놓이면 박스에 배경이 많이 들어갔다. 그래서 외곽을 점으로 찍는 폴리곤 라벨로 바꾸고, 그 외곽에서 회전 사각형(OBB) 형식의 데이터셋을 만들어 학습에 썼다(출처: [팀원 기술 정리](https://capable-moss-bbd.notion.site/Vision-Nut-Picking-Cobot-Technical-Deep-Dive-3e046f508ab38093bb56ea6585d3b72a)).

<p align="center">
  <img src="../docs/assets/dataset-roboflow-annotated.png" alt="Roboflow 에서 라벨링을 마친 이미지 94장의 목록. 견과류마다 색이 다른 외곽선이 그려져 있다" width="760"><br>
  <sub>라벨링을 마친 한 묶음(94장). 떨어져 있는 장면과 붙어 있는 장면이 섞여 있다. 원본 캡처에서 작업자 정보가 보이는 왼쪽 패널은 잘라 냈다.</sub>
</p>

<p align="center">
  <img src="../docs/assets/dataset-polygon-annotation.png" alt="Roboflow 라벨링 화면. 견과류 여덟 개의 외곽이 클래스별 색 폴리곤으로 둘러져 있다" width="760"><br>
  <sub>폴리곤 라벨링 화면. 견과류의 실제 외곽을 따라가므로 기울어진 물체에서도 배경이 섞이지 않는다. 라벨링 도중의 화면이라 클래스 표기가 최종 4종 이름과 다르다 — 통합 단계(<code>merge_datasets.py</code>)에서 클래스 ID 를 표준화한다.</sub>
</p>

---

## 4. 학습 설정

`args.yaml` 에 기록된 실제 실행 인자다.

| 항목 | Phase 1 | Phase 2 |
|---|---|---|
| 시작 가중치 | `yolov8n-obb.pt` / `yolov8s-obb.pt` | Phase 1 `best.pt` |
| epochs / patience | 200 / 30 | 50 / 20 |
| imgsz / batch | 640 / 16 | **800** / 8 |
| optimizer | SGD, cos_lr, lr0 0.01, lrf 0.01 | SGD, cos_lr, lr0 **0.001** |
| 회전 증강 `degrees` | 180 | 180 |
| flipud / fliplr | 0.5 / 0.5 | 0.5 / 0.5 |
| mosaic / mixup | 1.0 / 0.1 (`close_mosaic` 10) | **0 / 0** |
| multi_scale | 0.5 | 0 |
| translate / scale | 0.1 / 0.5 | 0.05 / 0.3 |
| copy_paste | 0 (OBB 미지원) | 0 |
| seed / AMP | 42 / on | 42 / on |
| **cls 손실 가중치** | nano **0.5** / small **1.0** | nano **0.5** / small **1.0** |

**2단계로 나눈 이유.** Phase 1 은 낮은 해상도에서 강한 증강(mosaic, mixup, multi-scale)으로 일반화를 확보하고, Phase 2 는 증강을 끄고 해상도를 올려 박스 경계 정밀도(mAP@0.5:0.95)를 끌어올린다. 운영 노드의 추론 해상도(`imgsz: 800`)는 Phase 2 해상도와 같다.

**회전 증강 180°.** 견과류는 작업대 위에서 어떤 방향으로든 놓인다. 축 정렬 박스 실험에서는 10° 였던 값을 OBB 전환과 함께 180° 로 올렸다.

### 4.1 학습 진행 (`results.csv` 기준)

| 실험 | 단계 | 실행 epoch | 검증 mAP@0.5:0.95 최고 epoch | 그때의 mAP@0.5 / mAP@0.5:0.95 | 누적 시간(`time` 열) |
|---|---|---:|---:|---|---:|
| nano | Phase 1 | 83 (조기 종료) | 53 | 0.994 / 0.892 | 311 s |
| nano | Phase 2 | 29 (조기 종료) | 9 | 0.995 / 0.905 | 130 s |
| small | Phase 1 | 181 (조기 종료) | 151 | 0.995 / 0.916 | 8,290 s |
| small | Phase 2 | 26 (조기 종료) | 6 | 0.995 / 0.917 | 188 s |

네 번의 학습 모두 patience 에 의해 조기 종료됐다. small 의 Phase 1 은 nano 보다 약 27배 오래 걸렸다.

---

## 5. 평가 결과와 모델 비교

### 5.1 종합

| 지표 | exp_03 nano | exp_04 small | 비고 |
|---|---:|---:|---|
| 파라미터 / GFLOPs | 3.08 M / 8.4 | 11.4 M / 29.6 | |
| 가중치 파일 크기 | 6.6 MB | 23.3 MB | |
| valid mAP@0.5 / mAP@0.5:0.95 | 0.995 / 0.905 | 0.995 / 0.918 | 같은 valid 40장 |
| test mAP@0.5 | 0.992 | 0.991 | test 집합이 다름(§3.2) |
| test mAP@0.5:0.95 | 0.872 | 0.894 | 〃 |
| test P / R | 0.987 / 0.984 | 0.995 / 0.994 | 〃 |
| test cashew recall | 0.980 | 0.992 | |
| test walnut mAP@0.5:0.95 | 0.816 | 0.839 | 가장 약한 클래스 |
| extra_cashew 단독 mAP@0.5 | 미측정 | 0.995 | 처음 보는 촬영 세션 |
| 추론 시간(RTX 5060 Laptop, 800 px) | 약 15 ms/장 | 약 10–16 ms/장 | 전·후처리 포함 |

평가는 `yolo_train.py` 의 기본 동작대로 TTA(`augment=True`)를 켠 상태로 수행됐다.

### 5.2 클래스별 (test)

| 클래스 | nano P / R / mAP@0.5:0.95 | small P / R / mAP@0.5:0.95 |
|---|---|---|
| almond | 1.000 / 0.999 / 0.870 | 0.998 / 1.000 / 0.885 |
| cashew | 0.997 / 0.980 / 0.901 | 1.000 / 0.992 / 0.937 |
| pistachio | 0.967 / 1.000 / 0.899 | 0.996 / 1.000 / 0.916 |
| walnut | 0.985 / 0.958 / 0.816 | 0.984 / 0.985 / 0.839 |

### 5.3 목표 달성

| 목표 | 기준 | nano | small |
|---|---|---|---|
| test mAP@0.5 | ≥ 0.97 | 달성(0.992) | 달성(0.991) |
| test mAP@0.5:0.95 | ≥ 0.78 | 달성(0.872) | 달성(0.894) |
| cashew recall | ≥ 0.95 | 달성(0.980) | 달성(0.992) |
| extra_cashew mAP@0.5 | ≥ 0.90 | 단독 측정 없음 | 달성(0.995) |
| walnut mAP@0.5:0.95 | ≥ 0.85 (exp_04 에서 신설) | — | **미달(0.839)** |

### 5.4 threshold 스윕

conf 0.10–0.60(0.05 간격) × iou {0.5, 0.6, 0.7} = 33회를 valid 에서 평가했다.

| 실험 | valid 최적 | F1 | 기본값 대비 test 변화 |
|---|---|---:|---|
| nano | conf 0.40, iou 0.50 | 0.993 | mAP@0.5 0.992 → 0.982 (개선 없음) |
| small | conf 0.35, iou 0.50 | 0.995 | mAP@0.5 0.991 → 0.989 (개선 없음) |

두 리포트의 결론은 같다 — 모델이 이미 잘 보정되어 있어 임계값 조정의 여지가 작다. 운영 노드의 `iou_threshold: 0.50` 은 이 결과와 일치한다.

### 5.5 운영 모델 선택

운영 경로는 nano 로 고정되어 있다. 근거가 되는 코드 위치는 세 곳이다.

- [cobot_object_detection/model_paths.py](../cobot_object_detection/cobot_object_detection/model_paths.py) — 소스 트리 fallback 경로
- [cobot_object_detection/setup.py](../cobot_object_detection/setup.py) — 설치 시 `share/.../models/best.pt` 로 복사
- [Dockerfile](../Dockerfile) — OD 이미지에 복사

**선택 사유를 명시한 문서는 리포지토리에 없다.** [docs/cleanup_deletion_proposal.md](../docs/cleanup_deletion_proposal.md) 는 small 을 "보존된 대안"으로만 분류한다. 수치로 보면 다음과 같이 해석할 수 있다(작성자 해석).

| 관점 | 판단 |
|---|---|
| 검출 성공 여부(mAP@0.5) | 두 모델이 사실상 같다(0.992 대 0.991). 집을 대상을 찾는 데는 차이가 없다 |
| 박스 정밀도(mAP@0.5:0.95) | small 이 약 0.02 높다. 다만 운영 파이프라인은 5프레임 중앙값 융합과 OBB 축소 깊이 중앙값으로 박스 흔들림을 따로 흡수한다 |
| 비용 | small 은 파라미터 3.7배, 가중치 3.5배, Phase 1 학습 시간 약 27배 |
| 통합 시점 | 로봇 파이프라인 최초 커밋(`a828956`, 2026-05-06)이 nano 경로를 기준으로 작성됐다 |

---

## 6. 설계 결정과 근거

| 결정 | 대안 | 근거 | 대가 |
|---|---|---|---|
| OBB 라벨 | 축 정렬 박스(exp_01·02) | 파지 방향을 정하려면 물체의 방향 각이 필요하다 | 라벨링 비용, `copy_paste` 증강 불가 |
| 소스별 층화 분할 | 무작위 분할 | 촬영 조건(단일/혼합/밀집)이 split 마다 고르게 들어가야 한다 | 소스가 작으면(5장) split 당 표본이 매우 적다 |
| 별도 세션(`extra_cashew`)을 평가에 사용 | 전부 학습에 투입 | 같은 날 같은 조명에서 찍은 데이터만으로는 일반화를 확인할 수 없다 | 학습 데이터 15장 감소 |
| 2단계 학습 | 단일 단계 | 일반화(증강)와 정밀도(고해상도)를 분리 | 학습 절차·산출물이 두 벌 |
| 밀집 장면(`rd_dense_*`) 포함 | 떨어진 물체만 | 실제 작업대에서는 견과류가 붙어 있다. 붙은 물체를 따로 인식해야 군집 분산 로직이 동작한다 | — |

---

## 7. 재현 방법

원본 이미지와 촬영 소스 폴더(`yolov8_obb_sources/`)가 **리포지토리에 없으므로** 아래는 그것들을 복원했다는 전제의 절차다.

```bash
cd experiments/cobot_OD_obb_nano          # 또는 cobot_OD_obb_small
pip install ultralytics matplotlib pandas pillow pyyaml

python merge_datasets.py                  # --force: 기존 통합 결과 덮어쓰기
python analyze_dataset.py                 # dataset_stats.json 생성
python split_dataset.py                   # train/valid/test(+test_extra), data.yaml 생성
python yolo_train.py                      # 기본 --phase 12 (Phase 1 → 2 → val/test 평가)
python inference_tune.py                  # conf/iou 스윕
python visualize_results.py               # 학습 곡선, 혼동 행렬, 예측 샘플
```

| 스크립트 | 주요 옵션 |
|---|---|
| `yolo_train.py` | `--phase {1,2,12}`, `--resume <phase1 디렉토리명>`(Phase 2 단독 실행 시 필수), `--no-tta`, `--weights`. small 에는 `--cls-gain` 추가 |
| `inference_tune.py` | `--weights`, `--conf-min/--conf-max/--conf-step`, `--ious` |
| `visualize_results.py` | `--run`, `--out` |

재현 전 확인할 점:

- `merge_datasets.py` 의 소스 경로가 `C:\cobot_ws\ROKEY7_SECOND_PROJECT` 로 **하드코딩**되어 있다. 경로를 고쳐야 한다.
- `yolo_train.py` 는 CUDA 가 없으면 예외를 던진다.
- 학습 없이 가중치만 확인하려면: `yolo val task=obb model=train_phase2_.../weights/best.pt data=data.yaml` (이미지 복원 필요).

운영 노드에 새 가중치를 적용하려면 `model_path` 파라미터로 경로를 넘기거나, `model_paths.py`·`setup.py`·`Dockerfile` 의 경로 세 곳을 함께 바꾼다.

---

## 8. 테스트

이 디렉토리에는 자동화 테스트가 없다. 운영 코드 쪽에서 [cobot_object_detection/test/test_model_paths.py](../cobot_object_detection/test/test_model_paths.py) 가 "빈 경로 → nano `best.pt` 가 실제로 존재"를 검증한다(2026-11-30 실측 3 passed). 가중치 파일이 사라지거나 경로가 바뀌면 이 테스트가 깨진다.

---

## 9. 알려진 한계와 개선 방향

| # | 한계 | 근거 | 개선 방향 |
|---|---|---|---|
| 1 | **학습 데이터(640×480)와 운영 입력(1280×720)의 해상도·화각이 다르다.** 평가 수치는 640×480 이미지에서 얻은 것이다 | `dataset_stats.json`, [cobot_bringup/launch/perception.launch.py](../cobot_bringup/launch/perception.launch.py) | 운영 카메라 프로파일로 촬영한 검증 세트로 재평가 |
| 2 | **운영 신뢰도 임계값 0.75 는 스윕 범위(0.10–0.60) 밖이다.** 해당 지점의 재현율은 측정된 적이 없다 | [perception.yaml](../cobot_perception/config/perception.yaml), §5.4 | 스윕 범위를 0.9 까지 확장 |
| 3 | exp_04 는 모델 크기만 바꾼 실험이 아니다. cls 손실 가중치도 0.5 → 1.0 으로 달라졌다. 리포트는 "1.0 유지"라고 적었지만 exp_03 의 실제 값은 0.5 다 | 두 실험의 `args.yaml` | 한 번에 한 요인만 바꿔 재실험 |
| 4 | 두 실험의 test 집합이 달라 수치를 직접 비교할 수 없다 | §3.2 | nano 를 exp_04 분할로 재평가 |
| 5 | walnut 의 박스 정밀도가 두 모델 모두에서 가장 낮고 exp_04 목표(0.85)에 미달 | §5.2 | walnut 의 회전·크기 다양성 데이터 보강(리포트 제안) |
| 6 | 이미지·평가 산출물이 리포지토리에 없어 재현이 불가능하다 | §2 | 데이터셋을 외부 저장소에 올리고 위치를 기록 |
| 7 | 스크립트에 Windows 절대 경로가 하드코딩되어 있다. nano `yolo_train.py` 의 docstring 은 "YOLOv8s-OBB" 라고 적혀 있으나 실제 기본 가중치는 `yolov8n-obb.pt` 다 | [merge_datasets.py](cobot_OD_obb_nano/merge_datasets.py), [yolo_train.py](cobot_OD_obb_nano/yolo_train.py) | 경로 인자화, docstring 정정 |
| 8 | 데이터 446장은 하나의 작업대·조명 조건에서 수집됐다 | 소스 구성 | 조명·배경 변화 데이터 추가 |
| 9 | 리포트가 제안한 TensorRT 변환은 수행되지 않았다 | 두 리포트의 "후속 제안" | export 후 지연 비교 |

---

## 부록 A. OBB 이전 단계 — 축 정렬(AABB) 실험 기록

OBB 로 넘어가기 전에 일반 축 정렬 박스 검출로 세 가지 설정을 비교한 기록이다. **이 실험들의 스크립트·가중치·로그는 리포지토리에 없다.** 아래 설정·수치·그림은 팀원이 정리한 [기술 문서(Notion)](https://capable-moss-bbd.notion.site/Vision-Nut-Picking-Cobot-Technical-Deep-Dive-3e046f508ab38093bb56ea6585d3b72a)에서 옮긴 것이며, 이 리포지토리에서 재확인할 수 없다.

| 실험 | 모델 · 입력 | 바꾼 것 | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---:|---:|---:|---:|
| Baseline | YOLOv8n · 640 | 기본 설정(optimizer auto, lr 0.01, 회전 15°, mixup 0) | 98.35% | 97.53% | 98.77% | 79.03% |
| v2 Optimized | YOLOv8n · 640 | AdamW, lr 0.005, weight decay 0.001, 회전 30°, scale 0.6, mixup 0.15, close mosaic 20 | 94.09% | 90.31% | 95.72% | 67.40% |
| v3 Small & High-Res | YOLOv8s · 800 | AdamW, lr 0.002, cosine LR, 회전 15°, mixup 0.05 | 98.22% | 96.35% | 98.50% | 79.17% |

Baseline 과 v2 는 마지막 epoch(100), v3 는 기록이 남은 마지막 epoch(96)의 값이다.

<p align="center">
  <img src="../docs/assets/aabb-baseline-training.png" alt="Baseline 의 학습·검증 손실과 정밀도, 재현율, mAP 곡선" width="860"><br>
  <sub>Baseline — 손실이 고르게 내려가고 mAP50 은 20 epoch 무렵부터 0.98 근처에 붙는다. mAP50-95 는 0.79 에서 멈춘다.</sub>
</p>

<p align="center">
  <img src="../docs/assets/aabb-baseline-confusion-matrix.png" alt="Baseline 의 정규화 혼동 행렬" width="480"><br>
  <sub>Baseline 혼동 행렬(열 기준 정규화). 4종 사이의 혼동은 캐슈넛↔피스타치오 0.01~0.04 가 전부다. 맨 오른쪽 열은 배경을 견과류로 잘못 잡은 경우의 종류별 비율로, 피스타치오(0.47)와 호두(0.40)에 몰려 있다.</sub>
</p>

<p align="center">
  <img src="../docs/assets/aabb-v2-training.png" alt="v2 Optimized 의 학습·검증 손실과 정밀도, 재현율, mAP 곡선" width="860"><br>
  <sub>v2 — 증강과 규제를 강하게 걸자 검증 지표가 끝까지 흔들리고, 마지막 구간에서 정밀도·재현율·mAP50-95 가 함께 떨어진다.</sub>
</p>

<p align="center">
  <img src="../docs/assets/aabb-v3-training.png" alt="v3 Small 고해상도 설정의 학습·검증 손실과 정밀도, 재현율, mAP 곡선" width="860"><br>
  <sub>v3 — 모델과 해상도를 키웠지만 도달점은 Baseline 과 거의 같다(mAP50-95 0.79).</sub>
</p>

읽을 수 있는 것은 세 가지다.

1. **증강·규제를 세게 건다고 좋아지지 않았다.** v2 는 Baseline 보다 mAP50-95 가 11.6 %p 낮다.
2. **모델과 해상도를 키워도 위치 정밀도는 제자리였다.** v3 의 mAP50-95 는 Baseline 과 0.14 %p 차이다. 세 설정 모두 mAP50 은 높고 mAP50-95 는 0.8 을 넘지 못했다.
3. **축 정렬 박스에는 방향 정보가 없다.** 종류와 중심은 잘 잡아도 그리퍼를 어느 각도로 닫을지는 박스에서 나오지 않는다. 이것이 OBB 로 옮겨 간 직접적인 이유다(§6 의 첫 결정).

OBB 실험(exp_03)의 test mAP50-95 는 0.872 다. 다만 라벨 형식·검출 과제·평가 분할이 달라 위 표와 같은 축에서 순위를 매길 수는 없다.

<p align="center">
  <img src="../docs/assets/obb-detection-result.png" alt="견과류 영상에 회전 사각형과 클래스, 신뢰도가 표시된 검출 결과 화면" width="480"><br>
  <sub>OBB 로 옮긴 뒤의 검출 결과 예. 사각형이 물체의 방향을 따라 기울어 있다.</sub>
</p>

> **리포지토리 기록과의 관계.** [experiment_03.md](cobot_OD_obb_nano/experiment_03.md) 는 기준선으로 축 정렬 실험 `experiment_01`(test mAP@0.5 0.985, mAP@0.5:0.95 0.79)과 `experiment_02`(yolov8s, 회전 증강 10°)를 든다. 위 표의 세 실험이 그 둘과 같은 실행인지는 확인되지 않는다. 수치는 가깝지만 회전 증강 값이 다르고, 리포지토리에는 어느 쪽 산출물도 없다.

---

## 10. 관련 문서

- [cobot_object_detection README](../cobot_object_detection/README.md) — 이 가중치를 로드하는 추론 코드
- [cobot_perception README](../cobot_perception/README.md) — 검출 결과를 3D 파지 후보로 바꾸는 파이프라인
- [nuts_data_recording README](../nuts_data_recording/README.md) — 이미지 수집 도구
- [experiment_03.md](cobot_OD_obb_nano/experiment_03.md) · [experiment_04.md](cobot_OD_obb_small/experiment_04.md) — 원본 실행 리포트
- [02-architecture.md](../docs/report/02-architecture.md) · [06-testing.md](../docs/report/06-testing.md) · [08-retrospective.md](../docs/report/08-retrospective.md)
