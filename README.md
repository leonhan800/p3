# Project-only engineering portfolio

Create a new public GitHub repository (e.g. engineering-projects). Extract the ZIP and upload its contents directly to the repository root, including .pages.yml. Settings > Pages > Deploy from a branch > main > / (root) > Save. GitHub Pages automatically supplies its project base URL; do not add an old baseurl. Website: https://YOUR-USERNAME.github.io/engineering-projects/ (adjust repository name).

In app.pagescms.org connect the new repository and main branch. Projects and Website settings should appear. If .pages.yml was omitted by your uploader, create it manually in the root using the included file's contents. Add photos through Media and choose cover images. Categories and search are automatic. The sample projects are editable placeholders, not completed case studies. Add real photos and verified results.

For images inside rich text, use the deployed path /engineering-projects/assets/images/file.jpg (replace repository name). Cover images use Jekyll relative_url automatically. For PDFs or GLB models, upload to assets/images or another assets folder using GitHub, then enter /assets/images/file.pdf or /assets/images/file.glb in the relevant field. Upload your resume and set its path in Website settings; resume and contact links appear when configured. Do not add .nojekyll.
