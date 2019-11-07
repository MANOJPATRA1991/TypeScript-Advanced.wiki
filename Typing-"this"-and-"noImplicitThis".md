add `noImplicitThis: true` to `tsconfig.json` for type check on "this"

```
const elem = document.querySelector('.click');

function handleClick(this: HTMLAnchorElement, event: Event) { // Inferring "this" value in TypeScript, "event" is the first argument not "this"
    event.preventDefault(); // stops the default action of an element from happening.
    console.log(this.className);
}

elem.addEventListener('click', handleClick, false);
```