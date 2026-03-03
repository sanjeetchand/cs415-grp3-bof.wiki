# 🧪 TDD Approach & Testing Strategy

> Bank of Fiji Online Banking System — CS415 Advanced Software Engineering
> Group 3 | Semester 1, 2026 | University of the South Pacific

---

## Overview

This page documents Group 3's approach to Test-Driven Development (TDD) for the BoF system — including our rationale, constraints, tools, and what we have chosen to test and why.

TDD is a core Agile/XP practice covered in the CS415 Lecture 2 materials. Rather than applying it rigidly across the entire codebase, we adopt a **pragmatic TDD strategy** that targets the highest-risk areas of the system: business logic involving money, security, and financial calculations.

---

## Our TDD Position

> **Full strict TDD on a 3-week project with 4 members is not practical. Selective TDD on critical business logic is both achievable and responsible.**

This is not cutting corners — it reflects how professional development teams apply TDD in constrained environments. The Agile Manifesto values **working software** and **responding to change**, not dogmatic process adherence.

### Where We Apply TDD (Write test first)

These areas involve money, security, or irreversible actions. Getting them wrong has serious consequences.

| Area | Why TDD |
|------|---------|
| `TransferService` — balance checks, debit/credit logic | Money must never be lost or duplicated |
| `AuthService` — password hashing, JWT generation, OTP expiry | Security failures are critical |
| `AccountService` — $2.50 fee deduction, interest calculation | Financial rules must be exact |
| `TaxService` — resident vs non-resident withholding rate | Regulatory compliance |

### Where We Write Tests After (Test alongside or after)

These areas are harder to test before the structure exists, or carry lower risk.

| Area | Reason |
|------|--------|
| Controllers / route handlers | Depend on HTTP wiring — integration tests are more appropriate |
| Frontend UI | Visual/interactive — manual testing is sufficient for this project scope |
| PDF generation, SMS mock | Output-based, verified by inspection |
| Scheduled jobs | Tested by triggering manually and verifying DB state |

---

## The TDD Cycle — Red, Green, Refactor

Every piece of critical logic follows this loop:

```
🔴 RED      → Write a test that FAILS (the feature does not exist yet)
🟢 GREEN    → Write the minimum code to make the test PASS
🔵 REFACTOR → Clean up the code without breaking the test
              then repeat
```

**Example — TransferService insufficient funds check:**

```
RED:       test("should throw INSUFFICIENT_FUNDS if balance < amount") → FAILS
GREEN:     add balance check to transfer() → test PASSES
REFACTOR:  extract check into validateSufficientBalance() helper
```

This ensures the code only exists because a test required it — no dead code, no untested paths.

---

## Testing Tools

### Node.js + Express Stack

| Purpose | Tool | Command |
|---------|------|---------|
| Unit + Integration tests | **Jest** | `npm install --save-dev jest` |
| HTTP endpoint testing | **Supertest** | `npm install --save-dev supertest` |
| Mocking dependencies | **jest.mock()** | Built into Jest |
| Run all tests | — | `npm test` |

Add to `package.json`:
```json
{
  "scripts": {
    "test": "jest --coverage",
    "test:watch": "jest --watch"
  }
}
```

---

### Python + Flask / Django Stack

| Purpose | Tool | Command |
|---------|------|---------|
| Unit tests | **pytest** | `pip install pytest` |
| Flask endpoint testing | **Flask test client** | Built into Flask |
| Django endpoint testing | **Django TestCase** | Built into Django |
| Mocking | **unittest.mock** | Built into Python |
| Run all tests | — | `pytest` |

---

### Java + Spring Boot Stack

| Purpose | Tool | Notes |
|---------|------|-------|
| Unit tests | **JUnit 5** | Included with Spring Initializr |
| Mocking | **Mockito** | Included with Spring Boot Test |
| Integration tests | **MockMvc** | Built into Spring Boot Test |
| Run all tests | — | `./mvnw test` |

---

## Test Folder Structure

Tests mirror the structure of the services they cover:

```
backend/
├── services/
│   ├── TransferService.js
│   ├── AuthService.js
│   └── AccountService.js
├── tests/
│   ├── services/
│   │   ├── TransferService.test.js    ← unit tests (TDD — written first)
│   │   ├── AuthService.test.js        ← unit tests (TDD — written first)
│   │   └── AccountService.test.js     ← unit tests (TDD — written first)
│   └── routes/
│       ├── auth.routes.test.js        ← integration tests (written alongside)
│       └── transfer.routes.test.js    ← integration tests (written alongside)
```

---

## Testing Pyramid

