# ZIFEX website (static, multi-page)

Open index.html to preview locally. Folder map:

  index.html, about.html, contact.html, 404.html
  services/   index.html + one page per service (networking-firewall.html, cloud-security.html, ...)
  courses/    index.html  
  products/   index.html  
  blog/       index.html  
  assets/     css/style.css, js/site.js, img/favicon.svg
  CNAME (zifex.online), robots.txt, sitemap.xml, .nojekyll

Contact details live in each page's header/footer and contact.html (email, phone, WhatsApp, LinkedIn).
To change them everywhere, ask Claude to rebuild, or search and replace across the folder.

## Admin panel (https://zifex.online/admin/)
Add, edit, hide, reorder and delete services, courses, products and blog posts.
Everything is stored in data/content.json; pictures go to assets/uploads/.

Create the token: GitHub > Settings > Developer settings > Personal access tokens > Fine-grained tokens >
Generate new token. Repository access: Only select repositories > this site's repository.
Permissions > Repository > Contents: Read and write. Set an expiry date. Never share it or put it in a file.

Turn on two-factor authentication on GitHub. Delete the token at once if it leaks.
The admin panel works on the live site (or a local web server), not by double-clicking the file.

## Free hosting on GitHub Pages with zifex.online
1. Create a public GitHub repository and upload everything inside this folder (index.html must be at the top level).
2. Repository Settings > Pages > Deploy from a branch > main / root.
3. In the same page set Custom domain = zifex.online, Save, then tick Enforce HTTPS when available.
4. At your domain provider add DNS records: four A records for @ pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME for www pointing to YOUR-GITHUB-USERNAME.github.io.
5. Wait up to 24 hours for DNS. Google verification meta tag is already on every page; add the sitemap in Search Console.
