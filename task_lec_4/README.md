# Container Queries в CSS
Вариант: 76, дополнение под номером 2
## Как было

Медиазапрос `@media` проверяет ширину области просмотра браузера. Если окно достаточно широкое, карточка становится двухколоночной даже в узкой боковой панели.

```css
.card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 600px) {
  .card {
    grid-template-columns: 1fr 2fr;
  }
}
```

## Как стало

Контейнерный запрос `@container` проверяет ширину обёртки карточки. Свойство `container-type: inline-size` позволяет использовать размер обёртки в запросе. Карточка занимает одну колонку при ширине обёртки меньше 600 пикселей и две колонки при ширине от 600 пикселей.

```html
<div class="card-wrapper">
  <article class="card">
    <h2>Заголовок карточки</h2>
    <p>Краткое описание.</p>
  </article>
</div>
```

```css
.card-wrapper {
  container-type: inline-size;
}

.card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@container (min-width: 600px) {
  .card {
    grid-template-columns: 1fr 2fr;
  }
}
```