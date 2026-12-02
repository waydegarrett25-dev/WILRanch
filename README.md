# Wild Life Ranch website

A responsive, single-page website concept for Wild Life Ranch.

## Included
- Welcome page with ranch introduction and founder welcome
- Four navigation destinations: Cowboys, Cabins, Explore, The Outpost
- Five mature cowboy profiles (ages 52–62), each with history, skills, personality, storyline and horse
- Cabin showcase and ranch exploration sections
- Account creation/login interface mockup
- Responsive desktop and mobile layouts

## Run locally
Open `index.html` in a modern browser. An internet connection is needed for the Google Fonts and remote Unsplash photographs.

## Important: account security
The account form is currently a front-end preview. It does not create accounts, store passwords or authenticate members. Do not publish it as a functioning registration system until it is connected to a secure authentication provider such as Supabase Auth.

## Supabase connection plan
1. Create a Supabase project.
2. Enable Email authentication in Authentication > Providers.
3. Add your project URL and public anon/publishable key to a configuration file.
4. Replace the demo form handler in `app.js` with Supabase `signUp` and `signInWithPassword`.
5. Create protected member pages and apply Row Level Security to member data.
6. Store exclusive media in private Storage buckets and issue signed URLs only to authorized members.

Never put a Supabase service-role key in browser code.

## Before launch
- Replace the sample photography with approved images of the actual fictional/brand characters, horses, cabins and ranch.
- Confirm cabin availability, prices, location and booking process before advertising stays.
- Add Privacy Policy, Terms, contact details and any required business disclosures.
- Review all character details and brand ownership before publishing.
