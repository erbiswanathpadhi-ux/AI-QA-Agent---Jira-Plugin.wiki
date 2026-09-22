# **The agents**

## Agent 1 — Requirement Agent

Input:

Jira URL

It retrieves:

* Summary
* Description
* Acceptance Criteria
* Comments
* Attachments, where permitted
* Linked issues
* Existing labels/components

Output:

{
  "requirement_summary": "...",
  "acceptance_criteria": [],
  "business_rules": [],
  "ambiguities": [],
  "dependencies": [],
  "questions_for_product": []
}

This agent should not invent requirements.

## Agent 2 — Test Design Agent

Uses the Requirement Agent output.

Generates:

* Positive Tests
* Negative Tests
* Boundary Tests
* Validation Tests
* Integration Tests
* Regression Tests
* Security Tests
* Error Handling Tests

Example:

TC-001
Verify user can reset password using valid email

Precondition:
User account exists

Steps:
1. Navigate to Forgot Password
2. Enter registered email
3. Click Submit

Expected:
Password reset email should be generated.
Agent 3 — Risk Agent

This is where your JEV-style decision layer could become useful later.

For example:

Business Risk        HIGH
Technical Risk       MEDIUM
Regression Risk      HIGH
API Impact           YES
UI Impact            YES
Security Impact      MEDIUM

And:

Regression Required: YES
API Automation: YES
UI Automation: YES
Performance Testing: NO
Security Testing: YES

Instead of asking an LLM to produce a paragraph, this agent can eventually return strongly structured decisions.

## 4. API Agent

This is particularly useful for your work.

The agent can analyse the story and identify:

API Impact
     ↓
Endpoint
     ↓
HTTP Method
     ↓
Request
     ↓
Response
     ↓
Authentication
     ↓
Validation

Then generate RestAssured tests:

given()
    .header("Authorization", token)
    .body(request)
.when()
    .post("/api/resetPassword")
.then()
    .statusCode(200);

Later you can make it understand your existing:

Java + Maven + TestNG + RestAssured framework.

5. Automation Agent

This would generate Playwright + TypeScript automation.

For example:

Jira Story
    ↓
Requirement Agent
    ↓
Test Design Agent
    ↓
Automation Agent
    ↓
Playwright Test

Output:

test('User can reset password', async ({ page }) => {

    await page.goto('/forgot-password');

    await page
      .getByLabel('Email')
      .fill('test@example.com');

    await page
      .getByRole('button', { name: 'Submit' })
      .click();

    await expect(
      page.getByText('Reset link sent')
    ).toBeVisible();

});

This aligns nicely with your goal of learning Playwright + TypeScript while building a real project.

## 6. Zephyr Agent

This should be the controlled agent.

Very important:

AI generates
      ↓
QA reviews
      ↓
QA edits
      ↓
QA APPROVES
      ↓
Zephyr Agent
      ↓
Create Test Cases

Don't allow:

Jira → AI → automatically write 50 tests into Zephyr

without human approval.

Your UI could therefore show:

Generated Test Cases

☑ TC001 Login with valid credentials
☑ TC002 Login with invalid password
☑ TC003 Empty username
☐ TC004 SQL injection validation

        [ EDIT ]

        [ APPROVE ]

        [ PUBLISH TO ZEPHYR ]

This gives you human-in-the-loop AI.

7. The browser extension