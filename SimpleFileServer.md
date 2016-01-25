# SimpleFileServer is a simple web server.
It is designed to let web clients use GET/POST/DELETE requests to manage files.
* [POST] http://localhost/example1.png
* [GET] http://localhost/example2.txt
* [DELETE] http://localhost/example3.jpg




## Simple Structure
[[https://raw.githubusercontent.com/tommyinb/SimpleFileServer/master/PreviewImages/form.png]]




## Simple Customization
    Responses = new List<IServerResponse>();
    Responses.Add(new DeleteFileResponse(directory));
    Responses.Add(new GetFileResponse(directory));
    Responses.Add(new PostFileResponse(directory));
    Responses.Add(new IndexResponse(directory));
    Responses.Add(new DirectoryResponse(directory));
    Responses.Add(new BadRequestResponse());



## Simple Usage
A web server gives much more possibility than a FTP server offers.

### Turn on server
1. Double click "SimpleFileServer.exe".
2. Done.

### GET a file
1. Put a file in the program directory, eg. put "example.txt".
2. Open any browser.
3. Goto "http://localhost/example.txt".
4. You get your file.

### POST a file
1. Open any HTTP tools, eg. Postman.
2. Upload your file to url, eg. "http://localhost/example.txt".
3. Check your file and it will be in the program directory.
4. Design your own upload form.

### DELETE a file
1. Open any HTTP tools, eg. Postman.
2. Send a DELETE action to url, eg. "http://localhost/example.txt".
3. File is deleted.
4. You can also delete through any  browser.
5. Browse file url with "?delete" parameter, eg. "http://localhost/example2.txt?delete".
6. File is deleted.