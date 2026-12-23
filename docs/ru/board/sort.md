[English](../../en/board/sort.md) | **Русский**

# Сортировка и раскладка карточек

Панель **Sort** приводит карточки к нужному размеру и выстраивает их рядами. Она есть в двух меню:

- В меню доски панель действует на все карточки моделей и сцен.
- В общем меню выделения панель действует на выделенные карточки моделей и сцен.

Карточки изображений и текстовые заметки остаются на своих местах, если они не входят в группу.

На кнопках панели вместо названий показаны значки. Если навести мышь на кнопку, в строке подсказки меню появятся её название и действие.

![Панель Sort в меню доски; цифры отмечают кнопки, описанные на этой странице.](../img/board/sort_panel.webp)

## Размеры и раскладка

- **Same Size** (1) <img src="../img/icons/sort-same-size.webp" alt="кнопка Same Size" height="22">

  Делает все карточки одного размера. Размер каждой карточки меняется относительно её середины, поэтому карточки остаются на своих местах.

- **Original Size** (2) <img src="../img/icons/sort-original-size.webp" alt="кнопка Original Size" height="22">

  Возвращает каждой карточке размер, который соответствует реальному размеру её модели.

- **Arrange to Window** (3) <img src="../img/icons/sort-arrange.webp" alt="кнопка Arrange to Window" height="22">

  Плотно укладывает карточки в один блок по форме видимой части доски. Размеры карточек не меняются.

## Сортировка рядами

Кнопки под надписью **Sort By** выстраивают карточки рядами.

| Кнопка | Порядок |
|---|---|
| <img src="../img/icons/sort-format.webp" alt="кнопка Format" height="22"> **Format** (4) | Отдельные ряды для каждого формата файлов: FBX, OBJ, STL и других. |
| <img src="../img/icons/sort-type.webp" alt="кнопка Type" height="22"> **Type** (5) | Модели с UV-развёрткой, собственными нормалями или текстурами размещаются отдельно от моделей, у которых таких данных нет. Сцены размещаются в отдельных рядах. |
| <img src="../img/icons/sort-polycount.webp" alt="кнопка Polycount" height="22"> **Polycount** (6) | По числу треугольников: от меньшего к большему. |
| <img src="../img/icons/sort-real-size.webp" alt="кнопка Real Size" height="22"> **Real Size** (7) | По реальному размеру моделей: от меньшего к большему. |
| <img src="../img/icons/sort-name.webp" alt="кнопка Name" height="22"> **Name** (8) | По имени: от A до Z. Числа в именах сравниваются по значению. |

В подсказке кнопки **Type** два типа моделей названы Game Ready и Highpoly. К типу Highpoly относятся модели без UV-развёртки, собственных нормалей и текстур, например скульпты, сканы и файлы STL, а также все CAD-модели.

Чтобы изменить порядок на обратный, нажмите ту же кнопку ещё раз. Значок на кнопке показывает порядок, который даст следующее нажатие. Например, на кнопке **Name** стрелка направлена от A к Z <img src="../img/icons/sort-name.webp" alt="от A к Z" height="22">, а после нажатия она направлена от Z к A <img src="../img/icons/sort-name-reversed.webp" alt="от Z к A" height="22">.

![Карточки моделей пяти форматов до сортировки по формату (1) и после неё (2).](../img/board/sort_by-format.webp)<br><sub>Models: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers, [Portable Generator](https://polyhaven.com/a/portable_generator) by James Ray Cock, [Cannon 01](https://polyhaven.com/a/cannon_01) by James Ray Cock and Yann Kervran, [Vintage Video Camera](https://polyhaven.com/a/vintage_video_camera) by James Ray Cock and Jenelle van Heerden (Poly Haven, CC0); Warrior, Wizard, and Ranger from [RPG Characters](https://quaternius.com/packs/rpgcharacters.html) by Quaternius (CC0); [MBE PMI test case models](https://www.nist.gov/ctl/smart-connected-systems-division/smart-connected-manufacturing-systems-group/mbe-pmi-0) from the National Institute of Standards and Technology (Public Domain)</sub>

Цифрой 1 отмечены карточки до сортировки, а цифрой 2 отмечены те же карточки после сортировки по формату. Каждый ряд занимают модели одного формата.

## Правила

- Скрытые карточки остаются на своих местах.
- Группа сортируется как одно целое, и карточки внутри неё сохраняют своё расположение. Число треугольников и размер группы равны сумме по всем её моделям. Формат и тип у группы такие, какие чаще всего встречаются среди её моделей.
- Каждое нажатие кнопки считается одним шагом отмены.

## См. также

- [Группировка карточек](groups.md)
- [Юниты и размер модели](../viewing/units.md)

---

[← Группировка карточек](../board/groups.md) | [Содержание](../README.md) | [Переименование моделей →](../board/rename.md)
