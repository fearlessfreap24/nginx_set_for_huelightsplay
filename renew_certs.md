# Let's Encrypt SSL Renewal Guide (`home.dxxxxxxxxx9.net`)

Let's Encrypt certificates expire every **90 days**. Because this setup uses manual DNS-01 validation on Squarespace, repeat these steps when you receive an expiration notice.

## 1. Request the Renewed Certificate
Navigate to your project directory (where `docker-compose.yml` is located) and run:

```bash
docker run --rm -it \
  -v "\$(pwd)/certbot/conf:/etc/letsencrypt" \
  certbot/certbot certonly --manual --preferred-challenges dns \
  -d home.dxxxxxxxxx9.net
```

Certbot will pause and display a unique validation token string. Leave this terminal window open.

## 2. Update Squarespace DNS
1. Open your **Squarespace Domains** dashboard, select **`dxxxxxxxxx9.net`**, and go to **DNS** > **DNS Settings**.
2. Add or edit a custom **TXT** record with the following details:
   * **Type:** `TXT`
   * **Host / Name:** `_acme-challenge.home` *(Do not include `.dxxxxxxxxx9.net`; Squarespace appends it automatically)*
   * **Data:** `<Paste the new token string from Certbot>`
3. Click **Save**.

## 3. Verify DNS Propagation
Wait 2–5 minutes, then open a **second terminal** and check if the record is live:

```bash
dig @8.8.8.8 TXT _acme-challenge.home.dxxxxxxxxx9.net +short
```

Once `dig` returns the exact token string you entered in Squarespace, switch back to your first terminal and press **Enter** to finish issuing the certificate.

*(Optional: Once Certbot confirms the certificate was saved, you can delete the `_acme-challenge.home` TXT record from Squarespace.)*

## 4. Reload NGINX
Reload NGINX so it loads the updated certificate files without restarting your containers:

```bash
docker compose exec nginx nginx -s reload
```
