## Models

Will use User and Resume tables. Including all resumes of the logged in user through the foreign key on the Resume table.

## API Endpoints

GET - `/user/resume` :<br>
Will run the database query to select all resumes of the logged in user and deliver that information to the front end.

DELETE - `/user/resume/:id` :<br>
Will delete a resume from a users list of created resumes.

PUT - `/user/resume/:id` :<br>
Will edit an existing resume in the users list of resumes.

## React Components

- Component to display each resume in the users list of resumes.
- Edit resume form component
- Button on each resume to edit or delete

## Sketch

<img src="./my-resumes.svg">
