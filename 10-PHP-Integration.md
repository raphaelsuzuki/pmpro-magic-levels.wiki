# 10 - PHP Integration

If you are a developer looking to integrate **PMPro Magic Levels** into your custom theme, plugin, or a form plugin that isn't officially documented, you can use the internal PHP API.

## Why Use PHP?

Using the internal PHP function `pmpro_magic_levels_process` is the recommended method for any integration happening on the same WordPress site as PMPro.

*   **Performance:** No network latency (unlike webhooks).
*   **Security:** Runs entirely server-side; no need to manage or expose API Bearer tokens.
*   **Simplicity:** Returns a simple array with success/fail status and the generated `redirect_url`.

---

## The Core Function

The primary function to use is `pmpro_magic_levels_process()`.

### Function Signature

```php
/**
 * @param array $level_data {
 *     @type string $name              Required. Group - Level Name (e.g., "Gold - Monthly")
 *     @type float  $billing_amount    Required. Recurring billing amount.
 *     @type string $cycle_period      Optional. Day, Week, Month, Year. Default 'Month'.
 *     @type int    $cycle_number      Optional. Billing frequency. Default 1.
 *     @type float  $initial_payment   Optional. One-time setup fee.
 *     @type array  $protected_pages   Optional. Array of page IDs to protect.
 *     @type array  $protected_categories Optional. Array of category IDs to protect.
 * }
 * @return array {
 *     @type bool   $success      True if level was found/created.
 *     @type int    $level_id     The ID of the membership level.
 *     @type string $redirect_url The dynamic checkout URL.
 *     @type string $error        Error message if success is false.
 *     @type string $code         Machine-readable error code.
 * }
 */
function pmpro_magic_levels_process( $level_data );
```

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
Use the `wsf_action_redirect_url` filter. [See WSForm Integration Guide](11-WSForm-Integration).

### Formidable Forms
Use the `frm_redirect_url` filter. [See Formidable Integration Guide](12-Formidable-Forms-Integration).

### Contact Form 7
Use the `wpcf7_before_send_mail` action and a JS redirect. [See Contact Form 7 Guide](13-Contact-Form-7-Integration).

---

---

## Best Practices

### 1. Price Cleaning
If your source data (e.g., from a form) contains currency symbols or locale-specific formatting (like `¥627,000`), casting it directly to a float will often result in `0`. Always clean the string first:

```php
$raw_price = "¥627,000";
$clean_price = (float) preg_replace( '/[^0-9.]/', '', $raw_price ); // Result: 627000.0
```

### 2. Mandatory Group Format
PMPro 3.x uses "Groups" to organize levels. The Magic Levels engine **requires** the level name to follow the `Group - Level` format. If the separator ` - ` (space-dash-space) is missing, validation will fail.

### 3. Avoiding Database Locks
When integrating with form plugins (like WS Form), avoid using database helper functions (like `get_post_meta` or `wsf_submit_get_value`) inside redirect filters. These filters often run *before* the database transaction is fully committed. Instead, pull your data from the plugin's in-memory submission objects.

---

## Troubleshooting

### "Invalid Group Format"
Ensure your `'name'` parameter includes the separator: `Group - Level`.

### Validation Errors
If the process fails, check the returned `$result['error']`. Common causes include:
*   Price outside of allowed `min_price` / `max_price` filters.
*   Invalid `cycle_period` (must be Day, Week, Month, or Year).
*   Daily creation limits exceeded.
