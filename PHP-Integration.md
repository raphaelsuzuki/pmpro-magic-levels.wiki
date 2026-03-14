# Internal PHP Integration

If you are a developer looking to integrate **PMPro Magic Levels** into your custom theme, plugin, or a form plugin that isn't officially documented, you can use the **Internal PHP Integration** API.

## Why Use Internal PHP?

Using the **Internal PHP Integration** function `pmpro_magic_levels_process()` is the recommended method for any integration happening on the same WordPress site as PMPro.

*   **Performance:** No network latency (unlike the REST API).
*   **Security:** Runs entirely server-side; no need to manage or expose Bearer Tokens.
*   **Simplicity:** Returns a simple array with success/fail status and the generated `redirect_url`.

---

### Function Parameters

#### Required Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `name` | string | Level name in **"Group - Level"** format (e.g., "Premium - Gold"). Required for proper PMPro 3.x organization. |
| `billing_amount` | float | The recurring amount to charge per cycle (e.g., `29.99`). |

#### Optional Pricing & Billing
| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `initial_payment` | float | `0.00` | One-time setup fee or initial payment amount. |
| `cycle_number` | int | `1` | Billing frequency (e.g., every **1** month). |
| `cycle_period` | string | `'Month'` | Billing interval: `Day`, `Week`, `Month`, or `Year`. |
| `billing_limit` | int | `0` | Number of payments before it stops (0 = unlimited). |
| `trial_amount` | float | `0.00` | The amount to charge during the trial period. |
| `trial_limit` | int | `0` | Number of cycles the trial remains active. |
| `expiration_number` | int | `0` | Duration before membership expires. |
| `expiration_period` | string | `''` | Interval for expiration: `Day`, `Week`, `Month`, `Year`. |
| `allow_signups` | int | `1` | Set to `0` to disable signups for this dynamic level. |

#### Optional Meta & Protection
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `description` | string | Level description (appears in checkout). Also used by Smart Level Matching and cache fingerprinting. |
| `confirmation` | string | Confirmation message shown after successful checkout. |
| `account_message`| string | Welcome message shown on the Membership Account page (PMPro 3.0+). |
| `protected_categories` | array | Array of category IDs to protect (e.g., `[5, 12, 18]`). |
| `protected_pages` | array | Array of page IDs to protect (e.g., `[42, 67]`). |
| `protected_posts` | array | Array of post IDs to protect (e.g., `[123, 456]`). |

---

## Basic Example

```php
$level_data = array(
    'name'           => 'Standard - Premium Plan',
    'billing_amount' => 29.99,
    'cycle_period'   => 'Month',
    'cycle_number'   => 1,
);

if ( function_exists( 'pmpro_magic_levels_process' ) ) {
    $result = pmpro_magic_levels_process( $level_data );

    if ( $result['success'] ) {
        // Redirect the user to checkout
        wp_redirect( $result['redirect_url'] );
        exit;
    } else {
        // Handle error (e.g., $result['error'])
        wp_die( $result['error'] );
    }
}
```

---

## Form Plugin Adaptations

For specific form plugins, we use hooks to intercept the submission and call the function above.

### WS Form
Use the `wsf_action_redirect_url` filter. [See WSForm Integration Guide](WSForm-Integration).

### Formidable Forms
Use the `frm_redirect_url` filter. [See Formidable Integration Guide](Formidable-Forms-Integration).

### Contact Form 7
Use the `wpcf7_before_send_mail` action and a JS redirect. [See Contact Form 7 Guide](Contact-Form-7-Integration).

---

---

## Best Practices

### 1. Price Cleaning
If your source data (e.g., from a form) contains currency symbols or locale-specific formatting (like `¥627,000`), casting it directly to a float will often result in `0`. Always clean the string first:

```php
$raw_price = "¥627,000";
$clean_price = (float) preg_replace( '/[^0-9.]/', '', $raw_price ); // Result: 627000.0
```

### 2. Mandatory "Group - Level" Format
PMPro 3.x uses "Groups" to organize levels. The Magic Levels engine **requires** the level name to follow the **Group - Level** format. If the separator ` - ` (space-dash-space) is missing, validation will fail.

### 3. Avoiding Database Locks
When integrating with form plugins (like WS Form), avoid using database helper functions (like `get_post_meta` or `wsf_submit_get_value`) inside redirect filters. These filters often run *before* the database transaction is fully committed. Instead, pull your data from the plugin's in-memory submission objects.

### 4. Matching Consistency For String Fields
Smart Level Matching compares normalized text values. The engine normalizes `name`, `description`, `cycle_period`, and `expiration_period` before matching and cache key generation. To maximize level reuse and cache hits, send these fields in a consistent format across requests.

---

## Troubleshooting

### "Invalid Group Format"
Ensure your `'name'` parameter includes the separator: `Group - Level`.

### Validation Errors
If the process fails, check the returned `$result['error']`. Common causes include:
*   Price outside of allowed `min_price` / `max_price` filters.
*   Invalid `cycle_period` (must be Day, Week, Month, or Year).
*   Daily creation limits exceeded.
