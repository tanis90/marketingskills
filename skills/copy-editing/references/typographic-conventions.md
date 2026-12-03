# Typographic Conventions for Chinese and Mixed Copy

Rules for the characters between the words: spaces, punctuation width, and how numbers and names are written. They apply to any copy that contains Chinese, including Chinese mixed with English or numbers.

These are conventions, not grammar. A sentence that breaks one is still correct Chinese. But a page of tight spacing and half-width commas reads as unproofed, the way a page of typos does, and readers notice the roughness before they read the claim.

**Level key**

- **Ban**: fix it every time.
- **Project style**: neither choice is wrong. Pick one and hold it across the page, the site, and the campaign. A document that mixes both is the problem, not the choice.
- **Leave alone**: looks like a violation but is correct.

These rules don't apply to pure English text. Don't add spaces inside an English sentence, and don't convert a quote that is entirely in English to full-width punctuation.

---

## Contents

- Spacing
- Punctuation
- Numbers
- Names
- Project-style choices
- Leave alone
- The self-check

---

## Spacing

### 1. Space between Chinese and Latin letters (Ban)

Chinese characters are square and even. Latin letters are narrow and uneven. Without a space, the word boundary disappears into the line.

- ✗ 在LeanCloud上，数据存储是围绕`AVObject`进行的。
- ✓ 在 LeanCloud 上，数据存储是围绕 `AVObject` 进行的。

**Fix:** one half-width space on each side of the Latin text. This covers English words, abbreviations (SaaS, API, KPI), and inline code.

### 2. Space between Chinese and numbers (Ban)

- ✗ 今天出去买菜花了5000元。
- ✓ 今天出去买菜花了 5000 元。

### 3. Space between a number and its unit (Ban)

- ✗ 我家的光纤入屋宽带有 10Gbps，SSD 一共有 20TB。
- ✓ 我家的光纤入屋宽带有 10 Gbps，SSD 一共有 20 TB。

**Exception:** no space before a degree sign or a percent sign. See Leave alone.

### 4. No space next to full-width punctuation (Ban)

Full-width punctuation already carries space on both sides. Adding a real space doubles it and leaves a visible gap.

- ✗ 刚刚买了一部 iPhone ，好开心！
- ✗ 刚刚买了一部 iPhone， 好开心！
- ✗ 嗨！ 你知道嘛？
- ✓ 刚刚买了一部 iPhone，好开心！
- ✓ 嗨！你知道嘛？

---

## Punctuation

### 5. Full-width punctuation in Chinese sentences (Ban)

Chinese sentences use Chinese punctuation: `，。！？；：` instead of `,.!?;:`.

- ✗ 嗨!你知道嘛?今天前台的小妹跟我说"喵"了哎!
- ✓ 嗨！你知道嘛？今天前台的小妹跟我说「喵」了哎！
- ✗ 核磁共振成像 (NMRI) 是什么原理都不知道? JFGI!
- ✓ 核磁共振成像（NMRI）是什么原理都不知道？JFGI！

**Fix:** convert the sentence's own punctuation to full-width. The parentheses around NMRI become full-width too, because the surrounding text is Chinese. JFGI! stays half-width: it is an English interjection, covered under Leave alone.

**Why it matters:** half-width punctuation in a Chinese sentence squeezes the pause to nothing. It reads as text typed in an English input method and never checked.

### 6. Half-width punctuation inside English phrases (Ban)

The punctuation belongs to the sentence it sits in. A phrase that is entirely English keeps half-width punctuation, even when the sentence around it is Chinese.

- ✓ 乔布斯那句话是怎么说的？「Stay hungry, stay foolish.」
- ✗ 乔布斯那句话是怎么说的？「Stay hungry，stay foolish。」
- ✓ 他用的是 GitHub，不是 GitLab。
- ✗ 他用的是 GitHub,不是 GitLab。

In the last pair, the comma belongs to the Chinese sentence, so it is full-width. In the first pair, the comma and period belong to the English quote, so they stay half-width.

### 7. No stacked punctuation (Ban)

Mainland standard usage allows it, but it breaks the line and reads as amateur.

- ✗ 她竟然对你说「喵」？？！！
- ✗ 德国队竟然战胜了巴西队！！！！！！！！
- ✓ 她竟然对你说「喵」？！
- ✓ 德国队竟然战胜了巴西队！

**Fix:** collapse a run to the one mark that carries the tone: `！`, `？`, or `？！` once.

---

## Numbers

### 8. Half-width digits (Ban)

- ✗ 这个蛋糕只卖 １０００ 元。
- ✓ 这个蛋糕只卖 1000 元。

**Exception:** a poster or a design comp with very few digits may use full-width digits to align them. See Leave alone.

---

## Names

### 9. Correct capitalization of proper nouns (Ban)

- ✓ 使用 GitHub 登录
- ✗ 使用 github 登录
- ✗ 使用 Github 登录

**Fix:** use the name the way the owner writes it. When in doubt, check the product's own site. A page that lowercases a partner's name reads as careless, and partners notice.

### 10. No nonstandard abbreviations (Ban)

- ✓ 我们需要一位熟悉 TypeScript、HTML5，至少理解一种框架（如 React、Next.js）的前端开发者。
- ✗ 我们需要一位熟悉 Ts、h5，至少理解一种框架（如 RJS、nextjs）的 FED。

**Fix:** write the name out, or use only the abbreviation the industry actually uses (API, SaaS, HTML). Internal shorthand (FED for front-end developer) stays inside the company.

---

