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

<details>
<summary>General Settings</summary>

  - [peprodevups_alert_after_active](#peprodevups_alert_after_active)
  - [puiw_debug_enabled](#puiw_debug_enabled)
  - [puiw_get_default_mail_pdf_temp_path](#puiw_get_default_mail_pdf_temp_path)
  - [puiw_get_default_mail_pdf_temp_path](#puiw_get_default_mail_pdf_temp_path)
  - [puiw_parse_pdf_template](#puiw_parse_pdf_template)
  - [puiw_get_templates_list](#puiw_get_templates_list)
  - [puiw_load_themes_simple_path](#puiw_load_themes_simple_path)
  - [puiw_load_themes_simple_title](#puiw_load_themes_simple_title)
  - [puiw_load_themes_advanced_info](#puiw_load_themes_advanced_info)
  - [puiw_load_themes_return_advanced](#puiw_load_themes_return_advanced)
  - [puiw_load_themes_return_simple](#puiw_load_themes_return_simple)
  - [puiw_documentation](#puiw_documentation)
  - [puiw_debug_enabled](#puiw_debug_enabled)
  - [puiw_get_format_weight](#puiw_get_format_weight)
  - [puiw_get_date](#puiw_get_date)
  - [puiw_get_store_name](#puiw_get_store_name)
  - [puiw_get_store_logo](#puiw_get_store_logo)
  - [puiw_get_store_website](#puiw_get_store_website)
  - [puiw_get_email_subject](#puiw_get_email_subject)
  - [puiw_get_email_from_name](#puiw_get_email_from_name)
  - [puiw_get_email_from_address](#puiw_get_email_from_address)
  - [puiw_get_store_email](#puiw_get_store_email)
  - [puiw_get_store_phone](#puiw_get_store_phone)
  - [puiw_get_store_national_id](#puiw_get_store_national_id)
  - [puiw_get_store_registration_number](#puiw_get_store_registration_number)
  - [puiw_get_store_economical_number](#puiw_get_store_economical_number)
  - [puiw_get_show_store_national_id](#puiw_get_show_store_national_id)
  - [puiw_get_show_store_registration_number](#puiw_get_show_store_registration_number)
  - [puiw_get_show_store_economical_number](#puiw_get_show_store_economical_number)
  - [puiw_get_force_persian_numbers](#puiw_get_force_persian_numbers)
  - [puiw_get_store_address](#puiw_get_store_address)
  - [puiw_get_wc_store_address](#puiw_get_wc_store_address)
  - [puiw_get_store_postcode](#puiw_get_store_postcode)
  - [puiw_get_postal_stickey_label_for_store](#puiw_get_postal_stickey_label_for_store)
  - [puiw_get_postal_stickey_label_for_customer](#puiw_get_postal_stickey_label_for_customer)
  - [puiw_get_show_qr_code_id](#puiw_get_show_qr_code_id)
  - [puiw_get_postal_qr_code_label_for_store](#puiw_get_postal_qr_code_label_for_store)
  - [puiw_get_postal_qr_code_label_for_customer](#puiw_get_postal_qr_code_label_for_customer)
  - [puiw_get_date_shamsi](#puiw_get_date_shamsi)
  - [puiw_show_shipped_date](#puiw_show_shipped_date)
  - [puiw_show_shipping_serial](#puiw_show_shipping_serial)
  - [puiw_get_disable_wc_dashboard](#puiw_get_disable_wc_dashboard)
  - [puiw_get_allow_quick_shop](#puiw_get_allow_quick_shop)
  - [puiw_get_allow_pdf_customer](#puiw_get_allow_pdf_customer)
  - [puiw_get_allow_pdf_guest](#puiw_get_allow_pdf_guest)
  - [puiw_get_pdf_size](#puiw_get_pdf_size)
  - [puiw_get_pdf_orientation](#puiw_get_pdf_orientation)
  - [puiw_get_custom_css_style](#puiw_get_custom_css_style)
  - [puiw_get_pdf_css_style](#puiw_get_pdf_css_style)
  - [puiw_get_inventory_css_style](#puiw_get_inventory_css_style)
  - [puiw_get_template](#puiw_get_template)
  - [puiw_get_theme_color](#puiw_get_theme_color)
  - [puiw_get_theme_color2](#puiw_get_theme_color2)
  - [puiw_get_theme_color3](#puiw_get_theme_color3)
  - [puiw_get_font_size](#puiw_get_font_size)
  - [puiw_get_pdf_font](#puiw_get_pdf_font)
  - [puiw_get_signature](#puiw_get_signature)
  - [puiw_get_show_signatures](#puiw_get_show_signatures)
  - [puiw_get_watermark](#puiw_get_watermark)
  - [puiw_get_watermark_opacity](#puiw_get_watermark_opacity)
  - [puiw_get_watermark_blend](#puiw_get_watermark_blend)
  - [puiw_get_shelf_number_id](#puiw_get_shelf_number_id)
  - [puiw_get_show_discount_precent](#puiw_get_show_discount_precent)
  - [puiw_get_price_inventory_report](#puiw_get_price_inventory_report)
  - [puiw_get_show_customer_address](#puiw_get_show_customer_address)
  - [puiw_get_show_customer_phone](#puiw_get_show_customer_phone)
  - [puiw_get_show_customer_email](#puiw_get_show_customer_email)
  - [puiw_get_show_payment_method](#puiw_get_show_payment_method)
  - [puiw_get_show_shipping_method](#puiw_get_show_shipping_method)
  - [puiw_get_show_shipping_address](#puiw_get_show_shipping_address)
  - [puiw_get_address_display_method](#puiw_get_address_display_method)
  - [puiw_get_show_transaction_ref_id](#puiw_get_show_transaction_ref_id)
  - [puiw_get_show_paid_date](#puiw_get_show_paid_date)
  - [puiw_get_show_shipping_date](#puiw_get_show_shipping_date)
  - [puiw_get_show_user_uin](#puiw_get_show_user_uin)
  - [puiw_get_show_shipping_ref_id](#puiw_get_show_shipping_ref_id)
  - [puiw_get_show_price_template](#puiw_get_show_price_template)
  - [puiw_get_show_tax_display](#puiw_get_show_tax_display)
  - [puiw_get_show_coupons_code_at_totals](#puiw_get_show_coupons_code_at_totals)
  - [puiw_get_show_coupons_description_at_totals](#puiw_get_show_coupons_description_at_totals)
  - [puiw_get_show_coupons_discount_at_totals](#puiw_get_show_coupons_discount_at_totals)
  - [puiw_get_show_coupons_amount_at_totals](#puiw_get_show_coupons_amount_at_totals)
  - [puiw_get_show_discount_calc](#puiw_get_show_discount_calc)
  - [puiw_get_show_discount_display](#puiw_get_show_discount_display)
  - [puiw_get_woosb_show_bundles](#puiw_get_woosb_show_bundles)
  - [puiw_get_woosb_show_bundles_subtitle](#puiw_get_woosb_show_bundles_subtitle)
  - [puiw_get_woosb_show_bundled_subtitle](#puiw_get_woosb_show_bundled_subtitle)
  - [puiw_get_woosb_show_bundled_hierarchy](#puiw_get_woosb_show_bundled_hierarchy)
  - [puiw_get_woosb_bundled_subtitle_prefix](#puiw_get_woosb_bundled_subtitle_prefix)
  - [puiw_get_woosb_bundles_subtitle_prefix](#puiw_get_woosb_bundles_subtitle_prefix)
  - [puiw_get_items_sorting](#puiw_get_items_sorting)
  - [puiw_get_default_dynamic_params](#puiw_get_default_dynamic_params)
  - [puiw_get_template_dir_url](#puiw_get_template_dir_url)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_generate_pdf_page_size](#puiw_generate_pdf_page_size)
  - [puiw_create_pdf_Mpdf_options](#puiw_create_pdf_Mpdf_options)
  - [puiw_generate_pdf_title_of_pdf](#puiw_generate_pdf_title_of_pdf)
  - [puiw_generate_pdf_watermark_img](#puiw_generate_pdf_watermark_img)
  - [puiw_generate_pdf_watermark_alpha](#puiw_generate_pdf_watermark_alpha)
  - [puiw_generate_pdf_watermark_size](#puiw_generate_pdf_watermark_size)
  - [puiw_generate_pdf_watermark_position](#puiw_generate_pdf_watermark_position)
  - [puiw_generate_pdf_watermark_show](#puiw_generate_pdf_watermark_show)
  - [puiw_get_export_pdf_name](#puiw_get_export_pdf_name)
  - [puiw_get_default_mail_pdf_temp_path](#puiw_get_default_mail_pdf_temp_path)
  - [puiw_get_default_mail_pdf_temp_name](#puiw_get_default_mail_pdf_temp_name)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_create_slips_pdf_Mpdf_options](#puiw_create_slips_pdf_Mpdf_options)
  - [puiw_generate_pdf_title_of_pdf](#puiw_generate_pdf_title_of_pdf)
  - [puiw_get_export_pdf_name](#puiw_get_export_pdf_name)
  - [puiw_get_default_mail_pdf_temp_path](#puiw_get_default_mail_pdf_temp_path)
  - [puiw_get_default_mail_pdf_temp_name](#puiw_get_default_mail_pdf_temp_name)
  - [puiw_printslips_create_html_options](#puiw_printslips_create_html_options)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_get_template_dir_url](#puiw_get_template_dir_url)
  - [puiw_printslips_HTML_body](#puiw_printslips_HTML_body)
  - [puiw_printslips_HTML_extrahead](#puiw_printslips_HTML_extrahead)
  - [puiw_printslips_HTML_title](#puiw_printslips_HTML_title)
  - [puiw_printslips_HTML_style](#puiw_printslips_HTML_style)
  - [puiw_printslips_create_html_total_weight](#puiw_printslips_create_html_total_weight)
  - [puiw_printslips_create_html_item_row_metas](#puiw_printslips_create_html_item_row_metas)
  - [puiw_printslips_create_html_options_{$key}_value](#puiw_printslips_create_html_options_{$key}_value)
  - [puiw_printslips_return_html_minfied](#puiw_printslips_return_html_minfied)
  - [puiw_printslips_return_html](#puiw_printslips_return_html)
  - [puiw_printinventory_create_html_options](#puiw_printinventory_create_html_options)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_get_template_dir_url](#puiw_get_template_dir_url)
  - [puiw_printinventory_HTML_body](#puiw_printinventory_HTML_body)
  - [puiw_printinventory_HTML_extrahead](#puiw_printinventory_HTML_extrahead)
  - [puiw_printinventory_HTML_title](#puiw_printinventory_HTML_title)
  - [puiw_printinventory_HTML_style](#puiw_printinventory_HTML_style)
  - [puiw_printinventory_create_html_total_weight](#puiw_printinventory_create_html_total_weight)
  - [puiw_printinventory_create_html_item_row_metas](#puiw_printinventory_create_html_item_row_metas)
  - [puiw_printinventory_create_html_options_{$key}_value](#puiw_printinventory_create_html_options_{$key}_value)
  - [puiw_printinventory_return_html_minfied](#puiw_printinventory_return_html_minfied)
  - [puiw_printinventory_return_html](#puiw_printinventory_return_html)
  - [puiw_get_template_dir_path](#puiw_get_template_dir_path)
  - [puiw_get_template_dir_url](#puiw_get_template_dir_url)
  - [puiw_return_pdf_total_prices_as_single_price](#puiw_return_pdf_total_prices_as_single_price)
  - [puiw_parse_pdf_template](#puiw_parse_pdf_template)
  - [puiw_debug_enabled](#puiw_debug_enabled)
  - [woocommerce_get_sections_](#woocommerce_get_sections_)
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_{$current_section}](#puiw_setting_section_{$current_section})
  - [puiw_setting_section_default](#puiw_setting_section_default)
  - [woocommerce_get_settings_{$this->id}](#woocommerce_get_settings_{$this->id})
  - [puiw_debug_list_items](#puiw_debug_list_items)
  - [puiw_section_debug_html](#puiw_section_debug_html)
  - [puiw_section_color_html](#puiw_section_color_html)
  - [puiw_section_migrate_backup_html](#puiw_section_migrate_backup_html)

</details>

<details>
<summary>Product Related</summary>

  - [pepro_one_page_purchase_categories_args](#pepro_one_page_purchase_categories_args)
  - [pepro_one_page_purchase_prodcuts_args](#pepro_one_page_purchase_prodcuts_args)
  - [pepro_one_page_purchase_prodcuts_date_format](#pepro_one_page_purchase_prodcuts_date_format)
  - [puiw_get_product_weight](#puiw_get_product_weight)
  - [puiw_get_product_dimension](#puiw_get_product_dimension)
  - [puiw_get_show_product_sku_inventory](#puiw_get_show_product_sku_inventory)
  - [puiw_get_show_product_sku2_inventory](#puiw_get_show_product_sku2_inventory)
  - [puiw_get_show_product_weight_in_inventory](#puiw_get_show_product_weight_in_inventory)
  - [puiw_get_show_product_total_weight_in_inventory](#puiw_get_show_product_total_weight_in_inventory)
  - [puiw_get_show_product_dimensions_in_inventory](#puiw_get_show_product_dimensions_in_inventory)
  - [puiw_get_show_product_tax](#puiw_get_show_product_tax)
  - [puiw_get_show_product_quantity_in_inventory](#puiw_get_show_product_quantity_in_inventory)
  - [puiw_get_show_product_note_in_inventory](#puiw_get_show_product_note_in_inventory)
  - [puiw_get_show_product_image_inventory](#puiw_get_show_product_image_inventory)
  - [puiw_get_show_purchase_complete_date](#puiw_get_show_purchase_complete_date)
  - [puiw_get_show_product_image](#puiw_get_show_product_image)
  - [puiw_get_show_product_purchase_note](#puiw_get_show_product_purchase_note)
  - [puiw_get_show_product_weight](#puiw_get_show_product_weight)
  - [puiw_get_show_product_dimensions](#puiw_get_show_product_dimensions)
  - [puiw_get_show_product_sku](#puiw_get_show_product_sku)
  - [puiw_get_show_product_sku2](#puiw_get_show_product_sku2)
  - [puiw_get_woosb_show_bundled_products](#puiw_get_woosb_show_bundled_products)

</details>

<details>
<summary>Invoice Related</summary>

  - [puiw_email_invoice_customer_subject](#puiw_email_invoice_customer_subject)
  - [pepro_ultimate_invoice_orders_action](#pepro_ultimate_invoice_orders_action)
  - [pepro_ultimate_invoice_default_options](#pepro_ultimate_invoice_default_options)
  - [pepro_ultimate_invoice_orders_column_data](#pepro_ultimate_invoice_orders_column_data)
  - [puiw_get_invoice_title](#puiw_get_invoice_title)
  - [puiw_get_send_invoices_via_email](#puiw_get_send_invoices_via_email)
  - [puiw_get_send_invoices_via_email_opt](#puiw_get_send_invoices_via_email_opt)
  - [puiw_get_send_invoices_via_email_admin](#puiw_get_send_invoices_via_email_admin)
  - [puiw_get_send_invoices_via_email_opt_admin](#puiw_get_send_invoices_via_email_opt_admin)
  - [puiw_get_send_invoices_via_email_shpmngrs](#puiw_get_send_invoices_via_email_shpmngrs)
  - [puiw_get_allow_users_use_invoices](#puiw_get_allow_users_use_invoices)
  - [puiw_get_allow_users_have_invoices](#puiw_get_allow_users_have_invoices)
  - [puiw_get_allow_guest_users_view_invoices](#puiw_get_allow_guest_users_view_invoices)
  - [puiw_get_allow_users_use_invoices_criteria](#puiw_get_allow_users_use_invoices_criteria)
  - [puiw_get_show_invoices_id_barcode](#puiw_get_show_invoices_id_barcode)
  - [puiw_get_allow_preorder_invoice](#puiw_get_allow_preorder_invoice)
  - [puiw_get_attach_pdf_invoices_to_mail](#puiw_get_attach_pdf_invoices_to_mail)
  - [puiw_get_preinvoice_template](#puiw_get_preinvoice_template)
  - [puiw_get_preinvoice_theme_color](#puiw_get_preinvoice_theme_color)
  - [puiw_get_preinvoice_theme_color2](#puiw_get_preinvoice_theme_color2)
  - [puiw_get_preinvoice_theme_color3](#puiw_get_preinvoice_theme_color3)
  - [puiw_get_invoice_prefix](#puiw_get_invoice_prefix)
  - [puiw_get_invoice_suffix](#puiw_get_invoice_suffix)
  - [puiw_get_invoice_start](#puiw_get_invoice_start)
  - [puiw_get_invoices_footer](#puiw_get_invoices_footer)
  - [puiw_printinvoice_getinvoice_id](#puiw_printinvoice_getinvoice_id)
  - [puiw_printinvoice_getinvoice_id_en](#puiw_printinvoice_getinvoice_id_en)
  - [puiw_printinvoice_getinvoice_id_raw](#puiw_printinvoice_getinvoice_id_raw)
  - [puiw_printinvoice_getinvoice_title](#puiw_printinvoice_getinvoice_title)
  - [puiw_printinvoice_getinvoice_payment_method](#puiw_printinvoice_getinvoice_payment_method)
  - [puiw_printinvoice_getinvoice_shipping_method](#puiw_printinvoice_getinvoice_shipping_method)
  - [puiw_printinvoice_getcustomer_email](#puiw_printinvoice_getcustomer_email)
  - [puiw_printinvoice_getcustomer_phone](#puiw_printinvoice_getcustomer_phone)
  - [puiw_printinvoice_getcustomer_firstname](#puiw_printinvoice_getcustomer_firstname)
  - [puiw_printinvoice_getcustomer_lastname](#puiw_printinvoice_getcustomer_lastname)
  - [puiw_printinvoice_getcustomer_fullname](#puiw_printinvoice_getcustomer_fullname)
  - [puiw_printinvoice_getcustomer_company](#puiw_printinvoice_getcustomer_company)
  - [puiw_printinvoice_getcustomer_country](#puiw_printinvoice_getcustomer_country)
  - [puiw_printinvoice_getcustomer_state](#puiw_printinvoice_getcustomer_state)
  - [puiw_printinvoice_getcustomer_city](#puiw_printinvoice_getcustomer_city)
  - [puiw_printinvoice_getcustomer_address_1](#puiw_printinvoice_getcustomer_address_1)
  - [puiw_printinvoice_getcustomer_address_2](#puiw_printinvoice_getcustomer_address_2)
  - [puiw_printinvoice_getcustomer_postcode](#puiw_printinvoice_getcustomer_postcode)
  - [puiw_printinvoice_getinvoicecustomer_signature](#puiw_printinvoice_getinvoicecustomer_signature)
  - [puiw_printinvoice_getinvoice_shipping_method](#puiw_printinvoice_getinvoice_shipping_method)
  - [puiw_printinvoice_getcustomer_uin](#puiw_printinvoice_getcustomer_uin)
  - [puiw_printinvoice_getinvoice_qrdata](#puiw_printinvoice_getinvoice_qrdata)
  - [puiw_printinvoice_address_template](#puiw_printinvoice_address_template)
  - [puiw_printinvoice_address_template_replace](#puiw_printinvoice_address_template_replace)
  - [puiw_printinvoice_preserve_english_numbers](#puiw_printinvoice_preserve_english_numbers)
  - [puiw_printinvoice_preserve_html_tags](#puiw_printinvoice_preserve_html_tags)
  - [puiw_printinvoice_check_user_has_access](#puiw_printinvoice_check_user_has_access)
  - [puiw_printinvoice_create_html_options](#puiw_printinvoice_create_html_options)
  - [puiw_printinvoice_order_note_customer](#puiw_printinvoice_order_note_customer)
  - [puiw_printinvoice_order_note_shopmngr](#puiw_printinvoice_order_note_shopmngr)
  - [puiw_printinvoice_HTML_body](#puiw_printinvoice_HTML_body)
  - [puiw_printinvoice_HTML_extrahead](#puiw_printinvoice_HTML_extrahead)
  - [puiw_printinvoice_HTML_title](#puiw_printinvoice_HTML_title)
  - [puiw_printinvoice_HTML_style](#puiw_printinvoice_HTML_style)
  - [puiw_invoice_item_get_name](#puiw_invoice_item_get_name)
  - [puiw_invoice_item_extra_classes](#puiw_invoice_item_extra_classes)
  - [puiw_invoice_item_get_quantity](#puiw_invoice_item_get_quantity)
  - [puiw_invoice_item_get_subtotal](#puiw_invoice_item_get_subtotal)
  - [puiw_invoice_item_get_subtotal_tax](#puiw_invoice_item_get_subtotal_tax)
  - [puiw_invoice_item_get_total](#puiw_invoice_item_get_total)
  - [puiw_invoice_item_get_total_tax](#puiw_invoice_item_get_total_tax)
  - [puiw_invoice_item_get_total_tax_inc](#puiw_invoice_item_get_total_tax_inc)
  - [puiw_invoice_item_get_tax_class](#puiw_invoice_item_get_tax_class)
  - [puiw_invoice_item_get_tax_status](#puiw_invoice_item_get_tax_status)
  - [puiw_invoice_item_get_meta_data](#puiw_invoice_item_get_meta_data)
  - [puiw_invoice_item_get_purchase_note](#puiw_invoice_item_get_purchase_note)
  - [puiw_invoice_item_get_product_weight_raw](#puiw_invoice_item_get_product_weight_raw)
  - [puiw_invoice_item_get_product_weight](#puiw_invoice_item_get_product_weight)
  - [puiw_invoice_item_get_product_dimension](#puiw_invoice_item_get_product_dimension)
  - [puiw_printinvoice_calculate_invoice_total_weight](#puiw_printinvoice_calculate_invoice_total_weight)
  - [puiw_invoice_item_get_product_discount](#puiw_invoice_item_get_product_discount)
  - [puiw_printinvoice_create_html_lineitem_tax_formatted](#puiw_printinvoice_create_html_lineitem_tax_formatted)
  - [puiw_printinvoice_create_html_total_weight](#puiw_printinvoice_create_html_total_weight)
  - [puiw_printinvoice_create_html_item_row_metas](#puiw_printinvoice_create_html_item_row_metas)
  - [puiw_printinvoice_create_html_options_{$key}_value](#puiw_printinvoice_create_html_options_{$key}_value)
  - [puiw_printinvoice_return_html_minfied](#puiw_printinvoice_return_html_minfied)
  - [puiw_printinvoice_return_html](#puiw_printinvoice_return_html)
  - [puiw_printinvoice_pdf_footer_new](#puiw_printinvoice_pdf_footer_new)
  - [puiw_invoice_item_get_name](#puiw_invoice_item_get_name)
  - [puiw_invoice_item_extra_classes](#puiw_invoice_item_extra_classes)
  - [puiw_invoice_item_get_quantity](#puiw_invoice_item_get_quantity)
  - [puiw_invoice_item_get_subtotal](#puiw_invoice_item_get_subtotal)
  - [puiw_invoice_item_get_total](#puiw_invoice_item_get_total)
  - [puiw_invoice_item_get_subtotal_tax](#puiw_invoice_item_get_subtotal_tax)
  - [puiw_invoice_item_get_tax_class](#puiw_invoice_item_get_tax_class)
  - [puiw_invoice_item_get_tax_status](#puiw_invoice_item_get_tax_status)
  - [puiw_invoice_item_get_meta_data](#puiw_invoice_item_get_meta_data)
  - [puiw_invoice_item_get_purchase_note](#puiw_invoice_item_get_purchase_note)
  - [puiw_invoice_item_get_product_weight_raw](#puiw_invoice_item_get_product_weight_raw)
  - [puiw_invoice_item_get_product_weight](#puiw_invoice_item_get_product_weight)
  - [puiw_invoice_item_get_product_dimension](#puiw_invoice_item_get_product_dimension)
  - [puiw_invoice_item_get_product_discount](#puiw_invoice_item_get_product_discount)
  - [puiw_printslips_calculate_invoice_total_weight](#puiw_printslips_calculate_invoice_total_weight)
  - [puiw_invoice_item_get_name](#puiw_invoice_item_get_name)
  - [puiw_invoice_item_extra_classes](#puiw_invoice_item_extra_classes)
  - [puiw_invoice_item_get_quantity](#puiw_invoice_item_get_quantity)
  - [puiw_invoice_item_get_subtotal](#puiw_invoice_item_get_subtotal)
  - [puiw_invoice_item_get_total](#puiw_invoice_item_get_total)
  - [puiw_invoice_item_get_subtotal_tax](#puiw_invoice_item_get_subtotal_tax)
  - [puiw_invoice_item_get_tax_class](#puiw_invoice_item_get_tax_class)
  - [puiw_invoice_item_get_tax_status](#puiw_invoice_item_get_tax_status)
  - [puiw_invoice_item_get_meta_data](#puiw_invoice_item_get_meta_data)
  - [puiw_invoice_item_get_purchase_note](#puiw_invoice_item_get_purchase_note)
  - [puiw_invoice_item_get_product_weight_raw](#puiw_invoice_item_get_product_weight_raw)
  - [puiw_invoice_item_get_product_weight](#puiw_invoice_item_get_product_weight)
  - [puiw_invoice_item_get_product_dimension](#puiw_invoice_item_get_product_dimension)
  - [puiw_invoice_item_get_product_discount](#puiw_invoice_item_get_product_discount)
  - [puiw_printinventory_calculate_invoice_total_weight](#puiw_printinventory_calculate_invoice_total_weight)
  - [puiw_printinvoice_create_html_options](#puiw_printinvoice_create_html_options)
  - [puiw_printinvoice_create_html_options_{$key}_value](#puiw_printinvoice_create_html_options_{$key}_value)
  - [puiw_printinvoice_get_order_final_prices](#puiw_printinvoice_get_order_final_prices)
  - [puiw_printinvoice_get_order_final_prices_pdf](#puiw_printinvoice_get_order_final_prices_pdf)

</details>

<details>
<summary>Order Related</summary>

  - [puiw_valid_order_statuses_customer_auto_email](#puiw_valid_order_statuses_customer_auto_email)
  - [puiw_valid_order_statuses_shopmngr_auto_email](#puiw_valid_order_statuses_shopmngr_auto_email)
  - [puiw_generate_pdf_name_orderid_format](#puiw_generate_pdf_name_orderid_format)
  - [puiw_get_allow_preorder_emptycart](#puiw_get_allow_preorder_emptycart)
  - [puiw_get_preorder_shopmngr_extra_note](#puiw_get_preorder_shopmngr_extra_note)
  - [puiw_get_preorder_customer_extra_note](#puiw_get_preorder_customer_extra_note)
  - [puiw_get_show_order_note_inventory](#puiw_get_show_order_note_inventory)
  - [puiw_get_show_order_date](#puiw_get_show_order_date)
  - [puiw_get_show_order_status](#puiw_get_show_order_status)
  - [puiw_get_show_order_items](#puiw_get_show_order_items)
  - [puiw_get_show_order_total](#puiw_get_show_order_total)
  - [puiw_get_show_order_note](#puiw_get_show_order_note)
  - [puiw_get_order_note](#puiw_get_order_note)
  - [puiw_order_items](#puiw_order_items)
  - [puiw_generate_pdf_name_orderid_format](#puiw_generate_pdf_name_orderid_format)
  - [puiw_generate_pdf_name_orderid_format](#puiw_generate_pdf_name_orderid_format)
  - [puiw_printslips_order_note_customer](#puiw_printslips_order_note_customer)
  - [puiw_printslips_order_note_shopmngr](#puiw_printslips_order_note_shopmngr)
  - [puiw_order_items](#puiw_order_items)
  - [puiw_printinventory_order_note_customer](#puiw_printinventory_order_note_customer)
  - [puiw_printinventory_order_note_shopmngr](#puiw_printinventory_order_note_shopmngr)
  - [puiw_order_items](#puiw_order_items)
  - [woocommerce_hidden_order_itemmeta](#woocommerce_hidden_order_itemmeta)
  - [puiw_order_items_sort_by](#puiw_order_items_sort_by)
  - [puiw_order_items_sort_by_force](#puiw_order_items_sort_by_force)
  - [puiw_order_items_sort_desc](#puiw_order_items_sort_desc)

</details>

## Filter Hooks

### General Settings

#### `peprodevups_alert_after_active`

```php
/**
 * Filter related to peprodevups alert after active.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L198)
 */
function puiw_peprodevups_alert_after_active($arg1, $arg2) {
    // Modify the output for peprodevups alert after active.
    return $arg1;
}
add_filter('peprodevups_alert_after_active', 'puiw_peprodevups_alert_after_active', 10, 2);
```

#### `puiw_debug_enabled`

```php
/**
 * Filter related to puiw debug enabled.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L53)
 */
function puiw_puiw_debug_enabled($arg1, $arg2) {
    // Modify the output for puiw debug enabled.
    return $arg1;
}
add_filter('puiw_debug_enabled', 'puiw_puiw_debug_enabled', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_path`

```php
/**
 * Filter related to puiw get default mail pdf temp path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1205)
 */
function puiw_puiw_get_default_mail_pdf_temp_path($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp path.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_path', 'puiw_puiw_get_default_mail_pdf_temp_path', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_path`

```php
/**
 * Filter related to puiw get default mail pdf temp path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1205)
 */
function puiw_puiw_get_default_mail_pdf_temp_path($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp path.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_path', 'puiw_puiw_get_default_mail_pdf_temp_path', 10, 2);
```

#### `puiw_parse_pdf_template`

```php
/**
 * Filter related to puiw parse pdf template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L2161)
 */
function puiw_puiw_parse_pdf_template($arg1, $arg2) {
    // Modify the output for puiw parse pdf template.
    return $arg1;
}
add_filter('puiw_parse_pdf_template', 'puiw_puiw_parse_pdf_template', 10, 2);
```

#### `puiw_get_templates_list`

```php
/**
 * Filter related to puiw get templates list.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L980)
 */
function puiw_puiw_get_templates_list($arg1, $arg2) {
    // Modify the output for puiw get templates list.
    return $arg1;
}
add_filter('puiw_get_templates_list', 'puiw_puiw_get_templates_list', 10, 2);
```

#### `puiw_load_themes_simple_path`

```php
/**
 * Filter related to puiw load themes simple path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L985)
 */
function puiw_puiw_load_themes_simple_path($arg1, $arg2) {
    // Modify the output for puiw load themes simple path.
    return $arg1;
}
add_filter('puiw_load_themes_simple_path', 'puiw_puiw_load_themes_simple_path', 10, 2);
```

#### `puiw_load_themes_simple_title`

```php
/**
 * Filter related to puiw load themes simple title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L986)
 */
function puiw_puiw_load_themes_simple_title($arg1, $arg2) {
    // Modify the output for puiw load themes simple title.
    return $arg1;
}
add_filter('puiw_load_themes_simple_title', 'puiw_puiw_load_themes_simple_title', 10, 2);
```

#### `puiw_load_themes_advanced_info`

```php
/**
 * Filter related to puiw load themes advanced info.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L998)
 */
function puiw_puiw_load_themes_advanced_info($arg1, $arg2) {
    // Modify the output for puiw load themes advanced info.
    return $arg1;
}
add_filter('puiw_load_themes_advanced_info', 'puiw_puiw_load_themes_advanced_info', 10, 2);
```

#### `puiw_load_themes_return_advanced`

```php
/**
 * Filter related to puiw load themes return advanced.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L1001)
 */
function puiw_puiw_load_themes_return_advanced($arg1, $arg2) {
    // Modify the output for puiw load themes return advanced.
    return $arg1;
}
add_filter('puiw_load_themes_return_advanced', 'puiw_puiw_load_themes_return_advanced', 10, 2);
```

#### `puiw_load_themes_return_simple`

```php
/**
 * Filter related to puiw load themes return simple.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L1003)
 */
function puiw_puiw_load_themes_return_simple($arg1, $arg2) {
    // Modify the output for puiw load themes return simple.
    return $arg1;
}
add_filter('puiw_load_themes_return_simple', 'puiw_puiw_load_themes_return_simple', 10, 2);
```

#### `puiw_documentation`

```php
/**
 * Filter related to puiw documentation.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L1796)
 */
function puiw_puiw_documentation($arg1, $arg2) {
    // Modify the output for puiw documentation.
    return $arg1;
}
add_filter('puiw_documentation', 'puiw_puiw_documentation', 10, 2);
```

#### `puiw_debug_enabled`

```php
/**
 * Filter related to puiw debug enabled.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L53)
 */
function puiw_puiw_debug_enabled($arg1, $arg2) {
    // Modify the output for puiw debug enabled.
    return $arg1;
}
add_filter('puiw_debug_enabled', 'puiw_puiw_debug_enabled', 10, 2);
```

#### `puiw_get_format_weight`

```php
/**
 * Filter related to puiw get format weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L39)
 */
function puiw_puiw_get_format_weight($arg1, $arg2) {
    // Modify the output for puiw get format weight.
    return $arg1;
}
add_filter('puiw_get_format_weight', 'puiw_puiw_get_format_weight', 10, 2);
```

#### `puiw_get_date`

```php
/**
 * Filter related to puiw get date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L81)
 */
function puiw_puiw_get_date($arg1, $arg2) {
    // Modify the output for puiw get date.
    return $arg1;
}
add_filter('puiw_get_date', 'puiw_puiw_get_date', 10, 2);
```

#### `puiw_get_store_name`

```php
/**
 * Filter related to puiw get store name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L135)
 */
function puiw_puiw_get_store_name($arg1, $arg2) {
    // Modify the output for puiw get store name.
    return $arg1;
}
add_filter('puiw_get_store_name', 'puiw_puiw_get_store_name', 10, 2);
```

#### `puiw_get_store_logo`

```php
/**
 * Filter related to puiw get store logo.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L166)
 */
function puiw_puiw_get_store_logo($arg1, $arg2) {
    // Modify the output for puiw get store logo.
    return $arg1;
}
add_filter('puiw_get_store_logo', 'puiw_puiw_get_store_logo', 10, 2);
```

#### `puiw_get_store_website`

```php
/**
 * Filter related to puiw get store website.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L183)
 */
function puiw_puiw_get_store_website($arg1, $arg2) {
    // Modify the output for puiw get store website.
    return $arg1;
}
add_filter('puiw_get_store_website', 'puiw_puiw_get_store_website', 10, 2);
```

#### `puiw_get_email_subject`

```php
/**
 * Filter related to puiw get email subject.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L198)
 */
function puiw_puiw_get_email_subject($arg1, $arg2) {
    // Modify the output for puiw get email subject.
    return $arg1;
}
add_filter('puiw_get_email_subject', 'puiw_puiw_get_email_subject', 10, 2);
```

#### `puiw_get_email_from_name`

```php
/**
 * Filter related to puiw get email from name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L215)
 */
function puiw_puiw_get_email_from_name($arg1, $arg2) {
    // Modify the output for puiw get email from name.
    return $arg1;
}
add_filter('puiw_get_email_from_name', 'puiw_puiw_get_email_from_name', 10, 2);
```

#### `puiw_get_email_from_address`

```php
/**
 * Filter related to puiw get email from address.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L232)
 */
function puiw_puiw_get_email_from_address($arg1, $arg2) {
    // Modify the output for puiw get email from address.
    return $arg1;
}
add_filter('puiw_get_email_from_address', 'puiw_puiw_get_email_from_address', 10, 2);
```

#### `puiw_get_store_email`

```php
/**
 * Filter related to puiw get store email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L249)
 */
function puiw_puiw_get_store_email($arg1, $arg2) {
    // Modify the output for puiw get store email.
    return $arg1;
}
add_filter('puiw_get_store_email', 'puiw_puiw_get_store_email', 10, 2);
```

#### `puiw_get_store_phone`

```php
/**
 * Filter related to puiw get store phone.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L265)
 */
function puiw_puiw_get_store_phone($arg1, $arg2) {
    // Modify the output for puiw get store phone.
    return $arg1;
}
add_filter('puiw_get_store_phone', 'puiw_puiw_get_store_phone', 10, 2);
```

#### `puiw_get_store_national_id`

```php
/**
 * Filter related to puiw get store national id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L281)
 */
function puiw_puiw_get_store_national_id($arg1, $arg2) {
    // Modify the output for puiw get store national id.
    return $arg1;
}
add_filter('puiw_get_store_national_id', 'puiw_puiw_get_store_national_id', 10, 2);
```

#### `puiw_get_store_registration_number`

```php
/**
 * Filter related to puiw get store registration number.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L297)
 */
function puiw_puiw_get_store_registration_number($arg1, $arg2) {
    // Modify the output for puiw get store registration number.
    return $arg1;
}
add_filter('puiw_get_store_registration_number', 'puiw_puiw_get_store_registration_number', 10, 2);
```

#### `puiw_get_store_economical_number`

```php
/**
 * Filter related to puiw get store economical number.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L313)
 */
function puiw_puiw_get_store_economical_number($arg1, $arg2) {
    // Modify the output for puiw get store economical number.
    return $arg1;
}
add_filter('puiw_get_store_economical_number', 'puiw_puiw_get_store_economical_number', 10, 2);
```

#### `puiw_get_show_store_national_id`

```php
/**
 * Filter related to puiw get show store national id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L329)
 */
function puiw_puiw_get_show_store_national_id($arg1, $arg2) {
    // Modify the output for puiw get show store national id.
    return $arg1;
}
add_filter('puiw_get_show_store_national_id', 'puiw_puiw_get_show_store_national_id', 10, 2);
```

#### `puiw_get_show_store_registration_number`

```php
/**
 * Filter related to puiw get show store registration number.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L345)
 */
function puiw_puiw_get_show_store_registration_number($arg1, $arg2) {
    // Modify the output for puiw get show store registration number.
    return $arg1;
}
add_filter('puiw_get_show_store_registration_number', 'puiw_puiw_get_show_store_registration_number', 10, 2);
```

#### `puiw_get_show_store_economical_number`

```php
/**
 * Filter related to puiw get show store economical number.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L361)
 */
function puiw_puiw_get_show_store_economical_number($arg1, $arg2) {
    // Modify the output for puiw get show store economical number.
    return $arg1;
}
add_filter('puiw_get_show_store_economical_number', 'puiw_puiw_get_show_store_economical_number', 10, 2);
```

#### `puiw_get_force_persian_numbers`

```php
/**
 * Filter related to puiw get force persian numbers.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L377)
 */
function puiw_puiw_get_force_persian_numbers($arg1, $arg2) {
    // Modify the output for puiw get force persian numbers.
    return $arg1;
}
add_filter('puiw_get_force_persian_numbers', 'puiw_puiw_get_force_persian_numbers', 10, 2);
```

#### `puiw_get_store_address`

```php
/**
 * Filter related to puiw get store address.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L394)
 */
function puiw_puiw_get_store_address($arg1, $arg2) {
    // Modify the output for puiw get store address.
    return $arg1;
}
add_filter('puiw_get_store_address', 'puiw_puiw_get_store_address', 10, 2);
```

#### `puiw_get_wc_store_address`

```php
/**
 * Filter related to puiw get wc store address.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L427)
 */
function puiw_puiw_get_wc_store_address($arg1, $arg2) {
    // Modify the output for puiw get wc store address.
    return $arg1;
}
add_filter('puiw_get_wc_store_address', 'puiw_puiw_get_wc_store_address', 10, 2);
```

#### `puiw_get_store_postcode`

```php
/**
 * Filter related to puiw get store postcode.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L443)
 */
function puiw_puiw_get_store_postcode($arg1, $arg2) {
    // Modify the output for puiw get store postcode.
    return $arg1;
}
add_filter('puiw_get_store_postcode', 'puiw_puiw_get_store_postcode', 10, 2);
```

#### `puiw_get_postal_stickey_label_for_store`

```php
/**
 * Filter related to puiw get postal stickey label for store.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L619)
 */
function puiw_puiw_get_postal_stickey_label_for_store($arg1, $arg2) {
    // Modify the output for puiw get postal stickey label for store.
    return $arg1;
}
add_filter('puiw_get_postal_stickey_label_for_store', 'puiw_puiw_get_postal_stickey_label_for_store', 10, 2);
```

#### `puiw_get_postal_stickey_label_for_customer`

```php
/**
 * Filter related to puiw get postal stickey label for customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L635)
 */
function puiw_puiw_get_postal_stickey_label_for_customer($arg1, $arg2) {
    // Modify the output for puiw get postal stickey label for customer.
    return $arg1;
}
add_filter('puiw_get_postal_stickey_label_for_customer', 'puiw_puiw_get_postal_stickey_label_for_customer', 10, 2);
```

#### `puiw_get_show_qr_code_id`

```php
/**
 * Filter related to puiw get show qr code id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L651)
 */
function puiw_puiw_get_show_qr_code_id($arg1, $arg2) {
    // Modify the output for puiw get show qr code id.
    return $arg1;
}
add_filter('puiw_get_show_qr_code_id', 'puiw_puiw_get_show_qr_code_id', 10, 2);
```

#### `puiw_get_postal_qr_code_label_for_store`

```php
/**
 * Filter related to puiw get postal qr code label for store.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L667)
 */
function puiw_puiw_get_postal_qr_code_label_for_store($arg1, $arg2) {
    // Modify the output for puiw get postal qr code label for store.
    return $arg1;
}
add_filter('puiw_get_postal_qr_code_label_for_store', 'puiw_puiw_get_postal_qr_code_label_for_store', 10, 2);
```

#### `puiw_get_postal_qr_code_label_for_customer`

```php
/**
 * Filter related to puiw get postal qr code label for customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L683)
 */
function puiw_puiw_get_postal_qr_code_label_for_customer($arg1, $arg2) {
    // Modify the output for puiw get postal qr code label for customer.
    return $arg1;
}
add_filter('puiw_get_postal_qr_code_label_for_customer', 'puiw_puiw_get_postal_qr_code_label_for_customer', 10, 2);
```

#### `puiw_get_date_shamsi`

```php
/**
 * Filter related to puiw get date shamsi.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L699)
 */
function puiw_puiw_get_date_shamsi($arg1, $arg2) {
    // Modify the output for puiw get date shamsi.
    return $arg1;
}
add_filter('puiw_get_date_shamsi', 'puiw_puiw_get_date_shamsi', 10, 2);
```

#### `puiw_show_shipped_date`

```php
/**
 * Filter related to puiw show shipped date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L715)
 */
function puiw_puiw_show_shipped_date($arg1, $arg2) {
    // Modify the output for puiw show shipped date.
    return $arg1;
}
add_filter('puiw_show_shipped_date', 'puiw_puiw_show_shipped_date', 10, 2);
```

#### `puiw_show_shipping_serial`

```php
/**
 * Filter related to puiw show shipping serial.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L731)
 */
function puiw_puiw_show_shipping_serial($arg1, $arg2) {
    // Modify the output for puiw show shipping serial.
    return $arg1;
}
add_filter('puiw_show_shipping_serial', 'puiw_puiw_show_shipping_serial', 10, 2);
```

#### `puiw_get_disable_wc_dashboard`

```php
/**
 * Filter related to puiw get disable wc dashboard.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L747)
 */
function puiw_puiw_get_disable_wc_dashboard($arg1, $arg2) {
    // Modify the output for puiw get disable wc dashboard.
    return $arg1;
}
add_filter('puiw_get_disable_wc_dashboard', 'puiw_puiw_get_disable_wc_dashboard', 10, 2);
```

#### `puiw_get_allow_quick_shop`

```php
/**
 * Filter related to puiw get allow quick shop.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L779)
 */
function puiw_puiw_get_allow_quick_shop($arg1, $arg2) {
    // Modify the output for puiw get allow quick shop.
    return $arg1;
}
add_filter('puiw_get_allow_quick_shop', 'puiw_puiw_get_allow_quick_shop', 10, 2);
```

#### `puiw_get_allow_pdf_customer`

```php
/**
 * Filter related to puiw get allow pdf customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L811)
 */
function puiw_puiw_get_allow_pdf_customer($arg1, $arg2) {
    // Modify the output for puiw get allow pdf customer.
    return $arg1;
}
add_filter('puiw_get_allow_pdf_customer', 'puiw_puiw_get_allow_pdf_customer', 10, 2);
```

#### `puiw_get_allow_pdf_guest`

```php
/**
 * Filter related to puiw get allow pdf guest.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L827)
 */
function puiw_puiw_get_allow_pdf_guest($arg1, $arg2) {
    // Modify the output for puiw get allow pdf guest.
    return $arg1;
}
add_filter('puiw_get_allow_pdf_guest', 'puiw_puiw_get_allow_pdf_guest', 10, 2);
```

#### `puiw_get_pdf_size`

```php
/**
 * Filter related to puiw get pdf size.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L843)
 */
function puiw_puiw_get_pdf_size($arg1, $arg2) {
    // Modify the output for puiw get pdf size.
    return $arg1;
}
add_filter('puiw_get_pdf_size', 'puiw_puiw_get_pdf_size', 10, 2);
```

#### `puiw_get_pdf_orientation`

```php
/**
 * Filter related to puiw get pdf orientation.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L859)
 */
function puiw_puiw_get_pdf_orientation($arg1, $arg2) {
    // Modify the output for puiw get pdf orientation.
    return $arg1;
}
add_filter('puiw_get_pdf_orientation', 'puiw_puiw_get_pdf_orientation', 10, 2);
```

#### `puiw_get_custom_css_style`

```php
/**
 * Filter related to puiw get custom css style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L891)
 */
function puiw_puiw_get_custom_css_style($arg1, $arg2) {
    // Modify the output for puiw get custom css style.
    return $arg1;
}
add_filter('puiw_get_custom_css_style', 'puiw_puiw_get_custom_css_style', 10, 2);
```

#### `puiw_get_pdf_css_style`

```php
/**
 * Filter related to puiw get pdf css style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L907)
 */
function puiw_puiw_get_pdf_css_style($arg1, $arg2) {
    // Modify the output for puiw get pdf css style.
    return $arg1;
}
add_filter('puiw_get_pdf_css_style', 'puiw_puiw_get_pdf_css_style', 10, 2);
```

#### `puiw_get_inventory_css_style`

```php
/**
 * Filter related to puiw get inventory css style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L955)
 */
function puiw_puiw_get_inventory_css_style($arg1, $arg2) {
    // Modify the output for puiw get inventory css style.
    return $arg1;
}
add_filter('puiw_get_inventory_css_style', 'puiw_puiw_get_inventory_css_style', 10, 2);
```

#### `puiw_get_template`

```php
/**
 * Filter related to puiw get template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L974)
 */
function puiw_puiw_get_template($arg1, $arg2) {
    // Modify the output for puiw get template.
    return $arg1;
}
add_filter('puiw_get_template', 'puiw_puiw_get_template', 10, 2);
```

#### `puiw_get_theme_color`

```php
/**
 * Filter related to puiw get theme color.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L990)
 */
function puiw_puiw_get_theme_color($arg1, $arg2) {
    // Modify the output for puiw get theme color.
    return $arg1;
}
add_filter('puiw_get_theme_color', 'puiw_puiw_get_theme_color', 10, 2);
```

#### `puiw_get_theme_color2`

```php
/**
 * Filter related to puiw get theme color2.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1006)
 */
function puiw_puiw_get_theme_color2($arg1, $arg2) {
    // Modify the output for puiw get theme color2.
    return $arg1;
}
add_filter('puiw_get_theme_color2', 'puiw_puiw_get_theme_color2', 10, 2);
```

#### `puiw_get_theme_color3`

```php
/**
 * Filter related to puiw get theme color3.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1022)
 */
function puiw_puiw_get_theme_color3($arg1, $arg2) {
    // Modify the output for puiw get theme color3.
    return $arg1;
}
add_filter('puiw_get_theme_color3', 'puiw_puiw_get_theme_color3', 10, 2);
```

#### `puiw_get_font_size`

```php
/**
 * Filter related to puiw get font size.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1105)
 */
function puiw_puiw_get_font_size($arg1, $arg2) {
    // Modify the output for puiw get font size.
    return $arg1;
}
add_filter('puiw_get_font_size', 'puiw_puiw_get_font_size', 10, 2);
```

#### `puiw_get_pdf_font`

```php
/**
 * Filter related to puiw get pdf font.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1137)
 */
function puiw_puiw_get_pdf_font($arg1, $arg2) {
    // Modify the output for puiw get pdf font.
    return $arg1;
}
add_filter('puiw_get_pdf_font', 'puiw_puiw_get_pdf_font', 10, 2);
```

#### `puiw_get_signature`

```php
/**
 * Filter related to puiw get signature.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1185)
 */
function puiw_puiw_get_signature($arg1, $arg2) {
    // Modify the output for puiw get signature.
    return $arg1;
}
add_filter('puiw_get_signature', 'puiw_puiw_get_signature', 10, 2);
```

#### `puiw_get_show_signatures`

```php
/**
 * Filter related to puiw get show signatures.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1201)
 */
function puiw_puiw_get_show_signatures($arg1, $arg2) {
    // Modify the output for puiw get show signatures.
    return $arg1;
}
add_filter('puiw_get_show_signatures', 'puiw_puiw_get_show_signatures', 10, 2);
```

#### `puiw_get_watermark`

```php
/**
 * Filter related to puiw get watermark.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1217)
 */
function puiw_puiw_get_watermark($arg1, $arg2) {
    // Modify the output for puiw get watermark.
    return $arg1;
}
add_filter('puiw_get_watermark', 'puiw_puiw_get_watermark', 10, 2);
```

#### `puiw_get_watermark_opacity`

```php
/**
 * Filter related to puiw get watermark opacity.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1233)
 */
function puiw_puiw_get_watermark_opacity($arg1, $arg2) {
    // Modify the output for puiw get watermark opacity.
    return $arg1;
}
add_filter('puiw_get_watermark_opacity', 'puiw_puiw_get_watermark_opacity', 10, 2);
```

#### `puiw_get_watermark_blend`

```php
/**
 * Filter related to puiw get watermark blend.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1249)
 */
function puiw_puiw_get_watermark_blend($arg1, $arg2) {
    // Modify the output for puiw get watermark blend.
    return $arg1;
}
add_filter('puiw_get_watermark_blend', 'puiw_puiw_get_watermark_blend', 10, 2);
```

#### `puiw_get_shelf_number_id`

```php
/**
 * Filter related to puiw get shelf number id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1281)
 */
function puiw_puiw_get_shelf_number_id($arg1, $arg2) {
    // Modify the output for puiw get shelf number id.
    return $arg1;
}
add_filter('puiw_get_shelf_number_id', 'puiw_puiw_get_shelf_number_id', 10, 2);
```

#### `puiw_get_show_discount_precent`

```php
/**
 * Filter related to puiw get show discount precent.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1378)
 */
function puiw_puiw_get_show_discount_precent($arg1, $arg2) {
    // Modify the output for puiw get show discount precent.
    return $arg1;
}
add_filter('puiw_get_show_discount_precent', 'puiw_puiw_get_show_discount_precent', 10, 2);
```

#### `puiw_get_price_inventory_report`

```php
/**
 * Filter related to puiw get price inventory report.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1458)
 */
function puiw_puiw_get_price_inventory_report($arg1, $arg2) {
    // Modify the output for puiw get price inventory report.
    return $arg1;
}
add_filter('puiw_get_price_inventory_report', 'puiw_puiw_get_price_inventory_report', 10, 2);
```

#### `puiw_get_show_customer_address`

```php
/**
 * Filter related to puiw get show customer address.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1490)
 */
function puiw_puiw_get_show_customer_address($arg1, $arg2) {
    // Modify the output for puiw get show customer address.
    return $arg1;
}
add_filter('puiw_get_show_customer_address', 'puiw_puiw_get_show_customer_address', 10, 2);
```

#### `puiw_get_show_customer_phone`

```php
/**
 * Filter related to puiw get show customer phone.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1506)
 */
function puiw_puiw_get_show_customer_phone($arg1, $arg2) {
    // Modify the output for puiw get show customer phone.
    return $arg1;
}
add_filter('puiw_get_show_customer_phone', 'puiw_puiw_get_show_customer_phone', 10, 2);
```

#### `puiw_get_show_customer_email`

```php
/**
 * Filter related to puiw get show customer email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1522)
 */
function puiw_puiw_get_show_customer_email($arg1, $arg2) {
    // Modify the output for puiw get show customer email.
    return $arg1;
}
add_filter('puiw_get_show_customer_email', 'puiw_puiw_get_show_customer_email', 10, 2);
```

#### `puiw_get_show_payment_method`

```php
/**
 * Filter related to puiw get show payment method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1554)
 */
function puiw_puiw_get_show_payment_method($arg1, $arg2) {
    // Modify the output for puiw get show payment method.
    return $arg1;
}
add_filter('puiw_get_show_payment_method', 'puiw_puiw_get_show_payment_method', 10, 2);
```

#### `puiw_get_show_shipping_method`

```php
/**
 * Filter related to puiw get show shipping method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1570)
 */
function puiw_puiw_get_show_shipping_method($arg1, $arg2) {
    // Modify the output for puiw get show shipping method.
    return $arg1;
}
add_filter('puiw_get_show_shipping_method', 'puiw_puiw_get_show_shipping_method', 10, 2);
```

#### `puiw_get_show_shipping_address`

```php
/**
 * Filter related to puiw get show shipping address.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1586)
 */
function puiw_puiw_get_show_shipping_address($arg1, $arg2) {
    // Modify the output for puiw get show shipping address.
    return $arg1;
}
add_filter('puiw_get_show_shipping_address', 'puiw_puiw_get_show_shipping_address', 10, 2);
```

#### `puiw_get_address_display_method`

```php
/**
 * Filter related to puiw get address display method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1602)
 */
function puiw_puiw_get_address_display_method($arg1, $arg2) {
    // Modify the output for puiw get address display method.
    return $arg1;
}
add_filter('puiw_get_address_display_method', 'puiw_puiw_get_address_display_method', 10, 2);
```

#### `puiw_get_show_transaction_ref_id`

```php
/**
 * Filter related to puiw get show transaction ref id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1618)
 */
function puiw_puiw_get_show_transaction_ref_id($arg1, $arg2) {
    // Modify the output for puiw get show transaction ref id.
    return $arg1;
}
add_filter('puiw_get_show_transaction_ref_id', 'puiw_puiw_get_show_transaction_ref_id', 10, 2);
```

#### `puiw_get_show_paid_date`

```php
/**
 * Filter related to puiw get show paid date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1634)
 */
function puiw_puiw_get_show_paid_date($arg1, $arg2) {
    // Modify the output for puiw get show paid date.
    return $arg1;
}
add_filter('puiw_get_show_paid_date', 'puiw_puiw_get_show_paid_date', 10, 2);
```

#### `puiw_get_show_shipping_date`

```php
/**
 * Filter related to puiw get show shipping date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1682)
 */
function puiw_puiw_get_show_shipping_date($arg1, $arg2) {
    // Modify the output for puiw get show shipping date.
    return $arg1;
}
add_filter('puiw_get_show_shipping_date', 'puiw_puiw_get_show_shipping_date', 10, 2);
```

#### `puiw_get_show_user_uin`

```php
/**
 * Filter related to puiw get show user uin.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1811)
 */
function puiw_puiw_get_show_user_uin($arg1, $arg2) {
    // Modify the output for puiw get show user uin.
    return $arg1;
}
add_filter('puiw_get_show_user_uin', 'puiw_puiw_get_show_user_uin', 10, 2);
```

#### `puiw_get_show_shipping_ref_id`

```php
/**
 * Filter related to puiw get show shipping ref id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1827)
 */
function puiw_puiw_get_show_shipping_ref_id($arg1, $arg2) {
    // Modify the output for puiw get show shipping ref id.
    return $arg1;
}
add_filter('puiw_get_show_shipping_ref_id', 'puiw_puiw_get_show_shipping_ref_id', 10, 2);
```

#### `puiw_get_show_price_template`

```php
/**
 * Filter related to puiw get show price template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1843)
 */
function puiw_puiw_get_show_price_template($arg1, $arg2) {
    // Modify the output for puiw get show price template.
    return $arg1;
}
add_filter('puiw_get_show_price_template', 'puiw_puiw_get_show_price_template', 10, 2);
```

#### `puiw_get_show_tax_display`

```php
/**
 * Filter related to puiw get show tax display.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1859)
 */
function puiw_puiw_get_show_tax_display($arg1, $arg2) {
    // Modify the output for puiw get show tax display.
    return $arg1;
}
add_filter('puiw_get_show_tax_display', 'puiw_puiw_get_show_tax_display', 10, 2);
```

#### `puiw_get_show_coupons_code_at_totals`

```php
/**
 * Filter related to puiw get show coupons code at totals.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1875)
 */
function puiw_puiw_get_show_coupons_code_at_totals($arg1, $arg2) {
    // Modify the output for puiw get show coupons code at totals.
    return $arg1;
}
add_filter('puiw_get_show_coupons_code_at_totals', 'puiw_puiw_get_show_coupons_code_at_totals', 10, 2);
```

#### `puiw_get_show_coupons_description_at_totals`

```php
/**
 * Filter related to puiw get show coupons description at totals.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1891)
 */
function puiw_puiw_get_show_coupons_description_at_totals($arg1, $arg2) {
    // Modify the output for puiw get show coupons description at totals.
    return $arg1;
}
add_filter('puiw_get_show_coupons_description_at_totals', 'puiw_puiw_get_show_coupons_description_at_totals', 10, 2);
```

#### `puiw_get_show_coupons_discount_at_totals`

```php
/**
 * Filter related to puiw get show coupons discount at totals.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1907)
 */
function puiw_puiw_get_show_coupons_discount_at_totals($arg1, $arg2) {
    // Modify the output for puiw get show coupons discount at totals.
    return $arg1;
}
add_filter('puiw_get_show_coupons_discount_at_totals', 'puiw_puiw_get_show_coupons_discount_at_totals', 10, 2);
```

#### `puiw_get_show_coupons_amount_at_totals`

```php
/**
 * Filter related to puiw get show coupons amount at totals.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1923)
 */
function puiw_puiw_get_show_coupons_amount_at_totals($arg1, $arg2) {
    // Modify the output for puiw get show coupons amount at totals.
    return $arg1;
}
add_filter('puiw_get_show_coupons_amount_at_totals', 'puiw_puiw_get_show_coupons_amount_at_totals', 10, 2);
```

#### `puiw_get_show_discount_calc`

```php
/**
 * Filter related to puiw get show discount calc.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1939)
 */
function puiw_puiw_get_show_discount_calc($arg1, $arg2) {
    // Modify the output for puiw get show discount calc.
    return $arg1;
}
add_filter('puiw_get_show_discount_calc', 'puiw_puiw_get_show_discount_calc', 10, 2);
```

#### `puiw_get_show_discount_display`

```php
/**
 * Filter related to puiw get show discount display.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1955)
 */
function puiw_puiw_get_show_discount_display($arg1, $arg2) {
    // Modify the output for puiw get show discount display.
    return $arg1;
}
add_filter('puiw_get_show_discount_display', 'puiw_puiw_get_show_discount_display', 10, 2);
```

#### `puiw_get_woosb_show_bundles`

```php
/**
 * Filter related to puiw get woosb show bundles.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2035)
 */
function puiw_puiw_get_woosb_show_bundles($arg1, $arg2) {
    // Modify the output for puiw get woosb show bundles.
    return $arg1;
}
add_filter('puiw_get_woosb_show_bundles', 'puiw_puiw_get_woosb_show_bundles', 10, 2);
```

#### `puiw_get_woosb_show_bundles_subtitle`

```php
/**
 * Filter related to puiw get woosb show bundles subtitle.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2051)
 */
function puiw_puiw_get_woosb_show_bundles_subtitle($arg1, $arg2) {
    // Modify the output for puiw get woosb show bundles subtitle.
    return $arg1;
}
add_filter('puiw_get_woosb_show_bundles_subtitle', 'puiw_puiw_get_woosb_show_bundles_subtitle', 10, 2);
```

#### `puiw_get_woosb_show_bundled_subtitle`

```php
/**
 * Filter related to puiw get woosb show bundled subtitle.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2083)
 */
function puiw_puiw_get_woosb_show_bundled_subtitle($arg1, $arg2) {
    // Modify the output for puiw get woosb show bundled subtitle.
    return $arg1;
}
add_filter('puiw_get_woosb_show_bundled_subtitle', 'puiw_puiw_get_woosb_show_bundled_subtitle', 10, 2);
```

#### `puiw_get_woosb_show_bundled_hierarchy`

```php
/**
 * Filter related to puiw get woosb show bundled hierarchy.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2099)
 */
function puiw_puiw_get_woosb_show_bundled_hierarchy($arg1, $arg2) {
    // Modify the output for puiw get woosb show bundled hierarchy.
    return $arg1;
}
add_filter('puiw_get_woosb_show_bundled_hierarchy', 'puiw_puiw_get_woosb_show_bundled_hierarchy', 10, 2);
```

#### `puiw_get_woosb_bundled_subtitle_prefix`

```php
/**
 * Filter related to puiw get woosb bundled subtitle prefix.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2115)
 */
function puiw_puiw_get_woosb_bundled_subtitle_prefix($arg1, $arg2) {
    // Modify the output for puiw get woosb bundled subtitle prefix.
    return $arg1;
}
add_filter('puiw_get_woosb_bundled_subtitle_prefix', 'puiw_puiw_get_woosb_bundled_subtitle_prefix', 10, 2);
```

#### `puiw_get_woosb_bundles_subtitle_prefix`

```php
/**
 * Filter related to puiw get woosb bundles subtitle prefix.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2131)
 */
function puiw_puiw_get_woosb_bundles_subtitle_prefix($arg1, $arg2) {
    // Modify the output for puiw get woosb bundles subtitle prefix.
    return $arg1;
}
add_filter('puiw_get_woosb_bundles_subtitle_prefix', 'puiw_puiw_get_woosb_bundles_subtitle_prefix', 10, 2);
```

#### `puiw_get_items_sorting`

```php
/**
 * Filter related to puiw get items sorting.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2147)
 */
function puiw_puiw_get_items_sorting($arg1, $arg2) {
    // Modify the output for puiw get items sorting.
    return $arg1;
}
add_filter('puiw_get_items_sorting', 'puiw_puiw_get_items_sorting', 10, 2);
```

#### `puiw_get_default_dynamic_params`

```php
/**
 * Filter related to puiw get default dynamic params.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L294)
 */
function puiw_puiw_get_default_dynamic_params($arg1, $arg2) {
    // Modify the output for puiw get default dynamic params.
    return $arg1;
}
add_filter('puiw_get_default_dynamic_params', 'puiw_puiw_get_default_dynamic_params', 10, 2);
```

#### `puiw_get_template_dir_url`

```php
/**
 * Filter related to puiw get template dir url.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1671)
 */
function puiw_puiw_get_template_dir_url($arg1, $arg2) {
    // Modify the output for puiw get template dir url.
    return $arg1;
}
add_filter('puiw_get_template_dir_url', 'puiw_puiw_get_template_dir_url', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_generate_pdf_page_size`

```php
/**
 * Filter related to puiw generate pdf page size.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L958)
 */
function puiw_puiw_generate_pdf_page_size($arg1, $arg2) {
    // Modify the output for puiw generate pdf page size.
    return $arg1;
}
add_filter('puiw_generate_pdf_page_size', 'puiw_puiw_generate_pdf_page_size', 10, 2);
```

#### `puiw_create_pdf_Mpdf_options`

```php
/**
 * Filter related to puiw create pdf Mpdf options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L969)
 */
function puiw_puiw_create_pdf_Mpdf_options($arg1, $arg2) {
    // Modify the output for puiw create pdf Mpdf options.
    return $arg1;
}
add_filter('puiw_create_pdf_Mpdf_options', 'puiw_puiw_create_pdf_Mpdf_options', 10, 2);
```

#### `puiw_generate_pdf_title_of_pdf`

```php
/**
 * Filter related to puiw generate pdf title of pdf.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1171)
 */
function puiw_puiw_generate_pdf_title_of_pdf($arg1, $arg2) {
    // Modify the output for puiw generate pdf title of pdf.
    return $arg1;
}
add_filter('puiw_generate_pdf_title_of_pdf', 'puiw_puiw_generate_pdf_title_of_pdf', 10, 2);
```

#### `puiw_generate_pdf_watermark_img`

```php
/**
 * Filter related to puiw generate pdf watermark img.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1009)
 */
function puiw_puiw_generate_pdf_watermark_img($arg1, $arg2) {
    // Modify the output for puiw generate pdf watermark img.
    return $arg1;
}
add_filter('puiw_generate_pdf_watermark_img', 'puiw_puiw_generate_pdf_watermark_img', 10, 2);
```

#### `puiw_generate_pdf_watermark_alpha`

```php
/**
 * Filter related to puiw generate pdf watermark alpha.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1010)
 */
function puiw_puiw_generate_pdf_watermark_alpha($arg1, $arg2) {
    // Modify the output for puiw generate pdf watermark alpha.
    return $arg1;
}
add_filter('puiw_generate_pdf_watermark_alpha', 'puiw_puiw_generate_pdf_watermark_alpha', 10, 2);
```

#### `puiw_generate_pdf_watermark_size`

```php
/**
 * Filter related to puiw generate pdf watermark size.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1011)
 */
function puiw_puiw_generate_pdf_watermark_size($arg1, $arg2) {
    // Modify the output for puiw generate pdf watermark size.
    return $arg1;
}
add_filter('puiw_generate_pdf_watermark_size', 'puiw_puiw_generate_pdf_watermark_size', 10, 2);
```

#### `puiw_generate_pdf_watermark_position`

```php
/**
 * Filter related to puiw generate pdf watermark position.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1012)
 */
function puiw_puiw_generate_pdf_watermark_position($arg1, $arg2) {
    // Modify the output for puiw generate pdf watermark position.
    return $arg1;
}
add_filter('puiw_generate_pdf_watermark_position', 'puiw_puiw_generate_pdf_watermark_position', 10, 2);
```

#### `puiw_generate_pdf_watermark_show`

```php
/**
 * Filter related to puiw generate pdf watermark show.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1014)
 */
function puiw_puiw_generate_pdf_watermark_show($arg1, $arg2) {
    // Modify the output for puiw generate pdf watermark show.
    return $arg1;
}
add_filter('puiw_generate_pdf_watermark_show', 'puiw_puiw_generate_pdf_watermark_show', 10, 2);
```

#### `puiw_get_export_pdf_name`

```php
/**
 * Filter related to puiw get export pdf name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1200)
 */
function puiw_puiw_get_export_pdf_name($arg1, $arg2) {
    // Modify the output for puiw get export pdf name.
    return $arg1;
}
add_filter('puiw_get_export_pdf_name', 'puiw_puiw_get_export_pdf_name', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_path`

```php
/**
 * Filter related to puiw get default mail pdf temp path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1205)
 */
function puiw_puiw_get_default_mail_pdf_temp_path($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp path.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_path', 'puiw_puiw_get_default_mail_pdf_temp_path', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_name`

```php
/**
 * Filter related to puiw get default mail pdf temp name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1206)
 */
function puiw_puiw_get_default_mail_pdf_temp_name($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp name.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_name', 'puiw_puiw_get_default_mail_pdf_temp_name', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_create_slips_pdf_Mpdf_options`

```php
/**
 * Filter related to puiw create slips pdf Mpdf options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1145)
 */
function puiw_puiw_create_slips_pdf_Mpdf_options($arg1, $arg2) {
    // Modify the output for puiw create slips pdf Mpdf options.
    return $arg1;
}
add_filter('puiw_create_slips_pdf_Mpdf_options', 'puiw_puiw_create_slips_pdf_Mpdf_options', 10, 2);
```

#### `puiw_generate_pdf_title_of_pdf`

```php
/**
 * Filter related to puiw generate pdf title of pdf.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1171)
 */
function puiw_puiw_generate_pdf_title_of_pdf($arg1, $arg2) {
    // Modify the output for puiw generate pdf title of pdf.
    return $arg1;
}
add_filter('puiw_generate_pdf_title_of_pdf', 'puiw_puiw_generate_pdf_title_of_pdf', 10, 2);
```

#### `puiw_get_export_pdf_name`

```php
/**
 * Filter related to puiw get export pdf name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1200)
 */
function puiw_puiw_get_export_pdf_name($arg1, $arg2) {
    // Modify the output for puiw get export pdf name.
    return $arg1;
}
add_filter('puiw_get_export_pdf_name', 'puiw_puiw_get_export_pdf_name', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_path`

```php
/**
 * Filter related to puiw get default mail pdf temp path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1205)
 */
function puiw_puiw_get_default_mail_pdf_temp_path($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp path.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_path', 'puiw_puiw_get_default_mail_pdf_temp_path', 10, 2);
```

#### `puiw_get_default_mail_pdf_temp_name`

```php
/**
 * Filter related to puiw get default mail pdf temp name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1206)
 */
function puiw_puiw_get_default_mail_pdf_temp_name($arg1, $arg2) {
    // Modify the output for puiw get default mail pdf temp name.
    return $arg1;
}
add_filter('puiw_get_default_mail_pdf_temp_name', 'puiw_puiw_get_default_mail_pdf_temp_name', 10, 2);
```

#### `puiw_printslips_create_html_options`

```php
/**
 * Filter related to puiw printslips create html options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1222)
 */
function puiw_puiw_printslips_create_html_options($arg1, $arg2) {
    // Modify the output for puiw printslips create html options.
    return $arg1;
}
add_filter('puiw_printslips_create_html_options', 'puiw_puiw_printslips_create_html_options', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_get_template_dir_url`

```php
/**
 * Filter related to puiw get template dir url.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1671)
 */
function puiw_puiw_get_template_dir_url($arg1, $arg2) {
    // Modify the output for puiw get template dir url.
    return $arg1;
}
add_filter('puiw_get_template_dir_url', 'puiw_puiw_get_template_dir_url', 10, 2);
```

#### `puiw_printslips_HTML_body`

```php
/**
 * Filter related to puiw printslips HTML body.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1297)
 */
function puiw_puiw_printslips_HTML_body($arg1, $arg2) {
    // Modify the output for puiw printslips HTML body.
    return $arg1;
}
add_filter('puiw_printslips_HTML_body', 'puiw_puiw_printslips_HTML_body', 10, 2);
```

#### `puiw_printslips_HTML_extrahead`

```php
/**
 * Filter related to puiw printslips HTML extrahead.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1298)
 */
function puiw_puiw_printslips_HTML_extrahead($arg1, $arg2) {
    // Modify the output for puiw printslips HTML extrahead.
    return $arg1;
}
add_filter('puiw_printslips_HTML_extrahead', 'puiw_puiw_printslips_HTML_extrahead', 10, 2);
```

#### `puiw_printslips_HTML_title`

```php
/**
 * Filter related to puiw printslips HTML title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1299)
 */
function puiw_puiw_printslips_HTML_title($arg1, $arg2) {
    // Modify the output for puiw printslips HTML title.
    return $arg1;
}
add_filter('puiw_printslips_HTML_title', 'puiw_puiw_printslips_HTML_title', 10, 2);
```

#### `puiw_printslips_HTML_style`

```php
/**
 * Filter related to puiw printslips HTML style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1300)
 */
function puiw_puiw_printslips_HTML_style($arg1, $arg2) {
    // Modify the output for puiw printslips HTML style.
    return $arg1;
}
add_filter('puiw_printslips_HTML_style', 'puiw_puiw_printslips_HTML_style', 10, 2);
```

#### `puiw_printslips_create_html_total_weight`

```php
/**
 * Filter related to puiw printslips create html total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1375)
 */
function puiw_puiw_printslips_create_html_total_weight($arg1, $arg2) {
    // Modify the output for puiw printslips create html total weight.
    return $arg1;
}
add_filter('puiw_printslips_create_html_total_weight', 'puiw_puiw_printslips_create_html_total_weight', 10, 2);
```

#### `puiw_printslips_create_html_item_row_metas`

```php
/**
 * Filter related to puiw printslips create html item row metas.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1382)
 */
function puiw_puiw_printslips_create_html_item_row_metas($arg1, $arg2) {
    // Modify the output for puiw printslips create html item row metas.
    return $arg1;
}
add_filter('puiw_printslips_create_html_item_row_metas', 'puiw_puiw_printslips_create_html_item_row_metas', 10, 2);
```

#### `puiw_printslips_create_html_options_{$key}_value`

```php
/**
 * Filter related to puiw printslips create html options {$key} value.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1396)
 */
function puiw_puiw_printslips_create_html_options_{$key}_value($arg1, $arg2) {
    // Modify the output for puiw printslips create html options {$key} value.
    return $arg1;
}
add_filter('puiw_printslips_create_html_options_{$key}_value', 'puiw_puiw_printslips_create_html_options_{$key}_value', 10, 2);
```

#### `puiw_printslips_return_html_minfied`

```php
/**
 * Filter related to puiw printslips return html minfied.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1406)
 */
function puiw_puiw_printslips_return_html_minfied($arg1, $arg2) {
    // Modify the output for puiw printslips return html minfied.
    return $arg1;
}
add_filter('puiw_printslips_return_html_minfied', 'puiw_puiw_printslips_return_html_minfied', 10, 2);
```

#### `puiw_printslips_return_html`

```php
/**
 * Filter related to puiw printslips return html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1412)
 */
function puiw_puiw_printslips_return_html($arg1, $arg2) {
    // Modify the output for puiw printslips return html.
    return $arg1;
}
add_filter('puiw_printslips_return_html', 'puiw_puiw_printslips_return_html', 10, 2);
```

#### `puiw_printinventory_create_html_options`

```php
/**
 * Filter related to puiw printinventory create html options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1426)
 */
function puiw_puiw_printinventory_create_html_options($arg1, $arg2) {
    // Modify the output for puiw printinventory create html options.
    return $arg1;
}
add_filter('puiw_printinventory_create_html_options', 'puiw_puiw_printinventory_create_html_options', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_get_template_dir_url`

```php
/**
 * Filter related to puiw get template dir url.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1671)
 */
function puiw_puiw_get_template_dir_url($arg1, $arg2) {
    // Modify the output for puiw get template dir url.
    return $arg1;
}
add_filter('puiw_get_template_dir_url', 'puiw_puiw_get_template_dir_url', 10, 2);
```

#### `puiw_printinventory_HTML_body`

```php
/**
 * Filter related to puiw printinventory HTML body.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1472)
 */
function puiw_puiw_printinventory_HTML_body($arg1, $arg2) {
    // Modify the output for puiw printinventory HTML body.
    return $arg1;
}
add_filter('puiw_printinventory_HTML_body', 'puiw_puiw_printinventory_HTML_body', 10, 2);
```

#### `puiw_printinventory_HTML_extrahead`

```php
/**
 * Filter related to puiw printinventory HTML extrahead.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1473)
 */
function puiw_puiw_printinventory_HTML_extrahead($arg1, $arg2) {
    // Modify the output for puiw printinventory HTML extrahead.
    return $arg1;
}
add_filter('puiw_printinventory_HTML_extrahead', 'puiw_puiw_printinventory_HTML_extrahead', 10, 2);
```

#### `puiw_printinventory_HTML_title`

```php
/**
 * Filter related to puiw printinventory HTML title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1474)
 */
function puiw_puiw_printinventory_HTML_title($arg1, $arg2) {
    // Modify the output for puiw printinventory HTML title.
    return $arg1;
}
add_filter('puiw_printinventory_HTML_title', 'puiw_puiw_printinventory_HTML_title', 10, 2);
```

#### `puiw_printinventory_HTML_style`

```php
/**
 * Filter related to puiw printinventory HTML style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1475)
 */
function puiw_puiw_printinventory_HTML_style($arg1, $arg2) {
    // Modify the output for puiw printinventory HTML style.
    return $arg1;
}
add_filter('puiw_printinventory_HTML_style', 'puiw_puiw_printinventory_HTML_style', 10, 2);
```

#### `puiw_printinventory_create_html_total_weight`

```php
/**
 * Filter related to puiw printinventory create html total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1555)
 */
function puiw_puiw_printinventory_create_html_total_weight($arg1, $arg2) {
    // Modify the output for puiw printinventory create html total weight.
    return $arg1;
}
add_filter('puiw_printinventory_create_html_total_weight', 'puiw_puiw_printinventory_create_html_total_weight', 10, 2);
```

#### `puiw_printinventory_create_html_item_row_metas`

```php
/**
 * Filter related to puiw printinventory create html item row metas.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1562)
 */
function puiw_puiw_printinventory_create_html_item_row_metas($arg1, $arg2) {
    // Modify the output for puiw printinventory create html item row metas.
    return $arg1;
}
add_filter('puiw_printinventory_create_html_item_row_metas', 'puiw_puiw_printinventory_create_html_item_row_metas', 10, 2);
```

#### `puiw_printinventory_create_html_options_{$key}_value`

```php
/**
 * Filter related to puiw printinventory create html options {$key} value.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1576)
 */
function puiw_puiw_printinventory_create_html_options_{$key}_value($arg1, $arg2) {
    // Modify the output for puiw printinventory create html options {$key} value.
    return $arg1;
}
add_filter('puiw_printinventory_create_html_options_{$key}_value', 'puiw_puiw_printinventory_create_html_options_{$key}_value', 10, 2);
```

#### `puiw_printinventory_return_html_minfied`

```php
/**
 * Filter related to puiw printinventory return html minfied.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1584)
 */
function puiw_puiw_printinventory_return_html_minfied($arg1, $arg2) {
    // Modify the output for puiw printinventory return html minfied.
    return $arg1;
}
add_filter('puiw_printinventory_return_html_minfied', 'puiw_puiw_printinventory_return_html_minfied', 10, 2);
```

#### `puiw_printinventory_return_html`

```php
/**
 * Filter related to puiw printinventory return html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1589)
 */
function puiw_puiw_printinventory_return_html($arg1, $arg2) {
    // Modify the output for puiw printinventory return html.
    return $arg1;
}
add_filter('puiw_printinventory_return_html', 'puiw_puiw_printinventory_return_html', 10, 2);
```

#### `puiw_get_template_dir_path`

```php
/**
 * Filter related to puiw get template dir path.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1666)
 */
function puiw_puiw_get_template_dir_path($arg1, $arg2) {
    // Modify the output for puiw get template dir path.
    return $arg1;
}
add_filter('puiw_get_template_dir_path', 'puiw_puiw_get_template_dir_path', 10, 2);
```

#### `puiw_get_template_dir_url`

```php
/**
 * Filter related to puiw get template dir url.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1671)
 */
function puiw_puiw_get_template_dir_url($arg1, $arg2) {
    // Modify the output for puiw get template dir url.
    return $arg1;
}
add_filter('puiw_get_template_dir_url', 'puiw_puiw_get_template_dir_url', 10, 2);
```

#### `puiw_return_pdf_total_prices_as_single_price`

```php
/**
 * Filter related to puiw return pdf total prices as single price.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1894)
 */
function puiw_puiw_return_pdf_total_prices_as_single_price($arg1, $arg2) {
    // Modify the output for puiw return pdf total prices as single price.
    return $arg1;
}
add_filter('puiw_return_pdf_total_prices_as_single_price', 'puiw_puiw_return_pdf_total_prices_as_single_price', 10, 2);
```

#### `puiw_parse_pdf_template`

```php
/**
 * Filter related to puiw parse pdf template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L2161)
 */
function puiw_puiw_parse_pdf_template($arg1, $arg2) {
    // Modify the output for puiw parse pdf template.
    return $arg1;
}
add_filter('puiw_parse_pdf_template', 'puiw_puiw_parse_pdf_template', 10, 2);
```

#### `puiw_debug_enabled`

```php
/**
 * Filter related to puiw debug enabled.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L53)
 */
function puiw_puiw_debug_enabled($arg1, $arg2) {
    // Modify the output for puiw debug enabled.
    return $arg1;
}
add_filter('puiw_debug_enabled', 'puiw_puiw_debug_enabled', 10, 2);
```

#### `woocommerce_get_sections_`

```php
/**
 * Filter related to woocommerce get sections .
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L78)
 */
function puiw_woocommerce_get_sections_($arg1, $arg2) {
    // Modify the output for woocommerce get sections .
    return $arg1;
}
add_filter('woocommerce_get_sections_', 'puiw_woocommerce_get_sections_', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_{$current_section}`

```php
/**
 * Filter related to puiw setting section {$current section}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1293)
 */
function puiw_puiw_setting_section_{$current_section}($arg1, $arg2) {
    // Modify the output for puiw setting section {$current section}.
    return $arg1;
}
add_filter('puiw_setting_section_{$current_section}', 'puiw_puiw_setting_section_{$current_section}', 10, 2);
```

#### `puiw_setting_section_default`

```php
/**
 * Filter related to puiw setting section default.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1384)
 */
function puiw_puiw_setting_section_default($arg1, $arg2) {
    // Modify the output for puiw setting section default.
    return $arg1;
}
add_filter('puiw_setting_section_default', 'puiw_puiw_setting_section_default', 10, 2);
```

#### `woocommerce_get_settings_{$this->id}`

```php
/**
 * Filter related to woocommerce get settings {$this->id}.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1470)
 */
function puiw_woocommerce_get_settings_{$this->id}($arg1, $arg2) {
    // Modify the output for woocommerce get settings {$this->id}.
    return $arg1;
}
add_filter('woocommerce_get_settings_{$this->id}', 'puiw_woocommerce_get_settings_{$this->id}', 10, 2);
```

#### `puiw_debug_list_items`

```php
/**
 * Filter related to puiw debug list items.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1610)
 */
function puiw_puiw_debug_list_items($arg1, $arg2) {
    // Modify the output for puiw debug list items.
    return $arg1;
}
add_filter('puiw_debug_list_items', 'puiw_puiw_debug_list_items', 10, 2);
```

#### `puiw_section_debug_html`

```php
/**
 * Filter related to puiw section debug html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1637)
 */
function puiw_puiw_section_debug_html($arg1, $arg2) {
    // Modify the output for puiw section debug html.
    return $arg1;
}
add_filter('puiw_section_debug_html', 'puiw_puiw_section_debug_html', 10, 2);
```

#### `puiw_section_color_html`

```php
/**
 * Filter related to puiw section color html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1673)
 */
function puiw_puiw_section_color_html($arg1, $arg2) {
    // Modify the output for puiw section color html.
    return $arg1;
}
add_filter('puiw_section_color_html', 'puiw_puiw_section_color_html', 10, 2);
```

#### `puiw_section_migrate_backup_html`

```php
/**
 * Filter related to puiw section migrate backup html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-setting.php#L1698)
 */
function puiw_puiw_section_migrate_backup_html($arg1, $arg2) {
    // Modify the output for puiw section migrate backup html.
    return $arg1;
}
add_filter('puiw_section_migrate_backup_html', 'puiw_puiw_section_migrate_backup_html', 10, 2);
```


### Product Related

#### `pepro_one_page_purchase_categories_args`

```php
/**
 * Filter related to pepro one page purchase categories args.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L2225)
 */
function puiw_pepro_one_page_purchase_categories_args($arg1, $arg2) {
    // Modify the output for pepro one page purchase categories args.
    return $arg1;
}
add_filter('pepro_one_page_purchase_categories_args', 'puiw_pepro_one_page_purchase_categories_args', 10, 2);
```

#### `pepro_one_page_purchase_prodcuts_args`

```php
/**
 * Filter related to pepro one page purchase prodcuts args.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L2232)
 */
function puiw_pepro_one_page_purchase_prodcuts_args($arg1, $arg2) {
    // Modify the output for pepro one page purchase prodcuts args.
    return $arg1;
}
add_filter('pepro_one_page_purchase_prodcuts_args', 'puiw_pepro_one_page_purchase_prodcuts_args', 10, 2);
```

#### `pepro_one_page_purchase_prodcuts_date_format`

```php
/**
 * Filter related to pepro one page purchase prodcuts date format.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L2244)
 */
function puiw_pepro_one_page_purchase_prodcuts_date_format($arg1, $arg2) {
    // Modify the output for pepro one page purchase prodcuts date format.
    return $arg1;
}
add_filter('pepro_one_page_purchase_prodcuts_date_format', 'puiw_pepro_one_page_purchase_prodcuts_date_format', 10, 2);
```

#### `puiw_get_product_weight`

```php
/**
 * Filter related to puiw get product weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L25)
 */
function puiw_puiw_get_product_weight($arg1, $arg2) {
    // Modify the output for puiw get product weight.
    return $arg1;
}
add_filter('puiw_get_product_weight', 'puiw_puiw_get_product_weight', 10, 2);
```

#### `puiw_get_product_dimension`

```php
/**
 * Filter related to puiw get product dimension.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L54)
 */
function puiw_puiw_get_product_dimension($arg1, $arg2) {
    // Modify the output for puiw get product dimension.
    return $arg1;
}
add_filter('puiw_get_product_dimension', 'puiw_puiw_get_product_dimension', 10, 2);
```

#### `puiw_get_show_product_sku_inventory`

```php
/**
 * Filter related to puiw get show product sku inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1297)
 */
function puiw_puiw_get_show_product_sku_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product sku inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_sku_inventory', 'puiw_puiw_get_show_product_sku_inventory', 10, 2);
```

#### `puiw_get_show_product_sku2_inventory`

```php
/**
 * Filter related to puiw get show product sku2 inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1313)
 */
function puiw_puiw_get_show_product_sku2_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product sku2 inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_sku2_inventory', 'puiw_puiw_get_show_product_sku2_inventory', 10, 2);
```

#### `puiw_get_show_product_weight_in_inventory`

```php
/**
 * Filter related to puiw get show product weight in inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1330)
 */
function puiw_puiw_get_show_product_weight_in_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product weight in inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_weight_in_inventory', 'puiw_puiw_get_show_product_weight_in_inventory', 10, 2);
```

#### `puiw_get_show_product_total_weight_in_inventory`

```php
/**
 * Filter related to puiw get show product total weight in inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1346)
 */
function puiw_puiw_get_show_product_total_weight_in_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product total weight in inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_total_weight_in_inventory', 'puiw_puiw_get_show_product_total_weight_in_inventory', 10, 2);
```

#### `puiw_get_show_product_dimensions_in_inventory`

```php
/**
 * Filter related to puiw get show product dimensions in inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1362)
 */
function puiw_puiw_get_show_product_dimensions_in_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product dimensions in inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_dimensions_in_inventory', 'puiw_puiw_get_show_product_dimensions_in_inventory', 10, 2);
```

#### `puiw_get_show_product_tax`

```php
/**
 * Filter related to puiw get show product tax.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1394)
 */
function puiw_puiw_get_show_product_tax($arg1, $arg2) {
    // Modify the output for puiw get show product tax.
    return $arg1;
}
add_filter('puiw_get_show_product_tax', 'puiw_puiw_get_show_product_tax', 10, 2);
```

#### `puiw_get_show_product_quantity_in_inventory`

```php
/**
 * Filter related to puiw get show product quantity in inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1410)
 */
function puiw_puiw_get_show_product_quantity_in_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product quantity in inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_quantity_in_inventory', 'puiw_puiw_get_show_product_quantity_in_inventory', 10, 2);
```

#### `puiw_get_show_product_note_in_inventory`

```php
/**
 * Filter related to puiw get show product note in inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1426)
 */
function puiw_puiw_get_show_product_note_in_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product note in inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_note_in_inventory', 'puiw_puiw_get_show_product_note_in_inventory', 10, 2);
```

#### `puiw_get_show_product_image_inventory`

```php
/**
 * Filter related to puiw get show product image inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1442)
 */
function puiw_puiw_get_show_product_image_inventory($arg1, $arg2) {
    // Modify the output for puiw get show product image inventory.
    return $arg1;
}
add_filter('puiw_get_show_product_image_inventory', 'puiw_puiw_get_show_product_image_inventory', 10, 2);
```

#### `puiw_get_show_purchase_complete_date`

```php
/**
 * Filter related to puiw get show purchase complete date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1666)
 */
function puiw_puiw_get_show_purchase_complete_date($arg1, $arg2) {
    // Modify the output for puiw get show purchase complete date.
    return $arg1;
}
add_filter('puiw_get_show_purchase_complete_date', 'puiw_puiw_get_show_purchase_complete_date', 10, 2);
```

#### `puiw_get_show_product_image`

```php
/**
 * Filter related to puiw get show product image.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1698)
 */
function puiw_puiw_get_show_product_image($arg1, $arg2) {
    // Modify the output for puiw get show product image.
    return $arg1;
}
add_filter('puiw_get_show_product_image', 'puiw_puiw_get_show_product_image', 10, 2);
```

#### `puiw_get_show_product_purchase_note`

```php
/**
 * Filter related to puiw get show product purchase note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1714)
 */
function puiw_puiw_get_show_product_purchase_note($arg1, $arg2) {
    // Modify the output for puiw get show product purchase note.
    return $arg1;
}
add_filter('puiw_get_show_product_purchase_note', 'puiw_puiw_get_show_product_purchase_note', 10, 2);
```

#### `puiw_get_show_product_weight`

```php
/**
 * Filter related to puiw get show product weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1971)
 */
function puiw_puiw_get_show_product_weight($arg1, $arg2) {
    // Modify the output for puiw get show product weight.
    return $arg1;
}
add_filter('puiw_get_show_product_weight', 'puiw_puiw_get_show_product_weight', 10, 2);
```

#### `puiw_get_show_product_dimensions`

```php
/**
 * Filter related to puiw get show product dimensions.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1987)
 */
function puiw_puiw_get_show_product_dimensions($arg1, $arg2) {
    // Modify the output for puiw get show product dimensions.
    return $arg1;
}
add_filter('puiw_get_show_product_dimensions', 'puiw_puiw_get_show_product_dimensions', 10, 2);
```

#### `puiw_get_show_product_sku`

```php
/**
 * Filter related to puiw get show product sku.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2003)
 */
function puiw_puiw_get_show_product_sku($arg1, $arg2) {
    // Modify the output for puiw get show product sku.
    return $arg1;
}
add_filter('puiw_get_show_product_sku', 'puiw_puiw_get_show_product_sku', 10, 2);
```

#### `puiw_get_show_product_sku2`

```php
/**
 * Filter related to puiw get show product sku2.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2019)
 */
function puiw_puiw_get_show_product_sku2($arg1, $arg2) {
    // Modify the output for puiw get show product sku2.
    return $arg1;
}
add_filter('puiw_get_show_product_sku2', 'puiw_puiw_get_show_product_sku2', 10, 2);
```

#### `puiw_get_woosb_show_bundled_products`

```php
/**
 * Filter related to puiw get woosb show bundled products.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L2067)
 */
function puiw_puiw_get_woosb_show_bundled_products($arg1, $arg2) {
    // Modify the output for puiw get woosb show bundled products.
    return $arg1;
}
add_filter('puiw_get_woosb_show_bundled_products', 'puiw_puiw_get_woosb_show_bundled_products', 10, 2);
```


### Invoice Related

#### `puiw_email_invoice_customer_subject`

```php
/**
 * Filter related to puiw email invoice customer subject.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L333)
 */
function puiw_puiw_email_invoice_customer_subject($arg1, $arg2) {
    // Modify the output for puiw email invoice customer subject.
    return $arg1;
}
add_filter('puiw_email_invoice_customer_subject', 'puiw_puiw_email_invoice_customer_subject', 10, 2);
```

#### `pepro_ultimate_invoice_orders_action`

```php
/**
 * Filter related to pepro ultimate invoice orders action.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L1456)
 */
function puiw_pepro_ultimate_invoice_orders_action($arg1, $arg2) {
    // Modify the output for pepro ultimate invoice orders action.
    return $arg1;
}
add_filter('pepro_ultimate_invoice_orders_action', 'puiw_pepro_ultimate_invoice_orders_action', 10, 2);
```

#### `pepro_ultimate_invoice_default_options`

```php
/**
 * Filter related to pepro ultimate invoice default options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L1714)
 */
function puiw_pepro_ultimate_invoice_default_options($arg1, $arg2) {
    // Modify the output for pepro ultimate invoice default options.
    return $arg1;
}
add_filter('pepro_ultimate_invoice_default_options', 'puiw_pepro_ultimate_invoice_default_options', 10, 2);
```

#### `pepro_ultimate_invoice_orders_column_data`

```php
/**
 * Filter related to pepro ultimate invoice orders column data.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-column.php#L144)
 */
function puiw_pepro_ultimate_invoice_orders_column_data($arg1, $arg2) {
    // Modify the output for pepro ultimate invoice orders column data.
    return $arg1;
}
add_filter('pepro_ultimate_invoice_orders_column_data', 'puiw_pepro_ultimate_invoice_orders_column_data', 10, 2);
```

#### `puiw_get_invoice_title`

```php
/**
 * Filter related to puiw get invoice title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L150)
 */
function puiw_puiw_get_invoice_title($arg1, $arg2) {
    // Modify the output for puiw get invoice title.
    return $arg1;
}
add_filter('puiw_get_invoice_title', 'puiw_puiw_get_invoice_title', 10, 2);
```

#### `puiw_get_send_invoices_via_email`

```php
/**
 * Filter related to puiw get send invoices via email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L459)
 */
function puiw_puiw_get_send_invoices_via_email($arg1, $arg2) {
    // Modify the output for puiw get send invoices via email.
    return $arg1;
}
add_filter('puiw_get_send_invoices_via_email', 'puiw_puiw_get_send_invoices_via_email', 10, 2);
```

#### `puiw_get_send_invoices_via_email_opt`

```php
/**
 * Filter related to puiw get send invoices via email opt.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L475)
 */
function puiw_puiw_get_send_invoices_via_email_opt($arg1, $arg2) {
    // Modify the output for puiw get send invoices via email opt.
    return $arg1;
}
add_filter('puiw_get_send_invoices_via_email_opt', 'puiw_puiw_get_send_invoices_via_email_opt', 10, 2);
```

#### `puiw_get_send_invoices_via_email_admin`

```php
/**
 * Filter related to puiw get send invoices via email admin.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L491)
 */
function puiw_puiw_get_send_invoices_via_email_admin($arg1, $arg2) {
    // Modify the output for puiw get send invoices via email admin.
    return $arg1;
}
add_filter('puiw_get_send_invoices_via_email_admin', 'puiw_puiw_get_send_invoices_via_email_admin', 10, 2);
```

#### `puiw_get_send_invoices_via_email_opt_admin`

```php
/**
 * Filter related to puiw get send invoices via email opt admin.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L507)
 */
function puiw_puiw_get_send_invoices_via_email_opt_admin($arg1, $arg2) {
    // Modify the output for puiw get send invoices via email opt admin.
    return $arg1;
}
add_filter('puiw_get_send_invoices_via_email_opt_admin', 'puiw_puiw_get_send_invoices_via_email_opt_admin', 10, 2);
```

#### `puiw_get_send_invoices_via_email_shpmngrs`

```php
/**
 * Filter related to puiw get send invoices via email shpmngrs.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L523)
 */
function puiw_puiw_get_send_invoices_via_email_shpmngrs($arg1, $arg2) {
    // Modify the output for puiw get send invoices via email shpmngrs.
    return $arg1;
}
add_filter('puiw_get_send_invoices_via_email_shpmngrs', 'puiw_puiw_get_send_invoices_via_email_shpmngrs', 10, 2);
```

#### `puiw_get_allow_users_use_invoices`

```php
/**
 * Filter related to puiw get allow users use invoices.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L539)
 */
function puiw_puiw_get_allow_users_use_invoices($arg1, $arg2) {
    // Modify the output for puiw get allow users use invoices.
    return $arg1;
}
add_filter('puiw_get_allow_users_use_invoices', 'puiw_puiw_get_allow_users_use_invoices', 10, 2);
```

#### `puiw_get_allow_users_have_invoices`

```php
/**
 * Filter related to puiw get allow users have invoices.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L555)
 */
function puiw_puiw_get_allow_users_have_invoices($arg1, $arg2) {
    // Modify the output for puiw get allow users have invoices.
    return $arg1;
}
add_filter('puiw_get_allow_users_have_invoices', 'puiw_puiw_get_allow_users_have_invoices', 10, 2);
```

#### `puiw_get_allow_guest_users_view_invoices`

```php
/**
 * Filter related to puiw get allow guest users view invoices.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L571)
 */
function puiw_puiw_get_allow_guest_users_view_invoices($arg1, $arg2) {
    // Modify the output for puiw get allow guest users view invoices.
    return $arg1;
}
add_filter('puiw_get_allow_guest_users_view_invoices', 'puiw_puiw_get_allow_guest_users_view_invoices', 10, 2);
```

#### `puiw_get_allow_users_use_invoices_criteria`

```php
/**
 * Filter related to puiw get allow users use invoices criteria.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L587)
 */
function puiw_puiw_get_allow_users_use_invoices_criteria($arg1, $arg2) {
    // Modify the output for puiw get allow users use invoices criteria.
    return $arg1;
}
add_filter('puiw_get_allow_users_use_invoices_criteria', 'puiw_puiw_get_allow_users_use_invoices_criteria', 10, 2);
```

#### `puiw_get_show_invoices_id_barcode`

```php
/**
 * Filter related to puiw get show invoices id barcode.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L603)
 */
function puiw_puiw_get_show_invoices_id_barcode($arg1, $arg2) {
    // Modify the output for puiw get show invoices id barcode.
    return $arg1;
}
add_filter('puiw_get_show_invoices_id_barcode', 'puiw_puiw_get_show_invoices_id_barcode', 10, 2);
```

#### `puiw_get_allow_preorder_invoice`

```php
/**
 * Filter related to puiw get allow preorder invoice.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L763)
 */
function puiw_puiw_get_allow_preorder_invoice($arg1, $arg2) {
    // Modify the output for puiw get allow preorder invoice.
    return $arg1;
}
add_filter('puiw_get_allow_preorder_invoice', 'puiw_puiw_get_allow_preorder_invoice', 10, 2);
```

#### `puiw_get_attach_pdf_invoices_to_mail`

```php
/**
 * Filter related to puiw get attach pdf invoices to mail.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L875)
 */
function puiw_puiw_get_attach_pdf_invoices_to_mail($arg1, $arg2) {
    // Modify the output for puiw get attach pdf invoices to mail.
    return $arg1;
}
add_filter('puiw_get_attach_pdf_invoices_to_mail', 'puiw_puiw_get_attach_pdf_invoices_to_mail', 10, 2);
```

#### `puiw_get_preinvoice_template`

```php
/**
 * Filter related to puiw get preinvoice template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1041)
 */
function puiw_puiw_get_preinvoice_template($arg1, $arg2) {
    // Modify the output for puiw get preinvoice template.
    return $arg1;
}
add_filter('puiw_get_preinvoice_template', 'puiw_puiw_get_preinvoice_template', 10, 2);
```

#### `puiw_get_preinvoice_theme_color`

```php
/**
 * Filter related to puiw get preinvoice theme color.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1057)
 */
function puiw_puiw_get_preinvoice_theme_color($arg1, $arg2) {
    // Modify the output for puiw get preinvoice theme color.
    return $arg1;
}
add_filter('puiw_get_preinvoice_theme_color', 'puiw_puiw_get_preinvoice_theme_color', 10, 2);
```

#### `puiw_get_preinvoice_theme_color2`

```php
/**
 * Filter related to puiw get preinvoice theme color2.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1073)
 */
function puiw_puiw_get_preinvoice_theme_color2($arg1, $arg2) {
    // Modify the output for puiw get preinvoice theme color2.
    return $arg1;
}
add_filter('puiw_get_preinvoice_theme_color2', 'puiw_puiw_get_preinvoice_theme_color2', 10, 2);
```

#### `puiw_get_preinvoice_theme_color3`

```php
/**
 * Filter related to puiw get preinvoice theme color3.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1089)
 */
function puiw_puiw_get_preinvoice_theme_color3($arg1, $arg2) {
    // Modify the output for puiw get preinvoice theme color3.
    return $arg1;
}
add_filter('puiw_get_preinvoice_theme_color3', 'puiw_puiw_get_preinvoice_theme_color3', 10, 2);
```

#### `puiw_get_invoice_prefix`

```php
/**
 * Filter related to puiw get invoice prefix.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1121)
 */
function puiw_puiw_get_invoice_prefix($arg1, $arg2) {
    // Modify the output for puiw get invoice prefix.
    return $arg1;
}
add_filter('puiw_get_invoice_prefix', 'puiw_puiw_get_invoice_prefix', 10, 2);
```

#### `puiw_get_invoice_suffix`

```php
/**
 * Filter related to puiw get invoice suffix.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1153)
 */
function puiw_puiw_get_invoice_suffix($arg1, $arg2) {
    // Modify the output for puiw get invoice suffix.
    return $arg1;
}
add_filter('puiw_get_invoice_suffix', 'puiw_puiw_get_invoice_suffix', 10, 2);
```

#### `puiw_get_invoice_start`

```php
/**
 * Filter related to puiw get invoice start.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1169)
 */
function puiw_puiw_get_invoice_start($arg1, $arg2) {
    // Modify the output for puiw get invoice start.
    return $arg1;
}
add_filter('puiw_get_invoice_start', 'puiw_puiw_get_invoice_start', 10, 2);
```

#### `puiw_get_invoices_footer`

```php
/**
 * Filter related to puiw get invoices footer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1265)
 */
function puiw_puiw_get_invoices_footer($arg1, $arg2) {
    // Modify the output for puiw get invoices footer.
    return $arg1;
}
add_filter('puiw_get_invoices_footer', 'puiw_puiw_get_invoices_footer', 10, 2);
```

#### `puiw_printinvoice_getinvoice_id`

```php
/**
 * Filter related to puiw printinvoice getinvoice id.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L204)
 */
function puiw_puiw_printinvoice_getinvoice_id($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice id.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_id', 'puiw_puiw_printinvoice_getinvoice_id', 10, 2);
```

#### `puiw_printinvoice_getinvoice_id_en`

```php
/**
 * Filter related to puiw printinvoice getinvoice id en.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L205)
 */
function puiw_puiw_printinvoice_getinvoice_id_en($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice id en.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_id_en', 'puiw_puiw_printinvoice_getinvoice_id_en', 10, 2);
```

#### `puiw_printinvoice_getinvoice_id_raw`

```php
/**
 * Filter related to puiw printinvoice getinvoice id raw.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L206)
 */
function puiw_puiw_printinvoice_getinvoice_id_raw($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice id raw.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_id_raw', 'puiw_puiw_printinvoice_getinvoice_id_raw', 10, 2);
```

#### `puiw_printinvoice_getinvoice_title`

```php
/**
 * Filter related to puiw printinvoice getinvoice title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L207)
 */
function puiw_puiw_printinvoice_getinvoice_title($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice title.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_title', 'puiw_puiw_printinvoice_getinvoice_title', 10, 2);
```

#### `puiw_printinvoice_getinvoice_payment_method`

```php
/**
 * Filter related to puiw printinvoice getinvoice payment method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L208)
 */
function puiw_puiw_printinvoice_getinvoice_payment_method($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice payment method.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_payment_method', 'puiw_puiw_printinvoice_getinvoice_payment_method', 10, 2);
```

#### `puiw_printinvoice_getinvoice_shipping_method`

```php
/**
 * Filter related to puiw printinvoice getinvoice shipping method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L223)
 */
function puiw_puiw_printinvoice_getinvoice_shipping_method($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice shipping method.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_shipping_method', 'puiw_puiw_printinvoice_getinvoice_shipping_method', 10, 2);
```

#### `puiw_printinvoice_getcustomer_email`

```php
/**
 * Filter related to puiw printinvoice getcustomer email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L210)
 */
function puiw_puiw_printinvoice_getcustomer_email($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer email.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_email', 'puiw_puiw_printinvoice_getcustomer_email', 10, 2);
```

#### `puiw_printinvoice_getcustomer_phone`

```php
/**
 * Filter related to puiw printinvoice getcustomer phone.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L211)
 */
function puiw_puiw_printinvoice_getcustomer_phone($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer phone.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_phone', 'puiw_puiw_printinvoice_getcustomer_phone', 10, 2);
```

#### `puiw_printinvoice_getcustomer_firstname`

```php
/**
 * Filter related to puiw printinvoice getcustomer firstname.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L212)
 */
function puiw_puiw_printinvoice_getcustomer_firstname($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer firstname.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_firstname', 'puiw_puiw_printinvoice_getcustomer_firstname', 10, 2);
```

#### `puiw_printinvoice_getcustomer_lastname`

```php
/**
 * Filter related to puiw printinvoice getcustomer lastname.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L213)
 */
function puiw_puiw_printinvoice_getcustomer_lastname($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer lastname.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_lastname', 'puiw_puiw_printinvoice_getcustomer_lastname', 10, 2);
```

#### `puiw_printinvoice_getcustomer_fullname`

```php
/**
 * Filter related to puiw printinvoice getcustomer fullname.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L214)
 */
function puiw_puiw_printinvoice_getcustomer_fullname($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer fullname.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_fullname', 'puiw_puiw_printinvoice_getcustomer_fullname', 10, 2);
```

#### `puiw_printinvoice_getcustomer_company`

```php
/**
 * Filter related to puiw printinvoice getcustomer company.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L215)
 */
function puiw_puiw_printinvoice_getcustomer_company($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer company.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_company', 'puiw_puiw_printinvoice_getcustomer_company', 10, 2);
```

#### `puiw_printinvoice_getcustomer_country`

```php
/**
 * Filter related to puiw printinvoice getcustomer country.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L216)
 */
function puiw_puiw_printinvoice_getcustomer_country($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer country.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_country', 'puiw_puiw_printinvoice_getcustomer_country', 10, 2);
```

#### `puiw_printinvoice_getcustomer_state`

```php
/**
 * Filter related to puiw printinvoice getcustomer state.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L217)
 */
function puiw_puiw_printinvoice_getcustomer_state($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer state.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_state', 'puiw_puiw_printinvoice_getcustomer_state', 10, 2);
```

#### `puiw_printinvoice_getcustomer_city`

```php
/**
 * Filter related to puiw printinvoice getcustomer city.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L218)
 */
function puiw_puiw_printinvoice_getcustomer_city($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer city.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_city', 'puiw_puiw_printinvoice_getcustomer_city', 10, 2);
```

#### `puiw_printinvoice_getcustomer_address_1`

```php
/**
 * Filter related to puiw printinvoice getcustomer address 1.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L219)
 */
function puiw_puiw_printinvoice_getcustomer_address_1($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer address 1.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_address_1', 'puiw_puiw_printinvoice_getcustomer_address_1', 10, 2);
```

#### `puiw_printinvoice_getcustomer_address_2`

```php
/**
 * Filter related to puiw printinvoice getcustomer address 2.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L220)
 */
function puiw_puiw_printinvoice_getcustomer_address_2($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer address 2.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_address_2', 'puiw_puiw_printinvoice_getcustomer_address_2', 10, 2);
```

#### `puiw_printinvoice_getcustomer_postcode`

```php
/**
 * Filter related to puiw printinvoice getcustomer postcode.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L221)
 */
function puiw_puiw_printinvoice_getcustomer_postcode($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer postcode.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_postcode', 'puiw_puiw_printinvoice_getcustomer_postcode', 10, 2);
```

#### `puiw_printinvoice_getinvoicecustomer_signature`

```php
/**
 * Filter related to puiw printinvoice getinvoicecustomer signature.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L222)
 */
function puiw_puiw_printinvoice_getinvoicecustomer_signature($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoicecustomer signature.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoicecustomer_signature', 'puiw_puiw_printinvoice_getinvoicecustomer_signature', 10, 2);
```

#### `puiw_printinvoice_getinvoice_shipping_method`

```php
/**
 * Filter related to puiw printinvoice getinvoice shipping method.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L223)
 */
function puiw_puiw_printinvoice_getinvoice_shipping_method($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice shipping method.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_shipping_method', 'puiw_puiw_printinvoice_getinvoice_shipping_method', 10, 2);
```

#### `puiw_printinvoice_getcustomer_uin`

```php
/**
 * Filter related to puiw printinvoice getcustomer uin.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L224)
 */
function puiw_puiw_printinvoice_getcustomer_uin($arg1, $arg2) {
    // Modify the output for puiw printinvoice getcustomer uin.
    return $arg1;
}
add_filter('puiw_printinvoice_getcustomer_uin', 'puiw_puiw_printinvoice_getcustomer_uin', 10, 2);
```

#### `puiw_printinvoice_getinvoice_qrdata`

```php
/**
 * Filter related to puiw printinvoice getinvoice qrdata.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L225)
 */
function puiw_puiw_printinvoice_getinvoice_qrdata($arg1, $arg2) {
    // Modify the output for puiw printinvoice getinvoice qrdata.
    return $arg1;
}
add_filter('puiw_printinvoice_getinvoice_qrdata', 'puiw_puiw_printinvoice_getinvoice_qrdata', 10, 2);
```

#### `puiw_printinvoice_address_template`

```php
/**
 * Filter related to puiw printinvoice address template.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L232)
 */
function puiw_puiw_printinvoice_address_template($arg1, $arg2) {
    // Modify the output for puiw printinvoice address template.
    return $arg1;
}
add_filter('puiw_printinvoice_address_template', 'puiw_puiw_printinvoice_address_template', 10, 2);
```

#### `puiw_printinvoice_address_template_replace`

```php
/**
 * Filter related to puiw printinvoice address template replace.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L248)
 */
function puiw_puiw_printinvoice_address_template_replace($arg1, $arg2) {
    // Modify the output for puiw printinvoice address template replace.
    return $arg1;
}
add_filter('puiw_printinvoice_address_template_replace', 'puiw_puiw_printinvoice_address_template_replace', 10, 2);
```

#### `puiw_printinvoice_preserve_english_numbers`

```php
/**
 * Filter related to puiw printinvoice preserve english numbers.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L298)
 */
function puiw_puiw_printinvoice_preserve_english_numbers($arg1, $arg2) {
    // Modify the output for puiw printinvoice preserve english numbers.
    return $arg1;
}
add_filter('puiw_printinvoice_preserve_english_numbers', 'puiw_puiw_printinvoice_preserve_english_numbers', 10, 2);
```

#### `puiw_printinvoice_preserve_html_tags`

```php
/**
 * Filter related to puiw printinvoice preserve html tags.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L353)
 */
function puiw_puiw_printinvoice_preserve_html_tags($arg1, $arg2) {
    // Modify the output for puiw printinvoice preserve html tags.
    return $arg1;
}
add_filter('puiw_printinvoice_preserve_html_tags', 'puiw_puiw_printinvoice_preserve_html_tags', 10, 2);
```

#### `puiw_printinvoice_check_user_has_access`

```php
/**
 * Filter related to puiw printinvoice check user has access.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L376)
 */
function puiw_puiw_printinvoice_check_user_has_access($arg1, $arg2) {
    // Modify the output for puiw printinvoice check user has access.
    return $arg1;
}
add_filter('puiw_printinvoice_check_user_has_access', 'puiw_puiw_printinvoice_check_user_has_access', 10, 2);
```

#### `puiw_printinvoice_create_html_options`

```php
/**
 * Filter related to puiw printinvoice create html options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1670)
 */
function puiw_puiw_printinvoice_create_html_options($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html options.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_options', 'puiw_puiw_printinvoice_create_html_options', 10, 2);
```

#### `puiw_printinvoice_order_note_customer`

```php
/**
 * Filter related to puiw printinvoice order note customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L478)
 */
function puiw_puiw_printinvoice_order_note_customer($arg1, $arg2) {
    // Modify the output for puiw printinvoice order note customer.
    return $arg1;
}
add_filter('puiw_printinvoice_order_note_customer', 'puiw_puiw_printinvoice_order_note_customer', 10, 2);
```

#### `puiw_printinvoice_order_note_shopmngr`

```php
/**
 * Filter related to puiw printinvoice order note shopmngr.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L479)
 */
function puiw_puiw_printinvoice_order_note_shopmngr($arg1, $arg2) {
    // Modify the output for puiw printinvoice order note shopmngr.
    return $arg1;
}
add_filter('puiw_printinvoice_order_note_shopmngr', 'puiw_puiw_printinvoice_order_note_shopmngr', 10, 2);
```

#### `puiw_printinvoice_HTML_body`

```php
/**
 * Filter related to puiw printinvoice HTML body.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L598)
 */
function puiw_puiw_printinvoice_HTML_body($arg1, $arg2) {
    // Modify the output for puiw printinvoice HTML body.
    return $arg1;
}
add_filter('puiw_printinvoice_HTML_body', 'puiw_puiw_printinvoice_HTML_body', 10, 2);
```

#### `puiw_printinvoice_HTML_extrahead`

```php
/**
 * Filter related to puiw printinvoice HTML extrahead.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L599)
 */
function puiw_puiw_printinvoice_HTML_extrahead($arg1, $arg2) {
    // Modify the output for puiw printinvoice HTML extrahead.
    return $arg1;
}
add_filter('puiw_printinvoice_HTML_extrahead', 'puiw_puiw_printinvoice_HTML_extrahead', 10, 2);
```

#### `puiw_printinvoice_HTML_title`

```php
/**
 * Filter related to puiw printinvoice HTML title.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L600)
 */
function puiw_puiw_printinvoice_HTML_title($arg1, $arg2) {
    // Modify the output for puiw printinvoice HTML title.
    return $arg1;
}
add_filter('puiw_printinvoice_HTML_title', 'puiw_puiw_printinvoice_HTML_title', 10, 2);
```

#### `puiw_printinvoice_HTML_style`

```php
/**
 * Filter related to puiw printinvoice HTML style.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L601)
 */
function puiw_puiw_printinvoice_HTML_style($arg1, $arg2) {
    // Modify the output for puiw printinvoice HTML style.
    return $arg1;
}
add_filter('puiw_printinvoice_HTML_style', 'puiw_puiw_printinvoice_HTML_style', 10, 2);
```

#### `puiw_invoice_item_get_name`

```php
/**
 * Filter related to puiw invoice item get name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1490)
 */
function puiw_puiw_invoice_item_get_name($arg1, $arg2) {
    // Modify the output for puiw invoice item get name.
    return $arg1;
}
add_filter('puiw_invoice_item_get_name', 'puiw_puiw_invoice_item_get_name', 10, 2);
```

#### `puiw_invoice_item_extra_classes`

```php
/**
 * Filter related to puiw invoice item extra classes.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1491)
 */
function puiw_puiw_invoice_item_extra_classes($arg1, $arg2) {
    // Modify the output for puiw invoice item extra classes.
    return $arg1;
}
add_filter('puiw_invoice_item_extra_classes', 'puiw_puiw_invoice_item_extra_classes', 10, 2);
```

#### `puiw_invoice_item_get_quantity`

```php
/**
 * Filter related to puiw invoice item get quantity.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1492)
 */
function puiw_puiw_invoice_item_get_quantity($arg1, $arg2) {
    // Modify the output for puiw invoice item get quantity.
    return $arg1;
}
add_filter('puiw_invoice_item_get_quantity', 'puiw_puiw_invoice_item_get_quantity', 10, 2);
```

#### `puiw_invoice_item_get_subtotal`

```php
/**
 * Filter related to puiw invoice item get subtotal.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1493)
 */
function puiw_puiw_invoice_item_get_subtotal($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal', 'puiw_puiw_invoice_item_get_subtotal', 10, 2);
```

#### `puiw_invoice_item_get_subtotal_tax`

```php
/**
 * Filter related to puiw invoice item get subtotal tax.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1495)
 */
function puiw_puiw_invoice_item_get_subtotal_tax($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal tax.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal_tax', 'puiw_puiw_invoice_item_get_subtotal_tax', 10, 2);
```

#### `puiw_invoice_item_get_total`

```php
/**
 * Filter related to puiw invoice item get total.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1494)
 */
function puiw_puiw_invoice_item_get_total($arg1, $arg2) {
    // Modify the output for puiw invoice item get total.
    return $arg1;
}
add_filter('puiw_invoice_item_get_total', 'puiw_puiw_invoice_item_get_total', 10, 2);
```

#### `puiw_invoice_item_get_total_tax`

```php
/**
 * Filter related to puiw invoice item get total tax.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L628)
 */
function puiw_puiw_invoice_item_get_total_tax($arg1, $arg2) {
    // Modify the output for puiw invoice item get total tax.
    return $arg1;
}
add_filter('puiw_invoice_item_get_total_tax', 'puiw_puiw_invoice_item_get_total_tax', 10, 2);
```

#### `puiw_invoice_item_get_total_tax_inc`

```php
/**
 * Filter related to puiw invoice item get total tax inc.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L629)
 */
function puiw_puiw_invoice_item_get_total_tax_inc($arg1, $arg2) {
    // Modify the output for puiw invoice item get total tax inc.
    return $arg1;
}
add_filter('puiw_invoice_item_get_total_tax_inc', 'puiw_puiw_invoice_item_get_total_tax_inc', 10, 2);
```

#### `puiw_invoice_item_get_tax_class`

```php
/**
 * Filter related to puiw invoice item get tax class.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1496)
 */
function puiw_puiw_invoice_item_get_tax_class($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax class.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_class', 'puiw_puiw_invoice_item_get_tax_class', 10, 2);
```

#### `puiw_invoice_item_get_tax_status`

```php
/**
 * Filter related to puiw invoice item get tax status.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1497)
 */
function puiw_puiw_invoice_item_get_tax_status($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax status.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_status', 'puiw_puiw_invoice_item_get_tax_status', 10, 2);
```

#### `puiw_invoice_item_get_meta_data`

```php
/**
 * Filter related to puiw invoice item get meta data.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1498)
 */
function puiw_puiw_invoice_item_get_meta_data($arg1, $arg2) {
    // Modify the output for puiw invoice item get meta data.
    return $arg1;
}
add_filter('puiw_invoice_item_get_meta_data', 'puiw_puiw_invoice_item_get_meta_data', 10, 2);
```

#### `puiw_invoice_item_get_purchase_note`

```php
/**
 * Filter related to puiw invoice item get purchase note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1499)
 */
function puiw_puiw_invoice_item_get_purchase_note($arg1, $arg2) {
    // Modify the output for puiw invoice item get purchase note.
    return $arg1;
}
add_filter('puiw_invoice_item_get_purchase_note', 'puiw_puiw_invoice_item_get_purchase_note', 10, 2);
```

#### `puiw_invoice_item_get_product_weight_raw`

```php
/**
 * Filter related to puiw invoice item get product weight raw.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1501)
 */
function puiw_puiw_invoice_item_get_product_weight_raw($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight raw.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight_raw', 'puiw_puiw_invoice_item_get_product_weight_raw', 10, 2);
```

#### `puiw_invoice_item_get_product_weight`

```php
/**
 * Filter related to puiw invoice item get product weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1502)
 */
function puiw_puiw_invoice_item_get_product_weight($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight', 'puiw_puiw_invoice_item_get_product_weight', 10, 2);
```

#### `puiw_invoice_item_get_product_dimension`

```php
/**
 * Filter related to puiw invoice item get product dimension.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1503)
 */
function puiw_puiw_invoice_item_get_product_dimension($arg1, $arg2) {
    // Modify the output for puiw invoice item get product dimension.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_dimension', 'puiw_puiw_invoice_item_get_product_dimension', 10, 2);
```

#### `puiw_printinvoice_calculate_invoice_total_weight`

```php
/**
 * Filter related to puiw printinvoice calculate invoice total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L646)
 */
function puiw_puiw_printinvoice_calculate_invoice_total_weight($arg1, $arg2) {
    // Modify the output for puiw printinvoice calculate invoice total weight.
    return $arg1;
}
add_filter('puiw_printinvoice_calculate_invoice_total_weight', 'puiw_puiw_printinvoice_calculate_invoice_total_weight', 10, 2);
```

#### `puiw_invoice_item_get_product_discount`

```php
/**
 * Filter related to puiw invoice item get product discount.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1506)
 */
function puiw_puiw_invoice_item_get_product_discount($arg1, $arg2) {
    // Modify the output for puiw invoice item get product discount.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_discount', 'puiw_puiw_invoice_item_get_product_discount', 10, 2);
```

#### `puiw_printinvoice_create_html_lineitem_tax_formatted`

```php
/**
 * Filter related to puiw printinvoice create html lineitem tax formatted.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L783)
 */
function puiw_puiw_printinvoice_create_html_lineitem_tax_formatted($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html lineitem tax formatted.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_lineitem_tax_formatted', 'puiw_puiw_printinvoice_create_html_lineitem_tax_formatted', 10, 2);
```

#### `puiw_printinvoice_create_html_total_weight`

```php
/**
 * Filter related to puiw printinvoice create html total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L811)
 */
function puiw_puiw_printinvoice_create_html_total_weight($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html total weight.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_total_weight', 'puiw_puiw_printinvoice_create_html_total_weight', 10, 2);
```

#### `puiw_printinvoice_create_html_item_row_metas`

```php
/**
 * Filter related to puiw printinvoice create html item row metas.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L831)
 */
function puiw_puiw_printinvoice_create_html_item_row_metas($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html item row metas.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_item_row_metas', 'puiw_puiw_printinvoice_create_html_item_row_metas', 10, 2);
```

#### `puiw_printinvoice_create_html_options_{$key}_value`

```php
/**
 * Filter related to puiw printinvoice create html options {$key} value.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1679)
 */
function puiw_puiw_printinvoice_create_html_options_{$key}_value($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html options {$key} value.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_options_{$key}_value', 'puiw_puiw_printinvoice_create_html_options_{$key}_value', 10, 2);
```

#### `puiw_printinvoice_return_html_minfied`

```php
/**
 * Filter related to puiw printinvoice return html minfied.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L853)
 */
function puiw_puiw_printinvoice_return_html_minfied($arg1, $arg2) {
    // Modify the output for puiw printinvoice return html minfied.
    return $arg1;
}
add_filter('puiw_printinvoice_return_html_minfied', 'puiw_puiw_printinvoice_return_html_minfied', 10, 2);
```

#### `puiw_printinvoice_return_html`

```php
/**
 * Filter related to puiw printinvoice return html.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L859)
 */
function puiw_puiw_printinvoice_return_html($arg1, $arg2) {
    // Modify the output for puiw printinvoice return html.
    return $arg1;
}
add_filter('puiw_printinvoice_return_html', 'puiw_puiw_printinvoice_return_html', 10, 2);
```

#### `puiw_printinvoice_pdf_footer_new`

```php
/**
 * Filter related to puiw printinvoice pdf footer new.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1040)
 */
function puiw_puiw_printinvoice_pdf_footer_new($arg1, $arg2) {
    // Modify the output for puiw printinvoice pdf footer new.
    return $arg1;
}
add_filter('puiw_printinvoice_pdf_footer_new', 'puiw_puiw_printinvoice_pdf_footer_new', 10, 2);
```

#### `puiw_invoice_item_get_name`

```php
/**
 * Filter related to puiw invoice item get name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1490)
 */
function puiw_puiw_invoice_item_get_name($arg1, $arg2) {
    // Modify the output for puiw invoice item get name.
    return $arg1;
}
add_filter('puiw_invoice_item_get_name', 'puiw_puiw_invoice_item_get_name', 10, 2);
```

#### `puiw_invoice_item_extra_classes`

```php
/**
 * Filter related to puiw invoice item extra classes.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1491)
 */
function puiw_puiw_invoice_item_extra_classes($arg1, $arg2) {
    // Modify the output for puiw invoice item extra classes.
    return $arg1;
}
add_filter('puiw_invoice_item_extra_classes', 'puiw_puiw_invoice_item_extra_classes', 10, 2);
```

#### `puiw_invoice_item_get_quantity`

```php
/**
 * Filter related to puiw invoice item get quantity.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1492)
 */
function puiw_puiw_invoice_item_get_quantity($arg1, $arg2) {
    // Modify the output for puiw invoice item get quantity.
    return $arg1;
}
add_filter('puiw_invoice_item_get_quantity', 'puiw_puiw_invoice_item_get_quantity', 10, 2);
```

#### `puiw_invoice_item_get_subtotal`

```php
/**
 * Filter related to puiw invoice item get subtotal.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1493)
 */
function puiw_puiw_invoice_item_get_subtotal($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal', 'puiw_puiw_invoice_item_get_subtotal', 10, 2);
```

#### `puiw_invoice_item_get_total`

```php
/**
 * Filter related to puiw invoice item get total.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1494)
 */
function puiw_puiw_invoice_item_get_total($arg1, $arg2) {
    // Modify the output for puiw invoice item get total.
    return $arg1;
}
add_filter('puiw_invoice_item_get_total', 'puiw_puiw_invoice_item_get_total', 10, 2);
```

#### `puiw_invoice_item_get_subtotal_tax`

```php
/**
 * Filter related to puiw invoice item get subtotal tax.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1495)
 */
function puiw_puiw_invoice_item_get_subtotal_tax($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal tax.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal_tax', 'puiw_puiw_invoice_item_get_subtotal_tax', 10, 2);
```

#### `puiw_invoice_item_get_tax_class`

```php
/**
 * Filter related to puiw invoice item get tax class.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1496)
 */
function puiw_puiw_invoice_item_get_tax_class($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax class.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_class', 'puiw_puiw_invoice_item_get_tax_class', 10, 2);
```

#### `puiw_invoice_item_get_tax_status`

```php
/**
 * Filter related to puiw invoice item get tax status.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1497)
 */
function puiw_puiw_invoice_item_get_tax_status($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax status.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_status', 'puiw_puiw_invoice_item_get_tax_status', 10, 2);
```

#### `puiw_invoice_item_get_meta_data`

```php
/**
 * Filter related to puiw invoice item get meta data.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1498)
 */
function puiw_puiw_invoice_item_get_meta_data($arg1, $arg2) {
    // Modify the output for puiw invoice item get meta data.
    return $arg1;
}
add_filter('puiw_invoice_item_get_meta_data', 'puiw_puiw_invoice_item_get_meta_data', 10, 2);
```

#### `puiw_invoice_item_get_purchase_note`

```php
/**
 * Filter related to puiw invoice item get purchase note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1499)
 */
function puiw_puiw_invoice_item_get_purchase_note($arg1, $arg2) {
    // Modify the output for puiw invoice item get purchase note.
    return $arg1;
}
add_filter('puiw_invoice_item_get_purchase_note', 'puiw_puiw_invoice_item_get_purchase_note', 10, 2);
```

#### `puiw_invoice_item_get_product_weight_raw`

```php
/**
 * Filter related to puiw invoice item get product weight raw.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1501)
 */
function puiw_puiw_invoice_item_get_product_weight_raw($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight raw.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight_raw', 'puiw_puiw_invoice_item_get_product_weight_raw', 10, 2);
```

#### `puiw_invoice_item_get_product_weight`

```php
/**
 * Filter related to puiw invoice item get product weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1502)
 */
function puiw_puiw_invoice_item_get_product_weight($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight', 'puiw_puiw_invoice_item_get_product_weight', 10, 2);
```

#### `puiw_invoice_item_get_product_dimension`

```php
/**
 * Filter related to puiw invoice item get product dimension.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1503)
 */
function puiw_puiw_invoice_item_get_product_dimension($arg1, $arg2) {
    // Modify the output for puiw invoice item get product dimension.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_dimension', 'puiw_puiw_invoice_item_get_product_dimension', 10, 2);
```

#### `puiw_invoice_item_get_product_discount`

```php
/**
 * Filter related to puiw invoice item get product discount.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1506)
 */
function puiw_puiw_invoice_item_get_product_discount($arg1, $arg2) {
    // Modify the output for puiw invoice item get product discount.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_discount', 'puiw_puiw_invoice_item_get_product_discount', 10, 2);
```

#### `puiw_printslips_calculate_invoice_total_weight`

```php
/**
 * Filter related to puiw printslips calculate invoice total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1339)
 */
function puiw_puiw_printslips_calculate_invoice_total_weight($arg1, $arg2) {
    // Modify the output for puiw printslips calculate invoice total weight.
    return $arg1;
}
add_filter('puiw_printslips_calculate_invoice_total_weight', 'puiw_puiw_printslips_calculate_invoice_total_weight', 10, 2);
```

#### `puiw_invoice_item_get_name`

```php
/**
 * Filter related to puiw invoice item get name.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1490)
 */
function puiw_puiw_invoice_item_get_name($arg1, $arg2) {
    // Modify the output for puiw invoice item get name.
    return $arg1;
}
add_filter('puiw_invoice_item_get_name', 'puiw_puiw_invoice_item_get_name', 10, 2);
```

#### `puiw_invoice_item_extra_classes`

```php
/**
 * Filter related to puiw invoice item extra classes.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1491)
 */
function puiw_puiw_invoice_item_extra_classes($arg1, $arg2) {
    // Modify the output for puiw invoice item extra classes.
    return $arg1;
}
add_filter('puiw_invoice_item_extra_classes', 'puiw_puiw_invoice_item_extra_classes', 10, 2);
```

#### `puiw_invoice_item_get_quantity`

```php
/**
 * Filter related to puiw invoice item get quantity.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1492)
 */
function puiw_puiw_invoice_item_get_quantity($arg1, $arg2) {
    // Modify the output for puiw invoice item get quantity.
    return $arg1;
}
add_filter('puiw_invoice_item_get_quantity', 'puiw_puiw_invoice_item_get_quantity', 10, 2);
```

#### `puiw_invoice_item_get_subtotal`

```php
/**
 * Filter related to puiw invoice item get subtotal.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1493)
 */
function puiw_puiw_invoice_item_get_subtotal($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal', 'puiw_puiw_invoice_item_get_subtotal', 10, 2);
```

#### `puiw_invoice_item_get_total`

```php
/**
 * Filter related to puiw invoice item get total.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1494)
 */
function puiw_puiw_invoice_item_get_total($arg1, $arg2) {
    // Modify the output for puiw invoice item get total.
    return $arg1;
}
add_filter('puiw_invoice_item_get_total', 'puiw_puiw_invoice_item_get_total', 10, 2);
```

#### `puiw_invoice_item_get_subtotal_tax`

```php
/**
 * Filter related to puiw invoice item get subtotal tax.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1495)
 */
function puiw_puiw_invoice_item_get_subtotal_tax($arg1, $arg2) {
    // Modify the output for puiw invoice item get subtotal tax.
    return $arg1;
}
add_filter('puiw_invoice_item_get_subtotal_tax', 'puiw_puiw_invoice_item_get_subtotal_tax', 10, 2);
```

#### `puiw_invoice_item_get_tax_class`

```php
/**
 * Filter related to puiw invoice item get tax class.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1496)
 */
function puiw_puiw_invoice_item_get_tax_class($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax class.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_class', 'puiw_puiw_invoice_item_get_tax_class', 10, 2);
```

#### `puiw_invoice_item_get_tax_status`

```php
/**
 * Filter related to puiw invoice item get tax status.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1497)
 */
function puiw_puiw_invoice_item_get_tax_status($arg1, $arg2) {
    // Modify the output for puiw invoice item get tax status.
    return $arg1;
}
add_filter('puiw_invoice_item_get_tax_status', 'puiw_puiw_invoice_item_get_tax_status', 10, 2);
```

#### `puiw_invoice_item_get_meta_data`

```php
/**
 * Filter related to puiw invoice item get meta data.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1498)
 */
function puiw_puiw_invoice_item_get_meta_data($arg1, $arg2) {
    // Modify the output for puiw invoice item get meta data.
    return $arg1;
}
add_filter('puiw_invoice_item_get_meta_data', 'puiw_puiw_invoice_item_get_meta_data', 10, 2);
```

#### `puiw_invoice_item_get_purchase_note`

```php
/**
 * Filter related to puiw invoice item get purchase note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1499)
 */
function puiw_puiw_invoice_item_get_purchase_note($arg1, $arg2) {
    // Modify the output for puiw invoice item get purchase note.
    return $arg1;
}
add_filter('puiw_invoice_item_get_purchase_note', 'puiw_puiw_invoice_item_get_purchase_note', 10, 2);
```

#### `puiw_invoice_item_get_product_weight_raw`

```php
/**
 * Filter related to puiw invoice item get product weight raw.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1501)
 */
function puiw_puiw_invoice_item_get_product_weight_raw($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight raw.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight_raw', 'puiw_puiw_invoice_item_get_product_weight_raw', 10, 2);
```

#### `puiw_invoice_item_get_product_weight`

```php
/**
 * Filter related to puiw invoice item get product weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1502)
 */
function puiw_puiw_invoice_item_get_product_weight($arg1, $arg2) {
    // Modify the output for puiw invoice item get product weight.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_weight', 'puiw_puiw_invoice_item_get_product_weight', 10, 2);
```

#### `puiw_invoice_item_get_product_dimension`

```php
/**
 * Filter related to puiw invoice item get product dimension.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1503)
 */
function puiw_puiw_invoice_item_get_product_dimension($arg1, $arg2) {
    // Modify the output for puiw invoice item get product dimension.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_dimension', 'puiw_puiw_invoice_item_get_product_dimension', 10, 2);
```

#### `puiw_invoice_item_get_product_discount`

```php
/**
 * Filter related to puiw invoice item get product discount.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1506)
 */
function puiw_puiw_invoice_item_get_product_discount($arg1, $arg2) {
    // Modify the output for puiw invoice item get product discount.
    return $arg1;
}
add_filter('puiw_invoice_item_get_product_discount', 'puiw_puiw_invoice_item_get_product_discount', 10, 2);
```

#### `puiw_printinventory_calculate_invoice_total_weight`

```php
/**
 * Filter related to puiw printinventory calculate invoice total weight.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1514)
 */
function puiw_puiw_printinventory_calculate_invoice_total_weight($arg1, $arg2) {
    // Modify the output for puiw printinventory calculate invoice total weight.
    return $arg1;
}
add_filter('puiw_printinventory_calculate_invoice_total_weight', 'puiw_puiw_printinventory_calculate_invoice_total_weight', 10, 2);
```

#### `puiw_printinvoice_create_html_options`

```php
/**
 * Filter related to puiw printinvoice create html options.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1670)
 */
function puiw_puiw_printinvoice_create_html_options($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html options.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_options', 'puiw_puiw_printinvoice_create_html_options', 10, 2);
```

#### `puiw_printinvoice_create_html_options_{$key}_value`

```php
/**
 * Filter related to puiw printinvoice create html options {$key} value.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1679)
 */
function puiw_puiw_printinvoice_create_html_options_{$key}_value($arg1, $arg2) {
    // Modify the output for puiw printinvoice create html options {$key} value.
    return $arg1;
}
add_filter('puiw_printinvoice_create_html_options_{$key}_value', 'puiw_puiw_printinvoice_create_html_options_{$key}_value', 10, 2);
```

#### `puiw_printinvoice_get_order_final_prices`

```php
/**
 * Filter related to puiw printinvoice get order final prices.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1871)
 */
function puiw_puiw_printinvoice_get_order_final_prices($arg1, $arg2) {
    // Modify the output for puiw printinvoice get order final prices.
    return $arg1;
}
add_filter('puiw_printinvoice_get_order_final_prices', 'puiw_puiw_printinvoice_get_order_final_prices', 10, 2);
```

#### `puiw_printinvoice_get_order_final_prices_pdf`

```php
/**
 * Filter related to puiw printinvoice get order final prices pdf.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1892)
 */
function puiw_puiw_printinvoice_get_order_final_prices_pdf($arg1, $arg2) {
    // Modify the output for puiw printinvoice get order final prices pdf.
    return $arg1;
}
add_filter('puiw_printinvoice_get_order_final_prices_pdf', 'puiw_puiw_printinvoice_get_order_final_prices_pdf', 10, 2);
```


### Order Related

#### `puiw_valid_order_statuses_customer_auto_email`

```php
/**
 * Filter related to puiw valid order statuses customer auto email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L284)
 */
function puiw_puiw_valid_order_statuses_customer_auto_email($arg1, $arg2) {
    // Modify the output for puiw valid order statuses customer auto email.
    return $arg1;
}
add_filter('puiw_valid_order_statuses_customer_auto_email', 'puiw_puiw_valid_order_statuses_customer_auto_email', 10, 2);
```

#### `puiw_valid_order_statuses_shopmngr_auto_email`

```php
/**
 * Filter related to puiw valid order statuses shopmngr auto email.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/pepro-ultimate-invoice.php#L296)
 */
function puiw_puiw_valid_order_statuses_shopmngr_auto_email($arg1, $arg2) {
    // Modify the output for puiw valid order statuses shopmngr auto email.
    return $arg1;
}
add_filter('puiw_valid_order_statuses_shopmngr_auto_email', 'puiw_puiw_valid_order_statuses_shopmngr_auto_email', 10, 2);
```

#### `puiw_generate_pdf_name_orderid_format`

```php
/**
 * Filter related to puiw generate pdf name orderid format.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1164)
 */
function puiw_puiw_generate_pdf_name_orderid_format($arg1, $arg2) {
    // Modify the output for puiw generate pdf name orderid format.
    return $arg1;
}
add_filter('puiw_generate_pdf_name_orderid_format', 'puiw_puiw_generate_pdf_name_orderid_format', 10, 2);
```

#### `puiw_get_allow_preorder_emptycart`

```php
/**
 * Filter related to puiw get allow preorder emptycart.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L795)
 */
function puiw_puiw_get_allow_preorder_emptycart($arg1, $arg2) {
    // Modify the output for puiw get allow preorder emptycart.
    return $arg1;
}
add_filter('puiw_get_allow_preorder_emptycart', 'puiw_puiw_get_allow_preorder_emptycart', 10, 2);
```

#### `puiw_get_preorder_shopmngr_extra_note`

```php
/**
 * Filter related to puiw get preorder shopmngr extra note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L923)
 */
function puiw_puiw_get_preorder_shopmngr_extra_note($arg1, $arg2) {
    // Modify the output for puiw get preorder shopmngr extra note.
    return $arg1;
}
add_filter('puiw_get_preorder_shopmngr_extra_note', 'puiw_puiw_get_preorder_shopmngr_extra_note', 10, 2);
```

#### `puiw_get_preorder_customer_extra_note`

```php
/**
 * Filter related to puiw get preorder customer extra note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L939)
 */
function puiw_puiw_get_preorder_customer_extra_note($arg1, $arg2) {
    // Modify the output for puiw get preorder customer extra note.
    return $arg1;
}
add_filter('puiw_get_preorder_customer_extra_note', 'puiw_puiw_get_preorder_customer_extra_note', 10, 2);
```

#### `puiw_get_show_order_note_inventory`

```php
/**
 * Filter related to puiw get show order note inventory.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1474)
 */
function puiw_puiw_get_show_order_note_inventory($arg1, $arg2) {
    // Modify the output for puiw get show order note inventory.
    return $arg1;
}
add_filter('puiw_get_show_order_note_inventory', 'puiw_puiw_get_show_order_note_inventory', 10, 2);
```

#### `puiw_get_show_order_date`

```php
/**
 * Filter related to puiw get show order date.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1538)
 */
function puiw_puiw_get_show_order_date($arg1, $arg2) {
    // Modify the output for puiw get show order date.
    return $arg1;
}
add_filter('puiw_get_show_order_date', 'puiw_puiw_get_show_order_date', 10, 2);
```

#### `puiw_get_show_order_status`

```php
/**
 * Filter related to puiw get show order status.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1650)
 */
function puiw_puiw_get_show_order_status($arg1, $arg2) {
    // Modify the output for puiw get show order status.
    return $arg1;
}
add_filter('puiw_get_show_order_status', 'puiw_puiw_get_show_order_status', 10, 2);
```

#### `puiw_get_show_order_items`

```php
/**
 * Filter related to puiw get show order items.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1730)
 */
function puiw_puiw_get_show_order_items($arg1, $arg2) {
    // Modify the output for puiw get show order items.
    return $arg1;
}
add_filter('puiw_get_show_order_items', 'puiw_puiw_get_show_order_items', 10, 2);
```

#### `puiw_get_show_order_total`

```php
/**
 * Filter related to puiw get show order total.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1746)
 */
function puiw_puiw_get_show_order_total($arg1, $arg2) {
    // Modify the output for puiw get show order total.
    return $arg1;
}
add_filter('puiw_get_show_order_total', 'puiw_puiw_get_show_order_total', 10, 2);
```

#### `puiw_get_show_order_note`

```php
/**
 * Filter related to puiw get show order note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1762)
 */
function puiw_puiw_get_show_order_note($arg1, $arg2) {
    // Modify the output for puiw get show order note.
    return $arg1;
}
add_filter('puiw_get_show_order_note', 'puiw_puiw_get_show_order_note', 10, 2);
```

#### `puiw_get_order_note`

```php
/**
 * Filter related to puiw get order note.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-template.php#L1795)
 */
function puiw_puiw_get_order_note($arg1, $arg2) {
    // Modify the output for puiw get order note.
    return $arg1;
}
add_filter('puiw_get_order_note', 'puiw_puiw_get_order_note', 10, 2);
```

#### `puiw_order_items`

```php
/**
 * Filter related to puiw order items.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1479)
 */
function puiw_puiw_order_items($arg1, $arg2) {
    // Modify the output for puiw order items.
    return $arg1;
}
add_filter('puiw_order_items', 'puiw_puiw_order_items', 10, 2);
```

#### `puiw_generate_pdf_name_orderid_format`

```php
/**
 * Filter related to puiw generate pdf name orderid format.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1164)
 */
function puiw_puiw_generate_pdf_name_orderid_format($arg1, $arg2) {
    // Modify the output for puiw generate pdf name orderid format.
    return $arg1;
}
add_filter('puiw_generate_pdf_name_orderid_format', 'puiw_puiw_generate_pdf_name_orderid_format', 10, 2);
```

#### `puiw_generate_pdf_name_orderid_format`

```php
/**
 * Filter related to puiw generate pdf name orderid format.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1164)
 */
function puiw_puiw_generate_pdf_name_orderid_format($arg1, $arg2) {
    // Modify the output for puiw generate pdf name orderid format.
    return $arg1;
}
add_filter('puiw_generate_pdf_name_orderid_format', 'puiw_puiw_generate_pdf_name_orderid_format', 10, 2);
```

#### `puiw_printslips_order_note_customer`

```php
/**
 * Filter related to puiw printslips order note customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1233)
 */
function puiw_puiw_printslips_order_note_customer($arg1, $arg2) {
    // Modify the output for puiw printslips order note customer.
    return $arg1;
}
add_filter('puiw_printslips_order_note_customer', 'puiw_puiw_printslips_order_note_customer', 10, 2);
```

#### `puiw_printslips_order_note_shopmngr`

```php
/**
 * Filter related to puiw printslips order note shopmngr.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1234)
 */
function puiw_puiw_printslips_order_note_shopmngr($arg1, $arg2) {
    // Modify the output for puiw printslips order note shopmngr.
    return $arg1;
}
add_filter('puiw_printslips_order_note_shopmngr', 'puiw_puiw_printslips_order_note_shopmngr', 10, 2);
```

#### `puiw_order_items`

```php
/**
 * Filter related to puiw order items.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1479)
 */
function puiw_puiw_order_items($arg1, $arg2) {
    // Modify the output for puiw order items.
    return $arg1;
}
add_filter('puiw_order_items', 'puiw_puiw_order_items', 10, 2);
```

#### `puiw_printinventory_order_note_customer`

```php
/**
 * Filter related to puiw printinventory order note customer.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1440)
 */
function puiw_puiw_printinventory_order_note_customer($arg1, $arg2) {
    // Modify the output for puiw printinventory order note customer.
    return $arg1;
}
add_filter('puiw_printinventory_order_note_customer', 'puiw_puiw_printinventory_order_note_customer', 10, 2);
```

#### `puiw_printinventory_order_note_shopmngr`

```php
/**
 * Filter related to puiw printinventory order note shopmngr.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1441)
 */
function puiw_puiw_printinventory_order_note_shopmngr($arg1, $arg2) {
    // Modify the output for puiw printinventory order note shopmngr.
    return $arg1;
}
add_filter('puiw_printinventory_order_note_shopmngr', 'puiw_puiw_printinventory_order_note_shopmngr', 10, 2);
```

#### `puiw_order_items`

```php
/**
 * Filter related to puiw order items.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1479)
 */
function puiw_puiw_order_items($arg1, $arg2) {
    // Modify the output for puiw order items.
    return $arg1;
}
add_filter('puiw_order_items', 'puiw_puiw_order_items', 10, 2);
```

#### `woocommerce_hidden_order_itemmeta`

```php
/**
 * Filter related to woocommerce hidden order itemmeta.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L1912)
 */
function puiw_woocommerce_hidden_order_itemmeta($arg1, $arg2) {
    // Modify the output for woocommerce hidden order itemmeta.
    return $arg1;
}
add_filter('woocommerce_hidden_order_itemmeta', 'puiw_woocommerce_hidden_order_itemmeta', 10, 2);
```

#### `puiw_order_items_sort_by`

```php
/**
 * Filter related to puiw order items sort by.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L2103)
 */
function puiw_puiw_order_items_sort_by($arg1, $arg2) {
    // Modify the output for puiw order items sort by.
    return $arg1;
}
add_filter('puiw_order_items_sort_by', 'puiw_puiw_order_items_sort_by', 10, 2);
```

#### `puiw_order_items_sort_by_force`

```php
/**
 * Filter related to puiw order items sort by force.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L2121)
 */
function puiw_puiw_order_items_sort_by_force($arg1, $arg2) {
    // Modify the output for puiw order items sort by force.
    return $arg1;
}
add_filter('puiw_order_items_sort_by_force', 'puiw_puiw_order_items_sort_by_force', 10, 2);
```

#### `puiw_order_items_sort_desc`

```php
/**
 * Filter related to puiw order items sort desc.
 *
 * @param mixed $arg1 Description of the first argument.
 * @param mixed $arg2 Description of the second argument.
 * @return mixed Description of the return value.
 * 
 * [View source](https://github.com/peprodev/ultimate-invoice/blob/master/include/admin/class-print.php#L2127)
 */
function puiw_puiw_order_items_sort_desc($arg1, $arg2) {
    // Modify the output for puiw order items sort desc.
    return $arg1;
}
add_filter('puiw_order_items_sort_desc', 'puiw_puiw_order_items_sort_desc', 10, 2);
```

