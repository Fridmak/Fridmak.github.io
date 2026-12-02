# fridmak.github.io

Личный сайт-портфолио Андрея Батина — .NET backend developer.

Одностраничник без фреймворков, сборки и зависимостей. Деплоится через GitHub Pages из ветки `main`.

## Структура

```
index.html        вся разметка и контент
styles.css        оформление, адаптив, анимации
script.js         прогресс скролла, reveal-анимации, счётчики, активный пункт меню
favicon.svg       иконка
Batin_Andrey_CV.pdf  актуальная .NET-версия резюме для скачивания (копия Batin_Andrey_CV_NET_2026.pdf)
```

## Локальный запуск

```bash
python -m http.server 8123
```

Открыть `http://localhost:8123`.

## Правки

Контент — прямо в `index.html`: секции идут по порядку `hero → metrics → experience →
projects → oss → stack → education → contact`. Стили — в `styles.css`, токены темы
в `:root` (цвета, радиусы, шрифты).

`Batin_Andrey_CV.pdf` — копия актуальной .NET-версии из `Резюме_ИТОГ/Batin_Andrey_CV_NET_2026.pdf`: после пересборки резюме файл нужно скопировать заново.

Числа в блоке `metrics` задаются атрибутом `data-value` у элементов `.counter`; `script.js` анимирует только числа, текст в `.metric__value` не анимируется.
