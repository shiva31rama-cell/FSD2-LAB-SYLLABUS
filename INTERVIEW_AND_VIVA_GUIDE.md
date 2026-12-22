# FSD2 Lab Syllabus — Project and Viva Guide

## 1. Explain this repository simply

This repository is an organised study and practical-exam resource for a Full Stack Development 2 course. It contains example programs, step-by-step run instructions, a course map, file paths, exam notes and supporting learning material.

It is not one web application. It is a collection of separate lab experiments that teach server-side JavaScript, React and MongoDB.

A concise explanation:

> “I organised the FSD2 practical syllabus into runnable experiment folders. The material covers Express server routes and middleware, EJS forms and sessions, authentication, Mongoose CRUD and REST APIs, React components and state, routing and hooks, and MongoDB operations. I added a handbook and run guides so students can identify the correct file and command during practice.”

## 2. What each part teaches

| Experiments | Main topic | What you should be able to demonstrate |
| --- | --- | --- |
| 01–04 | Express and backend fundamentals | Routes, HTTP methods, middleware, EJS, form data, cookies/sessions, authentication, MongoDB/Mongoose CRUD and REST API behavior |
| 05–09 | React fundamentals | JSX, components, props, state, styling, events, conditional rendering, lists, routing, hooks and shared state |
| 10–11 | MongoDB | Installation/connection, CRUD, databases, collections, records, queries, indexes and aggregation |
| 12 | Integrated practice | Augmented To-do and Quiz-style applications |

Consult the matching experiment README and `EXAM_HANDBOOK.md` for exact files and commands. Some experiments have multiple parts and should be run independently.

## 3. How the learning workflow works

1. Start with `EXAM_HANDBOOK.md` to identify what to run for the practical.
2. Use `LAB_PATHS.md` to locate the correct source file.
3. Read the matching experiment README for the purpose and procedure.
4. Install root-level dependencies when required by the experiment.
5. Run Express programs with Node.js, React programs with their configured npm scripts, and MongoDB shell exercises using `mongosh`.
6. Compare the observed output with the expected output in the handbook/material.
7. Use `COURSE_MAP.md`, `MATERIALS_INDEX.md` and `RUN_GUIDE.md` to navigate the rest of the course.

The experiments are kept separate because they teach different concepts and may use different runtime environments.

## 4. Technology map

- **JavaScript / Node.js:** server-side logic and command-line execution.
- **Express:** HTTP routes, middleware, request processing and server responses.
- **EJS:** server-rendered templates and form examples.
- **React:** component-based browser interfaces and state management.
- **React Router:** client-side navigation examples.
- **MongoDB / Mongoose:** document database, schemas, CRUD and REST API examples.
- **mongosh:** database-shell practicals.
- **Prettier / GitHub Actions:** consistent formatting and automated path/syntax/build validation.

Check the package manifest for the current exact command names; do not assume every lab is started with the same command.

## 5. Useful navigation files

- `EXAM_HANDBOOK.md`: exam-day instructions, exact file paths, commands and common errors.
- `LAB_PATHS.md`: source-file locator.
- `RUN_GUIDE.md`: command quick reference.
- `COURSE_MAP.md`: experiment-to-topic map.
- `MATERIALS_INDEX.md`: index of supporting material.
- `01-.../README.md` through `12-.../README.md`: experiment-level explanations.
- `tools/`: scripts supporting material generation.

## 6. Viva questions

**What is middleware in Express?**  
Middleware is a function that can inspect or modify the request/response flow and either finish the response or pass control to the next middleware.

**What is the difference between GET and POST?**  
GET is generally used to retrieve a resource; POST submits data or requests creation/processing. Real APIs should also use appropriate status codes and validation.

**What is a session?**  
A server-managed state associated with a client, usually referenced through a cookie. Session storage and cookie security settings matter.

**What is the difference between props and state in React?**  
Props are values passed into a component by its parent; state is component-managed data that can change and trigger rendering.

**Why use React Router?**  
It maps URL paths to UI views in a single-page application.

**What is Mongoose?**  
A Node.js library that provides schemas, models, validation and query helpers for MongoDB.

**What is the difference between a MongoDB database and collection?**  
A database contains collections; collections contain documents.

**Why use an index?**  
An index helps MongoDB find matching records more efficiently for supported query patterns, at the cost of additional storage and write work.

## 7. How to demonstrate during an interview

This is an academic lab collection, so use one or two examples to show that you understand the concepts rather than claiming it is a single production platform.

A useful sequence:
1. Start an Express experiment and explain request → middleware → route → response.
2. Show a React component and explain props/state.
3. Show a React routing or hooks experiment.
4. Run a MongoDB CRUD/query example against a local test database.
5. Explain how the handbook maps each syllabus experiment to a file and command.

## 8. Limitations and safe practice

- The repository is a set of educational examples, not a hardened production application.
- MongoDB runtime behavior needs a reachable local server or an authorised Atlas database; syntax/build checks cannot prove live DB behavior.
- Use a disposable practice database for destructive examples.
- Do not commit database passwords, connection strings or student personal data.
- Review commands and understand whether they insert, update or delete records before executing them.
