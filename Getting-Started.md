# Getting Started with PMPro Magic Levels

## What is PMPro Magic Levels?

PMPro Magic Levels allows you to dynamically create membership levels from form submissions. Perfect for variable pricing, custom membership builders, and dynamic pricing calculators.

## Requirements

- WordPress 5.0+
- PHP 7.4+
- Paid Memberships Pro 3.0+ (active)

## Installation

1. Upload the `pmpro-magic-levels` folder to `/wp-content/plugins/`
2. Activate the plugin through the 'Plugins' menu in WordPress
3. That's it! No configuration needed to get started.

### Method 1: Internal PHP Integration (Recommended)

For forms on the same site (e.g., CF7, Formidable, WSForm), use the PHP function directly. It is faster, more secure, and allows for instant redirects.

*   **See the [PHP Integration Guide](PHP-Integration)** for complete function reference and code snippets.

### Method 2: Remote Webhook Integration

Use the webhook endpoint for external services, automation tools (n8n, Zapier), or AJAX-based frontends.

*   **See the [Webhooks & cURL Examples](Webhooks-and-cURL-Examples)** for full API documentation and payload examples.

## Understanding Groups

**Important:** All level names must include a group using the format `"GroupName - LevelName"`.

- `"Basic - Gold"` → Group: "Basic", Level: "Basic - Gold"
- `"Pro - Premium"` → Group: "Pro", Level: "Pro - Premium"

This is required for PMPro 3.x's group-based level management.

## Next Steps

- [Configuration Options](Filters-Reference) - Customize validation rules
- [WSForm Integration](WSForm-Integration) - Step-by-step WSForm setup