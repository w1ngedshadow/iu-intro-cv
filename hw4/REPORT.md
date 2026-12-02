# HW4 — отчёт

Егор Горошко, MFAI-01. Windows, Python 3.12.0, OpenCV 4.14.0, NumPy 2.5.4.
Камера: iPhone 15 Pro, основной объектив 6.765 мм. Шахматка 7×5 внутренних
углов, клетка 0.030 м. Фиксация автофокуса при съёмке точно не подтверждена.
Расчёт детерминированный; в примерах курса seed 10/11/12.

## Калибровка

Найдены все 25 досок IMG_5820–IMG_5844. DNG преобразованы в JPEG 1600×1200;
портретные кадры возвращены к осям сенсора обратным поворотом по EXIF.
Кадр измерений IMG_5846 уменьшен с 8064×6048 до 1600×1200 и сохранён в PNG.

| Набор поз/отбраковка | Поз | RMS px | fx/fy/cx/cy | dist (k1,k2,p1,p2,k3) |
|---|---:|---:|---|---|
| До | 25 | 0.6573 | 1144.35/1138.29/797.03/599.19 | 0.19340, -0.52818, -0.00199, 0.00057, 0.17376 |
| После, порог 0.85 px | 21 | 0.5789 | 1129.77/1123.70/796.90/602.77 | 0.19497, -0.54408, -0.00136, 0.00055, 0.24003 |
| Каждая вторая из оставшихся | 11 | 0.5595 | 1127.61/1122.04/799.66/602.00 | 0.19175, -0.52749, -0.00145, 0.00045, 0.20853 |

Порог 0.85 px исключает четыре худших кадра: IMG_5833, 5834, 5839, 5844.
Осталась 21 поза. Порог выбран для этой съёмки.
Ошибки каждого кадра до/после — [per-image.csv](out/per-image.csv).
При добавлении поз (11 → 21) fx меняется на 2.16 px, fy на 1.66 px.
Складки бумаги, точность детекции и возможное изменение фокуса ограничивают точность.

| До undistort | После undistort |
|---|---|
| ![До](data/measurement-frame.png) | ![После](out/undistort.png) |

## Метрология

Поза получена solvePnP по 35 углам и очищенной калибровке; RMS позы 0.324 px.
Начало O — верхний левый внутренний угол. Разметка в масштабе 1600×1200:
A=(1046,538), B=(1277,536). Оба крестика лежат в плоскости доски.
Длина получена пересечением лучей undistortPoints с плоскостью Z=0.

![Разметка O, A, B](out/measurement-marked.png)

| Кадр | Рулетка м | Измерено м | Ошибка % | Расстояние до начала доски м |
|---|---:|---:|---:|---:|
| IMG_5846, отрезок A–B | 0.100 | 0.100035 | 0.035 | 0.568113 |
| IMG_5846, камера–O | ≈0.580 | 0.568113 | ≈2.05 | 0.568113 |

Расстояние камера–O — норма t. Ручные 0.58 м приблизительны; точность длины
ограничена толщиной крестиков, рулеткой и неровностью бумаги. Объект вне плоскости
измерить этим методом нельзя. Входные данные:
[measure.json](data/measure.json); результаты: [measurement.json](out/measurement.json).

## Стерео

Три пары курса уже ректифицированы. Проверка SIFT-соответствий (ratio 0.75):
335/321/328 совпадений; медиана |Δy| равна 0 px во всех случаях, 95-й процентиль
не больше 0.000009 px. Поиск вдоль строк применим.

Одна выбранная настройка для всех данных: **32/5/200/800**.
numDisparities=32 задаёт диапазон поиска; blockSize=5 — окно сопоставления.
Для серого изображения P1=8·5²=200 штрафует изменение диспаратности на 1,
P2=32·5²=800 — больший скачок. OpenCV compute делится на 16.

| Пример | numDisparities/blockSize/P1/P2 | bad2 % | RMSE px либо null | Coverage % | GT/измеренная глубина м |
|---|---|---:|---|---:|---|
| case1 | 32/5/200/800 | 0.00 | 0.007611 | 100.0 | 6.240000/6.239425 |
| case2 | 32/5/200/800 | 0.00 | 0.006902 | 100.0 | 5.200000/5.199671 |
| case3 | 32/5/200/800 | 0.00 | 0.007436 | 100.0 | 7.800000/7.799144 |

