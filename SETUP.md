# Firebase leaderboard setup
1. console.firebase.google.com > Add project (name e.g. oryvex) > Build > Firestore Database > Create database (production mode, nearest region).
2. Project settings (gear) > General > Your apps > Web (</>) > Register app > copy apiKey and projectId into const FB in index.html.
3. Firestore > Rules, paste and Publish:
rules_version='2';
service cloud.firestore { match /databases/{db}/documents {
  match /{col}/{uid} {
    allow read: if col.matches('lb_.*');
    allow create: if col.matches('lb_.*') && request.resource.data.keys().hasOnly(['name','score'])
      && request.resource.data.score is int && request.resource.data.score>=0 && request.resource.data.score<=100000
      && request.resource.data.name is string && request.resource.data.name.size()<=12;
    allow update: if col.matches('lb_.*') && request.resource.data.keys().hasOnly(['name','score'])
      && request.resource.data.score is int && request.resource.data.score>=resource.data.score && request.resource.data.score<=100000
      && request.resource.data.name is string && request.resource.data.name.size()<=12;
  }}}
4. Google Cloud Console > APIs & Services > Credentials > your Browser key > Website restrictions > add https://YOURNAME.github.io/*
Note: a browser-only game cannot fully stop fake scores; the rules only limit them to 0-100000.
