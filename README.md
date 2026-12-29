# Zynix AI Email Signature Studio

A static page that creates a formatted Zynix AI email signature. Fill in your details, copy, and paste into Gmail.

## Use it in Gmail

1. Fill in the form and choose **Copy formatted signature**.
2. In Gmail, open Settings > General > Signature and create a new signature.
3. Paste, set it as the default for new emails and replies, and save changes.

Form details are processed in your browser. They are not sent to a server or stored.

## Link tracking

Website and logo links carry `utm_source=email_signature`, `utm_medium=email`, `utm_campaign=zynix_email_signature` and `utm_content=<department>`. A Calendly meeting link gets the same tags. Other meeting links are left as entered.

## Hosting

No build step. `index.html` and the PNG files sit side by side. On GitHub Pages the image links in copied signatures resolve automatically. On any other public HTTPS host, set `PUBLIC_ASSET_BASE` in `index.html` to the folder that holds the images.

If the hosting address changes, signatures already pasted into Gmail keep pointing to the old image links and need to be copied again.
