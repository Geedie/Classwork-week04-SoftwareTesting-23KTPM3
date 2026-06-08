# Traceability Matrix

## Purpose
Map Requirements to Test Cases and ensure complete coverage

## Traceability Matrix

| Requirement ID | Requirement Description | Test Case ID | Test Type | Status | Coverage |
|---|---|---|---|---|---|
| FR-LOGIN-01 | User can login with valid credentials | TC-LOGIN-001 | Functional | Not Run | Positive |
| FR-LOGIN-02 | System rejects invalid credentials | TC-LOGIN-002 | Negative | Not Run | Negative |
| FR-REGISTER-01 | User can register new account | TC-REGISTER-001 | Functional | Not Run | Positive |
| FR-CHECKOUT-01 | User can complete checkout | TC-CHECKOUT-001 | Functional | Not Run | Positive |
| FR-06 | View product with valid ID (Lower Boundary) | TC-PRODUCT-001 | 3-Point BVA | Not Run | Positive |
| FR-06 | View product with out of stock (Boundary) | TC-PRODUCT-008 | 3-Point BVA | Not Run | Boundary |
| FR-06 | Access Control - Inactive product + Guest | TC-PRODUCT-015 | Access Control | Not Run | Negative |
| FR-06 | Access Control - Inactive product + Admin | TC-PRODUCT-017 | Access Control | Not Run | Positive |
| FR-06 | User Interaction - Exceed stock quantity | TC-PRODUCT-024 | Boundary Testing | Not Run | Negative |

## Coverage Summary

| Module | Total Requirements | Covered by TC | Coverage % | Status |
|--------|------|---|---|---|
| Login | 2 | 2 | 100% | ✓ Complete |
| Register | 1 | 1 | 100% | ✓ Complete |
| Checkout | 1 | 1 | 100% | ✓ Complete |
| Product Detail (FR-06) | 1 | 5 | 100% | ✓ Complete |
| **TOTAL** | **5** | **9** | **100%** | **✓ Complete** |

## Mapping Details

### Authentication Module (FR-LOGIN)
- FR-LOGIN-01 → TC-LOGIN-001 (Valid Login)
- FR-LOGIN-02 → TC-LOGIN-002 (Invalid Credentials)

### Registration Module (FR-REGISTER)
- FR-REGISTER-01 → TC-REGISTER-001 (Register Success)

### Checkout Module (FR-CHECKOUT)
- FR-CHECKOUT-01 → TC-CHECKOUT-001 (Checkout Success)

### Product Detail Module (FR-06)
- FR-06 → TC-PRODUCT-001 (BVA - Lower Boundary)
- FR-06 → TC-PRODUCT-008 (BVA - Stock Boundary)
- FR-06 → TC-PRODUCT-015 (Access Control - Negative)
- FR-06 → TC-PRODUCT-017 (Access Control - Positive)
- FR-06 → TC-PRODUCT-024 (User Interaction - Boundary)

## Notes
- All requirements have corresponding test cases
- Coverage is complete for defined requirements
- Test cases are pending execution
- Additional edge cases may be added in future sprints
