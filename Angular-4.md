**Angular 4**

Is based on components, directives, services

Installing angular to create a project (https://cli.angular.io)

## Install node.js
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash 
sudo apt-get install -y nodejs

npm (north package manager), already comes with node.js

## Install angular
angular cli (-g = globally )

sudo npm install -g @angular/cli

##verify version
ng -v  (To see version of the Angular)

## Create project
ng new my-infinity-app

cd my-infinity-app

##Start the server public access 
start server | specify the port |  allow public access | avoid the error Invalid Host header
 ng serve --port 4200 --host 0.0.0.0 --disable-host-check


##References:

https://www.youtube.com/watch?v=cdlbFEsAGXo&list=PLz5rnvLVJX5VQZdTz4MTE52aKto-MoPwB
