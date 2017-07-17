Event Category: **Enhanced-Ecommerce**

Event Action: **load**
- **product_impression_rdp**
  - Related product
- **product_impression_pp**
  - Product page detail view
- **product_impression_sp**
  - Shop page
- **product_impression_cp**
  - Category page
- **product_impression_srch**
  - Search results
- **order_confirmation**
- **checkout_step_1**
  - When the user lands on the checkout page
- **checkout_step_2**
  - When the user focuses on the checkout form (Billing First Name)
- **checkout_step_3**
  - On `#place_order` click. When the user exits to the payment gateway.
  - This is the final step because on the Checkout Behavior report the last dropoff is calculated against the total transactions. Therefore, if the user abandons at the payment gateway it will be shown at the last dropoff.

Event Action: **click**
- **add_to_cart_click**
- **remove_from_cart_click**
- **product_click_rdp**
  - Related product
- **product_click_cp**
  - Category page

---

Event Category: **Ecommerce**
This is a list of Nebula custom events.
- **Add to Cart**
  - When an Add to Cart link is clicked. Item ID is included as label (when possible).
- **Update Cart Button**
  - When the user clicks the Update Cart button
- **Remove this item**
  - When the user clicks the red "X" to remove an item. Item ID is included as label.
- **Proceed to Checkout Button**
  - When the user clicks to go to the checkout page.
- **Started Checkout Form**
  - When the user focuses on the Billing First Name.
  - This also starts a timer
- **Place Order Button**
  - When the user clicks "Place Order".
  - This also stops the checkout timer.
- **Order Received**
  - After pageload on the Order Received page. Nebula also sets and sends a custom dimension here available in Nebula Options.
  - This is probably similar to the `order_confirmation` event. I'm not 100% sure what the `order_confirmation` event is triggered from, but I know *this* event is after the purchase.