***flex_container_function***

flex_container_function($display: flex, $direction: row, $flex_wrap: wrap, $align_items: center, $justify_content: center, $gap: 0px)

- $display
- $direction
- $flex_wrap
- $align_items
- $justify_content
- $gap

пример использования:

.not-found-container {
  @include mixins.flex_container_function($direction: column, $gap: 10px);
}

***respond_to***

respond_to($width, $type: 'min')

- $width
- $type

пример использования:

.not-found-heading {
  @include mixins.respond-to(screens-width.$screen-small, 'max') {
    font-size: 1.5em;
  }
}