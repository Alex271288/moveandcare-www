# Move and Care · strona www (paczka produkcyjna, 30.11.2026)

Zawartość: index.html (strona główna), privacy.html (polityka prywatności, do uzupełnienia danych spółki), 404.html, robots.txt, sitemap.xml, favicon.ico, folder img/ (zdjęcia w WebP i JPG, dwie szerokości, ikony, obraz OG).
Statyczna strona: bez bazy, bez CMS, działa na dowolnym hostingu plików.

## Publikacja, dwie najprostsze drogi
1. Netlify (5 minut, bez wiedzy technicznej): wejdź na https://app.netlify.com/drop, przeciągnij cały folder "prod" na stronę. Dostaniesz adres typu nazwa.netlify.app. Po założeniu bezpłatnego konta: Domain settings → Add custom domain → moveandcare.pl, a u rejestratora domeny ustaw rekordy, które Netlify pokaże (A 75.2.60.5 i CNAME www → nazwa.netlify.app). Certyfikat SSL włącza się sam.
2. GitHub Pages: po podłączeniu GitHuba w Claude (Settings → Connectors) publikuję to sama i podaję adres.

## Po publikacji
- Formularz: dziś otwiera program pocztowy z gotową wiadomością na hello@moveandcare.pl. Docelowo podpiąć Formspree/Web3Forms (jedna linia w kodzie), żeby wiadomość szła bez programu pocztowego.
- privacy.html: wpisać nazwę spółki, adres, NIP i datę w miejscach [ ].
- Google Search Console: dodać domenę i wysłać sitemap.xml.
- Sekcje "Handled" (case studies) i "In their words" (opinie) są wyłączone do czasu treści; bio założycielek ograniczone do imion i ról.
