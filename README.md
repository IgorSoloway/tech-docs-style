# tech-docs-style

Skill для Claude (Cowork / Claude Code) — генерация технической документации в фирменном стиле: standalone HTML-страница с тёмной боковой навигацией, шрифтами JetBrains Mono + Manrope, надзаголовком-крошкой, нумерованными разделами, цветными callout-блоками (info / tip / warn / danger) и табличными справочниками.

## Состав

```
SKILL.md            — инструкции скилла (фронтматтер name/description + правила)
assets/template.html — дизайн-система: CSS-переменные и все компоненты с примерами
```

## Установка

**Cowork (десктоп):** Settings → Capabilities → добавить скилл (или кнопка «Save skill» при шаринге `.skill`-пакета).

**Claude Code:** скопировать папку в `~/.claude/skills/tech-docs-style/` (или в `.claude/skills/` внутри проекта). Claude подхватит её по `SKILL.md`.

## Как пользоваться

Просто попроси Claude «оформи как документацию / сделай доку / страницу про X как на сайт». Скилл прочитает `assets/template.html`, скопирует шаблон и заменит контент, не переписывая CSS.

> При добавлении страницы на devdump.ru: соблюдай структуру `<section id="...">` + `<h2>` (plain text), нумерацию выноси в `<span class="section-num">` снаружи `<h2>` — иначе сломается парсинг разделов.
