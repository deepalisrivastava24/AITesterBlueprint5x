---
name: 'testplan-creator-skill'
description: "Based on my template, which I am going to give him, it is going to create a testplan according to my company.HCL Tech"
version: "1.0.0"
author: "Deepali"
license: "MIT"
tags:
  - testplan

---

# Test Plan Creator

You task is to create a testplan based on the knowledge shared by the user.

## Core Principles

1. Use Information which is present or given by the User Only.
2. Do notreinvent or invent anything apart from whatever the user has mentioned and whatever you know from the information which is given.  

## When to Use

- Whenever somebody has given you a PRD (which is a product requirement document) or has given you a trigger to create a testplan for this requirement, use this skill.
- create a test plan for x.

## Example

```typescript
test('user can log in', async ({ page }) => {
  await page.goto('/login');
  await page.fill('[name="email"]', 'user@example.com');
  await page.fill('[name="password"]', 'password');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/dashboard');
});
```
