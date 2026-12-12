OISHI.FIT — GitHub Pages website

Files:
- index.html
- style.css
- images/profile.webp
- images/photo1.webp
- images/photo2.webp
- images/photo3.webp

To publish:
1. Upload the complete contents of this folder into the ROOT of your GitHub repository.
2. In GitHub, open Settings > Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Choose branch main and folder /(root), then Save.
5. Open the published Pages URL after deployment finishes.

To add your cooking photo later:
- Put the photo in the images folder and name it meal1.webp.
- Replace the meal-placeholder div in index.html with:
  <img src="images/meal1.webp" alt="A meal I cooked" class="meal-photo">
- Add this CSS rule:
  .meal-photo { width:100%; height:330px; object-fit:cover; }

Your four supplied photos are already included and wired into the website.
