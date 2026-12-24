<div align="center">

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/logo-on-dark.png">
<img src="assets/logo-on-light.png" alt="MeshGarage" width="390">
</picture>
</p>

**Бесконечная 2D-доска для 3D-моделей**

Быстрый просмотр, проверка и анализ больших коллекций: от игровых ассетов, сцен и скелетной анимации до моделей для 3D-печати.

[English](README.md) | **Русский**

[Скачать](#скачать) | [Возможности](#возможности) | [Документация](#документация) | [Лицензия](#лицензия)

</div>

![Доска с карточками моделей, двумя группами и текстовой заметкой.](docs/ru/img/getting-started/board-overview.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran (Poly Haven, CC0); [Sphinx (plaster cast KAS38)](https://open.smk.dk/artwork/image/KAS38) from SMK, Statens Museum for Kunst (Public Domain); [Toy Car](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ToyCar) by Guido Odendahl and Eric Chadwick (Khronos glTF Sample Assets, CC0)</sub>

## Скачать

| MeshGarage 1.0 для Windows | Размер | |
|---|---|---|
| **Установщик** | 23 МБ | [MeshGarage-1.0.0-Setup.exe](https://github.com/SRJ-v2/MeshGarage/releases/latest/download/MeshGarage-1.0.0-Setup.exe) |
| **Переносная версия**, работает без установки | 34 МБ | [MeshGarage-1.0.0-portable.zip](https://github.com/SRJ-v2/MeshGarage/releases/latest/download/MeshGarage-1.0.0-portable.zip) |

Нужны 64-разрядная Windows 10 или 11 и видеокарта с поддержкой DirectX 12 или Vulkan. Учётная запись, лицензионный ключ и подключение к сети не требуются.

[Системные требования и установка](docs/ru/getting-started/install.md) | [Что нового в версии 1.0](docs/ru/getting-started/whats-new.md) | [Все выпуски](https://github.com/SRJ-v2/MeshGarage/releases)

> **Примечание.** У установщика пока нет цифровой подписи, поэтому Windows может предупредить о неизвестном приложении. Чтобы продолжить, нажмите **Подробнее**, а затем **Выполнить в любом случае**.

## Возможности

Доска поддерживает больше миллиарда треугольников в реальном времени. При первом открытии MeshGarage сохраняет подготовленную модель в кеш, поэтому в следующий раз она откроется быстрее.

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/ru/materials/texture-search.md"><img src="docs/ru/img/board/open-files_folder.webp" alt="Текстуры подбираются сами"></a>
<h3>Текстуры подбираются сами</h3>
Перетащите на доску папку или ZIP-архив с моделями и текстурами. MeshGarage поместит каждую текстуру в нужный слот материала. Приложение учитывает не только имена файлов, но и сами изображения.
<br><a href="docs/ru/materials/texture-search.md">Подробнее</a>
</td>
<td width="50%" valign="top">
<a href="docs/ru/output/sorted-project.md"><img src="docs/ru/img/output/sorted-project_folders.webp" alt="Группы на доске становятся папками на диске"></a><br><sub>Model: <a href="https://open.smk.dk/artwork/image/KAS38">Sphinx (plaster cast KAS38)</a> from SMK, Statens Museum for Kunst (Public Domain)</sub>
<h3>Группы на доске становятся папками на диске</h3>
Выделите модели и нажмите <kbd>Ctrl+G</kbd>, чтобы объединить их в группу. Название группы станет именем папки, когда вы сохраните проект командой <b>Save Sorted Project</b>. Исходные файлы не изменятся.
<br><a href="docs/ru/output/sorted-project.md">Подробнее</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/ru/inspect/mesh-analysis.md"><img src="docs/ru/img/inspect/mesh-analysis_marks.webp" alt="Анализ геометрии прямо на модели"></a>
<h3>Анализ геометрии прямо на модели</h3>
Команда <b>Check Mesh</b> находит вывернутые нормали, несоединённые вершины и другие ошибки. Наведите мышь на название ошибки, и на модели подсветятся места с этой ошибкой.
<br><a href="docs/ru/inspect/mesh-analysis.md">Подробнее</a>
</td>
<td width="50%" valign="top">
<a href="docs/ru/print/pieces-physics.md"><img src="docs/ru/img/print/pieces-physics_pull.webp" alt="Проверки перед 3D-печатью"></a>
<h3>Проверки перед 3D-печатью</h3>
Потяните деталь гибкой игрушки мышью, и станет видно, что двигается, а что соединено. Тонкие стенки и узкие зазоры подсвечиваются на модели.
<br><a href="docs/ru/print/pieces-physics.md">Подробнее</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/ru/materials/clay.md"><img src="docs/ru/img/materials/clay_presets.webp" alt="Один свет для всех моделей"></a>
<h3>Один свет для всех моделей</h3>
Студийный свет или HDRI освещает все модели одинаково. С пресетами Clay скульпт выглядит как пластик, металл или смола.
<br><a href="docs/ru/materials/clay.md">Подробнее</a>
</td>
<td width="50%" valign="top">
<a href="docs/ru/scenes/scenes.md"><img src="docs/ru/img/scenes/scenes_card.webp" alt="Сцена из разных файлов"></a>
<h3>Сцена из разных файлов</h3>
Модели из разных файлов можно собрать в общую сцену: поставьте одну модель на другую, поверхность к поверхности.
<br><a href="docs/ru/scenes/scenes.md">Подробнее</a>
</td>
</tr>
</table>

MeshGarage также воспроизводит [анимацию и показывает скелет](docs/ru/animation/rig.md), делает [срез модели](docs/ru/viewing/slice.md) и [измеряет её](docs/ru/viewing/measure.md). Приложение сохраняет доску как [изображение](docs/ru/output/render-image.md) или [видео](docs/ru/output/render-video.md) и работает с [ИИ-агентами](docs/ru/reference/ai-agents.md) через командную строку и MCP.

## Форматы моделей

FBX, OBJ, glTF, GLB, STL, PLY, 3MF, STEP, IGES, USD

[Что MeshGarage читает из каждого формата](docs/ru/reference/formats.md)

## Документация

[Руководство пользователя](docs/ru/README.md) дополнено снимками экрана и видео. Знакомство с MeshGarage лучше начать с урока [Первая доска](docs/ru/getting-started/first-board.md): он займёт около 15 минут.

| Раздел | Страницы |
|---|---|
| **Начало работы** | [Что такое MeshGarage](docs/ru/getting-started/overview.md) · [Установка и запуск MeshGarage](docs/ru/getting-started/install.md) · [Первая доска](docs/ru/getting-started/first-board.md) · [Интерфейс](docs/ru/getting-started/interface.md) · [Что нового](docs/ru/getting-started/whats-new.md) |
| **Доска** | [Открытие моделей и других файлов](docs/ru/board/open-files.md) · [Перемещение по доске](docs/ru/board/navigate.md) · [Меню карточки и меню доски](docs/ru/board/menus.md) · [Outliner](docs/ru/board/outliner.md) · [Группировка карточек](docs/ru/board/groups.md) · [Сортировка и раскладка карточек](docs/ru/board/sort.md) · [Переименование моделей](docs/ru/board/rename.md) · [Текст, пометки и изображения](docs/ru/board/notes.md) · [Фон, сетка и направляющие](docs/ru/board/board-settings.md) |
| **Просмотр модели** | [Поворот модели, проекция и Turntable](docs/ru/viewing/camera.md) · [Clay, PBR и вид нормалей](docs/ru/viewing/shading.md) · [Срез модели](docs/ru/viewing/slice.md) · [Измерение модели](docs/ru/viewing/measure.md) · [Юниты и размер модели](docs/ru/viewing/units.md) · [Скрытие объектов и разнесённый вид](docs/ru/viewing/parts.md) |
| **Свет** | [Студийный свет](docs/ru/light/studio-lights.md) · [Освещение HDRI](docs/ru/light/hdri.md) · [Тени AO Shadow и RT Shadow](docs/ru/light/shadows.md) |
| **Материалы и текстуры** | [Материалы Clay](docs/ru/materials/clay.md) · [Материалы PBR и стекло](docs/ru/materials/pbr.md) · [Текстуры и слоты](docs/ru/materials/textures.md) · [Поиск текстур для модели](docs/ru/materials/texture-search.md) · [Ноды текстур и UV](docs/ru/materials/nodes.md) · [UV-каналы и UDIM](docs/ru/materials/uv.md) |
| **Проверка файла** | [Панель File Info](docs/ru/inspect/file-info.md) · [Проверка геометрии](docs/ru/inspect/mesh-analysis.md) · [Ошибки и особенности геометрии](docs/ru/inspect/mesh-errors.md) |
| **Анимация и скелет** | [Воспроизведение анимации](docs/ru/animation/playback.md) · [Скелет, веса и Blend Shapes](docs/ru/animation/rig.md) · [Добавление файлов анимации](docs/ru/animation/animation-files.md) |
| **Сцены** | [Карточки сцен](docs/ru/scenes/scenes.md) · [Scene Editor](docs/ru/scenes/scene-editor.md) · [Присоединение модели к сцене](docs/ru/scenes/attach.md) · [Камеры и источники света файла](docs/ru/animation/file-cameras-lights.md) |
| **3D-печать** | [Проверки для 3D-печати](docs/ru/print/print-checks.md) · [Детали и физика моделей](docs/ru/print/pieces-physics.md) |
| **Результаты** | [Рендер изображения](docs/ru/output/render-image.md) · [Рендер видео](docs/ru/output/render-video.md) · [Сохранение и открытие проектов](docs/ru/output/projects.md) · [Сохранение проекта с сортировкой](docs/ru/output/sorted-project.md) |
| **Справочник** | [Настройки приложения](docs/ru/reference/preferences.md) · [Клавиатура и мышь](docs/ru/reference/shortcuts.md) · [Поддерживаемые форматы](docs/ru/reference/formats.md) · [ИИ-агенты](docs/ru/reference/ai-agents.md) · [Лицензия](docs/ru/reference/license.md) · [Устранение неполадок](docs/ru/reference/troubleshooting.md) · [Глоссарий](docs/ru/reference/glossary.md) |

## Лицензия

MeshGarage бесплатен для всех: для личной и коммерческой работы, для одного человека и для компании любого размера. Условия описаны в [лицензионном соглашении](LICENSE.md) (на английском языке).

Исходный код MeshGarage закрыт. В этом репозитории лежит документация, а готовые файлы приложения находятся на странице [Releases](https://github.com/SRJ-v2/MeshGarage/releases).

Разработчик: Сергей Поповичев (SRJ_2.0). Вопросы и сообщения об ошибках: contact@srj-2.com
