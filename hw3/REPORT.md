# ДЗ3 — панорама и AR

Егор Горошко, MFAI-01. Windows 10, Intel i7-8700K, Python 3.12.0, OpenCV 4.14.0.94. Seed=0.

## Панорама

Фото: `data/main/IMG_5763.jpg`–`IMG_5767.jpg`; параллакс: `data/parallax/IMG_5755.jpg`, `5756`, `5757`, `5759`. Собственные DNG преобразованы в JPEG, длинная сторона 1600 px.

SIFT/L2, ratio=0.75, RANSAC: 3 px, 500 итераций, seed=0. SIFT устойчив к масштабу и повороту; ratio убирает неоднозначные пары, порог допускает небольшую ошибку локализации.

| Серия / пара файлов | Матчей | Инлаеров % | Ошибка px |
|---|---:|---:|---:|
| main: 5764 → 5763 | 163 | 82.82 | 1.367 |
| main: 5765 → 5764 | 172 | 82.56 | 1.010 |
| main: 5766 → 5765 | 70 | 65.71 | 1.120 |
| main: 5767 → 5766 | 42 | 73.81 | 1.151 |
| parallax: 5756 → 5755 | 405 | 7.16 | 1.236 |
| parallax: 5757 → 5756 | 255 | 22.35 | 1.110 |
| parallax: 5759 → 5757 | 184 | 4.89 | 1.078 |

Соседние H перемножены; панорамы собраны в координатах среднего кадра, чтобы края не растягивались чрезмерно. Холст и сдвиг рассчитаны по углам.

Feathering выбран как простой способ смягчить швы: вес уменьшается к краю кадра, чёрные пиксели учитываются. В `out/main.jpg` остаются растяжение краёв, небольшое двоение и перепады яркости у зеркала.

В `out/parallax.jpg` двоятся стены, двери и потолок: при смещении камеры близкие и дальние объекты нельзя совместить одной H. Низкая ошибка инлаеров не гарантирует хорошую панораму.

Stitcher успешно собрал обе серии: `out/main_stitcher.jpg`, `out/parallax_stitcher.jpg`. Яркость ровнее и двоения меньше, но линии изгибаются и есть локальные деформации.

DLT: норма Фробениуса против OpenCV — 5.392e-15 на каждом из case1–case3 (<1e-6). Хартли улучшает обусловленность SVD. На контрольных AR-видео найдено по 12/12 кадров.

## AR

Видео `IMG_5762.MOV` преобразовано в `data/input.mp4`: 540×960, 368 кадров, 14.999 fps, 24.535 s (каждый второй кадр, без ускорения). `reference.png` — выпрямленная обложка из первого кадра; `texture.png` — текстура из `sample_data/case1` курса.

AR: SIFT, ratio=0.75, RANSAC: 150 итераций, 3 px; opacity=0.8. FPS включает весь цикл и запись видео, OpenCV работал в один поток.

| alpha | FPS | Найдено / всего | Найдено % | RMS перемещения углов px |
|---:|---:|---:|---:|---:|
| 1 | 4.22 | 338 / 368 | 91.85 | 2.882 |
| 0.4 | 4.06 | 339 / 368 | 92.12 | 2.597 |

Дрожание измерено на участке 1–6 s: RMS длины перемещения четырёх углов между соседними найденными кадрами. Пропуски не соединяются. Журнал неподвижен, движение телефона входит в измерение. Траектории: `out/corners_1.json`, `out/corners_0.4.json`.

Сглаживание уменьшило RMS на 9.9%, но добавляет задержку около 1.5 кадра (0.10 s при постоянной скорости). Невыпуклая проекция и площадь вне 4…518400 px² отклоняются; это также может отклонить слишком крупную цель. При отказе H сбрасывается, накладка исчезает. Видео: `out/ar_1.mp4`, `out/ar_0.4.mp4`.

## Воспроизведение

Запуск из папки hw3. Тесты: **14 passed**. В коде заполнены только 7 TODO. Настройки одинаковы для всех контрольных примеров.

```powershell
python -m pip install -r requirements.txt
python -m pytest tests -q
python panorama.py ar data/reference.png data/texture.png --source data/input.mp4 -o out/ar_1.mp4 --alpha 1
python panorama.py ar data/reference.png data/texture.png --source data/input.mp4 -o out/ar_0.4.mp4 --alpha 0.4
foreach ($c in "case1","case2","case3") {
  python panorama.py dlt-check "sample_data/$c/correspondences.json"
  python panorama.py panorama "sample_data/$c/frame0.png" "sample_data/$c/frame1.png" "sample_data/$c/frame2.png" "sample_data/$c/frame3.png" -o "out/${c}_panorama.jpg"
  python panorama.py ar "sample_data/$c/reference.png" "sample_data/$c/texture.png" --source "sample_data/$c/clip.mp4"
}
```

Обе свои панорамы и сравнение со Stitcher (Python):

```python
from pathlib import Path
import cv2, numpy as np
import panorama as p
cv2.setNumThreads(1)
for name in ('main', 'parallax'):
    images = [p.read_image(f) for f in sorted(Path('data', name).glob('*.jpg'))]
    transforms = [np.eye(3)]
    for i in range(1, len(images)):
        a, b = p.match_points(images[i], images[i-1])
        H, mask = p.ransac_homography(a, b)
        transforms.append(transforms[-1] @ H)
        print(name, i, len(a), mask.mean(), np.linalg.norm(p.project(a[mask], H)-b[mask], axis=1).mean())
    anchor = np.linalg.inv(transforms[len(images)//2])
    image, _ = p.feather_blend(images, [anchor @ H for H in transforms])
    p.write_image('out/'+name+'.jpg', image)
    status, image = cv2.Stitcher_create().stitch(images)
    print(name, "Stitcher status:", status)
    if status == 0:
        p.write_image('out/'+name+'_stitcher.jpg', image)
```

Полные числа: `out/metrics.json`, `out/panorama_metrics.json`. Траектории получены записью проекций углов после `smooth_homography` для кадров с принятым наложением. Время выполнения зависит от нагрузки компьютера.

Сдача: код, REPORT.md, зависимости, CI/тесты, data, sample_data и out. В этой копии out включён в загрузку.