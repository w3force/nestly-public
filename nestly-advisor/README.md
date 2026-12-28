# Nestly Advisor

Nestly Advisor connects Claude to Nestly, a retirement planner. Claude can build a retirement plan with you, explain its projections, compare options such as retiring earlier, claiming Social Security later or changing how you withdraw money, and show the before and after of any change before anything is saved.

Sign in with your Nestly account to work with your saved plans. Without signing in, Claude can still make a temporary plan for you to try.

## What the tools can change

Most tools only read and calculate. These tools change data in your Nestly account:

- **create_plan:** creates a new retirement plan, either a temporary one or one saved to your account when you are signed in.
- **commit_plan_changes:** saves changes to one of your plans. Changes are always previewed first with propose_plan_changes, and are saved only after you confirm.
- **manage_plan:** renames, duplicates, archives, restores, favorites or unfavorites a plan, saves a temporary plan to your account, undoes a change by restoring an earlier version, and creates or revokes share links. A share link lets anyone who has it view that plan, so it is made only when you ask for one.
- **delete_plan:** permanently deletes one of your saved plans. It shows the plan's name first and deletes only after you confirm. A deleted plan cannot be recovered.
- **start_job and manage_job:** start, cancel or resume longer calculations, such as a Roth conversion or withdrawal search, for one of your plans. They save the results to that job and do not change your plan.

Apart from share links, Nestly does not change who can see your plans or your account. It does not send email or messages, publish posts, move money, place trades or make payments. Results are estimates for planning, not financial, tax or legal advice.

## Data it sends

When you use a Nestly tool, Claude sends the tool's inputs to the Nestly server at https://nestlyadvisor.com/mcp. These are your plan details, such as ages, savings, income, spending and the changes you ask about, plus the plan's ID. When you sign in, Claude also sends a sign-in token from your Nestly account (OAuth); Nestly never sees your Claude password.

The server sends back the calculated results: projections, comparisons, previews of changes and job results. Plans saved to your account are stored in your Nestly account. Temporary plans made without signing in are kept for a limited time and then removed.

Nestly runs on Vercel and stores data with Supabase and Upstash. It also sends anonymous usage counts, such as which tool was used and how long it took, to PostHog; these are not tied to you and contain no plan amounts. The server does not send your plan details anywhere else.

The plugin itself runs no code on your computer. It only connects Claude to the Nestly server.

## Server

- Address: https://nestlyadvisor.com/mcp
- Sign-in: OAuth with your Nestly account

## Links

- Website: https://nestlyadvisor.com
- Support: https://nestlyadvisor.com/contact
- Privacy policy: https://nestlyadvisor.com/privacy
- Terms of service: https://nestlyadvisor.com/terms
