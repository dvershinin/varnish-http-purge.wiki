# Proxy Cache Purge

**Automatically purge cached content when your WordPress site is modified.**

Proxy Cache Purge sends PURGE requests to your caching layer (Varnish, Nginx, etc.) whenever content changes — whether you're editing posts, publishing new content, moderating comments, or updating themes and plugins.

---

## 🚀 Quick Start

1. **Install the plugin** from [WordPress.org](https://wordpress.org/plugins/varnish-http-purge/) or [GitHub](https://github.com/dvershinin/varnish-http-purge)
2. **Activate** — the plugin works automatically with most setups
3. **Verify it works** — go to **Proxy Cache → Check Caching** and run the **End-to-End Cache Test**

That's it! For most configurations, no additional setup is required.

---

## 📖 Documentation

### Getting Started

| Topic | Description |
|-------|-------------|
| [Troubleshooting](Troubleshooting) | Common issues and solutions, including the End-to-End Cache Test |
| [Varnish Configuration](Varnish) | Varnish-specific setup, Cache Tags, background purging, and debugging |

### Customization

| Topic | Description |
|-------|-------------|
| [Custom Filters](Custom-Filters) | PHP filters to customize purge behavior, add URLs, change schemas, and hook custom events |

### Sample VCL Configurations

Ready-to-use VCL snippets for Varnish (provided as-is, unsupported):

| VCL File | Purpose |
|----------|---------|
| [Sample VCLs Overview](Sample-VCLs) | Index of all sample configurations |
| [default.vcl](default.vcl) | Main Varnish configuration file |
| [purge.vcl](purge.vcl) | PURGE request handling |
| [cloudflare.vcl](cloudflare.vcl) | Cloudflare integration |
| [xforward.vcl](xforward.vcl) | X-Forwarded-For header handling |
| [static.vcl](static.vcl) | Static file caching rules |
| [bigfiles_pipe.vcl](bigfiles_pipe.vcl) | Large file handling (pipe mode) |

---

## ✨ Key Features

### End-to-End Cache Test *(New in 5.5.3)*
A comprehensive 7-step test that verifies both caching AND purging work correctly — no more guessing based on header detection.

### Cache Tags / Surrogate Keys *(Beta)*
Optional tag-based purging for more efficient cache invalidation on complex sites. [Learn more →](Varnish#cache-tags--surrogate-keys-beta)

### Background Purging
When `DISABLE_WP_CRON` is enabled, purge requests are queued and processed via WP-Cron instead of during page loads. [Learn more →](Varnish#background-purging-and-cron)

### WP-CLI Support
Full command-line control over purging:
```bash
wp varnish purge                    # Purge entire cache
wp varnish purge https://site.com/  # Purge specific URL
wp varnish purge --tag=p-123        # Purge by cache tag
wp varnish status                   # Check plugin status
```

---

## 🔧 Tested Configurations

This plugin has been tested with:

- ✅ Varnish 3.x, 6.x, 7.x
- ✅ Nginx FastCGI Cache
- ✅ Varnish + Nginx (as TLS terminator)
- ✅ Varnish + Hitch (as TLS terminator)
- ✅ All of the above behind Cloudflare

---

## 📚 External Resources

- [Accelerate WordPress with Varnish Cache](https://www.getpagespeed.com/server-setup/varnish/accelerate-wordpress-with-varnish-cache) — Tutorial from GetPageSpeed
- [Varnish Cache Official Documentation](https://varnish-cache.org/docs/)
- [Plugin on WordPress.org](https://wordpress.org/plugins/varnish-http-purge/)
- [GitHub Repository](https://github.com/dvershinin/varnish-http-purge)

---

## 🆘 Getting Help

1. **Run the End-to-End Cache Test** — Proxy Cache → Check Caching → Run Full Cache Test
2. **Check [Troubleshooting](Troubleshooting)** — solutions to common problems
3. **Open a [GitHub Issue](https://github.com/dvershinin/varnish-http-purge/issues)** — include test results and server details

---

## 💚 Maintained by [GetPageSpeed](https://www.getpagespeed.com/)

This plugin is actively maintained. Contributions welcome!
