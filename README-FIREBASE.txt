CAMPUSFLOW - FIREBASE HOSTING DEPLOYMENT

1. Extract this folder on your computer.
2. Install Node.js LTS from https://nodejs.org/ if it is not installed.
3. Open this folder in VS Code (the folder containing firebase.json).
4. Open Terminal > New Terminal and run:

   npm install -g firebase-tools
   firebase login

5. Create a Firebase project at https://console.firebase.google.com/ (or choose an existing project).
6. In the VS Code terminal, run:

   firebase use --add

   Select your Firebase project and use the alias: default

7. Deploy the website:

   firebase deploy --only hosting

8. Firebase will print your live URL, usually https://YOUR-PROJECT-ID.web.app

IMPORTANT:
- Deploy from the folder containing firebase.json, not from inside public.
- The public folder contains only the website files. supabase-setup.sql stays outside the public folder.
- Hosting publishes the current frontend. It does NOT by itself activate Supabase cloud login/sync or shared-group backend features; those require a configured Supabase project and credentials.
- Do not put private API keys or service-account JSON files in public.
