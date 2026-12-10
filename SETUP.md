# Five Minutes setup (browser only)

## 1. Supabase (database)
1. Create a project at supabase.com.
2. SQL Editor > paste all of schema.sql > Run (once).
3. Authentication > Sign In / Providers > turn ON "Allow anonymous sign-ins".
4. Project Settings > API: copy the Project URL and the anon public key.

## 2. Edit index.html
Replace SUPABASE_URL and SUPABASE_KEY near the top of the script with those two values.
Use the anon key only, never the service_role key.

## 3. Azure Translator (translation)
1. At portal.azure.com create a "Translator" resource, pricing tier Free F0.
2. Open "Keys and Endpoint": copy KEY 1 and the region.
Without this step the chat still works, just without translation.

## 4. GitHub + Vercel
1. Create a GitHub repo. Upload index.html and the api folder (drag and drop; keep api/translate.js inside api).
2. vercel.com > Add New Project > import the repo.
3. Add environment variables: AZURE_KEY, AZURE_REGION, SUPABASE_URL, SUPABASE_KEY.
4. Deploy. (GitHub Pages will not run the translator, so use Vercel.)

## 5. Test
Open the site in a normal window and a private window, and start a chat in both.

## Moderation (check daily, in Supabase Table Editor)
- reports: read the transcripts.
- bans: add a user id to ban; delete a row to unban.
- 3 different reporters in a day bans a user automatically.
