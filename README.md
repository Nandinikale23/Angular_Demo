STEP 1 — Install Node.js
Why?Angular works on Node.js. Without Node.js Angular cannot run.
https://nodejs.org


step 2- Check Installation

Open CMD and run:  node -v


step 3- Now check npm: npm -v


STEP 4 — Install Angular CLI
Why?Angular CLI helps create and run Angular projects.

Command Open CMD: npm install -g @angular/cli


meaning -g	Global installation
meaning @angular/cli	Angular CLI package


step 5- Check Angular Installation

Run: ng version


STEP 6 — Create Project Folder
Command: mkdir AngularProjects


STEP 7 — Move Inside Folder
Command:  cd AngularProjects


STEP 8 — Create Angular Project
Command: ng new user-app

Angular Questions
Question 1 Would you like to add Angular routing?

Type: y

Question 2

Choose: CSS

Question 3 Would you like to share pseudonymous usage data?

Type: N



STEP 9 — Move Inside Project
Command: cd user-app



STEP 10 — Open VS Code
Command: code .



STEP 11 — Open Terminal in VS Code

Click:Terminal → cmd



STEP 12 — Run Angular Project, Starts Angular development server.
Command: ng serve

Open Browser: http://localhost:4200
Why?



STEP 13 — Create Components
Commands: 
ng g c register
ng g c login
ng g c profile



STEP 14 — Open app.html
File Path: src/app/app.html

Delete everything and write:

<router-outlet></router-outlet>
 
Why?router-outlet displays current page component. Without it pages will not show.



STEP 15 — Open app.routes.ts
File Path: src/app/app.routes.ts

Paste:

import { Routes } from '@angular/router';

import { Register } from './register/register';
import { Login } from './login/login';
import { Profile } from './profile/profile';

export const routes: Routes = [
  { path: '', component: Register },
  { path: 'login', component: Login },
  { path: 'profile', component: Profile }
];



STEP 16 — Open app.config.ts
File Path: src/app/app.config.ts

Replace all code with:

import { ApplicationConfig, importProvidersFrom } from '@angular/core';

import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

import { FormsModule } from '@angular/forms';

export const appConfig: ApplicationConfig = {

  providers: [
    provideRouter(routes),
    importProvidersFrom(FormsModule)
  ]

};



STEP 17 — Fix register.ts
File Path: src/app/register/register.ts

Paste:

import { Component } from '@angular/core';

import { FormsModule } from '@angular/forms';

import { Router } from '@angular/router';

@Component({
  selector: 'app-register',
  imports: [FormsModule],
  templateUrl: './register.html',
  styleUrl: './register.css'
})

export class Register {

  name = '';
  email = '';
  password = '';

  constructor(private router: Router) {}

  registerUser() {

    const user = {
      name: this.name,
      email: this.email,
      password: this.password
    };

    localStorage.setItem('user', JSON.stringify(user));

    alert('Registration Successful');

    this.router.navigate(['/login']);
  }

}




STEP 18 — Fix register.html
File Path: register.html

Paste:

<h2>Register User</h2>

<input type="text"
placeholder="Enter Name"
[(ngModel)]="name">

<br><br>

<input type="email"
placeholder="Enter Email"
[(ngModel)]="email">

<br><br>

<input type="password"
placeholder="Enter Password"
[(ngModel)]="password">

<br><br>

<button (click)="registerUser()">
Register
</button>




STEP 19 — Fix login.ts
File Path: src/app/login/login.ts

Paste:

import { Component } from '@angular/core';

import { FormsModule } from '@angular/forms';

import { Router } from '@angular/router';

@Component({
  selector: 'app-login',
  imports: [FormsModule],
  templateUrl: './login.html',
  styleUrl: './login.css'
})

export class Login {

  email = '';
  password = '';

  constructor(private router: Router) {}

  loginUser() {

    const data: any = localStorage.getItem('user');

    const user = JSON.parse(data);

    if (
      this.email === user.email &&
      this.password === user.password
    ) {

      alert('Login Successful');

      this.router.navigate(['/profile']);

    } else {

      alert('Invalid Email or Password');

    }

  }

}




STEP 20 — Fix login.html
File Path: login.html

Paste:

<h2>Login User</h2>

<input type="email"
placeholder="Enter Email"
[(ngModel)]="email">

<br><br>

<input type="password"
placeholder="Enter Password"
[(ngModel)]="password">

<br><br>

<button (click)="loginUser()">
Login
</button>




STEP 21 — Fix profile.ts
File Path:src/app/profile/profile.ts

Paste:

import { Component } from '@angular/core';

@Component({
  selector: 'app-profile',
  templateUrl: './profile.html',
  styleUrl: './profile.css'
})

export class Profile {

  user: any;

  constructor() {

    const data = localStorage.getItem('user');

    this.user = JSON.parse(data || '{}');

  }

}




STEP 22 — Fix profile.html
File Path: profile.html

Paste:

<h2>User Profile</h2>

<p>
<b>Name:</b> {{user.name}}
</p>

<p>
<b>Email:</b> {{user.email}}
</p>




STEP 23 — Run Project Again
Command: ng serve

Open Browser
http://localhost:4200
