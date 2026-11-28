# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение.
Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [x] атомарные коммиты (по одному от каждого участника):
@NaVi-4oK (капитан) ` a10e54365747b1475a295f22e95c29ee02c9b31c`,
@Dragunov37 `a3112e6`,
@va-podd `d3ff51541b54865eb031d993914c902c978c2e03`,
@kollossjoms `853ae18`,
@mishany777 `e852aea`,
@Taragi-GG `51c76da` ,
@VFlovOne `42217d03eb58e1676447b96bc2b8d0dc56fd3402`,
@calyakinegor-eng `ea0f7ed`.
- [x] естественный конфликт разрешён: `a10e54365747b1475a295f22e95c29ee02c9b31c `
- [x] найдена внутренняя несогласованность: S? сломался после - проблем не возникло
- [x] git bisect: good=`62a928fd73a4d0c4eebf9c55beafb21004273c6d`, bad=`eea23d2ee72ac7fca315391a2baa788577eb0a4f`, culprit=`eea23d2ee72ac7fca315391a2baa788577eb0a4f`
- [x] решение: подтяжки — `a10e54365747b1475a295f22e95c29ee02c9b31c` — дополнен канон правилом автономного аварийного питания шлюза, исправление - `a4396a1de364709abcfc4e195c4ffe40add94e99` — устранено дублирование.
- [ ] rebase: <old> → <new>
- [x] PR + review: `https://github.com/Taragi-GG/p105-fork/pull/1`
- [ ] cherry-pick / backport: <link>
- [x] тег v0.4 `https://github.com/Taragi-GG/p105-fork/blob/main/release/v0.4.md` и release notes `https://github.com/Taragi-GG/p105-fork/blob/main/release-notes.md`  
- [ ] TBD-шаг: короткая ветка, сразу в main — <hash>
- [ ] GitFlow-шаг: release-ветка + backport — <link>

## Рефлексия

3–4 предложения: что было самым трудным, где подтяжки, где настоящее исправление.

## Схема истории

Нарисуйте историю (`git log --graph --oneline --all`) в Mermaid:

```mermaid
gitGraph
  commit id: "init"
  branch scene/01
  commit id: "A"
  checkout main
  commit id: "B"
  merge scene/01
  branch scene/02
  commit id: "C"
  checkout main
  merge scene/02
  commit id: "revert"
```
