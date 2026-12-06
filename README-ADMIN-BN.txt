RED SIGNAL ADMIN PANEL — SETUP (Supabase লাগবে না)

১) এই ZIP Extract করে সব ফাইল/ফোল্ডার GitHub repository-র root-এ upload করো। পুরোনো index.html ও player-1.webp...player-5.webp replace হবে।
২) GitHub repository Settings → Secrets and variables → Actions নয়; Vercel Dashboard → তোমার Project → Settings → Environment Variables-এ নিচের ৫টি variable যোগ করো:
   ADMIN_PASSWORD = তোমার নিজের শক্তিশালী Admin password
   ADMIN_SESSION_SECRET = লম্বা random secret (কমপক্ষে 32 অক্ষর)
   GITHUB_TOKEN = GitHub fine-grained personal access token
   GITHUB_OWNER = তোমার GitHub username
   GITHUB_REPO = repository name (যেমন Red-Signal-Esports-team-website)
   GITHUB_BRANCH = main (যদি branch main হয়)
৩) GitHub token বানাতে GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token। শুধু তোমার ওই repository নির্বাচন করে Repository permissions → Contents: Read and write দাও। Token কাউকে দেবে না, website code-এ লিখবে না।
৪) Vercel-এ Environment Variables save করে Deployments → Redeploy করো।
৫) ওয়েবসাইটে /admin.html খুলো। ADMIN_PASSWORD দিয়ে login করো।
৬) Admin panel-এ edit করে SAVE ALL CHANGES চাপো। GitHub-এ commit হবে; Vercel auto deploy করবে।

নোট: প্রথমে ZIP-এর ভিতরের Red-Signal-Esports-team-website-main ফোল্ডারের ভেতরের সবকিছু repository root-এ upload করবে, ফোল্ডারটিকে আরেকটি nested folder হিসেবে নয়। assets/red-signal-logo.webp নামে পুরোনো logo reference এই ZIP-এ ছিল না; admin panel থেকে logo upload করলে সেটি ঠিকভাবে দেখাবে।
