SR DESIGNERS — GITHUB PAGES WEBSITE

READY-TO-UPLOAD REPOSITORY FILES

1. Open your GitHub repository (for example: sr-designers).
2. Upload the CONTENTS of this folder to the repository root.
   Do not upload this enclosing folder as an extra nested folder.
3. Keep this structure exactly:

   index.html
   .nojekyll
   README.txt
   assets/
     projects/
       project-01.webp
       ...
       project-10.webp

4. Commit the uploaded files to the main branch.
5. In the repository, open Settings > Pages.
6. Under Build and deployment choose:
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
   Click Save.
7. Wait for the Pages deployment to finish. Your URL will be:
   https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/

IMPORTANT:
- index.html must be in the repository root.
- Keep the assets folder beside index.html.
- Do not rename or move the project images; the webpage uses their current paths.
- The projects gallery is already set up to display all 10 supplied project images.
- The .nojekyll file tells GitHub Pages not to run Jekyll processing.
