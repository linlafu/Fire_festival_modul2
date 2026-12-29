# «Духи среди нас» — веб-плакат фестиваля духов огня

[Открыть плакат](https://linlafu.github.io/Fire_festival_modul2/)

Учебный проект на HTML и CSS. Сайт работает без JavaScript и сборки. Разметка плаката находится в [index.html](https://github.com/linlafu/Fire_festival_modul2/blob/main/index.html), изображения — в [assets](https://github.com/linlafu/Fire_festival_modul2/tree/main/assets), а стили подключаются отдельно: [сброс](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/reset.css), [шрифты](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/fonts.css) и [оформление и анимации](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css).

## Код сайта

Я задавал поведение карточек и текста, присылал PDF-макеты и скриншоты для правок. С помощью ChatGPT я уточнял задачи. Codex написал основную часть HTML и CSS.

Ниже — восемь примеров из переписки. Я сократил промпты, исправил опечатки и объединил сообщения об одной задаче. Ссылки ведут к итоговой реализации.

### 1. HTML и CSS без JavaScript

> Сделай плакат в проекте, используя только HTML и CSS.

Основная разметка находится в [index.html](https://github.com/linlafu/Fire_festival_modul2/blob/main/index.html). Страница подключает [reset.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/reset.css), [fonts.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/fonts.css) и [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css). Карточки переворачиваются через CSS checkbox-переключатели, поэтому отдельный JavaScript-файл не нужен.

### 2. Карточки с переворотом

> При наведении карточка переворачивается. На обратной стороне остаётся та же фотография, но появляется версия с духом и текстом. Клик закрепляет сторону до перезагрузки.

У каждой карточки есть лицевая и обратная стороны. Наведение и переключатель меняют только изображение; обратная сторона содержит новую иллюстрацию и подпись. Самопроизвольные вращения карточек удалены. Разметка карточек находится в [index.html](https://github.com/linlafu/Fire_festival_modul2/blob/main/index.html#L54), а CSS-переворот — в [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L274).

### 3. Независимая анимация надписей

> Если нажать на картинку, анимируется картинка. Если нажать на текст, анимируется только этот текст.

У изображений и надписей отдельные checkbox-переключатели. Надпись на обратной стороне карточки появляется при её перевороте, а собственный поворот запускается только наведением или кликом по самой надписи. Например, надписи дракона размечены в [index.html](https://github.com/linlafu/Fire_festival_modul2/blob/main/index.html#L67), а их CSS-состояния заданы в [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L331).

### 4. Шрифты плаката

> Подключи Yeseva One и Comforter Brush и используй их в заголовках и рукописных словах.

В [fonts.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/fonts.css#L1) подключены Yeseva One и Comforter Brush. Переменные шрифтов используются для заголовков, декоративных надписей и текста карточек.

### 5. «Духи»: цвет и раздвижение слов

> Слова «ДУХИ» должны менять цвет и разъезжаться. «Духи» меняет положение и шрифт, а вопросительные знаки тоже наклонены.

Четыре повторяющихся слова управляются общей текстовой областью: при наведении или клике они раздвигаются и принимают разные цвета. Остальные надписи имеют свои текстовые переключатели, поэтому их движение не зависит от клика по соседней картинке. Стили группы находятся в [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L510).

### 6. Капля и разводы на воде

> Анимируй падение капли и круги на воде. Перевёрнутую водную карточку оставь перевёрнутой.

Падение капли, расширяющиеся круги и блик заданы CSS-анимациями. Водная иллюстрация остаётся в своей заданной ориентации во время анимации. Эти эффекты находятся в [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L1159).

### 7. Нижняя подпись

> Нижний текст сначала перевёрнут, а при наведении становится читаемым.

Подпись «Лавр Брюхов / БРИЦП261» — отдельная текстовая карточка. Она начинает в перевёрнутом виде и поворачивается по наведению или клику; клик закрепляет её до перезагрузки. Реализация находится в [index.html](https://github.com/linlafu/Fire_festival_modul2/blob/main/index.html) и [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L1018).

### 8. Адаптивные макеты

> Расположи элементы как в PDF для экранов шириной 744 и 393 пикселя. Если элемента нет в макете, скрой его.

Для узкого экрана плакат перестраивается в две колонки. В CSS заданы пропорции для ширины 744 пикселя и отдельное соотношение сторон для 393 пикселей. Карточки, отсутствующие в мобильных макетах, скрываются. Правила адаптива находятся в [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L1305) и [style.css](https://github.com/linlafu/Fire_festival_modul2/blob/main/styles/style.css#L1572).
