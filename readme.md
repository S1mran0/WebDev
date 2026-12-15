Note Day 1----------
git status
git add filename
or
add all: git add .
git commit -m "commit message"
git push origin branchName
git pull origin branchName

existing branch: git checkout main
new branch: git checkout -b branchName
git add css/style.css

Note Day 2-------------
    Relative Path: relative path points to files based on the CSS file's own locaation, while absolute paths
     use a complete wed adress or start directly from the website's root folder.
    Abosulate Path: An absolute path points ti fixed loacation regardless of where your CSS file is stored.
 double dot (..) back

 <abc>(tag)
 <html>
 <head> (mind/brain) link css, meta tab
 </head>
    <body>
    </body>
 </html>

 <p> </p> : paragraph
 self closing tag
    <br> :line break

arrtibutes
        <a href="https://www.google.com/"> google </a> : in same tab
        <a href="https://www.google.com/" target="_blank"> google </a> :in new bab
        <img src="./images/potato.jpg" alt=""> : relative

        <img src="./images/potato.jpg" height="100" width="100" alt="">

    <img loading="lazy">
    <img loading=""

   css--------------
   inline:         <img src="./images/Moon.jpg" height="200" width="100" alt="" style="object-fit: cover;">
                  <img src="./images/Moon.jpg" height="200" width="100" alt="" style="object-fit: contain;">
         contain: logo
   external
   internal


   1 REm = 16 px (we use REM)

Box Model:  T R B L 

favicon generator: to generate diff size icon

tr: table row
th: table head
td: table data
col span



# git steps



// git initializtion
git init

//git staged/add

//to stage all
git add .

//to stage only one file
git add index.html

//commit message
git commit -m "Commit messages"

//Push it in remote
git push origin branchName

git push origin fourth-day

--- it will create a Pull Request (PR)
--- Merge it with main in online/remote
--- this will push the changes to main branch


## pull the online main changes to local

// Jump to main branch
git checkout main

// pull the changes from the origin
git pull origin main

<p> block element (nesting)
<span> in line element (no nesting) 
   exception <a> in line element but nesting
symmantic error

display properties:
   display: flex;

   nav menu