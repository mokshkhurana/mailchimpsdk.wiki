## getLists
```
     /**
     * Gets all the lists by issuing an async request.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public void getLists(final Response<ListResponse> responseListener)
```
ListResponse is an object that has an ArrayList<ListInfo> which is an array of all the lists. Please look at ListInfo object which defines all the parameters of a list from Mailchimp API. The only parameter missing is List<Module> as I could not find the definition of it from API reference.

## getListById
```
/**
     * Gets the details of a list by it's ID.
     * @param listId List ID required for fetching it's details.
     * @param fields Fields to include when fetching details. All other fields will return null. Field names are serialized strings and can be found under {@link ListInfo}.
     * @param excludeFields Fields to exclude when fetching details. Fields excluded will be null. Field names are serialized strings and can be found under {@link ListInfo}.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public void getListById(String listId, List<String> fields, List<String> excludeFields, final Response<ListInfo> responseListener)
```

You can retrieve the list ID by first calling getLists and calling getId() method on ListInfo object.

## createList
```
/**
     * Creates an empty list
     * @param request {@link CreateListRequest} required to send as body parameter
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public void createList(CreateListRequest request, final Response<ListInfo> responseListener)
```
CreatesListRequest has a few parameters such as name to be defined to be sent as a post request.