```
           /\
          /  \
         / E2E \         ← Few: Postman collection (manual demo run)
        /--------\
       / Integration\    ← Some: Supertest / MockMvc hitting real endpoints
      /--------------\
     /   Unit Tests   \  ← Most: Jest / pytest / JUnit on service layer
    /__________________\
```

Most of our automated tests live at the **unit level** — fast, isolated, no database or HTTP required. Integration tests verify the layers connect correctly. E2E is handled by the Postman collection used during the demo.

---

## Test Cases by Service

The following are the minimum required test cases for each critical service.

---

### TransferService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| T1 | Transfer with sufficient funds | Debit sender, credit receiver, return success |
| T2 | Transfer with insufficient funds | Throw `INSUFFICIENT_FUNDS` error |
| T3 | Transfer amount ≤ 0 | Throw `INVALID_AMOUNT` error |
| T4 | Transfer to non-existent account | Throw `ACCOUNT_NOT_FOUND` error |
| T5 | Transfer > $500 without OTP | Throw `OTP_REQUIRED` error |
| T6 | Transfer > $500 with valid OTP | Complete successfully |
| T7 | DB failure mid-transfer | Both accounts rolled back, no money lost |

---

### AuthService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| A1 | Register with valid data | User created, password hashed (not plain text) |
| A2 | Register with duplicate email | Throw `EMAIL_ALREADY_EXISTS` error |
| A3 | Login with correct credentials | Return valid JWT token |
| A4 | Login with wrong password | Throw `AUTH_FAILED` error (no hint which field) |
| A5 | Access protected route with valid JWT | Request proceeds |
| A6 | Access protected route with expired JWT | Return `401 Unauthorized` |
| A7 | OTP used within expiry window | Validated successfully |
| A8 | OTP used after expiry (5 min) | Throw `OTP_EXPIRED` error |

---

### AccountService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| AC1 | Simple Access account monthly fee | Balance reduced by $2.50 |
| AC2 | Savings account monthly fee | No fee deducted |
| AC3 | Savings interest calculation | Correct amount based on current RBF rate |
| AC4 | Interest rate update (forward only) | New rate applies from change date, not retroactively |
| AC5 | Account balance retrieval | Returns correct current balance |

---

### TaxService

| # | Test Description | Expected Result |
|---|-----------------|----------------|
| TX1 | Resident customer — interest summary | No withholding tax applied |
| TX2 | Non-resident customer (no TIN) | Withholding tax applied at non-resident rate |
| TX3 | Customer provides TIN after withholding | Future interest uses resident rate; past unchanged |
| TX4 | Year-end FRCS summary generation | Correct totals for all accounts |

---

## Code Examples

### Node.js — TransferService Unit Tests (Jest)

```javascript
// tests/services/TransferService.test.js
const { transfer } = require('../../services/TransferService');
const AppError = require('../../utils/AppError');

// Mock the database models so tests run without a real DB
jest.mock('../../models/Account');
jest.mock('../../models/Transaction');

describe('TransferService', () => {

  describe('Input validation', () => {
    test('T2: should throw INSUFFICIENT_FUNDS when balance is too low', async () => {
      await expect(transfer({ balance: 50.00 }, 2, 200.00))
        .rejects.toMatchObject({ code: 'INSUFFICIENT_FUNDS' });
    });

    test('T3: should throw INVALID_AMOUNT for zero or negative amounts', async () => {
      await expect(transfer({ balance: 500.00 }, 2, 0))
        .rejects.toMatchObject({ code: 'INVALID_AMOUNT' });
    });

    test('T5: should require OTP for transfers above $500', async () => {
      await expect(transfer({ balance: 1000.00 }, 2, 600.00, { otpVerified: false }))
        .rejects.toMatchObject({ code: 'OTP_REQUIRED' });
    });
  });

  describe('Successful transfer', () => {
    test('T1: should return success with updated balances', async () => {
      const result = await transfer({ id: 1, balance: 500.00 }, 2, 100.00, { otpVerified: false });
      expect(result.success).toBe(true);
      expect(result.newBalance).toBe(400.00);
    });
  });

});
```

---

### Node.js — AuthService Unit Tests (Jest)

```javascript
// tests/services/AuthService.test.js
const { login, register } = require('../../services/AuthService');

describe('AuthService', () => {

  test('A4: should throw AUTH_FAILED for wrong password', async () => {
    await expect(login('user@bof.com', 'wrongpassword'))
      .rejects.toMatchObject({ code: 'AUTH_FAILED' });
  });

  test('A3: should return JWT token on successful login', async () => {
    const result = await login('user@bof.com', 'correctpassword');
    expect(result).toHaveProperty('token');
    expect(typeof result.token).toBe('string');
  });

  test('A1: should hash password before storing on register', async () => {
    const user = await register({ email: 'new@bof.com', password: 'plaintext123' });
    expect(user.password_hash).not.toBe('plaintext123');
    expect(user.password_hash).toMatch(/^\$2[aby]\$.{56}$/); // bcrypt pattern
  });

});
```

