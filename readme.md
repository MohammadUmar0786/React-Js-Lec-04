<!--Let's understand about "Vite bundler" how to use it-->
=> Vite is fast than parcel
=> Vite is trending now, using mostly.

<!-- Vite install step -->
1. npm create vite@latest => vite install in our project
=> Then it ask about project name, which technology you will use in your project, can select accordingly.
=> Same, like in parcel it's asking name when we install it.
=> Saari files aagyi apni with package.json & index.html, html file bhi create nhi krni pdi apne ko.
=> Isme apni js file as "jsx" mention rheti h in "src" folder
=> 2 jsx file will be there => "App.jxs" & "main.jsx"
=> "main.jsx" which link with our index.html.

<!-- Difference btw "dependencies" & "devDependencies" -->
=> We have not discussed these 2 things in parcel bundler. It's present there also.
=> If we check "package.json" file, there are these 2 dependencies present.
=> Normal "dependencies" k baare mein to humne jaana h wo jo apne project mein use hogi and production k time bhi jaayegi.
=> But, this "devDependencies" apne production k saath mein nhi jaati. isme wo saari cheeze aati h jo project mwin apne kaam aayegi but wo bas project tk hi important h, production mein inki need nhi h. Like:- Parcel & vite, babel and etc.
=> Means, bundler, babel wgrh apna kaam kr ke de denge apne ko apne project k liye, so ab need nhi h production mein iski.

<!-- Install node modules => where all depenencies present -->
=> cd project_name => like here => cd vite-project
=> npm install => node module installed, ab isme saare apni dependencies present hogi.
=> Saari dependencies isme according to json file present rhegi. means json file mein jo saari dependencies likhi h wo download kr lega node module apne andar.

<!-- Project run -->
=> Means jese apne krte the parcel mein local host run, ussi ka mtlb h project run krna aur show krna apne browser pr.
=> npm run dev => Command to run project(local host server)

# So, Yha vite mein hume alag se nhi krne pde download react, reactdom, package.json ad etc. Yhe directly hume mil gye bas ek command run kri "npm create vite@latest" & one for node modules "npm install".

<!-- Doubt -->
=> Let suppose kisi company mein gye aap aur aapko smjh nhi aarha unke code mien kese kya run krna h, jes eyha to docs padh ke kr liya but wha kese krenge ?

<!-- Solution -->
1. Go to "package.json" file
2. Check "scripts" there,:-

   "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
3. Ab kya krna h, ab to easy h. Jo bhi likha h iss scripts mein as "key", like dev, build, lint, preview. Inn sabko run kr lenge acc to need with "npm" command with "run".
4. Like:-
   1. Vite run => npm run "dev" or npn run "start"
   2. Build folder create => npm run build 

<!-- Advantage of this script in json -->   
=> We can change command also according to us.
=> Jese koi bhaut muskil complex command h jisko yaad krna muskil h aapke liye toh uska "key: name change kr do.
like:- "cool": "......"

<!-- Hence, yhe tha apna vite ke baare mein, if want to use vite rather than parcel-->
=> But we will use parcel in this course.