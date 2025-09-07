# Setting up a project:

### Setup project:

1. Clone github repo - https://github.com/matanlevi201/micro-saas-template
2. Create a new application at clerk - [https://clerk.com/](https://clerk.com/)

### Setup clerk:

1. Create a new application at clerk - [https://clerk.com/](https://clerk.com/)
2. Obtain:
   1. NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
   2. CLERK_SECRET_KEY
3. Replace new application token’s with current ones at env.local

### Setup convex:

1. Create a new project at convex - https://www.convex.dev/
2. On project’s settings → URL & Deploy Key obtain
   1. **Deployment URL =** NEXT_PUBLIC_CONVEX_URL
   2. CONVEX_DEPLOYMENT - example:
      1. **Deployment URL =** zealous-cardinal-140.convex.cloud
      2. Then - CONVEX_DEPLOYMENT = zealous-cardinal-140
3. Replace NEXT_PUBLIC_CONVEX_URL with the **Deployment URL** at env.local
4. Replace CONVEX_DEPLOYMENT with current one at env.local

### Setup convex & clerk:

1. Create a JWT template called ‘convex’ at clerk
2. Copy the **Issuer** URL
3. Go to convex at the project’s settings → URL & Deploy Key - **Environment Variables**
4. Create a new variable called: “CLERK_FRONTEND_API_URL”
5. Set the value of this variable to the **Issuer** obtained from the clerk JWT template

### Run:

1. run npm install
2. run npx convex dev
3. All set! 😉
