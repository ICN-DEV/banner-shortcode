# Banner Shortcode

Welcome to the Coinvestasi Button Shortcode repository! This repository contains a custom WordPress plugin that allows you to easily embed a banner with dynamic content using a shortcode.

## Usage

### Installation

1. **Download the Plugin:**
   - Click on the "Code" button in the GitHub repository.
   - Choose "Download ZIP" to download the repository to your local machine.

2. **Upload to WordPress:**
   - Log in to your WordPress dashboard.
   - Navigate to "Plugins" > "Add New."
   - Click on "Upload Plugin" and choose the ZIP file you downloaded.
   - Activate the plugin.

### Shortcode Usage

Use the following shortcode in your WordPress posts or pages to embed the banner with dynamic content:

```html
[banner_customs banner_copy="Your Custom Banner Copy" button_url="https://coinvestasi.com" button_label="Click Me"]
```

### Shortcode Parameters

All parameters are optional — the plugin will fall back to sensible defaults if omitted.

| Parameter              | Description                                                | Default                                                                                 |
| ---------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `banner_copy`          | Headline text displayed on the banner.                     | `Default Banner Copy`                                                                   |
| `button_url`           | URL the CTA button links to.                               | `https://coinvestasi.com/`                                                              |
| `button_label`         | Text shown on the CTA button.                              | `Default Button Label`                                                                  |
| `banner_image`         | Background image URL used for the banner (desktop/tablet). | `https://wp.coinvestasi.com/wp-content/uploads/2025/07/Banner_822x192.jpg`              |
| `banner_image_mobile`  | Background image URL used for the banner on mobile (≤550px). Falls back to `banner_image` when empty. | *(uses `banner_image`)*                                                                 |
| `banner_url`           | URL of the iframe host that renders the banner.            | `https://icn-dev.github.io/banner-shortcode/banner.html`                                |
| `iframe_height`        | Iframe height in pixels (minimum 157).                     | `200`                                                                                   |
| `tracking_id`          | Optional label sent with click tracking to tell banners apart in GA4. | *(empty)*                                                                    |

### Full Example

```html
[banner_customs
  banner_copy="Mulai Investasi Bitcoin"
  button_url="https://coinvestasi.com/register"
  button_label="Daftar Sekarang"
  banner_image="https://example.com/banner.jpg"
  banner_image_mobile="https://example.com/banner-mobile.jpg"
  iframe_height="220"
  tracking_id="investasi-bitcoin-2026"]
```

### Click Tracking (GTM / GA4)

When the CTA button is clicked, `banner.html` sends a `postMessage` to the parent page (the link still opens in a new tab):

```js
{
  type: 'banner_shortcode_click',
  link_source: 'banner_shortcode',
  link_url: '<button_url>',
  link_text: '<button_label>',
  banner_copy: '<banner_copy>',
  tracking_id: '<tracking_id>'
}
```

On the parent site, add a GTM **Custom HTML** tag (trigger: All Pages) that forwards it to the dataLayer:

```html
<script>
  window.addEventListener('message', function (e) {
    if (!/^https:\/\/icn-dev\.github\.io$/.test(e.origin)) return;
    var d = e.data;
    if (!d || d.type !== 'banner_shortcode_click') return;
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
      event: 'banner_shortcode_click',
      link_source: d.link_source,
      link_url: d.link_url,
      link_text: d.link_text,
      banner_copy: d.banner_copy,
      tracking_id: d.tracking_id
    });
  });
</script>
```

Then create a Custom Event trigger `banner_shortcode_click` and a GA4 Event tag `link_click` with the parameters above (read via Data Layer Variables). Register `link_source` as a custom dimension in GA4.
