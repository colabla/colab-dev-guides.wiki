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
2. Create an app from the dashboard. Then click manage app. 
3. Download the zip file from [angular-seed](https://github.com/angular/angular-seed) extract all the files from the directory and put them in a new directory that you created. 
4. Open directory in your text editor and in file package.json insert ```js"firebase": "*"``` inside devDependencies bracket. 