# Shopify + Razorpay Backend Integration Plan

## Project Goal
Integrate the existing custom-built website with Shopify as the backend for product checkout and order management, and Razorpay as the payment gateway.

The current website should remain the primary frontend UI.

Shopify will handle:
- checkout
- order storage
- inventory
- payment processing through Razorpay

No UI or design changes should be made to the website unless necessary for checkout functionality.

---

# System Architecture

Frontend:
Custom website (already built)

Backend:
Shopify store

Payment Gateway:
Razorpay (via Shopify)

Flow:

Customer visits website  
→ clicks Buy Now  
→ Shopify checkout opens  
→ Razorpay processes payment  
→ order stored in Shopify dashboard  

---

# Implementation Strategy

## 1. Product Mapping

Each product displayed on the website must be mapped to a Shopify product variant ID.

Example mapping:

Product Name | Shopify Variant ID
-------------|-------------------
hoodie | VARIANT_ID_1
tshirt | VARIANT_ID_2
cap | VARIANT_ID_3

These mappings should be stored in a configuration file.

Example config:
