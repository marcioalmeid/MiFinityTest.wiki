**Angular 4**

Is based on components, directives, services

##Components

app.component.ts— the component class code, written in TypeScript.

app.component.html— the component template, written in HTML.

app.component.css— the component's private CSS styles.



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

***
##Create app angular 6

### Create new components
ng generate component heroes

Note: This command generate four files:

* heroes.component.ts
1. selector— the component's CSS element selector
2. templateUrl— the location of the component's template file.
3. styleUrls— the location of the component's private CSS styles.

* heroes.component.css  
* heroes.component.spec.ts
* heroes.component.html  

##References:
https://angular.io/tutorial/toh-pt1
https://www.youtube.com/watch?v=cdlbFEsAGXo&list=PLz5rnvLVJX5VQZdTz4MTE52aKto-MoPwB

