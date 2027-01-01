# GPIS Assignment Projects

This folder stores the PDF files for GPIS projects. Uploading a PDF puts it in
the folder. The Research page automatically finds PDFs here and creates an
expandable project card using each filename as its title and a link to the PDF.
You do not need to edit `Research.html` for a new PDF to appear.

## Upload a project PDF

1. Open the [`working-papers/GPIS` folder](https://github.com/adugyamfinich/adugyamfinich.github.io/tree/main/working-papers/GPIS).
2. Choose **Add file**, then **Upload files**.
3. Select or drag your PDF into the upload area. Keep the filename simple if you
   can, for example `My-GPIS-Project.pdf`.
4. Choose **Commit changes** to save the PDF to the repository.
5. Once GitHub Pages finishes updating, refresh the Research page. Expand the
   new card and choose **View project PDF**.

To remove a project from the website, delete its PDF from this folder and
commit that change. Its card will disappear from the Research page after the
update.

The card title comes from the filename without `.pdf`. For example,
`My-GPIS-Project.pdf` appears as **My-GPIS-Project**. The card includes a short
standard message and a link to open the PDF.

If you want a custom title or project-specific brief instead of the automatic
filename and standard message, a manually written card can be added to
[`Research.html`](https://github.com/adugyamfinich/adugyamfinich.github.io/blob/main/Research.html).
Include a `data-file` value that exactly matches the PDF filename so the page
does not show both the custom card and the automatic one.
