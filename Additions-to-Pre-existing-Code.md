# Main Component
### main.component.tsx
Added additional routes that point to the Revature and location filtered dedicated pages
* http://[relative-path-name]/revature
* http://[relative-path-name]/location

NOTE: Since the front end is deployed remotely to 

http://a05ca03ed94f848dfa2d6ef975d395ff-284278107.us-east-1.elb.amazonaws.com/revoverflow/

revoverflow is to denote the location of the front-end and is therefore considered part of the relative path name and is handled in the attribute basename="/revoverflow" of BrowserRouter

### navbar.component.tsx
Added icons that will redirect to the Revature and location filtered dedicated pages

# Feed Components
### feed-box.component.tsx
Added a visual indicator that a question has been confirmed denoted by a green outline instead of an orange outline

### feed-container.component.tsx
Added filter drop boxes and states that can receive the filter options from the drop boxes. Added a switch statement that will check if a filter is active or not to determine which remote to use

Removed the "Ask a Question" button and moved it to the breadcrumb-bar.component.tsx

# Forum Components
### draftjs.tsx
Added filter drop boxes and states that can receive the filter options from the drop boxes. 

### forum-answer.component.tsx
Added additional fields to the payload to accommodate the addition of filters

### forum-question.component.tsx
Added additional fields to the payload to accommodate the addition of filters

# Pages
### breadcrumb-bar.component.tsx
Added the "Ask a Question" button

# Models
### question.ts
Added additional fields to the model to accommodate the addition of filters

# Remotes
### answer.remote.ts
Added getFilteredAnswers remote to allow for answer filtering 

### internal.axios.ts
Changed the baseURL to point to the remote server

### question.remote.ts
Added getFilteredQuestions and getFilteredUnconfirmedQuestions remotes to allow for question filtering 

# __tests__ -> reducers
### question.reducer.test.ts
Added additional fields to the payload to accommodate the addition of filters

# package.json
Added additional options to the "npm test" script to generate a code coverage report