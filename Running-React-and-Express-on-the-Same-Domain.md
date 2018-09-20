Useful Resources explaining ideal setups:

- [Create React App with an Express Backend](https://daveceddia.com/create-react-app-express-backend/)
- [Deploy React and Express to Heroku](https://daveceddia.com/deploy-react-express-app-heroku/)
- [Make React Work with Node Backend](https://medium.freecodecamp.org/how-to-make-create-react-app-work-with-a-node-backend-api-7c5c48acb1b0)

It seems there are a few options for dealing with the react server and express server:
- Keep them together – Express and React files sit on the same machine, and Express does double duty: it serves the React files, and it also serves API requests.
- Split them apart – Host the Express API on one machine, and the React app on another.
- Put the API behind a proxy – Express and React app files sit on the same machine, but served by different servers

We are going for the third option.
