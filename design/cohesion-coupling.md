# Cohesion and Coupling Analysis

## 1. Introduction

Cohesion and coupling are important concepts in software design.

A good software design aims to achieve high cohesion within modules and low coupling between modules.

## 2. Cohesion Analysis

Cohesion describes how closely related the responsibilities of a module are.

In the Smart Vending Machine system, each module is designed to perform a specific group of related tasks.

Examples:

- Product Management handles product information and selection.
- Payment Management handles payment processing and validation.
- Inventory Management handles stock information and availability.
- Dispensing Management controls product delivery.
- Refund Management handles change and refunds.
- Error Management handles system errors and error logs.

These responsibilities are closely related within each module.

Therefore, the proposed design aims to achieve High Cohesion.

## 3. Coupling Analysis

Coupling describes the level of dependency between different modules.

The modules in this system need to communicate, but unnecessary dependencies should be avoided.

Examples:

- Payment Management sends payment confirmation to Dispensing Management.
- Inventory Management provides product availability information.
- Dispensing Management sends the delivery result to Inventory Management.
- Refund Management uses payment and purchase information to process refunds.
- Error Management receives error information from other modules.

Each module communicates through clearly defined inputs and outputs.

Therefore, the proposed design aims to achieve Low Coupling.

## 4. Design Evaluation

| Design Concept | Target | Explanation |
|---|---|---|
| Cohesion | High | Each module has a clear and focused responsibility. |
| Coupling | Low | Modules communicate through limited and defined interfaces. |

## 5. Conclusion

The proposed modular design follows the principles of high cohesion and low coupling.

This approach improves maintainability, testability, and flexibility.

Changes in one module should have minimal impact on other modules.
