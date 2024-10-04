# Create a new API request

There are 4 folders you should worry about when creating a new API request
1. [routes](https://github.com/Danlif1/basic-ts-server/wiki/Create-API-request/routes)
2. [controllers](https://github.com/Danlif1/basic-ts-server/wiki/Create-API-request/controllers)
3. [models](https://github.com/Danlif1/basic-ts-server/wiki/Create-API-request/models)
4. [services](https://github.com/Danlif1/basic-ts-server/wiki/Create-API-request/services)

## routes
The first thing to do is copy-and-paste the file in routes/register.ts <br/>
rename it to be what you want the new API request to do in general. (The file name will be mentioned as [file_name] from now on)<br/>
(Most likely you will want to have a few API requests all handling the same data more or less) <br/>
For almost all API requests you can use one of these two pieces of code:
```
[file_name]Router.[action]('[path]', [file_name]Controller.[function_name]);
[file_name]Router.[action]('[path]', authenticateToken, [file_name]Controller.[function_name]);
```
The first line of code will allow everyone to call it. <br/>
The second line of code will allow only registered users to call it.

[action] will usually be one of 5: get, post, delete, put, and patch. <br/>
### The convention is:
1. Wanting to get something without changing anything in the backend (Also having no body), you send a get request <br/>
2. Wanting to add something to the database or send something with a body, you send a post request <br/>
3. Wanting to delete something from the database, you send a delete request <br/>
4. Wanting to completely change an object in the database you send a put request <br/>
5. Wanting to partiality change an object in the database you send a patch request

[path] is dependent on what you wrote in app.ts,
For example for the register.ts I used:
```
app.use('/api', registerRouter);
```
This means that from now on everything in [path] will be concatenated with /api at the start. <br/>
Most of the time you would want to use /api to help the browser understand it is an API request and not a new page request.

## controllers
You would export this file to the routes file under the name [file_name]Controller. <br/>
This file gets the raw API request and parses it into the variables needed to complete the request. <br/>
For example:
```
async function registerUser(req: Request, res: Response): Promise<Response> {
  if (!req.body.username || !req.body.password) {
    return res.status(409).json({error: 'Please provide a username and password'});
  }
  const user = await [file_name]Service.registerUser(req.body.username.toLowerCase(),
    req.body.displayName,
    hashPassword(req.body.password),
    req.body.profilePicture);
  if (!user) {
    return res.status(409).json({error: 'Username already exists'});
  }
  await logAction(`Registered user ${req.body.username.toLowerCase()}`);
  return res.status(200).json({message: 'Success'});
}
``` 
In this code we are registering a user, <br/>
It is not the function job to make sure all the data is legal but it is the function job to parse out, <br/>
and fit the code conventions of the input. <br/>
This is why for example, we check username, and password exist but not that the displayName exists as we perform operations on them. <br/>
Before Sending the data to our client we will log that the operation was successful. <br/>
(We log an error in the next function to allow our logger to have the most information possible)

## models
Sometimes we want to create a different object to save to our database. <br/>
This is where the models folder comes in, <br/>
We would create a new schema, that can hold different types of data [look here](https://mongoosejs.com/docs/guide.html) to see the official page about schemas. <br/>
In addition to the schema, you would also need to define a type usually called I[schema_name] for the interfaces in ts. <br/>
```
type IUser = InferSchemaType<typeof userSchema>;

const User = model<IUser>('User', userSchema);
```

## services
The services folder holds all the real functionality of your server. <br/>
That being said, every skeleton looks the same, so copy and paste the services/register.ts file, <br/>
delete all functions except for one, delete its functionality, and change it to do what you want it to do.