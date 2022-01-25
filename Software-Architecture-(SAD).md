   ```diff
   - 1 follow the template SAD example.pdf (iCare System Architecture Design)
   - 2 according to the course plan: Completeness of Domain Model, Component Diagram (at least)
   -   An example of Domain Model is the "Figure 1: Content model of an architecture description" in the template. 
       A more reasonable example of Domain Model is in 14th pages of this resource
       https://stg-tud.github.io/eise/WS11-EiSE-07-Domain_Modeling.pdf
   - the component diagram is "Figure 9: iCare components." in the template, which you have added.
   ```

## Introduction
This document provides a high-level overview of the software architecture of the system to-be. The provided diagrams are simple enough to be understood by both business customers, stakeholders, and developers.

## High-level overview
The diagram below illustrates how the application communicates with the backend via Redux store (the centralized state management component). In particular, for most of the events that need to manipulate / access some piece of data, the component will first dispatch an action to the local data storage to be processed, then the local data storage will communicate with the database to update information (if some local states are changed). <br /> <br />
The frontend application is planned to build with Material-UI & Semantic-UI library in order to save time and boost developers' workflow. In addition, the usage of these libraries guarantees that the application will have a consistent look and feel. <br /> <br />
The backend of the system is managed by Firebase (an abstraction layer of Google Cloud) which provides NoSQL database system, user authentication, and some advanced custom functions.

<br />
<img src="https://github.com/SamanthaGuillemette/SOEN390/blob/main/wiki_docs/SAD/High-level%20overview%20system%20diagram.jpg" width="80%" />

## Domain model diagram
The idea of a centralized storage system was derived to simplify the data flow of the system in general. In other words, passing data in any form (either from parent->child or child->parent) inside the component tree can get complicated very quickly as the application's complexity grows. To make a good separation of concern, the system needs to have a centralized storage system outside of the component tree to manage all of its states effectively. <br /> <br />
In this second diagram, the App component is the entry point of the application. Thus, it makes sense to "wrap" the Store Provider service around this root component so that the rest of the component tree has access on all states from the centralized store.

<br />
<img src="https://github.com/SamanthaGuillemette/SOEN390/blob/main/wiki_docs/SAD/Domain%20model%20diagram.jpg" width="80%" />

## Use Case Diagram
   ```diff
   - 1 follow the template SAD example.pdf (iCare System Architecture Design)
       This overview of use cases is good and you can keep it. You can also add descriptions for each use (cases) like the template does.
   ```
The diagram below provides a complete graphical illustration of all possible interactions of a user with the COVID-19 application system. In this case, the four different users include patients, doctors, health officials and immigration officers.

<br />
<img src="https://github.com/SamanthaGuillemette/SOEN390/blob/main/wiki_docs/SAD/Use%20case%20diagram.png" width="80%" />

## Definitions & Acronyms
- React - a reactive frontend UI library in JavaScript.
- Redux - a centralized state management library for web applications.
- Firebase - a complete backend-as-a-service includes Database, Authentication, File Storage.
- Material UI - a customizable UI component library for React.
- Semantic UI - a logical CSS library to build UI components faster.