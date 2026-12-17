# WP Speed Checklist

A practical checklist to safely speed up WordPress websites.

## Includes
- Core performance checks
- Cache-safe exclusions
- Basic wp-admin troubleshooting

## How to use

- [ ] **Record a baseline.** Pick representative URLs (homepage, an article, and a product page if applicable). Run several mobile Lighthouse tests under the same conditions and keep the median. Use [Core Web Vitals field data](https://web.dev/articles/vitals) when available; a lab run alone does not establish real-user performance.
- [ ] **Try one change at a time on staging.** Save the current configuration and note how to restore it. If wp-admin feels slow, check Site Health and reproduce the problem on staging before changing plugins or cache settings on the live site.
- [ ] **Verify cache exclusions.** Check the page cache and any CDN rules. Keep wp-admin and personalized sessions out of shared page caches. For WooCommerce, follow the [official cache guidance](https://developer.woocommerce.com/docs/best-practices/performance/configuring-caching-plugins/) for Cart, Checkout and My Account. Confirm a guest cart and login still work in separate browser sessions; test a checkout with a sandbox payment method on staging if available.
- [ ] **Retest and record the outcome.** Compare the same URLs and test settings with the baseline. Revert the change if a key user flow breaks, even if a performance score improves.
