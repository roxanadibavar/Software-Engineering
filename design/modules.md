# Software Modules - Smart Vending Machine

## 1. Introduction

The Smart Vending Machine system is divided into several independent modules. Each module is responsible for a specific part of the system.

The purpose of modular design is to improve maintainability, readability, and system organization.

## 2. Module Decomposition

### 2.1 Product Management Module

**Responsibility:**
- Display available products.
- Display product prices.
- Allow customers to select products.
- Manage product information.

**Input:**
- Product selection.
- Product information.

**Output:**
- Product details.
- Selected product information.

### 2.2 Payment Management Module

**Responsibility:**
- Receive cash payments.
- Process card payment requests.
- Validate payment results.
- Determine whether payment is successful.

**Input:**
- Coins.
- Card payment requests.
- Payment responses.

**Output:**
- Payment status.
- Payment confirmation.

### 2.3 Inventory Management Module

**Responsibility:**
- Check product availability.
- Track product quantities.
- Update inventory after successful dispensing.
- Allow authorized operators to update stock.

**Input:**
- Product ID.
- Inventory information.
- Dispensing result.

**Output:**
- Availability status.
- Updated inventory information.

### 2.4 Dispensing Management Module

**Responsibility:**
- Start the product dispensing mechanism.
- Control the delivery process.
- Detect dispensing failures.

**Input:**
- Selected product.
- Payment confirmation.
- Product availability status.

**Output:**
- Dispensing result.
- Success or failure status.

### 2.5 Refund Management Module

**Responsibility:**
- Calculate change for cash payments.
- Initiate refunds when a paid purchase cannot be completed.
- Record refund status.

**Input:**
- Payment information.
- Purchase result.
- Amount paid.

**Output:**
- Change amount.
- Refund status.

### 2.6 Error Management Module

**Responsibility:**
- Detect system errors.
- Record payment and dispensing failures.
- Display appropriate error messages.

**Input:**
- Error information from other modules.

**Output:**
- Error messages.
- Error logs.

## 3. Module Interaction

The modules communicate with each other to complete a purchase.

For example:

1. Product Management receives the customer's selection.
2. Inventory Management checks product availability.
3. Payment Management processes the payment.
4. Dispensing Management delivers the product.
5. Inventory Management updates the stock.
6. Refund Management handles change or refunds when necessary.
7. Error Management records failures.

## 4. Conclusion

Dividing the system into separate modules makes the software easier to understand, test, maintain, and improve.
