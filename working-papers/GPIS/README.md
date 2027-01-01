# GPIS Assignment Projects

This folder stores the PDF files for GPIS projects. Uploading a PDF puts it in
the folder, but you must also add a project card to `Research.html` for visitors
to see it on the website.

## Add a project PDF on GitHub

1. Open the [`working-papers/GPIS` folder](https://github.com/adugyamfinich/adugyamfinich.github.io/tree/main/working-papers/GPIS).
2. Choose **Add file**, then **Upload files**.
3. Select or drag your PDF into the upload area. Keep the filename simple if you
   can, for example `My-GPIS-Project.pdf`.
4. Choose **Commit changes** to save the PDF to the repository.

## Show the PDF on the Research page

1. Open [`Research.html`](https://github.com/adugyamfinich/adugyamfinich.github.io/blob/main/Research.html) and choose the pencil icon to edit it.
2. Find the **GPIS** heading. Below it, find an existing project card. It starts
   with `<details class="publication paper-entry"` and ends with `</details>`.
3. Copy that entire card and paste it below the existing card.
4. In your copy, update these parts:
   - The `data-search` words to include `gpis` and useful words from your title.
   - The text inside `<span class="publication-title">...</span>` to your project
     title.
   - The brief inside the paragraph under `<h3>Brief</h3>`.
   - The PDF path in the link after `<h3>Project PDF</h3>`. It should match your
     filename exactly, including capital letters. For example:
     `working-papers/GPIS/My-GPIS-Project.pdf`.
5. Choose **Commit changes** to save the page edit.

Spaces and special characters in filenames need URL encoding in the link. Use
`%20` instead of a space and `%26` instead of `&`. For example,
`CT&PostModernism.pdf` is linked as
`working-papers/GPIS/CT%26PostModernism.pdf`.

After GitHub Pages finishes updating, open the Research page, expand your new
project card, and click **View project PDF** to check it.
