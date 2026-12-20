1. Випадаючий список

```html
<details>
  <summary>Хто ми?</summary>
  <p>Ми команда розробників, яка робить класні веб-проєкти.</p>
</details>

<details open>
  <summary>Як з вами зв'язатися?</summary>
  <p>Напишіть нам на email або в Telegram.</p>
</details>
```

2. Акордеон

Якщо в кількох <details> однакове значення name, то при відкритті одного інші автоматично закриваються (підтримується в сучасних браузерах):

```html
<details name="faq">
  <summary>Хто ми?</summary>
  <p>Відповідь 1</p>
</details>
<details name="faq">
  <summary>Що ми робимо?</summary>
  <p>Відповідь 2</p>
</details>
```

3. Також є <datalist>, що працює як input з підказками:

```html
<input list="cities" />
<datalist id="cities">
  <option value="Київ" />
  <option value="Львів" />
</datalist>
```
