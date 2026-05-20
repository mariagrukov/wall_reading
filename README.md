# Urban Memory MVP — GitHub Pages пакет на 4 здания

Это статический сайт для MVP проекта «чтение городской памяти через фасад».

Главная идея: сайт не обещает, что ИИ “сам понял историю здания”. Он показывает видимый элемент или след, даёт гипотезы и уровень достоверности.

---

## Что внутри

```text
index.html                  главная страница
buildings.html              список 4 пилотных зданий
building.html               страница одного здания: building.html?id=building_001
classes.html                каталог карточек элементов
prototype.html              демо загрузки/сканирования
css/style.css               дизайн
js/app.js                   логика сайта
js/roboflow-config.js       настройки будущего Roboflow

data/buildings/             карточки зданий
data/cards/                 карточки элементов
assets/images/              фото зданий или SVG-заглушки
PHOTO_SOURCES.md            инструкция по фото и правам
```

---

## 4 пилотных здания

```text
building_001 — Кривоколенный переулок, 14с1
building_002 — Большая Ордынка, 17
building_003 — Бобров переулок, 6с1 / 6с2
building_004 — Чистопрудный бульвар, 14с3
```

Индекс лежит здесь:

```text
data/buildings/buildings_index.yaml
```

Если добавить `building_005.yaml`, его нужно вписать в `buildings_index.yaml`.

---

## Что редактировать чаще всего

### 1. Карточка здания

Пример:

```text
data/buildings/building_002.yaml
```

Там меняются:

- адрес;
- метро;
- историческое название;
- краткое описание;
- источники;
- ссылки на фото;
- hotspot-маркеры на фасаде;
- список связанных карточек.

### 2. Фото здания

Папки:

```text
assets/images/building_001/
assets/images/building_002/
assets/images/building_003/
assets/images/building_004/
```

Сейчас там SVG-заглушки. После съёмки замените их на JPG:

```text
facade_01.jpg
facade_02.jpg
facade_03.jpg
```

И в YAML замените `.svg` на `.jpg`.

### 3. Положение маркеров

В YAML здания есть поля:

```yaml
hotspot_1_x: "34"
hotspot_1_y: "49"
```

Это проценты от ширины и высоты изображения.

- `x: 0` — левый край
- `x: 100` — правый край
- `y: 0` — верх
- `y: 100` — низ

Если маркер стоит не там, меняйте эти числа.

---

## Что распознаёт ML, а что нет

### Подходит для Roboflow / Object Detection

```text
memorial_plaque
door_portal
wrought_iron
cornice
stucco_decor
historic_balcony
```

Это явные объекты. У них есть границы.

### Не отдавать модели как жёсткий вердикт

```text
facade_seam
facade_transition
material_boundary_candidate
historic_layer
estate_to_apartment_house
```

Это следы и гипотезы. Их лучше показывать как `needs_verification`.

---

## Как подключить Roboflow потом

Откройте:

```text
js/roboflow-config.js
```

Пока должно быть:

```js
USE_ROBOFLOW: false
```

Когда модель будет готова, вставьте:

```js
USE_ROBOFLOW: true,
MODEL_NAME: "ваш-model-slug",
MODEL_VERSION: 1,
PUBLISHABLE_KEY: "ваш-publishable-key"
```

Не вставляйте private API key в открытый GitHub.

---

## Как залить на GitHub Pages

1. Создайте репозиторий.
2. Загрузите все файлы из этой папки.
3. Откройте `Settings` → `Pages`.
4. Выберите `Deploy from branch`.
5. Branch: `main`, folder: `/root`.
6. Сохраните.

Страницы:

```text
/index.html
/buildings.html
/building.html?id=building_001
/building.html?id=building_002
/building.html?id=building_003
/building.html?id=building_004
/classes.html
/prototype.html
```

---

## Что делать команде прямо сейчас

1. Снять 4 здания по чек-листу.
2. Заменить SVG-заглушки на свои фото.
3. Уточнить поля `TODO` в YAML.
4. Проверить hotspot-маркеры.
5. Выбрать 5–7 классов для Roboflow, только явные объекты.
6. Следы памяти оставить как гипотезы с `needs_verification`.
