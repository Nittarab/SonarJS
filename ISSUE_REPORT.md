# Issue Report: S2699 False Positives for Supertest `.expect()` in Certain Chaining Patterns

## Summary
The rule `assertions-in-tests` (S2699) still has false positives for supertest's `.expect()` method when used with certain method chaining patterns. While PR [#4636](https://github.com/SonarSource/SonarJS/pull/4636) added support for supertest, the implementation doesn't cover all common usage patterns, particularly those used in NestJS e2e testing.

## Environment
- **eslint-plugin-sonarjs**: 3.0.5
- **ESLint**: 9.39.1
- **Node**: 18+

## Problem Description
The current implementation in `packages/jsts/src/rules/helpers/supertest.ts` checks for supertest assertions using this pattern:

```typescript
/**
 * supertest assertions look like `[supertest instance](...).[HTTP verb](...).expect(...)`, typically:
 * `supertest(application).get('/foo').expect(200)`
 * hence only the first and third values matter, the second one being an HTTP verb irrelevant for assertion detection
 */
return names.length >= 3 && names[0] === 'supertest' && names[2] === 'expect';
```

This logic assumes the FQN (Fully Qualified Name) structure is exactly `supertest.[verb].expect`, but fails when:
1. Multiple `.expect()` calls are chained
2. Additional methods are called between the HTTP verb and `.expect()`
3. The variable name is different from 'supertest' (though this case appears to be partially handled)

## Code Examples with False Positives

### Example 1: Multiple chained `.expect()` calls
```javascript
import supertest from 'supertest';
import { app } from './app';

describe('API Tests', () => {
  it('should validate both content-type and status', () => {
    // This pattern is flagged as having no assertions
    return supertest(app)
      .get('/api/users')
      .expect('Content-Type', /json/)
      .expect(200);
  });
});
```

### Example 2: Common NestJS e2e pattern
```javascript
import * as request from 'supertest';
import { Test } from '@nestjs/testing';

describe('AppController (e2e)', () => {
  let app;

  beforeEach(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('/ (GET)', () => {
    // This pattern may be flagged depending on how the FQN is resolved
    return request(app.getHttpServer())
      .get('/')
      .expect(200)
      .expect('Hello World!');
  });
});
```

### Example 3: Assigned to intermediate variable
```javascript
import supertest from 'supertest';

describe('Complex Test', () => {
  it('should handle intermediate variables', () => {
    const req = supertest(app).get('/api/data');
    // This pattern may be flagged
    return req.expect(200);
  });
});
```

## Expected Behavior
All three test cases above should be recognized as having valid assertions via supertest's `.expect()` method, as:
1. Supertest's `.expect()` method **is** an assertion that throws on failure
2. These are all valid and common patterns in real-world testing
3. Chaining multiple `.expect()` calls is the recommended way to make multiple assertions

## Actual Behavior
Some tests are inconsistently flagged depending on the method chain pattern, with false positives occurring when:
- Multiple `.expect()` calls are chained together
- The FQN becomes deeper than expected (e.g., `supertest.get.expect.expect`)

## Root Cause Analysis
The issue appears to be in the FQN matching logic:
```typescript
return names.length >= 3 && names[0] === 'supertest' && names[2] === 'expect';
```

This check:
1. Requires exactly position 2 to be 'expect'
2. Doesn't account for additional chained methods
3. May fail when the FQN structure differs from the expected pattern

## Suggested Fix
The logic should be updated to check if:
1. The FQN starts with a supertest import (already handled)
2. The call chain contains `.expect()` at any position after the HTTP verb
3. Account for multiple `.expect()` calls in the chain

Possible implementation:
```typescript
function isFQNAssertion(fqn: string | null | undefined) {
  if (!fqn) {
    return false;
  }

  const names = fqn.split('.');
  
  // Check if starts with supertest and contains 'expect' somewhere in the chain
  // after the first call (which is the supertest instance creation)
  return names.length >= 3 && 
         names[0] === 'supertest' && 
         names.slice(2).includes('expect');
}
```

## Additional Context
- This issue was mentioned by @wtospit in PR [#4636](https://github.com/SonarSource/SonarJS/pull/4636)
- Related to incomplete fix in PR #4636
- Affects common NestJS e2e testing patterns widely used in the ecosystem
- Current workaround: Use `// eslint-disable-next-line` comments or disable the rule for e2e test files

## Test Cases to Add
The fixture file should include these patterns:
```javascript
// Should be compliant - chained expects
it('multiple expects', () => {
  return supertest(app)
    .get('/api')
    .expect('Content-Type', /json/)
    .expect(200);
});

// Should be compliant - intermediate variable
it('intermediate variable', () => {
  const req = supertest(app).get('/api');
  return req.expect(200);
});

// Should be compliant - different import name
it('wildcard import', () => {
  return request(app)
    .get('/api')
    .expect(200);
});
```

---

**Would you like me to also prepare a fix for this issue?**
