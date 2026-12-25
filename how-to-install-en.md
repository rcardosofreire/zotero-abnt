# How to install and use ABNT RCF

ABNT RCF is a free Zotero style for academic work that follows the Brazilian standards ABNT NBR 6023:2025 (references) and ABNT NBR 10520:2023 (in-text citations). References are generated in Brazilian Portuguese.

There are four steps, from downloading the file to a finished reference list. All you need is Zotero and Word on your computer.

## 1. Download the file

[Download the style](https://github.com/rcardosofreire/zotero-abnt/releases/latest/download/abnt-rcf.csl) and save the file `abnt-rcf.csl`. There is no need to open it, since double-clicking may launch another program. You install it from within Zotero.

## 2. Install it in Zotero

1. Open Zotero and go to **Edit > Settings**. On a Mac, Settings is in the **Zotero** menu.
2. Click **Cite**.
3. Under **Style Manager**, click **Add from File…** and choose the file you downloaded.
4. Click **Install** to confirm. **ABNT RCF – NBR 6023:2025 (autor-data)** now appears in the list. "Autor-data" means author-date.

To update the style, download the latest version and repeat these steps.

## 3. Use it in Word

1. Keep Zotero open, open your document in Word and click the **Zotero** tab.
2. Click **Document Preferences**, select ABNT RCF and confirm.
3. Place the cursor where the citation should go and click **Add/Edit Citation**. Search for the work, add it and confirm.

## 4. Create the reference list

Place the cursor at the end of your document and click **Add/Edit Bibliography**. The list includes the works cited in the text. If you correct an item in Zotero, click **Refresh** to update the document.

## Getting your references right

Zotero shows only what is recorded for each item, and two fields are often overlooked:

- **Books read on Kindle:** enter "Edição Kindle" (Kindle edition) in the **Format** field. Keep it in Portuguese, like the rest of the reference.
- **Artificial Intelligence resources, such as ChatGPT:** use the **Software** item type and enter the version in the **Version** field.

## Important: books with subtitles

Zotero has no separate fields for title and subtitle. As a result, both appear in bold in book references, when only the title should. To fix this, place the subtitle between `<b>` and `</b>` in the item's **Title** field:

`Homo Deus<b>: uma breve história do amanhã</b>`

The reference then reads: **Homo Deus**: uma breve história do amanhã.

It may look backwards, but in text that is already bold, this tag removes the bold. The same applies to theses and reports. Journal articles need no tags, because the bold goes on the journal title.
