# Form Plugin Integration Guide

This guide outlines how to integrate form plugins (Gravity Forms, Contact Form 7, Formidable, etc.) with **PMPro Magic Levels**.

## The Core Concept

To successfully integrate a form plugin, it must perform two actions:
1.  **Process Data:** Call the Magic Levels engine to find or create a level.
2.  **Redirect:** Send the user to the generated checkout URL.

## Critical Validation Rule: Group - Level format

PMPro 3.x requires all levels to belong to a group. To support this, **Magic Levels** requires that the `name` field follows the **Group - Level** format:

`GroupName - LevelName`

**Examples:**
*   `Membership - Gold` (Valid)
*   `Standard - Monthly` (Valid)
*   `Gold` (**Invalid** - creation will fail)

Ensure your form mapping or PHP snippet provides a name that includes the ` - ` (space-dash-space) separator.

---

## 1. Internal PHP Integration (Recommended)

This method uses direct PHP calls. It is recommended for any plugin running on the same site as PMPro (e.g., Contact Form 7, Formidable, Gravity Forms).

**Why use PHP?**
*   **Instant Redirect:** You can catch the response and redirect the user immediately.
*   **Security:** No need to manage Bearer Tokens or expose REST API Endpoints.
*   **Performance:** No network latency.

### Specific Guides:
*   [Contact Form 7 Guide](Contact-Form-7-Integration)
*   [Formidable Forms Guide](Formidable-Forms-Integration)
*   [WSForm Guide (Webhooks & PHP)](WSForm-Integration)
*   [REST API Integration (Remote)](Webhooks-and-cURL-Examples)

---

## 2. REST API Integration (Remote)

> **Important:** The REST API Endpoint is **disabled by default** for security. If you need it, enable it in **PMPro > Magic Levels > Settings**.

Use this method **only** if you are connecting from an external service (like automation tools) or if your form plugin natively supports webhook-based redirects (like **WSForm**).

*   **URL:** `https://yoursite.com/wp-json/pmpro-magic-levels/v1/process`
*   **Headers:**
    *   `Content-Type`: `application/json`
    *   `Authorization`: `Bearer YOUR_TOKEN`
*   **Critical Requirement:** Your plugin must be able to **parse the JSON response** and use the `redirect_url` key to redirect the user's browser.

### What Doesn't Work (Background Webhooks)
Standard background webhooks (like standard Gravity Webhooks or background API calls) fire in the background and ignore the response. 
*   **Result:** The level is created, but the user stays on the "Thank You" page and never pays. Use the **Internal PHP Integration** method instead for these plugins.

---

## Troubleshooting "No Redirect"

If levels are created but users aren't hitting the checkout page:

1.  **Switch to Internal PHP:** If you are using a WP plugin, switch from the REST API to a code snippet.
2.  **Check Sync:** Ensure your webhook is running "Synchronously" (waiting for a response).
3.  **Manual Link:** If you must use a background webhook, you must manually provide the checkout link to the user in the success message.

---

## Error Reference

Both the PHP function and the REST API return error codes when validation fails. Below is a reference of potential error codes:

| Code | Description |
| :--- | :--- |
| `missing_required_field` | Missing name or required information. |
| `missing_group_separator` | Name doesn't include the required " - " separator for PMPro 3.x groups. |
| `invalid_price_increment` | Price is not a multiple of the allowed increment (if configured). |
| `price_below_minimum` | Price provided is below the allowed minimum. |
| `price_above_maximum` | Price provided is above the allowed maximum. |
| `free_levels_disabled` | Free levels are not allowed (see filters). |
| `invalid_cycle_period` | Cycle period (e.g., Year, Month) is not in the allowed list. |
| `invalid_cycle_number` | Cycle number is not in the allowed list. |
| `billing_limit_exceeded` | Billing limit is too high or invalid. |
| `name_too_short` | Level name is below the minimum required length. |
| `name_too_long` | Level name exceeds the maximum allowed length. |
| `invalid_name_pattern` | Name does not match the required regex pattern. |
| `blacklisted_name` | A blacklisted word was found in the name. |
| `rate_limit_exceeded` | The sender has exceeded the request rate limit. |
| `daily_limit_exceeded` | The daily level creation threshold has been reached. |
| `invalid_token` | The provided Bearer token is invalid or expired (REST API only). |
| `missing_authorization` | The Authorization header is missing (REST API only). |
| `level_creation_failed` | Internal database error while creating the level. |
| `invalid_content_protection` | The content protection parameter is missing or not an array. |
| `invalid_category_id` | Provided Category ID is invalid. |
| `category_not_found` | The specified category does not exist. |
| `invalid_taxonomy` | The term provided is not a category or tag. |
| `invalid_page_id` | Provided Page ID is invalid. |
| `page_not_found` | The specified page does not exist. |
| `invalid_post_id` | Provided Post ID is invalid. |
| `post_not_found` | The specified post does not exist. |