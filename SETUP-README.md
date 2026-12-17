# Iowa Boys Basketball — members-only site

This repository holds **only the sign-in page**. All rankings, scores, rosters, stats and stories live in a
**private Supabase storage bucket** and load only after a person signs in with their own account.

Do **not** put `app.html` or any `.json` data files in this repository. They go in Supabase (step 2).

---

## 1. Create the Supabase project (free)
1. Go to https://supabase.com, sign up, and click **New project**. Pick any name, a strong database password (save it in your password manager) and the region closest to Iowa (e.g. *Central US*).
2. Wait about a minute for the project to start.

## 2. Create the private bucket and upload the site files
1. In the left menu click **Storage → New bucket**.
2. Name it exactly `site-data`. Leave **Public bucket OFF**. Click **Create**.
3. Open the bucket and upload the 5 files from the `supabase-upload` folder:
   `app.html`, `rosters.json`, `stats.json`, `articles.json`, `players.json`.

## 3. Allow signed-in users (and only them) to read the files
1. Left menu: **SQL Editor → New query**.
2. Paste this and click **Run**:

```sql
create policy "Signed-in users can read site data"
on storage.objects for select
to authenticated
using ( bucket_id = 'site-data' );
```

Nobody who is signed out can read anything in the bucket. Only you (in the dashboard) can upload or change files.

## 4. Make accounts invitation-only
1. **Authentication → Sign In / Providers** (older dashboards: **Authentication → Providers → Email**).
2. Turn **OFF** "Allow new users to sign up". Keep the **Email** provider itself ON.

## 5. Copy your two public values into `index.html`
1. **Project Settings → API** (or **API Keys**).
2. Copy the **Project URL** and the **publishable** key (older dashboards call it the **anon public** key).
3. Open `index.html` in this repository (click it, then the pencil ✏️ icon) and replace
   `PASTE_YOUR_PROJECT_URL_HERE` and `PASTE_YOUR_PUBLISHABLE_ANON_KEY_HERE`. Commit the change.

> These two values are meant to be public. **Never** paste the `service_role` / secret key anywhere in this repository.

## 6. Turn on GitHub Pages
1. In this repository: **Settings → Pages**.
2. **Source: Deploy from a branch**, **Branch: main**, folder **/(root)**, then **Save**.
3. After 1–2 minutes the page shows your site link, e.g. `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## 7. Tell Supabase where the site lives (needed for invite and reset emails)
1. Supabase: **Authentication → URL Configuration**.
2. **Site URL**: your GitHub Pages link from step 6 (ending with `/`).
3. **Redirect URLs**: add the same link.

## 8. Add people
Each person gets their own email and password. Two ways:

**A. Create the account yourself (best for adding several people at once)**
1. **Authentication → Users → Add user → Create new user**.
2. Enter their email and a temporary password, and tick **Auto Confirm User**.
3. Give them the temporary password privately (in person, by text, or by phone; not in a group email).
4. After signing in they click **Change password** (bottom-right corner of the site) and pick their own.

**B. Send an invitation email**
1. **Authentication → Users → Add user → Send invitation**, enter their email.
2. They click the link in the email, set their own password on your site, and are signed in.

> Supabase's built-in email sender only sends **2 emails per hour** (invites and password resets combined).
> Use option A for most people, or connect your own email sender under **Authentication → Emails → SMTP Settings**
> if you want invitations and "Forgot your password?" emails to flow freely.

To remove someone: **Authentication → Users**, click the user, **Delete user**. Their access ends immediately.

---

## Weekly update
After the Monday update, upload the new versions of the 5 files to the `site-data` bucket
(open the bucket, upload, and choose to overwrite). The sign-in page in this repository does not change.

## Free-tier note
Free Supabase projects that see very little activity over 7 days are paused (Supabase emails you a warning first).
Regular use by your members keeps it awake. If the site ever stops loading, open the Supabase dashboard,
select the project and click **Resume project**; nothing is lost.
