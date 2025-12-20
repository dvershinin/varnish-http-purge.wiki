# Sample VCL Configurations

These VCL snippets are provided **as-is** with no support. Use and modify them at your own discretion.

---

## Main Configuration

The main VCL file typically lives in `/etc/varnish/`:

| File | Description |
|------|-------------|
| [default.vcl](default.vcl) | Main Varnish configuration for WordPress |

---

## Library Files

The `default.vcl` includes these library files from `/etc/varnish/lib/`:

| File | Purpose |
|------|---------|
| [purge.vcl](purge.vcl) | Handles PURGE and BAN requests |
| [cloudflare.vcl](cloudflare.vcl) | Cloudflare IP handling and real IP detection |
| [xforward.vcl](xforward.vcl) | X-Forwarded-For header handling |
| [static.vcl](static.vcl) | Static file caching rules |
| [bigfiles_pipe.vcl](bigfiles_pipe.vcl) | Large file streaming (pipe mode) |

---

## Usage Notes

1. **Edit placeholders** — Replace `MACHINE.IP.ADDRESS` and `PORT` with your actual backend server details
2. **ACL configuration** — Update the `purge` ACL with your WordPress server's IP address
3. **Test thoroughly** — Always test VCL changes in a staging environment first

For more details on Varnish configuration with WordPress, see the [Varnish Configuration](Varnish) page.
