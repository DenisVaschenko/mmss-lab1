# Система озвучення та інформування на вокзалі

Комплексна робота за ЛР1–4 з дисципліни «Архітектури мультимедійних та смартсистем». Варіант 5. Система перетворює зміни розкладу на узгоджені голосові й текстові оголошення для вибраних зон вокзалу.

[Підсумковий архітектурний опис і демонстрація](docs/architecture.md)

## Матеріали роботи

- [Відеоконвеєр ЛР2](docs/pipeline.md) і [адаптивне передавання](docs/qoe.md)
- [Телеметрія ЛР3](docs/telemetry.md) і [розгортання](docs/deployment.md)
- [Підрахунок людей і вибір розміщення ЛР4](docs/inference.md)
- [Вимоги та реєстр даних](docs/requirements.md)
- [Архітектурні рішення](docs/adr/)
- [Сценарії та розрахункова перевірка](docs/quality-scenarios.md)

| Подання | Готова діаграма | Вихідний код Mermaid |
|---|---|---|
| Контекстне | [Переглянути SVG](docs/diagrams/context.svg) | [context.mmd](docs/diagrams/context.mmd) |
| Компонентне | [Переглянути SVG](docs/diagrams/components.svg) | [components.mmd](docs/diagrams/components.mmd) |
| Розгортання | [Переглянути SVG](docs/diagrams/deployment.svg) | [deployment.mmd](docs/diagrams/deployment.mmd) |

Файли SVG відкриваються у браузері. Для редагування діаграми відкрийте відповідний файл .mmd у редакторі Mermaid.

## Підготовка

Команди виконуються з кореня репозиторію в Git Bash на Windows або Bash на Linux. Потрібні Python від 3.12, FFmpeg з libx264 і кодером AV1 (libsvtav1 або libaom), Docker Compose для телеметрії та браузер для плеєра. Якщо середовище ЛР2 вже підготовлене, пропустіть його створення.

```bash
python -m venv .venv
source .venv/Scripts/activate  # Linux: source .venv/bin/activate
python -m pip install -r pipeline/requirements.txt -r smart/requirements.txt -r ai/requirements.txt
mkdir -p data ai/models results
```

Використовується `data/source.mp4` з ЛР2. Це хвилинний [фрагмент запису Amtrak](docs/pipeline.md#вихідний-матеріал) без звуку, 1920 × 1080, 30 кадр/с. Контрольна сума SHA-256 підготовленого файла — `62fc0abedb6fb5420b81b1f7775056edcf4ec87599447f187af63a852bde4625`. Якщо його немає, можна відтворити фрагмент з [оригіналу](https://commons.wikimedia.org/wiki/File:Amtrak_Flipboard_Philadelphia_video.webm) командою нижче. Інше перекодування може змінити пікселі, розміри JPEG і результати детектора.

```bash
if [ ! -f data/source.mp4 ]; then
  curl -fL -o data/amtrak.webm https://upload.wikimedia.org/wikipedia/commons/e/e3/Amtrak_Flipboard_Philadelphia_video.webm &&
  ffmpeg -ss 00:00:17 -i data/amtrak.webm -t 60 -an -vf fps=30 -c:v libx264 -pix_fmt yuv420p data/source.mp4
fi
sha256sum data/source.mp4
```

## Модель і конвеєр ЛР2 та ЛР4

[Опис моделі й ліцензія](ai/models/README.md). Завантажте вихідну модель і звірте SHA-256. Після повідомлення `OK` виконайте решту команд. Квантування створить другу модель локально.

```bash
ZOO=https://media.githubusercontent.com/media/onnx/models/main/validated/vision
DIR=object_detection_segmentation/ssd-mobilenetv1/model
FILE=ai/models/ssd_mobilenet_v1_12.onnx
curl -fL -o "$FILE" "$ZOO/$DIR/ssd_mobilenet_v1_12.onnx"
echo "b8fba5e404077d4048d27fcd1667e85e27e192eb9bf51e696c46a3acd7d21058  $FILE" | sha256sum -c -
python ai/detect.py
python ai/quantize.py
```

У ЛР4 накладання з ЛР2 замінено рамками людей і лічильником. Попередній `results/encoding.csv` використано у звіті ЛР2. Команди зберігають його перед запуском і повертають після нього.

```bash
cp results/encoding.csv data/encoding-lr2.csv
python pipeline/pipeline.py
head -4 results/people.csv
cp results/encoding.csv data/encoding-lr4.csv
cp data/encoding-lr2.csv results/encoding.csv
```

Відкрийте `data/reference.mkv` у програвачі. Чотири закодовані варіанти містяться в `data/out/`. Файл `results/people.csv` оновлюється при кожному запуску.

## Плеєр ЛР2

Пакувальник заново створює `stream/hls/` з повного `source.mp4`. Підготуйте сегменти до демонстрації. Бібліотеки плеєра вже є у `stream/vendor/`.

```bash
bash stream/package.sh hls
python -m http.server 8000 --bind 127.0.0.1 --directory stream
```

Відкрийте [плеєр](http://127.0.0.1:8000/player.html) і натисніть «Старт». Сервер зупиняється комбінацією Ctrl+C. Для наступних команд можна відкрити інший термінал.

## Телеметрія ЛР3

```bash
export COMPOSE_FILE=smart/docker-compose.yml
docker compose up -d --build
docker compose ps
docker compose logs --tail 3 gateway
docker compose exec -T collector python stats.py
```

За кілька секунд повторіть останню команду й порівняйте кількість показів. Після демонстрації виконайте `docker compose down` у тому самому терміналі. [Тест розриву та навантаження](docs/deployment.md) виконується окремо. Сценарій навантаження видаляє томи стенда, тому спочатку збережіть потрібні результати.

## Повторення вимірювань ЛР4

Працюйте в окремій копії з тим самим відео й обома моделями. `bench.py` дописує рядки, тому перед новою серією перенесіть попередню таблицю в `data/`. Закрийте інші ресурсомісткі програми. Локальний порт 8765 має бути вільним.

```bash
if [ -f results/inference.csv ]; then mv results/inference.csv "data/inference-$(date +%s).csv"; fi
export EDGE_THREADS=1 UPLINK_KBPS=1000 RTT_MS=20
for i in 1 2 3 4; do
  for place in edge server; do
    for model in float32 int8; do python ai/bench.py $place $model; done
  done
done
python ai/accuracy.py
python ai/summary.py
```

Коли `results/labels.csv` уже заповнений, `accuracy.py` одразу обчислює точність. Для власної розмітки спочатку перенесіть таблицю в `data/`. Запустіть `python ai/accuracy.py`, впишіть кількість людей для кожного з 30 кадрів `data/eval/` у стовпець `people` за порядком 00–29 і повторіть дві останні команди. Після заміни джерела заново відкалібруйте модель і повторіть усю серію. Таблиці та висновки у звітах відповідають збереженим CSV.

Для короткої перевірки без додавання рядка до основної серії використайте `CSV_FILE=data/bench-demo.csv python ai/bench.py edge float32`. Перед комітом перевірте `git status --short` і `git ls-files | grep -Ei '\.(mp4|mkv|mov|avi|webm|jpe?g|onnx|db|ts)$'`. Остання команда має повернути порожній список.
