# Personal portfolio

A responsive, single-file portfolio draft using Sam Altman’s public career information as sample content. The layout is intended to be updated with a fresher’s own details for job applications.

## The ask

Build a visually pleasing personal profile showing a name, role, technical skills, education, internship experience, and two projects. Experience and project summaries should explain the work, how it works, and its impact. The page should work on desktop and mobile, support one-handed use, use simple icons and Apple-style system typography, and include a smooth light/dark toggle. All website code should live in one HTML file using HTML, Tailwind CSS, and Alpine.js.

## What was built

- `index.html` contains the markup, styles, icons, and theme logic.
- Blue light and dark themes with a smooth sun/moon switch and saved preference.
- Responsive desktop columns and stacked mobile cards.
- Profile introduction, skills, education, experience, and two selected projects.
- A mobile three-dot menu with section shortcuts.
- Section-heading icons, a mobile experience timeline, numbered project cards, and larger mobile project links.
- System font stack and reduced-motion support.

The sample uses Sam Altman’s professional roles and product examples. His roles replace the requested internship example. The project links lead to product/background pages, since personal GitHub repositories were not verified. Update the sample content and links before using the site for an actual application.

## Run locally

Open `index.html` in a browser. For a local HTTP preview, run this from the project directory if Python is installed.

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8765/`. Tailwind and Alpine are loaded from CDNs, so the interactive theme and menu behavior depend on internet access. Tailwind’s CDN is intended for development.

## Testing

The built-in browser was used to inspect the desktop layout and mobile layouts at 390px and 320px wide. Checks included

- Viewing both light and dark themes.
- Toggling the theme and reloading to check persistence.
- Opening the mobile menu and following About, Experience, Projects, and Education.
- Checking that the menu closes after navigation and that Escape dismisses it.
- Checking the 320px layout for horizontal overflow.
- Reviewing browser console messages. The Tailwind CDN warning appeared, with no JavaScript errors observed.

The user also manually tested each feature. External project URLs were present in the page, but their destination pages were not verified during the browser checks.

## Original prompts

The following prompts are reproduced verbatim in chronological order. Screenshot attachments referenced in the prompts are not included in this repository.

### Prompt 1

```text
lets build a project now. 

the idea is to build a personal profile card webpage (like a portfolio website). this will be used to picture my personal details for showing my learnings and informations relevant to my career / job applications. this webpage should display my name, my technical skills, my role, my education and my previous internship experience ( i am a fresher ). my github projects also can be displayed ( 2 projects is enough ). 

the page should be simple but visually pleasing. this site should have the dark mode / light mode toggle. the toggle button should be smooth. [ button : the button should have the sun / moon icons for showing the users 2 options. the switch between light to dark and vice versa should be smooth and quick as possible. for this we can use Tailwind CSS. ( will mention the simple stack at the end) ] 

this page should be designed for both desktop and mobile versions. many people use mobile as they are easily accessible and handy, so the information placement, the icons , should be very accessible and handy because most of the people use their phone in a single hand so the buttons, the information displayed should be easily reached and interacted when used with single hand. 

all the icons that are used here should be very simple, direct. i dont want the icons shiny, too colorful etc... should be simple. 

now the experience, projects should be displaying a 3 line summary of what i did. what project i did and how does it work and what impact it has. 

font : i really like the apple company's font. lets use that. 

i need all the code in a single file. HTML, Tailwind CSS, Alpine JS. 

for now create a first draft with placeholder information ( for this use sam altmans informations.) use his informations to display them like a portfolio website and then after finalising i will put my details in the site. 

if you have any queries or doubts let me know before starting with the coding. do not code / answer sycophantically. lets begin!!!
```

### Prompt 2

```text
i have attached the screenshots of what you have created. i have given the changes below for both desktop and mobile versions.

overall : use blue color scheme instead of the current orange like color. 

desktop : i dont want any images to displayed there. also the spacing and alignment is not perfect as you can see in the introduction section. the spacing and the alignment are stacking on top of each other. that is not good. also in the header i dont want the about, experience, projects, education. ( anyway as we are displaying them short and simple they are not useful there. ) we can remove that. you have nailed the dark mode toggle. perfect. also one suggestion is that you can use the full page . remove the personal profile tag there. the site itself is for displaying personal profile so lets remove that ). also the logo used in the top left corner ( the coding one) lets remove that also. and instead of "portfolio" write "Sam altman's portfolio" also remove the footer . that also doesnt help with anything. 

mobile : making changes there does the work for detailing overall but the UI needs to change here. the footer and toggle placement are very bad. we can have the about, experience, projects and education shortcuts here but at the top with 3 dots and place the toggle at the top. the present UI is wasting a lot of spaces. 

do one thing. before doing all the changes, use your web search tool for getting some inspiration. especially for mobile. the mobile apps should be very very simple but smooth, visually pleasing. use your web search tool to know about the design principles and then start to work on the 2nd draft.

also at the end we need to test this. keep that in mind for now. lets take of that later. you can do this. take a deep breath and start with the work.
```

### Prompt 3

```text
still there is a lot of space that is getting wasted. do not use icons for all. use only for side headings. also the site should have a character. the site should mean something with the look also. the site should be apealing. the current one doesnt have any thing. go through the design principles and design site.

you are the most experienced software engineer who has literally all the information needed from the internet.
```

### Prompt 4

```text
this doesnt look good at all. the page looks like a slap of text. the previous drafts were nicer than this. so go back to that with this color scheme. the designs should be altered a bit. in the previous drafts, the site was wasting the spaces. ( i meant there were a lot of empty spaces. but the texts were spaced correctly) 

so take those into considerations and come up with the next iterations. 
```

### Prompt 5

```text
remove the box arounnd the 3 dots in the mobile version. you have access with the browser right, test all the things and lets me know if there are any bugs. also use the inbuilt browser to see if you can do this better.( the designs)
```

### Prompt 6

```text
the mobile version site design still looks like a slap of text. use your browser tools to see how it looks and make it readable, accessible and visually pleasing yet having the character of a portfolio website. the important thing about portfolio website is not only showing the details. but how the site looks, feels, tells is very very important as it tells a lot about the developer. so read the initial ask given by me, understand , look the website using your browser tools and edit and test them.
```

### Prompt 7

```text
include a readme file for this project what was the ask and what we have done and how it was tested. ( i also tested each thing manually ) 

also include the prompts which i gave you. do not change or modify the prompts i gave you. 
```
