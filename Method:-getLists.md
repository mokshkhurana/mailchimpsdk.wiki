```
sdk.getLists(new Response<ListResponse>() {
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
ListResponse is an object that has an ArrayList<ListInfo> which is an array of all the lists. Please look at ListInfo object which defines all the parameters of a list from Mailchimp API. The only parameter missing is List<Module> as I could not find the definition of it from API reference.