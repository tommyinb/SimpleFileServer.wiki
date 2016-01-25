# SimpleFileServer is a simple web server.
It is designed to let web clients use GET/POST/DELETE requests to manage files.
* [POST] http://localhost/example1.png
* [GET] http://localhost/example2.txt
* [DELETE] http://localhost/example3.jpg


## Simple Structure
[[https://raw.githubusercontent.com/tommyinb/SimpleFileServer/master/PreviewImages/form.png]]



## Simple Customization
It allows easy customization to response differently.

    Responses = new List<IServerResponse>();
    Responses.Add(new DeleteFileResponse(directory));
    Responses.Add(new GetFileResponse(directory));
    Responses.Add(new PostFileResponse(directory));
    Responses.Add(new IndexResponse(directory));
    Responses.Add(new DirectoryResponse(directory));
    Responses.Add(new BadRequestResponse());
