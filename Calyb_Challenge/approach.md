# My Approach: Reverse-Engineering Software Workflows

Hey! Here's how I tackled this challenge. My goal wasn't just to find the buttons to click, but to figure out the underlying "brain" of Vendure and how it maps to what we see in the UI.

## 1. Finding the "Real" Action (UI to API)
I didn't rely on documentation first. I jumped into the Vendure Admin dashboard, opened the **Chrome Network Tab**, and performed the Black Friday promotion task manually.
- **The Process**: I watched for the `/admin-api` calls. This gave me the exact GraphQL Mutation name (`createPromotion`) and, more importantly, the shape of the data the server expects. 
- **The Heuristic**: Any time the UI changes state, the API is talking. By sniffing these packets, I can map labels like "15% off" directly to the `order_percentage_discount` code in the backend.

## 2. Bridging the "Semantic Gaps"
This was the most interesting part. What a user says and what a machine needs are very different.
- **Money is weird**: I noticed that if I entered $100 in the UI, the API payload showed `10,000`. This is a classic "Cents" vs "Dollars" gap.
- **Conditions as Config**: I realized that Vendure treats conditions as plugins (Configurable Operations). You don't just send a `min_amount` field; you send an array with a specific "code" and "args" structure.

## 3. Generalizing for Any Platform (Salesforce, HubSpot, etc.)
If I have to do this for Salesforce tomorrow, my algorithm is pretty simple:
1. **Network Sniffing**: Catch the payload during a manual action.
2. **Dynamic ID Hunting**: Look for UUIDs in the payload. If they exist, find the "Search" or "List" API for that entity to understand how to fetch them programmatically.
3. **Property Descriptor Brute-force**: If the API isn't clear, I trace the JS bundle's property descriptors to see how labels map to payload keys.
4. **Boundary Testing**: Send small/large/null values to see how the API behaves and what it actually requires vs what the UI defaults to.

