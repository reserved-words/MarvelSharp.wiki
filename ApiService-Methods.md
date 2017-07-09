### Get Resource Lists

* [GetAllCharactersAsync](#getallcharactersasync)
* [GetAllComicsAsync](#getallcomicsasync)
* [GetAllCreatorsAsync](#getallcreatorsasync)
* [GetAllEventsAsync](#getalleventsasync)
* [GetAllSeriesAsync](#getallseriessasync)
* [GetAllStoriesAsync](#getallstoriesasync)

### Get a Single Resource

* [GetCharacterByIdAsync](#getcharacterbyidasync)
* [GetComicByIdAsync](#getcomicbyidasync)
* [GetCreatorByIdAsync](#getcreatorbyidasync)
* [GetEventByIdAsync](#geteventbyidasync)
* [GetSeriesByIdAsync](#getseriesbyidasync)
* [GetStoryByIdAsync](#getstorybyidasync)

### Get Lists Related to a Character

* [GetCharacterComicsAsync](#getcharactercomicsasync)
* [GetCharacterEventsAsync](#getcharactereventsasync)
* [GetCharacterSeriesAsync](#getcharacterseriesasync)
* [GetCharacterStoriesAsync](#getcharacterstoriesasync)

### Get Lists Related to a Comic

* [GetComicCharactersAsync](#getcomiccharactersasync)
* [GetComicCreatorsAsync](#getcomiccreatorsasync)
* [GetComicEventsAsync](#getcomiceventsasync)
* [GetComicStoriesAsync](#getcomicstoriesasync)

### Get Lists Related to a Creator

* [GetCreatorComicsAsync](#getcreatorcomicsasync)
* [GetCreatorEventsAsync](#getcreatoreventsasync)
* [GetCreatorSeriesAsync](#getcreatorseriesasync)
* [GetCreatorStoriesAsync](#getcreatorstoriesasync)

### Get Lists Related to a Event

* [GetEventCharactersAsync](#geteventcharactersasync)
* [GetEventComicsAsync](#geteventcomicsasync)
* [GetEventCreatorsAsync](#geteventcreatorsasync)
* [GetEventSeriesAsync](#geteventseriesasync)
* [GetEventStoriesAsync](#geteventstoriesasync)

### Get Lists Related to a Series

* [GetSeriesCharactersAsync](#getseriescharactersasync)
* [GetSeriesComicsAsync](#getseriescomicsasync)
* [GetSeriesCreatorsAsync](#getseriescreatorsasync)
* [GetSeriesEventsAsync](#getserieseventsasync)
* [GetSeriesStoriesAsync](#getseriesstoriesasync)

### Get Lists Related to a Story

* [GetStoryCharactersAsync](#getstorycharactersasync)
* [GetStoryComicsAsync](#getstorycomicsasync)
* [GetStoryCreatorsAsync](#getstorycreatorsasync)
* [GetStoryEventsAsync](#getstoryeventsasync)
* [GetStorySeriesAsync](#getstoryseriesasync)

### GetAllCharactersAsync

    public async Task<Response<List<Character>>> GetAllCharactersAsync(
        int? limit = null, 
        int? offset = null, 
        CharacterCriteria criteria = null)

Retrieves a list of all characters. Optionally specify a limit, offset and filter criteria.

### GetAllComicsAsync

    public async Task<Response<List<Comic>>> GetAllComicsAsync(
        int? limit = null, 
        int? offset = null,
        ComicCriteria criteria = null)

Retrieves a list of all comics. Optionally specify a limit, offset and filter criteria.

### GetAllCreatorsAsync

    public async Task<Response<List<Creator>>> GetAllCreatorsAsync(
        int? limit = null, 
        int? offset = null,
        CreatorCriteria criteria = null)

Retrieves a list of all comic creators. Optionally specify a limit, offset and filter criteria.

### GetAllEventsAsync

    public async Task<Response<List<Event>>> GetAllEventsAsync(
        int? limit = null, 
        int? offset = null,
        EventCriteria criteria = null)

Retrieves a list of all events. Optionally specify a limit, offset and filter criteria.

### GetAllSeriesAsync

    public async Task<Response<List<Series>>> GetAllSeriesAsync(
        int? limit = null, 
        int? offset = null,
        SeriesCriteria criteria = null)

Retrieves a list of all comic series. Optionally specify a limit, offset and filter criteria.
        
### GetAllStoriesAsync

    public async Task<Response<List<Story>>> GetAllStoriesAsync(
        int? limit = null, 
        int? offset = null,
        StoryCriteria criteria = null)

Retrieves a list of all stories. Optionally specify a limit, offset and filter criteria.

### GetCharacterByIdAsync

    public async Task<Response<Character>> GetCharacterByIdAsync(int characterId)

Retrieves details of a the specified character. The character ID must be provided.

### GetComicByIdAsync

    public async Task<Response<Comic>> GetComicByIdAsync(int comicId)

Retrieves details of a the specified comic. The comic ID must be provided.

### GetCreatorByIdAsync

    public async Task<Response<Creator>> GetCreatorByIdAsync(int creatorId)

Retrieves details of a the specified creator. The creatorID must be provided.

### GetEventByIdAsync

    public async Task<Response<Event>> GetEventByIdAsync(int eventId)

Retrieves details of a the specified event. The event ID must be provided.

### GetSeriesByIdAsync

    public async Task<Response<Series>> GetSeriesByIdAsync(int seriesId)

Retrieves details of a the specified series. The series ID must be provided.

### GetStoryByIdAsync

    public async Task<Response<Story>> GetStoryByIdAsync(int storyId)

Retrieves details of a the specified story. The story ID must be provided.

### GetCharacterComicsAsync

    public async Task<Response<List<Comic>>> GetCharacterComicsAsync(
        int characterId, 
        int? limit = null, 
        int? offset = null, 
        ComicCriteria criteria = null)

Retrieves a list of comics containing the specified character. The character ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCharacterEventsAsync

    public async Task<Response<List<Event>>> GetCharacterEventsAsync(
        int characterId, 
        int? limit = null, 
        int? offset = null, 
        EventCriteria criteria = null)

Retrieves a list of events in which the specified character appears. The character ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCharacterSeriesAsync

    public async Task<Response<List<Series>>> GetCharacterSeriesAsync(
        int characterId, 
        int? limit = null, 
        int? offset = null, 
        SeriesCriteria criteria = null)

Retrieves a list of comic series in which the specified character appears. The character ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCharacterStoriesAsync

    public async Task<Response<List<Story>>> GetCharacterStoriesAsync(
        int characterId, 
        int? limit = null, 
        int? offset = null, 
        StoryCriteria criteria = null)

Retrieves a list of comic stories featuring the specified character. The character ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetComicCharactersAsync

    public async Task<Response<List<Character>>> GetComicCharactersAsync(
        int comicId, 
        int? limit = null, 
        int? offset = null, 
        CharacterCriteria criteria = null)

Retrieves a list of characters that appear in a specific comic. The comic ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetComicCreatorsAsync

    public async Task<Response<List<Creator>>> GetComicCreatorsAsync(
        int comicId, 
        int? limit = null, 
        int? offset = null, 
        CreatorCriteria criteria = null)

Retrieves a list of comic creators whose work appears in the specified comic. The comic ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetComicEventsAsync

    public async Task<Response<List<Event>>> GetComicEventsAsync(
        int comicId, 
        int? limit = null, 
        int? offset = null, 
        EventCriteria criteria = null)

Retrieves a list of events in which a specific comic appears. The comic ID must be provided. Optionally specify  a limit, offset and filter criteria.

### GetComicStoriesAsync

    public async Task<Response<List<Story>>> GetComicStoriesAsync(
        int comicId, 
        int? limit = null, 
        int? offset = null, 
        StoryCriteria criteria = null)

Retrieves a list of comic stories in a specific comic issue. The comic ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCreatorComicsAsync

    public async Task<Response<List<Comic>>> GetCreatorComicsAsync(
        int creatorId, 
        int? limit = null, 
        int? offset = null, 
        ComicCriteria criteria = null)

Retrieves a list of comics in which the work of the specified creator appears. The creator ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCreatorEventsAsync

    public async Task<Response<List<Event>>> GetCreatorEventsAsync(
        int creatorId, 
        int? limit = null, 
        int? offset = null, 
        EventCriteria criteria = null)

Retrieves a list of events featuring the work of a specific creator. The creator ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetCreatorSeriesAsync

    public async Task<Response<List<Series>>> GetCreatorSeriesAsync(
        int creatorId, 
        int? limit = null, 
        int? offset = null, 
        SeriesCriteria criteria = null)

Retrieves a list of comic series in which the specified creator's work appears. The creator ID must be provided. Optionally specify a limit, offset and various filter criteria.

### GetCreatorStoriesAsync

    public async Task<Response<List<Story>>> GetCreatorStoriesAsync(
        int creatorId,
        int? limit = null, 
        int? offset = null, 
        StoryCriteria criteria = null)

Retrieves a list of comic stories by the specified creator. The creator ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetEventCharactersAsync

    public async Task<Response<List<Character>>> GetEventCharactersAsync(
        int eventId, 
        int? limit = null, 
        int? offset = null, 
        CharacterCriteria criteria = null)

Retrieves a list of characters that appear in a specific event. The event ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetEventComicsAsync

    public async Task<Response<List<Comic>>> GetEventComicsAsync(
        int eventId, 
        int? limit = null, 
        int? offset = null, 
        ComicCriteria criteria = null)

Retrieves a list of comics that take place during the specified event. The event ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetEventCreatorsAsync

    public async Task<Response<List<Creator>>> GetEventCreatorsAsync(
        int eventId, 
        int? limit = null, 
        int? offset = null, 
        CreatorCriteria criteria = null)

Retrieves a list of comic creators whose work appears in the specified event. The event ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetEventSeriesAsync

    public async Task<Response<List<Series>>> GetEventSeriesAsync(
        int eventId, 
        int? limit = null, 
        int? offset = null, 
        SeriesCriteria criteria = null)

Retrieves a list of comic series in which the specified event takes place. The event ID must be provided. Optionally specify a limit, offset and various filter criteria.

### GetEventStoriesAsync

    public async Task<Response<List<Story>>> GetEventStoriesAsync(
        int eventId,
        int? limit = null, 
        int? offset = null, 
        StoryCriteria criteria = null)

Retrieves a list of comic stories from the specified event. The event ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetSeriesCharactersAsync

    public async Task<Response<List<Character>>> GetSeriesCharactersAsync(
        int seriesId, 
        int? limit = null, 
        int? offset = null, 
        CharacterCriteria criteria = null)

Retrieves a list of characters that appear in the specified series. The series ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetSeriesComicsAsync

    public async Task<Response<List<Comic>>> GetSeriesComicsAsync(
        int seriesId, 
        int? limit = null, 
        int? offset = null, 
        ComicCriteria criteria = null)

Retrieves a list of comics that are published as part of the specified series. The series ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetSeriesCreatorsAsync

    public async Task<Response<List<Creator>>> GetSeriesCreatorsAsync(
        int seriesId, 
        int? limit = null, 
        int? offset = null, 
        CreatorCriteria criteria = null)

Retrieves a list of comic creators whose work appears in the specified series. The series ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetSeriesEventsAsync

    public async Task<Response<List<Event>>> GetSeriesEventsAsync(
        int seriesId, 
        int? limit = null, 
        int? offset = null, 
        EventCriteria criteria = null)

Retrieves a list of events which occur in the specified series. The series ID must be provided. Optionally specify a limit, offset and various filter criteria.

### GetSeriesStoriesAsync

    public async Task<Response<List<Story>>> GetSeriesStoriesAsync(
        int seriesId,
        int? limit = null, 
        int? offset = null, 
        StoryCriteria criteria = null)

Retrieves a list of comic stories from the specified series. The series ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetStoryCharactersAsync

    public async Task<Response<List<Character>>> GetStoryCharactersAsync(
        int storyId, 
        int? limit = null, 
        int? offset = null, 
        CharacterCriteria criteria = null)

Retrieves a list of comic characters appearing in the specified story. The story ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetStoryComicsAsync

    public async Task<Response<List<Comic>>> GetStoryComicsAsync(
        int storyId, 
        int? limit = null, 
        int? offset = null, 
        ComicCriteria criteria = null)

Retrieves a list of comics in which the specified story appears. The story ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetStoryEventsAsync

    public async Task<Response<List<Event>>> GetStoryEventsAsync(
        int storyId, 
        int? limit = null, 
        int? offset = null, 
        EventCriteria criteria = null)

Retrieves a list of events in which the specified story appears. The story ID must be provided. Optionally specify a limit, offset and various filter criteria.

### GetStoryCreatorsAsync

    public async Task<Response<List<Creator>>> GetStoryCreatorsAsync(
        int storyId, 
        int? limit = null, 
        int? offset = null, 
        CreatorCriteria criteria = null)

Retrieves a list of comic creators whose work appears in the specified story. The story ID must be provided. Optionally specify a limit, offset and filter criteria.

### GetStorySeriesAsync

    public async Task<Response<List<Series>>> GetStorySeriesAsync(
        int storyId,
        int? limit = null, 
        int? offset = null, 
        SeriesCriteria criteria = null)

Retrieves a list of comic series in which the specified story takes place. The story ID must be provided. Optionally specify a limit, offset and filter criteria.