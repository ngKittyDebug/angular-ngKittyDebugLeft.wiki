***flex_container_function - миксина для flex контейнера***

flex_container_function($display: flex, $direction: row, $flex_wrap: wrap, $align_items: center, $justify_content: center, $gap: 0px)

- **$display** - переменная для свойства `display`. По умолчанию `flex`;
- **$direction** - переменная свойства `flex-direction`. По умолчанию `row`;
- **$flex_wrap** - переменная свойства `flex-wrap`. По умолчанию `wrap`;
- **$align_items** - переменная свойства `align-items`. По умолчанию `center`;
- **$justify_content** - переменная свойства `flex-wrap`. По умолчанию `center`;
- **$gap** - переменная свойства `gap`. По умолчанию `0px`;

пример использования:
```scss
.not-found-container {
  @include mixins.flex_container_function($direction: column, $gap: 10px);
}
```

***respond_to - миксина для медиа запроса***

respond_to($width, $type: 'min')

- **$width** - значение ширина в условии медиа запроса `@media (min-width: 768px)`. По умолчанию значения нет;
- **$type** - тип направления в медиа запросе (min/max) `@media (min-width: 768px)`. По умолчанию min;

@media (#{$type}-width: $width) {
    @content;
  }

пример использования:
```scss
.not-found-heading {
  @include mixins.respond-to(screens-width.$screen-small, 'max') {
    font-size: 1.5em;
  }
}
```