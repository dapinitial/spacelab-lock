# spacelab-lock

The 2014 davidpuerto.com combination lock, rebuilt. One source, mounted by
spacelabforever.com and davidpuerto.com, so a fix on one is a fix on both.

## Use

```sh
npm install github:dapinitial/spacelab-lock
```

```js
import 'spacelab-lock';                    // defines <spacelab-lock>
import 'spacelab-lock/spacelab-lock.css';  // its styles
```

```html
<spacelab-lock enter-href="/somewhere">
<!-- or go-href="/somewhere": no reveal panel, the page goes straight there once the lock blows;
     add go-image="/first-frame.webp" to dissolve through the smoke into that picture first -->
  <!-- optional: a child with slot="prize" spins in once the lock opens -->
</spacelab-lock>
```

`gsap` and `three` are peer dependencies: install them in the site.

## Events

The lock tells its story as bubbling `sl-note` events, `detail = { name, ...data }`:

| name | data |
|---|---|
| `lock_hint` | |
| `lock_clamp` | `{ ring }` |
| `lock_timeout` | `{ combo }` |
| `lock_open` | `{ hinted }` |

```js
document.addEventListener('sl-note', (e) => analytics(e.detail.name, e.detail));
```

## Release

Every site pins a commit in its lockfile. After a change here:

```sh
git commit -am "..." && git push
cd ../spacelabforever && npm update spacelab-lock && git commit -am "Lock: ..." && git push
cd ../davidpuerto.com-portfolio && npm update spacelab-lock && git commit -am "Lock: ..." && git push
```