---

### Python — TransferService Unit Tests (pytest)

```python
# tests/test_transfer_service.py
import pytest
from unittest.mock import MagicMock, patch
from services.transfer_service import transfer
from utils.errors import AppError

def test_insufficient_funds_raises_error():
    """T2: Transfer should fail when sender has insufficient balance."""
    with pytest.raises(AppError) as exc_info:
        transfer(from_balance=50.00, to_id=2, amount=200.00)
    assert exc_info.value.code == "INSUFFICIENT_FUNDS"

def test_zero_amount_raises_error():
    """T3: Transfer amount must be greater than zero."""
    with pytest.raises(AppError) as exc_info:
        transfer(from_balance=500.00, to_id=2, amount=0)
    assert exc_info.value.code == "INVALID_AMOUNT"

def test_successful_transfer_returns_success():
    """T1: Valid transfer should return success and updated balance."""
    result = transfer(from_balance=500.00, to_id=2, amount=100.00)
    assert result["success"] is True
    assert result["new_balance"] == 400.00
```

---

### Java — TransferService Unit Tests (JUnit + Mockito)

```java
// src/test/java/com/bof/services/TransferServiceTest.java
@ExtendWith(MockitoExtension.class)
class TransferServiceTest {

    @Mock
    private AccountRepository accountRepo;

    @InjectMocks
    private TransferService transferService;

    @Test
    @DisplayName("T2: Should throw INSUFFICIENT_FUNDS when balance too low")
    void shouldThrowWhenInsufficientFunds() {
        Account sender = new Account(1L, new BigDecimal("50.00"));
        when(accountRepo.findById(1L)).thenReturn(Optional.of(sender));

        AppException ex = assertThrows(AppException.class, () ->
            transferService.transfer(1L, 2L, new BigDecimal("200.00"))
        );
        assertEquals("INSUFFICIENT_FUNDS", ex.getCode());
    }

    @Test
    @DisplayName("T1: Should complete transfer with valid balance")
    void shouldCompleteValidTransfer() {
        Account sender = new Account(1L, new BigDecimal("500.00"));
        Account receiver = new Account(2L, new BigDecimal("100.00"));
        when(accountRepo.findById(1L)).thenReturn(Optional.of(sender));
        when(accountRepo.findById(2L)).thenReturn(Optional.of(receiver));

        TransferResult result = transferService.transfer(1L, 2L, new BigDecimal("100.00"));

        assertTrue(result.isSuccess());
        assertEquals(new BigDecimal("400.00"), result.getSenderNewBalance());
    }
}
```

---

## Running Tests

### Before pushing any code to GitHub, run:

```bash
# Node.js
npm test

# Python
pytest --tb=short

# Java
./mvnw test
```

All tests must be **green** before a pull request is merged. If a test breaks, the code does not merge — this is the team agreement.

---

## What Counts as "Done" (Test Coverage Targets)

For Assignment 1, we target the following coverage on the service layer:

| Service | Target Coverage |
|---------|----------------|
| `TransferService` | ≥ 90% |
| `AuthService` | ≥ 85% |
| `AccountService` | ≥ 80% |
| `TaxService` | ≥ 70% |
| Controllers / Routes | Integration tests only |
| Frontend | Manual testing |

Coverage reports are generated with `npm test -- --coverage` (Jest) or `pytest --cov` (Python).

---

## Alignment with CS415 Assessment Criteria

Implementing TDD directly supports the following marking rubric areas:

| Rubric Criterion | How TDD Helps |
|-----------------|---------------|
| **System quality** — all required features work correctly | Tests catch regressions before demo |
| **Professional expectations** — up-to-date development process management | Tests are living proof of Agile practice |
| **Human Factors** — prototype caters for users' satisfiability | Acceptance criteria from user stories become test assertions |
| **Teamwork** — completion of tasks on time | Failing tests surface integration issues early, not at demo time |

TDD is also directly referenced in the **CS415 Lecture 2** slides under Agile Testing & Extreme Programming (XP) practices.

---

## Related Wiki Pages

- [Architecture](Architecture) — System layers and REST endpoint reference
- [Design Patterns & Error Handling](Design-Patterns-and-Error-Handling) — AppError class, global error handler
- [Sprint Plan](Sprint-Plan) — Test tasks are included in sprint story points
- [User Stories](User-Stories) — Acceptance criteria become the basis of test assertions

---

*Last updated: March 2026 | Group 3*
