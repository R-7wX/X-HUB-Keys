# X-HUB Key Portal

Server-verified key portal for **X-HUB** (**Anime Pixel Legend**) supporting **12h**, **24h (1 Day)**, and **48h (2 Days)** timed keys via **Work.ink**, **LootLabs**, and **Linkvertise**.

## Deploy to Vercel + Custom Domain (`getxhub.key.aytk.space`)
1. Go to https://vercel.com/new and import `R-7wX/X-HUB-Keys` → click **Deploy**.
2. In your Vercel project → **Settings → Domains** → add **`getxhub.key.aytk.space`**.
3. In your `aytk.space` DNS provider, add this **CNAME** record:
   - **Type:** `CNAME`
   - **Name / Host:** `getxhub.key`
   - **Target / Value:** `cname.vercel-dns.com`

## Configure Providers (Supabase `public.xhub_provider_config`)

### 1. Work.ink (Official Token Verification API)
1. Create 1–3 links on Work.ink with Destination URL:
   `https://getxhub.key.aytk.space/verify.html`
2. Enable in Supabase SQL Editor:
```sql
UPDATE public.xhub_provider_config
SET enabled = true,
    checkpoint_urls = '["https://work.ink/YOUR_ID/step1", "https://work.ink/YOUR_ID/step2", "https://work.ink/YOUR_ID/step3"]'::jsonb
WHERE provider = 'workink';
```

### 2. LootLabs (Server-to-Server Postback Anti-Bypass)
1. In LootLabs Dashboard, set your **Postback / Callback URL** to:
   `https://ifojcanulczmpfiubevv.supabase.co/functions/v1/xhub-lootlabs-callback?secret=<YOUR_WEBHOOK_SECRET>&cid={custom_id}`
2. Copy your **LootLabs API Token** (for Dynamic URL Encryptor) and enable:
```sql
UPDATE public.xhub_provider_config
SET enabled = true,
    api_token = 'YOUR_LOOTLABS_API_TOKEN'
WHERE provider = 'lootlabs';
```

### 3. Linkvertise (Official Anti-Bypassing API)
1. In Linkvertise Publisher Dashboard, enable **Anti-Bypassing** and copy your **Auth Token** + **Publisher User ID**.
2. Enable in Supabase SQL Editor:
```sql
UPDATE public.xhub_provider_config
SET enabled = true,
    publisher_id = 'YOUR_LINKVERTISE_USER_ID',
    api_token = 'YOUR_LINKVERTISE_ANTI_BYPASS_TOKEN'
WHERE provider = 'linkvertise';
```
