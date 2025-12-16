# Firebase Refresher

## Overview
Often I make test apps / demos and want a quick way to sync data between different devices. One of the easiest ways to do this is via [`Firebase`](https://firebase.google.com/), which is a service offered by `Google`. It allows you to use the "Sign in with Google" system for authentication via `Google OAuth 2.0`. The most common use of this system, once you have signed in, is to read and write data to a database. Often the database you write to is only accessible to your account. In this way you can sync data and access on different devices as long as each device is signed into the same `Google` account

## Accessing Firebase Projects
The `Firebase` [console](https://console.firebase.google.com/) shows you all your `Firebase` projects. When you are on the console page, make sure that the correct `Google` account is signed in

## Project Apps
Each `Firebase` project can hold multiple "apps". It's easy to create a new app from the `Firebase` console and each one will be given a different `appId`. From within an app on the console you can access the `firebaseConfig` object. You can see the `firebaseConfig` object and sample code given for two apps that are children of my project titled "mainframe-storage". The application identifiers are `appId: "1:432631138940:web:916056dd852890f69317f9"` and `appId: "1:432631138940:web:ae5059b05db6b3e09317f9"` respectively

```javascript
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "...",
  authDomain: "mainframe-storage.firebaseapp.com",
  projectId: "mainframe-storage",
  storageBucket: "mainframe-storage.firebasestorage.app",
  messagingSenderId: "432631138940",
  appId: "1:432631138940:web:916056dd852890f69317f9",
  measurementId: "G-18HKHHX6GP"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```

```javascript

// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "...",
  authDomain: "mainframe-storage.firebaseapp.com",
  projectId: "mainframe-storage",
  storageBucket: "mainframe-storage.firebasestorage.app",
  messagingSenderId: "432631138940",
  appId: "1:432631138940:web:ae5059b05db6b3e09317f9",
  measurementId: "G-LXYPVDN1K4"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```

> [!NOTE]
> - An important note to make is that a `Firestore` project may have multiple apps but `const app = initializeApp(firebaseConfig); const firestore = getFirestore(app)` for two different `firebaseConfig` objects where both are apps from the same project will both return `Firestore` instances that point to the same backend database
> - The main point of this is that you will still need to manually decide where data is stored within the database, it is not handled by the application name or `appId`. In a sense the `appName` argument passed in `const app = initializeApp(firebaseConfig, appName);` is *mostly* ceremonial

> [!NOTE]
> - Application name and ID is probably more useful for analytics. Though if you are careful to maintain references manually the name can be used to organise documents in the database

## Adding Firebase to JavaScript via CDN
You can import `Firebase` via `CDN` either in the `HTML` or the `JavaScript`. Generally I prefer to use the `import` keyword in the `JavaScript` (`ECMAScript 2015` / `ES6`) so that's what this refresher will focus on

The `CDN` imports that I get the most mileage out of are below, you may not need all of them for every project, and may need ones not listed so this is not an exhaustive list. You will notice the `12.2.1` in each `URL`, this is the version number and it's best to check what the current version is before just blindly copy and pasting the code below!

```javascript
import {
    initializeApp
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-app.js";

import {
    getAnalytics
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-analytics.js";

import {
    getAuth,
    onAuthStateChanged,
    signInAnonymously,
    updateProfile
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-auth.js";

import {
    getFirestore, 
    doc, 
    setDoc, 
    getDoc, 
    getDocs, 
    updateDoc, 
    deleteDoc, 
    collection
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-firestore.js";

import {
    getDatabase,
    ref,
    get,
    set,
    remove,
    push,
    onValue,
    onChildAdded
} from 'https://www.gstatic.com/firebasejs/12.2.1/firebase-database.js';
```

In addition to the above you will need to add the `firebaseConfig` object which is mentioned [here](#firebase-project-apps). The `firebaseConfig` object is information used to connect to *your* `Firebase` project and app specifically. It's meant to be public as authentication is handled via `Google` authentication and manually set `Firebase Security Rules` rather than just keeping the API key secret

## Writing Data to Firestore Database
As mentioned in a note above, the application name and `appId` don't actually do anything to control where files are stored for your project. All apps have access to the same `Firestore` and, as such, you need to be careful about where files are being stored

For a previous project, documents would be written to `users/{userId}/apps/{appName}/{collectionName}/{documentName}` and the function signature would be something like `async writeDocument(collectionName, documentName, documentData)`

Assuming that `writeDocument` is a method of an object with a `.auth` attribute you'd find some variant of the code below useful when writing data as a document in the database

```javascript
const userId = this.auth.currentUser.uid;
const docPath = `users/${userId}/apps/${this.appName}/${collectionName}/${documentName}`;
const docRef = doc(this.db, docPath);
await setDoc(docRef, documentData);
```

## Firestore Security Rules
As an extension of the section [here](#writing-data-to-firestore-database), you need to make sure that access to data is locked down via `Firestore Security Rules`. You need to ensure users can't access each others' data

An example of the security rules for a previous project can be found below, they are not to be used verbatim and may even be dangerous - but it shows roughly the syntax used. The project in question has users as the top level, but you could have apps at the top level and then sort by user per app if you wish

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
  
    // allow user to read/write any document or subcollection under their apps
    match /users/{userId}/apps/{appName}/{path=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
  }
}
```

The general structure of the database was something akin to the diagram below
```text
users/
├── 9iLmTQskE6QZcHwlwG5PaX831jW2/
│   └── apps/
│       ├── firebase-wrapper/
│       └── test-app/
└── Whsalu2nU8TnOVwv0xZiCvzFgR33/
    └── apps/
        └── test-app/
```

[!NOTE]
> - Just because you have robust `Firestore Security Rules` does not mean that the data is fully protected. The `Firestore` itself is stored in plain text, and the owner of the project is able to read data for all users exactly as it was sent to the database. In some cases you may wish to implement encryption and decryption on the client side, or set up a real server that handles this

## Firestore vs Realtime Database
Both services are offered by `Firebase`, they're both variants of a database system. To use `Firestore` you'd use `import ... from "https://www.gstatic.com/firebasejs/12.2.1/firebase-firestore.js"`, and for `Realtime Database` you'd use `import ... from "https://www.gstatic.com/firebasejs/12.2.1/firebase-database.js"`. There are subtle differences to how you might read or write to these that I won't explore in depth. In simple terms `Firestore` is a more structured "filesystem" style database with a complex query system that scales well and encourages nested data. `Realtime Database` is more of a `JSON` tree style database with live updating, best used for immediate communication between devices as it pushes changes immediately - not intended to scale as much, and encourages flat or simple data.

## Miscellaneous
- The notes in this document are for "vanilla" `JavaScript` / `HTML` sites, without build-tools. The general concepts can still be applied to other site-building methods
    - This means that imports are done via `CDN` and there are no type hints, which can be a bit annoying. Though it is not impossible to have a bit of a hybrid with your own manually written `TypeScript` files
- I have a few projects that have made use of `Firebase` but one that has a bit of documentation is [here](https://github.com/scarletti-ben/firebase-wrapper). I have not checked it for any errors but the site I built around it functions as intended
- There is a design philosophy decision when picking between `users/` as the top level of the database and `apps/`. It can affect how easy some queries are to make, and make it easier or harder for users to access their data across different apps
    - You can also implement a hybrid approach with `users/` and `apps/` with some data existing in both
- The way the `Firestore` database works means it goes collection/document/collection/document. Collections have documents, and documents have collections as well as fields. A collection can be thought of as a folder, a container that holds documents, it cannot hold data directly. The collections that are children of documents are "subcollections" of sorts

# Examples
The simplest working example with next to no features can be seen below, just substitute the correct information into `firebaseConfig` and make sure you have a `.html` file that correctly loads a `script.js` file that mirrors the code block. You will notice that app name references are not in the demonstration as they're not entirely important most of the time, especially for demonstration purposes

```javascript
// < ======================================================
// < Imports
// < ======================================================

import {
    initializeApp
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-app.js";

import {
    getAuth, 
    GoogleAuthProvider,
    signInWithPopup
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-auth.js";

import {
    getFirestore
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-firestore.js";

// < ======================================================
// < Declarations
// < ======================================================

/**
 * Firebase configuration object, abridged for this demo
 * 
 * @type {Object}
 * @property {string} apiKey - Firebase API key
 * @property {string} authDomain - Domain for Firebase Authentication
 * @property {string} projectId - Unique identifier for the Firebase project
 */
const firebaseConfig = {
    apiKey: "...",
    authDomain: "project-name.firebaseapp.com",
    projectId: "project-name"
};

// ~ ======================================================
// ~ Entry Point
// ~ ======================================================

// ? Run callback when all resources have loaded
window.addEventListener('load', async () => {

    // Initialise Firebase
    const app = initializeApp(firebaseConfig);

    // Get Firebase Authentication instance for the user
    const auth = getAuth(app);

    // Get Firestore database instance for the project
    const database = getFirestore(app);

    // Create Google OAuth 2.0 provider instance 
    const provider = new GoogleAuthProvider();

    // Attempt to log user in via the authentication provider
    try {
        const result = await signInWithPopup(auth, provider);
        const user = result.user;
        console.log('Signed in as:', user.email);
    } catch (error) {
        console.error('Sign-in error:', error);
    }

});
```

A slightly more complex example can be seen below with a login and logout button / system

```javascript
// < ======================================================
// < Imports
// < ======================================================

import {
    initializeApp
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-app.js";

import {
    getAuth,
    GoogleAuthProvider,
    signInWithPopup,
    onAuthStateChanged,
    signOut
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-auth.js";

import {
    getFirestore
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-firestore.js";

// < ======================================================
// < Declarations
// < ======================================================

/**
 * Firebase configuration object, abridged for this demo
 * 
 * @type {Object}
 * @property {string} apiKey - Firebase API key
 * @property {string} authDomain - Domain for Firebase Authentication
 * @property {string} projectId - Unique identifier for the Firebase project
 */
const firebaseConfig = {
    apiKey: "...",
    authDomain: "project-name.firebaseapp.com",
    projectId: "project-name"
};

// < ======================================================
// < Element Queries
// < ======================================================

/** 
 * Record of queried elements from the DOM
 */
const queries = {

    /** @type {HTMLDivElement} */
    page: document.getElementById('page'),

    /** @type {HTMLDivElement} */
    login: document.getElementById('login-button'),

    /** @type {HTMLDivElement} */
    logout: document.getElementById('logout-button'),

}

// ~ ======================================================
// ~ Entry Point
// ~ ======================================================

// ? Run callback when all resources have loaded
window.addEventListener('load', async () => {

    // Initialise Firebase
    const app = initializeApp(firebaseConfig);

    // Get Firebase Authentication instance for the user
    const auth = getAuth(app);

    // Get Firestore database instance for the project
    const database = getFirestore(app);

    // Create Google OAuth 2.0 provider instance
    const provider = new GoogleAuthProvider();

    // Declare user instance
    let user;

    // Firebase listener that fires on page load or when user authentication state changes
    onAuthStateChanged(auth, (currentUser) => {

        if (currentUser) {
            console.log(`User signed in: ${currentUser.email}. Enabling logout button`);
            user = currentUser;
            queries.login.classList.add('disabled');
            queries.logout.classList.remove('disabled');

        } else {
            console.log('No user signed in. Enabling login button');
            queries.login.classList.remove('disabled');
            queries.logout.classList.add('disabled');
        }

    });

    // Add listener to the login button
    queries.login.addEventListener('click', async () => {
        const disabled = queries.login.classList.contains('disabled');
        if (disabled) return;

        // Attempt to log user in via the authentication provider
        try {
            const result = await signInWithPopup(auth, provider);
            user = result.user;
            console.log('Signed in as:', user.email);
        } catch (error) {
            console.error('Sign-in error:', error);
        }

    });

    // Add listener to the logout button
    queries.logout.addEventListener('click', async () => {
        const disabled = queries.logout.classList.contains('disabled');
        if (disabled) return;

        // Attempt to log user out via the authentication provider
        try {
            await signOut(auth);
            console.log('Signed out');
        } catch (error) {
            console.error('Sign-out error:', error);
        }
        
    });

});
```

```javascript
/**
 * Wrapper for `Firestore` database access
 * 
 * @module firestore-wrapper
 * @author Ben Scarletti
 * @since 2025-12-09
 * @see {@link https://github.com/scarletti-ben}
 * @license MIT
 */

// < ======================================================
// < Imports
// < ======================================================

import {
    initializeApp
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-app.js";

import {
    getAuth,
    GoogleAuthProvider,
    signInWithPopup,
    onAuthStateChanged,
    signOut
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-auth.js";

import {
    getFirestore,
    doc,
    getDoc,
    setDoc,
    enableIndexedDbPersistence
} from "https://www.gstatic.com/firebasejs/12.2.1/firebase-firestore.js";

// < ======================================================
// < FirestoreWrapper Class
// < ======================================================

/** 
 * Wrapper for `Firestore` database access
 * - Handles login via Google OAuth 2.0
 * - Write and read data at `users/{user}/apps/{application}/documents/${key}`
 */
class FirestoreWrapper {

    /**
     * @param {string} name - Name of the app for database paths
     * @param {object} config - The `firebaseConfig` object
     */
    constructor(name, config) {
        this.name = name;
        this.config = config;
        this.app = null;
        this.auth = null;
        this.db = null;
        this.user = null;
    }

    /**
     * Wrapper method for `Firebase` `onAuthStateChanged`
     * 
     * @param {(user: User) => void} func - Callback function with user argument
     */
    onUserChange(func) {
        onAuthStateChanged(this.auth, func);
    };

    /**
     * Initialise the `FirestoreWrapper` instance
     * - Updates `this.user` if an authenticated user is found
     * - Enables offline persistence via `IndexedDB`
     */
    async init() {
        this.app = initializeApp(this.config, this.name);
        this.auth = getAuth(this.app);
        this.db = getFirestore(this.app);
        await enableIndexedDbPersistence(this.db).catch(error => {
            console.warn('Error enabling offline persistence:', error);
        });

        // Add a listener to authentication changes, updates `this.user`
        // ! Fires on on page load as well as on authentication change
        this.onUserChange((user) => {
            this.user = user;
        });

    }

    /**
     * Login function to authenticate user via `Google OAuth 2.0`
     * 
     * @returns {UserCredential} `Firestore` user credential object
     */
    async login() {
        if (this.user) return this.user;
        const provider = new GoogleAuthProvider();
        const result = await signInWithPopup(this.auth, provider);
        return result.user;
    }

    /**
     * Logout function to remove authenticated user
     */
    async logout() {
        if (!this.user) return;
        await signOut(this.auth);
    }

    /**
     * Authentication check to see if there is a currently authenticated user
     * 
     * @throws If there is no currently authenticated user
     */
    async authCheck() {
        if (!this.user) throw new Error('User not authenticated');
    }

    /**
     * Generate a `Firestore` document reference for a given key
     * 
     * @param {string} key The key or name for the document
     * @returns {DocumentReference} The `Firestore` document reference
     * @throws If there is no currently authenticated user
     */
    reference(key) {
        this.authCheck();
        const path = `users/${this.user.uid}/apps/${this.name}/documents/${key}`;
        const reference = doc(this.db, path);
        return reference;
    }

    /**
     * Write data to a `Firestore` document
     * 
     * @param {string} key - The document key
     * @param {Object} data - The data to write to the document
     * @param {boolean} replace - Option to replace data, otherwise merge [true]
     * @returns {Promise<void>}
     */
    async write(key, data, replace = true) {
        const reference = this.reference(key);
        await setDoc(reference, data, { merge: !replace });
    }

    /**
     * Read data from a `Firestore` document
     * 
     * @param {string} key - The document key
     * @returns {Promise<Object|null>} The document data, or null if the key does not exist
     */
    async read(key) {
        const reference = this.reference(key);
        const snap = await getDoc(reference);
        return snap.exists() ? snap.data() : null;
    }

}

// > ======================================================
// > Exports
// > ======================================================

export { 
    FirestoreWrapper
};
```

```javascript

// < ======================================================
// < Imports
// < ======================================================

import { 
    FirestoreWrapper
} from "./modules/firestore-wrapper.js";

// < ======================================================
// < Declarations
// < ======================================================

/**
 * Application name used in `Firestore` document paths
 * @type {string}
 */
const APP_NAME = '2025-09-12T13-50';

/**
 * Firebase configuration object, abridged for this demo
 * 
 * @type {Object}
 * @property {string} apiKey - Firebase API key
 * @property {string} authDomain - Domain for Firebase Authentication
 * @property {string} projectId - Unique identifier for the Firebase project
 */
const firebaseConfig = {
    apiKey: "...",
    authDomain: "project-name.firebaseapp.com",
    projectId: "project-name"
};

// < ======================================================
// < Element Queries
// < ======================================================

/** 
 * Record of queried elements from the DOM
 */
const queries = {

    /** @type {HTMLDivElement} */
    page: document.getElementById('page'),

    /** @type {HTMLDivElement} */
    login: document.getElementById('login-button'),

    /** @type {HTMLDivElement} */
    logout: document.getElementById('logout-button'),

}

// ~ ======================================================
// ~ Entry Point
// ~ ======================================================

// ? Run callback when all resources have loaded
window.addEventListener('load', async () => {

    // Create and initialise a `FirestoreWrapper` instance
    const wrapper = new FirestoreWrapper(APP_NAME, firebaseConfig);
    await wrapper.init();

    // Add listener for user authentication changes
    wrapper.onUserChange((user) => {
        if (user) {
            queries.login.classList.add('disabled');
            queries.logout.classList.remove('disabled');

        } else {
            queries.login.classList.remove('disabled');
            queries.logout.classList.add('disabled');
        }
    });

    // Add listener to the login button
    queries.login.addEventListener('click', async () => {
        const disabled = queries.login.classList.contains('disabled');
        if (disabled) return;
        await wrapper.login();
        await wrapper.write('test', { title: 'test', description: 'test' });
        const test = await wrapper.read('test');
        console.log(`Read and write result:`, test);
    });

    // Add listener to the logout button
    queries.logout.addEventListener('click', async () => {
        const disabled = queries.logout.classList.contains('disabled');
        if (disabled) return;
        await wrapper.logout();
    });

});
```

# Project Metadata
```yaml
---
title: "Firebase Refresher"
date: "2025-09-12T13-50"
description: ""
categories: [
  webdev
]
tags: [
  html, css, javascript, firebase, firestore, google oath 2.0, database, authentication
]
---
```