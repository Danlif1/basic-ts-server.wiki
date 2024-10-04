# Create a new API request

There are 4 folders you should worry about when creating a new API request
1. routes
2. controllers
3. models
4. services

## routes
The first thing to do is copy-and-paste the file in routes/register.ts <br/>
rename it to be what you want the new API request to do in general. (The file name will be mentioned as [file_name] from now on)<br/>
(Most likely you will want to have a few API requests all handling the same data more or less) <br/>
For almost all API requests you can use one of these two pieces of code:
```
[file_name]Router.post('/[path]', [file_name]Controller.[function_name]);
```