Сравнение конфигураций (RMSE диспаратности в px):

| numDisparities/blockSize | case1 | case2 | case3 |
|---|---:|---:|---:|
| 16/5 | 0.007595 | 0.006902 | 0.007289 |
| 32/3 | 0.015182 | 0.015709 | 0.015936 |
| 32/5 | 0.007611 | 0.006902 | 0.007436 |
| 32/7 | 0.002542 | 0.002495 | 0.001831 |

Во всех 12 опытах bad2=0%, coverage=100%. Окно 7 точнее на этих плоских сценах,
но может сглаживать границы глубины. Выбрано окно 5 и диапазон 32 с запасом
относительно 16; для чужих данных настройка та же.
Средняя глубина и её RMSE считаются по всей валидной GT-маске (16320 пикселей).
RMSE глубины для case1/2/3: 0.004720/0.002975/0.007194 м.

Карты и маски: чёрный цвет означает пропуск; цвета диспаратности нормированы
на 0–32 px, глубины на 0–10 м. Точные значения — в result.npz.

| Пример | Диспаратность | Глубина | GT-маска | Маска предсказания | Облако |
|---|---|---|---|---|---|
| case1 | ![](out/case1/disparity.png) | ![](out/case1/depth.png) | ![](out/case1/valid-mask.png) | ![](out/case1/prediction-mask.png) | [PLY](out/case1/cloud.ply) |
| case2 | ![](out/case2/disparity.png) | ![](out/case2/depth.png) | ![](out/case2/valid-mask.png) | ![](out/case2/prediction-mask.png) | [PLY](out/case2/cloud.ply) |
| case3 | ![](out/case3/disparity.png) | ![](out/case3/depth.png) | ![](out/case3/valid-mask.png) | ![](out/case3/prediction-mask.png) | [PLY](out/case3/cloud.ply) |

Пропуски у левого края лежат вне GT-маски. Причины отказов SGBM: окклюзии,
гладкие/повторяющиеся текстуры и блики. Невалидная диспаратность даёт NaN
глубины и исключается из PLY. Пропуск на валидном GT считается ошибкой bad2
и даёт полный RMSE=null.

Z=fB/(d+doffs). Производная по d равна −fB/(d+doffs)², поэтому
|ΔZ|≈Z²·|Δd|/(fB). При фиксированном d относительные ошибки f и B передаются
в Z в той же доле: ΔZ/Z≈Δf/f+ΔB/B−Δd/(d+doffs).
Проверка при f=520 px, B=0.12 м, doffs=0, Δd=+0.1 px:

| Z м | d px | Оценка ΔZ м | Точное изменение м | При f +1% м | При B +1% м |
|---|---:|---:|---:|---:|---:|
| 1 | 62.40 | 0.001603 | 0.001600 | 0.010 | 0.010 |
| 3 | 20.80 | 0.014423 | 0.014354 | 0.030 | 0.030 |
| 6 | 10.40 | 0.057692 | 0.057143 | 0.060 | 0.060 |
| 10 | 6.24 | 0.160256 | 0.157729 | 0.100 | 0.100 |


## Воспроизведение

Запуск из папки hw4. Все 16 тестов проходят.
Собственные фото — data/boards, кадр и разметка — data; результаты — out.
Папка out включена в загрузку.

```powershell
python -m pip install -r requirements.txt
python -m pytest tests -q
python calib3d.py calibrate --images data/boards -o out/camera.json
python calib3d.py calibrate --images data/boards --max-error 0.85 -o out/camera-clean.json
python calib3d.py pose data/measurement-frame.png --calibration out/camera-clean.json -o out/pose.json
python calib3d.py measure data/measure.json
foreach ($c in 'case1','case2','case3') {
  python calib3d.py calibrate --observations sample_data/$c/observations.npz -o out/$c/calibration.json
  python calib3d.py calibrate --images sample_data/$c/boards -o out/$c/from-images.json
  python calib3d.py measure sample_data/$c/measure.json
  python calib3d.py stereo sample_data/$c --num-disparities 32 --block-size 5 -o out/$c
}
```

