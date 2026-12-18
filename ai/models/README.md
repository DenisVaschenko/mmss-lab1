# SSD-MobileNet v1 для підрахунку людей

- [Опис і ліцензія моделі в ONNX Model Zoo](https://github.com/onnx/models/tree/main/validated/vision/object_detection_segmentation/ssd-mobilenetv1) — MIT, COCO, opset 12.
- [Завантажити ssd_mobilenet_v1_12.onnx](https://media.githubusercontent.com/media/onnx/models/main/validated/vision/object_detection_segmentation/ssd-mobilenetv1/model/ssd_mobilenet_v1_12.onnx) — 29,5 МБ.
- SHA-256 вихідного файла — `b8fba5e404077d4048d27fcd1667e85e27e192eb9bf51e696c46a3acd7d21058`.

[Детектор](../detect.py) подає на вхід `inputs` тензор RGB `uint8` у порядку NHWC, розмір 1 × 300 × 300 × 3. Виходи — `detection_boxes`, `detection_classes`, `detection_scores` і `num_detections`. Для підрахунку беремо рамки класу 1 (`person`) з упевненістю від 0,3.

Команди з кореня репозиторію в Git Bash після встановлення залежностей і підготовки `data/source.mp4`

```bash
ZOO=https://media.githubusercontent.com/media/onnx/models/main/validated/vision
DIR=object_detection_segmentation/ssd-mobilenetv1/model
FILE=ai/models/ssd_mobilenet_v1_12.onnx
curl -fL -o "$FILE" "$ZOO/$DIR/ssd_mobilenet_v1_12.onnx"
echo "b8fba5e404077d4048d27fcd1667e85e27e192eb9bf51e696c46a3acd7d21058  $FILE" | sha256sum -c -
python ai/detect.py
python ai/quantize.py
```

Другий файл `ssd_mobilenet_v1_12_int8.onnx` (10,0 МБ) створює [quantize.py](../quantize.py) локально. Статичне квантування QDQ застосовано лише до згорток. Калібрування використовує 100 кадрів з відео ЛР2. Обидва файли ONNX виключено з Git.
