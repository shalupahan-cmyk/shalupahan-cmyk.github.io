# Batemulla NFS — Online Website Setup (සිංහල)

මේ project එක **web game** එකක්. Publish කළාට පස්සේ ක්‍රීඩකයන්ට ZIP extract කිරීමක්, Node.js හෝ `npm` install කිරීමක් අවශ්‍ය නැහැ. Chrome / Edge / Safari වැනි modern browser එකක website link එක open කළාම play කරන්න පුළුවන්.

## GitHub Pages මඟින් online publish කිරීම

1. GitHub එකේ `batemulla-nfs` වගේ අලුත් **Public repository** එකක් හදන්න.
2. මේ project folder එකේ **ඇතුළත තියෙන සියලුම files සහ folders** repository root එකට upload කරන්න. `package.json`, `index.html`, `src/`, `public/` සහ `.github/` repository එකේ මුල් මට්ටමේම තිබිය යුතුයි. `Batemulla-NFS/` කියන අමතර parent folder එකක් ඇතුළට දාන්න එපා.
3. Upload කර commit කරන්න. Default branch එක `main` හෝ `master` විය යුතුයි.
4. Repository එකේ **Settings → Pages → Build and deployment → Source** වෙත ගොස් **GitHub Actions** තෝරන්න.
5. Repository එකේ **Actions** tab එකට යන්න. `Deploy Batemulla NFS` workflow එක build කර publish කරයි. පළමු build එක අවසන් වූ පසු Pages settings හෝ workflow deployment summary එකේ website URL එක පෙන්වයි.
6. ඒ URL එක phone, tablet, laptop, PC ඕනෑම එකක share කර open කරන්න. Website එක HTTPS නිසා සහය දක්වන phone/browser වල gyroscope permission එකත් ලබාගත හැක.

ඊළඟ වතාවේ code වෙනස් කර `main` / `master` branch එකට push කළාම website එක නැවත build සහ deploy වේ. Player කෙනෙකුට කිසිම command එකක් run කරන්න අවශ්‍ය නැහැ.

## වැදගත්

- Solo driving game එක static hosting එකෙන් ක්‍රියා කරයි.
- Game එකේ invitation-based two-player/private-drive feature එකට `/api/drive` endpoint එක සහ වෙනම Worker + database backend එකක් අවශ්‍යයි. GitHub Pages පමණක් එම multiplayer server එක ලබා දෙන්නේ නැහැ. ඒ backend එක වෙනම configure කරන තුරු එම mode එක භාවිත කළ නොහැක.
- GitHub repository එක Public කළොත් source code එකත් public වේ.
- Website එක publish කළ පසු ක්‍රීඩකයන්ට source ZIP එකක් download කර run කිරීමට අවශ්‍ය නැහැ.
