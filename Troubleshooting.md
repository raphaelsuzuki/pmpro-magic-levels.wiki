# Troubleshooting & FAQ

Common issues encountered when integrating **PMPro Magic Levels** and how to solve them.

---

## Common Issues

### 1. "PMPro Magic Levels requires Paid Memberships Pro"
*   **Cause:** The core Paid Memberships Pro plugin is missing or deactivated.
*   **Solution:** Install and activate Paid Memberships Pro version 3.0 or higher.

### 2. Validation Error: "Name must include a group" 
*   **Cause:** Your level name does not follow the `Group - Level` format.
*   **Solution:** Ensure the `name` parameter includes the ` - ` (space, hyphen, space) separator. 
    *   *Bad:* `GoldPlan`
    *   *Good:* `Membership - Gold Plan`

### 3. Levels are always being created (Duplicates)
*   **Cause:** There is a mismatch in one or more matching parameters (numeric or text), such as pricing differences (`0` vs `0.00`) or changed text fields like `description`.
*   **Solution:** 
    *   Ensure all matching parameters are identical: `name`, `description`, billing values, cycle values, and expiration values.
    *   Keep text parameters stable across requests (for example, avoid changing punctuation or line breaks in `description` unless you want a new level).
    *   Check your [Smart Level Matching](Technical-Overview#smart-level-matching) logic.
    *   Clear your transients if you have recently changed pricing filters.

### 4. REST API returns 401 Unauthorized
*   **Cause:** Missing or incorrect Bearer Token.
*   **Solution:** 
    *   Include the header `Authorization: Bearer YOUR_TOKEN`.
    *   Verify the token in **PMPro > Magic Levels**.
    *   Ensure the [REST API Endpoint](Security-Best-Practices#access-control-and-webhook-status) is enabled in settings.

### 5. Prices are not validating (Min/Max errors)
*   **Cause:** Your filters are too strict or misconfigured.
*   **Solution:** Temporarily disable price restrictions in your theme's `functions.php` to test:
    ```php
    add_filter( 'pmpro_magic_levels_min_price', fn() => 0.00 );
    add_filter( 'pmpro_magic_levels_price_increment', fn() => 0.01 );
    ```

---

## Frequently Asked Questions

### Does this replace PMPro's standard levels?
No. Standard levels still work exactly as they always have. Magic Levels is an **add-on engine** used to create dynamic variations of levels that you don't want to create manually.

### Is there a limit to how many levels can be created?
By default, the plugin allows **1,000 levels per day** to protect your database. You can change this using the `pmpro_magic_levels_max_levels_per_day` filter.

### Will this slow down my site?
No. The plugin uses a [three-tier caching system](Technical-Overview#three-tier-caching-system). Finding an existing level is as fast as a standard PMPro lookup.

### Does it work with PMPro 3.0 Groups?
**Yes.** In fact, Magic Levels *requires* groups for organization. It automatically extracts the group name from the level name and assigns it, creating the group if it doesn't exist.

---

## Still Need Help?
For technical support or feature requests, please [open a GitHub Issue](https://github.com/raphaelsuzuki/pmpro-magic-levels/issues). 
