## Intro

What is deprecation, why does it happen and how do I stop it?

*First of all, you're asking too many questions.*

> Deprecation means that there won't be active development and maintainance done on the stylesheet in the future.

> That being said, a stylesheet may still get patched after a css selector is changed or such. In that case, create a new issue/pr.

### Deprecation notice
> A deprecated stylesheet creates a message at the bottom of settings.
![Deprecated stylesheet message](https://i.imgur.com/JCQcIxe.png)

### List of deprecated stylesheets
<details>
<summary>layout.css</summary>

> **function**: Horizontal server bar and server folders\
> **reason**: split into `server-bar.css` and `server-folders.css`
</details>

<details>
<summary>theme.css</summary>

> **function**: All in one theme stylesheet\
> **reason**: Tried to do too much. `base.css` is now the core of a theme, with specialised features in other stylesheets (see `candy-land.css`)
</details>