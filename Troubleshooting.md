# Troubleshooting

While for the most part, the plugin "just works", there are cases where a more complicated setup can cause issues. This guide covers common problems and their solutions.

## Table of Contents

- [Cache Detection Issues](#cache-detection-issues)
- [Purge Not Working](#purge-not-working)
- [Cache-Control and Age Header Issues](#cache-control-and-age-header-issues)
- [Apache + Varnish Setups](#apache--varnish-setups)
- [Softpurge and Conditional Requests](#softpurge-and-conditional-requests-304-not-modified)
- [Domain Mapping](#domain-mapping)
- [Common Error Messages](#common-error-messages)
- [Debugging Tips](#debugging-tips)

---

## Cache Detection Issues

### "No known cache service has been detected"

This message appears when the plugin's "Check Caching" feature cannot detect a cache service. **This does not mean caching isn't working** — some configurations don't expose the headers we look for.

**Headers we check for:**
- `X-Varnish` — Standard Varnish header containing transaction IDs
- `X-Cache` — Common header showing HIT/MISS status
- `X-Cache-Status` — Used by some Nginx setups
- `Via` — Should contain "varnish" if Varnish is in the chain

**Solutions:**

1. **Verify caching is actually working** by checking response headers directly:
   ```bash
   curl -I https://yoursite.com/
   ```
   Look for any of the headers above.

2. **Ask your hosting provider** what headers their cache returns. Some use custom headers like `X-Cache-Engine` or `X-Served-By`.

3. **Don't worry about detection** — Purging will still work as long as your Cache IP is configured correctly. Use the **End-to-End Cache Test** to verify.

4. **If using Cloudflare**, you'll see `CF-Cache-Status` instead. This is detected separately.

---

## Purge Not Working

### Using the End-to-End Cache Test

Go to **Proxy Cache → Check Caching** and click **"Run Full Cache Test"**. This comprehensive test verifies both caching AND purging work correctly by:

1. **Connectivity Test** — Verifies connection to your cache server
2. **Create Test Post** — Creates a temporary post with unique content
3. **Prime Cache** — Requests the post to populate the cache
4. **Verify Caching** — Modifies the post directly in the database (bypassing plugin hooks), then requests again. If caching works, the OLD content should still be served.
5. **Trigger Purge** — Sends a PURGE request for the test post
6. **Verify Purge** — Requests again to confirm the NEW content is now served
7. **Cleanup** — Deletes the test post

**Possible outcomes:**

| Result | Meaning |
|--------|---------|
| ✅ All Tests Passed | Caching and purging both work correctly |
| ⚠️ Caching Not Active | Cache server is reachable, but content isn't being cached. Check your cache configuration. |
| ❌ Purge Not Working | Caching works, but purges don't invalidate content. Check your VCL configuration. |
| ❌ Connection Failed | Cannot reach cache server. Check your Cache IP setting. |

### Finding the Correct Cache IP

The Cache IP should be the address where your caching service (Varnish, Nginx) is listening.

**Common configurations:**

| Setup | Cache IP to Use |
|-------|-----------------|
| Varnish on same server | `127.0.0.1` or `localhost` |
| Varnish on separate server | The Varnish server's IP |
| Nginx FastCGI cache | `localhost` |
| Managed hosting (DreamPress, WP Engine) | Ask your host |
| Behind Cloudflare | Usually leave empty, or use origin server IP |

### Varnish ACL Configuration

Your Varnish VCL needs to allow PURGE requests. Add this to your VCL:

```vcl
acl purge {
    "localhost";
    "127.0.0.1";
    # Add your WordPress server IP if different
    # "10.0.0.5";
}

sub vcl_recv {
    if (req.method == "PURGE") {
        if (!client.ip ~ purge) {
            return (synth(405, "Not allowed."));
        }
        return (purge);
    }
}
```

---

## Cache-Control and Age Header Issues

### "Age header is returning 0"

The `Age` header indicates how long content has been cached. If it's always 0:

**Possible causes:**

1. **First request after cache clear** — This is normal. Check again after a few seconds.
2. **Cache bypassing** — Something is preventing caching (cookies, Cache-Control headers).
3. **Short TTL** — Cache expires before the next request.

**How to verify:**
```bash
# Make two requests with a delay
curl -I https://yoursite.com/
sleep 3
curl -I https://yoursite.com/
```
The second request should show `Age: 3` or higher.

### "Cache-Control: max-age=0" or "no-cache"

These headers prevent caching. Common sources:

1. **WordPress sending headers** — A plugin or theme is calling `session_start()` or setting no-cache headers.

2. **Server configuration** — Apache/Nginx config overriding cache headers.

3. **PHP session** — Any session usage typically sends no-cache headers.

**Finding the culprit:**

1. Enable WordPress troubleshooting mode (deactivate all plugins, use default theme)
2. Check if the issue persists
3. Re-enable plugins one by one to find the offender

**Apache fix** — Add to `.htaccess` or Apache config:
```apache
<IfModule mod_headers.c>
    # Remove no-cache for static pages
    <FilesMatch "\.(html|htm)$">
        Header unset Pragma
        Header set Cache-Control "public, max-age=3600"
    </FilesMatch>
</IfModule>
```

**Nginx fix** — Add to your server block:
```nginx
location ~ \.html$ {
    add_header Cache-Control "public, max-age=3600";
}
```

---

## Apache + Varnish Setups

Many shared hosting providers run Apache behind Varnish. Common configuration:

```
Client → Varnish (:80) → Apache (:8080)
```

### Configuration Tips

1. **Cache IP**: Usually `127.0.0.1` or `localhost`

2. **Verify the chain**:
   ```bash
   curl -I https://yoursite.com/ | grep -i "via\|x-varnish\|server"
   ```

3. **Check Varnish is receiving purges**:
   ```bash
   # On the server (requires root/sudo)
   varnishlog -q "ReqMethod eq 'PURGE'"
   ```

4. **Common issue**: Apache's `mod_expires` or `mod_headers` overriding Varnish cache settings. Check your `.htaccess` for conflicting directives.

---

## Softpurge and Conditional Requests (304 Not Modified)

If you're using **softpurge** (vmod-softpurge), be aware of how Varnish handles conditional requests:

### How Softpurge Works

1. PURGE request sets the object's TTL to 0 (marks it stale)
2. First request after purge triggers a **background fetch** while serving stale content
3. Subsequent requests get fresh content (after background fetch completes)

### The 304 Not Modified Problem

Varnish's background fetch uses **conditional headers** (`If-Modified-Since`, `If-None-Match`). If WordPress returns `304 Not Modified`, Varnish keeps the old cached content!

This happens when:
- You update content directly in the database without updating `post_modified`
- WordPress generates the same ETag because the `Last-Modified` timestamp hasn't changed

### Solution

When updating posts programmatically, always update the modification timestamp:

```php
global $wpdb;
$wpdb->update(
    $wpdb->posts,
    array(
        'post_content'      => $new_content,
        'post_modified'     => current_time( 'mysql' ),
        'post_modified_gmt' => current_time( 'mysql', true ),
    ),
    array( 'ID' => $post_id )
);
clean_post_cache( $post_id );
```

### Verifying Softpurge Works

```bash
# Watch for background fetches
varnishlog -g request -q "ReqURL ~ '/your-page/'" | grep -E "(bgfetch|BerespStatus|grace)"
```

Look for:
- `bgfetch` in the log (background fetch triggered)
- `BerespStatus 200` (fresh content fetched, not 304)
- `grace: normal` header (served from grace while fetching)

---

## Domain Mapping

If your backend (where you edit posts) uses one domain, but visitors see another, add this filter:

```php
function my_vhp_home_url( $url ) {
    if ( 'https://admin.example.com' === $url ) {
        $url = 'https://www.example.com';
    }
    return $url;
}
add_filter( 'vhp_home_url', 'my_vhp_home_url' );
```

---

## Common Error Messages

### "This URL does not resolve properly"

The Check Caching feature couldn't fetch the URL. Causes:
- URL doesn't exist (404)
- Redirect loop
- Server not responding

### "Your site is not responding"

The plugin couldn't connect to your site to check caching. This might be:
- Firewall blocking the request
- DNS issues from the server's perspective
- Server overloaded

### Development Mode Notice

If you see "Caching is disabled while Development Mode is active", the plugin is intentionally preventing caching. Disable it in Settings when done testing.

---

## Debugging Tips

### 1. Check Response Headers

Use your browser's developer tools (Network tab) or curl:
```bash
curl -I -X GET https://yoursite.com/
```

### 2. Test Purge Requests Manually

```bash
curl -X PURGE -I https://yoursite.com/
# Or if using a cache IP:
curl -X PURGE -H "Host: yoursite.com" http://127.0.0.1/
```

### 3. Check Varnish Stats (if you have server access)

```bash
# See cache hit rate
varnishstat -1 | grep -E "MAIN.cache_hit|MAIN.cache_miss"

# Watch purge requests
varnishlog -q "ReqMethod eq 'PURGE'"
```

### 4. WordPress Debug Log

Add to `wp-config.php`:
```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
```

Then check `wp-content/debug.log` for any plugin errors.

### 5. Use WP-CLI

```bash
# Purge a specific URL
wp varnish purge https://yoursite.com/my-page/

# Purge everything
wp varnish purge --all

# Check status
wp varnish status
```

---

## Getting Help

If you've tried the above and still have issues:

1. **Run the End-to-End Cache Test** — Include a screenshot of the results
2. **Provide your setup details**:
   - Hosting provider
   - Cache type (Varnish version, Nginx, etc.)
   - Any CDN in use (Cloudflare, etc.)
   - Relevant server configuration
3. **Include response headers** — Run `curl -I https://yoursite.com/` and include the output

Open an issue on [GitHub](https://github.com/dvershinin/varnish-http-purge/issues) with this information.