## Project-style choices

The source guideline lists these as disputed. Either choice is correct Chinese. Pick one, record it, and hold it.

### 11. Corner quotes or curly quotes

- 「老师，『有条不紊』的『紊』是什么意思？」
- “老师，‘有条不紊’的‘紊’是什么意思？”

The guideline recommends corner quotes (`「」`, nested `『』`) for Simplified Chinese, on the grounds that they are unambiguous and render consistently. Mainland published usage mostly uses curly quotes (`“”`, nested `‘’`). Both are defensible.

**How to decide:** follow the brand's existing copy. If there is none, pick corner quotes and note the choice in the context file. Don't mix the two in one document, and don't switch halfway through a site.

### 12. Spaces around links

- 请 [提交一个 issue](#) 并分配给相关同事。
- 请[提交一个 issue](#)并分配给相关同事。

Adding a space on each side of a Chinese link makes the anchor easier to see. Leaving it out keeps the sentence tight. Choose one and apply it everywhere.

**Tip:** in rendered Markdown, the space is not part of the link, so the clickable area is the words only either way.

---

## Leave alone

These look like violations of the rules above. They are correct. Don't "fix" them.

- **Degree signs and percent signs.** `角度为 90° 的角。` `有 15% 的 CPU 性能提升。` No space between the number and `°` or `%`.
- **Product names written the official way.** `豆瓣FM` has no space because that is how the product writes its own name. A space between Chinese and Latin is the default, not a law that overrides the owner's spelling.
- **A full English sentence or quote inside Chinese text.** `「Stay hungry, stay foolish.」` keeps half-width punctuation inside the quote.
- **English brand abbreviations with no Chinese adjacent.** `JFGI!` at the end of a Chinese sentence keeps its half-width exclamation mark, because the interjection is English.
- **Full-width digits in a design comp.** Allowed when a poster or an ad has only a few digits and needs them to align. Not allowed in body copy.
- **No space inside a Latin word run.** `在 LeanCloud 上` has spaces at the Chinese boundaries. `LeanCloud` itself is never split.
- **Full-width punctuation inside Markdown link text or code.** Leave code spans, URLs, and file paths exactly as they are. The rules apply to prose, not to literals.

---

## The self-check

Run this on any copy that contains Chinese before delivering it. Each pattern below is a search you can run in an editor or a script. Every hit is a candidate; check it against Leave alone before changing it.

### Search patterns

The patterns use these character classes:

- `Han` = `\p{Han}` (Chinese characters)
- `Latin` = `[A-Za-z]`
- `Digit` = `[0-9]`

| # | What it finds | Pattern | Rule |
|---|---|---|---|
| 1 | Han directly followed by a Latin letter | `\p{Han}[A-Za-z]` | 1 |
| 2 | Latin letter directly followed by Han | `[A-Za-z]\p{Han}` | 1 |
| 3 | Han directly followed by a digit | `\p{Han}[0-9]` | 2 |
| 4 | Digit directly followed by Han | `[0-9]\p{Han}` | 2 |
| 5 | Digit directly followed by a letter (unit) | `[0-9][A-Za-z]` | 3 |
| 6 | Space before full-width punctuation | ` [，。！？；：、）」』]` | 4 |
| 7 | Space after full-width punctuation | `[，。！？；：、（「『] ` | 4 |
| 8 | Half-width comma between Han characters | `\p{Han},\p{Han}` | 5 |
| 9 | Half-width period between Han characters | `\p{Han}\.\p{Han}` | 5 |
| 10 | Half-width `!?` after Han | `\p{Han}[!?]` | 5 |
| 11 | Stacked terminal punctuation | `！{2,}｜？{2,}｜[！？？！]{3,}` | 7 |
| 12 | Full-width digits | `[０-９]` | 8 |

Patterns 1 to 5 find candidates, not errors. `豆瓣FM` and `90°` will match. Confirm each hit is prose before changing it.

### grep version

GNU grep 3.0 and later, with the PCRE flag `-P`:

```bash
# Chinese directly touching a Latin letter or digit
grep -nP '\p{Han}[A-Za-z0-9]|[A-Za-z0-9]\p{Han}' file.md

# Space next to full-width punctuation
grep -nP ' [，。！？；：、）」』]|[，。！？；：、（「『] ' file.md

# Half-width sentence punctuation between Chinese characters
grep -nP '\p{Han}[,.!?;:]\p{Han}' file.md

# Stacked punctuation
grep -nP '！{2,}|？{2,}|[！？？！]{3,}' file.md

# Full-width digits
grep -nP '[０-９]' file.md
```

The stock grep on macOS has no `-P`. Use a UTF-8 range for Han instead; `[一-龥]` covers the common characters and is enough for copy review:

```bash
# No -P needed
grep -n '[一-龥][A-Za-z0-9]\|[A-Za-z0-9][一-龥]' file.md
grep -n '[一-龥][,.!?;:][一-龥]' file.md
```

### Read-through

Patterns catch the mechanical errors. Three things need eyes:

1. **Read every line that mixes scripts.** Check that each punctuation mark belongs to the sentence it sits in: full-width for Chinese, half-width inside an English phrase.
2. **Check the quotes.** Corner or curly, one kind per document.
3. **Check proper nouns against the source.** Capitalization is the one thing a pattern can't verify.

---

## Sources

Rules adapted from [中文文案排版指北](https://github.com/sparanoid/chinese-copywriting-guidelines) by sparanoid (MIT), re-expressed for this skill. The project-style section tracks that guideline's own disputed list.
