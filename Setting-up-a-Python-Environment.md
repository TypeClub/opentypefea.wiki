## Text Editor
Yes, I am going to take a whole section to shit on Dreamweaver and convert those who still use it to kick its inbred ass to the curb.
If your coding experience has begun with web development the natural starting point is Dreamweaver. It's already packaged with all the other software you've been using so it seems like a clear choice for most. DW has a number of issues, most relevantly it takes a lot of work to get Python working like it should. I'm here to convince you to switch to a new editor that can do anything you want now or in the future, all in one spot. Personally, I think the largest reason DW gets so much shit is that it feels like it was made by Adobe. Their flagship software is all about visually creating things. Recent iterations of DW attempt to take the code out of coding with all the integration with other Creative Suite software and new ways to visualize your code. The development of DW seems to heavily focus on making coding seem as accessible as possible so maybe more people will try it out, which is great, but some users never leave because other editors seem daunting or unfamiliar. But there are far superior editors out that cost less or are even free. DW is bogged down by so many useless features and runs very poorly and struggles with larger files. After using a well made editor, Dreamweaver will feel just as inbred as Joffrey Baratheon looks and the design view is its golden hair.

What text editor you use is up to you, and usually comes down to personal preference. [Brackets](http://brackets.io/) and [Sublime Text](https://www.sublimetext.com/) are some popular ones that come to mind. If you are unsure of what editor you would like to use, Atom kicks ass. It's extremely versatile and also 100% free and open source. Fun fact: Atom was developed by GitHub! While some of this information is universal across text editors, this wiki will go over Atom specifically. You can get Atom [here](https://atom.io/).

### Make Atom Kick More Ass
Here are some important settings in Atom's preferences panel you should change.

**Core Settings:**  
`Exclude VCS Ignored Paths: ON`

**Editor Settings:**  
`Atomic Soft Tabs: ON`  
`Preferred Line Length: 79`  
`Soft Tabs: ON`  
`Tab Length: 4`  
`Tab Type: SOFT`  

**Packages:**  
Packages are one of my favorite features in Atom. They can be simple ui tweaks or powerful plugins that add new features to make your life much, much easier. You can browse and install new packages under `Preferences>Install` and manage your packages under `Preferences>Packages`.

Under the `Packages` tab, do a search for `tree-view`. Open the tree view settings and turn ON `Hide Ignored Names` and `Hide VCS Ignored Files`.

**Recommended Editor Settings**  
`Font Family:` For me, I have found the default font (`Menlo`), to be annoying to read over longer sessions especially in complex documents. I used `Source Code Pro` for a while until I saw someone suggest `Roboto Mono` and haven't switched since.  
`Scroll Past End: ON`  
`Show Indent Guide: ON`

**Recommended Packages**  
`file-icons` by file-icons  
`minimap` by atom-minimap  
`minimap-highlight-selected` by atom-minimap  
`pigments` by abe33  
If you don't like autocomplete disable `autocomplete-plus`  
Unrelated to what we will be doing, `atom-jade` by merrihew adds [Jade](https://www.npmjs.com/package/jade) language support, an alternate way to write HTML and it's badass especially when paired with [SASS](http://sass-lang.com/)–an alternative to writing CSS. I can't recommend these enough.

**Themes**  
Themes in atom are split into the ui themes and syntax highlighting themes. Theres a ton of good ones out there. This is how I configured my Atom to be easy on the eyes with no bright colors:

UI Theme:  
`atom-material-ui` by atom-material  
`Color: Blue Grey`  
`Contrasting Panels: ON`  
`Panels Cast Shadows: ON`  
`Use Animations: ON`

Syntax Theme:  
`gruvbox-plus-syntax` by Briles  
`Brightness: Dark`  
`Contrast: Soft`  
`Variant: Default`


scroll past end, font, show indent guide
This is just a personal preference, but the default font (Menlo), I have found to be annoying to read over longer sessions especially in complex documents. I used Source Code Pro for a while until I saw someone suggest Roboto Mono and haven't switched since.


Some essentials to install are:

•file-icons
•minimap
•minimap-highlight-selected
•pigments




Some Python packages require a package manager called Pip Installs Packages (pip).

To install pip open terminal and type `sudo easy_install pip` and hit return.

## Preferences


## Extras