This is an example shortcode that can be used to promote your special offer on the applicable products.

Just put the code in your `functions.php` and customise it as needed.

This shortcode is not included directly in the plugin, as it serves as a starting point.

It supports both fixed and percentage-based discounts, but if you need to accommodate other discount types, you'll need to modify the code accordingly.

You may want to adjust the markup and wording to fit your website's style.

If your site uses a different term for "basket", feel free to rename it.

Replace `your-theme` with your theme's namespace before use.

```php
/**
 * Shortcode for combo discount notice.
 *
 * @usage [combo_discount_notice coupon="coupon_code"]
 */
function combo_discount_notice_shortcode($atts)
{
    $atts = shortcode_atts(
        array(
            'coupon' => '',
        ),
        $atts,
        'combo_discount_notice'
    );

    $coupon_code = sanitize_text_field($atts['coupon']);
    $coupon = new WC_Coupon($coupon_code);

    // Check if the coupon is valid
    if (!$coupon->get_id() || !$coupon->is_valid()) {
        return ''; // Display nothing if the coupon is invalid
    }

    // Get required products meta
    $required_products_meta = get_post_meta($coupon->get_id(), 'runthings_wc_required_products', true);

    if (empty($required_products_meta) || !isset($required_products_meta['required_products']) || empty($required_products_meta['required_products'])) {
        return ''; // Display nothing if there are no required products
    }

    $required_products = $required_products_meta['required_products'];
    $product_list_items = [];
    foreach ($required_products as $product_id => $quantity) {
        $product = wc_get_product($product_id);
        if ($product) {
            $product_list_items[] = ['id' => (int) $product_id, 'name' => $product->get_name(), 'link' => get_permalink($product_id)];
        }
    }

    if (empty($product_list_items)) {
        return ''; // Display nothing if there are no valid products
    }

    $product_list = implode('', array_map(function ($item) {
        return sprintf('<li><a href="%s">%s</a></li>', esc_url($item['link']), esc_html($item['name']));
    }, $product_list_items));

    // Lookup table for digit to number word conversion
    $number_words = array(
        1 => __('one', 'your-theme'),
        2 => __('two', 'your-theme'),
        3 => __('three', 'your-theme'),
        4 => __('four', 'your-theme'),
        5 => __('five', 'your-theme'),
        6 => __('six', 'your-theme'),
        7 => __('seven', 'your-theme'),
        8 => __('eight', 'your-theme'),
        9 => __('nine', 'your-theme'),
        10 => __('ten', 'your-theme'),
    );

    // Number of products
    $product_count = count($required_products);
    $product_count_word = isset($number_words[$product_count]) ? $number_words[$product_count] : $product_count;

    // Discount amount
    $discount_amount = $coupon->get_amount();
    $discount_type = $coupon->get_discount_type();
    if ($discount_type === 'percent') {
        $discount_display = $discount_amount . '%';
    } else {
        $currency_symbol = get_woocommerce_currency_symbol();
        $discount_display = $currency_symbol . number_format($discount_amount, 2);
    }

    // Build the notice message
    $message = '<div class="woocommerce-message required-products"><strong>' . __('Special Offer', 'your-theme') . '</strong><br>';
    $message .= sprintf(
        /* translators: 1: number of products (word), 2: discount amount, 3: coupon code */
        __('Book these %1$s products now and save %2$s. Add these to your basket and apply code \'%3$s\' at checkout for the discount:', 'your-theme'),
        esc_html($product_count_word),
        esc_html($discount_display),
        '<strong><code>' . esc_html($coupon_code) . '</code></strong>'
    );
    $message .= sprintf('<ul>%s</ul>', $product_list);
    $message .= '</div>';

    return $message;
}

add_shortcode('combo_discount_notice', 'combo_discount_notice_shortcode');
```