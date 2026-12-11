# Promotech UTM Builder

A small, open-source, browser-based campaign URL builder by Promotech Greece Digital Marketing Lab. It is an initial release intended to help marketers create consistent tracking links.

## Features

- Build URLs with source, medium, campaign, content, term and campaign ID UTM parameters.
- Starter presets for Google Ads, Facebook Ads, Instagram Ads, email and TikTok Ads; all values are editable.
- Preserve unrelated query parameters and URL fragments. Replace existing supported UTM parameters; remove those left blank.
- Encode campaign values automatically, validate HTTP/HTTPS destinations and copy the result.
- No external libraries, tracking scripts, API keys or backend. The tool does not send entered values to a server.

## Getting started

Download `index.html` and open it in a web browser. Alternatively, publish the repository as a static GitHub Pages site.

1. Enter a destination URL (including `https://`).
2. Select a campaign preset or enter source and medium manually.
3. Enter a campaign name and any optional parameters.
4. Generate the link, then copy it into your campaign configuration.

Example: `https://example.com/?utm_source=google&utm_medium=cpc&utm_campaign=winter_sale`

The tool creates URLs only; analytics reporting depends on the destination site's own analytics configuration. Avoid entering personal data or secrets in tracking parameters.

## Contributing

Bug reports, accessibility improvements and suggestions are welcome through GitHub Issues and pull requests. Please describe expected behavior and provide a reproducible example without sensitive data.

## License

MIT. See the [LICENSE](LICENSE) file in the repository.
