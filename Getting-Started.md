Before using MarvelSharp you should visit the [Marvel Developer Portal](https://developer.marvel.com) to find out more about the API itself and register a developer account. Marvel will provide you with a public and a private API key to use when accessing the API.

To access the API using MarvelSharp, first create a new instance of the ApiService class, providing your API keys as provided by Marvel. So with, say, a public key of "1234" and a private key of "abcd":

    var apiService = new ApiService("1234", "abcd");

All the API methods provided by Marvel can now be accessed using asynchronous methods on this service. For instance, to get a list of all Marvel Comics characters:

    var apiService = new ApiService("1234", "abcd");
    var response = apiService.GetAllCharactersAsync().Result;

Each method returns its result inside a generic wrapper `Response<T>` object, where T is the type of the data requested (so in the above case, T would be `List<Character>`). 

The `Response<T>` object has properties indicating whether the call succeeded, and if not, why:

    var apiService = new ApiService("1234", "abcd");
    var response = apiService.GetAllCharactersAsync().Result; 
    
    if (!response.Success)
    {
        Console.WriteLine(response.Code);
        Console.WriteLine(response.Status);
    }

If the response was successful, information about the data returned will be available in the Data property of the response. This includes the number of records returned, how many records belong to this dataset in total, and so on:

    var apiService = new ApiService("1234", "abcd");
    var response = apiService.GetAllCharactersAsync().Result; 
   
    if (response.Success)
    {
        Console.WriteLine("Records requested: {0}", response.Data.Limit);
        Console.WriteLine("Offset requested: {0}", response.Data.Offset);
        Console.WriteLine("Records retrieved: {0}", response.Data.Count);
        Console.WriteLine("Total records available: {0}", response.Data.Total);
    }

The data itself - in this case a list of characters - can be accessed using the Result property of response.Data:

    var apiService = new ApiService("1234", "abcd");
    var response = apiService.GetAllCharactersAsync().Result; 
   
    if (response.Success)
    {
        foreach (var character in response.Data.Result)
        {
            Console.WriteLine(character.Name);
        }
    }
