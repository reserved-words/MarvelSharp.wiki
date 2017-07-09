In the Getting Started section we requested all characters from the Marvel API. Since we didn't pass any arguments to the service method, our request returned the first page of results, with the default number of records per page, and no filters were applied to the results. We can be more specific about the data requested by specifying one or more parameters.

Every method on ApiService accepts three optional parameters - limit and offset, both integers, and a criteria object, whose class depends on the type of data being requested. The only exceptions are the methods to retrieve one specific resource by ID - these methods will only accept the resource's ID as an argument.

To specify the number of records to be returned, use the limit parameter. So to request the first five records only:

    var apiService = new ApiService("1234","abcd");
    var response = apiService.GetAllCreatorsAsync(5).Result;

To specify the offset of the records to be returned, use the offset parameter. So to request the third page of records, with five records per page, specify an offset of 10 records:

    var apiService = new ApiService("1234","abcd");
    var response = apiService.GetAllCreatorsAsync(5, 10).Result;

Each method accepts a third optional parameter whose type depends on the resource being requested. In this case we're requesting comics so to specify further filters we'll need to provide a third parameter of type ComicCriteria. There are multiple properties on this class, any or all of which can be populated to specify the filters required. For example, to return only comics whose title starts with B and whose resource was modified since January 1st 2017:

    var apiService = new ApiService("1234","abcd");
    var criteria = new ComicCriteria
    {
        TitleStartsWith = "B",
        ModifiedSince = new DateTime(2017,1,1)
    };
    var response = apiService.GetAllComicsAsync(5, 10, criteria).Result;