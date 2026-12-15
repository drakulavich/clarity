# Russian

Read this for Russian prose in any mode. Where it disagrees with `edit.md`, this file wins: the
English word lists, the dash habit and the title-case check do not carry over.

Write the review, the questions and the change note in Russian. Compose each sentence in Russian;
do not draft it in English and translate.

## What to look for

**Word-for-word translation.** The grammar is correct, yet nobody would say it. If the sentence
maps onto an English one word by word, ask who does what and say that afresh.

```txt
Я поддерживаю небольшую утилиту для этого     Для этого у меня есть небольшая утилита
Убедитесь, что вы сохранили ваш файл          Сохраните файл
Вы можете найти подробности в README          Подробности в README
Тест держит это поведение                     Тест проверяет это поведение
```

**`Ваш` for the reader's own things.** Russian drops the possessive or uses `свой`:
«откройте ваш терминал» → «откройте терминал»; «вы меняете ваши правила» → «вы меняете свои
правила». Keep `ваш` when the owner is in question.

**Dashes as glue.** A dash between two thoughts often hides the relation. Try a period, a colon,
`потому что`, `поэтому`, `но`. Look at paragraphs with several dashes first.

**Participle chains.** «Проверка, запускающаяся при изменении, затрагивающем установщик» →
«Проверка запускается, когда меняется установщик». One participle is fine.

**Invented borrowings.** A transliterated English word that the reader has never met makes them
translate it back. Use the Russian word or name the thing:

```txt
журни    путь пользователя          лейн    задание CI
хунк     фрагмент правки            мерж    слияние
```

Keep a borrowing that the author uses or that the trade has settled on: `баг`, `тикет`, `коммит`.
Do not purge them for purity.

**Latin and Cyrillic glued by a hyphen.** «PR-описание», «regex-замена» → «описание PR», «замена
по regex». Keep established forms such as «SQL-запрос».

**Labels without a meaning.** An internal number, a flag or an English term needs a few words on
first use: what it is, then its name.

**Officialese.** A verb turned into a noun: «осуществить проверку» → «проверить»; «для обеспечения
возможности запуска» → «чтобы запускалось». `Является` and `данный` belong in contracts and
standards; a single one elsewhere is not a finding.

## What is not a defect

- the dash in place of the missing verb: «Москва — столица»;
- «ёлочки», and `ё` or `е` as the author writes them;
- impersonal sentences: «нужно», «не хватает», «решили»;
- word order that puts the news at the end;
- `ты` or `вы`: keep the author's choice and do not mix them.

Leave quotations, names, commands and code as they are.

## Check

Read each changed sentence aloud. If you would not say it to a colleague, rewrite the thought, not
the words. Then run the rewrite check in `edit.md`.

`prose_stats.py` has English lists only. For Russian, use its word count, sentence lengths and
punctuation; a zero in the lists means nothing.
