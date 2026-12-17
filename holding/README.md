# Holding page

This folder is the temporary holding page that GitHub Pages published before portfolio v2 launched.
The live site is now published from ./site (the built portfolio-v2). This folder is kept so the
holding page can be restored in one step.

Switch back to the holding page:

1. In .github/workflows/deploy.yml, change the uploaded path from ./site back to ./holding:

       - name: Upload artifact
         uses: actions/upload-pages-artifact@v3
         with:
           path: ./holding

2. Commit and push to main. The workflow republishes alfieamayo.com from this folder in a minute or two.

Or in one go, from the repo root:

    sed -i 's#path: ./site#path: ./holding#' .github/workflows/deploy.yml
    git commit -am "Switch back to the holding page"
    git push origin main

The Hugo source (content, layouts, themes, static) is untouched. Its original workflow is saved at
.github/disabled/deploy-hugo.original.yml; to restore that site, copy it over the live workflow
(cp .github/disabled/deploy-hugo.original.yml .github/workflows/deploy.yml), then commit and push.
