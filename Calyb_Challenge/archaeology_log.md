# Vendure "Gotchas": What I uncovered

While digging through the Vendure Admin API, I found a few things that weren't immediately obvious from just looking at the UI.

### 1. The "Cents" Multiplication
I saw that $100 must be sent as `10000`. This is a classic "Integer vs Decimal" problem. If the automation engine just sends `100`, the promotion would barely trigger (only for orders over $1). It's a small detail that would break the whole workflow.

### 2. Condition Argument Formatting
Vendure doesn't use simple key-value pairs for conditions. You have to send an array of "ConfigurableOperation" objects. Each one needs a `code` and an `arguments` list. My JSON structure handles this by wrapping the arguments properly, ensuring the GraphQL mutation doesn't fail on type mismatch.

### 3. Dynamic IDs (The "VIP" Group)
The biggest hurdle was the "VIP" group. In the UI, you just pick a name. But the API needs a UUID. Since IDs change between different databases (Demo vs Local), I realized my system has to "Pre-fetch" the group ID by searching for the name "VIP" first. Hardcoding the ID would make the automation useless after a single database refresh.

### 4. Promotion Validation Rules
The API is stricter than the UI. A promotion MUST have either a coupon code or a condition. If I tried to automate a generic discount without adding a condition, the Backend would throw a validation error even if the UI showed "Success" (locally).

