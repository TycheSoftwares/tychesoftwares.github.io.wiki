# PHP Code Documentation

#### File Level Documentation

Each file shall have the following structure in the beginning:
```/**
 * <<Name of the Plugin>>
 *
 * <<File Description. What is the basic purpose of this file>>
 *
 * @author      Tyche Softwares
 * @package     <<Heirarchy>>
 * @since       <<Version Number>>
 * @category    <<Category for this file. E.g. - Classes, API, Templates>>
 */
```

An example of the above structure is as follows:
```/**
 * Bookings and Appointment Plugin for WooCommerce
 *
 * Allow Bookings to be edited from Cart and Checkout Page
 *
 * @author      Tyche Softwares
 * @package     BKAP/Classes
 * @since       4.1.0
 * @category    Classes
 */
```
Examples of Package Names: `BKAP`, `BKAP/Vendors`, `ORDDD/GCAL`, `ORDDD/Custom-Settings`

#### Class Documentation
Classes shall be documented as follows:
```/**
 * <<Class Description>>
 * 
 * @since <<Version Number>>
 */
```
#### Function Documentation
Functions shall be documented as follows:
```/**
 * <<Function Description>>
 * 
 * @hook <<Name of the hook to which the function is attached>>
 * @param  <<Type>> <<Variable Name>> <<Variable Description>>
 * @return <<Type>> <<Variable Description>>
 * @since  <<Version Number>>
 */
```
Example is as follows:
```/**
 * Load modal template for booking box
 * 
 * @hook woocommerce_cart_item_name
 *
 * @param array $booking_details Booking Details array
 * @param WC_Product $cart_product Product Object
 * @param string $bkap_cart_item_key Cart Item key or Order Item key for unique ID of modal
 * @param int|string $variation_id Variation ID
 * @globals mixed $wpdb
 * @since 4.1.0
 */
```
Here one more additional parameter is added `@globals`. This shall be used when you are having a Global Parameter in the function

Also `@hook` shall be specified for functions which have been attached to any hooks

Refer the following file as an example: [class-bkap-edit-bookings.php](https://github.com/TycheSoftwares/woocommerce-booking-1.7/blob/master/woocommerce-booking/class-bkap-edit-bookings.php)

Also if there are any places that needs some changes such as redundant code present then tag those areas with `@todo` 

# JS Documentation

**Note: If your JS files do not have a namespace and has a single function used globally then use @function to describe the use of the function**

#### Namespace/Class Level Documentation
Each Namespace/Class shall have the following structure in the beginning:
```/**
 * Description of the file
 * @namespace <<Namespace if coded as per JS Class structure>>
 * @since <<Version Number>>
 */
```
Example:
```/**
 * JS Helper functions for Booking Template
 * @namespace bkap_functions
 * @since 4.1.0
 */
```
#### Function Documentation
Functions shall be documented as follows:
```/**
 * <<Function Description>>
 *
 * @function <<Function Name>>
 * @memberof <<Class/Namespace Name>>
 * @param {<<Type>>} <<Variable Name>> - <<Variable Description>>
 * @returns {object} Calculated totals
 * @since <<Version Number>>
 */
```
Example:
```/**
 * Updates WooCommerce Product Addon Prices
 *
 * @function update_option_prices
 * @memberof bkap_functions
 * @param {string} options - Options total price
 * @returns {object} Calculated totals
 * @since 4.2
 */
```
#### Event Triggers
Custom Event Triggers from plugin shall be docuemented as follows:
```/**
 * Indicates that the pop-up is visible now
 * 
 * @event <<Event Name>>
 * @param {<<Type>>} <<Variable Name>> - <<Variable Description>>
 * @since <<Version Number>>
 */
```
Example:
```/**
 * Indicates that the pop-up is visible now
 * 
 * @event bkap_update_addon_prices
 * @param {string} bkap_cart_item_key - Cart Item Key
 * @param {string} options_total - Addon Options Totals
 * @since 4.2.0
 */
$( 'body' ).trigger( 'bkap_update_addon_prices', [ bkap_process_params.bkap_cart_item_key, options_total ] );
```

Refer the following files as an example: [booking-process-functions.js](https://github.com/TycheSoftwares/woocommerce-booking-1.7/blob/master/woocommerce-booking/js/booking-process-functions.js) & [bkap-edit-booking.js](https://github.com/TycheSoftwares/woocommerce-booking-1.7/blob/master/woocommerce-booking/js/bkap-edit-booking.js)

### Installation Guide
The following document generators need to be installed

* PHP -> ApiGen
* JavaScript -> JSDocs

Setup information can be found here: [Steps for creating documentation](https://docs.google.com/document/d/1ix9barXvqfVZi8Gk7f39F0tHl7NdxYZ3jHTFsgR_HRE/edit#heading=h.vsabqw9t88o)