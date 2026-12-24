[English](../en/README.md) | **Русский**

# Руководство пользователя MeshGarage

Это руководство по MeshGarage, приложению для быстрого просмотра и полной проверки больших коллекций 3D-моделей. На одной доске можно открыть сотни моделей, сравнить их, объединить в группы и сохранить проект, в котором файлы разложены по папкам. Руководство описывает версию для Windows.

![Доска с карточками моделей, двумя группами и текстовой заметкой.](img/getting-started/board-overview.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0); [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## Как читать руководство

- Если вы ещё не работали с MeshGarage, прочитайте страницу [Что такое MeshGarage](getting-started/overview.md), а затем пройдите урок [Первая доска](getting-started/first-board.md). Он занимает около 15 минут.
- Если нужно решить конкретную задачу, найдите в оглавлении страницу о ней. Каждую страницу можно читать отдельно. В конце большинства страниц есть ссылки на связанные темы.
- Если нужно узнать, что делает параметр, введите в поиск его английское название.
- Если приложение работает не так, как ожидалось, откройте страницу [Устранение неполадок](reference/troubleshooting.md).
- Если встретился незнакомый термин, найдите его на странице [Глоссарий](reference/glossary.md).

## Как записаны названия и клавиши

Названия кнопок, панелей и параметров приведены на английском языке, как на снимках экрана, и выделены полужирным, например **Wireframe Overlay**. Интерфейс MeshGarage доступен на шести языках. Если у вас выбран другой язык, найдите нужный элемент интерфейса по снимку экрана или переключите интерфейс на английский. См. [Установка и запуск MeshGarage](getting-started/install.md).

Путь вида **Menu** > **Preferences** > **General** показывает, какие пункты нужно выбрать и в каком порядке.

Клавиши записаны так, как их показывает приложение, например `Ctrl+Z`. Везде указаны клавиши по умолчанию. Для большинства действий можно назначить другие клавиши. См. [Клавиатура и мышь](reference/shortcuts.md).

## Начало работы

- [Что такое MeshGarage](getting-started/overview.md): доска, карточки и задачи приложения
- [Установка и запуск MeshGarage](getting-started/install.md): требования, установщик, переносная версия, язык
- [Первая доска](getting-started/first-board.md): урок на 15 минут
- [Интерфейс](getting-started/interface.md): строка заголовка, доска, меню и панели
- [Что нового](getting-started/whats-new.md): возможности версии 1.0

## Доска

- [Открытие моделей и других файлов](board/open-files.md): файлы, папки, архивы, проекты
- [Перемещение по доске](board/navigate.md): сдвиг, масштаб, выделение, размер карточек, отмена
- [Меню карточки и меню доски](board/menus.md): панели, подсказки, закрепление, размер меню
- [Outliner](board/outliner.md): содержимое доски в виде списка
- [Группировка карточек](board/groups.md): группы и вложенные группы
- [Сортировка и раскладка карточек](board/sort.md): размеры, ряды, порядок
- [Переименование моделей](board/rename.md): одна модель или всё выделение
- [Текст, пометки и изображения](board/notes.md): текст, стрелки и изображения рядом с моделями
- [Фон, сетка и направляющие](board/board-settings.md): внешний вид доски

## Просмотр модели

- [Поворот модели, проекция и Turntable](viewing/camera.md): осмотр модели со всех сторон, перспективная и ортогональная проекция, непрерывное вращение
- [Clay, PBR и вид нормалей](viewing/shading.md): режимы затенения и отображение рёбер
- [Срез модели](viewing/slice.md): взгляд внутрь модели
- [Измерение модели](viewing/measure.md): габариты и расстояния
- [Юниты и размер модели](viewing/units.md): реальный размер на доске
- [Скрытие объектов и разнесённый вид](viewing/parts.md): объекты и подобъекты

## Свет

- [Студийный свет](light/studio-lights.md): ключевой, заполняющий и контровой свет
- [Освещение HDRI](light/hdri.md): свет от карты окружения
- [Тени AO Shadow и RT Shadow](light/shadows.md): затенение в углублениях и падающая тень

## Материалы и текстуры

- [Материалы Clay](materials/clay.md): пресеты пластика, металла, ткани и смолы
- [Материалы PBR и стекло](materials/pbr.md): значения для каждого материала
- [Текстуры и слоты](materials/textures.md): таблица материалов и карт
- [Поиск текстур для модели](materials/texture-search.md): где приложение ищет файлы и как их называть
- [Ноды текстур и UV](materials/nodes.md): карты и UV-развёртки рядом с карточкой модели
- [UV-каналы и UDIM](materials/uv.md): слои и тайлы

## Проверка файла

- [Панель File Info](inspect/file-info.md): что содержит файл
- [Проверка геометрии](inspect/mesh-analysis.md): поиск ошибок и особенностей геометрии, показ их на модели
- [Ошибки и особенности геометрии](inspect/mesh-errors.md): что означает каждый результат проверки

## Анимация и скелет

- [Воспроизведение анимации](animation/playback.md): клипы и кадры
- [Скелет, веса и Blend Shapes](animation/rig.md): кости, влияние костей, формы
- [Добавление файлов анимации](animation/animation-files.md): клипы из других файлов

## Сцены

- [Карточки сцен](scenes/scenes.md): несколько моделей в одной карточке
- [Scene Editor](scenes/scene-editor.md): расстановка объектов сцены
- [Присоединение модели к сцене](scenes/attach.md): поверхность к поверхности
- [Камеры и источники света файла](animation/file-cameras-lights.md): вид из камер файла FBX, движение камер и источники света

## 3D-печать

- [Проверки для 3D-печати](print/print-checks.md): тонкие стенки и мелкий рельеф
- [Детали и физика моделей](print/pieces-physics.md): зазоры и подвижные детали

## Результаты

- [Рендер изображения](output/render-image.md): доска в виде изображения
- [Рендер видео](output/render-video.md): видео с вращением моделей
- [Сохранение и открытие проектов](output/projects.md): файлы досок
- [Сохранение проекта с сортировкой](output/sorted-project.md): группы становятся папками

## Справочник

- [Настройки приложения](reference/preferences.md): окно Preferences
- [Клавиатура и мышь](reference/shortcuts.md): клавиши и действия мышью по умолчанию
- [Поддерживаемые форматы](reference/formats.md): какие данные читаются из каждого формата
- [ИИ-агенты](reference/ai-agents.md): работа агента с доской и файлами
- [Лицензия](reference/license.md): условия использования и файл лицензии для организаций
- [Устранение неполадок](reference/troubleshooting.md): признаки и решения
- [Глоссарий](reference/glossary.md): термины руководства
