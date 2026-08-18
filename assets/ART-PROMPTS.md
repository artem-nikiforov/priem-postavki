# Графика тренажёра: что нарисовано и что можно догенерировать

Вся графика тренажёра — **инлайн-SVG внутри `index.html`**: она собрана на
токенах дизайн-системы, поэтому масштабируется без потерь, весит ноль лишних
килобайт, работает офлайн и перекрашивается вместе с подразделом и темой.
Отдельных картинок курс не требует — он полностью самодостаточен.

Ниже — карта сцен и промты на случай, если методист захочет заменить вектор на
фотографию или 3D-рендер. Промты писать в ИИ-генератор как есть (они на
английском — так модели точнее держат стиль).

---

## Единственный внешний файл: `assets/hero.svg`

Обложка (векторная, нарисована вручную). Дизайн-система сама ищет картинку
обложки по очереди: `hero.webp → hero.png → hero.jpg → hero.jpeg → hero.svg`.

**Значит: положишь `hero.png` рядом — он автоматически перекроет `hero.svg`,
править разметку не нужно.** Пропорции — примерно квадрат, прозрачный или
светлый фон, объект по центру.

> **Промт «hero»**
> Product photo of stacked cardboard delivery boxes for a fast-food restaurant,
> one box slightly open, a frost-covered frozen food package on top, soft warm
> studio light, clean cream-white background (#F9F2E7), subtle shadow,
> photorealistic, 3/4 angle, square composition, no text, no logos, no people.

---

## Сцены внутри `index.html` (инлайн-SVG)

Каждая сцена помечена в коде комментарием. Чтобы заменить сцену фотографией,
подставь вместо блока `<div class="pz-scene">…</div>` разметку ДС:

```html
<div class="ku-img">
  <img src="assets/имя-файла.webp" alt="Описание сцены">
</div>
```

| Где | Что нарисовано | Промт для замены |
|---|---|---|
| Ситуация 1 (`pz-scene-s1`) | Морозильная камера: два стеллажа, полки заставлены коробками, одна коробка в проходе, на нижней полке коробка с истекающим сроком, табличка −18 °C | **freezer** |
| Ситуация 2 | Машина поставки у входа, задняя дверь открыта, коробки выгружены на пол | **truck** |
| Ситуация 3 | Четыре находки: мятая коробка, лёд на упаковке, тяжёлая коробка 18 кг, коробка с хрупкими рожками | **findings** |
| Ситуация 6 | Коробка вплотную к стене, соседние упаковки соприкасаются, индикатор камеры показывает −9 °C вместо −18 °C | **violations** |

> **Промт «freezer»**
> Interior of a commercial restaurant walk-in freezer, two metal shelving racks
> fully packed with cardboard boxes, one box left standing in the middle of the
> aisle, frost on the walls, cold blue-white lighting, wall sign showing −18 °C,
> wide shot, photorealistic, no people, no visible brand logos.

> **Промт «truck»**
> A small delivery truck parked at the back door of a restaurant, rear doors
> open, several cardboard boxes unloaded onto the floor, daylight, side view,
> photorealistic, clean neutral background, no people, no readable branding.

> **Промт «findings»**
> Four separate product shots on a neutral light background: 1) a dented
> cardboard box, 2) a frozen food package covered with ice crystals, 3) a large
> heavy cardboard box labelled 18 kg, 4) a box of fragile ice-cream cones.
> Studio light, photorealistic, consistent angle and lighting across all four.

> **Промт «violations»**
> A restaurant freezer shelf: one cardboard box pushed flush against the wall
> with no gap, two packages touching each other, and a digital temperature
> display showing −9 °C instead of −18 °C, cold blue lighting, photorealistic,
> no people.

---

## Пиктограммы (спрайты в начале `index.html`)

- **Lucide** (`ku-design-system/icons`, лицензия ISC) — интерфейсные иконки,
  красятся `currentColor`. Нужна новая — возьми файл из `icons/` ДС и добавь
  `<symbol>` в спрайт.
- **Предметные пиктограммы** (`#i-snow`, `#i-thermo`, `#i-box`, `#i-truck`,
  `#i-tag`) — дорисованы в стиле Lucide: viewBox 24, обводка 2, круглые концы.
- **Иллюстрации продуктов и СИЗ** (`#g-*`) — заливки на токенах палитры:
  булочки, наггетсы, фри, сыр, соусы, сухие товары, куртка, перчатки, варежки,
  шапка, халат, коробки (целая, мятая, обледеневшая, тяжёлая, хрупкая).

Правило ДС: эмодзи вместо иконок не используем, сырые цвета в разметку не
пишем — только токены `--ku-*` / `--pz-*`.
