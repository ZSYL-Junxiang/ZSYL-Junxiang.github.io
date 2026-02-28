# My Simple Blog (ZSYL-Junxiang.github.io)

This is a simple static blog ready to be hosted on GitHub Pages. It uses Jekyll, which is supported natively by GitHub Pages.

## How to Deploy

1.  **Commit and Push**
    Open your terminal in this folder (`E:\WorkSpace\GitPage\ZSYL-Junxiang.github.io`) and run:

    ```bash
    git add .
    git commit -m "Initial commit of blog files"
    git push -u origin main
    ```

2.  **Enable GitHub Pages**
    - Go to your repository settings on GitHub: [ZSYL-Junxiang/ZSYL-Junxiang.github.io](https://github.com/ZSYL-Junxiang/ZSYL-Junxiang.github.io/settings/pages)
    - Under "Source", select "Deploy from a branch".
    - Select `main` branch and `/ (root)` folder.
    - Click "Save".

Your blog will be live at `https://ZSYL-Junxiang.github.io/` shortly!

## Customization

- **Configuration**: Edit `_config.yml` to change the site title and description.
- **Posts**: Add new Markdown files in the `_posts` folder. The filename format must be `YYYY-MM-DD-title.md`.
- **Layout**: Edit files in `_layouts` to change the HTML structure.
- **Styles**: Edit `assets/css/style.css` to change the look and feel.
