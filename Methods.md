# List Service
## getLists
```
     /**
     * Gets all the lists by issuing an async request.
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void getLists(MailchimpSDK sdk, final Response<ListResponse> responseListener)
```
ListResponse is an object that has an ArrayList<ListInfo> which is an array of all the lists. Please look at ListInfo object which defines all the parameters of a list from Mailchimp API. The only parameter missing is List<Module> as I could not find the definition of it from API reference.

## getListById
```
/**
     * Gets the details of a list by it's ID.
     * @param listId List ID required for fetching it's details.
     * @param fields Fields to include when fetching details. All other fields will return null. Field names are serialized strings and can be found under {@link ListInfo}.
     * @param excludeFields Fields to exclude when fetching details. Fields excluded will be null. Field names are serialized strings and can be found under {@link ListInfo}.
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void getListById(String listId, List<String> fields, List<String> excludeFields, MailchimpSDK sdk, final Response<ListInfo> responseListener)
```

You can retrieve the list ID by first calling getLists and calling getId() method on ListInfo object.

## createList
```
/**
     * Creates an empty list
     * @param request {@link CreateListRequest} required to send as body parameter
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void createList(CreateListRequest request, MailchimpSDK sdk, final Response<ListInfo> responseListener)
```
CreatesListRequest has a few parameters such as name to be defined to be sent as a post request.

### deleteList
```
/**
     * Delete the list by it's ID
     * @param id ID of the list required to delete
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void deleteList(String id, MailchimpSDK sdk, final Response<Object> responseListener)
```

### addMembers
```
/**
     * Batch subscribe or unsubscribe list members. Maximum members allowed to update per call is 500 by Mailchimp API.
     * @param id List ID required to modify members.
     * @param request {@link AddMembersRequest} required to send as body parameter
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void addMembers(String id, AddMembersRequest request, MailchimpSDK sdk, final Response<AddMembersResponse> responseListener)
```

### updateList
```
/**
     * Update the settings for a specific list.
     * @param id List ID required to update list.
     * @param request {@link ModifyListRequest} required to send as body parameter
     * @param sdk SDK required to check if it's initialized and API call.
     * @param responseListener Listener required to notify onSuccess and onFailure.
     */
    public static void updateList(String id, ModifyListRequest request, MailchimpSDK sdk, final Response<ListInfo> responseListener)
```

# Examples
### getLists
```
ListService.getLists(sdk, new Response<ListResponse>() {
            @Override
            public void onSuccess(ListResponse response) {
                Log.d("Mailchimp", "Total items = " + response.getTotalItems());
            }

            @Override
            public void onFailure(Error error) {
                Log.d("Mailchimp", "Error = " + error.getDetail());
            }
        });
```

### createList
```
        Contact contact = new Contact();
        contact.setCompany("My company");
        contact.setAddress1("123 fake street");
        contact.setCity("Toronto");
        contact.setState("Ontario");
        contact.setZip("L1XL1X");
        contact.setCountry("CA"); // 2 letter country code

        CampaignDefaults defaults = new CampaignDefaults();
        defaults.setFromName("John Smith");
        defaults.setFromEmail("john.smith@gmail.com");
        defaults.setSubject("Test subject");
        defaults.setLanguage("en");

        CreateListRequest request = new CreateListRequest("Test List", contact, "This is a permission reminder", false, defaults, "john.smith@hotmail.com", "john.smith@hotmail.com", false, Visibility.PRIVATE);

        ListService.createList(request, sdk, new Response<ListInfo>() {
            @Override
            public void onSuccess(ListInfo response) {
                Log.d("Mailchimp", "Total items = " + response.getName());
            }

            @Override
            public void onFailure(Error error) {
                Log.d("Mailchimp", "Error = " + error.getDetail());
            }
        });
```

### deleteList
```
ListService.deleteList("123456789", sdk, new Response<Object>() {
            @Override
            public void onSuccess(Object response) {
                Log.d("Mailchimp", "Success");
            }

            @Override
            public void onFailure(Error error) {
                Log.d("Mailchimp", "Error = " + error.getDetail());
            }
        });
```

### addMembers
```
Member member = new Member();
        member.setEmailAddress("test@gmail.com");
        member.setEmailType("html");
        member.setStatus(Status.SUBSCRIBED);

        MergeFields mergeFields = new MergeFields();
        mergeFields.setFirstName("test");
        mergeFields.setLastName("user");
        member.setMergeFields(mergeFields);

        ArrayList<Member> list = new ArrayList<>();

        // Add members to list.
        list.add(member);

        AddMembersRequest request = new AddMembersRequest();
        request.setMembers(list);
        request.setUpdateExisting(true); // Always set this to true to update existing members otherwise you will get an error for those members. New members will be created automatically.

        ListService.addMembers("abcd1234", request, sdk, new Response<AddMembersResponse>() {
            @Override
            public void onSuccess(AddMembersResponse response) {
                Log.d("Mailchimp", "Total items = " + response.getNewMembers().size());
            }

            @Override
            public void onFailure(ServiceError serviceError) {
                Log.d("Mailchimp", "ServiceError = " + serviceError.getDetail());
            }
        });
```

### updateList
```
Contact contact = new Contact();
        contact.setCompany("My company");
        contact.setAddress1("123 fake street");
        contact.setCity("toronto");
        contact.setState("ontario");
        contact.setZip("L1XL1X");
        contact.setCountry("CA");

        CampaignDefaults defaults = new CampaignDefaults();
        defaults.setFromName("Jane Smith");
        defaults.setFromEmail("test@gmail.com");
        defaults.setSubject("Test subject");
        defaults.setLanguage("en");

        ModifyListRequest request = new ModifyListRequest();
        request.setName("Test List");
        request.setContact(contact);
        request.setPermissionReminder("This is a permission reminder");
        request.setUseArchiveBar(false);
        request.setCampaignDefaults(defaults);
        request.setNotifyOnSubscribe("newtest@gmail.com");
        request.setNotifyOnUnsubscribe("newtest@gmail.com");
        request.setEmailTypeOption(false);
        request.setVisibility(Visibility.PUBLIC);

        ListService.updateList("acd1234", request, sdk, new Response<ListInfo>() {
            @Override
            public void onSuccess(ListInfo response) {
                Log.d("Mailchimp", "Total items = " + response.getName());
            }

            @Override
            public void onFailure(ServiceError serviceError) {
                Log.d("Mailchimp", "ServiceError = " + serviceError.getDetail());
            }
        });
```