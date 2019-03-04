# Documentation with swagger

The app already has a swagger set up. If you are unaware of how swagger works, you can find the link to swagger's documentation here: [Swagger's Basic Structure](https://swagger.io/docs/specification/basic-structure/).

In the project's root directory, you'll find an ```opeanapi.yaml``` file. In that file, you are required to document each route in your endpoint. The format is as found in the openapi.yaml file. See the link here [openapi.yaml documentation sample](https://github.com/andela/apollo-ah-backend/blob/staging/openapi.yaml) see the code format below:

```yaml
openapi: 3.0.0
info:
  title: Author's Haven API
  description: Author's Haven API.
  version: 1.0.0
servers:
  - url: http://localhost:3000/
    description: Development Server
paths:
  /:
    get:
      summary: This is the page served by the browser.
      description: Author's Haven's homepage.
      responses:
        '200':    # status code
          description: A welcome message in JSON
          content: 
            application/json:
              schema: 
                type: array
                items: 
                  type: string

```
**Please note that the paths is a list of the route you end up creating. the route eventually follows like so: ```/user/profile/```**
**The get just below the ```/:``` is the method while the ```/:``` is the route.**
**summary is a summary of the route**
**description is a description of what the route does.**
**content explains the content being served by the route. As seen above, the content is an application/json file**
**Schema is a description of the schema of the response. Type describe the response's data type and Item is a data type String which indicates the items in the response's schema**

Document your endpoint in that file using the swagger structure as stated in the documentation link above. Then add a ```jsdoc``` just above your route like so:

```javascript
/**
 * @swagger
 * /api/:
 *   get:
 *     tags:
 *       - Init
 *     description: Tests the api
 *     produces:
 *       - application/json
 *     responses:
 *       200:
 *         description: A successfull request
 *         schema:
 *           $ref: '#/definitions/User'
 */

router.use("/", require("./users"));

router.use(function (err, req, res, next) {
    if (err.name === "ValidationError") {
        return res.status(422).json({
            errors: Object.keys(err.errors).reduce(function (errors, key) {
                errors[key] = err.errors[key].message;
                return errors;
            }, {})
        });
    }

    return next(err);
});

```

This is the minimum requirement for the swagger documentation. Remember, you need to update both the ```openapi.yaml``` file as well as the ```jsdoc``` above your route.

For further enquiries, please visit the swagger website to see more details on how to document using swagger.
