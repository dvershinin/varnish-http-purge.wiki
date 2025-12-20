# Custom Filters

Proxy Cache Purge provides several filters that allow you to customize its behavior.

## Available Filters

| Filter | Description |
|--------|-------------|
| `vhp_home_url` | Change the home URL (default is `home_url()`) |
| `vhp_purge_urls` | Add additional URLs to what will be purged |
| `varnish_http_purge_headers` | Change the HTTP headers sent with PURGE requests |
| `varnish_http_purge_schema` | Change the schema (default is `http://`) |
| `varnish_http_purge_url` | Filter the URL (e.g., change `dev.example.com` to `example.com`) |
| `varnish_http_purge_events` | Add a specific event to trigger a page purge |
| `varnish_http_purge_events_full` | Add a specific event to trigger a full site purge |

---

## Add URLs to be Purged

Let's say you have a custom page at `example.com/newest` that lists your newest content, but it's not set as your blog page in WordPress. When you update a post, this page won't be flushed automatically.

To fix that, use the `vhp_purge_urls` filter:

```php
function my_varnish_urls( $urls, $post_id ) {
    $urls[] = 'https://example.com/newest/';
    return $urls;
}
add_filter( 'vhp_purge_urls', 'my_varnish_urls', 10, 2 );
```

For multiple URLs:

```php
function my_varnish_urls( $urls, $post_id ) {
    $my_urls = array(
        'https://example.com/newest/',
        'https://example.com/oldest/',
        'https://example.com/custom-page/',
    );

    return array_merge( $urls, $my_urls );
}
add_filter( 'vhp_purge_urls', 'my_varnish_urls', 10, 2 );
```

Since you're passing in the Post ID, you can conditionally add URLs based on post type:

```php
function my_varnish_urls( $urls, $post_id ) {
    if ( 'product' === get_post_type( $post_id ) ) {
        $urls[] = 'https://example.com/shop/';
    }
    return $urls;
}
add_filter( 'vhp_purge_urls', 'my_varnish_urls', 10, 2 );
```

---

## Force Schema to HTTPS

If you need to force HTTPS for purge requests:

```php
function my_varnish_schema() {
    return 'https://';
}
add_filter( 'varnish_http_purge_schema', 'my_varnish_schema' );
```

---

## Add Event to Trigger a Purge

In rare cases, other plugins may update posts without triggering standard WordPress hooks. You can add custom events to trigger purges:

```php
function my_varnish_purge_events( $actions ) {
    $my_actions = array(
        'updated_postmeta',      // When post meta is updated
        'some_plugin_event',     // Custom plugin event
    );
    return array_merge( $actions, $my_actions );
}
add_filter( 'varnish_http_purge_events', 'my_varnish_purge_events' );
```

**Important:** If you're using `varnish_http_purge_events`, your event _must_ return a post ID.

If you don't have a post ID, add the event to **both** filters — but use this sparingly:

```php
function my_varnish_purge_events( $actions ) {
    $my_actions = array(
        'profile_update',
    );
    return array_merge( $actions, $my_actions );
}
add_filter( 'varnish_http_purge_events', 'my_varnish_purge_events' );

function my_varnish_purge_events_full( $actions ) {
    $my_actions = array(
        'profile_update',
    );
    return array_merge( $actions, $my_actions );
}
add_filter( 'varnish_http_purge_events_full', 'my_varnish_purge_events_full' );
```

---

## Add Event to Trigger a Full Site Purge

⚠️ **Use this sparingly!** Adding an event like `init` would flush your entire cache on every page load.

```php
function my_varnish_purge_events_full( $actions ) {
    $my_actions = array(
        'upgrader_process_complete',  // After plugin/theme updates
    );
    return array_merge( $actions, $my_actions );
}
add_filter( 'varnish_http_purge_events_full', 'my_varnish_purge_events_full' );
```

To properly trigger a full purge from a custom event, you need **both** filters registered.

---

## Change Home URL

If your backend uses a different domain than your public site:

```php
function my_vhp_home_url( $url ) {
    if ( 'https://admin.example.com' === $url ) {
        return 'https://www.example.com';
    }
    return $url;
}
add_filter( 'vhp_home_url', 'my_vhp_home_url' );
```

---

## Modify Purge Headers

To add custom headers to PURGE requests (e.g., for authentication):

```php
function my_purge_headers( $headers ) {
    $headers['X-Custom-Auth'] = 'my-secret-key';
    return $headers;
}
add_filter( 'varnish_http_purge_headers', 'my_purge_headers' );
```