<details>
<summary>Воспроизведение таблиц и изображений (Python)</summary>

```python
import json, csv
from pathlib import Path
import cv2, numpy as np
import calib3d as h

o, p, size, names = h.detect_board('data/boards', 7, 5, .03)
c = json.loads(Path('out/camera-clean.json').read_text())
keep = c['kept_indices']; subset = keep[::2]
small = h.calibration_report([o[i] for i in subset], [p[i] for i in subset], size)
Path('out/camera-subset.json').write_text(json.dumps(small, indent=2))
after = dict(zip(keep, c['per_image_after_px']))
with open('out/per-image.csv', 'w', newline='') as f:
    w = csv.writer(f); w.writerow(['image', 'before_px', 'kept', 'after_px'])
    for i, name in enumerate(names):
        w.writerow([name, c['per_image_before_px'][i], i in after, after.get(i, '')])
K, dist = np.float64(c['K']), np.float64(c['distortion'])
frame = h.read_image('data/measurement-frame.png')
cv2.imwrite('out/undistort.png', cv2.undistort(frame, K, dist))
spec = json.loads(Path('data/measure.json').read_text())
_, corners = cv2.findChessboardCornersSB(cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY), (7, 5))
for label, point in zip(['A', 'B', 'O'], spec['pixels'] + [corners[0, 0].tolist()]):
    x, y = np.rint(point).astype(int)
    cv2.circle(frame, (x, y), 12, (0, 0, 255), 2)
    cv2.putText(frame, label, (x+14, y-14), cv2.FONT_HERSHEY_SIMPLEX, 1, (0,0,255), 2)
cv2.imwrite('out/measurement-marked.png', frame)
for case in ['case1', 'case2', 'case3']:
    folder = Path('sample_data') / case
    left, right = h.read_image(folder/'left.png'), h.read_image(folder/'right.png')
    g = np.load(folder/'gt.npz'); K = g['K']; B = float(g['baseline_m']); off = float(g['doffs'])
    for nd, bs in [(16,5), (32,3), (32,5), (32,7)]:
        d = h.sgbm(left, right, nd, bs)
        print(case, nd, bs, h.disparity_metrics(d, g['disparity'], g['valid']))
    d = h.sgbm(left, right, 32, 5); z = h.stereo_depth(d, K[0,0], B, off)
    gt = h.stereo_depth(g['disparity'], K[0,0], B, off); mask = g['valid']
    print(case, 'GT / measured / RMSE depth:', gt[mask].mean(), z[mask].mean(),
          np.sqrt(np.mean((z[mask]-gt[mask])**2)))
    for name, a, limit in [('disparity', d, 32), ('depth', z, 10)]:
        color = cv2.applyColorMap(np.uint8(np.clip(np.nan_to_num(a)/limit,0,1)*255), cv2.COLORMAP_TURBO)
        color[~np.isfinite(a)] = 0
        cv2.imwrite(f'out/{case}/{name}.png', color)
    cv2.imwrite(f'out/{case}/valid-mask.png', np.uint8(mask)*255)
    cv2.imwrite(f'out/{case}/prediction-mask.png', np.uint8(np.isfinite(d))*255)
    sift = cv2.SIFT_create()
    a, da = sift.detectAndCompute(left, None); b, db = sift.detectAndCompute(right, None)
    matches = [m for m,n in cv2.BFMatcher().knnMatch(da,db,k=2) if m.distance < .75*n.distance]
    dy = [abs(a[m.queryIdx].pt[1]-b[m.trainIdx].pt[1]) for m in matches]
    print(case, 'matches, median/p95 dy:', len(dy), np.median(dy), np.percentile(dy,95))
for z in [1, 3, 6, 10]:
    print(z, 62.4/z, z*z*.1/62.4, abs(62.4/(62.4/z+.1)-z), z*.01)
```

</details>

При пересчёте калибровки обновить K/dist/rvec/tvec_m в data/measure.json из
out/pose.json; пиксельные точки и ручные измерения оставить прежними.
Все данные локальные. Необязательные задания не выполнялись.
