Notes:  
clone lesspass repo  
`git clone https://github.com/lesspass/lesspass.git`  
install node  
on ubuntu:  
`sudo apt install nodejs`  
now js files can be run with  
`node <filename>`  
in lesspass/cli there is a script, "cli.js" and a test file "test.js"  
I had to install clipboardy to run cli.js  
`npm install clipboardy`  
then script can be run, but it takes options, try --help to see if it works  
`./cli.js --help`  
read the readme on the cli page (https://github.com/lesspass/lesspass/tree/master/cli) to see more examples.  
you dont need to install it though because you have the script cloned  
replace the command "lesspass" with "./cli.js" to see that they are the same  
  
onto the test file  
you CANNOT simply run  
`node test.js`  
because the test file uses a testing framework called ava (https://github.com/avajs/ava)  
so you need to install ava  
`npx create-ava --next`  
then you should be about to run the test file  
`npm test`  
  