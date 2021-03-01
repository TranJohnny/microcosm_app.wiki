## Models
The form fields are dependent on the form field model, and if this begins from a template, the template html must be loaded as well

## API Endpoints
GET - `/resume/:id/create`:
Will open the page with resume creation form and resume preview.

DELETE - `/resume/:id/`:
Will delete a resume from a users list of created resumes.

PUT - `/resume/:id`:
Will edit an existing resume in the users list of resumes.

POST - `/resume/`:
Will create a existing resume in the users list of resumes.

## React Components
* Main form components (holds field components)
* Preview component

## Sketch

<img src="./preview.svg">