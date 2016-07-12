Отличия от Bootstrap 3.

Стили:
- [`5aa7b89`](https://github.com/gambala/bootstrap-components/commit/5aa7b89be02e8919e1bd3f1e4cdb79c951ccb182) Убрана тень при фокусе инпутов
- [`a1ccd64`](https://github.com/gambala/bootstrap-components/commit/a1ccd648e2cf85138728bcefe6a4dc60c1201e32) Убрана стилизация :focus везде, кроме инпутов, в угоду outline рамке
- [`7483add`](https://github.com/gambala/bootstrap-components/commit/7483add922cbce091e13302babf565b480acc85d) Удален bootstrap/_theme.scss
- [`a483db3`](https://github.com/gambala/bootstrap-components/commit/a483db37d02c92f9a9dc39883d98f0d4b804418d) .text-center центрует .img-responsive и вводимый текст в .form-control
- [`03d3e01`](https://github.com/gambala/bootstrap-components/commit/03d3e013bc19fed9c3e342b94afd9d251b310002) Добавлена интеграция с webfont в виде реакции на класс .wf-active

Классы:
- [`b69992d`](https://github.com/gambala/bootstrap-components/commit/b69992d476e1569c46f8e1c54aafa847c4b82d4c) Удален класс .btn-toolbar
- [`567d383`](https://github.com/gambala/bootstrap-components/commit/567d3838e6e559d39dd9b381be1bd265ec7a4ce1) Удален класс .page-header
- [`69e20f9`](https://github.com/gambala/bootstrap-components/commit/69e20f9c4f08974465cde2ea3f39c9f1a7630bed) Удален класс .alert-dismissable
- [`973bd33`](https://github.com/gambala/bootstrap-components/commit/973bd33174d4b4f9d80a56837b6b7477952059de) Удален класс .progress-striped
- [`3be7988`](https://github.com/gambala/bootstrap-components/commit/3be79887954d471dfda05aa48b5a4a3ba296d14e) Удален класс .initialism в угоду .abbr-acronym
- [`0bf7742`](https://github.com/gambala/bootstrap-components/commit/0bf77428e2a7135f3a1cb4bf8d572796ef7bde81) Удалены элементы blockquote - small и .small в угоду footer
- [`371e502`](https://github.com/gambala/bootstrap-components/commit/371e50200f242b2cc8f841cd18ff60815049b03e) Удален модификатор blockquote.pull-right
- [`24a4f3a`](https://github.com/gambala/bootstrap-components/commit/24a4f3ad5d0f3776cb87202e6006d38ef5b17b61) Удален модификатор .dropdown-menu.pull-right
- [`77ddeea`](https://github.com/gambala/bootstrap-components/commit/77ddeeae0e7748d5f62a8ff35863af704ae8cd09) Удалены модификаторы tooltip - .top-left, .top-right, .bottom-left и .bottom-right
- [`a483db3`](https://github.com/gambala/bootstrap-components/commit/a483db37d02c92f9a9dc39883d98f0d4b804418d) Добавлен класс .b для жирного текста - временно
- [`253d036`](https://github.com/gambala/bootstrap-components/commit/253d03604e68bc7c97efaa6d0c8d1040ed0140e7#diff-1a72596434e175bb4326d20d3870b16fR11) Добавлен класс .abbr-acronym

Функции и миксины:
- [`db07268`](https://github.com/gambala/bootstrap-components/commit/db07268f970e23749d13952c728a8aab4f3ab3b4) Удалены префикс-миксины и их использование в угоду autoprefixer
- [`684540a`](https://github.com/gambala/bootstrap-components/commit/684540a79b96f938ea6fa183131594b6601d443c) Добавлена функция gg()
- [`e716346`](https://github.com/gambala/bootstrap-components/commit/e716346ae831d8f5e6787534260657d1e5abc0ea) Добавлены функции rh() и rh-margin()
- [`7e1afb3`](https://github.com/gambala/bootstrap-components/commit/7e1afb3decfe7f85c57dc660fb8b141e06715d24) Добавлен миксин scrollbar
- [`fe28337`](https://github.com/gambala/bootstrap-components/commit/fe283372f316bb338eb0162e5b002f56d00ae861) Добавлены миксины для ретиновских изображений
- [`e95c5bd`](https://github.com/gambala/bootstrap-components/commit/e95c5bd9df8b87589af7a2d1750aae5f1a31943e) Добавлен миксин between-neighbours (TODO: удалить миксин)

Прочее:
- [`2485f05`](https://github.com/gambala/bootstrap-components/commit/2485f05cc977bd2a12978eab7b8d0b85c528e6df) Удалена поддержка mincer и compass в угоду sprockets
- [`8324424`](https://github.com/gambala/bootstrap-components/commit/8324424af3e94adeff55e507c02cb94d4b0b5d5a) Удалены все файлы конвертера, не относящиеся к стилям
- [`b998072`](https://github.com/gambala/bootstrap-components/commit/b998072a5f5a503f4aaeb25d5fe3422e33df03ab) Удален bootstrap.min.js
- [`ce99688`](https://github.com/gambala/bootstrap-components/commit/ce99688de97a000ffaa0ac3666f1a12ca8db7d0e) В .gitignore добавлены файлы проектов sublime text
