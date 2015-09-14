### Description

This <a href="https://wraps.firebaseapp.com/#/contacts" title="MyApp" target="_blank">app</a> is deployed on <a href="https://www.firebase.com/" target="_blank" title="Firebase Website">Firebase.</a> <strong>Firebase is a cloud-based db system.</strong> This app is the base structure for a single page app that will take in user info and order details. It also comes bundled with the stripe api which will process orders and credit-card info. Best to leave the sensitive handling of payment processing to the pros rather than try and hand-roll it myself. 

This app will eventually evolve to handle the subscription of and order process of a company called <a href="https://wraps.cratejoy.com/" target="_blank">wraps</a> which is currently using cratejoy as there test site. (See Adam's <a href="https://github.com/colabla/colab-dev-guides/wiki/Wraps">cratejoy</a> mark down) This app aims to handle all views without loading another page. Using angular on the front-end there are a lot of neat tricks through the power of angular directives that allow things to be hidden and animated and stripe's payment modal pops-up overlaying the entire page when the user is ready to checkout. 

### Software Used 
* [angular-seed](https://github.com/angular/angular-seed) (angular version 1.4)
* firebase (cloud-based db)
* zurb - foundation
* [ng-stripe-tutorial](https://github.com/airpair/ng-stripe-tutorial)
* [sinatra-stars-and-stripes](https://github.com/itsakap/sinatra-stars-and-stripes)

### Setup
1. Setup an account at <a href="https://www.firebase.com/" target="_blank" title="Firebase Website">Firebase.</a>
2. Create an app from the dashboard. Then click manage app. You will need the url of this db later to sync the app with the db.
3. Download the zip file from [angular-seed](https://github.com/angular/angular-seed) extract all the files from the directory and put them in a new directory that you created. 

<strong>Configure the angular seed app</strong>
* Open directory in your text editor and in file package.json insert ```"firebase": "*"``` inside devDependencies bracket. and add ```<script src="bower_components/firebase/firebase.js"></script>``` at the bottom of index.html below the angular script tags.
* cd into the app directory from terminal run ```sudo npm install``` then type ```npm start``` and go to localhost:8000
* Install Foundation run ```bower install foundation --save```. and put this link at the top of the index.html page ```<link rel="stylesheet" href="bower_components/foundation/css/foundation.css">```
* Open file ```app.js``` and change to the default app name after ```angular.module``` to customize your app in my case I changed it to wrapApp. This instance will be called in the index.html and in view controller change the default app name in those files as well. Delete version, view1, and view2 but leave ngRoute. Change the route name below to ```'/contacts'```. As the point is to save contact info.
* In the directory delete the view2 
