> [!WARNING]  
>
> The content in this documentation, including hook names and usage examples, was generated using AI assistance. While we strive for accuracy, there is a possibility that some information may not be entirely correct. **We strongly recommend that developers double-check the hook names and implementation details directly from the source code of the PeproDev Ultimate Invoice plugin.**

> #### How to Verify Hook Names and Details
>
> 1. **Clone the Repository:**
>    - Use `git clone https://github.com/peprodev/ultimate-invoice.git` to clone the repository to your local environment.
>
> 2. **Search for Hooks in the Source Code:**
>    - Open the repository in your preferred code editor (e.g., VSCode, Sublime Text).
>    - Use the search feature (`Ctrl + Shift + F` in VSCode) and search for `do_action` to find action hooks or `apply_filters` to find filter hooks.
>    - Review the function and its arguments to ensure correctness.
>
> 3. **Make Necessary Adjustments:**
>    - If you find any discrepancies, feel free to update your implementation accordingly.
>
> If you encounter any issues or have questions, please [open an issue](https://github.com/peprodev/ultimate-invoice/issues) on the repository.

## Table of Contents

- [General Settings](#general-settings)
  - [puiw_printslips_before_create_html](#puiw_printslips_before_create_html)
  - [puiw_printslips_after_create_html](#puiw_printslips_after_create_html)
  - [puiw_printslips_before_return_html](#puiw_printslips_before_return_html)
  - [puiw_printslips_after_return_html](#puiw_printslips_after_return_html)
  - [puiw_printinventory_before_create_html](#puiw_printinventory_before_create_html)
  - [puiw_printinventory_after_create_html](#puiw_printinventory_after_create_html)
  - [puiw_printinventory_before_return_html](#puiw_printinventory_before_return_html)
  - [puiw_printinventory_after_return_html](#puiw_printinventory_after_return_html)

- [Invoice Related](#invoice-related)
  - [puiw_printinvoice_before_create_html](#puiw_printinvoice_before_create_html)
  - [puiw_printinvoice_after_create_html](#puiw_printinvoice_after_create_html)
  - [puiw_printinvoice_before_return_html](#puiw_printinvoice_before_return_html)
  - [puiw_printinvoice_after_return_html](#puiw_printinvoice_after_return_html)

- [Order Related](#order-related)
  - [woocommerce_before_order_itemmeta](#woocommerce_before_order_itemmeta)
  - [woocommerce_after_order_itemmeta](#woocommerce_after_order_itemmeta)

## Action Hooks

### General Settings

#### `puiw_printslips_before_create_html`

```php
/**
 * Action related to puiw printslips before create html.
 */
function puiw_puiw_printslips_before_create_html($arg1, $arg2) {
    // Modify the output for puiw printslips before create html.
    return $arg1;
}
add_action('puiw_printslips_before_create_html', 'puiw_puiw_printslips_before_create_html', 10, 2);
```

#### `puiw_printslips_after_create_html`

```php
/**
 * Action related to puiw printslips after create html.
 */
function puiw_puiw_printslips_after_create_html($arg1, $arg2) {
    // Modify the output for puiw printslips after create html.
    return $arg1;
}
add_action('puiw_printslips_after_create_html', 'puiw_puiw_printslips_after_create_html', 10, 2);
```

#### `puiw_printslips_before_return_html`

```php
/**
 * Action related to puiw printslips before return html.
 */
function puiw_puiw_printslips_before_return_html($arg1, $arg2) {
    // Modify the output for puiw printslips before return html.
    return $arg1;
}
add_action('puiw_printslips_before_return_html', 'puiw_puiw_printslips_before_return_html', 10, 2);
```

#### `puiw_printslips_after_return_html`

```php
/**
 * Action related to puiw printslips after return html.
 */
function puiw_puiw_printslips_after_return_html($arg1, $arg2) {
    // Modify the output for puiw printslips after return html.
    return $arg1;
}
add_action('puiw_printslips_after_return_html', 'puiw_puiw_printslips_after_return_html', 10, 2);
```

#### `puiw_printinventory_before_create_html`

```php
/**
 * Action related to puiw printinventory before create html.
 */
function puiw_puiw_printinventory_before_create_html($arg1, $arg2) {
    // Modify the output for puiw printinventory before create html.
    return $arg1;
}
add_action('puiw_printinventory_before_create_html', 'puiw_puiw_printinventory_before_create_html', 10, 2);
```

#### `puiw_printinventory_after_create_html`

```php
/**
 * Action related to puiw printinventory after create html.
 */
function puiw_puiw_printinventory_after_create_html($arg1, $arg2) {
    // Modify the output for puiw printinventory after create html.
    return $arg1;
}
add_action('puiw_printinventory_after_create_html', 'puiw_puiw_printinventory_after_create_html', 10, 2);
```

#### `puiw_printinventory_before_return_html`

```php
/**
 * Action related to puiw printinventory before return html.
 */
function puiw_puiw_printinventory_before_return_html($arg1, $arg2) {
    // Modify the output for puiw printinventory before return html.
    return $arg1;
}
add_action('puiw_printinventory_before_return_html', 'puiw_puiw_printinventory_before_return_html', 10, 2);
```

#### `puiw_printinventory_after_return_html`

```php
/**
 * Action related to puiw printinventory after return html.
 */
function puiw_puiw_printinventory_after_return_html($arg1, $arg2) {
    // Modify the output for puiw printinventory after return html.
    return $arg1;
}
add_action('puiw_printinventory_after_return_html', 'puiw_puiw_printinventory_after_return_html', 10, 2);
```


### Invoice Related

#### `puiw_printinvoice_before_create_html`

```php
/**
 * Action related to puiw printinvoice before create html.
 */
function puiw_puiw_printinvoice_before_create_html($arg1, $arg2) {
    // Modify the output for puiw printinvoice before create html.
    return $arg1;
}
add_action('puiw_printinvoice_before_create_html', 'puiw_puiw_printinvoice_before_create_html', 10, 2);
```

#### `puiw_printinvoice_after_create_html`

```php
/**
 * Action related to puiw printinvoice after create html.
 */
function puiw_puiw_printinvoice_after_create_html($arg1, $arg2) {
    // Modify the output for puiw printinvoice after create html.
    return $arg1;
}
add_action('puiw_printinvoice_after_create_html', 'puiw_puiw_printinvoice_after_create_html', 10, 2);
```

#### `puiw_printinvoice_before_return_html`

```php
/**
 * Action related to puiw printinvoice before return html.
 */
function puiw_puiw_printinvoice_before_return_html($arg1, $arg2) {
    // Modify the output for puiw printinvoice before return html.
    return $arg1;
}
add_action('puiw_printinvoice_before_return_html', 'puiw_puiw_printinvoice_before_return_html', 10, 2);
```

#### `puiw_printinvoice_after_return_html`

```php
/**
 * Action related to puiw printinvoice after return html.
 */
function puiw_puiw_printinvoice_after_return_html($arg1, $arg2) {
    // Modify the output for puiw printinvoice after return html.
    return $arg1;
}
add_action('puiw_printinvoice_after_return_html', 'puiw_puiw_printinvoice_after_return_html', 10, 2);
```


### Order Related

#### `woocommerce_before_order_itemmeta`

```php
/**
 * Action related to woocommerce before order itemmeta.
 */
function puiw_woocommerce_before_order_itemmeta($arg1, $arg2) {
    // Modify the output for woocommerce before order itemmeta.
    return $arg1;
}
add_action('woocommerce_before_order_itemmeta', 'puiw_woocommerce_before_order_itemmeta', 10, 2);
```

#### `woocommerce_after_order_itemmeta`

```php
/**
 * Action related to woocommerce after order itemmeta.
 */
function puiw_woocommerce_after_order_itemmeta($arg1, $arg2) {
    // Modify the output for woocommerce after order itemmeta.
    return $arg1;
}
add_action('woocommerce_after_order_itemmeta', 'puiw_woocommerce_after_order_itemmeta', 10, 2);
```

