# Technical Overview

This page provides a deep dive into the architecture and core systems of **PMPro Magic Levels**.

---

## Architecture (Core Classes)

The plugin is built with a modular, class-based architecture to ensure reliability and easy maintenance:

1.  **`PMPRO_Magic_Levels_Validator`**
    *   **Responsibility:** Ensures all incoming data (from PHP or REST API) meets the defined rules.
    *   **Features:** Rate limiting, price increments, name pattern matching, and daily creation caps.
    *   **Hooks:** Provides most of the filters used for customization.

2.  **`PMPRO_Magic_Levels_Level_Matcher`**
    *   **Responsibility:** The intelligence layer. It determines if a membership level already exists or needs to be created.
    *   **Features:** Group-name extraction, exact-match database lookups, and level creation. 

3.  **`PMPRO_Magic_Levels_Cache`**
    *   **Responsibility:** Performance optimization.
    *   **Features:** Manages the three-tier caching strategy (Memory, Transient, and Database).

4.  **`PMPRO_Magic_Levels_Webhook_Handler`**
    *   **Responsibility:** Manages the REST API Endpoint.
    *   **Features:** Route registration, Bearer Token authentication, and secure request processing.

---

## Smart Level Matching

To prevent your `wp_pmpro_membership_levels` table from growing uncontrollably, the plugin uses **Smart Level Matching**. 

When a request comes in, the plugin calculates a "fingerprint" based on:
*   Name (e.g., "Silver - Monthly")
*   Description
*   Billing Amount
*   Cycle Period & Cycle Number
*   Initial Payment
*   Trial Settings (Amount & Limit)
*   Expiration Settings (Number & Period)
*   Billing Limit

If a level with these **exact** parameters exists, the plugin returns its ID immediately without creating a new row.

For consistency, string fields used in matching are normalized before comparison:
*   `name` uses `sanitize_text_field()`
*   `description` uses `sanitize_textarea_field()`
*   `cycle_period` uses `sanitize_text_field()`
*   `expiration_period` uses `sanitize_text_field()`

---

## Three-Tier Caching System

The plugin prioritizes performance to ensure that complex forms and high-traffic APIs don't slow down your site:

Cache fingerprints are built from the same normalized matching inputs (including `description`), which improves cache hit consistency when request text includes extra whitespace or formatting differences.

1.  **Tier 1: Memory (Request-Level)**
    *   Stored in a static PHP variable.
    *   Retrieval time: ~0.001ms.
    *   Useful if your code calls `pmpro_magic_levels_process()` multiple times in a single page load.

2.  **Tier 2: WordPress Transients (Persistent)**
    *   Stored in the database but optimized for retrieval.
    *   Retrieval time: ~1ms.
    *   Works across different users and page loads.

3.  **Tier 3: Database (Indexed)**
    *   Optimized SQL query with composite indexes.
    *   Retrieval time: ~10-50ms.
    *   Used only if Tiers 1 and 2 are empty or expired.

---

## Data Integrity & Safety

*   **Database Preparation:** All queries use `$wpdb->prepare` with strict type checking.
*   **Input Sanitization:** Every field is sanitized using WordPress standard functions (`sanitize_text_field`, `sanitize_textarea_field`, etc.).
*   **Fail-Safe Filters:** If a filter (like `pmpro_magic_levels_min_price`) is misconfigured, the plugin stops the process and returns a descriptive error code instead of creating invalid data.
